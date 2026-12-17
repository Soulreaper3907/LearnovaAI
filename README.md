# Learnova AI

**Learn Anything. Understand Everything.**

Learnova AI is a full-stack AI-powered educational platform that combines an adaptive personal AI tutor, intelligent document workspace with Retrieval-Augmented Generation (RAG), AI study notes generator, interactive quiz engine, guided step-by-step learning mode, voice interaction, and unified learning history.

## Features

- **AI Personal Tutor:** Multi-turn streaming conversations with selectable explanation depth (`Beginner`, `Intermediate`, `Advanced`, `Expert`, `Explain Like I'm 10`, `Automatic`), conversation persistence, renaming, deleting, and response regeneration.
- **Intelligent Document Workspace:** Upload `PDF`, `DOCX`, `TXT`, and images (`JPG`, `JPEG`, `PNG`, `WEBP`) with magic-byte MIME validation, private Supabase Storage persistence, PyMuPDF/python-docx/Pillow/OCR+Gemini Vision extraction, pgvector chunk indexing, split-screen preview, and page-cited grounded Q&A.
- **AI Summarization:** Short, detailed, chapter-wise, topic-wise, important points, definitions, formulas, and revision summaries with hierarchical map-reduce processing for long documents.
- **AI Study Notes Generator:** Generate simple, detailed, exam-prep, quick-revision, or chapter-wise notes from topics, documents, or conversations; edit, copy, download Markdown, search, and delete.
- **AI Quiz Generator:** Multiple-choice, true/false, fill-in-the-blank, short-answer, and mixed quizzes with configurable difficulty, question count, practice mode, one-question-at-a-time runner, and weak-topic diagnostics.
- **Interactive Learning Mode:** Guided multi-step lessons with prerequisites, comprehension checks, answer evaluation, and adaptive controls (*Explain more simply*, *Give another example*, *Show a real-world application*, *Test my understanding*, *Go deeper*, *Revise previous concepts*).
- **Voice Interaction:** Browser speech-to-text microphone input and text-to-speech playback with graceful permission and browser-support handling.
- **Learning History, Profile & Settings:** Real activity tracking, light/dark/system theming, language & depth preferences, password management, and full account deletion.

## Technology Stack

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS, Framer Motion, Lucide React, React Router, TanStack Query, React Hook Form, Zod, Supabase JS
- **Backend:** Python 3.13, FastAPI, Pydantic v2, Google GenAI SDK (`google-genai`), PyMuPDF, python-docx, Pillow, pytesseract, PyJWT, SQLAlchemy
- **Database & Auth:** Supabase PostgreSQL, Supabase Auth, Supabase Storage, pgvector
- **Deployment:** Vercel (frontend) + Render (backend)

## Quick Start

See [SETUP.md](SETUP.md) for step-by-step installation, environment variables, database migrations, and running locally.

## Documentation

- [ARCHITECTURE.md](ARCHITECTURE.md) — System design, RAG pipeline, and security boundaries
- [SETUP.md](SETUP.md) — Environment configuration, SQL migrations, and local dev commands
- [API_DOCUMENTATION.md](API_DOCUMENTATION.md) — FastAPI REST & SSE endpoint specifications
- [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md) — Vercel, Render, and Supabase production deployment guide
- [PROJECT_STATUS.md](PROJECT_STATUS.md) — Phase completion and verification status
