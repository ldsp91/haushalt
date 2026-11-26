# forj factory

This directory is a forj factory — the home of the software this factory builds. `forj init` created the scaffold; the setup wizard (`forj serve`) connects it (git, remote, agent credentials, issue labels).

## Layout

- `forj/` — forj config & state
  - `forj/config.json` — instance settings: `name`, `description`, `version`, `createdAt`, plus a `setup` section (wizard drafts, skip intents, `completedAt`)
  - `forj/workflows/` — workflow definitions: one JSON node graph per file (`<name>.json`); runs via `forj workflow run <name>`
- `.agents/skills/` — the factory's own agent skills: one directory per skill (`<name>/SKILL.md`) with frontmatter (`name`, `description`, optional `category`, optional `tags`) and a markdown body; configured on the Skills page of `forj serve`
- `projects/` — the software: one subfolder per project
  - each project's forj-owned scratch (`.forj/` — materialized skills, agent sessions, workflow plan/merge files — and `worktrees/` task worktrees) is gitignored (in the project's own `.gitignore`, maintained by forj, and at the factory level here) — never commit it
- `.local/` — machine-local state (gitignored — never commit it)
- `.env` — secrets, mode 0600 (gitignored); the committed template is `.env.example`
- `AGENTS.md` — this file: the entry point for agents working in this factory
- `docs/agents/` — agent-skill config: issue tracker, triage labels, domain docs

## Conventions

- forj itself runs on Bun (`bun <file>`, `bun test`).
- The agent-skills bundle (triage, to-spec, to-tickets, grilling, …) ships with the forj install and is never copied into this factory — runs load it from the install. Factory-specific skills live in `.agents/skills/` (the Skills page); project-specific skills go in a project's own `skills/` directory. Precedence when the same name is selected: project > factory > bundle.
- Agent push credentials live in `.env` (`FORJ_GIT_AUTH=local|token`, `FORJ_GIT_TOKEN` in token mode) — maintained by the setup wizard. Never commit real secrets.
- The wizard's state is derived from disk (repo, remote, auth, `forj/config.json`) — never stored anywhere else. A skip is an intent, not a state: it clears itself once its phase resolves on disk.

## Agent skills

### Issue tracker

Issues and specs for this factory live as GitHub issues on the factory's remote. See `docs/agents/issue-tracker.md`.

### Triage labels

The five canonical triage roles (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`) plus the `spec` label for published planning docs and the wayfinding labels (`wayfinder:map`, `wayfinder:research`, `wayfinder:prototype`, `wayfinder:grilling`, `wayfinder:task`, `needs-wayfinder`, `accept:walked`) the wayfinder and accept workflows drive on — all created on the remote by the setup wizard. See `docs/agents/triage-labels.md` and the wayfinding sections of `docs/agents/issue-tracker.md`.

### Domain docs

Single-context: `GLOSSARY.md` at the factory root and ADRs in `docs/adr/`. See `docs/agents/domain.md`.
