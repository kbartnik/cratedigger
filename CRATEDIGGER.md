# CrateDigger — Project Kickoff

> An AI agent that acts as a knowledgeable record store clerk. Give it a mood, an artist, a vibe, a budget — it researches, reasons across multiple sources, and recommends records from your personal collection context and beyond.

---

## Project Philosophy

- **Vertical slice development**: every feature ships end-to-end before moving on
- **TDD**: red-green-refactor; tests are written before implementation
- **YAGNI ruthlessly enforced**: no speculative abstractions, no premature generalization
- **Conventional commits**: `feat:`, `fix:`, `refactor:`, `test:`, `chore:`
- **Solo developer, ADHD-aware**: tasks should be completable in a focused session (~90 min); prefer small wins with clear done conditions over large open-ended work

---

## Tech Stack

| Layer | Choice | Rationale |
|---|---|---|
| Language | Python 3.12+ | Best AI/ML ecosystem; fastest path to working agent |
| Agent loop | Anthropic Python SDK (raw) | Learn the primitives before reaching for frameworks |
| API framework | FastAPI | Async, typed, minimal boilerplate |
| Collection store | SQLite via `sqlite-utils` | Local, zero-ops, scriptable |
| Embeddings / RAG | `sentence-transformers` + `sqlite-vec` | Keeps everything local and dependency-light |
| External music data | Discogs API + MusicBrainz API | Discogs for marketplace/pricing; MusicBrainz for graph relationships |
| Env / secrets | `python-dotenv` | Simple |
| Testing | `pytest` + `pytest-asyncio` | Standard; async-friendly |
| Linting / formatting | `ruff` | Fast, opinionated, one tool |
| Dependency management | `uv` | Faster than pip/poetry, modern |

**Do not introduce LangChain, LangGraph, or any agent framework.** The goal is to learn the raw Anthropic tool-use loop. Frameworks can come later once the mental model is solid.

---

## Repository Structure

```
cratedigger/
├── CLAUDE.md                  ← this file; keep updated as project evolves
├── pyproject.toml
├── .env.example
├── .gitignore
├── README.md
│
├── cratedigger/
│   ├── __init__.py
│   ├── agent.py               ← core agent loop (tool use orchestration)
│   ├── tools/
│   │   ├── __init__.py
│   │   ├── discogs.py         ← Discogs API tool wrappers
│   │   ├── musicbrainz.py     ← MusicBrainz tool wrappers
│   │   └── collection.py      ← user collection read/write tools
│   ├── db/
│   │   ├── __init__.py
│   │   ├── schema.py          ← SQLite schema definitions
│   │   └── collection.py      ← collection CRUD operations
│   ├── rag/
│   │   ├── __init__.py
│   │   ├── embeddings.py      ← embed collection records
│   │   └── retrieval.py       ← semantic search over collection
│   └── api/
│       ├── __init__.py
│       ├── main.py            ← FastAPI app
│       └── routes/
│           ├── __init__.py
│           ├── recommend.py   ← POST /recommend
│           └── collection.py  ← CRUD for user's record collection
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
└── scripts/
    ├── seed_collection.py     ← CLI to import records into local DB
    └── embed_collection.py    ← CLI to (re)embed collection for RAG
```

---

## Environment Variables

Create `.env` from `.env.example`. Required variables:

```bash
# Anthropic
ANTHROPIC_API_KEY=sk-ant-...

# Discogs (get at https://www.discogs.com/settings/developers)
DISCOGS_TOKEN=...
DISCOGS_USER_AGENT="CrateDigger/0.1 +https://github.com/yourname/cratedigger"

# App
CRATEDIGGER_DB_PATH=./cratedigger.db
CRATEDIGGER_MODEL=claude-sonnet-4-20250514
```

MusicBrainz does not require an API key but requires a descriptive `User-Agent` header — handled automatically in `musicbrainz.py`.

---

## The Agent Loop

The agent in `agent.py` follows the raw Anthropic tool-use pattern. **Do not deviate from this pattern** without a strong reason:

```python
# Pseudocode — implement fully in agent.py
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
            # loop continues
```

### System Prompt (starter — iterate freely)

```
You are a deeply knowledgeable record store clerk with encyclopedic knowledge of jazz, 
folk, rock, and the intersections between them. You help collectors find records they 
will love by reasoning carefully across multiple sources.

When given a query:
1. Identify relevant artists, genres, and labels
2. Use your tools to search Discogs and MusicBrainz for concrete options
3. Cross-reference against the user's existing collection to avoid duplicates and 
   find meaningful gaps or complementary records
4. Return a ranked list of 3–5 recommendations with specific album titles, 
   approximate price ranges, and a plain-English explanation of why each fits

Always be specific. "Something jazzy" is not useful. "Bill Frisell's 'Have a Little 
Faith' sits at the intersection of American folk and jazz guitar" is useful.

Return your final answer as a JSON object matching the RecommendationResponse schema.
Always output valid JSON for the final answer — no prose wrappers.
```

---

## Tool Definitions

Implement these four tools. Each must have a corresponding Python function and an Anthropic tool definition dict.

### 1. `search_discogs`
Search the Discogs marketplace for records matching criteria.

**Input schema:**
```json
{
  "query": "string — artist name, album title, or genre keywords",
  "genre": "string? — optional genre filter",
  "format": "string? — 'Vinyl' | 'LP' | '7\"' etc.",
  "max_price_usd": "number? — upper price bound"
}
```

**Implementation notes:**
- Use Discogs REST API: `GET https://api.discogs.com/database/search`
- Return top 5 results: artist, title, year, lowest price, Discogs URL
- Handle rate limits gracefully (60 req/min authenticated)
- Wrap in a Pydantic model for type safety

### 2. `get_similar_artists`
Get artists similar to a given artist using MusicBrainz relationships.

**Input schema:**
```json
{
  "artist_name": "string"
}
```

**Implementation notes:**
- MusicBrainz API: `GET https://musicbrainz.org/ws/2/artist/?query={name}&fmt=json`
- Then fetch relationships: `GET https://musicbrainz.org/ws/2/artist/{mbid}?inc=artist-rels&fmt=json`
- Return up to 8 related artists with their relationship type
- Rate limit: 1 req/sec — use `time.sleep(1)` or a simple token bucket

### 3. `search_collection`
Semantic search over the user's local record collection.

**Input schema:**
```json
{
  "query": "string — natural language description of what you're looking for"
}
```

**Implementation notes:**
- Embed the query with `sentence-transformers` (`all-MiniLM-L6-v2` is fine to start)
- Run cosine similarity search against pre-embedded collection via `sqlite-vec`
- Return top 5 matches with similarity score
- This tool lets the agent avoid recommending records already owned

### 4. `get_collection_record`
Fetch full details of a specific record in the user's collection.

**Input schema:**
```json
{
  "record_id": "integer"
}
```

**Implementation notes:**
- Simple SQLite lookup
- Returns full record: artist, title, year, label, format, notes, date added

---

## Database Schema

```sql
-- collection.sql (also define in schema.py using sqlite-utils)

CREATE TABLE records (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    artist      TEXT NOT NULL,
    title       TEXT NOT NULL,
    year        INTEGER,
    label       TEXT,
    format      TEXT DEFAULT 'LP',
    genre       TEXT,
    notes       TEXT,            -- freeform personal notes
    discogs_id  TEXT UNIQUE,     -- optional link to Discogs release
    added_at    TEXT DEFAULT (datetime('now'))
);

CREATE TABLE record_embeddings (
    record_id   INTEGER PRIMARY KEY REFERENCES records(id),
    embedding   BLOB NOT NULL    -- stored as sqlite-vec float32 vector
);
```

---

## API Endpoints

### `POST /recommend`

**Request:**
```json
{
  "query": "I want something in the vein of Pentangle but jazzier, under $25",
  "max_results": 5
}
```

**Response (`RecommendationResponse`):**
```json
{
  "recommendations": [
    {
      "artist": "Bert Jansch",
      "title": "Jack Orion",
      "year": 1966,
      "estimated_price_usd": 18.00,
      "discogs_url": "https://www.discogs.com/...",
      "rationale": "Core Pentangle member's solo acoustic work; darker and more modal than the band recordings."
    }
  ],
  "agent_reasoning": "string — optional, internal chain of thought summary"
}
```

### `GET /collection`
Returns all records in local collection. Supports `?query=` for basic text filter.

### `POST /collection`
Add a record to the collection manually.

### `DELETE /collection/{id}`
Remove a record.

---

## Structured Output Contract

The agent **must** return its final answer as JSON matching `RecommendationResponse`. Enforce this by:

1. Putting the JSON schema in the system prompt
2. Using `response_format` or post-processing to extract and validate
3. Failing loudly with a clear error if the response doesn't parse — do not silently return bad data

Use Pydantic for schema definition and validation throughout.

---

## First Vertical Slice — "Happy Path Recommendation"

Build this end-to-end before anything else. Done condition: a `pytest` integration test passes that sends a query through the full stack and gets back a valid `RecommendationResponse`.

**Slice scope:**
1. `schema.py` + migration: create `records` table with 3–5 seeded rows
2. `tools/collection.py`: implement `search_collection` as a simple SQL `LIKE` query (no embeddings yet — that's slice 2)
3. `tools/discogs.py`: implement `search_discogs` against the real Discogs API
4. `agent.py`: implement the tool loop with just these two tools
5. `api/routes/recommend.py`: wire up `POST /recommend`
6. Integration test: POST a query, assert response structure is valid

**Explicitly out of scope for slice 1:**
- MusicBrainz integration
- Embeddings / semantic search
- Collection CRUD endpoints
- `get_collection_record` tool

---

## Slice Roadmap (after slice 1)

| Slice | Feature |
|---|---|
| 2 | Add MusicBrainz `get_similar_artists` tool to agent |
| 3 | Replace collection text search with semantic RAG (embeddings + sqlite-vec) |
| 4 | Collection CRUD endpoints + `seed_collection.py` script |
| 5 | `get_collection_record` tool; agent avoids recommending owned records |
| 6 | Structured reasoning trace — surface agent's tool call chain in response |
| 7 | Simple CLI frontend (`rich` or `textual`) so it feels like talking to a clerk |

---

## Testing Approach

- **Unit tests**: mock all external API calls with `pytest-mock`; test tool logic and response parsing in isolation
- **Integration tests**: marked `@pytest.mark.integration`; hit real APIs; excluded from default `pytest` run
- Run integration tests explicitly: `pytest -m integration`
- Every new tool gets a unit test before the tool is wired into the agent
- Every API endpoint gets a test using FastAPI's `TestClient`

---

## Getting Started Checklist

```bash
# 1. Initialize project
uv init cratedigger
cd cratedigger
uv add anthropic fastapi uvicorn sqlite-utils sqlite-vec sentence-transformers \
       pydantic python-dotenv httpx ruff pytest pytest-asyncio pytest-mock

# 2. Copy env template and fill in keys
cp .env.example .env

# 3. Create DB
python -c "from cratedigger.db.schema import init_db; init_db()"

# 4. Run tests (should be all green with mocks)
pytest tests/ -v

# 5. Start API
uvicorn cratedigger.api.main:app --reload

# 6. Test the endpoint
curl -X POST http://localhost:8000/recommend \
  -H "Content-Type: application/json" \
  -d '{"query": "something jazzy and acoustic, under $20"}'
```

---

## Key Constraints and Guard Rails

- **Never store API keys in code** — always from environment
- **Discogs rate limit**: 60 req/min; implement a simple rate limiter in `discogs.py`
- **MusicBrainz rate limit**: 1 req/sec strictly; add `time.sleep(1)` between calls
- **No streaming for now** — use standard `client.messages.create()`; add streaming in a later slice if desired
- **Max tool loop iterations**: cap the agent loop at 10 iterations and raise a clear error if hit — prevents runaway costs
- **Log all tool calls and token counts** to stdout during development; make it easy to see what the agent is doing

---

*Last updated: project kickoff. Update this document at the end of each significant development session.*
