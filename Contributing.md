This section is for people working on ffuf itself, not people running it. If you want to fix a bug, add a feature, or just understand how the pieces fit, start here. The rest of the wiki documents ffuf from the user's side; these pages document it from the inside.

Two deep dives cover the ground most contributions touch:

- **[Flags and help declaration](Contributing-Flags-and-Help)** - how a CLI flag is one tagged struct field, and how parsing, help output, config loading, and history serialization all fall out of it. Read this before adding or changing any flag.
- **[Testing](Contributing-Testing)** - the layered test suite (unit, property, characterization goldens, integration, end-to-end) and which layer a new test belongs in. Read this before your first PR: CI runs the whole thing under the race detector, and a red check is easier to avoid than to debug.

More subsystem pages will land here over time. The map below is the starting point.

## The shape of the codebase

ffuf is a Go module (`github.com/ffuf/ffuf/v2`), on a Go 1.20 floor. The entry point is `main.go` and `help.go` at the repository root; everything else lives under `pkg/`, one package per concern.

| Package | Responsibility |
| --- | --- |
| `pkg/ffuf` | The kernel. Config and the parsed `ConfigOptions`, the flag registry, request/response types, value-range parsing, shared utilities, and the interfaces every other package implements. It defines contracts; it does not run a scan. |
| `pkg/engine` | The scan engine. The `Job` that drives a run, the work queue, recursion, rate limiting, run history, and autocalibration at runtime. This is where a scan actually happens. |
| `pkg/assembly` | Wiring. `BuildJob` assembles a `Job` from a `Config`, attaching the input provider, runner(s), output, audit logger, and scraper. It is the single place this wiring lives, so production and the integration tests build a job the same way. |
| `pkg/input` | Turns wordlists and input commands into the payloads the engine fuzzes with. |
| `pkg/runner` | Sends the HTTP requests and returns responses. |
| `pkg/filter` | Matchers and filters: the logic that decides which responses you keep. |
| `pkg/output` | Everything you see and everything written to disk: terminal output, result files, audit and debug logs. |
| `pkg/scraper` | Pulls extra data out of matched responses using regex or CSS-style selectors. |
| `pkg/interactive` | The interactive console that lets you adjust a scan while it runs. |
| `pkg/testtarget` | A deterministic mock HTTP target used by the integration and end-to-end tests. Not shipped in the binary. |

The `pkg/ffuf` / `pkg/engine` split is a one-way dependency: `pkg/engine` imports `pkg/ffuf` (it builds on the kernel's types and interfaces), never the reverse. Keep it that way. If the kernel starts needing the engine, something belongs on the wrong side of the line.

## How the pieces talk: interfaces

`pkg/ffuf/interfaces.go` is the best single file to read first. The kernel defines interfaces, the other packages provide implementations, and the engine depends on behavior, not on concrete types. The ones worth knowing:

- **`InputProvider`** (implemented in `pkg/input`) supplies the payloads. It knows how to advance through inputs, report position and total, and hand the engine the next value.
- **`RunnerProvider`** (implemented in `pkg/runner`) prepares and executes a request and returns a response. Swapping how requests are sent is a matter of a different runner.
- **`FilterProvider`** and **`MatcherManager`** (implemented in `pkg/filter`) decide whether a response is kept. A `MatcherManager` holds the active matchers and filters, including ones autocalibration installs at runtime. `Repr()` on a filter is how its live state gets serialized back into history.
- **`OutputProvider`** (implemented in `pkg/output`) receives results and is responsible for the banner, progress line, terminal output, and saved files.
- **`Scraper`** (implemented in `pkg/scraper`) runs against matched responses to extract extra fields.
- **`AuditLogger`** writes the full request/response/config record when `-audit-log` is set.

The `Config` struct in `pkg/ffuf/config.go` is the assembled runtime configuration the engine runs from. It is built from a `ConfigOptions` (the parsed flags and config file) by `ConfigFromOptions`, and it holds a snapshot of those source options so a run can be re-serialized later without a hand-written reverse mapper. That snapshot mechanism is explained in [Flags and help declaration](Contributing-Flags-and-Help#where-the-values-go-retained-options-and-history).

## From command line to results, end to end

A run moves through these stages:

1. `main.go` reads the default config, then `ParseFlags` registers every flag and parses the command line into a `ConfigOptions`.
2. `ffuf.ConfigFromOptions` validates the options and builds a `Config`: the assembled, runtime configuration. It does not construct the providers.
3. `assembly.BuildJob(conf)` constructs the `engine.Job` and attaches the input provider, runner(s), output, audit logger, and scraper. `main` then installs the matchers and filters (that step needs the CLI flag state, so it stays in `main`).
4. `job.Start()` runs the scan: the engine pulls inputs from the `InputProvider`, has the `RunnerProvider` send each request, and passes each response through the matchers and filters.
5. Responses that survive go to the `OutputProvider` for display and are kept in memory for the output files. If recursion is on, matched directories are queued as new jobs; if the interactive console is used, the scan can be adjusted mid-run.

`assembly.BuildJob` is worth calling out: because both `main` and the integration harness build a job through it, a test exercises the same wiring production does, and the two cannot silently drift apart. See [Testing](Contributing-Testing#integration-real-engine-mock-target).

## Working on ffuf

- **Build:** `go build` at the repo root produces the `ffuf` binary.
- **Test:** `go test -race ./...` runs the suite under the race detector, which is what CI gates on. The flag registry, config idempotency, history serialization, and help output all have tests that catch common mistakes. See [Testing](Contributing-Testing) for the full picture, including the characterization goldens (regenerate with `go test -run Characterization -update-golden .`) and the wall-clock tests behind `-tags=timing`.
- **Style:** match the surrounding code and keep changes scoped. `gofmt` and `go vet` must be clean, and CI runs `golangci-lint`. When you add a flag, add its name to the expected set in `flags_test.go` in the same commit.

## See also

- [Flags and help declaration](Contributing-Flags-and-Help) - the flag/config/help system in depth
- [Preflight and postflight internals](Contributing-Preflight) - a feature that spans flags, config, and the runner
- [Testing](Contributing-Testing) - the test layers and how to run them
- [Home](Home) - the user-facing documentation
- [Configuration](Configuration) - config file and directory layout
