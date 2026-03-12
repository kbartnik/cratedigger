# Skill: Post-Commit

Run this immediately after a successful commit. Lightweight — this is a 60-second reset, not a ceremony.

---

## 1. Confirm the commit landed

```bash
git log --oneline -3
```

Verify the message and scope look right. If something is wrong, fix it now with `git commit --amend` (before any push).

## 2. State what just changed

In one sentence, say what the codebase can do now that it couldn't before this commit. This is not for Claude — it's a forcing function to ensure the commit was meaningful and self-contained.

Examples:
- "The agent can now call Discogs and return a list of matching releases."
- "The collection table exists and can accept records via the seed script."

If you can't write that sentence, the commit may have been too small or too unfocused. Note it and adjust the next one.

## 3. Update the task list

Cross off the completed task from the slice task breakdown (defined in slice-start). Name the next task.

## 4. Check for drift

Ask: did this commit do anything outside the current slice scope?

- **If yes**: was it intentional? If it was necessary, fine — note it. If it was opportunistic scope creep, flag it. It may need to be reverted or moved to its own commit.
- **If no**: good. Carry on.

## 5. Decide: continue or pause

After each commit, make a deliberate choice:

- **Continue** — name the next task and begin it
- **Pause** — the slice is at a stable checkpoint; this is a fine stopping point if energy or focus is low

Both are valid. The point is that it's a choice, not a default slide into the next thing.

---

*Each commit is a checkpoint. Post-commit is where you decide if you're still driving or pulling over.*
