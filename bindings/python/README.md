# Biological rhythms dataset: Python bindings

Python bindings for [biological-rhythms-dataset](https://github.com/chethandvg/biological-rhythms-dataset), built from the Rust core with PyO3 and maturin. Function names and results are identical to the Rust crate; the shared golden vectors check it in CI.

```bash
pip install biological-rhythms-dataset
```

Wheels are published for Linux (x86-64 and arm64, glibc 2.17 or later), macOS (Intel and Apple silicon) and Windows (x86-64), for CPython 3.10 or later. On any other platform or interpreter (PyPy, free-threaded CPython) pip builds the source package, which needs a Rust toolchain; those builds are not tested.

**Licence.** The code is under the PolyForm Noncommercial License 1.0.0 ([LICENSE](https://github.com/chethandvg/biological-rhythms-dataset/blob/main/LICENSE)). The records built into this package are data under CC BY-NC 4.0 ([LICENSES/CC-BY-NC-4.0.txt](https://github.com/chethandvg/biological-rhythms-dataset/blob/main/LICENSES/CC-BY-NC-4.0.txt)). Both texts are in the package, as `LICENSE` and `LICENSE-CC-BY-NC-4.0.txt`.
