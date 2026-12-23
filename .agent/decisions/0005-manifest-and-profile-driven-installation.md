# ADR-0005: Manifest- and Profile-Driven Installation

- **Status:** Accepted
- **Date:** `2026-12-23`

## Context

Manually symlinking 18+ skills and copying starter configs into every project is error-prone and invites drift. Mounting every stack skill unconditionally pollutes agent context with irrelevant frameworks.

## Decision

1. Maintain a single top-level registry at `manifest.json` (`schema_version: 1`) enumerating:
   - `skills.core` (array of skill names)
   - `skills.stacks` (map of stack name -> array of skill names)
   - `skills.runners` (array of runner names)
   - `templates` (common, stack, and runner template paths)
   - `profiles` (array of profile names)
2. Define composable recipes in `profiles/*.yaml` declaring `name`, `description`, `skills` (`core: all` or explicit list, `stacks`, `runners`), and `templates`.
3. Provide `./scripts/install.sh <profile> <target-path>` which:
   - Resolves the profile strictly against `manifest.json`.
   - Creates per-skill symlinks in `.agents/skills/` and `.claude/skills/` only for skills declared in the profile.
   - Copies starter templates in **non-destructive copy-once mode** (never overwriting existing target files unless explicitly requested).
   - Remains idempotent across re-runs so consumers can pull newly added conventions safely.

## Rationale

- `manifest.json` gives both the installer and CI validators one machine-readable inventory.
- Declarative YAML profiles document exactly which conventions a project type uses and prevent accidental over-mounting.
- Non-destructive template copying protects project-specific customizations when upgrading skills.

## Consequences

- **Positive:** One-command onboarding; repeatable upgrades; machine-verifiable consistency.
- **Negative:** Adds a registry file that must be updated alongside new skills, templates, or profiles.
- **Follow-ups:** Implement `manifest.json` in M2, starter profile `profiles/symfony-taskfile.yaml` in M3, and `scripts/install.sh` with tests in M4.
