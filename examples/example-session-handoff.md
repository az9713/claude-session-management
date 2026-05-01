# Example Session Handoff

```markdown
# Session Handoff

## Objective
Ship a working RSS reader that fetches feeds, summarizes articles locally, and displays them in a web UI.

## Current State
The feed-fetching service works for static RSS URLs. The UI renders article titles and links. Summarization is not wired yet.

## Key Decisions
- Use SQLite for local persistence because the app is single-user and local-first.
- Use Ollama for local summarization to avoid API cost.

## Relevant Artifacts
| Artifact/File | Status | Notes |
|---|---|---|
| `src/lib/rss.ts` | modified | Fetches and parses RSS feeds |
| `src/db/schema.ts` | created | Defines feed and article tables |

## Open Questions
- Which Ollama model should be default?
- Should summaries be generated lazily or during ingestion?

## Failed Approaches / Do Not Repeat
- Do not fetch feeds directly from client components; CORS breaks several feeds.

## Next Actions
1. Add summarization worker.
2. Add summary column to article table.
3. Add UI state for unsummarized articles.

## Acceptance Test for This Handoff
A fresh model session should be able to continue without reading the previous conversation.
```
