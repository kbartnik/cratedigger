# Skill: Pre-Commit

Run this before every `git commit`. Fast, non-negotiable, takes 2 minutes.

---

## 1. Tests green

```bash
pytest tests/ -v --ignore=tests/integration
```

**Hard stop if any test fails.** Do not commit on a red baseline under any circumstance.

## 2. Lint and format

```bash
ruff check . --fix
ruff format .
```

If `ruff check` reports errors it cannot auto-fix, resolve them before continuing.

## 3. Sanity check the diff

```bash
git diff --staged
```

Read it. Look for:
- [ ] Debug prints (`print()`, `breakpoint()`, `pdb`)
- [ ] API keys, tokens, or secrets (even test ones)
- [ ] TODO comments that reference things you meant to do but didn't
- [ ] Unintended files (`.env`, `__pycache__`, `*.pyc`, `.DS_Store`)

If `.gitignore` is missing something, fix it now.

## 4. Validate the commit message

Commit message must follow conventional commits format:

```
<type>(<scope>): <short description>

[optional body]
```

**Types:** `feat` `fix` `refactor` `test` `chore` `docs` `perf`

**Scope examples:** `agent` `tools` `db` `api` `rag` `config`

**Good:**
```
feat(tools): implement discogs search with rate limiting
test(agent): add unit tests for tool loop iteration cap
fix(db): correct migration order for record_embeddings table
```

**Bad:**
```
updates
fixed stuff
WIP
feat: did some things
```

If the message doesn't fit the format, rewrite it before committing.

## 5. Commit

```bash
git commit -m "<your message>"
```

Confirm the commit hash and message after. If anything looks wrong, `git commit --amend` before pushing.

---

*The commit is the unit of trust. Make each one coherent.*
