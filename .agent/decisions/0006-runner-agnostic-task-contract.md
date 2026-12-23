# ADR-0006: Runner-Agnostic Semantic Task Contract

- **Status:** Accepted
- **Date:** `2026-12-23`

## Context

The analyzed source repositories standardize on `mise` (`./bin/mise run <task>`), while other ecosystems and future stacks (e.g., `php-symfony`) commonly use `Makefile` or `Taskfile.yml`. Embedding `mise` commands directly inside `skills/core/` prevents reuse outside `mise`-based repositories.

## Decision

1. Reference only **semantic capability names** inside `skills/core/` (e.g., `build`, `test`, `lint`, `mutation`, `secret-scan`, `ci:build`, `ci:test`, `ci:lint`, `ci:package`, `ci:scan-target`).
2. Isolate runner-specific invocations inside `skills/runners/<runner>/SKILL.md`:
   - `skills/runners/mise/SKILL.md`
   - `skills/runners/makefile/SKILL.md`
   - `skills/runners/taskfile/SKILL.md`
3. When a project combines a tool version manager (e.g., `mise`) with an app task runner (`Makefile` or `Taskfile`), require that project to document explicitly which tool pins versions and which owns canonical app tasks so git hooks delegate cleanly to one entry point.
4. Keep third-party tools referenced in `skills/core/` (e.g., `typos`, `cocogitto`, `gitleaks`, `bats`) labeled as reference implementations alongside adaptation alternatives.

## Rationale

- Decoupling capability semantics from runner syntax preserves the portability of all 18 core skills across languages and build systems.
- Centralizing runner syntax in dedicated adapters avoids repeating translation tables across every core skill.

## Consequences

- **Positive:** Teams using `make`, `task`, or `mise` share identical engineering policies and PR checklists.
- **Negative:** Consumers must mount a runner adapter skill alongside core skills to get exact command syntax.
- **Follow-ups:** Author `mise`, `makefile`, and `taskfile` runner skills in M2 and corresponding starter templates in M3.
