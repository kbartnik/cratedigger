# How to Create a Skill

A skill is a markdown file that gives an AI coding agent a structured, repeatable procedure for a specific moment in your workflow. This document explains what makes a skill work, what makes one fail, and provides a template to build from.

---

## What a skill is

A skill is **not** a prompt. It is not a general instruction to "be more careful" or "follow best practices." It is a concrete checklist with a specific trigger, a defined sequence of steps, and a clear exit condition. The agent reads it, follows it literally, and reports results at each step.

A skill works because it:
- Fires at a specific, named moment (not "sometimes" or "when relevant")
- Contains steps that are independently executable
- Produces observable output at each step (command output, a stated result, a generated artifact)
- Has a clear done state

---

## What makes a skill fail

**Too broad.** "Ensure code quality" is not a skill. "Check all public functions for missing type annotations and propose additions" is.

**No observable steps.** If Claude can complete a step without producing output you can verify, the step will be skipped or faked. Every step should produce something: command output, a stated finding, a generated block of text.

**No trigger.** A skill without a clear trigger condition never gets run. Name the exact moment — what Kurt says, what event occurs, what state the project is in.

**Trying to do too much.** A skill that covers three different concerns will do all three poorly. One skill, one concern.

**Imperative prose instead of procedure.** "Make sure the tests are good" is prose. "Run the test suite. For each test that uses a mock, verify the assertion tests behavior not implementation. Flag any test that would pass if the function under test were deleted." is procedure.

---

## The anatomy of a skill

Every skill has five parts:

### 1. Header
Name, one-line purpose, trigger condition. Skimmable at a glance.

### 2. Precondition (if applicable)
The state that must be true before the skill runs. If the precondition isn't met, the skill says so and stops. Don't proceed on a bad baseline.

### 3. Steps
Numbered or sectioned. Each step:
- Is independently executable
- Produces observable output
- Has a clear pass/fail or finding condition
- Leads naturally to the next step

### 4. Exit / output
What gets produced at the end: a commit, a generated document, a stated finding, a decision. The skill is not done until the exit condition is met.

### 5. Footer note (optional)
One line on the underlying principle. Helps the agent understand *why*, which improves judgment in edge cases.

---

## Design heuristics

**Write steps as if the agent has no judgment.** It has judgment, but writing as if it doesn't forces you to be specific. Vague steps produce vague results.

**If a step can be verified with a shell command, include the command.** Don't say "check that tests pass." Say `pytest tests/ -v --ignore=tests/integration` and specify what to do if they don't.

**Name the failure modes.** What should the agent do if a step fails? Stop and report? Fix and continue? Ask? Leaving this ambiguous means the agent decides — and it may decide wrong.

**Include a hard stop where appropriate.** Some preconditions are non-negotiable. Say so explicitly: "Hard stop if tests are failing. Do not proceed." The agent will respect this.

**Keep it under two pages.** A skill longer than ~60 lines is probably two skills. Split it.

**Test it mentally.** Walk through the skill as if you are the agent. Is every step executable? Is the output of each step clear? Is the done state unambiguous?

---

## Template

Copy this and fill it in. Delete sections that don't apply. Do not leave placeholder text in a deployed skill.

```markdown
# Skill: [Name]

[One sentence: what this skill does and why it exists.]

---

## When to run this

[Specific trigger condition. Name the moment, the phrase Kurt says, or the project state 
that causes this skill to fire. Be precise enough that there's no ambiguity about 
whether this is the right moment to run it.]

---

## Precondition

[Optional. The state that must be true before proceeding. If the precondition is not met,
state what the agent should do: stop, report, fix first. Delete this section if there 
is no meaningful precondition.]

---

## Steps

### 1. [Step name]

[What to do. If a shell command is involved, include it as a code block.]

```bash
# example command
```

[What to report or produce. What constitutes passing this step. What to do if it fails.]

### 2. [Step name]

[Continue the pattern. Each step is independently executable and produces output.]

### 3. [Step name]

[...]

---

## Output / exit condition

[What the skill produces when complete: a commit, a generated document, a stated 
finding, a decision logged somewhere. The skill is not done until this exists.]

[If the output is a generated text artifact — a summary, a card, a report — include 
the format it should follow, either inline or as a reference to another document.]

---

## What to do if [specific failure case]

[Optional. Name a failure mode that is likely or consequential enough to deserve 
explicit handling. What should the agent do? Stop? Attempt a fix? Ask Kurt?
Delete this section if there are no non-obvious failure cases.]

---

*[One sentence on the underlying principle. Why does this ritual exist? 
What does it protect against? Optional but useful for edge cases.]*
```

---

## Checklist before deploying a skill

- [ ] The trigger condition is specific enough that there's no ambiguity about when to run it
- [ ] Every step produces observable output
- [ ] Failure cases for critical steps are explicitly handled
- [ ] The exit condition is unambiguous — the skill has a done state
- [ ] The skill fits in under ~60 lines; if not, consider splitting
- [ ] The skill name matches the filename (`skill-name.md`)
- [ ] The skill is listed in `README.md` and in the `CLAUDE.md` skills block

---

## Naming conventions

Skill filenames are lowercase kebab-case, named for the moment they fire:

- `session-start.md` — named for the trigger moment
- `pre-commit.md` — named for the trigger moment
- `refactor-check.md` — named for the action
- `concept-card.md` — named for the artifact produced

Avoid generic names like `quality.md` or `review.md`. If the name doesn't tell you when to run it or what it produces, rename it.

---

## Evolving existing skills

Skills are not fixed. If a skill isn't producing useful output, or if it's being skipped because it's too slow or too broad, change it. Treat skills like code: they should be refactored when they stop serving their purpose.

When changing a skill, ask:
- Is the trigger still right?
- Are any steps obsolete or redundant?
- Has the project grown in a way that warrants a more specific or more general version?

A skill that gets skipped regularly is a skill that needs to be fixed or retired.
