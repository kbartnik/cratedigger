# Skill: Session Start

Run this at the beginning of every development session before writing any code.

---

## 1. Orient

Read `CLAUDE.md` in full if this is your first message in the session.

State out loud (in your response):
- What project/slice is active
- The single most important thing to accomplish this session
- Any known blockers or open questions from last session

## 2. Check the repo state

```bash
git status
git log --oneline -5
```

Report:
- Are there uncommitted changes? If so, what are they and why?
- What was the last commit? Does it match what CLAUDE.md says is current?

## 3. Confirm the active slice

Read the slice definition from `CLAUDE.md` (or the kickoff doc) and confirm:
- Which slice is in progress
- What the **done condition** is (the specific test that must pass)
- What is explicitly **out of scope** for this slice

If there is no active slice, ask Kurt to name one before proceeding.

## 4. Run the test suite

```bash
pytest tests/ -v --ignore=tests/integration
```

Report the result. If tests are failing at session start, resolve that before anything else — do not add new code on top of a broken baseline.

## 5. State the plan

In 3–5 bullet points, describe exactly what will be done this session. No more than what fits in ~90 minutes of focused work. If the scope feels larger than that, flag it and ask Kurt to help trim.

Get explicit confirmation before proceeding.

---

*Session start complete. Do not skip any step — orientation is load-bearing, especially after time away from the project.*
