# Architecture Decision Records

Authoritative record of architectural and governance decisions for `engineering-conventions`. Read relevant ADRs before modifying a subsystem; never silently contradict an accepted decision.

## ADR Index

| ADR | Title | Status |
|---|---|---|
| [ADR-0001](0001-two-repo-boundary.md) | Two-repository boundary with `ci-gates` | Accepted |
| [ADR-0002](0002-three-layer-monorepo-architecture.md) | Three-layer monorepo architecture | Accepted |
| [ADR-0003](0003-progressive-disclosure-skill-granularity.md) | Progressive-disclosure skill granularity and open standard | Accepted |
| [ADR-0004](0004-cross-vendor-skill-mounting.md) | Cross-vendor skill mounting via `.agents/skills/` and `.claude/skills/` | Accepted |
| [ADR-0005](0005-manifest-and-profile-driven-installation.md) | Manifest- and profile-driven installation | Accepted |
| [ADR-0006](0006-runner-agnostic-task-contract.md) | Runner-agnostic semantic task contract | Accepted |
| [ADR-0007](0007-self-validation-and-repository-governance.md) | Self-validation and repository governance | Accepted |

## Open Decisions

| # | Decision | Options / Notes | Target Milestone |
|---|---|---|---|
| `OD-1` | Canonical task runner for this repository | `mise` (matches `ci-gates`/`LyricFind`, not currently installed in this environment), `taskfile`, or `makefile`; blocks adding `lefthook.yaml` and CI workflow | M0 / M5 |
| `OD-2` | Repository name alignment | Local folder and report use `engineering-conventions`; `origin` remote is `richardmoalic/agents-conventions.git` | M0 |
| `OD-3` | Open-source / usage `LICENSE` | Select license (e.g., MIT, Apache-2.0, or private/unlicensed) before public distribution | M0 |
| `OD-4` | Cross-machine `.agents/skills/` symlink strategy | Relative symlinks (vendored/submoduled clone) vs. documented local clone path and re-run installer command | M4 |

## Known Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Committed `.agents/skills/` symlinks break across contributor machines | High | Medium | Design relative-symlink or documented local-clone re-run handling in `scripts/install.sh` (see `OD-4`, [ADR-0004](0004-cross-vendor-skill-mounting.md)) |
| Runner- or stack-specific syntax leaks into `skills/core/` | Medium | High | Keep semantic names in core skills; review PRs against [ADR-0006](0006-runner-agnostic-task-contract.md) and PR checklist |
| Drift between `manifest.json`, `profiles/*.yaml`, and files on disk | High | Medium | Add deterministic bidirectional CI validation check in M5 ([ADR-0007](0007-self-validation-and-repository-governance.md)) |
| Over-mounting unused stack skills inflates agent context and causes false activations | Medium | Medium | Require profile-based mounting via `scripts/install.sh`; never bulk-symlink `skills/stacks/` ([ADR-0005](0005-manifest-and-profile-driven-installation.md)) |
| `templates/` mistakenly loaded as agent skills | Low | Medium | Keep `templates/` strictly outside `skills/` and enforce separation in `install.sh` and CI validation ([ADR-0002](0002-three-layer-monorepo-architecture.md)) |
| Installer accidentally overwrites customized consumer configs | Medium | High | Default to non-destructive copy-once mode requiring explicit opt-in to overwrite ([ADR-0005](0005-manifest-and-profile-driven-installation.md)) |

## Status Lifecycle

- **Proposed** — under review; not yet binding
- **Accepted** — authoritative; changes require an amendment or superseding ADR
- **Superseded** — replaced by a newer ADR (linked from header)
- **Deprecated** — no longer applicable
