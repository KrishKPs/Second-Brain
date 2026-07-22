# Second Brain — Project Context

Drop this file into any new Claude chat so it picks up exactly where we left off.

---

## What We Are Building

A local, offline, semantic search engine for screenshots.

**The problem:** Screenshots pile up in a folder with useless filenames like `Screenshot 2024-03-15 at 2.43.11 PM.png`. They are images — not searchable text. You cannot grep them, Spotlight-search their content, or find them by meaning.

**The solution:** A system that lets you type a natural language query like `"that socket error message"` or `"the pricing page with the orange button"` and get back the exact screenshot — matched by meaning, not filename or keyword.

**The technical USP:** Entirely free, open-source, local, and offline. No API keys. No cloud. No per-query cost. Screenshot data never leaves your machine. This is a strong privacy talking point in interviews.

---

## The 4-Stage Pipeline

```
Screenshot → OCR → Embed → Store → Search
```

**Stage 1 — OCR (pytesseract + Pillow)**
Read the pixels, extract raw text. Tesseract reads what is written inside the image.

**Stage 2 — Embed (sentence-transformers, all-MiniLM-L6-v2)**
Convert that text into a 384-dimension vector that captures meaning. Similar meanings produce similar vectors even with zero overlapping words. "money page" and "pricing & plans" land close together in vector space.

**Stage 3 — Store (ChromaDB)**
Persist those vectors locally alongside metadata (filename, path, modified date, char count). ChromaDB uses HNSW under the hood for fast approximate nearest-neighbor search.

**Stage 4 — Search (cosine similarity)**
Embed the user's query the same way. Find the stored vectors closest in direction. Return the matching screenshots.

---

## Build Plan

### Day 1 — The CLI (terminal only, no server)

Build order is strict. Each file depends on the one above it.

| Step | File | What it does |
|------|------|-------------|
| 1 | `requirements.txt` | All dependencies pinned |
| 2 | `src/config.py` | All constants in one place |
| 3 | `src/ocr.py` | Tesseract wrapper + folder scanner |
| 4 | `src/embedder.py` | Load model, expose embed() and embed_batch() |
| 5 | `src/store.py` | ChromaDB client, add/query/count/already_indexed |
| 6 | `src/brain.py` | Thin class that wires all 4 stages together |
| 7 | `cli.py` | Two commands: index and search |

**End state of Day 1:**
```bash
python cli.py index ~/Screenshots/
python cli.py search "that socket error message"
```

### Day 2 — The Server + Auto-indexing

| Step | File | What it does |
|------|------|-------------|
| 8 | `api/main.py` | FastAPI server with /index and /search endpoints |
| 9 | n8n workflow | Watches folder → hits /index automatically on new files |

**End state of Day 2:**
New screenshot lands in your folder → n8n detects it → hits your FastAPI server → it gets indexed automatically → immediately searchable.

---

## Project Structure

```
second_brain/
├── src/
│   ├── __init__.py
│   ├── config.py       ✅ done
│   ├── ocr.py          ✅ done
│   ├── embedder.py     ← next
│   ├── store.py
│   └── brain.py
├── api/
│   ├── __init__.py
│   └── main.py
├── tests/
│   ├── __init__.py
│   ├── test_ocr.py
│   ├── test_embedder.py
│   └── test_search.py
├── cli.py
├── requirements.txt    ✅ done
├── .env.example
├── .gitignore
└── README.md
```

---

## Stack

| Layer | Tool | Why |
|-------|------|-----|
| OCR | pytesseract + Pillow | Free, offline, handles PNG/JPG/TIFF/WEBP |
| Embedding | sentence-transformers | Local CPU, 80MB model, strong semantic accuracy |
| Vector DB | ChromaDB | Persistent to disk, metadata filtering, cosine similarity built in |
| CLI | argparse + tqdm | No extra deps, progress bars on indexing |
| API (Day 2) | FastAPI | Same request/response model as raw sockets but production-grade |
| Auto-index (Day 2) | n8n | File watcher → HTTP → your FastAPI server |

---

## Environment

- Machine: MacBook Pro
- Conda env: `second` (Python 3.11)
- Activate with: `conda activate second`
- Project folder: `second_brain/`
- Dependencies installed via: `pip install -r requirements.txt`

---

## Current Progress

- [x] Conda environment created (`second`, Python 3.11)
- [x] `requirements.txt` created and installed
- [x] `src/__init__.py` created
- [x] `src/config.py` — complete
- [x] `src/ocr.py` — complete
- [ ] `src/embedder.py` — next
- [ ] `src/store.py`
- [ ] `src/brain.py`
- [ ] `cli.py`
- [ ] `api/main.py`
- [ ] `tests/`
- [ ] `README.md`

---

## Key Design Decisions (for interviews)

**Why cosine similarity and not dot product?**
Vectors are L2-normalized before storage. On normalized vectors dot product equals cosine similarity — but being explicit about normalization shows you understand what the distance metric actually measures.

**Why all-MiniLM-L6-v2?**
Speed/quality tradeoff. 384 dims, ~5ms per embed on CPU, 80MB download. Swap to `all-mpnet-base-v2` for higher quality at ~420MB if RAM allows.

**Why ChromaDB over FAISS?**
FAISS is in-memory only by default — data is gone on restart. ChromaDB persists to disk, supports metadata filtering, and wraps HNSW under the hood. For a local tool that survives reboots, Chroma wins.

**Why OCR + text embed instead of CLIP?**
CLIP embeds images directly without OCR, but requires a GPU and struggles with dense text (error messages, pricing tables, code snippets). For screenshots that are mostly text, OCR + a text embedding model is faster, cheaper, and more accurate.

**Why psm 3?**
Tesseract page segmentation mode 3 = fully automatic layout detection. Best default for mixed-content screenshots. Switch to psm 6 for screenshots that are pure code or uniform text blocks.

**Why frozenset for SUPPORTED_EXTENSIONS?**
Membership checks (`".png" in SUPPORTED_EXTENSIONS`) are O(1) on a set vs O(n) on a list. Also immutable — prevents accidental mutation.

---

## Requirements.txt

```
pytesseract==0.3.13
Pillow==10.3.0
sentence-transformers==3.0.1
chromadb==0.5.3
tqdm==4.66.4
fastapi==0.111.0
uvicorn==0.30.1
python-multipart==0.0.9
```

---

## Interview Talking Points

This project demonstrates:
- Vector search built from primitives (not a framework wrapper)
- OCR pipeline with real error handling
- Local-first architecture (privacy + cost angle)
- The full semantic search stack end to end: text → vector → store → retrieve
- FastAPI serving (Day 2) connecting directly to prior socket/networking knowledge
- n8n orchestration showing awareness of automation tooling

When asked "walk me through your project" — start with the problem (screenshots are unsearchable), then the pipeline (OCR → embed → store → search), then the tradeoffs (why these tools, what you'd change at scale).