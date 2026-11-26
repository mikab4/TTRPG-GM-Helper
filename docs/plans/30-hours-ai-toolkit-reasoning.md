# 30 Hours AI Toolkit Decision Reasoning

**Applies to:** the standalone AI toolkit built during the 30 Hours program: Google import, LLM extraction, evals, and RAG, and how it later plugs into this app
**Related code:** none yet; lands in `backend/app/services/asset_storage.py`, `backend/app/models/asset_parse_result.py`, `backend/app/models/extraction.py`, and the search service (v1 Tasks 10–14)
**Deferred design triggers:** World-owned reusable assets: applies when the retriever lands in the app as embedding tables (v1 Task 14), not to the standalone toolkit

## Why a standalone toolkit

| Option | Advantage |
|--------|-----------|
| **Standalone toolkit** (chosen) | All 30 hours go to AI. No UI, no mockup approvals, no migrations in the main app |
| Build inside the backend | No integration step later, but hours go to routes, migrations, and process rules |

The cost is an integration step later. To stop the toolkit and the app from drifting apart, the toolkit uses this app's entity and relationship types as its output schema from day one. Whether the toolkit is a new repository or a folder in this one is an open decision in the v1 plan.

## Why extraction is inside the program, not in prep

Extraction is AI engineering work: structured output, prompt design, validation and retries, long input, deduplication, cost and speed. Prep covers only plumbing (Google access, snapshots, sections) and eval material.

## What was cut and why

| Cut | Reason |
|-----|--------|
| MongoDB, Redis, MinIO, separate worker | Not needed for the product |
| Review UI and player screens | Need approved mockup designs |
| Real login and accounts | Too big. Goal 3 simulates GM and player with a parameter |
| Hebrew support | After the program |
| MCP server, agents | Stretch goals if hours remain |
