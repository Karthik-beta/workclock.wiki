**Is workclock affiliated with businesstimedelta?**
No. It is an independent project that ports businesstimedelta's tests (MIT, © Sebastiaan Boer) and mirrors its API in `workclock.compat`.

**Do I need a Rust toolchain to install the Python or npm package?**
No. PyPI ships prebuilt abi3 wheels for Python 3.9 and later, and npm ships WebAssembly.

**Which versions are supported?**
Rust 1.85 and later, Python 3.9 and later, and Node.js 22 and later. In browsers, use a bundler (Vite, webpack, Rollup, esbuild) or import `workclock/web` and `await init()`.

**Where does the time zone data come from?**
On Linux and macOS, the Rust crate and the Python package read the system's IANA database. On Windows they use a copy bundled with [jiff](https://github.com/BurntSushi/jiff), and the npm package always bundles it. Results can differ between machines only when their databases disagree about a zone's history or future.

**Why does the typed Python API reject naive datetimes?**
A naive datetime does not say which instant it means, and guessing is how off-by-an-hour bugs start. `workclock.compat` keeps businesstimedelta's behaviour of treating them as UTC.

**Can a call hang?**
No. A schedule without working time fails when it is built, and every search gives up after 366 days, plus seven days per holiday date, without working time.

**How fast is it?**
See [[Benchmarks]].
