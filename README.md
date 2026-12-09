# Secure Enterprise RAG Assistant

Ask questions about company documents and get answers that are cited, verified, and limited to what the user is allowed to read.

Built with FastAPI, PostgreSQL + pgvector, and LangChain (OpenAI).

## Features

- Hybrid search (vector + keyword) in one SQL query
- Access control applied in SQL, before search
- LLM reranking and a self-correcting retry
- Quotes verified in Python against the source chunk
- Warnings for stale or superseded documents
- Duplicate detection by content hash
- Audit log and a step-by-step trace for every answer

## Access rules

| Visibility | Who can read it |
|---|---|
| `public` | Anyone |
| `internal` | Any employee |
| `restricted` | Only the owning department |

## Setup

```bash
uv sync
cp .env.example .env    # then add your own API key
```

## Files

- `ask.py`

Run any file on its own:

```bash
uv run ask.py
```
