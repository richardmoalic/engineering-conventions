# engineering-conventions

Reusable, layered engineering conventions monorepo providing language-agnostic AI agent skills, stack-specific skills, runner adapters, copy-once starter templates, composable profiles, and a profile-driven installer.

> **Status:** Bootstrap (`chore/bootstrap`) — repository foundation, PRD, ADRs, and base configuration are in place; skills, templates, profiles, installer, and validation CI follow in subsequent branches.

## Architecture at a Glance

```text
engineering-conventions/
├── manifest.json          # Top-level registry (planned)
├── skills/
│   ├── core/              # 18 language- & runner-agnostic skills (planned)
│   ├── stacks/            # Framework/language skills (planned)
│   └── runners/           # Task contract adapters: mise, makefile, taskfile (planned)
├── templates/             # Copy-once starter files, never loaded as skills (planned)
├── profiles/              # Composable YAML recipes (planned)
└── scripts/
    └── install.sh         # Mount skills + copy templates from a profile (planned)
```

Reusable CI workflows, security gates, and pinned shared tool manifests remain in a separate `ci-gates` repository to preserve distinct trust and release cadences (see [ADR-0001](.agent/decisions/0001-two-repo-boundary.md)).

## Key Documents

- [AGENTS.md](AGENTS.md) — entry map, rules, and workflow for AI coding agents and contributors
- [docs/PRD.md](docs/PRD.md) — product scope, requirements, metrics, and non-goals
- [docs/README.md](docs/README.md) — documentation index
- [.agent/decisions/README.md](.agent/decisions/README.md) — architecture decision records, open decisions, and risk register
- [TODO.md](TODO.md) — active and upcoming milestones
