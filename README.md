# Babel.ai

> **A private, local-first library that thinks with you.**

![Babel.ai preview](preview.png)

Babel.ai turns a personal document collection into an active, searchable, answerable body of knowledge — running **entirely on your own machine**. It catalogues everything you own, understands it by meaning (full‑text extraction, OCR, and semantic embeddings), and lets you search, read, and question it with cited answers. Nothing leaves your device by default.

*This is a public showcase of a private project. The source code is kept private — happy to give a walkthrough or live demo on request.*

## Why it's different

- **Privacy by construction** — on‑device by default; no cloud dependency for core features.
- **Whole‑collection ownership** — built for thousands of documents, not a handful: catalogue, dedup, and an automatic knowledge graph.
- **An experience layer** — guided reading "walks" through a book, and a Course mode (modules, quizzes, exportable flashcards).

## What it does

- **Catalogue & hygiene** — scans your folders, extracts metadata, finds duplicates, keeps a live index.
- **Understanding** — full‑text extraction, OCR for scanned PDFs, semantic embeddings.
- **Search** — keyword, semantic, and hybrid (rank‑fused) modes.
- **Chat with your library** — ask in plain language and get answers with clickable citations, using a local model by default.
- **Knowledge graph** — an automatic map of how your documents relate.
- **Course mode** — turn a book into modules, quizzes, and Anki‑exportable flashcards.

## Tech

TypeScript · Python · FastAPI · SQLite · vector search / embeddings · local LLM via Ollama (optional cloud key) · D3.js knowledge graph.

## Status

Running on a real **3,200+ document** library. Active development.

---

Built by **Luc Nanga**. The application source is private — reach out for a walkthrough or demo.
