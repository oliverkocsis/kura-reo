# Kura Reo Software Architecture

## 1. High-Level Architecture
Kura Reo is a local-first, open-source application with clear separations between UI, API, processing, and LLM provider adapters.

### Components and Responsibilities
- `Web App (Frontend)`
  - Upload/paste Markdown articles
  - Show grammar explanations, quizzes, and learner results
  - Manage local learner profile and study sessions
- `API Service (Backend)`
  - Auth/session (local-first, optional)
  - CRUD for articles, analyses, exercises, attempts
  - Job orchestration for async LLM tasks
- `LLM Orchestrator`
  - Provider-agnostic interface
  - Prompt templates, structured output validation
  - Retry/fallback across OpenAI/Anthropic
- `Content Processing Pipeline`
  - Markdown parsing/chunking
  - Linguistic preprocessing (sentence split, token stats)
  - Grammar candidate extraction and ranking
- `Exercise Engine`
  - Word tests, cloze tests, translation Dutch <-> English
  - Automatic answer keys and scoring rubrics
- `Storage Layer`
  - PostgreSQL for relational data
  - Object storage (local filesystem/MinIO) for raw article snapshots
- `Background Worker`
  - Executes long-running analysis/generation tasks
  - Idempotent jobs with status tracking

```mermaid
flowchart LR
  U["Learner"] --> FE["Frontend (Next.js)"]
  FE --> API["Backend API (FastAPI)"]
  API --> DB["PostgreSQL"]
  API --> Q["Job Queue (Redis)"]
  Q --> W["Worker"]
  W --> ORCH["LLM Orchestrator"]
  ORCH --> OA["OpenAI Adapter"]
  ORCH --> AN["Anthropic Adapter"]
  W --> FS["Local Files/MinIO"]
  API --> FE
```

## 2. Proposed Tech Stack
- `Frontend`: Next.js (React + TypeScript), TailwindCSS, TanStack Query
- `Backend API`: FastAPI (Python 3.12), Pydantic, Uvicorn
- `Database`: PostgreSQL 16
- `Background Jobs`: Celery (or RQ) + Redis
- `LLM Orchestration`: Internal abstraction module (`LLMClient` interface), JSON-schema constrained outputs
- `Content Parsing`: `markdown-it-py`, `spaCy` (optional for linguistic hints)
- `Auth`: Local user mode for MVP; optional OAuth in Phase 2
- `Dev/Infra`: Docker Compose, GitHub Actions, pre-commit hooks

Why this stack:
- Practical for a small team
- Strong OSS ecosystem
- Easy local development and self-hosting
- Good contributor familiarity and onboarding speed

## 3. Data Model
Core entities:
- `User`
  - `id`, `email` (optional MVP), `display_name`, `native_language`, `target_language`, `created_at`
- `Article`
  - `id`, `user_id`, `title`, `source_type` (manual/import), `markdown_body`, `language`, `created_at`
- `AnalysisJob`
  - `id`, `article_id`, `status` (queued/running/succeeded/failed), `provider`, `model`, `error`, `created_at`, `finished_at`
- `GrammarInsight`
  - `id`, `article_id`, `topic`, `rule_explanation`, `example_sentence`, `difficulty`, `confidence`
- `VocabularyItem`
  - `id`, `article_id`, `lemma`, `surface_form`, `translation`, `pos`, `frequency_score`
- `ExerciseSet`
  - `id`, `article_id`, `type` (vocab/translation/cloze/mixed), `instructions`, `created_at`
- `ExerciseItem`
  - `id`, `exercise_set_id`, `prompt`, `expected_answer`, `metadata_json`
- `Attempt`
  - `id`, `user_id`, `exercise_set_id`, `score`, `submitted_at`
- `AttemptItem`
  - `id`, `attempt_id`, `exercise_item_id`, `learner_answer`, `is_correct`, `feedback`

Relationships:
- `User 1:N Article`
- `Article 1:N GrammarInsight`
- `Article 1:N VocabularyItem`
- `Article 1:N ExerciseSet`
- `ExerciseSet 1:N ExerciseItem`
- `ExerciseSet 1:N Attempt`
- `Attempt 1:N AttemptItem`

## 4. LLM Workflow Design
Pipeline for article -> teaching outputs:

1. `Ingest`
- Accept Markdown input
- Normalize whitespace and headings
- Detect source and target language pair (e.g., Dutch <-> English)

2. `Segment`
- Split into semantic chunks by headings/paragraph length
- Keep sentence references for traceability

3. `Grammar Extraction`
- Prompt LLM to identify top grammar patterns relevant to intermediate learners
- Require structured output:
  - rule name
  - concise explanation
  - in-article examples
  - common learner mistakes

4. `Vocabulary Selection`
- Rank words by pedagogical value (frequency + article relevance + learner level)
- Generate Dutch/English mappings and usage examples

5. `Exercise Generation`
- Generate exercise sets:
  - word test (definition/usage)
  - translation EN->NL
  - translation NL->EN
  - cloze/context completion
- Include answer keys and rationale

6. `Evaluation Rubric`
- Deterministic scoring first (exact/normalized matching)
- LLM-assisted semantic grading for free-text when needed
- Return concise feedback and next-step recommendations

7. `Safety + Quality Gate`
- Validate JSON schema
- Reject hallucinated grammar references without article grounding
- Retry with stricter prompts on validation failures

Prompting approach:
- System prompt: strict teacher role + output format contract
- Task prompt: article chunk + CEFR target + exercise constraints
- Guardrails:
  - "Use only article evidence"
  - "No fabricated vocabulary entries"
  - "Return JSON only"

## 5. API Design
Base path: `/api/v1`

### `POST /articles`
Create article from Markdown.

Request:
```json
{
  "title": "Dutch Climate Policy",
  "markdown_body": "# Title\n...",
  "language": "nl"
}
```

Response:
```json
{
  "id": "art_123",
  "status": "created"
}
```

### `POST /articles/{article_id}/analyze`
Start async grammar+exercise generation.

Request:
```json
{
  "provider": "anthropic",
  "model": "claude-sonnet",
  "target_language": "en",
  "exercise_types": ["vocab", "translation", "cloze"]
}
```

Response:
```json
{
  "job_id": "job_456",
  "status": "queued"
}
```

### `GET /jobs/{job_id}`
Check job status and links to outputs.

Response:
```json
{
  "job_id": "job_456",
  "status": "succeeded",
  "article_id": "art_123",
  "result": {
    "grammar_insights": 6,
    "exercise_sets": 3
  }
}
```

### `GET /articles/{article_id}/grammar-insights`
Return extracted grammar explanations.

### `GET /articles/{article_id}/exercise-sets`
Return generated tests.

### `POST /exercise-sets/{set_id}/attempts`
Submit learner answers for scoring.

Request:
```json
{
  "answers": [
    {"exercise_item_id": "item_1", "answer": "het beleid"},
    {"exercise_item_id": "item_2", "answer": "I went to school"}
  ]
}
```

Response:
```json
{
  "attempt_id": "att_789",
  "score": 82,
  "feedback_summary": "Strong vocabulary recall; review word order in subordinate clauses."
}
```

## 6. Repository Structure (GitHub OSS)
```text
kura-reo/
  apps/
    web/                      # Next.js frontend
    api/                      # FastAPI service
    worker/                   # Celery/RQ worker
  packages/
    llm-core/                 # Provider interface, prompt templates, schema validation
    exercise-engine/          # Exercise generation/scoring helpers
    shared-types/             # API contracts and shared DTOs
  infra/
    docker/
    compose/
  docs/
    architecture.md
    api.md
    prompts.md
  scripts/
    dev/
    seed/
  .github/
    workflows/
  README.md
```

## 7. MVP Scope vs. Phase 2
### MVP
- Markdown article ingestion (manual paste/upload)
- Async analysis via one provider abstraction layer supporting OpenAI + Anthropic
- Grammar insights + vocabulary extraction
- Exercise generation: vocab + bidirectional translation + cloze
- Attempt submission and scoring
- Local Docker Compose setup

### Phase 2
- Adaptive difficulty based on learner performance
- Spaced repetition scheduling
- Multi-article learning paths
- Audio ingestion/transcripts for podcast mode
- Optional collaboration and class mode
- Optional hosted SaaS layer (still preserving self-host path)

## 8. Testing Strategy and CI
Testing pyramid:
- `Unit tests`
  - Prompt builders, parsers, validators, scoring logic
- `Integration tests`
  - API + DB + queue + worker with mocked LLM providers
- `Contract tests`
  - Ensure provider adapters return normalized schema
- `E2E tests`
  - Upload article -> analyze -> answer exercise flow (Playwright)

CI (GitHub Actions):
- Lint: `ruff`, `mypy`, `eslint`, `tsc`
- Test: backend + frontend suites
- Build: Docker images (PR check)
- Security: `trivy`/`grype`, dependency audit
- Optional nightly: run small real-model smoke tests behind secrets

## 9. Security and Privacy
- Store learner content locally by default
- Encrypt secrets via `.env` + documented secret handling
- Avoid logging raw article bodies in production logs
- Add PII-safe logging and request IDs
- Validate and sanitize Markdown input to prevent injection/XSS
- Rate-limit analyze endpoints to prevent abuse
- Provide data export/delete commands for local user control

## 10. Deployment Options
### Local-first (recommended)
- Docker Compose services: `web`, `api`, `worker`, `postgres`, `redis`
- Single command bootstrap: `make dev-up`

### Simple cloud VM (later)
- Deploy same Docker Compose stack to one VM
- Reverse proxy with Caddy or Nginx + TLS
- Nightly backups of Postgres volume
- Keep architecture portable to Kubernetes if needed

## Prioritized Implementation Plan (First 6 Milestones)
1. `Foundation`: Monorepo scaffold, Docker Compose, basic CI, coding standards.
2. `Core API`: Article CRUD, job model, queue wiring, status endpoints.
3. `LLM Abstraction`: Provider adapters (OpenAI + Anthropic), JSON schema validation, retries.
4. `Learning Outputs`: Grammar extraction + vocabulary + exercise generation pipeline.
5. `Learner Loop`: Attempts API, scoring, feedback generation, frontend workflow.
6. `Hardening`: Integration/e2e tests, security controls, contributor docs, sample datasets.
