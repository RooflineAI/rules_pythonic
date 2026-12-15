# roof-mlir and rules_pythonic: adoption decision

**Status:** Decided: not adopting | **Tracking:** OPS-1270 | **Last updated:** 2026-12-15

## TL;DR

roof-mlir will not adopt rules_pythonic, as a replacement or as a gradual
migration. It would remove real plumbing (three Python rule sets, about 300
`gazelle:resolve` lines, the source-vs-wheel split in integration tests), but
it cannot do several things roof-mlir depends on, and two parts of its design
would lower roof-mlir's remote cache hit rate. roof-mlir instead simplifies
its current rule sets and borrows one idea from rules_pythonic: generated
dist-info for first-party source packages.

The analysis compared roof-mlir `main` at `0ad09c9f` (2026-12-15) with
rules_pythonic `main` at `349139d` (2026-04-01). It read code only; no build
was run, so the points marked "inferred" are untested.

## What roof-mlir needs

| roof-mlir needs                                                                                    | rules_pythonic at `349139d`                                                                                                                                                                       |
| -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Wheels cross-built for aarch64 and riscv64 from x86_64                                             | Host platform only. `PythonicInstall` and `PythonicWheel` execute the target-configured interpreter (`test.bzl:54-56, 95`, `package.bzl:87-89, 117`); only uv is `cfg = "exec"` (inferred)        |
| 9 nanobind extension modules and auditwheel-repaired manylinux wheels                              | No `CcInfo` integration and no auditwheel. The `copy_to_directory` pattern is documented, but the smoke test bundles only `.py` files                                                             |
| Gazelle-generated BUILD files: 101 `gazelle:python_root` directives, 328 test targets, 54 packages | No Gazelle support ("BUILD files are maintained manually", CLAUDE.md)                                                                                                                             |
| CI writes the remote cache and developers hit it                                                   | Requires a global `--action_env=UV_CACHE_DIR`, which puts a machine path in the key of every default-environment action, C++ included (prerequisite 1, unfixed)                                   |
| Torch-sized test environments shared between tests                                                 | One install TreeArtifact per test (`test.bzl:68`); each torch test stores and downloads its own tree (prerequisite 2, unfixed)                                                                    |
| Entry points and `importlib.metadata` when tests use sources (7 discovery sites, 54 files)         | Supported since #9, but every first-party `.py` file becomes an install input, so a source edit re-runs the install of every dependent test (prerequisite 3, unfixed)                             |
| A gradual migration                                                                                | No `PyInfo` interop: a `pythonic_test` cannot depend on a `py_library` (DESIGN.md:686). Migration is bottom-up through 54 packages and 48 referenced `*_wheel_lib` targets                        |
| No network in build actions (`--nosandbox_default_allow_network`)                                  | Met: installs use `--no-index`                                                                                                                                                                    |
| A maintained dependency                                                                            | One author, no commit on `main` since 2026-04-01, tags v0.0.2 without releases, not in the BCR. DESIGN.md, TECHNICAL_REFERENCE.md and README disagree with the code in several places (see below) |

Adopting it would mean rewriting about 350 BUILD files and 328 tests, after
first fixing prerequisites 1 to 4 below and adding cross builds, native
extension support and Gazelle generation to rules_pythonic.

## What roof-mlir does instead

These steps address the costs that motivated OPS-1270 within the current
rule sets (rules_python, aspect_rules_py):

1. Verify whether the `rules_python` `single_version_override` is still
   needed (the LLVM overlay now asks for 1.9.0 and "below 2.0"), and align
   the Gazelle plugin.
2. Replace most `gazelle:resolve` lines with `gazelle:resolve_regexp`.
3. Generate dist-info for first-party source libraries from the generated
   `pyproject.toml` only, so integration tests can depend on sources.
4. Replace the single `rules_pycross` use with aspect's `py_unpacked_wheel`
   and drop `rules_pycross`.
5. Check whether the aspect_rules_py patch is still needed, then upgrade
   aspect_rules_py.
6. Optionally, add hashes to the pip locks.

Hermetiq measurements showed that none of the Python steps decides CI wall
time, so this is maintenance work, not a speed project.

## When to revisit

Revisit only if all of the following hold:

- cross builds that select target-platform wheels from an x86_64 host;
- `CcInfo` or `PyInfo` interop, so native extensions and existing
  `py_library` targets can be used during a migration;
- Gazelle generation, or a tested migration script;
- prerequisites 1 and 2 below are fixed and covered by CI;
- active maintenance, a release and a BCR entry (or a documented
  `git_override` story).

## Prerequisites from the 2026-11-25 review

These were the changes rules_pythonic needed before a roof-mlir pilot. None
has landed since; they remain the minimum for a revisit.

| #   | Change                                              | Why it matters for roof-mlir                                                                                   | Priority    |
| --- | --------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | ----------- |
| 1   | Keep the uv cache path out of action keys           | Otherwise adopting the ruleset invalidates the whole IREE/LLVM remote cache and breaks CI→developer cache hits | Blocker     |
| 2   | One install per dependency set, shared by tests     | Torch-using tests would each store and download a 1–2 GB tree (estimate)                                       | Blocker     |
| 3   | Source dist-info must not depend on source files    | Editing one `.py` file re-runs every affected install                                                          | High        |
| 4   | Deterministic install and wheel outputs             | Non-reproducible outputs miss the cache across machines                                                        | High        |
| 5   | Determinism and cache-key tests in CI               | Keeps 1–4 from regressing                                                                                      | Medium      |
| 6   | Gazelle support, BCR/release story, Bazel 8.8 in CI | Migration effort for 328 tests and 54 packages                                                                 | After pilot |

### 1. Keep the uv cache path out of action keys (blocker)

`uv_action_env()` reads `UV_CACHE_DIR` from
`ctx.configuration.default_shell_env` (`pythonic/private/common.bzl:163-166`),
which only `--action_env` populates, and `PythonicInstall` fails without it.
`--action_env` is global: every action that uses the default shell
environment gets the path in its key, including C++ compiles and links.
Introducing it invalidates the remote cache once, and different paths on CI
and developer machines stop all CI→developer hits.

Preferred fix: let `install_packages.py` and `build_wheel.py` find the cache
at execution time relative to the output base, which also keeps it on the
same filesystem for hardlinks. Fallback: a build setting such as
`--@rules_pythonic//:uv_cache_dir`, read only by Pythonic rules; Pythonic
keys then still contain the path.

**Done when:** adding rules_pythonic leaves the digests of non-Pythonic
actions unchanged, and two machines with different cache locations get the
same `PythonicInstall` digest.

### 2. One install per dependency set (blocker)

Each `pythonic_test` declares its own `<name>_packages` TreeArtifact
(`pythonic/private/test.bzl:68`). The output path, and so the action key,
contains the target name, so tests with identical dependencies never share a
cache entry. DESIGN.md assumes "only ~5-10 unique package directories"
(lines 463, 767). Fix it with a shared install target, either an explicit
`pythonic_environment(deps, extras)` rule or a macro that names one install
per distinct dependency set by its hash.

**Done when:** N tests with the same dependency set produce one
`PythonicInstall` action whose digest doesn't depend on the requesting test.

### 3. Source dist-info must not depend on source files (high)

Since #9, source packages' `srcs` are inputs of the install action
(`test.bzl:98`), so that an editable install can produce `METADATA` and
`entry_points.txt`. Generate dist-info in a per-package action whose inputs
are the `pyproject.toml` and the build backend, and put it on `PYTHONPATH`
next to the sources.

**Done when:** editing a first-party `.py` file re-runs no `PythonicInstall`
action.

### 4. Deterministic outputs (high)

- Path-installed wheels record a `file://` sandbox URL in `direct_url.json`
  and `RECORD` (`install_packages.py:301, 315`); normalize them.
- `build_wheel.py` doesn't set `SOURCE_DATE_EPOCH`; set it for `uv build`.
- Keep `.pyc` compilation off, or use `--invalidation-mode unchecked-hash`.

**Done when:** two output bases at different paths yield identical
TreeArtifact and wheel digests.

### 5. Determinism and cache-key tests in CI (medium)

Build `//e2e/smoke/...` in two output bases with different uv cache
locations, compare digests from `--execution_log_compact_file`, then edit one
first-party `.py` file and check that no `PythonicInstall` re-runs.

### 6. After a pilot

Gazelle generation or a migration script, BCR publication or a documented
`git_override`, Bazel 8.8 in CI, and a tested native-extension package.

## Where the docs and the code disagree

Found during the 2026-12-15 review, at `349139d`:

- DESIGN.md and TECHNICAL_REFERENCE.md describe a
  `--@rules_pythonic//pythonic:version` flag and a module extension for
  several Python versions; neither exists (`extensions.bzl` is empty).
- TECHNICAL_REFERENCE.md claims a `tomli` fallback; `install_packages.py:20`
  imports `tomllib`, so the build interpreter must be Python 3.11 or newer.
- DESIGN.md says tests with the same dependencies share an install; the code
  creates one per target.
- DESIGN.md:469 "Edit first-party source → Nothing, 0s" no longer holds
  after #9.
- README:96-100 says installs use `--no-deps` and never resolve; filtered
  mode (#8) resolves offline against the wheel pool.
- The docs name rules_uv; the code pins uv 0.8.12 through rules_multitool.
- README:119 shows `bazel_dep(name = "rules_pythonic", version = "0.0.2")`,
  which does not resolve without an override.
- `pythonic_package` `data` is not passed to the `.wheel` target
  (`package.bzl:231-240`).
