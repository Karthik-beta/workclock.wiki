A summary of [ROADMAP.md](https://github.com/Karthik-beta/workclock/blob/main/ROADMAP.md), which is the source of truth. Plans change; the [CHANGELOG](https://github.com/Karthik-beta/workclock/blob/main/CHANGELOG.md) records what shipped.

The cross-language contract is a first-class part of the project: a stable C ABI (`workclock.h`) that takes a schedule as JSON and returns JSON. Every new language binding wraps it, and every binding replays the same conformance stream.

## 0.5: migration

Planned as the highest-quality release so far. Work is tracked in the [0.5.0 milestone](https://github.com/Karthik-beta/workclock/milestone/11).

Features, each decided in an ADR (accepted 2026-12-11):

- Drop-in modules for dayjs-business-time and moment-business-days, and `workclock.compat.business_duration` for Python ([ADR 0019](https://github.com/Karthik-beta/workclock/blob/main/docs/adr/0019-drop-in-compatibility-modules.md)).
- `status(t)`: open with the time it closes, or closed with the time it opens; `next_change` and `previous_change` ([ADR 0023](https://github.com/Karthik-beta/workclock/blob/main/docs/adr/0023-status-and-next-change.md)).
- The cross-language contract: the schedule format in `tests/fixtures/README.md` made public as spec version 1 with a JSON Schema, and a C ABI in a separate `workclock-ffi` crate, written up in `spec/contract-v1.md` ([ADR 0020](https://github.com/Karthik-beta/workclock/blob/main/docs/adr/0020-schedule-format-and-c-abi.md)).
- Recurring holiday rules with observed days ([ADR 0021](https://github.com/Karthik-beta/workclock/blob/main/docs/adr/0021-recurring-holiday-rules.md)) and combined schedules ([ADR 0022](https://github.com/Karthik-beta/workclock/blob/main/docs/adr/0022-combined-schedules.md)), both part of spec version 1.

Quality:

- A published conformance suite: the shared fixtures flattened into one JSON Lines stream, and a checker that requires byte-identical transcripts across languages.
- A corpus of other libraries' DST, overnight and holiday bugs, each with its issue link and workclock's answer.
- Differential tests against each drop-in's original test suite, and tests under unusual host time zones and locales.
- Deeper property, metamorphic and generated cross-binding tests; fuzzing with limits and a CPU-hour log; a mutation-testing baseline.

Release gates, several pulled forward from 1.0: a release candidate on every registry at least a week before 0.5.0; 24 CPU-hours of fuzzing per target on the candidate; no untriaged mutants in new code; `unsafe` only in the FFI crate, under Miri and AddressSanitizer; benchmarks no slower than 0.4.1; a written security review; release files with SLSA Build Level 3 provenance, verified on the candidate ([#319](https://github.com/Karthik-beta/workclock/pull/319)), and the candidate published as a prerelease on every channel ([#320](https://github.com/Karthik-beta/workclock/issues/320)). If the C ABI misses a gate it moves to 0.6, and the gate stays.

## 0.6: languages

Every package wraps the C ABI and passes the full conformance stream on Linux (x86_64 and arm64), macOS (arm64) and Windows (x86_64).

- C and C++ on GitHub Releases; .NET on NuGet; Java and Kotlin on Maven Central; Ruby on RubyGems; PHP on Packagist.
- Go from a separate workclock-go repository, so that no binaries enter the main one.
- Every package carries the core's version number and checks the C ABI version when it loads.

## 0.7: release candidate

No new features: final JavaScript return types and Python array handling, removal of everything deprecated in 0.x, written support policies (Rust MSRV, the minimum version for every language, deprecation), and 1.0 release candidates on every registry.

## 1.0

Freeze the API, the C ABI (version 1) and the JSON contract (spec version 1). The conformance stream passes in full and byte for byte in every language.

## After 1.0

New features in 1.x minor releases: an `Sla` clock, a Polars plugin, `explain` and the schedule algebra operations. R, Swift, Elixir and Dart bindings follow in 1.x releases.
