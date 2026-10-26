Benchmarks compare workclock (Rust, Python and JavaScript) with
businesstimedelta 1.0.1 on three cases, all with one schedule: Europe/London,
Monday to Friday 09:00–17:00, a 12:00–13:00 break and the bank holidays of
England in 2026 and 2027.

- **single:** `between` across 5½ hours on one Tuesday.
- **year:** `between` from 2026-01-01 to 2027-01-01.
- **batch:** `between` for 1,000,000 pairs of up to a week each.

## Results

Medians from
[GitHub Actions run 40265875573](https://github.com/Karthik-beta/workclock/actions/runs/40265875573)
on 2026-10-26, on a GitHub-hosted Ubuntu runner (AMD EPYC 7763, 4 logical
cores, 16 GiB) with Rust 1.99.1, Python 3.15.1 and Node.js 24.21.0:

| Case | Rust | JavaScript | Python | `workclock.compat` | businesstimedelta 1.0.1 |
|---|---|---|---|---|---|
| single | 1.2 µs | 1.78 µs | 3.89 µs | 6.78 µs | 167 µs |
| year | 84.9 µs | 107 µs | 85 µs | 88.1 µs | 50.8 ms |
| batch | 1.95 s | 2.55 s | 2.11 s | 7.91 s | 9.86 min |

The batch row uses `betweenMany` on `Float64Array`s in JavaScript and
`between_many` on NumPy arrays in Python. From Python, workclock is 43× faster
than businesstimedelta on `single`, 600× on `year` and 280× on `batch`.

GitHub's runners don't all have the same CPU. Three runs on 2026-10-26, on AMD
EPYC 7763 and Intel Xeon 8573C runners, differed by about 20% in time, but the
speed-ups over businesstimedelta stayed within about 6%. Compare the speed-ups
rather than raw times.
[benchmarks/RESULTS.md](https://github.com/Karthik-beta/workclock/blob/main/benchmarks/RESULTS.md) lists every variant
with its p95, and the
[Performance section of DESIGN.md](https://github.com/Karthik-beta/workclock/blob/main/DESIGN.md#performance) explains the
numbers.

## Running them

The Benchmarks workflow runs all three suites on GitHub Actions for every `v*`
tag, and anyone with write access can start it from the Actions tab. Its
`businesstimedelta-batch` input adds businesstimedelta's batch case, which
takes about 10 minutes there. The run's summary page shows RESULTS.md, and
its `benchmark-results` artifact holds the file with the raw JSON. The
workflow never commits; RESULTS.md changes through a pull request. The local
commands are in [benchmarks/README.md](https://github.com/Karthik-beta/workclock/blob/main/benchmarks/README.md).

## Instruction counts

CI also counts the instructions each case executes, under Valgrind: Rust with
gungraun and Python with cachegrind. The count repeats from run to run, so the
`instructions` job compares the base and head of every pull request and fails
it if `single` or `year` executes over 3% more instructions. `batch` is only
reported. See
[Instruction counts](https://github.com/Karthik-beta/workclock/blob/main/benchmarks/README.md#instruction-counts)
for the local commands.
