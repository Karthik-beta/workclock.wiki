A summary of [ROADMAP.md](https://github.com/Karthik-beta/workclock/blob/main/ROADMAP.md), which is the source of truth. Plans change; the [CHANGELOG](https://github.com/Karthik-beta/workclock/blob/main/CHANGELOG.md) records what shipped.

The cross-language contract is a first-class part of the project: a stable C ABI (`workclock.h`) that takes a schedule as JSON and returns JSON. Every new language binding wraps it, and every binding replays the same conformance stream.

## 0.5: migration

- Drop-in modules for dayjs-business-time and moment-business-days, and `workclock.compat.business_duration` for Python.
- `status(t)`: open with the time it closes, or closed with the time it opens.
- The cross-language contract: the C ABI, written up in `spec/contract-v1.md`. The schedule format in `tests/fixtures/README.md` becomes public as spec version 1.
- A published conformance suite: the shared fixtures flattened into one JSON Lines stream, and a checker that requires byte-identical transcripts across languages.
- Recurring holiday rules and schedule algebra's combined schedules in the schedule format, so both are part of spec version 1.
- Differential tests against each drop-in's original test suite, and tests under unusual host time zones.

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
