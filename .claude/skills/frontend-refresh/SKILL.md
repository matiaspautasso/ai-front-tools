---
name: frontend-refresh
description: >
  UIForge KB refresh skill. Triggered by /frontend-refresh [domain] [--force].
  Re-fetches gallery sources and updates kb/*.json files with fresh patterns.
  Regenerates adapter files after refresh.
  Without arguments: refreshes all domains. With a domain name: refreshes only that domain.
---

# /frontend-refresh

## Parse arguments

The skill receives optional arguments:
- No args → refresh all 8 domains
- Domain name (h1, cta, hero, navbar, 404, bento, footer, icons) → refresh that domain only
- `--force` flag → ignore lastRefresh timestamp and re-fetch even if recent

## Staleness check (skip if --force)

For each domain to refresh, read its `kb/<domain>.json` and check `lastRefresh`.
If the date is less than 30 days ago AND `--force` is not set:
- Report: "[domain] was refreshed [N] days ago. Use --force to refresh anyway."
- Skip that domain.

## Refresh loop

For each domain that passes the staleness check:

| Domain | URL | What to extract |
|--------|-----|-----------------|
| h1 | https://h1gallery.com | Visible H1 elements text, tone classification |
| cta | https://www.cta.gallery | Button text, surrounding copy, layout context |
| hero | https://supahero.io | Layout type labels, element lists per example |
| navbar | https://www.navbar.gallery | Nav link text, CTA presence, mobile indicators |
| 404 | https://www.404s.design | Page titles, body copy, CTA button text |
| bento | https://bentogrids.com | Grid structure mentions, card count, style labels |
| footer | https://www.footer.design | Section titles, link group names |
| icons | https://iconify.design | Confirm free icon sets availability |

Use WebFetch for each URL. Parse the returned HTML for the relevant elements.

For each fetched domain, update `kb/<domain>.json`:
- Append new unique patterns to `patterns[]` (do not duplicate existing entries)
- Update `lastRefresh` to current ISO timestamp
- Update `totalAnalyzed` count

If a fetch fails:
- Log: "Failed to fetch [domain] from [URL]. Keeping existing data."
- Continue with the next domain.

## After refresh: regenerate adapters

Re-read `brief.json` and `stack.json`.
Regenerate `.claude/frontend/adapters/AGENTS.md`, `.cursorrules`, and `copilot-instructions.md`
using the same templates from the frontend-init skill's Phase 6.
This ensures the adapters reflect any brief changes since last init.

## Report to user

```
KB refresh complete.

Domains updated:
- [domain]: [N] new patterns added (total: [total])
- [domain]: skipped (refreshed [N] days ago — use --force to override)
- [domain]: fetch failed (keeping existing data)

Adapters regenerated: AGENTS.md · .cursorrules · copilot-instructions.md
```
