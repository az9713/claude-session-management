# Example: Coding Task Prompt

```markdown
# Task

## Goal
Fix the login redirect bug after successful OAuth sign-in.

## Context
Users authenticate successfully but remain on `/login` instead of being redirected to `/dashboard`.

## Inputs
- `src/auth/`
- `src/app/login/`
- `src/middleware.ts`

## Execution Mode
- [x] Edit files and run tests

## Tasks
1. Inspect the smallest relevant auth and login files.
2. Identify why redirect is not firing.
3. Make the minimal patch.
4. Run relevant tests/type checks.
5. Report changed files and remaining risks.

## Scope Boundaries
Use only:
- `src/auth/`
- `src/app/login/`
- `src/middleware.ts`

Ignore unless necessary:
- billing
- database migrations
- unrelated UI components
- generated files
- lock files

## Acceptance Tests
- Successful OAuth sign-in redirects to `/dashboard`.
- Failed sign-in remains on `/login` with an error.
- Type checks pass.
```
