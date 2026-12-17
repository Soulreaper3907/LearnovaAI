# Learnova AI — Setup Guide

## Prerequisites

- **Node.js:** v20+ (verified on v26.13.1 with `npm.cmd`)
- **Python:** 3.11+ (verified on 3.13.3)
- **Supabase Project:** PostgreSQL with `pgvector` enabled, Auth, and Storage
- **Google Gemini API Key:** From Google AI Studio
- **Optional:** Tesseract OCR binary on `PATH` for local offline OCR (Gemini Vision handles image & scanned PDF analysis automatically when `GEMINI_API_KEY` is set)

## 1. Database Setup (Supabase)

Run the SQL migrations in order inside your Supabase SQL Editor:
1. `database/migrations/001_initial_schema.sql` — Extensions (`pgcrypto`, `vector`), all 11 tables, indexes, triggers, and `handle_new_user()` trigger.
2. `database/migrations/002_rls_policies.sql` — Row Level Security policies and private `learnova-documents` storage bucket policies.
3. `database/migrations/003_vector_search_rpc.sql` — `match_document_chunks` pgvector similarity RPC.
4. `database/migrations/004_grants_and_permissions.sql` — Schema, table, sequence, and RPC `GRANT` permissions for `service_role` and `authenticated`.

## 2. Backend Setup

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Edit `backend/.env` with your credentials:
- `SUPABASE_URL`
- `SUPABASE_ANON_KEY`
- `SUPABASE_SERVICE_ROLE_KEY`
- `SUPABASE_JWT_SECRET`
- `GEMINI_API_KEY`

Run the backend server:
```powershell
.\.venv\Scripts\uvicorn.exe main:app --reload --port 8000
```

Run backend tests:
```powershell
.\.venv\Scripts\python.exe -m pytest -v
```

## 3. Frontend Setup

```powershell
cd frontend
npm.cmd install
Copy-Item .env.example .env
```

Edit `frontend/.env`:
- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`
- `VITE_API_BASE_URL=http://localhost:8000/api/v1`

Run the frontend dev server:
```powershell
npm.cmd run dev
```

Verify TypeScript, linting, and production build:
```powershell
npm.cmd run typecheck
npm.cmd run lint
npm.cmd run build
```
