# Skill: Architecture Decision Record (ADR)

Run this when a non-obvious decision is made — one that future-Kurt will look at and wonder "why did I do it this way?" The bar is not "big decision." The bar is "if I forgot this, I'd probably make the wrong choice again."

Good triggers for CrateDigger:
- Choosing a specific embedding model
- Deciding how to chunk collection data for RAG
- Choosing the tool loop iteration cap
- Picking a specific Discogs API endpoint over another
- Any time you say "we could also do X, but we're doing Y because..."

---

## 1. Name the decision

State it as a question that has been answered:

> "Which embedding model should we use for collection RAG?"
> "Should the agent retry failed tool calls or fail fast?"
> "How should we represent 'already owned' records in the tool loop?"

If you can't phrase it as a question, it may not be a decision worth recording yet.

## 2. Generate the ADR

Create `docs/decisions/NNN-short-kebab-title.md` where NNN is the next sequential number (001, 002, etc.).

Fill in this template:

```markdown
# NNN — [Short Title]

**Date:** YYYY-MM-DD  
**Status:** Accepted  
**Slice:** [which slice this decision belongs to]

## Context

[2–4 sentences. What situation forced this decision? What constraints existed?
What were we trying to achieve? Be specific to CrateDigger, not generic.]

## Options considered

**Option A — [name]**
[1–2 sentences on what this would look like and its tradeoffs]

**Option B — [name]**
[1–2 sentences on what this would look like and its tradeoffs]

[Add more if relevant. Don't list options that were never seriously considered.]

## Decision

We chose **Option [X]** because [concrete reason tied to the context above].

## Consequences

- [What becomes easier as a result]
- [What becomes harder or is deferred]
- [Any follow-on decisions this creates]

## Revisit if...

[Specific condition under which this decision should be reconsidered.
E.g., "Revisit if collection grows beyond 5,000 records and retrieval latency becomes noticeable."]
```

## 3. Update the ADR index

In `docs/decisions/README.md`, add a line to the index table:

```markdown
| 001 | [Short Title](001-short-title.md) | Accepted | Which embedding model to use |
```

## 4. Commit

```bash
git add docs/decisions/
git commit -m "docs(adr): NNN — [short title]"
```

---

## What makes a good ADR

**Good:** Specific to your situation, captures the reasoning not just the outcome, names the tradeoffs honestly, has a revisit condition.

**Bad:** Generic best-practice recitation, "we chose X because X is good," no mention of what was rejected or why.

The test: if you read this in 6 months without remembering the context, would it explain why the code is the way it is? If yes, it's a good ADR.

---

*Decisions without records are decisions that get re-litigated from scratch. Write the record.*
