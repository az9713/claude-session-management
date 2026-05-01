# Template Acceptance Matrix

## Purpose

This document explains how each template in this repository satisfies the template acceptance tests. It is intended as a quality-control artifact for maintainers and users who want to understand why the templates are structured the way they are.

## Acceptance Tests

Each production-grade agent template should satisfy these ten tests:

1. Reduce future turns.
2. Reduce irrelevant context.
3. Preserve necessary state.
4. Constrain output format.
5. Prevent broad unnecessary scanning.
6. Specify authority: inspect, propose, edit, test, or deploy.
7. Include success criteria.
8. Avoid vague personality instructions.
9. Produce reusable artifacts.
10. Remain executable by a different model.

## Summary Matrix

| Template | Overall Fit | Main Strength |
|---|---:|---|
| Universal One-Shot Work Order | 9.5/10 | Strong task contract with authority, scope, and acceptance tests |
| Session Handoff | 9.5/10 | Preserves state while discarding obsolete context |
| Project Instructions | 9.0/10 | Compact project-level behavior contract |
| Claude Code Compacting Prompt | 9.0/10 | Controlled compression of coding state |
| Claude Code Session Handoff | 9.5/10 | Strongest state-transfer template for coding sessions |
| Subagent Task | 9.5/10 | Excellent bounded delegation protocol |
| CLAUDE.md | 9.0/10 | Good Claude Code operating constitution |
| Cowork Workspace | 9.0/10 | Enforces clean workspace boundaries |
| instructions.md | 9.0/10 | Local operating rules and memory policy |
| memory.md | 8.5/10 | Durable state artifact; quality depends on maintenance discipline |
| Skill Template | 9.5/10 | Reusable workflow protocol with recovery and versioning |

## 1. Universal One-Shot Work Order

### How it satisfies the tests

| Acceptance Test | Satisfaction Mechanism |
|---|---|
| Reduce future turns | Batches goal, context, inputs, tasks, constraints, output format, and acceptance tests into one prompt. |
| Reduce irrelevant context | Scope Boundaries specify what to use and what to ignore. |
| Preserve necessary state | Captures goal, inputs, constraints, and task list explicitly. |
| Constrain output format | Output Format section defines required structure. |
| Prevent broad scanning | Use-only and ignore lists bound search and inspection. |
| Specify authority | Execution Mode forces inspect/propose/edit/test/deploy choice. |
| Include success criteria | Acceptance Tests define completion. |
| Avoid vague personality instructions | Uses operational constraints instead of tone adjectives. |
| Produce reusable artifacts | Can be stored as `task.md` or copied into any agent session. |
| Cross-model executable | Markdown structure is vendor-neutral. |

### Residual weakness

The user must fill it carefully. If Scope Boundaries are vague, the template cannot prevent broad context ingestion.

## 2. Session Handoff

### How it satisfies the tests

| Acceptance Test | Satisfaction Mechanism |
|---|---|
| Reduce future turns | New session starts with distilled state rather than rediscovery. |
| Reduce irrelevant context | Preserve/Discard section explicitly removes logs, dead ends, and repeated explanations. |
| Preserve necessary state | Objective, Current State, Decisions, Artifacts, Open Questions, and Next Actions preserve continuity. |
| Constrain output format | Fixed handoff sections define the structure. |
| Prevent broad scanning | Relevant Artifacts section tells the next session where to focus. |
| Specify authority | Not primarily an execution template; authority is implicit for continuation. |
| Include success criteria | Handoff acceptance test requires fresh-session continuity. |
| Avoid vague personality instructions | Uses state-transfer fields, not style directives. |
| Produce reusable artifacts | Produces a durable handoff document. |
| Cross-model executable | Any capable model can consume it. |

### Residual weakness

It does not specify execution authority by default. Pair it with the Universal Work Order when resuming action.

## 3. Project Instructions

### How it satisfies the tests

| Acceptance Test | Satisfaction Mechanism |
|---|---|
| Reduce future turns | Encodes stable project behavior once. |
| Reduce irrelevant context | Scope Rules prevent unrelated project knowledge from being dragged into answers. |
| Preserve necessary state | Project, Role, Output Rules, and Reference Files preserve stable project context. |
| Constrain output format | Output Rules define markdown, tables, commands, and acceptance tests. |
| Prevent broad scanning | Reference Files are loaded only when relevant. |
| Specify authority | Not explicit enough for risky code actions; should be paired with task-level templates. |
| Include success criteria | Requires acceptance tests for substantial outputs. |
| Avoid vague personality instructions | Uses concrete operating behaviors. |
| Produce reusable artifacts | Lives as project-level instructions. |
| Cross-model executable | Vendor-neutral markdown. |

### Residual weakness

It is not sufficient alone for destructive code edits. Use it as background policy, not as a full task prompt.

## 4. Claude Code Compacting Prompt

### How it satisfies the tests

| Acceptance Test | Satisfaction Mechanism |
|---|---|
| Reduce future turns | Keeps the same task going after context compression. |
| Reduce irrelevant context | Discard section removes logs, repeated explanations, and abandoned approaches. |
| Preserve necessary state | Preserve section captures implementation state, files, decisions, tests, failures, and tasks. |
| Constrain output format | Required Output section defines exact headings and tables. |
| Prevent broad scanning | File table and next actions keep continuation focused. |
| Specify authority | It is a compaction operation, not an edit command. |
| Include success criteria | Acceptance Test says the next turn should continue without re-asking. |
| Avoid vague personality instructions | Operational compression criteria only. |
| Produce reusable artifacts | Produces compact working state. |
| Cross-model executable | Works as a generic compaction prompt outside Claude Code too. |

### Residual weakness

It does not say whether the next agent may edit files. Pair with a task template after compaction.

## 5. Claude Code Session Handoff

### How it satisfies the tests

| Acceptance Test | Satisfaction Mechanism |
|---|---|
| Reduce future turns | Transfers coding-session state into a new session. |
| Reduce irrelevant context | Includes Failed Approaches and Scope Boundaries to avoid repeated dead ends. |
| Preserve necessary state | Captures repo context, environment, files touched, tests run, decisions, failures, and next actions. |
| Constrain output format | Strong fixed section layout and tables. |
| Prevent broad scanning | Start-with and do-not-inspect sections bound the next session. |
| Specify authority | Authority is not directly chosen, but continuation scope is bounded. |
| Include success criteria | Handoff acceptance test requires continuation without old chat. |
| Avoid vague personality instructions | Uses engineering state fields. |
| Produce reusable artifacts | Produces a durable coding handoff. |
| Cross-model executable | Mostly vendor-neutral except Claude Code naming. |

### Residual weakness

For the resumed session, add an explicit Execution Mode if the next action is risky.

## 6. Subagent Task

### How it satisfies the tests

| Acceptance Test | Satisfaction Mechanism |
|---|---|
| Reduce future turns | Delegates bounded investigation and returns focused findings. |
| Reduce irrelevant context | Scope and Do Not Inspect sections cut noise. |
| Preserve necessary state | Questions, findings, risks, and next action preserve the useful result. |
| Constrain output format | Output Format and word limit constrain response. |
| Prevent broad scanning | Narrow-first method and explicit exclusions prevent repo-wide wandering. |
| Specify authority | Authority checklist is explicit. |
| Include success criteria | Acceptance Tests define what a good subagent result must contain. |
| Avoid vague personality instructions | Operational instructions only. |
| Produce reusable artifacts | Subagent results can be pasted into main context or saved. |
| Cross-model executable | Vendor-neutral except the term subagent. |

### Residual weakness

If the parent agent gives an excessively broad mission, the subagent will still be broad. Mission wording matters.

## 7. CLAUDE.md

### How it satisfies the tests

| Acceptance Test | Satisfaction Mechanism |
|---|---|
| Reduce future turns | Encodes stable coding rules once. |
| Reduce irrelevant context | File Inspection Policy and ignore list prevent noisy file ingestion. |
| Preserve necessary state | Project, rules, boundaries, and references preserve durable repo policy. |
| Constrain output format | Response Format for Code Tasks defines final reporting. |
| Prevent broad scanning | Explicit smallest-file-set policy. |
| Specify authority | Execution Modes define inspect/propose/edit/test/deploy progression. |
| Include success criteria | Requires tests or explanation when tests are not run. |
| Avoid vague personality instructions | Focuses on concrete operating rules. |
| Produce reusable artifacts | Lives as repo-level Claude Code config. |
| Cross-model executable | Can be adapted as AGENT.md for other tools. |

### Residual weakness

It should stay short. If it grows into full documentation, it becomes a context tax.

## 8. Cowork Workspace

### How it satisfies the tests

| Acceptance Test | Satisfaction Mechanism |
|---|---|
| Reduce future turns | README, task, instructions, and memory files make the workspace self-describing. |
| Reduce irrelevant context | Active files are separated from archive and external clutter. |
| Preserve necessary state | Memory and task files preserve durable state and current objective. |
| Constrain output format | task.md defines Required Output and Acceptance Tests. |
| Prevent broad scanning | Workspace rules forbid outside files unless instructed. |
| Specify authority | Authority is handled by instructions.md rather than the folder layout itself. |
| Include success criteria | task.md includes Acceptance Tests. |
| Avoid vague personality instructions | Workspace rules are concrete. |
| Produce reusable artifacts | Creates a reusable folder system. |
| Cross-model executable | Works with any file-aware agent. |

### Residual weakness

A folder layout cannot enforce behavior by itself; it needs `instructions.md` and a disciplined operator.

## 9. instructions.md

### How it satisfies the tests

| Acceptance Test | Satisfaction Mechanism |
|---|---|
| Reduce future turns | Stores stable behavior, context, authority, and memory rules. |
| Reduce irrelevant context | Context Policy restricts use to the workspace. |
| Preserve necessary state | Memory Policy defines what must be saved. |
| Constrain output format | Output Policy defines substantial-work response shape. |
| Prevent broad scanning | Prohibits unrelated project context and archive inspection. |
| Specify authority | Authority Policy explicitly defines allowed modes. |
| Include success criteria | Indirectly supports success by requiring result, decisions, changed artifacts, issues, and next action. |
| Avoid vague personality instructions | Mostly concrete behaviors. |
| Produce reusable artifacts | Lives as a portable operating file. |
| Cross-model executable | Plain markdown, model-neutral. |

### Residual weakness

It would be stronger if each workspace-specific version also named the default authority mode.

## 10. memory.md

### How it satisfies the tests

| Acceptance Test | Satisfaction Mechanism |
|---|---|
| Reduce future turns | Prevents re-explaining durable preferences and decisions. |
| Reduce irrelevant context | Separates durable memory from scratch work. |
| Preserve necessary state | Project summary, constraints, decisions, workflows, pitfalls, and questions preserve state. |
| Constrain output format | Tables and sections constrain memory updates. |
| Prevent broad scanning | Known pitfalls and reusable workflows direct future attention. |
| Specify authority | Not an authority template. |
| Include success criteria | Indirect; memory quality can be evaluated by whether it improves future sessions. |
| Avoid vague personality instructions | Stores concrete preferences, constraints, and decisions. |
| Produce reusable artifacts | Durable local memory file. |
| Cross-model executable | Plain markdown. |

### Residual weakness

Memory files decay if not pruned. Add periodic review.

## 11. Skill Template

### How it satisfies the tests

| Acceptance Test | Satisfaction Mechanism |
|---|---|
| Reduce future turns | Packages repeatable workflow so it does not need to be re-explained. |
| Reduce irrelevant context | When to Use, Do Not Use, and Scope Boundaries prevent over-triggering. |
| Preserve necessary state | Inputs, procedure, quality bar, examples, and version metadata preserve workflow logic. |
| Constrain output format | Output section defines deliverables. |
| Prevent broad scanning | Scope Boundaries define allowed and excluded sources. |
| Specify authority | Procedure can define authority, though an explicit checklist may be added for code skills. |
| Include success criteria | Acceptance Tests and Quality Bar define success. |
| Avoid vague personality instructions | Quality Bar is mostly operational. |
| Produce reusable artifacts | Skill itself is a reusable artifact. |
| Cross-model executable | Mostly portable as a workflow spec. |

### Residual weakness

For coding skills, add an explicit Authority section to match the subagent template.

## Recommended Combinations

| Use Case | Recommended Templates |
|---|---|
| Serious one-off task | Universal One-Shot Work Order |
| Long reasoning session | Session Handoff + Universal One-Shot Work Order |
| Claude Code repo work | CLAUDE.md + Universal One-Shot Work Order + Claude Code Session Handoff |
| Context window getting large | Claude Code Compacting Prompt |
| Delegated codebase investigation | Subagent Task + Claude Code Session Handoff |
| Cowork-style task folder | Cowork Workspace + instructions.md + memory.md |
| Repeated workflow | Skill Template + Acceptance Tests |

## Maintenance Guidance

1. Treat templates like code.
2. Version changes.
3. Track failures.
4. Add examples after real-world use.
5. Remove fields that are not pulling their weight.
6. Keep loaded context short; move detail into referenced files.
7. Prefer concrete constraints over tone instructions.

## Bottom Line

The templates satisfy the acceptance tests because they convert vague prompting into structured control protocols. They define task intent, authority, scope, output format, success conditions, and recovery paths. That is what makes them suitable for GitHub rather than merely useful in a single chat.
