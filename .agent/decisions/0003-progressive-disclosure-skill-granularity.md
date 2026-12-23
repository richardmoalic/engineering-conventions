# ADR-0003: Progressive-Disclosure Skill Granularity and Open Standard

- **Status:** Accepted
- **Date:** `2026-12-23`

## Context

Large monolithic instruction documents consume excessive context window budget and cause coding agents to overlook or blur distinct rules. Splitting conventions by trigger lets agents load only the exact convention relevant to the active task.

## Decision

1. Follow the **Agent Skills open standard** for every skill directory containing a `SKILL.md`:
   - `name`: required YAML frontmatter field matching the parent directory name, lowercase letters and hyphens only, `<= 64` characters.
   - `description`: required non-empty YAML frontmatter field stating what the skill does and when to use it.
2. Enforce **one convention per skill**—do not merge unrelated rules (e.g., keep `short-lived-branches` separate from `branch-task-tracking`, and `testing-and-coverage-gates` separate from `mutation-testing`).
3. Adopt the 18-skill `skills/core/` catalog in five incremental adoption waves:
   - Wave 1 (Foundation): `repo-bootstrap-config`, `tool-versioning`, `agents-and-docs-architecture`, `project-prd`, `architecture-decision-records`.
   - Wave 2 (Daily workflow): `short-lived-branches`, `branch-task-tracking`, `git-hooks-and-commits`, `pr-review-and-agent-guardrails`.
   - Wave 3 (Quality & testing): `task-contract`, `testing-and-coverage-gates`, `mutation-testing`.
   - Wave 4 (CI & security): `secret-scanning`, `immutable-pinning`, `ci-workflow-hardening`, `gate-self-testing`.
   - Wave 5 (Delivery & release): `supply-chain-security`, `release-management`.
4. Permit optional `references/` or `templates/` subdirectories inside an individual skill folder when extended detail is later needed without breaking discovery.

## Rationale

- Narrow, trigger-specific descriptions maximize progressive disclosure accuracy while minimizing always-loaded metadata tokens.
- All 18 extracted core skill names are `<= 30` characters, well within the 64-character standard ceiling.
- Wave-based adoption lets new or brownfield projects introduce conventions incrementally without overwhelming teams.

## Consequences

- **Positive:** Lower token overhead, clearer trigger matching, independent evolution per convention.
- **Negative:** More directories to maintain; requires automated frontmatter and registry validation (see [ADR-0007](0007-self-validation-and-repository-governance.md)).
- **Follow-ups:** Author the 18 core `SKILL.md` files in M1.
