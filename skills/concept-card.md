# Skill: Concept Card

Run this when something genuinely new is encountered — a Python pattern, an Anthropic API behavior, a retrieval or embedding concept, an async pattern. Generates an Obsidian-ready note. Builds a personal reference library without requiring you to stop mid-session.

Best invoked automatically at the end of `explain-before-implement` and `teach-it-back`. Can also be run standalone.

---

## What triggers a concept card

- First time a pattern is used in the project (e.g., tool-use loop, async context manager)
- A concept that required explanation before it made sense
- Something that surprised you — a gotcha, an unexpected behavior, a constraint
- Any API behavior that isn't obvious from the docs

Do not generate a card for things already well understood. The bar is "this was new to me this session."

---

## The card format

Generate a Markdown file named `[kebab-case-concept-name].md` for Kurt to save in Obsidian under a `CrateDigger/concepts/` folder or similar.

```markdown
---
tags: [cratedigger, concept, [domain-tag]]
date: YYYY-MM-DD
slice: [slice number where this was encountered]
---

# [Concept Name]

## What it is

[2–3 sentences. Plain language. No jargon unless defined. 
What does this thing do or represent?]

## Why it matters for CrateDigger

[1–2 sentences specific to this project. Not generic. 
"This is how the agent decides when it's done calling tools" 
is better than "Tool use is important in agentic AI."]

## Minimal example

```python
# The smallest possible working example, in the context of this project.
# Not copied from docs. Written fresh, in our codebase's style.
```

## The gotcha

[One thing that is non-obvious, counterintuitive, or easy to get wrong.
Every concept has one. Find it.]

## Related concepts

- [[concept-name]] — [one line on the relationship]
- [[concept-name]] — [one line on the relationship]

## Source / further reading

- [Link to Anthropic docs, Python docs, paper, or blog post]
```

---

## Domain tags to use

Choose the most specific applicable tag:

- `python` — language features, stdlib patterns
- `async` — asyncio, async/await patterns
- `anthropic-api` — Claude API, tool use, stop reasons, token counting
- `agent-architecture` — loops, tool orchestration, multi-step reasoning
- `rag` — retrieval, embeddings, chunking, similarity search
- `testing` — pytest patterns, mocking strategies
- `sqlite` — sqlite-utils, sqlite-vec, schema patterns
- `fastapi` — routing, dependency injection, Pydantic integration

---

## Delivery

Output the card as a fenced Markdown code block so Kurt can copy it directly into Obsidian. Do not save it as a file — Obsidian manages its own vault.

After generating, ask: "Anything to adjust before you save this?"

---

*A concept you can explain and find again later is a concept you actually own.*
