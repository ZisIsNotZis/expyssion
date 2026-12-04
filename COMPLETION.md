# v1 dependency and first-run verification

This receipt covers the NumPy development dependency and locked quickstart commands only. The previous v1 checkout (`5871dca`) did not declare NumPy, which the interop test imports. NumPy 2.5.5 is now in the `dev` group; the Python requirement remains `>=3.12`, the runtime dependency declaration is unchanged, and the lock preserves all prior third-party versions, registry sources and artifact hashes.

## Pre-publication checks

In a fresh project virtual environment on Linux x86-64 with CPython 3.12.16 and uv 0.13.9:

| Command | Observed result |
| --- | --- |
| `uv sync --locked --group dev` | Succeeded; installed the project and locked dependencies, including greenlet 3.5.5, pytest 9.1.1 and NumPy 2.5.5. |
| `uv run --locked expy tests/programs/febonacci.expy` | Exit 0; stdout was exactly `55` followed by a newline. |
| `uv run --locked pytest -q -p no:cacheprovider tests/test_semantics.py::test_numpy_import_and_attribute_call` | Exit 0; one test passed. |

The virtual environment started empty, but the uv cache was seeded with lock-selected dependencies and existing Hatchling 1.33.0 and build dependencies from the same Tsinghua mirror recorded in `uv.lock`. The check used `UV_DEFAULT_INDEX=https://pypi.tuna.tsinghua.edu.cn/simple` and `UV_OFFLINE=1`, with no interpreter download. This receipt does not establish cold-cache build reproducibility: build tooling is unchanged and not pinned by this fix. It also does not cover a new full-suite run, other platforms or Python versions, or post-publication checkout behavior.
