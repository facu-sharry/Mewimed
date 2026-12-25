# Agent Instructions

## Project description

This will be a **dental medical record integral system**, made primarily for dentists, but
its foundation should be reusable for a general medical record system as well.

Guiding architecture: *"build a common clinical core — patients, appointments, users,
notes, files, audit, and permissions — and leave the odontogram and treatments as modules."*

Tech stack:
- **Frontend:** latest version of **Angular**, using placeholder data from JSON files while
  the backend is still in development.
- **Backend:** **Java Spring Boot** (in development).

## Project conventions & guidelines

- **Comments:** English is preferred; some older comments are in Spanish. Leave
  unrelated comments alone, but write new comments in English.
- **Git:** commit messages use `<ticket> <summary>`, e.g. `LG-6 ...`. Feature branches
  follow `feature_LG-<n>_<slug>` (e.g. `feature_LG-6_player-attack-state`). The human
  performs commits and pushes — see **Git ownership & safety** below.
- **End-of-feature deliverables:** at the end of every feature, the user will ask for two
  artifacts, and you should be ready to produce them:
  1. A **Pull Request Description** summarizing the branch's changes for the PR body.
  2. A **Release Note** describing what changed in the current branch — or, when on the
     `develop` branch, what `develop` changed compared to `main`.
## Code Style

## Design principles

## Repository layout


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
- `dev/NonTechnicalUserAgentMode.md` and `dev/SocraticAgentMode.md` were empty at the time
  this file was written.
