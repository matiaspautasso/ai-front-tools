---
name: frontend-qa
description: >
  UIForge visual QA skill. Triggered by /frontend-qa [path].
  Checks testing tools in stack.json, then runs responsive, accessibility,
  and focus visibility checks via the frontend-qa agent.
  Writes results to .claude/frontend/qa-report.json.
---

# /frontend-qa

## Parse arguments

The skill receives an optional path argument:
- No args → check all components in `src/components/`
- File path (e.g., `src/components/landing/Hero.tsx`) → check that file only
- Directory path (e.g., `src/components/landing/`) → check all components in that directory

## Check testing setup

Read `.claude/frontend/stack.json` → `testing[]`.

If empty:
"No testing tools detected in this project.
To enable UIForge QA, install Playwright:
`npm install -D @playwright/test && npx playwright install`
Then re-run `/frontend-qa`."
Stop.

## Invoke frontend-qa agent

Pass to the `frontend-qa` agent:
- The resolved path(s) to check
- Content of `stack.json`

The agent runs the checks and returns its results.

## Write qa-report.json

Save agent results to `.claude/frontend/qa-report.json`.

## Report to user

After the agent completes:

"QA complete: [path]

Responsive:   mobile [✓/✗]  tablet [✓/✗]  desktop [✓/✗]
Accessibility: [N] critical  [N] warnings
Focus:        [✓/✗]

[If issues found:]
Issues to fix:
- CRITICAL: [issue description] → [fix instruction]
- WARNING: [issue description] → [fix instruction]

Full report: .claude/frontend/qa-report.json"
