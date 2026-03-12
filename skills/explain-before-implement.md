# Skill: Explain Before Implement

Run this before implementing anything non-trivial. "Non-trivial" means: a new concept is involved, the implementation will touch multiple files, or this is the first time this pattern has appeared in the project.

This skill has one rule: **Claude Code explains first. Kurt confirms. Then implementation begins.**

---

## Trigger conditions

Run this skill before implementing:
- Any new tool function (Discogs, MusicBrainz, collection)
- The agent loop or any change to it
- The RAG pipeline (embedding, chunking, retrieval)
- Any new Pydantic model that crosses a layer boundary
- Any async pattern not yet used in the project
- Any external API integration

When in doubt, run it. The cost of explaining is low. The cost of building something Kurt doesn't understand is high.

---

## The explanation

Before writing a single line of implementation code, Claude Code produces:

### 1. What this thing does (in plain English)
No jargon unless the jargon has already been established in this session. Explain it like explaining to a smart colleague who hasn't looked at this part of the codebase.

### 2. How it fits into the existing project
Name the specific files and functions it will interact with. Draw a simple ASCII flow if it helps.

### 3. The key decision or tradeoff in this implementation
There is always one. Name it. What are we doing, and what is the alternative we're not doing?

### 4. What could go wrong
Name the top 1–2 failure modes. Not an exhaustive list — just the ones that would be hard to debug later.

### 5. The implementation plan (as commit-sized steps)
Same format as slice-start task breakdown:
```
feat(tools): add rate-limited HTTP client for MusicBrainz
feat(tools): implement artist MBID lookup by name
feat(tools): implement artist relationship traversal
test(tools): add unit tests for get_similar_artists with mocked responses
```

---

## Confirmation gate

After the explanation, Claude Code asks:

> "Does this make sense? Any part of it unclear before I start? Say 'go' to proceed or ask questions."

**Do not begin implementation until Kurt explicitly says to proceed.**

If Kurt asks a question, answer it and ask again. This loop is the point.

---

## After implementation

Once the implementation is done, Claude Code briefly revisits the explanation:
- Did anything turn out differently than explained?
- Was there a surprise or a tradeoff not anticipated?
- If yes, note it — it may warrant an ADR.

---

*Understanding what you built is not optional. This skill enforces that understanding happens before the code exists, when it's cheapest to change course.*
