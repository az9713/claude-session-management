# Template Acceptance Tests

Use this checklist to evaluate whether a template is production-grade.

## Checklist

1. Does it reduce future turns?
2. Does it reduce irrelevant context?
3. Does it preserve necessary state?
4. Does it constrain output format?
5. Does it prevent broad unnecessary scanning?
6. Does it specify authority: inspect, propose, edit, test, or deploy?
7. Does it include success criteria?
8. Does it avoid vague personality instructions?
9. Does it produce reusable artifacts?
10. Can a different model execute it reliably?

## Scoring

| Score | Meaning |
|---|---|
| 0-5 | Weak prompt |
| 6-7 | Usable but brittle |
| 8-8.5 | Good operating template |
| 9-9.5 | Production-grade |
| 10 | Rare; validated across many tasks and models |

## Hardening moves

- Add execution mode.
- Add scope boundaries.
- Add ignore lists.
- Add acceptance tests.
- Add clarification policy.
- Add recovery procedure.
- Add version metadata.
