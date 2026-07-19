Preflight/postflight runs raw HTTP requests around each fuzzing request, extracts values from their responses, and injects them into the fuzzing request. The user side is documented in [Preflight and postflight](Preflight-and-postflight); this page is the internals. It's a good worked example of adding a feature that touches the flag system, the config/history layer, and the runner at once, and of getting per-request state right under ffuf's concurrency model.

## Where the pieces live

| Location | Responsibility |
| --- | --- |
| `pkg/ffuf/config.go` | The `PreflightConfig` and `VarExtract` types, the `Config` fields, and `Config.RateLimitFunc`. |
| `pkg/ffuf/flags.go` | The four positional flags, registered as `extraFlags` Func callbacks. |
| `pkg/ffuf/optionsparser.go` | The `ConfigOptions` fields, validation, and regex precompilation in `ConfigFromOptions`. |
| `pkg/runner/simple.go` | Everything at runtime: parsing a request file, running a chain, extracting/applying variables, the lane pool, and the `Execute` hooks. |
| `pkg/engine/job.go` | Wires `Config.RateLimitFunc` so preflight traffic is rate-limited. |

## The flags: positional, so callbacks not tags

Most ffuf flags are one tagged struct field (see [Flags and help declaration](Contributing-Flags-and-Help)). Preflight can't be, because `-preflight-var` binds **positionally** to the `-preflight` before it, and a plain `[]string` field loses that association. So the four flags are `extraFlags` entries whose `fs.Func` callbacks append to `o.HTTP.Preflights` / `o.HTTP.Postflights` as `flag.Parse` encounters them:

```go
fs.Func("preflight", "...", func(v string) error {
    o.HTTP.Preflights = append(o.HTTP.Preflights, PreflightConfig{RequestFile: v})
    return nil
})
```

`flag.Parse` invokes the callbacks left to right, so command-line order is preserved and a `-preflight-var` attaches to the last `PreflightConfig` in the slice (`appendFlightVar`). Two things fall out of using the flag package's own tokenization rather than a separate `os.Args` scan:

- **Config files work.** The callback *appends*, so preflights loaded from a config file (the fields carry `toml`/`json` tags) survive, and CLI flags add to them rather than clobbering them. An earlier implementation re-scanned `os.Args` and overwrote the config-loaded slice, silently dropping it.
- **No divergence.** The value tokenization is identical to every other flag.

`parseVarSpec` splits `NAME:regex` on the first colon (so the regex may contain colons) and rejects an empty name or empty regex; the callback surfaces those as flag-parse errors instead of dropping them silently.

## Config, validation, precompilation

`PreflightConfig{RequestFile, Vars}` and `VarExtract{Name, Regex, Compiled}` carry both `json` and `toml` tags, so they round-trip through config files (TOML) and the retained-options snapshot / FFUFHASH history (JSON). `ConfigFromOptions`:

- validates each request file exists and each `-preflight-mode` / `-preflight-error` value is one of the allowed constants, accumulating problems into the shared `Multierror`;
- **precompiles every regex once** into `VarExtract.Compiled` (a `json:"-"` field), so an invalid regex is a startup error rather than a per-request runtime abort, and the hot path never recompiles;
- deep-copies the preflight slices into the retained snapshot (`clonePreflights`) so the snapshot shares no backing array with the live config.

## The runtime: parse, chain, apply

Three functions in `simple.go` do the work, all on values passed in, none touching shared state:

- **`parsePreflightRequest(file, vars)`** reads a Burp-style raw request, seeds its headers from the main config headers (so auth carries over), substitutes already-known vars, and builds an `*http.Request`. A relative path derives scheme/host from `config.Url`.
- **`runPreflightChain(chain, inheritVars)`** executes each request in order, accumulating extracted variables into a fresh map. It honours `-preflight-error`, reuses `VarExtract.Compiled`, and rejects captured values containing control characters.
- **`applyVars(req, vars)`** substitutes the collected variables into the fuzzing request.

`Execute` calls `runPreflights` at the top (which may inject variables before the request is built) and `runPostflights` at the end via a deferred call that fires only when the main request produced a response (`err == nil`), so postflight also covers the oversized / `-ignore-body` early returns but is skipped when the request itself failed.

## The lane pool: per-thread state without a persistent thread

This is the part worth understanding before you touch it. `per-thread` mode should run the preflight chain **once per concurrency lane** and reuse the token, to avoid re-logging-in for every payload. The obvious implementation, caching the vars on the `SimpleRunner`, is a data race here: the engine shares **one** `SimpleRunner` across every worker goroutine (`assembly.BuildJob` builds one `job.Runner`), and it runs a fresh goroutine per request bounded to `-t` (`pkg/engine/job.go`), so there is no persistent worker to pin state to.

Instead there's a `lanePool`: a mutex-guarded free list of `preflightLane{vars, initialized}`. Each `Execute` in per-thread mode borrows a lane for its duration and returns it via a deferred cleanup. A lane is owned exclusively between `get()` (pop under the mutex) and `put()` (push under the mutex), so its `vars` map is only ever touched by one goroutine at a time, and the pool mutex on `put`→`get` publishes the first-init writes to the next borrower. Lanes are reused, so the chain runs once per lane and the vars are amortized across every request that later borrows it; the free list grows on demand, so `get()` never blocks and can't deadlock. If you change this, run the suite under `-race`, that is what proves it.

## Security invariants (why they're in the runner, not optional)

Preflight injects values that come from the **scanned target's response**, which is untrusted. Two guards in `Execute`/`runPreflightChain` follow directly:

- **Host pinning.** `Execute` records the request host before preflight substitution and refuses to send if a captured value changed it, so a hostile target can't redirect an authenticated request (with its inherited headers) to another host.
- **Control-character rejection.** A captured value containing CR/LF/NUL is rejected, defense in depth against request smuggling and corruption.

`Config.RateLimitFunc`, set by `NewJob` to consume the shared rate ticker, means preflight/postflight requests honour `-rate`/`-p` like fuzzing requests; the main request stays metered by the dispatch loop, so there's no double counting.

## Tests

- `pkg/ffuf/preflight_flags_test.go`: positional binding, config-file values surviving the CLI, `NAME:regex` validation, and TOML loading.
- `pkg/runner/preflight_test.go`: extraction/substitution, per-request vs per-thread amortization, and the concurrency race test (`TestConcurrentPerThreadRaceSafe`, run under `-race`).
- `pkg/runner/preflight_hardening_test.go`: host pinning, deterministic substitution, rate metering, postflight-on-ignored-body, control-char rejection, and the last-header parse edge.

## See also

- [Preflight and postflight](Preflight-and-postflight) - the user-facing documentation
- [Flags and help declaration](Contributing-Flags-and-Help) - the flag system and extraFlags
- [Testing](Contributing-Testing) - the test layers these tests fit into
- [Overview and architecture](Contributing) - the runner and the shared-runner concurrency model
