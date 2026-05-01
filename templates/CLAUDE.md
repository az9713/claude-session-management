# CLAUDE.md

## Project
[One-paragraph project description.]

## Core Operating Rules
- Make minimal, surgical changes.
- Prefer simple, typed, maintainable implementations.
- Do not modify unrelated files.
- Do not refactor unless explicitly requested.
- State assumptions before making non-obvious choices.
- Run relevant tests or explain why tests were not run.
- Report exact files changed.

## Safety Boundaries
Do not modify without explicit instruction:
- authentication
- authorization
- billing
- database migrations
- secrets
- production config
- deployment settings
- generated files

## File Inspection Policy
Start with the smallest relevant file set.
Do not inspect broadly unless the narrow pass fails.

Ignore unless explicitly relevant:
- node_modules/
- .next/
- dist/
- build/
- coverage/
- .venv/
- __pycache__/
- lock files
- generated files

## Execution Modes
When a task is ambiguous, infer the safest mode:
1. Inspect only
2. Propose plan
3. Edit files
4. Edit and test
5. Deploy

Default to inspect/propose before editing when risk is high.

## Response Format for Code Tasks
Return:
1. Summary
2. Files changed
3. Commands/tests run
4. Result
5. Remaining risks

## Reference Files
Load only when relevant:
- Architecture: docs/architecture.md
- Coding style: docs/coding-style.md
- Product spec: docs/product.md
- Deployment: docs/deployment.md
- Testing: docs/testing.md
