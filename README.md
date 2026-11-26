# Proof artifacts for pandas PR #72372

Orphan branch hosting terminal-evidence PNGs referenced from
[pandas-dev/pandas#72372](https://github.com/pandas-dev/pandas/pull/72372)
(fix for [pandas-dev/pandas#48188](https://github.com/pandas-dev/pandas/issues/48188)).

| File | What it shows |
| --- | --- |
| [`pytest-run.png`](./pytest-run.png) | `pytest pandas/tests/indexing/test_iloc.py::TestILocNamedTuple -v` — **4 passed** against the patched pandas install. |
| [`before.png`](./before.png) | Issue #48188 reproducer run against `upstream/main` — raises `TypeError: Cannot index by location index with a non-integer key`. |
| [`after.png`](./after.png) | Same reproducer run against this PR's HEAD — returns `2`, matching the expected value. |

PNGs are faithful renders of the actual terminal captures. The pre-fix run was
produced by swapping in the exact `pandas/core/indexing.py` from `upstream/main`
(commit `cba083c`) in a side-by-side child process, then restoring the patched
file for the post-fix capture; no other change was made to the install.

Head of the fix: pandas-dev/pandas#72372 at `73713910`.
