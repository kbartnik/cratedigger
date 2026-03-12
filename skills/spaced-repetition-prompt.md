# Skill: Spaced Repetition Prompt

Run this at session end, after the session summary is generated. Produces 3–5 questions about what was built or learned this session. These questions are presented at the start of the *next* session, before any code context is loaded.

This is lightweight retrieval practice. Not flashcards. Not a quiz app. Just questions in context.

---

## Generating the questions

Review what was covered this session:
- Concepts encountered (especially any concept cards generated)
- Decisions made (especially any ADRs written)
- Patterns used for the first time
- Gotchas hit

Generate 3–5 questions. Rules:

**Questions must be:**
- Answerable from memory, without looking at code (if you know it)
- Specific to CrateDigger, not generic ("How does the Discogs rate limiter work in our implementation?" not "What is rate limiting?")
- Varied in type — not all factual, not all conceptual

**Question types to mix:**
- *Recall*: "What are the four tools the agent can currently call?"
- *Explain*: "Why does the agent loop check `stop_reason` before executing tools?"
- *Trace*: "Walk through what happens when `search_discogs` returns zero results."
- *Predict*: "What would break first if we removed the iteration cap from the agent loop?"
- *Justify*: "Why did we choose `all-MiniLM-L6-v2` over a larger embedding model?"

---

## Format

Output as a fenced block for Kurt to paste into the session summary (Obsidian note):

```markdown
## Retrieval questions for next session

Answer these before loading any code context at the start of the next session.

1. [question]
2. [question]
3. [question]
4. [question — optional]
5. [question — optional]
```

---

## How to use at session start

At the next session start, before running `session-start.md`, Kurt answers these questions from memory — out loud or in writing. Then Claude Code checks the answers against the codebase.

This is not graded. The goal is to surface gaps before the session begins, so the session can address them, rather than discovering the gap mid-implementation when it costs more.

If Kurt can't answer a question, that's the most valuable outcome. It identifies what needs deliberate review or reinforcement.

---

## Over time

These questions accumulate in the Obsidian session notes. Occasionally (every 4–6 sessions), Kurt can look back at earlier question sets and re-answer them. The ones that are still hard are the ones that need more reps.

No app required. The discipline is the system.

---

*You don't remember what you review. You remember what you retrieve. These questions are the retrieval.*
