## Summary

<!-- What changed, why, and link to the relevant ADR or PRD requirement. -->

## Type of change

- [ ] `feat` — new skill, template, profile, or installer capability
- [ ] `fix` — bug fix in a skill, template, profile, or script
- [ ] `docs` — documentation, PRD, or ADR update
- [ ] `chore` — maintenance, config, or bootstrap work
- [ ] `ci` — workflow or validation check update
- [ ] `refactor` — restructuring without behavior change
- [ ] `test` — validation or self-test changes
- [ ] `build` / `perf` / `style` / `security`

## Testing

<!-- List exact commands executed and concise results. Include negative/fixture evidence for validation or script changes. -->

## Checklist

- [ ] Commits follow Conventional Commits (`cog.toml`) and are signed.
- [ ] No runner-specific syntax leaked into `skills/core/`.
- [ ] Every new/changed `SKILL.md` matches the Agent Skills frontmatter rules (`name` == dir, lowercase + hyphens, <= 64 chars, non-empty `description`).
- [ ] `manifest.json` and `profiles/*.yaml` stay consistent with files on disk (once introduced).
- [ ] No secrets, private keys, or floating `:latest` / `releases/latest` references introduced.
- [ ] Relevant ADRs, `docs/PRD.md`, and `AGENTS.md` updated if architecture or scope changed.
- [ ] Existing validation, security, and review gates were not weakened.
- [ ] PR left open for explicit human review (not self-merged).

## Related issues / context
