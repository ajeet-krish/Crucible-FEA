# Changelog

All notable changes to the CrucibleFEA product are documented here. Schema and
CLI contract versions are tracked separately in `crucible capabilities`.

## [1.0.0]

### Added
- Standalone product repository extracted from the Crucible-FEA case-study
  project, with CMake install, export and package configuration.
- `crucible` CLI commands: `version`, `capabilities`, `inspect`, `validate`,
  `plan`, `run`, `result`, `report`, `batch`, `mcp`, plus `list` and `bench`.
- Versioned schema v1 job and result contract with compact JSON output,
  structured errors with hints, and stable exit codes 0 to 8.
- Capability registry with command, analysis maturity (`stable`, `experimental`,
  `planned`), checks, plots, metrics, explanation sections, verdicts and
  generated MCP tool schemas.
- Fail-closed mandatory verification bundle and verdicts (`verified`,
  `usable_with_caveats`, `failed`) with exit code 8 and error code
  `verification_failed`. Thresholds are solver-owned and may only be tightened.
- Resource safety: profile budgets (`eco`, `balanced`, `max`), thread cap,
  per-job memory estimate and preflight, wall-time deadline, cancellation,
  process-per-job batch with total thread and memory admission and RSS watchdog.
- Solver fixes: linear-time IC(0) backward solve, allocation-free Block Jacobi
  apply, workspace-reusing CG, deterministic per-thread triplet assembly,
  single-pass COO to CSR conversion, and mesh JSON loader rewritten on the
  JSON DOM parser.
- Deterministic structured explanation with 15 sections covering intent, inputs,
  units, assumptions, method, results and extreme locations, verification, not
  checked, prohibited conclusions, acceptance outcome, caveats, sensitivity,
  next steps, plots and reproduction.
- Reproducibility manifest with SHA-256 job and mesh hashes, material hash,
  V&V pack id, CLI and schema versions, build id, command, resources, platform
  and deterministic engineering `fields_hash`. Drift detection in `result`,
  `report` and rendered reports.
- Built-in PNG plot set and Markdown plus self-contained HTML report rendered
  by the C++ binary with no external plotting runtime. Static 2D/3D contours,
  deformed shapes, principal stress vectors and boundary/load symbols; modal
  mode shapes with frequencies; thermal temperature contours and flux vectors.
- Generated stdio MCP wrapper with tools and input schemas sourced from the
  capability registry.
- 104 Google Test checks, four example jobs, small example mesh, resource
  baseline and lean Ubuntu/macOS CI.

### Known limitations
- Inputs are SI only in v1; declared non-SI unit conversion is planned.
- Acceptance criteria and the check command, progress events and status file,
  convergence study command and V&V artifact packs are planned P1.
- Transient dynamics, nonlinear, contact, buckling, plasticity, adaptive
  refinement and thermoelastic capabilities remain project drivers in the
  companion studies repository and are declared planned in the registry.
- No GPU or WASM solving and no in-process concurrent solves.
