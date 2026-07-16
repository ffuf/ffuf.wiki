This section is for people working on ffuf itself, not people running it. If you want to fix a bug, add a feature, or just understand how the pieces fit, start here. The rest of the wiki documents ffuf from the user's side; these pages document it from the inside.

The first deep dive is the one most contributions touch:

- **[Flags and help declaration](Contributing-Flags-and-Help)** - how a CLI flag is one tagged struct field, and how parsing, help output, config loading, and history serialization all fall out of it. Read this before adding or changing any flag.

More subsystem pages will land here over time. The map below is the starting point.

## The shape of the codebase

ffuf is a Go module (`github.com/ffuf/ffuf/v2`). The entry point is `main.go` and `help.go` at the repository root; everything else lives under `pkg/`, one package per concern.

| Package | Responsibility |
| --- | --- |
| `pkg/ffuf` | The core. Config, the job engine, request/response types, history, and the interfaces every other package implements. |
| `pkg/input` | Turns wordlists and input commands into the payloads the engine fuzzes with. |
| `pkg/runner` | Sends the HTTP requests and returns responses. |
| `pkg/filter` | Matchers and filters: the logic that decides which responses you keep. |
| `pkg/output` | Everything you see and everything written to disk: terminal output, result files, audit and debug logs. |
| `pkg/scraper` | Pulls extra data out of matched responses using regex or CSS-style selectors. |
| `pkg/interactive` | The interactive console that lets you adjust a scan while it runs. |

## How the pieces talk: interfaces

`pkg/ffuf/interfaces.go` is the best single file to read first. The core package defines interfaces, and the other packages provide implementations, so the engine depends on behavior, not on concrete types. The ones worth knowing:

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
2. `ConfigFromOptions` validates the options and builds a `Config`, wiring up the input providers, runner, matchers and filters, output, and scraper.
3. The engine pulls inputs from the `InputProvider`, has the `RunnerProvider` send each request, and passes each response through the matchers and filters.
4. Responses that survive go to the `OutputProvider` for display and to the results kept in memory for the output files.
5. If recursion is on, matched directories are queued as new jobs; if the interactive console is used, the scan can be adjusted mid-run.

## Working on ffuf

- Build: `go build` at the repo root produces the `ffuf` binary.
- Test: `go test ./...` runs the suite. The flag registry, config idempotency, history serialization, and help output all have tests that will catch common mistakes.
- Style: match the surrounding code. Keep changes scoped. When you add a flag, add its name to the expected set in `flags_test.go` in the same commit.

## See also

- [Flags and help declaration](Contributing-Flags-and-Help) - the flag/config/help system in depth
- [Home](Home) - the user-facing documentation
- [Configuration](Configuration) - config file and directory layout
