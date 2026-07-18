ffuf has a layered test suite, and the layers are not interchangeable: each one catches a class of regression the others can't. This page explains what each layer is for, how to run it, and which layer a new test belongs in. Read it before your first PR. CI runs the whole suite under the race detector across two Go versions on Linux and macOS, so a test that only passes on your machine, or only without `-race`, will be caught.

## Running the tests

```
go test -race ./...            # the whole suite, race detector on. This is what CI gates.
go test ./...                  # faster, no race detector. Fine for a quick inner loop, but -race is the real bar.
go test -tags=timing ./...     # adds the wall-clock timing and rate-limit tests (see below)
go vet ./...                   # must be clean
```

CI also runs `golangci-lint` (pinned to v1.64.8, which is the last release that parses modern Go export data on the 1.20 floor) and an informational coverage job. Match those locally with `golangci-lint run` if you have it installed.

The test matrix is Linux and macOS on Go 1.20 and `stable`. Windows is deliberately not in the matrix yet: a few tests are not Windows-clean (the help-golden test deadlocks on Windows' small stdout pipe buffer, and a couple of output tests assume POSIX terminal control). If you want to help there, fixing those is a self-contained contribution.

## The layers

### Unit tests

The bulk of the suite. Each package tests its own logic in isolation: `pkg/filter` has a file per matcher/filter kind, `pkg/ffuf` covers flag registration and config parsing, `pkg/output` covers formatting, and so on. If you are changing the behavior of one package's functions, this is where the test goes.

A subset of the unit tests are **concurrency regressions** and must be run under `-race`: `pkg/engine/pausegate_test.go`, `pkg/filter/concurrency_test.go`, `pkg/output/stdout_race_test.go`. They spawn goroutines that mirror how the engine actually calls the code, so the race detector can see an unsynchronized access. If you touch anything a worker goroutine reaches (output, filters, the pause gate, shared counters), add or extend a `-race` test that genuinely interleaves calls, not one that happens to serialize them.

### Property tests

`pkg/ffuf/valuerange_property_test.go` asserts invariants of the numeric range parser (the code behind `-mc`, `-fc`, `-ms`, `-fs`, and the other numeric matchers and filters) across a wide input space, using the standard library's `testing/quick`, no third-party dependency. The seed is fixed so a failure is reproducible. When you write a parser or a pure function with a property that should hold for all inputs ("a range `a-b` with `a < b` parses to exactly `{a, b}`"), a property test is stronger than a handful of examples. Prefer it there.

### Characterization goldens

`characterization_test.go` at the repo root is a golden-master harness over the whole CLI surface: help output, flag parsing, aliases, config-file precedence, and the resulting `Config`. The expected outputs live in `testdata/*.golden`. It exists so a refactor of the flag/config pipeline can be developed against a safety net: any change to observable behavior shows up as a golden diff.

If you make an **intentional** change to that behavior, regenerate and commit the goldens in the same PR:

```
go test -run Characterization -update-golden .
```

CI has a dedicated `golden` job that regenerates the goldens and fails if `testdata/` is dirty, i.e. if you changed behavior but didn't commit the updated goldens. A diff you did not intend is a regression to investigate, not a golden to bless.

### Integration: real engine, mock target

`test/integration` runs the actual engine against `pkg/testtarget`, a deterministic mock HTTP server that models the response dimensions ffuf matches on (status, size, words, lines). Crucially, these tests build their job through `assembly.BuildJob`, the same wiring `main` uses, so an integration test exercises production wiring and the two cannot drift apart. Results come back as a set (order is nondeterministic under concurrency), so assertions compare sets, never ordered slices.

This is the layer for "does the engine, end to end, keep the right responses" questions: matcher/filter combinations, recursion behavior, autocalibration, encoders, output formats. If your change affects what a scan *finds* rather than how one function computes, it belongs here.

### End-to-end: the real binary

`test/e2e` is the black-box layer. It builds the real `ffuf` binary and runs it as a subprocess against the in-process mock target over real TCP, then asserts on its output. It is the only layer that exercises `argv -> flag parsing -> engine -> formatted output` as a whole, which is where CLI and flag-wiring regressions surface that every in-process layer would miss. Reach for it when a change could break how the command-line program behaves as a program.

### Timing-tagged tests

Wall-clock-sensitive tests (the `-rate` limiter, the time-based matcher) sit behind the `timing` build tag so they don't make the default suite flaky. They use wide margins (hundreds of milliseconds) so the gate stays stable. Run them with `go test -tags=timing ./...`; CI runs them as a separate `timing` job.

## Which layer does my test belong in?

| Your change | Test layer |
| --- | --- |
| A pure function, parser, or data structure | Unit test in that package (property test if it has an invariant over a wide input space) |
| Anything visible in `-h`, flag parsing, or config precedence | Characterization golden (regenerate + commit) |
| What a scan matches/filters/recurses on, against realistic responses | Integration test (`test/integration`, mock target) |
| Anything involving argv or the real binary's output | End-to-end (`test/e2e`) |
| Rate limiting or time-based behavior | Timing-tagged test (`-tags=timing`) |
| A concurrency invariant (shared state a goroutine touches) | A `-race` test that genuinely interleaves the calls |

When in doubt, test at the lowest layer that can actually observe your change. A unit test that can see the bug is worth more than an integration test that reproduces it slowly.

## See also

- [Contributing](Contributing) - the architecture map and package layout
- [Flags and help declaration](Contributing-Flags-and-Help) - the flag system, and the registration test that guards it
