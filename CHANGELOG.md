# Changelog

All notable changes to this project are documented here. This project follows
[Semantic Versioning](https://semver.org/).

## [1.0.1] - 2026-12-01

### Fixed
- Offline (non-real-time) simulation no longer sleeps 1 ms per step; it now yields
  with `asyncio.sleep(0)`. The bouncing-ball example (10,950 steps) drops from
  ~12.6 s to ~0.1 s wall time with identical results.
- Replaced mutable default arguments (`{}` / `[]`) in `Automaton`, `_Definition`,
  `_Runtime.activate` and `_Runtime.Context` with `None`, so state can no longer
  leak between instances or runs.
- Restored Python 3.8 compatibility: `_Runtime.Context` used the 3.9+ dict union
  operator (`|`), which raised `TypeError` on 3.8 despite `requires-python >=3.8`.
- Docstring fixes: AMDL now expands to "Automaton Modeling and Description
  Language" to match the paper; typo fixes.

### Removed
- Unused runtime dependencies `lark` and `pyyaml`.

## [1.0.0] - 2026-08-10
- First stable release.
