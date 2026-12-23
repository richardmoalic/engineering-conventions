# Product Requirements Document — `engineering-conventions`

| Field | Value |
|---|---|
| **Status** | Draft (Bootstrap) |
| **Version** | `0.1.0` |
| **Date** | `2026-12-23` |
| **Target Release** | `v1.0.0` (M1-M5 complete) |
| **ADRs** | [.agent/decisions/README.md](../.agent/decisions/README.md) |
| **Owner** | `richardmoalic` |

## 1. Executive Summary

`engineering-conventions` is a layered monorepo that packages proven, cross-stack engineering conventions as progressive-disclosure AI agent skills (`SKILL.md`), copy-once starter templates, task-runner adapters, and composable YAML profiles installed via a single script. Derived from analyzing three distinct repositories (`ci-gates`, `ci-gates-fixtures`, and `LyricFind`), it separates language-agnostic rules from framework/language specifics and runner syntax so teams and coding agents can adopt only the conventions relevant to a given project without copy-paste drift, context bloat, or coupling to executable CI infrastructure.

## 2. Problem & Context

The same disciplined engineering practices—reproducible tool versioning, short-lived branches, thin router hooks, numbered ADRs, ratcheting test/mutation gates, secret scanning, immutable pinning, and human-gated PR review—repeatedly reappear across repositories in different languages (Bash/YAML, JSON/docs, TypeScript/React). Without a central, composable distribution mechanism, teams pay recurring friction when bootstrapping new projects or onboarding coding agents.

| Problem | Impact |
|---|---|
| Conventions live implicitly inside individual repos | New projects miss critical guardrails or copy stale, diverging versions |
| Monolithic instruction files overload agent context | Agents ignore rules, hallucinate exceptions, or activate irrelevant stack guidance |
| Stack and runner syntax leak into core rules | Language-agnostic standards cannot be reused across `mise`, `make`, and `task` or PHP/TS/Docker |
| Skill updates mix with executable CI releases | Doc or skill edits trigger unnecessary CI platform releases, fixture runs, and trust reviews |
| Manual setup is inconsistent across AI tools | Cross-vendor `.agents/skills/` and Claude Code `.claude/skills/` fall out of sync |

## 3. Goals & Success Metrics

### 3.1 Goals

| ID | Goal | Outcome |
|---|---|---|
| `G1` | Extract reusable, language-agnostic conventions | 18 focused core skills cover bootstrap through release and governance |
| `G2` | Eliminate cross-layer coupling | Core skills, stack skills, runner adapters, and templates evolve cleanly in separate directories |
| `G3` | Enable fast, low-risk iteration | Conventions evolve independently of `ci-gates` executable CI pipelines and signed releases |
| `G4` | Provide one-command composable onboarding | A YAML profile mounts only the active skill layers and copies starter templates non-destructively |
| `G5` | Prevent catalog and format drift automatically | Machine-validated registry, profile resolution, and `SKILL.md` frontmatter gates block regressions |
| `G6` | Support progressive disclosure across agent vendors | Narrow skills follow the Agent Skills open standard and work in cross-vendor and Claude Code setups |

### 3.2 Success Metrics

| Metric | Target |
|---|---|
| Core skills extracted and published in `skills/core/` | `18` skills across 5 adoption waves |
| `SKILL.md` frontmatter validation compliance | `100%` (`name` matches dir, lowercase+hyphens, `<= 64` chars, non-empty `description`) |
| Runner- or stack-specific syntax leaking into `skills/core/` | `0` occurrences |
| `manifest.json` <-> filesystem <-> `profiles/*.yaml` drift | `0` unresolved or orphaned entries in CI |
| Destructive overwrites by `scripts/install.sh` default mode | `0` (existing consumer files preserved unless opted in) |
| Longest core skill `name` length | `<= 30` chars (well below the 64-char standard limit) |
| Time to bootstrap conventions into a target project via profile | `1` command (`./scripts/install.sh <profile> <path>`) |
| Unused stack skills mounted into a consumer project | `0` (profile selects active layers only) |

## 4. Target Users & Consumers

- **Repository maintainer:** authors, refines, and versions skills, templates, runner adapters, and profiles in one monorepo.
- **Project developer:** selects a profile (or composes one) to bootstrap a new or brownfield project and re-runs the installer to pick up updates.
- **AI coding agent:** discovers concise `SKILL.md` metadata and loads only the exact convention needed for the active task via progressive disclosure.

## 5. Functional Requirements

Priority key: **M** = Must, **S** = Should, **C** = Could.

### 5.1 Layered Monorepo & Skill Format (`FR`)

| ID | Requirement | Priority |
|---|---|---|
| `FR-1` | Organize skills into three explicit layers: `skills/core/`, `skills/stacks/<stack>/`, and `skills/runners/<runner>/`. | **M** |
| `FR-2` | Store copy-once starter files under `templates/{common,stacks,runners}/` and never load them as agent skills. | **M** |
| `FR-3` | Store composable YAML recipes under `profiles/` and a top-level registry at `manifest.json` (`schema_version: 1`). | **M** |
| `FR-4` | Enforce one convention per `SKILL.md`; avoid merging unrelated rules into a single skill. | **M** |
| `FR-5` | Every `SKILL.md` includes YAML frontmatter with `name` (matching parent dir, lowercase + hyphens, `<= 64` chars) and non-empty `description`. | **M** |
| `FR-6` | Keep `skills/core/` strictly free of framework details, domain APIs, hardcoded tool versions, repo URLs, tokens, key fingerprints, and runner-specific syntax. | **M** |
| `FR-7` | Allow optional `references/` or `templates/` subdirectories inside individual skills without breaking discovery. | **S** |
| `FR-8` | Keep third-party tool names in `skills/core/` framed strictly as reference implementations with adaptation tables for alternatives. | **S** |

### 5.2 Core Skill Catalog (`CS`)

All 18 core skills belong to `skills/core/` and are adopted in five recommended waves:

| ID | Wave | Skill | Scope | Priority |
|---|---|---|---|---|
| `CS-1` | 1 | `repo-bootstrap-config` | `.gitignore`, `.gitattributes`, spell-check config, skeleton | **M** |
| `CS-2` | 1 | `tool-versioning` | Multi-layer single source of truth, lockfiles, drift checks, run manifests | **M** |
| `CS-3` | 1 | `agents-and-docs-architecture` | `AGENTS.md`, `docs/` index, technical traps, skill-candidates loop | **M** |
| `CS-4` | 1 | `project-prd` | Scoped `docs/PRD.md` separating what/why from how/when | **M** |
| `CS-5` | 1 | `architecture-decision-records` | Numbered `.agent/decisions/` ADRs, lifecycle, risks, open decisions | **M** |
| `CS-6` | 2 | `short-lived-branches` | Trunk-based `<type>/<kebab-slug>` branches, PR-only, human review | **M** |
| `CS-7` | 2 | `branch-task-tracking` | `.agent/branches/<slug>.md` history snapshots and capped `TODO.md` | **M** |
| `CS-8` | 2 | `git-hooks-and-commits` | Conventional Commits, signed commits, router-only hooks with tests | **M** |
| `CS-9` | 2 | `pr-review-and-agent-guardrails` | PR template, read-only review agents, agent lifecycle rules | **M** |
| `CS-10` | 3 | `task-contract` | Language-agnostic `ci:*` task contract and early `contract-check` | **M** |
| `CS-11` | 3 | `testing-and-coverage-gates` | Deterministic layered testing, E2E, optional UI checks, ratcheting floors | **M** |
| `CS-12` | 3 | `mutation-testing` | Dual-mode full vs. diff-scoped PR mutation testing and triage discipline | **M** |
| `CS-13` | 4 | `secret-scanning` | Redacted single-task staged and commit-range/HEAD secret scanning | **M** |
| `CS-14` | 4 | `immutable-pinning` | Full-SHA/digest pinning and `curl\|sh` bans with automated lint gates | **M** |
| `CS-15` | 4 | `ci-workflow-hardening` | Least privilege, permission profiles, timeouts, safe secret handling | **M** |
| `CS-16` | 4 | `gate-self-testing` | Fake binaries, positive/negative fixtures, shebang lint, manifest E2E | **M** |
| `CS-17` | 5 | `supply-chain-security` | Dual SBOMs, scrubbed vuln/VEX gates, signing, digest promotion | **M** |
| `CS-18` | 5 | `release-management` | Manual signed semver releases, moving major tags, recovery rules | **M** |

### 5.3 Stacks, Runners, Templates & Profiles (`SR`)

| ID | Requirement | Priority |
|---|---|---|
| `SR-1` | Provide runner adapter skills for `mise`, `makefile`, and `taskfile` mapping semantic capabilities (`build`, `test`, `lint`, `mutation`, `secret-scan`, `ci:*`) to runner syntax. | **M** |
| `SR-2` | Provide starter common templates (`templates/common/`) covering `.editorconfig`, `.gitattributes`, `_typos.toml`, and PRD/ADR templates. | **M** |
| `SR-3` | Provide runner starter templates under `templates/runners/` (`Makefile`, `Taskfile.yml`, `mise.toml`, `lefthook.yaml`). | **S** |
| `SR-4` | Deliver initial stack support for `php-symfony` (`symfony-architecture`, `symfony-testing`, and stack templates) paired with `profiles/symfony-taskfile.yaml`. | **S** |
| `SR-5` | Reserve `skills/stacks/ts-react/` and `skills/stacks/docker/` slots for future stack-specific conventions. | **C** |
| `SR-6` | Support profile syntax selecting `core: all` or an explicit list of core skills alongside chosen `stacks`, `runners`, and `templates`. | **M** |

### 5.4 Installer & Mounting (`IN`)

| ID | Requirement | Priority |
|---|---|---|
| `IN-1` | Provide `./scripts/install.sh <profile> <target-path>` to read a YAML profile, mount skills, and copy templates. | **M** |
| `IN-2` | Create per-skill symlinks under `.agents/skills/` (cross-vendor standard, committed) and `.claude/skills/` (Claude Code bridge, gitignored). | **M** |
| `IN-3` | Mount only skills declared in the selected profile; never mount unused stack or runner skills. | **M** |
| `IN-4` | Copy starter templates once without overwriting existing target files unless explicitly requested. | **M** |
| `IN-5` | Handle symlink portability explicitly (relative symlinks for vendored/submoduled setups or documented local-clone re-run behavior). | **S** |
| `IN-6` | Support idempotent re-runs so projects can safely pull newly added conventions by re-running the installer. | **M** |

### 5.5 Validation & Repository Quality (`VR`)

| ID | Requirement | Priority |
|---|---|---|
| `VR-1` | Validate that every skill directory contains a `SKILL.md` with valid `name` and non-empty `description`. | **M** |
| `VR-2` | Validate bidirectional consistency between `manifest.json` and all skills, templates, and profiles on disk. | **M** |
| `VR-3` | Validate that every reference inside `profiles/*.yaml` resolves to a registered entry in `manifest.json`. | **M** |
| `VR-4` | Lint shell scripts (including extensionless scripts via shebang discovery) with `shellcheck` and test `install.sh` plus validators with positive and negative fixtures. | **M** |
| `VR-5` | Enforce Conventional Commits (`cog.toml`), spell-checking (`_typos.toml`), and redacted secret scanning (`gitleaks`) on repository changes. | **M** |
| `VR-6` | Enforce least-privilege CI defaults (`permissions: {}`, full-SHA action pins, `persist-credentials: false`, explicit timeouts) once workflows are introduced. | **M** |

### 5.6 Governance, Documentation & Adoption (`DG`)

| ID | Requirement | Priority |
|---|---|---|
| `DG-1` | Anchor repository navigation in `AGENTS.md` with scope summary, ADR index, rules, commands, traps, and agent lifecycle checklist. | **M** |
| `DG-2` | Track architectural trade-offs as numbered ADRs under `.agent/decisions/` alongside an open-decisions table and known-risk register. | **M** |
| `DG-3` | Track active branch scope, checks, and history snapshots in `.agent/branches/<branch-slug>.md` and keep root `TODO.md` under 80 lines. | **M** |
| `DG-4` | Ship a standardized `.github/pull_request_template.md` verifying Conventional Commits, layer separation, validation checks, and explicit review. | **M** |
| `DG-5` | Support a lightweight skill-candidates loop (`.agent/skill-candidates.md`) to graduate repeated manual sequences into reusable skills or runbooks. | **S** |
| `DG-6` | Provide a concise contributing guide explaining how to add a new skill, stack, runner adapter, template, or profile without duplicating rules. | **S** |
| `DG-7` | Recommend incremental 5-wave adoption for greenfield and brownfield repositories so teams avoid adopting all 18 core skills at once. | **S** |

### 5.7 Core-Layer Exclusion Boundaries

Items excluded from `skills/core/` to maintain cross-stack portability (stack-specific details belong in `skills/stacks/` when applicable):

| Excluded Category | Examples | Destination |
|---|---|---|
| UI & framework specifics | React 19, Vite, TanStack Query, CSS Modules, `jsdom`, 320px/44px CSS rules | `skills/stacks/ts-react/` (future) or optional notes |
| Domain & product APIs | `lyrics.ovh`, Deezer `/suggest`, URL/image sanitizers specific to one app | Consumer repositories only |
| Concrete versions & secrets | `node = "24.12.0"`, `pnpm = "12.15.0"`, repo slugs, tokens, SSH key fingerprints | Consumer manifests / `ci-gates` |
| Concrete fixture schemas | `schema_version == 2` manifests, specific 8-job CI matrices | `ci-gates` / `ci-gates-fixtures` |
| Runner command syntax | `./bin/mise run ...`, `make ...`, `task ...` | `skills/runners/{mise,makefile,taskfile}/` |

## 6. Non-Functional Requirements (`NFR`)

| ID | Requirement | Priority |
|---|---|---|
| `NFR-1` | **Portability:** Core skills and installer scripts operate cleanly on Linux and macOS without proprietary vendor lock-in. | **M** |
| `NFR-2` | **Determinism:** Profile resolution and validation checks return identical pass/fail results locally and in CI with no live network calls. | **M** |
| `NFR-3` | **Actionable failures:** Validators and `install.sh` report the exact missing file, invalid field, or unresolved profile entry and exit non-zero. | **M** |
| `NFR-4` | **Low context overhead:** Concise frontmatter descriptions keep baseline agent token overhead small while guiding accurate on-demand loading. | **S** |
| `NFR-5` | **Low maintenance coupling:** Editing a skill or template never requires modifying `ci-gates` or triggering downstream platform releases. | **M** |
| `NFR-6` | **Auditability:** Every architectural decision, scope boundary, and skill update is reviewed via pull request with signed Conventional Commits. | **M** |

### 6.1 Release Readiness Criteria (`v1.0.0`)

| Criterion | Verification Method |
|---|---|
| All 18 core skills present with valid frontmatter | Automated frontmatter validator exits `0` |
| All 3 runner adapters (`mise`, `makefile`, `taskfile`) published | Directory and `manifest.json` presence check |
| `manifest.json` and `profiles/*.yaml` fully synchronized | Bidirectional consistency validator passes with zero drift |
| `scripts/install.sh` handles mounting, idempotency, and non-overwrite | Automated positive and negative test suite exits `0` |
| Shell scripts lint cleanly, including extensionless scripts | Shebang-based `shellcheck` pass exits `0` |
| Repository hygiene, secret scan, and commit checks pass | `typos`, `gitleaks`, and `cog check` pass in CI |
| At least one consumer pilot installs cleanly from a profile | End-to-end profile installation verification recorded |

## 7. Non-Goals / Out of Scope

- **Executable CI pipelines and security gates:** Reusable GitHub Actions workflows, SBOM generation, Trivy/OpenVEX scanning, Cosign/SLSA attestation, and release signing remain in `ci-gates`.
- **Automatic runtime installation:** This repository does not install application runtimes, Docker engines, or language package managers onto developer machines.
- **Template auto-loading as skills:** Files in `templates/` are copy-once scaffolds and must never be symlinked into `.agents/skills/` or `.claude/skills/`.
- **Silent file overwrites:** `scripts/install.sh` must never clobber existing project config files without explicit user opt-in.
- **Centralized enforcement of consumer repos:** Consumer repositories own their own CI schedules, thresholds, waivers, and merge approvals.
- **Specific domain/business logic:** Product APIs, UI frameworks, credentials, SSH fingerprints, and concrete fixture schemas are excluded from `skills/core/`.
- **Autonomous merging:** AI agents must never self-merge pull requests or weaken validation/security gates.

## 8. Assumptions & Dependencies

- Target consumer repositories adopt the Agent Skills open standard (`.agents/skills/`), optionally alongside Claude Code (`.claude/skills/`).
- `ci-gates` remains the separate upstream repository for reusable CI workflows, supply-chain security gates, and pinned shared tool baselines.
- Maintainers and contributors follow trunk-based development with signed Conventional Commits and explicit human review before merging PRs.
- Open repository decisions (canonical repo task runner, repo naming alignment between `engineering-conventions` and `agents-conventions`, `LICENSE`, and cross-machine symlink strategy) are tracked in [.agent/decisions/README.md](../.agent/decisions/README.md#open-decisions).
- Active risks and mitigations (broken committed symlinks, runner syntax leaking into core skills, manifest/profile drift, over-mounting, template leakage, and accidental overwrites) are tracked in [.agent/decisions/README.md](../.agent/decisions/README.md#known-risks).

## 9. Source Evidence

This product scope synthesizes recurring patterns validated across three distinct repositories:

| Source Repository | Primary Stack | Key Patterns Contributed |
|---|---|---|
| `ci-gates` | Bash, YAML, GitHub Actions, Docker | Tool versioning, task contract, secret scanning, immutable pinning, CI hardening, supply-chain security, release management, gate self-testing |
| `ci-gates-fixtures` | Metadata JSON, YAML, docs | Branch-per-fixture manifest verification, child ADR linking, `docs/README.md` indexing |
| `LyricFind` | TypeScript, React, Vite, `pnpm` | Solo review policy, ratcheting coverage floors, dual-mode diff-scoped mutation testing, thin consumer CI |

## 10. Cross-References

- **Architecture decisions, open decisions & risks:** [.agent/decisions/README.md](../.agent/decisions/README.md)
- **Repository operating rules & agent map:** [../AGENTS.md](../AGENTS.md)
- **Milestones & active backlog:** [../TODO.md](../TODO.md)
- **Active bootstrap branch checklist:** [../.agent/branches/chore-bootstrap.md](../.agent/branches/chore-bootstrap.md)
- **Documentation index:** [README.md](README.md)
