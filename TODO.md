# TODO

Active milestone and future milestones as one-liners (keep under 80 lines).

## Active — M0: Bootstrap Foundation (`chore/bootstrap`)

- [x] Establish baseline repo config (`.gitignore`, `.gitattributes`, `.editorconfig`, `_typos.toml`, `cog.toml`)
- [x] Author `docs/PRD.md` (200-250 lines)
- [x] Author ADR-0001 through ADR-0007 and `.agent/decisions/README.md`
- [x] Add `AGENTS.md`, `README.md`, `docs/README.md`, `.github/pull_request_template.md`, branch tracker
- [ ] Resolve open decisions (canonical repo task runner, repo naming, license, symlink portability)

## Upcoming Milestones

- **M1 — Core skills:** Add all 18 `skills/core/*/SKILL.md` files (Wave 1-5 catalog).
- **M2 — Registry & runner adapters:** Add `manifest.json` (schema v1) and `skills/runners/{mise,makefile,taskfile}/SKILL.md`.
- **M3 — Common templates & starter stack:** Add `templates/common/`, `templates/runners/`, first stack (`php-symfony`), and `profiles/symfony-taskfile.yaml`.
- **M4 — Installer & self-tests:** Implement `scripts/install.sh` with non-destructive template copying and positive/negative tests.
- **M5 — CI validation & hooks:** Add `lefthook.yaml` (delegating to chosen runner), commit/secret/typos checks, and manifest/profile/frontmatter CI gate.
- **M6 — Additional stacks & adoption:** Expand `skills/stacks/` (`ts-react`, `docker`) and pilot installation on a consumer repository.
