# HANDOFF: orca-axi

Updated: 2026-12-14 from `main` at `232c07b1b90effaf1e96337abd2a94031a29b7d1`. Facts below were read from the repo and GitHub on that date; anything not found is marked unknown.

## Purpose
- AXI CLI for the Orca terminal/session runtime, following kunchenguid/axi conventions
- Repo: adibirzu/orca-axi (public); default branch `main`.

## Done
- Latest commit on `main`: 2026-12-07 Merge pull request #15 from adibirzu/docs/handover-2026-12-07
- Recent history:
  - 232c07b 2026-12-07 Merge pull request #15 from adibirzu/docs/handover-2026-12-07
  - 580c68b 2026-12-07 docs: add root HANDOVER.md (2026-12-07)
  - 44ba145 2026-11-25 Merge pull request #14 from adibirzu/feat/hooks-audit
  - a81f88c 2026-11-24 fix(hooks-audit): reject prototype pollution keys and enforce null-proto YAML maps
  - 8cc7811 2026-11-24 fix(hooks-audit): address R2 strict YAML typing and canonical hook flags

## Next
1. Read `HANDOVER.md` first: it holds the fresh-worktree rule (line 9) and the Linear backlog pointer (line 17). This file is the short resume index; `HANDOVER.md` is the detailed record.
2. Review and land or close the 1 open PR(s) listed below.

## Branch and PR
- Base: `main` at `232c07b1b90effaf1e96337abd2a94031a29b7d1`.
- Open PRs:
  - #16 chore(deps): bump minimatch from 10.2.6 to 11.0.12 in the npm_and_yarn group across 1 directory (`dependabot/npm_and_yarn/npm_and_yarn-956cec6efe`) https://github.com/adibirzu/orca-axi/pull/16
- Open issues (up to 10):
  - none

## Resume
```sh
git clone https://github.com/adibirzu/orca-axi.git && cd orca-axi
npm ci
npm run lint
npm run typecheck
npm run test
npm run build
npm run dev
```
- CI workflows: none found.

## Do not repeat
- unknown: no record of failed attempts or already-green checks was found in the repo.

## Model or lane
- Follow fleet policy: the author and the reviewer come from different model families; Adi decides merges and deploys.
- Repo-specific model rules: see `AGENTS.md` and `CLAUDE.md`.

## Pointers
- Status owner: unknown.
- Other state files present: `AGENTS.md`, `CLAUDE.md`.
- Re-check with `python3 -I <path to harness-library>/tools/hl-handoff-audit.py --check --repo <path to this checkout>`.
