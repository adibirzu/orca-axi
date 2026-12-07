# HANDOVER.md — `adibirzu/orca-axi`

> Verified against `origin/main` commit `44ba145e` (`2026-11-25`) on `2026-12-07`.
> **Standing rule:** Keep this file updated on `main` whenever a major slice merges so the next worktree immediately knows what landed and what remains.

## Station & Routing

- **Primary station:** `Adi0` (Mac Pro) — default station for all non-Oracle and general fleet tasks (`local-glm53` / configured family routing).
- Always work in fresh Orca worktrees branched from `origin/main` (`poteto-mode` + cross-family review + `no-mistakes` / secret scan); never push or merge directly to `main` without Adi's OK.

## Authoritative Files (Do Not Duplicate Facts)

| Fact | Authority | Notes |
|---|---|---|
| Exact git commit / branch history | `git log origin/main` | Authoritative code state |
| Open / in-flight PRs | GitHub PRs | Listed below at snapshot time |
| Issue tracking & priorities | Linear (`CYB` / `OCD`) & GitHub Issues | Source of truth for backlog & acceptance |

## Recently Landed on `main`

- `44ba145e` (2026-11-25): Merge pull request #14 from adibirzu/feat/hooks-audit
- `a81f88c8` (2026-11-24): fix(hooks-audit): reject prototype pollution keys and enforce null-proto YAML maps
- `8cc7811e` (2026-11-24): fix(hooks-audit): address R2 strict YAML typing and canonical hook flags
- `c61c5641` (2026-11-24): fix(hooks-audit): address R1 review security, YAML, and exit-code findings
- `19051fff` (2026-11-24): feat(cli): add read-only hooks-audit command
- `1473a2bf` (2026-11-18): Merge pull request #13 from adibirzu/fix/explicit-fm-home-bindings
- `78f66ec9` (2026-11-18): fix(paperclip): check the ledger binding in guard-dispatch before any reads
- `72be344b` (2026-11-18): test(paperclip): guard-dispatch refuses without binding even with an injected ledger

## Currently Open PRs (0)

- None open as of `2026-12-07`.

## What Remains To Be Done (Open GitHub Issues: 0)

- Zero open GitHub issues as of `2026-12-07`; check Linear (`CYB`/`OCD`) and open PRs above for remaining slices/reviews.
