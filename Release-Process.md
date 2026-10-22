Releases are cut by pushing a `vX.Y.Z` tag. One workflow publishes the same version to crates.io, PyPI (after a TestPyPI run behind a manual approval) and npm, using trusted publishing where the registry supports it. A smoke job then installs the release with `uv pip install workclock`.

The step-by-step process is documented with the first release (milestone M8).
