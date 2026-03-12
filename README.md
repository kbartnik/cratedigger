# CrateDigger Skills

Ritual prompts for Claude Code. Drop this directory into the project root.

## How to invoke a skill

Say one of the following to Claude Code at the appropriate moment:

| Moment | What to say |
|---|---|
| Starting a session | `"Run the session-start skill"` |
| Ending a session | `"Run the session-end skill"` |
| Starting a new slice | `"Run the slice-start skill"` |
| Finishing a slice | `"Run the slice-end skill"` |
| Before committing | `"Run the pre-commit skill"` |
| After committing | `"Run the post-commit skill"` |
| Before any non-trivial implementation | `"Run the explain-before-implement skill"` |
| After slice done condition passes | `"Run the refactor-check skill"` |
| When tests feel like theater | `"Run the test-quality-review skill"` |
| After adding multiple packages | `"Run the dependency-audit skill"` |
| After any structural change | `"Run the doc-sync skill"` |
| When a non-obvious decision is made | `"Run the ADR skill"` |
| When something clicked and you want it to stick | `"Run the teach-it-back skill"` |
| When something new was encountered | `"Run the concept-card skill"` |
| At session end (after summary) | `"Run the spaced-repetition skill"` |

Claude Code will read the corresponding `.md` file and follow it step by step.

---

## Skill index

### Session lifecycle
| File | Purpose | When |
|---|---|---|
| `session-start.md` | Orient, check state, confirm plan | First thing every session |
| `session-end.md` | Commit, summarize, generate Obsidian note | When session is over |

### Slice lifecycle
| File | Purpose | When |
|---|---|---|
| `slice-start.md` | Define done condition, write failing test, scope boundary | Before any slice work |
| `slice-end.md` | Confirm done, scope audit, declare complete | When done condition passes |

### Commit lifecycle
| File | Purpose | When |
|---|---|---|
| `pre-commit.md` | Tests green, lint, diff review, message format | Before every commit |
| `post-commit.md` | Confirm, state what changed, continue/pause decision | After every commit |

### Code quality
| File | Purpose | When |
|---|---|---|
| `refactor-check.md` | Function length, complexity, type annotations | After slice done, before slice-end |
| `test-quality-review.md` | Behavior vs. implementation, tautology check, edge cases | When test suite feels hollow |
| `dependency-audit.md` | Unused packages, stdlib alternatives, version pins | After adding 2+ packages |

### Documentation
| File | Purpose | When |
|---|---|---|
| `doc-sync.md` | CLAUDE.md, docstrings, .env.example, API routes | After any structural change |
| `adr.md` | Capture why a non-obvious decision was made | When a real tradeoff is resolved |

### Learning and retention
| File | Purpose | When |
|---|---|---|
| `explain-before-implement.md` | Explanation + confirmation gate before coding | Before any non-trivial implementation |
| `teach-it-back.md` | Kurt explains to Claude Code; Socratic gap-finding | When something clicked this session |
| `concept-card.md` | Obsidian-ready note for a new concept | After explain-before-implement or teach-it-back |
| `spaced-repetition-prompt.md` | 3–5 retrieval questions for next session | At session end, after summary |

---

## Add to CLAUDE.md

Paste this block into your `CLAUDE.md`:

```markdown
## Skills

Ritual checklists live in `skills/`. Claude Code reads the skill file before executing —
never from memory.

### Session lifecycle
- `skills/session-start.md` — run at the start of every session
- `skills/session-end.md` — run when Kurt signals the session is over

### Slice lifecycle
- `skills/slice-start.md` — run before beginning any new slice
- `skills/slice-end.md` — run when the slice done condition passes

### Commit lifecycle
- `skills/pre-commit.md` — run before every git commit
- `skills/post-commit.md` — run after every git commit

### Code quality
- `skills/refactor-check.md` — run after slice done condition, before slice-end
- `skills/test-quality-review.md` — run when test suite feels like it's not catching anything
- `skills/dependency-audit.md` — run after adding multiple packages

### Documentation
- `skills/doc-sync.md` — run after any structural change
- `skills/adr.md` — run when a non-obvious decision is made

### Learning
- `skills/explain-before-implement.md` — run before any non-trivial implementation
- `skills/teach-it-back.md` — run when something clicked this session
- `skills/concept-card.md` — run when a new concept was encountered
- `skills/spaced-repetition-prompt.md` — run at session end, after the summary
```

---

## Design principles

**Orientation over speed.** Session-start and slice-start feel slow. They are not. Disoriented AI-assisted development creates messes that take longer to clean up than orientation would have taken.

**Done means done.** Slice-end and post-commit both force a deliberate stop. The pause is the feature.

**ADHD-aware pacing.** Post-commit explicitly surfaces a continue/pause choice. Spaced-repetition-prompt surfaces gaps at the start of a session, when they're cheapest to address. Session-end enforces a stopping point.

**Understanding before implementation.** Explain-before-implement is non-negotiable for non-trivial work. Code you don't understand is not an asset.

**Retention is deliberate.** Concept cards and spaced repetition prompts are the difference between using a tool and understanding it. The Obsidian integration keeps it lightweight — no separate app, no new system to maintain.

**Honest commits.** Pre-commit is uncompromising: tests green before committing, every time. A broken baseline is worse than no progress.
