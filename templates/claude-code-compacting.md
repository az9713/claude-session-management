# Claude Code Compacting Prompt

```markdown
Before compacting, create a compact working state.

## Preserve
- Objective
- Current implementation state
- Files modified or inspected
- Key decisions and rationales
- Constraints that still apply
- Tests or commands run
- Known failures
- Remaining tasks
- User preferences that affect implementation

## Discard
- Verbose logs
- Repeated explanations
- Abandoned approaches
- Old command outputs
- Irrelevant file contents
- Speculation that did not affect decisions

## Required Output
Return a compact state with these sections:

### Objective
...

### Current State
...

### Files
| File | Status | Notes |
|---|---|---|

### Decisions
...

### Commands / Tests Run
| Command | Result | Interpretation |
|---|---|---|

### Known Issues
...

### Next Actions
1. ...
2. ...
3. ...

## Acceptance Test
After compaction, the next turn should be able to continue the same task without asking what happened earlier.
```
