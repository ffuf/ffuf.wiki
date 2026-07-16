Adding a CLI flag to ffuf used to mean editing three places that could silently drift apart. As of the declarative flag/config rewrite (PR #904), it means adding **one struct field with a few tags**, and everything else (parsing, the default value, the `-h` help section, config-file loading, history serialization) falls out of that field automatically. This page explains how that works so you can add or change a flag with confidence, and so you understand what the machinery is doing when something looks off.

If you just want to see the shape, jump to [Adding a flag](#adding-a-flag). If you want to understand why it is built this way, start here.

## The one rule

Every ffuf flag is a field on one of the option structs in [`pkg/ffuf/optionsparser.go`](https://github.com/ffuf/ffuf/blob/master/pkg/ffuf/optionsparser.go), tagged so the registry can find it. The struct tags are the single source of truth. Here is a real field:

```go
Threads int `json:"threads" ffuf:"t" section:"general" usage:"Number of concurrent threads."`
```

That single line is the `-t` flag. It gives you:

- the flag name (`-t`) from the `ffuf` tag,
- the help text from `usage`,
- the help group it prints under from `section`,
- the default value (whatever `NewConfigOptions` set the field to, here `40`),
- config-file loading (the `json` tag, used when a config file is read),
- and re-serialization into history, for free.

You do not touch `flags.go`, you do not touch `help.go`, and you do not write a reverse mapper. Add the field, add the tags, done.

## The five tags

| Tag | Required | What it does |
| --- | --- | --- |
| `ffuf` | yes | The flag name. Its presence is what makes the field a flag. A field with no `ffuf` tag is ignored by the registry. |
| `usage` | yes | The help string shown in `ffuf -h`. An empty `usage` makes registration panic (caught in CI, see [Guardrails](#guardrails-the-tests-that-catch-you)). |
| `section` | yes | Which help group the flag prints under. Must be one of the seven known sections or registration panics. |
| `kind` | only for `[]string` | How a repeated/`[]string` flag collects values. One of `multistring`, `wordlist`, `csvreplace`. See [Slice flags](#slice-flags-and-kind). |
| `alias` | optional | Comma-separated alternate names for the same field, for compatibility. They bind the same field and are hidden in the compat section. |

`json` is not a flag tag, but you will almost always want it: it is the key used when ffuf reads a config file, and when the run is serialized into history. Use `json:"-"` to keep a field out of both (for example `Searchhash` and `Cookies` are `json:"-"`).

## What happens at startup

`main.go` wires it up in `ParseFlags`:

```go
flagRegistry = ffuf.RegisterFlags(flag.CommandLine, opts)
flag.Usage = Usage
flag.Parse()
```

`RegisterFlags` (in [`pkg/ffuf/flags.go`](https://github.com/ffuf/ffuf/blob/master/pkg/ffuf/flags.go)) walks the `ConfigOptions` struct with reflection:

1. `ConfigOptions` has six sub-structs (`Filter`, `General`, `HTTP`, `Input`, `Matcher`, `Output`). The walk visits each group, then each field in the group.
2. For every field with an `ffuf` tag it reads `usage`, `section`, `kind`, and `alias`, then calls `bindField` to register the flag against the field's address.
3. It records the flag in a `FlagRegistry` (name to section mapping) so help knows where each flag belongs.
4. Aliases bind the same field a second time, recorded in the compat section and hidden.
5. Finally it registers the `extraFlags` (see [Flags without a field](#flags-without-a-field-extraflags)).

Two details matter here. **The default value is the field's current value at registration time.** `NewConfigOptions` sets the defaults, then a config file (if any) may overwrite them, and only then are flags registered. Because the flag default is the field's current value, a value from a config file survives unless the same flag is given on the command line. That is what gives you the precedence `built-in default < config file < command line` with no extra code.

**Binding is by field address**, so when `flag.Parse()` runs it writes straight into the option struct. There is no copy step, no "read the flag then assign it" boilerplate.

### bindField and the supported types

`bindField` switches on the field's pointer type:

| Field type | Registered as |
| --- | --- |
| `bool` | `fs.BoolVar` |
| `int` | `fs.IntVar` |
| `string` | `fs.StringVar` |
| `[]string` | a custom collector chosen by `kind` |

Any other type, or a `[]string` without a valid `kind`, panics. That panic is a programming error caught by the registration test, not something a user can trigger at runtime.

## Slice flags and `kind`

A `[]string` flag needs to know how repeated uses combine. There are three behaviors, each a small `flag.Value` implementation in `flags.go`:

- **`multistring`** appends each occurrence verbatim. `-H "A: 1" -H "B: 2"` gives you `["A: 1", "B: 2"]`. Used by headers, cookies, autocalibration strings, input commands.
- **`wordlist`** appends, but comma-splits a single occurrence. `-w a.txt,b.txt` gives you `["a.txt", "b.txt"]`, and `-w a.txt -w b.txt` also works. Used by `-w` and `-enc`.
- **`csvreplace`** drops any default on the first use, then appends comma-split values. This matches the legacy `-acs` semantics where the first use replaces the built-in default (`["basic"]`) rather than adding to it. Used only by `-acs`.

If you add a `[]string` flag and forget `kind`, registration panics with a message telling you which of the three to pick. Pick the one whose collection behavior you want; do not add a fourth without a reason.

## The seven help sections

The section keys are constants in `flags.go`:

```
http · general · compat · matcher · filter · input · output
```

A flag's `section` tag must be one of these (`isKnownSection` enforces it). The **order** the sections print in, their human-readable names, their descriptions, and whether a section is hidden by default all live in `Usage()` in [`help.go`](https://github.com/ffuf/ffuf/blob/master/help.go), not in the registry. The split is deliberate:

- **`help.go` owns presentation**: section order, titles like `HTTP OPTIONS`, the example block at the bottom, and the fact that `COMPATIBILITY OPTIONS` is hidden unless extended help is requested.
- **The registry owns membership**: `Usage` calls `flag.VisitAll`, and for each flag asks `flagRegistry.SectionOf(name)` to decide which section bucket it lands in.

So if you want a flag to appear under a different heading, change its `section` tag. If you want to reorder the headings or reword a section description, edit `help.go`. If `Usage` ever finds a flag with no registry entry it prints a `DEBUG` line and exits, which only happens if a flag was registered outside `RegisterFlags`.

## Flags without a field: `extraFlags`

A few flags cannot be expressed as a tagged field because they have nothing to bind to. These are the `copy as curl` dummy flags: `-compressed`, `-i`, and `-k`. ffuf accepts them (so a command pasted from a browser's "copy as curl" still runs) and ignores them. They live in the `extraFlags` slice in `flags.go`, each with an explicit `Bind` function, and they are the **only** flags not backed by a `ConfigOptions` field.

If you find yourself reaching for `extraFlags` for anything other than an accept-and-ignore compat flag, that is a sign the thing should be a real tagged field instead. Note that the previous "usage text contains a backtick" special case is gone: usage strings no longer use backticks, so a backtick in a tag is not a reason to fall back to `extraFlags`.

## Adding a flag

Say you want to add `-delay-jitter`, a string general option. The entire change is one field on `GeneralOptions`:

```go
DelayJitter string `json:"delay_jitter" ffuf:"delay-jitter" section:"general" usage:"Random jitter added to -p delay, eg. 0.1"`
```

Then, if the flag needs a non-zero default, set it in `NewConfigOptions`:

```go
c.General.DelayJitter = ""
```

That is the whole registration. You still write the code that *uses* `parseOpts.General.DelayJitter` inside `ConfigFromOptions` (parsing, validation, wiring it into the engine), but the flag itself, its help entry, its config-file key, and its history serialization are all handled.

To add a compatibility alias, add the `alias` tag:

```go
Data string `json:"data" ffuf:"d" alias:"data,data-ascii,data-binary" section:"http" usage:"POST data"`
```

`-d`, `-data`, `-data-ascii`, and `-data-binary` now all set the same field. The aliases print only under extended (compatibility) help.

**What to expect after adding a field:** run `go test ./pkg/ffuf/` and the registration test will fail if you forgot a `usage` or `section`, used an unknown section, or added a `[]string` without a `kind`. It will also fail because the flag count changed, which is intentional: update the expected set in the test in the same commit (see below).

## Guardrails: the tests that catch you

Reflection buys convenience by giving up compile-time checking, so [`flags_test.go`](https://github.com/ffuf/ffuf/blob/master/pkg/ffuf/flags_test.go) buys it back. `TestRegisterFlags_Wellformed` runs `RegisterFlags` against the real `ConfigOptions` and asserts:

- registration does not panic (so every tag is well-formed: no missing `usage`, no unknown `section`, no `[]string` without a `kind`, no unsupported field type),
- every registered flag has a non-empty usage string,
- every registered flag has a known section,
- the set of registered flags equals an **explicit expected set** of names.

That last check is why adding a flag makes the test fail until you add the name to the expected map. It is deliberate friction: a bare count would let a rename or an accidental add-and-remove slip through, but an explicit set forces you to acknowledge exactly what changed. The current surface is 72 visible flags plus 7 hidden compat entries (4 aliases and 3 dummy flags), 79 total. Update the set on purpose, in the same commit as the flag.

Two more tests lock the serialization behavior described next: `config_idempotency_test.go` and the history tests in `history_test.go`.

## Where the values go: retained options and history

The old code had a hand-written `ToOptions` method that reverse-mapped a live `Config` back into a `ConfigOptions` for history and `FFUFHASH` reconstruction. Every new field meant remembering to update it, and forgetting was a silent bug. That mapper is deleted.

Instead, `ConfigFromOptions` keeps a snapshot of the options it was built from:

```go
conf.Options = &optsCopy
```

To re-serialize a run (for history, or to reconstruct the request behind a `FFUFHASH`), ffuf marshals `conf.Options` straight to JSON. Add a `json`-tagged field and it round-trips for free, no mapper to update. The serialization round-trip is covered by a test so a field that fails to survive JSON is caught.

Two wrinkles a contributor should know about, both in [`history.go`](https://github.com/ffuf/ffuf/blob/master/pkg/ffuf/history.go)'s `historyOptions`:

- **Recursion rewrites the URL.** The engine mutates `conf.Url` per queued job, so the frozen snapshot would hold the base URL, not the recursed path. `historyOptions` refreshes `HTTP.URL` from the live `conf.Url` before serializing.
- **Autocalibration installs filters at runtime.** Filters added by `-ac` are not in the parsed input, so `historyOptions` rebuilds `Filter.*` and `Matcher.*` from the live `MatcherManager` (exactly what `ToOptions` used to do). This is the one place the snapshot is not enough, because that state is created after parsing.

If you add a field that the engine mutates *after* parsing, and you want history to reflect the live value rather than the parsed one, refresh it in `historyOptions` the same way. If the field is set once at parse time (the common case), the snapshot already has it and you do nothing.

## One invariant if you edit ConfigFromOptions

`ConfigFromOptions` must not mutate its input and must be safe to call twice on the same options (history reconstruction does exactly that). Two things keep that true:

- The `-b`/`-cookie` values are folded into a fresh `effectiveHeaders` slice rather than appended onto `parseOpts.HTTP.Headers` in place, so a second call does not double-append a `Cookie:` header.
- The retained snapshot deep-copies its slice fields with `cloneStrings`, so the snapshot and the caller's options share no backing array and a later mutation of either cannot corrupt the other.

If you add slice handling in `ConfigFromOptions`, keep both properties. `config_idempotency_test.go` will fail if you break them.

## Quick reference

- Add a flag: one tagged field in `optionsparser.go`, plus a default in `NewConfigOptions` if needed, plus the name in `flags_test.go`'s expected set.
- Change help text: edit the `usage` tag.
- Move a flag to another heading: edit the `section` tag.
- Reorder or rename headings: edit `Usage()` in `help.go`.
- Add a compat alias: add to the `alias` tag.
- Accept-and-ignore compat flag with no value: `extraFlags` in `flags.go`.
- Field the engine changes after parsing and history must reflect: refresh it in `historyOptions`.

## See also

- [Contributing](Contributing) - the contributor category and architecture map
- [CLI flag reference](CLI-flags) - the user-facing list of every flag
- [Configuration](Configuration) - config file location and precedence from the user's side
- [FFUFHASH mapping](Ffufhash-mapping) - what the retained options feed into
