# Contributing to CrucibleFEA

## Development setup

Requirements: CMake 3.15+, C++20 compiler, OpenMP. Eigen3 is optional but
recommended. Google Test is fetched by CMake when tests are enabled.

```sh
cmake -B build
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

Run the example jobs before opening a pull request that changes solver,
verification or report behavior:

```sh
./build/crucible validate examples/jobs/lug_static.json
./build/crucible run examples/jobs/lug_static.json --out build/example_run --overwrite
./build/crucible report build/example_run
```

## Contract and verification rules

- `src/registry.hpp` is authoritative for commands, analyses, maturity, checks,
  plots, explanation sections, verdicts, exit codes, error codes and MCP tools.
  Add or change capabilities there first and update tests.
- Mandatory verification checks and solver-owned thresholds must not be
  disabled or loosened. Jobs may only tighten thresholds. A failed mandatory
  check must return status error, exit code 8, error code `verification_failed`,
  a failed result and no verified claim.
- Do not silently skip mesh elements. Unsupported or skipped element types must
  be recorded and fail validation for stable analyses.
- Schema changes are additive within v1 where possible. Breaking contract
  changes require a schema version bump, registry update, docs and tests.
- Solver console output must not go to stdout in contract commands; use the
  run log.
- Output directories must be published atomically and never overwritten without
  explicit overwrite.
- Keep explanation text deterministic from run facts. Do not add timestamps,
  process ids or random values to engineering output or reports.
- Every generated plot must carry title, units, min/max, deformation scale,
  source field and run name in the image and manifest.
- No external plotting runtime, JSON library or MCP framework dependency. The
  product stays C++20 plus optional Eigen and OpenMP with std-only JSON, hashing,
  PNG and MCP support.
- `capabilities` and `mcp` must validate the registry; tests must cover new
  command, analysis, check, plot and schema declarations.

## Style

- C++: 4-space indentation, K&R braces, no tabs, no trailing whitespace,
  snake_case locals, PascalCase types, SCREAMING_SNAKE_CASE constants,
  `enum class`, `#pragma once`, inline header functions, 4-space indentation.
- Python: standard library where possible, argparse, clear functions.
- No em dashes or dash substitutes in prose, docs or comments.
- Prefer existing helpers and patterns over new abstractions.

## Reporting issues and proposing changes

Include the `crucible capabilities` output, the job JSON and result manifest
summary (not full plot arrays), the exact command and exit code, observed
verdict and failed check ids. For solver accuracy issues, include mesh details
and expected versus observed engineering values with units. For contract or
schema changes, describe the user or agent workflow affected and the backward
compatibility plan.
