# CrateDigger — Project Context

> An AI agent that acts as a knowledgeable record store clerk. Give it a mood, an artist, a vibe, a budget — it researches, reasons across multiple sources, and recommends records from the user's personal collection context and beyond.

**Developer:** Kurt (solo)  
**Last updated:** [update at end of each session]  
**Active slice:** Slice 1 — Happy Path Recommendation (in progress)

---

## Skills

Ritual checklists live in `skills/`. Read the skill file before executing — never from memory.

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

---

## Branching Strategy

All slice work happens on a dedicated branch. Main is protected — it only ever contains completed, vetted slices.

- Branch naming: `slice/N-short-name` (e.g. `slice/2-musicbrainz-tool`)
- Merge with `--no-ff` to preserve slice boundaries in git history
- Delete the slice branch after a clean merge and confirmed green test run on main
- For fixes needed outside a slice, use a `hotfix/short-description` branch off main — same pattern as a slice branch, merged with `--no-ff` and deleted when done

---

## Project Philosophy

- **Vertical slice development** — every feature ships end-to-end before moving on
- **TDD** — red-green-refactor; tests are written before implementation
- **YAGNI ruthlessly enforced** — no speculative abstractions, no premature generalization
- **Conventional commits** — `feat:`, `fix:`, `refactor:`, `test:`, `chore:`, `docs:`
- **ADHD-aware pacing** — tasks completable in ~90 min; small wins with clear done conditions over large open-ended work

---

## Tech Stack

| Layer | Choice |
|---|---|
| Language | Python 3.12+ |
| Agent loop | Anthropic Python SDK (raw) |
| API framework | FastAPI |
| Collection store | SQLite via `sqlite-utils` |
| Embeddings / RAG | `sentence-transformers` + `sqlite-vec` |
| External music data | Discogs API + MusicBrainz API |
| Env / secrets | `python-dotenv` |
| Testing | `pytest` + `pytest-asyncio` + `pytest-mock` |
| Linting / formatting | `ruff` |
| Dependency management | `uv` |

**Do not introduce LangChain, LangGraph, or any agent framework.** The goal is to learn the raw Anthropic tool-use loop.

---

## Repository Structure

```
cratedigger/
├── CLAUDE.md
├── pyproject.toml
├── .env.example
├── .gitignore
├── README.md
├── skills/                        ← ritual checklists for Claude Code
│
├── cratedigger/
│   ├── __init__.py
│   ├── agent.py                   ← core agent loop (tool use orchestration)
│   ├── tools/
│   │   ├── __init__.py
│   │   ├── discogs.py             ← Discogs API tool wrappers
│   │   ├── musicbrainz.py         ← MusicBrainz tool wrappers
│   │   └── collection.py          ← user collection read/write tools
│   ├── db/
│   │   ├── __init__.py
│   │   ├── schema.py              ← SQLite schema definitions
│   │   └── collection.py          ← collection CRUD operations
│   ├── rag/
│   │   ├── __init__.py
│   │   ├── embeddings.py          ← embed collection records
│   │   └── retrieval.py           ← semantic search over collection
│   └── api/
│       ├── __init__.py
│       ├── main.py                ← FastAPI app
│       └── routes/
│           ├── __init__.py
│           ├── recommend.py       ← POST /recommend
│           └── collection.py      ← CRUD for user's record collection
│
├── tests/
│   ├── conftest.py
│   ├── test_agent.py
│   ├── tools/
│   │   ├── test_discogs.py
│   │   ├── test_musicbrainz.py
│   │   └── test_collection_tools.py
│   ├── db/
│   │   └── test_collection_db.py
│   └── api/
│       └── test_recommend.py
│
├── docs/
│   └── decisions/                 ← Architecture Decision Records
│       └── README.md              ← ADR index
│
└── scripts/
    ├── seed_collection.py         ← CLI to import records into local DB
    └── embed_collection.py        ← CLI to (re)embed collection for RAG
```

---

## Environment Variables

All secrets via `.env` (copy from `.env.example`). Never hardcode.

| Variable | Purpose |
|---|---|
| `ANTHROPIC_API_KEY` | Anthropic API access |
| `DISCOGS_TOKEN` | Discogs API auth (get at discogs.com/settings/developers) |
| `DISCOGS_USER_AGENT` | Required by Discogs — `"CrateDigger/0.1 +https://github.com/yourname/cratedigger"` |
| `CRATEDIGGER_DB_PATH` | Path to SQLite DB (default: `./cratedigger.db`) |
| `CRATEDIGGER_MODEL` | Claude model string (default: `claude-sonnet-4-20250514`) |

MusicBrainz requires no API key but requires a descriptive `User-Agent` — handled in `musicbrainz.py`.

---

## Agent Loop

Implemented in `agent.py`. Do not deviate from this pattern without a documented reason (ADR).

```python
# Pseudocode — see agent.py for full implementation
def run(user_query: str, collection_context: str) -> AgentResponse:
    messages = [{"role": "user", "content": build_prompt(user_query, collection_context)}]

    while True:
        response = client.messages.create(
            model=MODEL,
            max_tokens=4096,
            system=SYSTEM_PROMPT,
            tools=TOOL_DEFINITIONS,
            messages=messages,
        )

        if response.stop_reason == "end_turn":
            return parse_final_response(response)

        if response.stop_reason == "tool_use":
            tool_results = execute_tools(response.content)
            messages.append({"role": "assistant", "content": response.content})
            messages.append({"role": "user", "content": tool_results})
```

**Guard rails:**
- Cap the loop at **10 iterations** — raise a clear error if hit
- Log all tool calls and token counts to stdout during development
- Never use streaming until explicitly added as a slice feature

---

## Tools

Four tools. Each has a Python function in `cratedigger/tools/` and a corresponding Anthropic tool definition dict registered in `agent.py`.

| Tool | Module | Purpose |
|---|---|---|
| `search_discogs` | `tools/discogs.py` | Search Discogs marketplace by artist, genre, price |
| `get_similar_artists` | `tools/musicbrainz.py` | MusicBrainz artist relationship traversal |
| `search_collection` | `tools/collection.py` | Semantic search over user's local collection |
| `get_collection_record` | `tools/collection.py` | Fetch full details of a specific owned record |

**Rate limits — strictly enforced:**
- Discogs: 60 req/min (authenticated) — rate limiter in `discogs.py`
- MusicBrainz: 1 req/sec — `time.sleep(1)` between calls

---

## Database Schema

```sql
CREATE TABLE records (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    artist      TEXT NOT NULL,
    title       TEXT NOT NULL,
    year        INTEGER,
    label       TEXT,
    format      TEXT DEFAULT 'LP',
    genre       TEXT,
    notes       TEXT,
    discogs_id  TEXT UNIQUE,
    added_at    TEXT DEFAULT (datetime('now'))
);

CREATE TABLE record_embeddings (
    record_id   INTEGER PRIMARY KEY REFERENCES records(id),
    embedding   BLOB NOT NULL
);
```

---

## API Endpoints

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/recommend` | Submit a query; returns `RecommendationResponse` |
| `GET` | `/collection` | List all records; supports `?query=` text filter |
| `POST` | `/collection` | Add a record manually |
| `DELETE` | `/collection/{id}` | Remove a record |

`RecommendationResponse` schema (Pydantic — source of truth is the model in `cratedigger/`):

```json
{
  "recommendations": [
    {
      "artist": "string",
      "title": "string",
      "year": "integer",
      "estimated_price_usd": "float",
      "discogs_url": "string",
      "rationale": "string"
    }
  ],
  "agent_reasoning": "string (optional)"
}
```

The agent must return valid JSON matching this schema. Fail loudly if it doesn't — no silent fallbacks.

---

## Testing Approach

- **Unit tests** — mock all external API calls with `pytest-mock`; run by default
- **Integration tests** — marked `@pytest.mark.integration`; hit real APIs; run explicitly only
- Default run: `pytest tests/ -v --ignore=tests/integration`
- Integration run: `pytest -m integration`
- Every tool gets a unit test before being wired into the agent
- Every API endpoint gets a test using FastAPI's `TestClient`

---

## Slice Roadmap

| # | Slice | Status |
|---|---|---|
| 1 | Happy path recommendation (Discogs + collection text search + agent loop + `POST /recommend`) | 🔄 In progress |
| 2 | MusicBrainz `get_similar_artists` tool | ⬜ Pending |
| 3 | Semantic RAG — replace text search with embeddings + `sqlite-vec` | ⬜ Pending |
| 4 | Collection CRUD endpoints + `seed_collection.py` script | ⬜ Pending |
| 5 | `get_collection_record` tool; agent avoids recommending owned records | ⬜ Pending |
| 6 | Structured reasoning trace — surface tool call chain in response | ⬜ Pending |
| 7 | CLI frontend (`rich` or `textual`) | ⬜ Pending |

**Active slice done condition:** integration test `test_agent_returns_valid_recommendation_for_acoustic_jazz_query` passes end-to-end.

---

## Architecture Decisions

ADRs live in `docs/decisions/`. See `docs/decisions/README.md` for the index. Write an ADR any time a non-obvious decision is made — when future-Kurt would look at the code and wonder why it's the way it is.
