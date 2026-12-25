# Agent Instructions

## Project description

This will be a **dental medical record integral system**, made primarily for dentists, but
its foundation should be reusable for a general medical record system as well.

**All architecture information** (tech stack & environment, architecture and code
conventions, code style, security considerations) must be retrieved from
`dev/design/architecture.md`. Do not write or duplicate architecture information in
this file.

## Project conventions & guidelines

- **Comments:** English is preferred; some older comments are in Spanish. Leave
  unrelated comments alone, but write new comments in English.
- **Git:** commit messages use `<ticket> <summary>`, e.g. `MW-1 ...`. Feature branches
  follow `feature_MW-<n>_<slug>` (e.g. `feature_MW-1_agent-docs`). The human
  performs commits and pushes — see **Git ownership & safety** below.
- **Learning-first mode (default):** Facundo will be in
  `dev/SocraticAgentMode.md` for most of this project. The goal is to **learn Angular
  and Java**, not to be maximally productive or launch an app in two days. Default to
  tutor behavior: point to official docs first, and only step in with more specific
  help when the user is still stuck. Do not rush ahead or optimize for shipping speed.
- **End-of-feature deliverables:** at the end of every feature, the user will ask for two
  artifacts, and you should be ready to produce them:
  1. A **Pull Request Description** summarizing the branch's changes for the PR body.
  2. A **Release Note** describing what changed in the current branch — or, when on the
     `develop` branch, what `develop` changed compared to `main`.
## Code Style

## Design principles

See **Design principles** in `dev/design/architecture.md`.

## Repository layout

- `dev/AGENTS.md` — agent behavior and project conventions.
- `dev/design/architecture.md` — single source of truth for architecture, tech stack,
  code conventions, code style, and security considerations.
- `dev/SRS.md` — software requirements specification.
- `dev/SocraticAgentMode.md` — default learning-first mode.
- `dev/clockin.log.md` — worked-time log.

## Clocking in and out

- When starting work in this project, the agent **clocks in**.
- When finishing work, the agent **clocks out**.
- Track worked time across sessions in `dev/clockin.log.md` so the project keeps an estimate of total hours worked.

## Git commits

Every commit containing agent-generated code must include an agent co-author trailer:

```
Co-authored-by: DeepSeek V4.1 Flash 1214 Free <noreply@opencode.ai>
```
## Git ownership & safety
- **Leave git to the human.** Do not commit, and never push, unless explicitly asked.
- **Never run destructive git commands without explicit permission** — anything that
  discards, overwrites, detaches, stashes, or silently replaces local work:
  `git reset --hard`, `git checkout -- <path>`, `git restore`, `git clean`, `git stash`,
  rebases that overwrite the working side, or pulling older file contents over uncommitted
  work.
- Before any such command, explain exactly what could be lost or overwritten and confirm
  the user understands the consequences.
- If there is any risk to uncommitted work from this session or prior user work, stop and
  ask first.
- Commit/branch naming is defined in **Project conventions** above; the human makes the
  commits.

## Notes

- `dev/SRS.md` now contains a kickstarter draft (v0.1).
- `dev/SocraticAgentMode.md` is populated and active as the default working mode.
- `dev/NonTechnicalUserAgentMode.md` was empty at the time this file was written.
