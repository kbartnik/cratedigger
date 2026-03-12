# Skill: Test Quality Review

Run this at slice-end or when the test suite feels like it's growing but not providing confidence. The goal is tests that catch real regressions, not tests that pass by construction.

---

## 1. Run the full suite first

```bash
pytest tests/ -v --ignore=tests/integration
```

All green before auditing. If not, this skill is not the right thing to run right now.

## 2. Tautology check — are we testing mocks?

For each test that uses `pytest-mock` or `unittest.mock`, ask: **if the real implementation were completely wrong, would this test catch it?**

Signs of a tautological test:
- The mock returns exactly what the assertion checks, with no intermediate logic
- The test asserts that a mock was called, but not what happened as a result of that call
- The test would still pass if the function under test were deleted and replaced with `return mock_return_value`

For each tautological test found: either rewrite it to test behavior, or delete it and note why.

## 3. Behavior vs. implementation check

Tests should assert **what** the code does, not **how** it does it. Flag tests that:
- Assert on internal state that isn't part of the public contract
- Break if the implementation is refactored without changing behavior
- Are coupled to a specific call order rather than the result

For each flagged test: rewrite the assertion to target the observable output.

## 4. Edge case coverage

For each tool function and agent loop behavior, ask: what inputs would cause surprising behavior?

Check for tests covering:
- [ ] Empty results from external APIs
- [ ] API rate limit responses (429)
- [ ] Malformed API responses
- [ ] Agent loop hitting the iteration cap
- [ ] Collection search returning zero results
- [ ] Tool call with missing optional parameters

If any of these have no test, propose one. Kurt decides which to implement now vs. park.

## 5. Test naming audit

Every test name should complete this sentence: *"This test confirms that..."*

Flag any test named:
- `test_function_name()` — describes the subject, not the behavior
- `test_it_works()` — describes nothing
- `test_1()`, `test_case_a()` — describes even less

Propose renames following the pattern: `test_<subject>_<condition>_<expected_result>()`

Example: `test_search_discogs_returns_empty_list_when_no_results_found()`

## 6. Coverage gut-check (not a number)

```bash
pytest tests/ --ignore=tests/integration --tb=no -q
```

Do not chase 100% coverage. Do ask: are there critical paths in `agent.py` and the tool functions with no test at all? Name them. If yes, write tests for those paths specifically.

## 7. Report

Summarize:
- Tests audited
- Tautological tests found / rewritten / deleted
- Edge cases added
- Renames made
- Anything deliberately deferred and why

Commit if any changes were made:
```bash
git commit -m "test([scope]): improve test quality — [brief summary of changes]"
```

---

*A test suite that doesn't catch bugs is a liability, not an asset — it creates false confidence.*
