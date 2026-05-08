# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

SuperMew is a RAG (Retrieval-Augmented Generation) application with LangChain Agent orchestration, built as a learning/demo project. Users upload documents, ask questions via chat, and get answers grounded in retrieved document chunks.

## Commands

```bash
# Install dependencies
uv sync

# Start infrastructure (PostgreSQL, Redis, Milvus)
docker compose up -d

# Run backend (dev mode)
uv run uvicorn backend.app:app --host 0.0.0.0 --port 8000 --reload

# Copy and configure environment
cp .env.example .env
```

## Project Architecture

```
backend/               # FastAPI Python backend
  app.py               # FastAPI app entry, CORS, static mount
  api.py               # All REST endpoints (chat, sessions, documents)
  auth.py              # Register/login, JWT, RBAC (admin/user)
  database.py          # SQLAlchemy engine + session factory
  models.py            # ORM: User, ChatSession, ChatMessage, ParentChunk
  schemas.py           # Pydantic request/response models
  cache.py             # Redis JSON cache wrapper
  agent.py             # LangChain Agent setup, streaming, session memory
  tools.py             # Agent tools: weather, knowledge base search
  rag_pipeline.py      # RAG workflow: retrieve → grade → rewrite → retrieve → generate
  rag_utils.py         # Hybrid search, rerank, auto-merging, embedding helpers
  embedding.py         # HuggingFace dense embeddings + BM25 sparse embeddings
  document_loader.py   # PDF/Word loading with 3-level sliding window chunking
  parent_chunk_store.py # Parent chunk storage (PostgreSQL + Redis)
  milvus_client.py     # Milvus collection def, hybrid search, paginated query
  milvus_writer.py     # Milvus vector write (dense + sparse)
  upload_jobs.py       # Upload progress tracking (in-memory job store)

frontend/              # Vue 3 CDN single-page app (no build step)
  index.html           # SPA shell (Vue 3, marked, highlight.js via CDN)
  script.js            # App logic: SSE streaming, thinking state machine, auth
  style.css            # All styles

docker-compose.yml     # PostgreSQL + Redis + Milvus (etcd, minio, standalone)
```

## Key Patterns & Data Flow

### RAG Pipeline (rag_pipeline.py)
1. **Initial retrieval** → Milvus Hybrid Search (dense + sparse + RRF) → Rerank → Auto-merge leaf chunks to parents
2. **Grade documents** → LLM judges relevance (yes/no) → gate for rewrite
3. **Query rewrite** → Step-Back / HyDE / complex rewrite strategies
4. **Expanded retrieval** → Re-retrieve with rewritten query → deduplicate

### Streaming Architecture
- `agent.astream(stream_mode="messages")` runs in an `asyncio.create_task` background task
- RAG steps are pushed in real-time via cross-thread `loop.call_soon_threadsafe()` → `asyncio.Queue`
- Frontend reads SSE via `ReadableStream` + `TextDecoder`, renders typing effect

### Document Ingestion
1. Upload → 3-level sliding window chunking (L1/L2/L3)
2. L1/L2 parent chunks → PostgreSQL (`parent_chunk_store.py`)
3. L3 leaf chunks → Dense + Sparse vectors → Milvus
4. BM25 stats (`data/bm25_state.json`) updated incrementally
5. Re-upload same filename → clean old vectors first

### Auth & Session Isolation
- JWT Bearer tokens, role-based: `admin` (documents) vs `user` (chat only)
- Sessions and messages isolated per user in PostgreSQL
- Redis caches: session list, session messages, parent chunks

### Immutability
- All code MUST follow immutable patterns: create new objects instead of mutating
- No in-place modification of dicts, lists, or ORM instances
