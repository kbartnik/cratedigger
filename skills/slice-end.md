# Skill: Slice End

Run this when the done condition test passes. Do not skip this — done means done, not "mostly done."

---

## 1. Confirm the done condition

Run the exact test(s) defined at slice start:

```bash
pytest tests/ -v --ignore=tests/integration
```

All tests must be green. If anything is failing, the slice is not done. Fix it first.

## 2. Scope audit

Review all changes made during this slice:

```bash
git diff main --stat
```

For each changed file, ask: **was this required by the done condition?**

If any changes are speculative, anticipatory, or "while I was in there" work — note them. They may be fine, but they should be conscious decisions, not drift.

## 3. Cleanup pass

Before the final commit, do a quick pass for:
- [ ] Dead code, commented-out blocks, debug prints
- [ ] Docstrings on public functions (one line is enough)
- [ ] Type annotations on all new function signatures
- [ ] Any hardcoded values that should be config

```bash
ruff check . --fix
ruff format .
```

## 4. Final slice commit

```bash
git add -A
git commit -m "feat([scope]): complete slice [N] — [slice name]

- [what was built]
- [key decision made, if any]
- Done condition: [test name] passing"
```

## 5. Update CLAUDE.md

Mark the slice complete in the slice roadmap. Note the next slice.

## 6. Scope guard check

Look at the next slice in the roadmap. Is there anything you built in this slice that overlaps with the next one? If you accidentally built ahead, note it — it may simplify the next slice start, or it may need to be revisited.

## 7. Merge to main and delete the slice branch

The slice branch has served its purpose. Main gets the work; the branch gets retired.

First, confirm the full test suite is green one final time on the slice branch:

```bash
pytest tests/ -v --ignore=tests/integration
```

Hard stop if anything is failing. Do not merge a broken slice.

Switch to main and merge:

```bash
git checkout main
git merge --no-ff slice/N-short-name -m "feat: merge slice [N] — [slice name]

- [one-line summary of what this slice delivered]
- Done condition: [test name] passing
- Branch: slice/N-short-name"
```

The `--no-ff` flag is required. It preserves the slice as a discrete unit in the git log — a merge commit makes the boundary visible. Do not fast-forward.

Confirm the merge landed cleanly:

```bash
git log --oneline -5
pytest tests/ -v --ignore=tests/integration
```

Both must look right before deleting the branch. If tests fail on main after the merge, something went wrong — do not delete the branch, investigate first.

Delete the slice branch:

```bash
git branch -d slice/N-short-name
```

Confirm it is gone:

```bash
git branch
```

State the current branch (should be `main`) and the result of the final test run.

## 8. Declare done

State: **"Slice [N] is complete. Branch slice/N-short-name merged and deleted. Main is clean."** Then stop. Do not begin the next slice unless Kurt explicitly asks to start it. Resist the pull.

---

*Main is the record of what works. The slice branch is where the work happens. Never confuse the two.*
