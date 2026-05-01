# 21 Ways to Reduce Claude Usage Limits and Replicate the Techniques

## Source note

This document summarizes and operationalizes the uploaded transcript about reducing Claude usage-limit pressure through better context hygiene. The transcript's introduction promises 9 general Claude tips, 10 Claude Code tips, and 6 Claude Cowork tips. The actual transcript contains 21 concrete techniques: 9 general Claude techniques, 8 Claude Code techniques, and 4 Claude Cowork techniques.

---

## Core thesis

The video is fundamentally about **context hygiene**.

Claude usage limits are not only about the plan tier. They are heavily affected by how much irrelevant context Claude must reread on every turn.

Every new message can force the model to reread prior prompts, prior answers, uploaded files, tool definitions, project instructions, `CLAUDE.md`, MCP tool schemas, and sometimes irrelevant folder contents. Over long sessions, most of the token spend can go into rereading old state rather than solving the current task.

The speaker calls the resulting quality degradation **context rot**: as the context grows, the model can become worse at retrieving the right information and worse at answering accurately. The cure is to treat context as scarce working memory, not as an infinite transcript.

The practical mantra:

> Preserve state. Delete noise. Compress deliberately. Route work to the right tool and model.

---

# The 21 techniques

## A. 9 general Claude techniques

These apply to normal Claude chat, project chats, writing sessions, research sessions, and code-adjacent workflows.

---

## 1. Edit the original prompt instead of sending a correction

### What it means

When Claude gives a bad answer, most users send another message:

```text
No, that is wrong. I meant X. Redo it.
```

That is expensive because the conversation now contains:

1. Your original prompt.
2. Claude's bad answer.
3. Your correction.
4. Claude's new answer.

All of that becomes part of the future context.

The better method: **edit your original prompt and regenerate**. This replaces the faulty branch instead of appending more garbage.

### Why it works

Follow-up corrections create **context sediment**. The model has to read the mistake and the correction forever. Worse, the bad answer can still influence future turns.

Bad path:

```text
Prompt -> Bad answer -> Correction -> New answer -> Future turn
```

Clean path:

```text
Edited prompt -> New answer -> Future turn
```

### How to replicate

Use this rule:

> If the current turn is primarily fixing an earlier bad instruction, edit the earlier instruction instead of adding a new correction.

### Example

Bad:

```text
Summarize this paper.

[Claude gives too much detail]

No, make it shorter and focus only on the methods.
```

Better:

```text
Summarize this paper in 500 words.
Focus only on the methods, assumptions, and limitations.
Ignore biography, motivation, and background unless needed.
```

Then regenerate.

### Use especially when

- Claude misunderstood the task.
- You gave incomplete instructions.
- You want a different output format.
- You want a shorter answer.
- You want a different tone.
- You forgot an important constraint.

---

## 2. Batch requests into one prompt

### What it means

Instead of sending three separate messages:

```text
Summarize this.
Now list the main points.
Now suggest a title.
```

Send one well-composed message:

```text
Given the transcript below, do three things:
1. Summarize it in 300 words.
2. Extract the 5 main ideas.
3. Suggest 10 possible titles.
```

Three separate messages cause three context reloads. One message with three tasks causes one reload.

### Why it works

Each separate message forces Claude to reread context. Batching reduces the number of full-context passes. It also improves coherence because Claude can optimize globally rather than locally.

### How to replicate

Use the **one-shot work order** pattern:

```text
Goal:
[What I want done]

Inputs:
[Text, files, links, code, assumptions]

Tasks:
1. [Task A]
2. [Task B]
3. [Task C]

Output format:
[Table / bullets / JSON / markdown / code patch]

Constraints:
[Length, style, exclusions, citation policy, etc.]
```

### Example

Instead of:

```text
Read this transcript.
Summarize it.
Now make it actionable.
Now give me a checklist.
```

Use:

```text
Read the transcript and produce:
1. Executive summary.
2. Full structured summary.
3. List of all techniques.
4. Replication checklist.
5. Failure modes.
6. Suggested daily workflow.

Make it operational, not just descriptive.
```

---

## 3. Start a fresh chat every 15-20 messages

### What it means

Long chats become expensive and noisy. Periodically ask Claude for a summary, then start a fresh chat with only the distilled state.

### Why it works

A long chat contains:

- obsolete paths,
- mistakes,
- discarded plans,
- intermediate drafts,
- false starts,
- duplicated context,
- old files,
- explanations no longer needed.

A fresh chat with a compact handoff preserves the useful state and discards the junk.

### How to replicate

At around 15-20 messages, use this prompt:

```text
Create a compact handoff for a new chat.

Include:
1. Goal of the project.
2. Current state.
3. Decisions already made.
4. Constraints that must be preserved.
5. Files or artifacts involved.
6. Open questions.
7. Next 3 actions.
8. Any mistakes or dead ends to avoid.

Be dense. No filler.
```

Then paste that into a new chat.

### Better version

Use a fixed handoff format:

```markdown
# Session Handoff

## Objective
...

## Current State
...

## Key Decisions
...

## Constraints
...

## Relevant Artifacts
...

## Open Issues
...

## Next Actions
...

## Avoid
...
```

This becomes your portable state vector.

---

## 4. Use the right model for the right task

### What it means

Do not use the highest-cost model for every task. The speaker roughly maps model classes this way:

| Model class | Use case |
|---|---|
| Haiku-like | Formatting, extraction, simple rewriting, routine transformations |
| Sonnet-like | Default workhorse: coding, writing, reasoning, analysis |
| Opus-like | Deep reasoning, architecture, security, hard debugging, major decisions |

The main idea: reserve expensive reasoning for tasks that need it.

### Why it works

A frontier model is overkill for routine transformations. The expensive model should be used where marginal intelligence matters.

### How to replicate

Adopt this routing rule:

| Task | Model choice |
|---|---|
| Clean transcript | Cheap/fast model |
| Convert PDF to markdown | Cheap/fast model or external tool |
| Format notes | Cheap/fast model |
| Summarize simple article | Default model |
| Build a Next.js app | Default or strong coding model |
| Diagnose architecture flaw | Strongest model |
| Security review | Strongest model |
| Design agentic workflow | Strongest model |
| Debug subtle race condition | Strongest model |

### Practical heuristic

Ask:

> Is this task bottlenecked by intelligence or by mechanical throughput?

If mechanical, use cheaper. If intelligence-bottlenecked, use stronger.

---

## 5. Turn off extended thinking by default

### What it means

Extended thinking can generate many output tokens. It should not be left on for routine tasks. Use it selectively for deep work.

### Why it works

Extended reasoning consumes more generated tokens. For trivial tasks, the extra reasoning is waste.

### Use extended thinking for

- architecture decisions,
- complex debugging,
- security review,
- mathematical derivations,
- multi-stage planning,
- high-stakes irreversible choices,
- adversarial evaluation.

### Do not use it for

- formatting,
- summarization,
- extracting bullet points,
- converting notes,
- grammar cleanup,
- simple code edits,
- title generation.

### Replication rule

Before each task, classify:

```text
Task class:
[ ] Mechanical
[ ] Moderate reasoning
[ ] Deep reasoning
```

Only turn on deep thinking for the third category.

---

## 6. Convert files to markdown before uploading

### What it means

PDFs and HTML include layout, images, metadata, boilerplate, and other irrelevant weight. Convert them to markdown before upload when you only need the semantic text.

### Why it works

Markdown is closer to the semantic content the model needs:

```text
PDF/HTML:
layout + metadata + navigation + style + boilerplate + text

Markdown:
mostly text + headings + lists + code blocks + tables
```

### How to replicate

For every document upload, ask:

> Do I need visual layout, or just semantic text?

If semantic text is enough, convert first.

### Workflow

```text
PDF / HTML / webpage
-> extract clean markdown
-> remove nav/footer/ads/legal boilerplate
-> preserve headings/tables/code
-> upload markdown
-> ask Claude to work on it
```

### Good markdown structure

```markdown
# Title

## Abstract / Summary

## Section 1

Important text...

## Table: Results

| Metric | Value |
|---|---|

## Notes
...
```

### Avoid

- uploading 80-page PDFs when you only need 3 sections,
- uploading HTML pages with navigation/sidebar/ads,
- uploading screenshots when OCR text is available,
- pasting raw webpage dumps.

---

## 7. Use Projects for repeated documents

### What it means

If you use the same files repeatedly, put them in a Claude Project instead of uploading them again in every chat. Repeated uploads can cause repeated retokenization of the same documents.

### Why it works

A project is a stable context container. It avoids repeatedly carrying the same boilerplate into unrelated chats.

### How to replicate

Create project-level knowledge for stable references:

```text
Project:
AI Tutor-in-a-Box

Knowledge:
- product spec
- target learner profile
- style guide
- architecture notes
- curriculum outline
- terminology glossary
```

Then each chat only needs the task-specific prompt.

### Keep project instructions short

Keep project instructions concise. The speaker recommends under about 500 words and explicitly instructing Claude to be concise.

A good project instruction:

```text
You are helping build AI Tutor-in-a-Box, a rigorous AI-assisted physics tutor for advanced engineers.

Default output:
- concise,
- technically precise,
- operational,
- with assumptions stated.

When creating artifacts:
- use markdown,
- include checklists,
- include implementation details,
- avoid motivational filler.

Ask for clarification only when ambiguity blocks execution.
```

---

## 8. Use the session reset trick

### What it means

The speaker claims Claude usage windows start with the first message in a time window, not when you log in. His tactic: send a small early prompt, then do heavy work later so your active work overlaps with the reset boundary.

### Caution

Treat this as **platform-behavior-dependent**. Usage-window mechanics can change. But the broader tactic is clear: align heavy work with reset timing.

### How to replicate

Early in the day, send a tiny prompt:

```text
Initialize session. No output needed.
```

Then later, run the main work session closer to the reset window.

### More robust version

Track your own usage windows manually:

```markdown
# Claude Usage Log

Date:
First message time:
Heavy session start:
Limit warning time:
Reset observed:
Notes:
```

After one week, you will know your own usage rhythm.

---

## 9. Work off-peak when possible

### What it means

The speaker claims peak hours can burn sessions faster or feel more constrained. He recommends evenings, weekends, and early mornings for scheduled heavy work.

### Caution

This may depend on Anthropic's current usage policy, load management, and plan. Do not treat it as a guaranteed law. But operationally, scheduling deep work during less congested periods is still sensible.

### How to replicate

Classify work:

| Work type | Schedule |
|---|---|
| Short questions | Anytime |
| Heavy code generation | Off-peak |
| Transcript processing | Off-peak |
| Bulk document analysis | Off-peak |
| Architecture sessions | Off-peak |
| Project bootstrapping | Off-peak |

### Better operating pattern

Do prep work during peak hours:

```text
- collect files
- clean markdown
- write task spec
- define acceptance tests
- prepare repo
```

Then execute expensive model work off-peak.

---

# B. 8 Claude Code techniques

This is the highest-leverage section for a developer. The underlying issue: Claude Code can silently load context from tools, MCP servers, `CLAUDE.md`, skills, repo files, and settings before you type anything.

---

## 10. Run `/context` before typing anything

### What it means

At the start of a Claude Code session, run:

```text
/context
```

The speaker says many users are already tens of thousands of tokens deep before their first real prompt because tools, skills, MCP servers, and `CLAUDE.md` load silently.

### Why it works

You cannot optimize what you cannot see. `/context` gives you a context budget diagnostic.

### How to replicate

Start every Claude Code session like this:

```text
/context
```

Then inspect:

- loaded files,
- loaded instructions,
- MCP tool schemas,
- skills,
- current context size,
- irrelevant baggage.

### Operating rule

Do not begin serious work until you know:

```text
What is loaded?
What is unnecessary?
What can be removed?
```

---

## 11. Disconnect unused MCP servers

### What it means

MCP servers may load tool definitions into context even when you do not call them. The recommendation is to run `/mcp` and disconnect anything not needed for the current task.

### Why it works

MCP servers are powerful but token-expensive. A server with many tools can pollute every turn.

### How to replicate

At session start:

```text
/mcp
```

Then disable irrelevant servers.

| Current task | Keep | Disable |
|---|---|---|
| Local refactor | Filesystem, git | Browser, Slack, Gmail, calendar |
| Web research | Browser/search | Database, deployment |
| Deploy to Vercel | Vercel, git | Gmail, calendar, design tools |
| Code review | Git, filesystem | Unrelated APIs |

### Rule

Use the **minimum sufficient tool surface**.

MCP should be treated like imported Python libraries: do not import the universe.

---

## 12. Replace MCP servers with CLIs where possible

### What it means

MCP tool definitions cost tokens just by being present, whereas CLI tools only cost tokens when called. Replace MCP with CLI alternatives where possible.

### Why it works

A CLI can be invoked on demand:

```bash
git status
npm test
rg "pattern"
python script.py
```

Claude does not need to carry a giant tool schema for each CLI command.

### How to replicate

Prefer CLI for stable developer tasks:

| Need | Prefer |
|---|---|
| Search code | `rg`, `grep` |
| Inspect repo | `tree`, `ls`, `find` |
| Git state | `git status`, `git diff` |
| Tests | `pytest`, `npm test`, `vitest` |
| Formatting | `prettier`, `ruff`, `black` |
| Type checking | `tsc`, `mypy`, `pyright` |
| Local build | `npm run build` |

Use MCP when:

- the API interaction is complex,
- auth/session management is valuable,
- structured tool output matters,
- the model needs interactive external state.

### High-leverage rule

> Use MCP for high-level external workflows. Use CLI for local deterministic operations.

---

## 13. Use `/clear` between unrelated tasks

### What it means

When switching from one unrelated task to another, run:

```text
/clear
```

This clears conversational clutter while files and `CLAUDE.md` remain available.

### Why it works

A bug-fix conversation should not pollute a new feature implementation.

Bad sequence:

```text
Fix login bug -> refactor auth -> add dashboard -> write landing page copy
```

Better:

```text
Fix login bug
/clear
Add dashboard
/clear
Write landing page copy
```

### How to replicate

Run `/clear` whenever the task boundary changes:

| Boundary | Use `/clear`? |
|---|---|
| Same bug, next file | No |
| Bug fix -> feature | Yes |
| Implementation -> marketing copy | Yes |
| Frontend -> backend if same feature | Maybe |
| Refactor -> deploy | Yes |
| Exploration -> final implementation | Yes |

### Mental model

`/clear` is a **context garbage collector**.

---

## 14. Use `/compact` before context is nearly full

### What it means

Do not wait until automatic compaction near the limit. Run `/compact` manually around 50% context if continuing the same task. Tell Claude what to preserve.

### Why it works

Late compaction happens after context rot has already degraded performance. Early controlled compaction preserves the right state.

### How to replicate

At roughly mid-context, run:

```text
/compact
```

Then specify what to preserve:

```text
Preserve:
1. Current objective.
2. Files modified.
3. Design decisions.
4. Test failures and fixes tried.
5. Remaining tasks.
6. Constraints and acceptance tests.

Discard:
1. Dead-end approaches.
2. Long command outputs.
3. Repeated explanations.
4. Old logs that are no longer relevant.
```

### Better prompt

```text
Before compacting, create a compact working state.

Keep:
- objective,
- current repo state,
- modified files,
- decisions,
- constraints,
- tests run,
- known failures,
- next action.

Discard:
- verbose logs,
- abandoned approaches,
- repeated explanations,
- irrelevant file contents.
```

---

## 15. Use rewind/restore when Claude goes off the rails

### What it means

The transcript refers to `/re`, apparently shorthand for a rewind/restore command. The speaker says Claude Code snapshots code before edits, allowing you to undo to a restore point.

### Why it works

When an agent makes a bad multi-file edit, do not spend 10 turns arguing with it. Rewind and resume from a clean state.

### How to replicate

When Claude makes a bad edit:

1. Stop the run.
2. Use the restore/rewind command available in your Claude Code environment.
3. Pick the last good checkpoint.
4. Restart with a stricter prompt.

### Recovery prompt

```text
The previous approach was wrong. Restart from the restored state.

Do not modify files yet.

First:
1. Inspect the relevant files.
2. Explain the minimal patch.
3. List exact files to change.
4. Wait for my approval before editing.
```

### Key principle

Rollback beats repair when the trajectory is contaminated.

---

## 16. Use session handoff instead of compacting when appropriate

### What it means

At around 60% context, ask Claude for a full handoff, then `/clear` or start a fresh session and paste the handoff. The transcript's handoff fields are: what started, what was decided, what remains open, and which files matter.

### Why it works

Compaction is lossy and model-controlled. A handoff is explicit and user-controlled.

### Replication prompt

```text
Create a full Claude Code session handoff.

Include:

## Goal
What we are trying to accomplish.

## Repository Context
Relevant project structure and technologies.

## Files Touched
List each file and what changed.

## Decisions Made
Important design, API, architectural, or UX decisions.

## Current State
What works, what is broken, what is partially done.

## Tests / Commands Run
Include command, result, and interpretation.

## Open Problems
What still needs to be solved.

## Next Actions
Ordered checklist.

## Do Not Repeat
Dead ends, failed hypotheses, or rejected approaches.

Keep it dense enough to paste into a new Claude Code session.
```

Then:

```text
/clear
```

Paste the handoff.

### When handoff is better than compact

| Situation | Use |
|---|---|
| Continuing same task briefly | `/compact` |
| Switching to new phase | Handoff |
| Context is messy | Handoff |
| Task has many decisions | Handoff |
| Old session contains many failed attempts | Handoff |
| You need auditability | Handoff |

---

## 17. Use subagents for heavy tasks

### What it means

For tasks involving lots of file reading or heavy output, spawn a subagent. Let it do dirty work in its own context and return a clean summary. The speaker suggests cheaper models for grunt work and stronger models for main-session reasoning.

### Why it works

The main session remains clean. The subagent absorbs noisy context.

### Good subagent tasks

- scan all files for a pattern,
- summarize a large codebase area,
- inspect logs,
- compare multiple implementations,
- generate a test inventory,
- audit dependency usage,
- produce a migration map.

### Main session should keep

- architecture,
- decisions,
- final synthesis,
- prioritization,
- risky edits,
- acceptance criteria.

### Subagent prompt example

```text
Subagent task:

Inspect the authentication subsystem only.

Return:
1. Relevant files.
2. Current auth flow.
3. Bugs or inconsistencies.
4. Minimal change recommendations.
5. Risks.

Do not edit files.
Do not summarize unrelated code.
Keep output under 800 words.
```

### Higher-level pattern

```text
Main agent = executive function
Subagent = bounded investigation
```

This is exactly how to operate coding agents.

---

## 18. Clean up `CLAUDE.md` and settings

### What it means

`CLAUDE.md` can load repeatedly, so keep it short: core rules only, under about 200 lines. Move details into reference files with one-line pointers. The speaker also recommends tuning settings: autocompact threshold, bash output length, and deny rules for irrelevant folders like `node_modules`, build artifacts, and lock files.

### Why it works

A bloated `CLAUDE.md` becomes a permanent token tax. Better architecture:

```text
CLAUDE.md = router / constitution
reference files = detailed policies loaded on demand
```

### Replication pattern

Bad `CLAUDE.md`:

```markdown
# Project Rules

[900 lines of coding style, architecture, examples, deployment notes, API docs, UX copy, old decisions...]
```

Better:

```markdown
# CLAUDE.md

## Project
This is a Next.js + TypeScript SaaS app.

## Core Rules
- Make surgical changes.
- Run tests before finalizing.
- Prefer simple, typed implementations.
- Do not modify auth, billing, or migrations without explicit instruction.
- Keep outputs concise.

## Reference Files
- For architecture: docs/architecture.md
- For coding style: docs/coding-style.md
- For deployment: docs/deployment.md
- For product rules: docs/product-spec.md

Load reference files only when relevant.
```

### Add deny/exclusion rules

Exclude:

```text
node_modules/
.next/
dist/
build/
coverage/
*.lock
package-lock.json
pnpm-lock.yaml
yarn.lock
.venv/
__pycache__/
```

### Why lock files are tricky

Lock files can be relevant for dependency debugging, but they are usually huge. Default deny is sensible; selectively allow only when dependency resolution is the task.

---

# C. 4 Claude Cowork techniques

The Cowork section is about workspace hygiene: clean folder, explicit memory, external preprocessing, and reusable skills.

---

## 19. Point Cowork at a clean dedicated folder

### What it means

Do not give Cowork a messy directory full of irrelevant files. Create a dedicated working folder with only task-relevant materials.

### Why it works

If Cowork can scan irrelevant files, you may pay for irrelevant files. Worse, the model may reason from stale or unrelated material.

### How to replicate

For each project phase:

```text
cowork-workspace/
  instructions.md
  memory.md
  task.md
  inputs/
  outputs/
  references/
```

Only put relevant files inside.

### Example

For a video transcript summarization workflow:

```text
video-summary-workspace/
  instructions.md
  memory.md
  task.md
  inputs/
    transcript.md
  outputs/
    summary.md
    checklist.md
```

Do not point it at:

```text
Downloads/
Desktop/
entire-monorepo/
all-client-work/
```

### Rule

Cowork should see a **surgical workspace**, not your digital attic.

---

## 20. Build a local memory system

### What it means

The speaker recommends two files in the working folder:

```text
instructions.md
memory.md
```

`instructions.md` says how Claude should behave. `memory.md` stores project/user facts Claude should preserve.

He suggests adding an instruction like:

```text
Whatever new information surfaces during a session, update the relevant memory file.
```

### Why it works

You control memory explicitly. It becomes portable across tools, models, and sessions.

### Replication template

`instructions.md`:

```markdown
# Instructions

## Role
You are assisting with [project name].

## Default Behavior
- Be concise but complete.
- Preserve technical precision.
- Prefer operational checklists.
- State assumptions.
- Avoid filler.

## Output Standards
- Use markdown.
- Use tables for comparisons.
- Include commands where useful.
- Include acceptance tests for implementation tasks.

## Memory Rule
When durable information about the project emerges, update memory.md.
Do not store transient scratch notes unless they affect future work.

## File Rule
Only inspect files relevant to the current task.
Ask before broad scans.
```

`memory.md`:

```markdown
# Memory

## Project
...

## User Preferences
...

## Architecture Decisions
...

## Reusable Workflows
...

## Current Constraints
...

## Known Pitfalls
...
```

### Better version

Split memory into three files:

```text
memory/project.md
memory/user-preferences.md
memory/decisions.md
```

This prevents one giant memory file from becoming another context tax.

---

## 21. Use other tools for research; reserve Cowork for execution

### What it means

Do PDF conversion, scraping, and bulk research in other tools first, then bring clean outputs into Cowork. Save Cowork for writing, building, and important decisions.

### Why it works

Research ingestion is noisy. Execution benefits from clean inputs.

### Replication pipeline

```text
Raw material
-> external extraction/research
-> cleaned markdown
-> distilled notes
-> Cowork execution
```

### Example

For a market research memo:

```text
1. Use browser/search tools to collect sources.
2. Extract key facts into markdown.
3. Remove duplicate paragraphs and boilerplate.
4. Bring only the clean evidence pack into Cowork.
5. Ask Cowork to produce the memo.
```

### Good Cowork input

```markdown
# Evidence Pack

## Question
Should we build X?

## Sources
1. Source A — key facts
2. Source B — key facts
3. Source C — key facts

## Known Constraints
...

## Required Output
Investment memo with bull/base/bear case.
```

### Bad Cowork input

```text
Here are 17 raw PDFs, 30 links, and a folder of random notes. Figure it out.
```

That is how you burn context.

---

## Additional Cowork technique: Build skills for repeatable workflows

The transcript counts this as the fourth Cowork tip. Because the preceding numbering treats the transcript as 21 total concrete techniques, this item is best understood as part of the Cowork toolkit. If you want an exact one-through-21 list, combine this with Technique 21 as a two-part execution principle: **use external tools for research and encode repeatable execution as skills**.

### What it means

For repeated workflows, build a Claude Skill. A skill packages the process so you do not repeatedly explain it. The transcript says only the skill description loads upfront; full contents load on demand when triggered.

### Why it works

Repeated prompting is waste. A skill makes the workflow reusable, compressed, and consistent.

### Good candidates for skills

- transcript summarization,
- YouTube workflow extraction,
- investment memo generation,
- code review,
- PRD drafting,
- design critique,
- Claude Code repo bootstrap,
- earnings-call analysis,
- paper-reading protocol,
- medical-report interpretation checklist,
- AI-agent architecture review.

### Skill structure

```text
skill-name/
  SKILL.md
  examples/
  templates/
  scripts/
```

### `SKILL.md` template

```markdown
# Skill: Transcript Workflow Extractor

## Purpose
Convert raw creator transcripts into reproducible operating workflows.

## When to Use
Use when the user provides a transcript and asks to summarize, extract techniques, or replicate the workflow.

## Inputs
- transcript
- optional outline
- optional target user goal

## Process
1. Identify the speaker's core thesis.
2. Extract every named technique.
3. Group techniques by workflow phase.
4. Explain why each technique works.
5. Convert each technique into a replication step.
6. Add templates, prompts, commands, and checklists.
7. Identify missing assumptions or dubious claims.
8. Produce an operator-grade implementation plan.

## Output
- Executive summary
- Technique table
- Detailed explanation
- Replication checklist
- Failure modes
- Templates/prompts
```

### Why this matters

The skill converts one-off knowledge into a reusable cognitive machine. This is the highest-leverage move in the whole video for someone building a solo AI operating system.

---

# Practical replication system

## 1. Start every Claude Code session with a diagnostic

```text
/context
/mcp
```

Then remove irrelevant MCP servers.

---

## 2. Use this routing table

| Task type | Context strategy |
|---|---|
| Small chat task | Batch prompt |
| Bad response | Edit original prompt |
| Long chat | Handoff to new chat |
| Repeated docs | Project knowledge |
| Large PDF/webpage | Convert to markdown first |
| Coding task | `/context`, `/mcp`, clean `CLAUDE.md` |
| Unrelated task switch | `/clear` |
| Same task, long context | `/compact` |
| Messy/failed coding session | Rewind or handoff |
| Bulk repo scan | Subagent |
| Cowork task | Dedicated folder |
| Repeated workflow | Skill |

---

## 3. Use this universal handoff prompt

```text
Create a dense handoff for a fresh session.

Include:
1. Objective.
2. Current state.
3. Key decisions.
4. Relevant files/artifacts.
5. Constraints.
6. Open questions.
7. Failed approaches to avoid.
8. Next actions.

Make it compact, precise, and sufficient for a new model session.
```

---

## 4. Use this clean prompt template

```text
Goal:
[Desired outcome]

Context:
[Only necessary background]

Inputs:
[Files/text/data]

Tasks:
1. ...
2. ...
3. ...

Constraints:
- ...
- ...

Output format:
[Exact format]

Acceptance tests:
- ...
- ...
```

This implements Technique 1 and Technique 2 automatically: fewer follow-ups, better batching.

---

## 5. Use this `CLAUDE.md` skeleton

```markdown
# CLAUDE.md

## Project
[One paragraph description.]

## Rules
- Make minimal, surgical changes.
- Prefer simple, typed, maintainable code.
- Do not modify unrelated files.
- Run relevant tests before final response.
- Report exact files changed.
- Be concise.

## Safety
- Do not touch auth, billing, migrations, or secrets without explicit instruction.
- Do not overwrite user work.
- Ask before large refactors.

## Reference Files
- Architecture: docs/architecture.md
- Style: docs/coding-style.md
- Product: docs/product.md
- Deployment: docs/deployment.md

Load reference files only when relevant.
```

---

## 6. Use this Cowork folder template

```text
task-workspace/
  instructions.md
  memory.md
  task.md
  inputs/
  outputs/
  references/
```

`task.md`:

```markdown
# Task

## Objective
...

## Inputs
...

## Required Output
...

## Constraints
...

## Acceptance Tests
...
```

---

# Critique of the 21 techniques

## Strong techniques

These are genuinely high-leverage:

1. Edit instead of follow-up.
2. Batch prompts.
3. Fresh chat with handoff.
4. Convert documents to markdown.
5. Use projects for repeated docs.
6. `/context` before coding.
7. Disconnect unused MCP servers.
8. Prefer CLI over MCP where possible.
9. `/clear` between unrelated tasks.
10. Manual handoff.
11. Subagents for noisy investigation.
12. Clean `CLAUDE.md`.
13. Dedicated Cowork folder.
14. Explicit local memory.
15. Skills for repeatable workflows.

These are not hacks. They are sound context-engineering principles.

## Platform-dependent techniques

These may work, but verify them against your own account behavior:

1. Session reset trick.
2. Off-peak usage.
3. Exact token-savings numbers.
4. Exact compaction thresholds.
5. Exact slash-command names if Claude Code changes.

Use them experimentally, not dogmatically.

## The deeper principle

The real lesson is not merely "save tokens." The real lesson is:

> Treat context as scarce working memory, not as an infinite transcript.

For serious AI work, you want a **context architecture**:

```text
Ephemeral scratchpad -> compact handoff -> durable project memory -> reusable skill
```

That is the move from casual prompting to an actual AI operating system.
