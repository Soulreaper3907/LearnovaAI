# Learnova AI — API Documentation

Base URL: `/api/v1`  
Authentication: `Authorization: Bearer <supabase_access_token>` (required on all endpoints except `/health`).

## Health & Auth
- `GET /health` — Service health, environment, and credential configuration flags.
- `GET /auth/verify` — Verifies Bearer JWT and returns `{ id, email, full_name }`.

## Profile & Preferences
- `GET /profile` — Returns `{ profile, preferences }` (auto-provisions defaults if missing).
- `PATCH /profile` — Updates `{ full_name, avatar_url, bio }`.
- `PATCH /profile/preferences` — Updates `{ preferred_language, default_explanation_level, theme, voice_enabled }`.
- `DELETE /profile` — Deletes stored files, profile/cascaded rows, and Auth user.

## Conversations & AI Tutor
- `GET /conversations?limit=30&offset=0` — Lists user conversations.
- `POST /conversations` — Creates a conversation `{ title, explanation_level, document_id?, mode }`.
- `PATCH /conversations/{conversation_id}` — Renames `{ title }`.
- `DELETE /conversations/{conversation_id}` — Deletes conversation and messages.
- `GET /conversations/{conversation_id}/messages` — Lists messages chronologically.
- `POST /conversations/{conversation_id}/messages` — Synchronous AI tutor response `{ content, explanation_level, document_ids?, regenerate? }`.
- `POST /conversations/{conversation_id}/messages/stream` — Server-Sent Events (`metadata`, `chunk`, `done`, `error`) streaming AI tutor response.

## Documents & RAG
- `GET /documents` — Lists uploaded documents and processing statuses.
- `GET /documents/{document_id}` — Returns document metadata and signed `preview_url`.
- `POST /documents/upload` — Multipart upload (`PDF`, `DOCX`, `TXT`, `JPG`, `JPEG`, `PNG`, `WEBP`, max 25 MB); runs background extraction & pgvector indexing.
- `DELETE /documents/{document_id}` — Deletes storage object, document metadata, and chunks.
- `POST /documents/{document_id}/ask` — Grounded document Q&A `{ question, explanation_level?, page_number? }` returning `{ answer, grounded, sources }`.
- `POST /documents/{document_id}/summarize` — Summarizes document `{ summary_type, save_as_note }` (`short`, `detailed`, `chapter_wise`, `topic_wise`, `important_points`, `definitions`, `formulas`, `revision`).

## Study Notes
- `GET /notes?q=...` — Lists/searches saved study notes.
- `POST /notes/generate` — Generates and persists notes from `{ topic | document_id | conversation_id, note_type, title? }`.
- `PATCH /notes/{note_id}` — Edits `{ title, content, tags }`.
- `DELETE /notes/{note_id}` — Deletes note.

## Quizzes
- `GET /quizzes` — Lists user quizzes.
- `GET /quizzes/{quiz_id}` — Returns quiz and questions (hides `correct_answer` unless `practice_mode=true`).
- `POST /quizzes/generate` — Generates quiz `{ topic, document_id?, chapter?, question_count, difficulty, question_type, practice_mode }`.
- `POST /quizzes/{quiz_id}/submit` — Grades `{ answers }` and persists `quiz_attempts` with weak topics.
- `GET /quizzes/attempts/history` — Lists past quiz attempts.

## Interactive Learning Mode, Voice & History
- `GET /interactive/sessions` — Lists interactive learning sessions.
- `POST /interactive/sessions` — Starts guided topic session `{ topic, explanation_level, document_id? }`.
- `POST /interactive/sessions/{session_id}/step` — Advances or adapts session (`next_lesson`, `explain_simpler`, `another_example`, `real_world`, `test_understanding`, `go_deeper`, `revise_previous`, `submit_answer`).
- `GET /tts/voices` — Lists curated studio neural Female & Male voices.
- `POST /tts/speak` — Synthesizes `{ text, voice_id, rate }` into crisp `audio/mpeg` MP3 audio.
- `POST /tts/speak-synced` — Synthesizes `{ text, voice_id, rate }` into `{ audio_base64, mime_type, spoken_text, word_timings }` using real `WordBoundary` timestamps (`start_ms`, `end_ms`) for sentence/word highlighting.
- `WS /live-tutor/ws?token=<jwt>&conversation_id=<optional>` — Authenticated real-time Live Interactive Tutor WebSocket supporting turn-taking (`utterance`), RAG document grounding, instant `interrupt` cancellation, and streaming `ai_text` + `ai_audio` responses.
- `GET /history?q=...` — Returns unified activity across conversations, documents, notes, quiz attempts, and interactive sessions.
