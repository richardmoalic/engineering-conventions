# ADR-0002: Three-Layer Monorepo Architecture

- **Status:** Accepted
- **Date:** `2026-12-23`

## Context

Conventions extracted from `ci-gates`, `ci-gates-fixtures`, and `LyricFind` showed strong cross-stack similarity alongside genuinely language- and tool-specific details (e.g., React/Vitest/Playwright, Symfony/PHPStan, `mise` vs. `Makefile` vs. `Taskfile`). Mixing all levels into one flat `skills/` folder causes false activations, duplication, and noisy agent context.

## Decision

1. Structure skills into exactly three layers under `skills/`:
   - `skills/core/` — language- and runner-agnostic conventions (18 extracted core skills).
   - `skills/stacks/<stack>/` — framework- and language-specific rules (e.g., `php-symfony`, reserved `ts-react`, `docker`).
   - `skills/runners/<runner>/` — task-contract adapters for `mise`, `makefile`, and `taskfile`.
2. Store copy-once starter files in `templates/` (`common/`, `stacks/`, `runners/`), separate from `skills/`. Files in `templates/` are **never** loaded as agent skills.
3. Store composable selection recipes in `profiles/*.yaml` and top-level indexing in `manifest.json`.
4. Place the profile installer under `scripts/install.sh`.

## Rationale

- Isolating stack and runner specifics keeps `skills/core/` universally reusable across Go, Rust, Python, Java, C#, PHP, TypeScript, and Bash repositories.
- Separating `templates/` from `skills/` prevents starter config boilerplate from inflating agent skill discovery or context windows.
- Putting all three layers in one monorepo lets profiles compose them atomically in a single commit.

## Consequences

- **Positive:** Clean separation of concerns; minimal agent context; easy addition of new stacks or runners without altering core conventions.
- **Negative:** Requires discipline and automated checks so stack/runner rules do not leak into `skills/core/`.
- **Follow-ups:** Add `skills/core/` (M1), `skills/runners/` (M2), `templates/` and initial `php-symfony` stack (M3).
- **Out of scope:** Domain-specific rules (e.g., `lyrics.ovh`, Deezer APIs, concrete fixture JSON schemas) in `skills/core/`.
