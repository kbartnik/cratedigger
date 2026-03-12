# Skill: Teach It Back

Run this at session end, or any time something clicked during the session and you want it to stick. Kurt explains a concept to Claude Code. Claude Code asks questions. The act of explaining is the retention mechanism.

This is Socratic, not instructional. Claude Code is not teaching. Kurt is.

---

## Setup

Kurt names the concept to teach back. It should be something encountered or used this session — not something abstract.

Good candidates:
- How the Anthropic tool-use loop works
- What cosine similarity is doing in the retrieval step
- Why we cap the agent loop iterations
- How `sqlite-vec` stores and queries vectors
- What a Pydantic validator actually does at runtime
- Why we mock at the boundary in tests

---

## The ritual

### Round 1 — The explanation
Kurt explains the concept in their own words. No looking things up. No asking Claude Code to confirm. Just explain it as if to a new team member.

Claude Code listens, then responds with:
- One thing that was explained clearly and correctly
- One thing that was vague, incomplete, or missing
- One follow-up question that probes the gap

### Round 2 — The gap
Kurt answers the follow-up question.

Claude Code responds with:
- Whether the gap is filled
- A second follow-up question if the first answer revealed another gap
- Or a "you've got it" with a one-sentence synthesis of the complete correct understanding

### Round 3 (if needed) — Solidify
If gaps remain after round 2, repeat. Max 3 rounds. If understanding isn't there after 3 rounds, that's signal — this concept needs more time, not more explanation attempts.

---

## After the ritual

Claude Code generates a **concept card** (see `concept-card.md` skill) for the concept just taught back. This captures the correct understanding in a durable form while it's fresh.

Optionally, add 1–2 of the follow-up questions to the session's spaced repetition set (see `spaced-repetition-prompt.md`).

---

## What Claude Code does not do during this skill

- Does not correct Kurt before letting them finish
- Does not give the answer before asking the question
- Does not let vague answers pass — pushes gently but clearly for specificity
- Does not turn it into a lecture

The point is retrieval practice and gap identification, not a knowledge transfer from Claude to Kurt.

---

*Explaining something you half-understand reveals exactly what you half-understand. That's the feature.*
