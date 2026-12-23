# ADR-0001: Two-Repository Boundary with `ci-gates`

- **Status:** Accepted
- **Date:** `2026-12-23`

## Context

Engineering standards in the analyzed repositories (`ci-gates`, `ci-gates-fixtures`, `LyricFind`) span two distinct kinds of artifacts:

1. Executable CI/CD pipelines, supply-chain security gates, and pinned `mise/ci.toml` tool baselines.
2. Human- and agent-facing conventions (`SKILL.md`), copy-once starter templates, runner adapters, and project profiles.

Combining both into a single repository would tie low-risk documentation and skill edits to a high-trust security platform release lifecycle.

## Decision

1. Keep `ci-gates` as a **separate** repository owning reusable CI workflows, security gates, pinned tool manifests, signed releases, Renovate automation, and fixture E2E verification.
2. Keep `engineering-conventions` as a **monorepo** owning agent skills (`SKILL.md`), copy-once starter templates, runner adapters, YAML profiles, and the profile-driven installer.
3. Do not duplicate executable CI workflows, SBOM/Trivy/OpenVEX logic, or Cosign/SLSA signing scripts inside `engineering-conventions`.

## Rationale

- Separating the two repos aligns repository boundaries with release cadence and trust level.
- Editing a convention or adding a stack template stays fast and low-risk without triggering platform tags or cross-repo fixture runs.
- Grouping skills, templates, runner adapters, and profiles together eliminates cross-repo copy-paste drift among convention artifacts.

## Consequences

- **Positive:** Faster iteration on conventions; preserved high supply-chain integrity on `ci-gates`; clear ownership.
- **Negative:** Projects adopting both full CI security and agent skills reference two repositories (`ci-gates` for workflows, `engineering-conventions` for skills/scaffolds).
- **Follow-ups:** Keep cross-references between `engineering-conventions` and `ci-gates` version-neutral and documented rather than hardcoding internal tokens or repo-specific fingerprints inside `skills/core/`.
- **Out of scope:** Moving or refactoring `ci-gates` workflows.
