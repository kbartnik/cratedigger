# Skill: Session End

Run this when Kurt signals the session is over (e.g. "that's all for tonight", "let's wrap up", "calling it").

---

## 1. Commit any clean work

If there is uncommitted work that is in a passing state:

```bash
pytest tests/ -v --ignore=tests/integration
git diff --stat
```

If tests pass, prompt Kurt with a suggested conventional commit message and wait for approval before committing.

If tests are failing, **do not commit**. Instead, note exactly what is broken and why in the session summary.

## 2. Stash or note any in-progress work

If there is incomplete work that shouldn't be committed:

```bash
git stash push -m "wip: <brief description>"
```

Note the stash in the session summary so Kurt knows to pop it next session.

## 3. Update CLAUDE.md

Confirm that `CLAUDE.md` reflects current reality:
- Active slice and its status (in progress / done)
- Any decisions made this session that affect architecture or approach
- Any new environment variables or dependencies added

If updates are needed, propose the exact edits and wait for Kurt's approval.

## 4. Generate the session summary

Produce a fenced Markdown block Kurt can paste into Obsidian:

```markdown
## CrateDigger — Session [DATE]

### What was done
- 

### Decisions made
- 

### Current state
- Active slice: 
- Tests passing: yes / no
- Anything stashed: 

### Continuation prompt
> Paste this at the start of the next session to restore context fast.
"We are working on CrateDigger. The active slice is [X]. Last session we [brief summary]. 
The done condition is [specific test]. Run the session-start skill before doing anything."

### Next session priorities
1. 
2. 
3. 

### Open questions / parking lot
- 
```

## 5. Mini-lesson

End with a short (5–10 line) lesson on one of the following, chosen for relevance to what was worked on this session:

- A Python pattern used or encountered
- An Anthropic API concept (tool use, stop reasons, token counting, etc.)
- An agentic architecture concept (RAG, retrieval strategies, evaluation)
- A testing pattern or insight

Keep it concrete. One concept, one example, one "why it matters."

---

*Good session. The summary is the contract with future-Kurt. Make it honest.*
