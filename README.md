# Hyundai Automotive Assistant (RAG)

AI consultant that answers questions about Hyundai vehicles using **only** uploaded PDF brochures.

**Features:** email/password auth (JWT, PBKDF2) · brochure upload/view/delete with status tracking · background PDF parsing + chunking + indexing (SQLite) · TF-IDF retrieval with per-vehicle retrieval for comparisons · LLM answers with tables and `[S#]` source citations · explicit "not supported by brochures" behaviour.

## Stack
FastAPI, SQLite, pypdf, scikit-learn (TF-IDF), Anthropic API, vanilla JS frontend.

## Run locally
```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env   # fill values, then export them (or set in shell)
uvicorn app:app --reload
```
Open http://localhost:8000, register, upload brochures (e.g. Alcazar, Creta, i20, Aura), and chat.
Without `ANTHROPIC_API_KEY` the app still works and shows the top matching brochure passages.

## Deploy (Render)
New Web Service → connect repo → Build: `pip install -r requirements.txt` → Start: `uvicorn app:app --host 0.0.0.0 --port $PORT`
→ add env vars `SECRET_KEY`, `ANTHROPIC_API_KEY`. Add a persistent disk mounted at `/data` and set `DATA_DIR=/data` so uploads survive restarts.

## Architecture
PDF → per-page text → 1000-char chunks (200 overlap) → SQLite. Query → detect vehicle names → TF-IDF top chunks per vehicle → LLM with strict "answer only from excerpts" prompt → answer + sources.

## Limitations
TF-IDF is lexical (swap in embeddings + a vector DB to improve); scanned PDFs need OCR; free hosting may sleep.
