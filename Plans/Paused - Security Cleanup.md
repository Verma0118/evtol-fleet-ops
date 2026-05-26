---
date: 2026-05-17
type: paused-task
tags: [security, git, resume]
---

# Paused — Git Security Cleanup

## What We Were Doing

Full security audit of Volant GitHub repo. Audit done. Remediation NOT started yet.

## Findings (confirmed via `git ls-files`)

| File | Issue | Action needed |
|------|-------|--------------|
| `Outreach/Contact Map.md` | Tracked publicly — contains personal email + contact strategy | `git rm --cached` |
| `Sessions/2026-04-25 - Step-2-3 Build and Hardening.md` | Tracked publicly — business strategy | `git rm -r --cached Sessions/` |
| `Sessions/2026-04-26 - Slice 1 wrap and handoff.md` | Same | Same |
| `Sessions/2026-05-16 - MVP Shipped.md` | Same | Same |
| `platform/.env` | **NOT tracked** — safe | Nothing needed |
| `platform/backend/.env` | **NOT tracked** — safe | Nothing needed |
| `platform/.env.example` | Tracked — intentional, safe | Nothing needed |

## Good News

Real `.env` files (JWT secret, Mapbox token) are NOT in git. No credential rotation needed.

## Resume Steps

1. Read `.gitignore` to check what's currently excluded
2. `git rm --cached "Outreach/Contact Map.md"`
3. `git rm -r --cached Sessions/`
4. Verify `.gitignore` covers `Sessions/` and `Outreach/` properly (they do — files were force-added)
5. `git commit -m "security: untrack session logs and contact map from public repo"`
6. `git push`
7. Optionally strengthen `platform/.gitignore` — add `.vscode/`, `.idea/`, `*.env.local`

## Resume Command

Tell Claude: "resume the git security cleanup"
