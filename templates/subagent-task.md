# Subagent Task

```markdown
# Subagent Task

## Mission
[State the bounded investigation or generation task.]

## Scope
Inspect only:
- [file/dir/module]
- [file/dir/module]

Do not inspect:
- unrelated modules
- dependency folders
- generated files
- build artifacts
- logs over [N] lines unless directly relevant

## Authority
- [x] Inspect only
- [ ] Propose changes
- [ ] Edit files
- [ ] Run tests
- [ ] Deploy

## Questions to Answer
1. [Question 1]
2. [Question 2]
3. [Question 3]

## Required Method
1. Start with the narrowest relevant files.
2. If broader search is needed, explain why.
3. Do not modify files.
4. Return only findings relevant to the mission.

## Output Format
Return under [N] words.

Include:
1. Summary
2. Relevant files
3. Findings
4. Risks
5. Recommended next action

## Acceptance Tests
The subagent result is successful if:
- It answers the listed questions.
- It does not include unrelated repo summaries.
- It identifies exact files or evidence.
- It gives a clear next action.
```
