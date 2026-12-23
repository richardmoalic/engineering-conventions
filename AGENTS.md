# AGENTS.md

Entry map and operating rules for AI coding agents and human contributors working in `engineering-conventions`.

## 1. Overview & Core Principles

`engineering-conventions` distributes reusable engineering conventions as progressive-disclosure Agent Skills (`SKILL.md`), copy-once starter templates, runner adapters, and composable YAML profiles.

| Principle | Meaning |
|---|---|
| Single source of truth | Every convention, registry entry, and profile reference lives in one authoritative place |
| Layered separation | Core skills stay language- and runner-agnostic; stack and runner details live in dedicated layers |
| Progressive disclosure | One narrow convention per skill so agents load only what the active task needs |
| Anti-drift verification | Deterministic validation checks prove skills, manifest, and profiles stay consistent |
| Explicit human authority | Agents leave PRs open for review, never self-merge, and never weaken gates |

## 2. Scope

Full requirements live in [docs/PRD.md](docs/PRD.md).

- **In scope:** Core/stack/runner skills (`SKILL.md`), copy-once `templates/`, `profiles/*.yaml`, `manifest.json`, `scripts/install.sh`, validation scripts/tests, and supporting docs/ADRs.
- **Out of scope (stop and confirm before doing any of these):**
  - Hosting reusable CI/CD security pipelines, SBOM/Trivy/OpenVEX gates, or Cosign/SLSA signing (owned by `ci-gates`).
  - Hardcoding project-specific tool versions, repo URLs, tokens, SSH key fingerprints, or domain APIs in `skills/core/`.
  - Auto-loading `templates/` as agent skills.
  - Overwriting existing consumer files during template installation without explicit opt-in.
  - Self-merging PRs or weakening validation/security gates.

## 3. ADR Index

Authoritative records live in [.agent/decisions/README.md](.agent/decisions/README.md). Keep this table synchronized.

| ADR | Title | Status |
|---|---|---|
| [ADR-0001](.agent/decisions/0001-two-repo-boundary.md) | Two-repository boundary with `ci-gates` | Accepted |
| [ADR-0002](.agent/decisions/0002-three-layer-monorepo-architecture.md) | Three-layer monorepo architecture | Accepted |
| [ADR-0003](.agent/decisions/0003-progressive-disclosure-skill-granularity.md) | Progressive-disclosure skill granularity and open standard | Accepted |
| [ADR-0004](.agent/decisions/0004-cross-vendor-skill-mounting.md) | Cross-vendor skill mounting via `.agents/skills/` and `.claude/skills/` | Accepted |
| [ADR-0005](.agent/decisions/0005-manifest-and-profile-driven-installation.md) | Manifest- and profile-driven installation | Accepted |
| [ADR-0006](.agent/decisions/0006-runner-agnostic-task-contract.md) | Runner-agnostic semantic task contract | Accepted |
| [ADR-0007](.agent/decisions/0007-self-validation-and-repository-governance.md) | Self-validation and repository governance | Accepted |

## 4. Technology Stack & Constraints

- Content format: Markdown (`SKILL.md` with YAML frontmatter), JSON (`manifest.json`), YAML (`profiles/*.yaml`, workflows).
- Planned installer & validation scripts: POSIX/Bash shell scripts (linted with `shellcheck`), tested with positive/negative fixtures.
- Tooling baseline on bootstrap: `git` (SSH-signed commits), `cog` (`cog.toml`), `typos` (`_typos.toml`), `gitleaks`, `lefthook`, `jq`, `shellcheck`, `actionlint`.
- Task runner for this repo itself is an open decision in [.agent/decisions/README.md](.agent/decisions/README.md).

## 5. Architecture

```text
profiles/<name>.yaml  ──►  scripts/install.sh  ──►  target-project/
       │                          │                   ├── .agents/skills/<skill>  (symlink, commit)
       ▼                          │                   ├── .claude/skills/<skill>  (symlink, gitignore)
  manifest.json  ◄────────────────┘                   └── <copied starter templates>
       │
       ├── skills/core/      (18 language- & runner-agnostic skills)
       ├── skills/stacks/    (framework/language skills)
       ├── skills/runners/   (mise, makefile, taskfile adapters)
       └── templates/        (copy-once starter files)
```

Planned top-level layout: `manifest.json`, `skills/{core,stacks,runners}/`, `templates/{common,stacks,runners}/`, `profiles/`, `scripts/install.sh`, `docs/`, `.agent/{decisions,branches}/`, `.github/`.

## 6. Global Engineering Rules

1. One convention per `SKILL.md`; never merge unrelated rules.
2. Keep runner-specific commands and stack-specific frameworks out of `skills/core/`.
3. Every `SKILL.md` must define `name` (lowercase + hyphens, matching its parent directory, `<= 64` characters) and a non-empty `description`.
4. Never silently contradict an accepted ADR; propose an amendment or superseding ADR first.
5. Follow trunk-based short-lived branches named `<type>/<kebab-slug>` from `main`.
6. Use Conventional Commits matching `cog.toml` (11 allowed types) and signed commits.
7. Never commit secrets, private keys, or generated/temporary outputs.
8. Update `manifest.json`, relevant `profiles/*.yaml`, and documentation together in the same PR.

## 7. Security & Testing Requirements

- Run `typos` and `gitleaks` before committing/opening PRs once hooks/CI are wired.
- When `scripts/install.sh` and validation scripts are added, include positive and negative tests proving invalid frontmatter, drift between `manifest.json` and disk, unresolved profile entries, and destructive overwrites are rejected.
- Pin external CI actions to full 40-char commit SHAs and set `permissions: {}` with minimal per-job grants when workflows are added.

## 8. Developer Commands

During bootstrap (before a canonical task runner is selected):

```bash
# Spell-check tracked files
typos

# Verify a commit message against cog.toml
cog verify "chore: bootstrap repository config"

# Scan staged changes or HEAD history for secrets (redacted)
gitleaks protect --staged --redact --no-banner
gitleaks detect --log-opts=HEAD --redact --no-banner
```

## 9. Known Technical Traps

- **Remote vs. directory naming:** local folder is `engineering-conventions/` while `origin` currently points to `richardmoalic/agents-conventions.git` (tracked as an open decision in `.agent/decisions/README.md`).
- **Symlink portability:** committed `.agents/skills/` symlinks can break across machines if absolute paths are used; design relative-path or documented re-run behavior in `scripts/install.sh`.
- **Claude Code bridge:** Claude Code reads `.claude/skills/` only; keep it in `.gitignore` and regenerate via the installer.
- **No `lefthook.yaml` yet:** hooks must route through a single canonical task runner once Open Decision #1 (repo task runner) is resolved.

## 10. Documentation Index & Planning

| Artifact | Path | Purpose |
|---|---|---|
| Docs index | [docs/README.md](docs/README.md) | Entry point for repository docs |
| PRD | [docs/PRD.md](docs/PRD.md) | Product scope, requirements, metrics, non-goals |
| ADRs & risks | [.agent/decisions/README.md](.agent/decisions/README.md) | Authoritative design decisions, open decisions, risks |
| Backlog | [TODO.md](TODO.md) | Active and future milestones (`< 80` lines) |
| Active branch tasks | [.agent/branches/chore-bootstrap.md](.agent/branches/chore-bootstrap.md) | Scope, checklist, checks, history snapshot |

## 11. Skill-Candidates Loop

When an agent repeats the same non-trivial workaround or manual sequence 2+ times while maintaining this repository, record a short ~5-line entry in `.agent/skill-candidates.md` (problem, exact steps, edge cases). Promote repeated entries into a skill or runbook, then delete the candidate entry.

## 12. Instructions for AI Coding Agents

- **Before:** read `AGENTS.md`, check [docs/PRD.md](docs/PRD.md) scope, read relevant ADRs in `.agent/decisions/`, and inspect existing files.
- **During:** keep changes small and focused; avoid unrelated refactoring; add validation/tests for scripts and configs; stop and report if a request conflicts with scope or an accepted ADR.
- **After:** run relevant checks (`typos`, `cog verify`, `gitleaks`, script linters/tests when applicable); update `.agent/branches/<branch-slug>.md`; report changed files, executed checks, and limitations; leave PRs open for explicit human review.
