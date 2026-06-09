---
name: frontend-build
description: >
  UIForge component build skill. Triggered by /frontend-build <component>.
  Validates prerequisites (brief.json, stack.json), maps the component name to a domain,
  and orchestrates the gallery agent → synthesizer → builder pipeline.
---

# /frontend-build

## Prerequisites check

Before doing anything, verify:

1. `.claude/frontend/brief.json` exists and `product.name` is not null
   - If not: "Run `/frontend-init` first to set up UIForge for this project."
2. `.claude/frontend/stack.json` exists and `framework` is not null
   - If not: same message above.

## Parse component argument

The skill receives a component name. Examples:
- `/frontend-build hero` → component: "hero"
- `/frontend-build navbar` → component: "navbar"
- `/frontend-build landing-page` → component: "landing-page" (full page)
- `/frontend-build pricing` → component: "pricing" (no gallery match, go direct to builder)

## Domain mapping

| Component keyword | Domain | KB file | Gallery agent |
|-------------------|--------|---------|---------------|
| hero, above-the-fold, landing-hero | hero | kb/hero-patterns.json | frontend-hero |
| navbar, navigation, nav, header | navbar | kb/navbar-patterns.json | frontend-navbar |
| cta, call-to-action, cta-section | cta | kb/cta-patterns.json | frontend-cta |
| 404, not-found, error-page, not_found | 404 | kb/404-patterns.json | frontend-404 |
| bento, features-grid, feature-cards | bento | kb/bento-patterns.json | frontend-bento |
| footer | footer | kb/footer-patterns.json | frontend-footer |
| h1, headline | h1 | kb/h1-patterns.json | frontend-h1 |
| icons, icon-mapping | icons | kb/icons.json | frontend-icons |
| anything else | none | none | skip to builder |

## Execution pipeline

**If a gallery domain was matched:**

1. Read `kb/<domain>.json` + `brief.json`
2. Invoke the domain's gallery agent with that context
3. Gallery agent returns recommendations JSON
4. Invoke `frontend-builder` with: recommendations + `brief.json` + `stack.json`
5. Builder returns the generated file path

**If no gallery domain (direct to builder):**

1. Read `brief.json` + `stack.json`
2. Invoke `frontend-builder` directly with the component name and both context files
3. Builder generates the component using brief tokens and stack conventions

## Full-page builds

If the component is a full page (landing-page, homepage, dashboard):
Run the pipeline for each section in order, or ask the user which sections to include.

Example for "landing-page":
→ Run: navbar → hero → bento (features) → cta → footer
→ Each section is generated separately and placed in the correct file

## Report to user

```
[component] built for [brief.product.name].

File:     [exact path]
Stack:    [framework] + [css]
Patterns: [gallery agent output summary]

Next: run /frontend-qa [path] to validate.
```
