---
title: Known Issues
status: active
last-reviewed: 2026-12-17
---

# Known Issues

## Purpose

Bugs, blockers and open decisions that stop the current work. Remove an entry
once it is fixed and merged.

## Open — CI blockers

### KI-001 — `Docker tests` and `No-Regression Quality Gates` fail

- **Symptom**: `fatal: Authentication failed for 'https://github.com/chrysa/chrysa-lib/'`
  in `Dockerfile.test` (`pip install -e ".[dev]"`, `chrysa-codegen` clone).
- **Cause**: Actions secret `ghtoken` is invalid or expired. Not a code bug.
- **Fix (owner)**: regenerate `ghtoken` (PAT or app token with read on
  `chrysa/chrysa-lib`), then rerun the failed jobs.
- **Blocks**: every PR (#205, #206, #207, #200, #211), all merges, and any local
  validation via `make docker-test`.

### KI-002 — `size-label` does not apply thresholds

- **Symptom**: warning `Unexpected input(s) 'GITHUB_TOKEN', 'fail_if_xl', 'l_max_size', …
  valid inputs are ['sizes']`.
- **Cause**: `.github/workflows/pull-request-size.yml` passes inputs the action
  `pascalgn/size-label-action` does not accept. The size thresholds are ignored.
- **Status**: the job itself now runs (permissions fixed). Thresholds still unapplied.
- **Fix (owner decision)**: restore thresholds through the action's `sizes` input,
  or drop the step.

### KI-003 — `#200` conflicts with `develop`

- **Symptom**: `mergeStateStatus: DIRTY` on `chore/graphify-claude-integration`.
- **Cause**: `CLAUDE.md` diverged on `develop`.
- **Fix**: rebase on `develop`. This needs a force-push, so it is not done yet.

## Open — decisions

### KI-004 — minimum Python and Django versions disagree

- `pyproject.toml`: `requires-python = ">=3.14"`, `ruff target-version = "py313"`,
  `Django>=5.0,<7`.
- `CLAUDE.md` / `AGENTS.md`: « Python ≥3.14, Django ≥4.2 ».
- Commit #190 (`target Django 5.2/6.x and Python 3.13+`) says 3.13+.
- **Decision needed**: 3.13 or 3.14, and the Django floor (4.2 or 5.0).
  Then align `requires-python`, `target-version`, `CLAUDE.md`, `AGENTS.md`.

### KI-005 — prism-ai-lint findings (issue #194)

- Subagent packs listed on every request (~3346 tokens), `.claude/agents`:
  turn them into per-project plugins?
- `.github/copilot-instructions.md` over 200 lines: move procedures into skills?
- **Decision needed**. Run `prism-ai-lint . -i` to walk through them.

## Open — related PRs

| PR | Branch | State |
|----|--------|-------|
| #205 | `fix/workflow-triggers` | draft, label/size permissions fixed (`3d90797`); blocked by KI-001 |
| #206 | `chore/sc-5816-native-linter-rules` | permissions fix cherry-picked; blocked by KI-001 |
| #207 | `chore/mcp-drop-github-notion` | permissions fix cherry-picked; blocked by KI-001 |
| #200 | `chore/graphify-claude-integration` | permissions fix cherry-picked; conflicts (KI-003) |
| #211 | Dependabot `community-actions` | untouched; blocked by KI-001 |

## Resolved

- Label sync failing with `Resource not accessible by integration`: fixed by
  `permissions` in `labeler.yml` and `pull-request-size.yml`.
