## Research interests

- **AI systems & applications** — Chat, virtual assistants, RAG (retrieval-augmented generation), and agent orchestration
- **Self-hosted & open source** — Deployable platforms on your own infrastructure (Docker, Node.js, Next.js, FastAPI)
- **Data pipelines & embeddings** — Document ingestion, vector search, and integration with LLM backends

---

## Projects

### [AI-Portal](https://github.com/Lampx83/AI-Portal)

Open-source AI application platform: chat, assistants, RAG, and agents — self-hosted via Docker. One-command install with `npx create-ai-portal@latest`.

**My contribution:** Full-stack design and implementation (Next.js frontend, Express backend, PostgreSQL, NextAuth, MinIO, setup flow, Admin settings, Docker/CI), plus the `create-ai-portal` npm package for scaffolding.

---

### [LakeFlow](https://github.com/Lampx83/LakeFlow)

Data-lake pipelines for vector DB and AI: ingest documents (PDF, Excel, etc.) → staged processing → embeddings (sentence-transformers) → Qdrant. Exposes **semantic search** and **embedding API** (`POST /search/embed`) for RAG and LLM apps. FastAPI backend, Streamlit control UI, Docker.

**My contribution:** Design and implementation of the platform: FastAPI backend, ingest/staging/embedding pipelines, semantic search and embed APIs, Qdrant integration, Streamlit UI, and Docker/CI.
