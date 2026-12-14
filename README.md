# 📄 RAG Document Q&A API

A production-style **Retrieval-Augmented Generation (RAG)** service: upload PDFs, ask questions in natural language, and get **grounded answers with source citations** (document + page).

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![pgvector](https://img.shields.io/badge/PostgreSQL%20%2F%20pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)

> 🚧 **Status: work in progress.** See the [Roadmap](#-roadmap) for what's done and what's next.

---

## ✨ Features

- **PDF ingestion** – upload documents via REST; text is extracted, cleaned and split into overlapping chunks
- **Vector search** – embeddings stored in PostgreSQL with **pgvector** (HNSW index, cosine similarity)
- **Grounded answers** – the LLM answers only from retrieved context and returns citations (`document`, `page`, `chunk`)
- **Runs fully local & free** – LLM and embeddings served by **Ollama**; swappable for OpenAI / Bedrock / Gemini via config
- **Production practices** – typed settings, structured logging, health checks, unit + integration tests, Docker Compose, GitHub Actions CI

## 🏗️ Architecture

```mermaid
flowchart LR
    U[Client] -->|POST /documents| API[FastAPI]
    U -->|POST /query| API
    API --> ING[Ingestion: parse, clean, chunk]
    ING --> EMB[Embeddings - Ollama]
    EMB --> DB[(PostgreSQL + pgvector)]
    API --> RET[Retriever: top-k similarity search]
    RET --> DB
    RET --> LLM[LLM - Ollama]
    LLM -->|answer + citations| API
```

## 🧰 Tech stack

| Layer | Choice |
|---|---|
| API | FastAPI, Pydantic v2, Uvicorn |
| RAG orchestration | LangChain |
| Vector store | PostgreSQL 16 + pgvector |
| LLM & embeddings | Ollama (`llama3.2`, `nomic-embed-text`) |
| PDF parsing | PyMuPDF |
| Testing | pytest, httpx, mocked LLM responses |
| Tooling | uv / Poetry, Ruff, pre-commit |
| Delivery | Docker, Docker Compose, GitHub Actions |

## 🔌 API (planned)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/documents` | Upload a PDF and index it |
| `GET` | `/documents` | List indexed documents |
| `DELETE` | `/documents/{id}` | Remove a document and its chunks |
| `POST` | `/query` | Ask a question, get an answer with citations |
| `GET` | `/health` | Liveness / readiness check |

Example:

```bash
curl -X POST http://localhost:8000/query \
  -H "Content-Type: application/json" \
  -d '{"question": "What is the refund policy?", "top_k": 4}'
```

```json
{
  "answer": "Refunds are issued within 14 days of purchase ...",
  "citations": [
    { "document": "policy.pdf", "page": 3, "chunk_id": "c-012", "score": 0.82 }
  ]
}
```

## 📁 Project structure (planned)

```
rag-document-qa-api/
├── app/
│   ├── main.py            # FastAPI app & routers
│   ├── config.py          # Pydantic settings (env-driven)
│   ├── api/               # Route handlers
│   ├── ingestion/         # PDF parsing & chunking
│   ├── retrieval/         # Embeddings, vector store, retriever
│   ├── llm/               # Prompt templates & LLM client
│   └── schemas.py         # Request / response models
├── tests/
│   ├── unit/
│   └── integration/
├── docker-compose.yml     # api + postgres(pgvector) + ollama
├── Dockerfile
├── pyproject.toml
└── .github/workflows/ci.yml
```

## 🚀 Getting started (once v0.1 lands)

```bash
git clone https://github.com/optimus41098/rag-document-qa-api.git
cd rag-document-qa-api
cp .env.example .env
docker compose up --build
# API docs: http://localhost:8000/docs
```

## 🗺️ Roadmap

- [ ] **v0.1** – FastAPI skeleton, config, health check, Docker Compose (API + Postgres/pgvector + Ollama)
- [ ] **v0.2** – PDF upload, parsing & chunking; embeddings stored in pgvector
- [ ] **v0.3** – `/query` endpoint with retrieval, grounded prompt and citations
- [ ] **v0.4** – Tests (unit + integration with mocked LLM), Ruff, pre-commit, GitHub Actions CI
- [ ] **v0.5** – Retrieval quality: hybrid search (BM25 + vector), re-ranking, metadata filters
- [ ] **v1.0** – Evaluation report (faithfulness, answer relevance, latency) and demo GIF

## 📊 Results

_Coming with v1.0 – evaluation metrics on a fixed question set will be published here._

## 📜 License

MIT – see [LICENSE](LICENSE).

---

Built by **Daivik** · [LinkedIn](https://www.linkedin.com/in/daivik-gowdaa-aa2b6016b/)
