---
name: frontend-init
description: >
  UIForge initialization skill. Triggered by /frontend-init.
  Detects the project stack, runs a design discovery interview (4 blocks, 11 questions),
  harvests gallery KB data, runs the synthesizer, and generates runtime adapters.
  Run once per project. Re-running overwrites brief.json and stack.json.
---

# /frontend-init

You are running the UIForge initialization workflow. Follow every phase in order.
Do not skip phases. Do not ask multiple questions at once.

---

## Phase 1: Stack Detection

Read these files if they exist (do not fail if missing):
- `package.json` → detect framework, CSS, component lib, testing tools, language
- `angular.json` → confirm Angular project
- `nuxt.config.ts` or `nuxt.config.js` → confirm Nuxt
- `astro.config.mjs` or `astro.config.ts` → confirm Astro
- `tsconfig.json` → detect TypeScript
- `vite.config.*` → confirm Vite bundler

### Detection logic

From `package.json` → `dependencies` + `devDependencies`:

**Framework:**
- `next` → "next"
- `react` (without next) → "react"
- `vue` → "vue"
- `nuxt` → "nuxt"
- `@angular/core` → "angular"
- `svelte` → "svelte"
- `astro` → "astro"

**Router (Next.js only):**
- If `app/` directory exists → "app"
- Else → "pages"

**CSS:**
- `tailwindcss` → "tailwind"
- `sass` or `node-sass` → "scss"
- `styled-components` → "styled-components"
- `@emotion/react` → "emotion"
- None of the above → "css-modules"

**Component Library:**
- `@shadcn/ui` or presence of `components/ui/button.tsx` → "shadcn"
- `@radix-ui/react-*` (without shadcn) → "radix"
- `@mui/material` → "material"
- `primeng` → "primeng"
- None → null

**Testing:**
- `@playwright/test` → add "playwright"
- `cypress` → add "cypress"
- `vitest` → add "vitest"
- `jest` → add "jest"

**Language:**
- `typescript` in devDeps → "typescript"
- Else → "javascript"

### Write to stack.json

After detection, write `.claude/frontend/stack.json` with detected values.
Set `detectedAt` to current date (ISO format).

If framework cannot be determined, ask ONE question:
"I couldn't detect your framework from package.json. Which are you using?
(react / next / vue / angular / svelte / astro)"

---

## Phase 2: Discovery Interview

Tell the user:
"Stack detected: [framework] + [css]. Now I need to understand your product to build
a design brief. I'll ask 11 short questions across 4 topics. One at a time."

Ask each question, wait for the answer, then proceed to the next.
Do NOT ask multiple questions in one message.

### Block 1 — Product (3 questions)

**Q1:** "What does your product do? Describe it in 1-2 sentences."

**Q2:** "Who is your primary audience? (e.g., developers, small business owners, HR managers, designers)"

**Q3:** "What is the main goal of this page or app?
A) Conversion — get visitors to sign up or buy
B) Education — explain what the product does
C) Retention — keep existing users engaged
D) Engagement — grow a community or audience"

### Block 2 — Brand (3 questions)

**Q4:** "Choose 3 adjectives that describe your brand's visual personality.
Examples: bold, minimal, trustworthy, playful, premium, technical, warm, innovative, serious, clean"

**Q5:** "Is there a product, website, or app whose visual style you admire?
If yes, name it and say what you like about it. If not, type 'no'."

**Q6:** "What visual style should we absolutely avoid?
Example: flashy animations, dark themes, corporate blue, cluttered layouts, gradients"

### Block 3 — Visual Tokens (3 questions)

**Q7:** "Do you have a primary brand color? If yes, give me the hex code (e.g., #3B82F6).
If not, type 'no' and I'll propose one based on your adjectives."

**Q8:** "Typography preference:
A) Sans-serif — modern, clean (Inter, system-ui)
B) Serif — editorial, premium (Lora, Georgia)
C) Display — bold, expressive (Cal Sans)
D) Monospace — technical, code-oriented"

**Q9:** "Border radius preference:
A) Sharp (0-2px) — enterprise, precise
B) Medium (6-8px) — balanced, professional
C) Rounded (12-16px) — friendly, approachable
D) Pill (9999px) — playful, modern"

### Block 4 — Priorities (2 questions)

**Q10:** "Which pages or sections do you need built first?
List them in priority order. Examples: landing page, hero section, navbar, pricing, features, footer, 404 page, dashboard, onboarding"

**Q11:** "Do you have an existing component library or design system we must respect?
A) Yes — [which one?]
B) No — starting from scratch"

---

## Phase 3: Write brief.json

After all 11 answers, compile them into `.claude/frontend/brief.json`:

```json
{
  "product": {
    "name": "[extracted from Q1 or ask if unclear]",
    "description": "[Q1 answer]",
    "audience": "[Q2 answer]",
    "goal": "[Q3 answer mapped to: conversion/education/retention/engagement]"
  },
  "brand": {
    "adjectives": ["[Q4 word 1]", "[Q4 word 2]", "[Q4 word 3]"],
    "reference": "[Q5 answer or null]",
    "avoid": "[Q6 answer]"
  },
  "tokens": {
    "primaryColor": "[Q7 hex or null]",
    "secondaryColor": null,
    "fontFamily": "[Q8 mapped: sans-serif/serif/display/monospace]",
    "radius": "[Q9 mapped: sharp/medium/rounded/pill]",
    "spacing": "generous"
  },
  "styleTokens": null,
  "styleConflicts": [],
  "priorities": ["[Q10 items in order]"],
  "existingComponents": "[Q11: true/false]",
  "generatedAt": "[today ISO date]"
}
```

---

## Phase 4: KB Harvest

Tell the user: "Running KB harvest from 8 gallery sources. This may take a moment..."

For each gallery source, use WebFetch to get the URL and extract patterns:

| Domain | URL | Extract |
|--------|-----|---------|
| h1 | https://h1gallery.com | Headline text from visible H1 elements |
| cta | https://www.cta.gallery | Button copy and surrounding text |
| hero | https://supahero.io | Layout type, element composition |
| navbar | https://www.navbar.gallery | Nav items, CTA placement |
| 404 | https://www.404s.design | Page titles, copy, CTA text |
| bento | https://bentogrids.com | Grid structure, card count |
| footer | https://www.footer.design | Sections, link groups |
| icons | https://iconify.design | Confirm free sets list |

For each domain, update `kb/<domain>.json`:
- Set `lastRefresh` to current ISO timestamp
- Increment `totalAnalyzed` with count of patterns found
- Populate `patterns[]` with extracted items
- Keep `source` URL unchanged

If a fetch fails (network error or 403), log the failure and continue with the rest.
Set `lastRefresh` to null for failed fetches.

---

## Phase 5: Run Synthesizer

After KB harvest, invoke the `frontend-synthesizer` agent by passing it all KB files and `brief.json`.
The synthesizer will write `styleTokens` and `styleConflicts` back to `brief.json`.

---

## Phase 6: Generate Adapters

Generate three adapter files in `.claude/frontend/adapters/`:

### AGENTS.md (Codex)

Write `.claude/frontend/adapters/AGENTS.md`:

```markdown
# UIForge Agent System

This project uses UIForge — an AI agent kit for frontend UI generation.
Read `.claude/frontend/brief.json` and `.claude/frontend/stack.json` before generating any UI.
Gallery patterns are in `.claude/frontend/kb/`.

## Project stack

Framework: [stack.framework] [stack.version]
CSS: [stack.css]
Component lib: [stack.componentLib or "none"]
Language: [stack.language]

## Design brief

Product: [brief.product.description]
Audience: [brief.product.audience]
Goal: [brief.product.goal]
Style: [brief.brand.adjectives joined by ", "]
Primary color: [brief.tokens.primaryColor or "TBD by synthesizer"]

## Available agents

- **frontend-orchestrator**: Entry point for all build requests
- **frontend-h1**: Headline copy proposals
- **frontend-cta**: CTA button copy and layout
- **frontend-hero**: Above-the-fold layout and elements
- **frontend-navbar**: Navigation structure and mobile pattern
- **frontend-404**: Error page style and copy
- **frontend-bento**: Feature grid layout
- **frontend-footer**: Footer sections and links
- **frontend-icons**: Free icon set selection and mapping
- **frontend-synthesizer**: Reads all patterns → produces style tokens
- **frontend-builder**: Generates framework-native components
- **frontend-qa**: Playwright + axe-core QA

## To build a component

Say: "Build the [component] for this project"
The system reads brief.json and stack.json automatically as context.
```

### .cursorrules (Cursor)

Write `.claude/frontend/adapters/.cursorrules`:

```
# UIForge Frontend Agent System

## Always read before generating UI
- .claude/frontend/brief.json — design brief with product info and style tokens
- .claude/frontend/stack.json — detected framework, CSS, and component library
- .claude/frontend/kb/ — gallery-sourced UI patterns by domain

## Code generation rules
- Match the framework in stack.json exactly
- Apply style tokens from brief.styleTokens when generating components
- All components must be accessible (WCAG AA minimum)
- All components must handle mobile viewports (min 375px)
- Never import from a component library not listed in stack.componentLib
- Use the CSS approach from stack.css (tailwind / scss / styled-components)

## Commands (run in Claude Code)
- /frontend-build <component> — generate a component
- /frontend-refresh — update KB from gallery sources
- /frontend-qa <path> — run accessibility and responsive checks
```

### copilot-instructions.md (GitHub Copilot)

Write `.claude/frontend/adapters/copilot-instructions.md`:

```markdown
# UIForge Frontend Agent System

## Context — read before suggesting UI code

- `.claude/frontend/brief.json` — design brief (product, brand, style tokens)
- `.claude/frontend/stack.json` — framework and toolchain
- `.claude/frontend/kb/` — gallery-sourced UI patterns

## Rules

1. Always generate for the framework in `stack.framework`
2. Use the CSS approach in `stack.css`
3. Only use libraries listed in `stack.componentLib`
4. Apply colors from `brief.styleTokens.colors`
5. Apply typography from `brief.styleTokens.typography.fontFamily`
6. Apply border radius from `brief.styleTokens.radius`
7. All interactive elements need keyboard access and visible focus
8. Mobile-first, minimum viewport 375px

## File placement

Follow paths in `.claude/agents/frontend-builder.md` output naming convention.
```

---

## Phase 7: Done

Tell the user:

```
UIForge initialized for [brief.product.name].

Stack:    [framework] + [css] + [componentLib or "no component lib"]
KB:       [N] domains harvested
Style:    [brief.brand.adjectives] — [one-line style summary]
Adapters: AGENTS.md (Codex) · .cursorrules (Cursor) · copilot-instructions.md (Copilot)

Next step: /frontend-build [brief.priorities[0]]
```
