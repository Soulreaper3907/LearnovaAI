# Learnova AI — System Architecture

## High-Level Architecture

```
Browser (React 18 + Vite + Tailwind + TanStack Query)
   ├── Supabase Auth SDK (JWT issuance & session refresh)
   └── HTTPS / SSE ──► FastAPI Backend (Python 3.13)
                         ├── Auth Dependency (JWT HS256 / Supabase get_user + Rate Limiter)
                         ├── Processors (PyMuPDF, python-docx, Pillow/OCR+Vision, TXT)
                         ├── Background Worker (Extract → Clean → Chunk → Embed → pgvector)
                         ├── RAG Service (pgvector match_document_chunks + Grounded Prompts)
                         ├── Services (Gemini AI, Summary, Notes, Quiz, Interactive, Storage)
                         ├── Google Gemini API (gemini-2.5-flash + text-embedding-004)
                         └── Singleton Supabase Service Client (PostgreSQL + pgvector + Storage)
```

## Security & Data Isolation

1. **Authentication Verification:** Protected endpoints require a valid Supabase Bearer JWT verified via `SUPABASE_JWT_SECRET` (HS256, `aud="authenticated"`) or `supabase.auth.get_user(token)`.
2. **Defense in Depth (RLS + Server Filters):** Every PostgreSQL table enables Row Level Security (`auth.uid() = user_id`), and every backend query filters explicitly by `current_user.id`.
3. **Private File Storage:** Documents are stored under `{user_id}/{uuid}_{sanitized_filename}` inside a private `learnova-documents` bucket; previews use short-lived signed URLs.
4. **Upload Validation:** Files are checked for size (<= 25 MB), extension allowlist, sanitized filename, and magic-byte file signatures (`%PDF-`, `PK\x03\x04`, JPEG/PNG/WEBP headers, null-byte rejection for `.txt`).
5. **Prompt Injection Defense:** Retrieved document excerpts are wrapped inside `<untrusted_document_data>` XML delimiters with explicit instructions treating document text as untrusted reference data only.
6. **Secret Redaction:** Logging uses `RedactingFilter` to mask Bearer tokens, JWTs, and API keys; Gemini and Supabase service-role keys exist exclusively on the backend.

## Document Processing & RAG Pipeline

1. **Upload:** `POST /api/v1/documents/upload` validates magic bytes, uploads to Supabase Storage, creates a `documents` row with `status = 'uploaded'`, and enqueues `process_document_pipeline`.
2. **Extraction:** `ProcessorRegistry` selects `PdfProcessor` (PyMuPDF with page-number tracking and scanned-page image OCR fallback), `DocxProcessor` (paragraphs & tables), `TxtProcessor` (safe decoding), or `ImageProcessor` (Pillow verification + Tesseract OCR when available + Gemini Vision). Extensible registry supports future `.pptx` / `.xlsx` processors.
3. **Chunking & Embedding:** `chunk_pages()` cleans text and creates overlapping chunks (`RAG_CHUNK_SIZE=1200`, `RAG_CHUNK_OVERLAP=200`) preserving `page_number` and `chunk_index`, then embeds via `text-embedding-004` (`output_dimensionality=768`).
4. **Vector Search:** `match_document_chunks` RPC performs HNSW cosine similarity search restricted to `p_user_id` and `status = 'completed'`, filtering by similarity threshold (`0.35`) and optional `p_document_ids`.
5. **Grounded Generation:** Retrieved chunks are formatted into a strict grounded prompt requiring page citations and prohibiting fabricated claims.
