# ADR-0007: Self-Validation and Repository Governance

- **Status:** Accepted
- **Date:** `2026-12-23`

## Context

`engineering-conventions` should dogfood the same engineering hygiene it prescribes, scaled appropriately to a conventions/templates monorepo that does not publish container images or host shared CI pipelines.

## Decision

1. **Bootstrap hygiene:** maintain `.gitignore`, `.gitattributes` (`* text=auto eol=lf` and `linguist-generated=true` for lockfiles), `.editorconfig`, `_typos.toml`, `cog.toml`, `AGENTS.md`, `docs/PRD.md`, `.agent/decisions/`, `TODO.md` (`< 80` lines), `.agent/branches/`, and `.github/pull_request_template.md`.
2. **Commit policy:** enforce Conventional Commits with 11 explicit types (`build`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `style`, `test`, `security`) via `cog.toml` and signed commits.
3. **Branch & review policy:** trunk-based development on `main` using short-lived `<type>/<kebab-slug>` branches, pull requests only, and explicit human review before merge (agents never self-merge).
4. **Hook policy:** do not commit `lefthook.yaml` with raw CLI invocations. Add `lefthook.yaml` only once `OD-1` selects this repository's canonical task runner so hooks remain pure event routers.
5. **Planned CI self-validation (M5):**
   - Validate every `SKILL.md` has valid YAML frontmatter (`name` matching folder, lowercase + hyphens, `<= 64` chars, non-empty `description`).
   - Validate bidirectional consistency between `manifest.json` and files on disk across `skills/`, `templates/`, and `profiles/`.
   - Validate every reference in `profiles/*.yaml` resolves in `manifest.json`.
   - Lint shell scripts (including extensionless scripts via shebang discovery) with `shellcheck` and test `scripts/install.sh` plus validators with positive and negative fixtures.
   - Apply CI hardening defaults (`permissions: {}`, minimal per-job grants, `persist-credentials: false`, explicit `timeout-minutes`, full-SHA action pins, redacted `gitleaks` scanning, `typos`).

## Rationale

- Dogfooding keeps the repo credible and immediately catches structural drift in skills, manifests, and profiles.
- Deferring `lefthook.yaml` until `OD-1` is resolved avoids violating the "router only" hook rule during bootstrap.

## Consequences

- **Positive:** Consistent baseline from day one; clear governance path for M1-M5.
- **Negative:** Local hooks and CI workflows are deferred until the repo task runner (`OD-1`) is chosen.
- **Follow-ups:** Resolve `OD-1`, `OD-2`, and `OD-3` in [README.md](README.md#open-decisions).
