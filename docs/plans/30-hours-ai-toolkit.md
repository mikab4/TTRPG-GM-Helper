# 30 Hours AI Toolkit Plan

**Applies to:** the standalone AI toolkit built during the 30 Hours program: Google import, LLM extraction, evals, and RAG, and how it later plugs into this app
**Related code:** none yet; lands in `backend/app/services/asset_storage.py`, `backend/app/models/asset_parse_result.py`, `backend/app/models/extraction.py`, and the search service (v1 Tasks 10–14)
**Deferred design triggers:** World-owned reusable assets: applies when the retriever lands in the app as embedding tables (v1 Task 14), not to the standalone toolkit

**Written:** 2026-11-11, as Part B of the AI-first pipeline proposal. Kept after the proposal was adopted and deleted on 2026-11-16.
**App plan:** `docs/plans/rpg-gm-helper-v1.md`. Its Tasks 10–14 are where the toolkit lands, and its "Open Decisions" table tracks the toolkit location, LLM provider, embedding model, and which notes may be sent to an LLM provider.

## Frame

| Item | Value |
|------|-------|
| Program | "30 Hours": a guided personal project |
| Budget | 30 hours over 3 months, 2–3 hours a week |
| Start | Mid-December 2026 |
| Prep time before start | About 5 work days (one day a week from 2026-11-11) |

## Shape

The program project is a small Python package with a CLI, separate from the app code: Google import → extraction → evals → RAG. Text goes in, candidates and answers come out. It uses this app's entity and relationship types as its output schema from day one.

## Prep before mid-December

| Day | Goal | Done when | Status |
|-----|------|-----------|--------|
| 1 | Google access | A script prints one Google Doc as Markdown | Planned |
| 2 | Sheets + snapshots | One Doc and one Sheet are saved as local snapshots | Planned |
| 3 | Sections | A snapshot is split into sections with headings | Planned |
| 4 | Eval material | 10 notes chosen, expected entities written by hand for 3 of them | Planned |
| 5 | LLM hello-world | One API call returns valid JSON for one section | Planned |

Days 1–3 are required. Days 4–5 can move into the program hours if needed.

## Program goals

About 10 hours each.

| # | Goal | What is learned | Done when | Deadline | Status |
|---|------|-----------------|-----------|----------|--------|
| 1 | LLM structured extraction | Working with an LLM API, structured output, validation, prompt design | The tool runs on 10 real session notes and returns characters, places, and relationships | End of month 1 | Planned |
| 2 | Evals | Measuring LLM quality with a hand-labeled set | A script scores each prompt version, and the results show a measurable improvement | End of month 2 | Planned |
| 3 | RAG with access rules | Embeddings, vector search, answers with sources | The tool answers a prepared question list correctly and never uses secret records in player mode | End of month 3 | Planned |

## Out of scope for the 30 hours

MongoDB, Redis, MinIO, a separate worker, the review UI and player screens, real login and accounts (Goal 3 simulates GM and player with a parameter), and Hebrew support. An MCP server and agents are stretch goals if hours remain.

## How the toolkit plugs into this app later

| Toolkit piece | Lands in |
|---------------|----------|
| Google importer | Asset import in the backend, saving snapshots through `AssetStorage` |
| Section splitter | Writes `asset_parse_results` |
| Extractor (prompts + schema) | Writes `extraction_candidates` with provenance |
| Eval set and script | Regression check for every prompt or model change |
| Retriever (pgvector) | The search service, next to full-text search |
