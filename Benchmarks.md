Benchmarks compare workclock (Rust, Python and JavaScript) with
businesstimedelta 1.0.1 on three cases, all with one schedule: Europe/London,
Monday to Friday 09:00–17:00, a 12:00–13:00 break and the bank holidays of
England in 2026 and 2027.

- **single:** `between` across 5½ hours on one Tuesday.
- **year:** `between` from 2026-01-01 to 2027-01-01.
- **batch:** `between` for 1,000,000 pairs of up to a week each.

## Results

Medians, measured on 2026-10-24 on an Intel i5-8250U laptop (8 logical cores,
24 GiB) running Windows 11, with Rust 1.99.1, Python 3.13.16 and Node.js
26.12.0:

| Case | Rust | JavaScript | Python | `workclock.compat` | businesstimedelta 1.0.1 |
|---|---|---|---|---|---|
| single | 1.67 µs | 2.2 µs | 8.5 µs | 16.1 µs | 385 µs |
| year | 152 µs | 137 µs | 163 µs | 160 µs | 134 ms |
| batch | 3.65 s | 3.04 s | 2.92 s | 16.3 s | 22.5 min |

The batch row uses `betweenMany` on `Float64Array`s in JavaScript and
`between_many` on NumPy arrays in Python.
[benchmarks/RESULTS.md](https://github.com/Karthik-beta/workclock/blob/main/benchmarks/RESULTS.md) lists every variant
with its p95, and the
[Performance section of DESIGN.md](https://github.com/Karthik-beta/workclock/blob/main/DESIGN.md#performance) explains the
numbers.

## Running them

The commands are in [benchmarks/README.md](https://github.com/Karthik-beta/workclock/blob/main/benchmarks/README.md). One
round of the businesstimedelta batch takes about half an hour.
