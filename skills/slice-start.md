# Skill: Slice Start

Run this when beginning a new vertical slice. A slice is not started until this ritual is complete.

---

## 1. Name the slice

State clearly:
- Slice number and name (e.g. "Slice 2 — MusicBrainz tool")
- The single user-facing capability this slice delivers

If the slice can't be described in one sentence, it's too big. Split it.

## 2. Create the slice branch

All slice work happens on a dedicated branch. Main is protected — it only ever contains completed, vetted slices.

Derive the branch name from the slice number and name:

```bash
# Confirm you are on main and it is clean before branching
git checkout main
git status
```

Hard stop if `git status` shows uncommitted changes on main. Resolve before continuing.

```bash
# Create and switch to the slice branch
git checkout -b slice/N-short-name
# e.g. git checkout -b slice/2-musicbrainz-tool
```

Confirm the branch:

```bash
git branch --show-current
```

State the branch name in your response. All commits for this slice go here. Do not commit slice work to main.

## 3. Define the done condition

Write the exact `pytest` test (or tests) that must pass for this slice to be complete. Write the test **now**, before any implementation. It will fail — that's correct.

Example:
```python
# tests/test_agent.py
def test_agent_returns_valid_recommendation_for_acoustic_jazz_query():
    response = run_agent("something acoustic and jazzy under $20")
    assert isinstance(response, RecommendationResponse)
    assert len(response.recommendations) >= 1
```

Commit the failing test immediately:
```bash
git add tests/
git commit -m "test: add failing integration test for slice [N] done condition"
```

## 4. Define the scope boundary

List explicitly:
- **In scope**: the minimum work to make the done condition pass
- **Out of scope**: things that are tempting but not required for this slice

Read the out-of-scope list aloud (in your response). If anything on the in-scope list feels like a nice-to-have rather than a requirement, move it out.

## 5. Identify the seam

Where does this slice touch existing code? Name the specific files and functions that will change. If you're unsure, read those files now before writing anything.

## 6. Estimate task breakdown

Break the slice into small tasks (15–30 min each). Name them as conventional commit messages:

```
feat(tools): add musicbrainz client with rate limiter
feat(tools): implement get_similar_artists tool function  
feat(tools): add musicbrainz tool definition for agent
test(tools): add unit tests for get_similar_artists with mocked API
feat(agent): wire get_similar_artists into agent tool loop
```

This is the work order. Follow it. Deviation is fine but should be deliberate.

---

*Slice start is not overhead — it is the work. A well-defined slice is 80% done.*
