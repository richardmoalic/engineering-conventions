# chore/bootstrap — task list

## Scope

- Initialize `engineering-conventions` repository foundation based on `engineering-conventions-report.md`.
- Base config: `.gitignore`, `.gitattributes`, `.editorconfig`, `_typos.toml`, `cog.toml`, `.github/pull_request_template.md`.
- Core docs: `README.md`, `AGENTS.md`, `docs/README.md`, `docs/PRD.md` (200-250 lines), `TODO.md`.
- ADRs: `.agent/decisions/README.md` and `ADR-0001` through `ADR-0007`.

Out of scope:

- Adding the 18 `skills/core/` `SKILL.md` files, `skills/stacks/`, `skills/runners/`.
- Adding `manifest.json`, `templates/`, `profiles/`, `scripts/install.sh`.
- Adding CI workflows or `lefthook.yaml` (awaits open decision on canonical task runner).
- Modifying `ci-gates` or any consumer repository.

## Tasks

- [x] Inspect workspace and `engineering-conventions-report.md`
- [x] Create base config files and repository documentation anchors
- [x] Create `docs/PRD.md` (strictly 200-250 lines: 216 lines)
- [x] Create `.agent/decisions/README.md` and `ADR-0001` through `ADR-0007`
- [x] Validate `typos`, `cog`, `gitleaks`, links, and line-count constraints
- [ ] Create bootstrap branch and commit(s)

## Checks

- `wc -l docs/PRD.md TODO.md` — `docs/PRD.md`: `216` lines (within 200-250); `TODO.md`: `20` lines (`< 80`).
- `typos` — passed (exit `0`).
- `cog verify` — passed for `chore:` and custom `security:` types.
- `gitleaks dir . --redact --no-banner` — passed (no leaks found).
- Relative markdown link check — passed (all links valid).

## Follow-ups

- Decide canonical repo task runner (`mise` vs `taskfile` vs `makefile`) before adding `lefthook.yaml` and CI workflow.
- Confirm repository naming (`engineering-conventions` vs `agents-conventions` remote URL).
- Select repository `LICENSE` file.
- Decide symlink strategy for cross-machine `.agents/skills/` portability.

## History snapshot

- Base: empty repository (`origin` at `https://github.com/richardmoalic/agents-conventions.git`, no commits yet)
- Branch: `chore/bootstrap`
- Commits: pending
- PR: none yet (remote is empty)
- Validation: pending
