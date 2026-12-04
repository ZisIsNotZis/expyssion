# Frozen v1 verification receipt

This receipt covers the frozen v1 release on the tested host, not a platform or Python compatibility matrix. The previous v1 checkout (`5871dca`) did not declare NumPy, which the interop test imports. NumPy 2.5.5 is now in the `dev` group; the Python requirement remains `>=3.12`, the runtime dependency declaration is unchanged, and the lock preserves all prior third-party versions, registry sources and artifact hashes.

## Dependency update: pre-publication checks

In a fresh project virtual environment on Linux x86-64 with CPython 3.12.16 and uv 0.13.9:

| Command | Observed result |
| --- | --- |
| `uv sync --locked --group dev` | Succeeded; installed the project and locked dependencies, including greenlet 3.5.5, pytest 9.1.1 and NumPy 2.5.5. |
| `uv run --locked expy tests/programs/febonacci.expy` | Exit 0; stdout was exactly `55` followed by a newline. |
| `uv run --locked pytest -q -p no:cacheprovider tests/test_semantics.py::test_numpy_import_and_attribute_call` | Exit 0; one test passed. |

The virtual environment started empty, but the uv cache was seeded with lock-selected dependencies and existing Hatchling 1.33.0 and build dependencies from the same Tsinghua mirror recorded in `uv.lock`. The check used `UV_DEFAULT_INDEX=https://pypi.tuna.tsinghua.edu.cn/simple` and `UV_OFFLINE=1`, with no interpreter download. This receipt does not establish cold-cache build reproducibility: build tooling is unchanged and not pinned by this fix.

## Public full-suite acceptance

An anonymous fresh clone of the public default branch (`master`) produced [commit `5ec456a`](https://github.com/ZisIsNotZis/expyssion/commit/5ec456a366d4776cc30b88bd727897ce6a2b481a). In a new isolated project virtual environment, `uv sync --locked --group dev` succeeded, then the exact README command `uv run --locked pytest` (no extra pytest flags) collected 95 tests and exited 0: **95 passed in 1.26s**, with no warnings reported.

The host was Ubuntu on Linux x86-64 (WSL2), with CPython 3.12.16, uv 0.13.9, pytest 9.1.1, pluggy 1.6.0, greenlet 3.5.5 and NumPy 2.5.5. The run used the same preseeded Tsinghua cache offline, with `UV_LINK_MODE=copy` and a Linux `tmpfs` for `TMPDIR`. A separate attempt with `TMPDIR` on the Windows-mounted drive failed during pytest output capture (`FileNotFoundError`) before any tests ran. This verifies the current Linux host setup, not cold-cache installs, other platforms, or other Python versions. The Python requirement remains `>=3.12`; backward-compatibility work remains deferred.
