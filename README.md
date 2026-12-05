# AI Invoice Auditor

> Reference architecture and implementation of an AI Invoice Auditor, Phases 0–3, built with synthetic data only.

A containerized invoice-processing pipeline in Python. It durably ingests invoice files (dropped
into a folder or uploaded over HTTP), records every step in PostgreSQL with an append-only audit
trail, lets multiple workers safely claim jobs, and extracts structured invoice data locally from
digital PDFs, scanned PDFs, DOCX files and images (embedded text or Tesseract OCR). Translation,
validation, human review, RAG, reporting and a UI are planned later phases and are not
implemented yet.

## Features

- **Upload API** (FastAPI): `POST /api/v1/invoices` streams a file into the intake folder; `GET /health`
- **Folder monitor**: waits until a file is stable, hashes it (SHA-256), detects duplicates, stores
  an immutable read-only copy under `data/invoices/YYYY/MM/<uuid>.<ext>` and queues it
- **Durable workflow state** in PostgreSQL with a central state machine and append-only `audit_events`
- **Workers** that claim jobs with `FOR UPDATE SKIP LOCKED`, retry failures up to a limit and
  recover stale leases; scale horizontally with Docker Compose
- **Local extraction**: PDF embedded text with OCR fallback, DOCX paragraphs and tables, image OCR;
  deterministic field extraction into a Pydantic `NormalizedInvoice` (invoice number, date, vendor,
  currency, subtotal, tax, total, line items) with `Decimal` amounts and per-field evidence
- **Schema migrations** in `migrations/`, applied automatically on startup under an advisory lock

## Tech stack

- Python 3.11 (Docker images use `python:3.11-slim`)
- FastAPI + Uvicorn (upload API)
- PostgreSQL 17, SQLAlchemy 2, psycopg 3
- Pydantic 2
- pypdf, pypdfium2, python-docx, Pillow, pytesseract + Tesseract OCR
- Docker / Docker Compose
- pytest (with reportlab and httpx for fixtures and API tests)

## Project structure

```
app/
  api.py                  Upload API (FastAPI)
  monitor.py              Watches data/incoming and runs the ingestion use case
  worker.py               Claims queued invoices and runs extraction
  worker_repository.py    Job claiming, retries, stale recovery, extraction persistence
  state_machine.py        Invoice statuses and allowed transitions
  config.py               Settings from environment variables
  db.py                   Engine creation and migration runner
  application/            Use case (ingest_invoice.py) and ports (repository/file-store contracts)
  domain/                 File policy (supported types, hashing, stability) and value objects
  infrastructure/         PostgreSQL repository and local file store adapters
  extraction/             Document extractors, OCR, deterministic field extraction, models
  ingestion.py            Compatibility facade over the ingestion use case
migrations/               SQL migrations (0001 ingestion, 0002 worker claims, 0003 extraction)
tests/unit/               Unit tests
tests/integration/        PostgreSQL and real-Tesseract integration tests
tests/fixtures/           Synthetic invoice generators
plan/                     Architecture/delivery plan and file-by-file explanation
Dockerfile                Monitor/worker image (includes Tesseract)
Dockerfile.api            Upload API image
docker-compose.yml        postgres, monitor, worker and api services
```

## Clean architecture

The ingestion path is split into dependency-inverted layers:

```text
monitor (interface adapter)
    → application/ingest_invoice.py (use case)
        → application/ports.py (repository and file-store contracts)
            ← infrastructure/postgres.py + infrastructure/files.py
        → domain/file_policy.py + domain/models.py (pure rules and values)
```

The application use case owns the workflow, the domain owns file policies and value objects, and
infrastructure owns PostgreSQL/filesystem details. `app/ingestion.py` remains a compatibility
facade for existing callers; new code should compose the use case and adapters directly.

## Architecture

```mermaid
flowchart LR
    U[Upload API] --> A
    A[./data/incoming] --> B[Monitor: stable-file check]
    B --> C[SHA-256 and duplicate lookup]
    C -->|new file| D[Immutable ./data/invoices/YYYY/MM/UUID.ext]
    D --> E[(PostgreSQL: invoice status QUEUED)]
    E --> F[Append-only audit_events]
    C -->|duplicate| G[audit event on existing invoice]
    G --> H[./data/incoming/duplicates]
    E --> W[Workers: claim, extract]
    W --> X[(Extraction tables, status TRANSLATING)]
```

PostgreSQL is the workflow-state source of truth. `./data` is a host bind mount that holds the
original invoice files (mounted read-only into workers). Database files use Docker's
`postgres_data` named volume. PostgreSQL is published only on `127.0.0.1:54329` by default (for
local integration tests); services use the Compose service name internally. The API is published
on `127.0.0.1:8000` by default.

## State machine

Statuses and allowed transitions live in `app/state_machine.py`. The implemented path is
`DISCOVERED → QUEUED → EXTRACTING → TRANSLATING`, with `FAILED` and retry back to `QUEUED`.
`TRANSLATING → VALIDATING → COMPLETED`, `NEEDS_REVIEW`, `INDEXING` and `INDEXED` are declared for
later phases. Invalid transitions raise `InvalidStateTransition`.

## Setup and run

Requires Docker with Docker Compose.

```bash
cp .env.example .env      # then set your own POSTGRES_PASSWORD
docker compose up --build
```

### Submitting invoices

Supported types: PDF, DOCX, PNG, JPG/JPEG, TIFF, BMP.

Drop a file into `data/incoming/`, or upload it:

```bash
curl -F "file=@invoice.pdf" http://localhost:8000/api/v1/invoices
# -> 202 {"submission_id": "...", "filename": "invoice.pdf", "status": "SUBMITTED"}
```

The monitor waits until the file is unchanged for `FILE_STABILITY_SECONDS`, hashes it, stores an
immutable UUID-named copy in `data/invoices/YYYY/MM/`, records audit history and sets the status
to `QUEUED`. Processed source files move to `data/incoming/processed/`; duplicates move to
`data/incoming/duplicates/`, so restarts never re-ingest a file and intake evidence is kept.

Generate non-confidential demo documents (digital PDF, scanned PDF, DOCX, PNG and a deliberately
corrupt PDF) into `data/incoming/` and start the stack with two workers:

```bash
python -m pip install -r requirements-dev.txt
python -m tests.fixtures.generate_examples
docker compose up --build --scale worker=2
```

### Checking state

Use the `POSTGRES_USER` / `POSTGRES_DB` values from your `.env` (both default to `invoice_auditor`):

```bash
docker compose exec postgres psql -U invoice_auditor -d invoice_auditor -c "SELECT id, original_filename, status, checksum_sha256 FROM invoices;"
docker compose exec postgres psql -U invoice_auditor -d invoice_auditor -c "SELECT invoice_id, event_type, occurred_at FROM audit_events ORDER BY id;"
```

## Worker behavior (Phase 2)

Workers claim one `QUEUED` row in a short transaction using PostgreSQL `FOR UPDATE SKIP LOCKED`,
set `EXTRACTING`, record `worker_id`/`claimed_at`, and commit before calling the processor. The
processor runs outside the transaction; completion or failure is persisted in a second
transaction guarded by the worker ownership columns. `retry_count` counts completed failed
attempts, and `MAX_PROCESSING_ATTEMPTS` bounds retries (default 3). A processing lease older than
`STALE_JOB_TIMEOUT_SECONDS` is returned to `QUEUED` with an incremented retry count, or becomes
`FAILED` when attempts are exhausted. Claims, failures, retries, stale recovery and state
transitions are all written as append-only audit events.

Scale workers with `docker compose up --scale worker=2`. Each worker uses its container hostname
as its ID unless `WORKER_ID` is set.

## Extraction (Phase 3)

Document-specific extractors first produce a page-aware `RawDocument`. A separate deterministic
field extractor converts it into a `NormalizedInvoice` with `Decimal` monetary values, dates,
line items and field evidence. Digital PDFs use embedded text when the
`PDF_MIN_MEANINGFUL_CHARACTERS` and `PDF_MIN_PRINTABLE_RATIO` thresholds are met; scanned PDFs and
images use local Tesseract OCR. DOCX extraction keeps both paragraphs and table rows.

On retry, the current raw and structured extraction rows are replaced atomically, while audit
events preserve attempt history. A successful extraction commits raw pages, normalized fields,
line items, evidence, audit events and `EXTRACTING → TRANSLATING` in one transaction.

OCR is local and static. Install additional Tesseract language packs in the image (`Dockerfile`)
before adding codes such as `deu` or `fra` to `OCR_LANGUAGES`; workers never download models at
runtime.

## Configuration

Copy `.env.example` to `.env` and adjust. Never commit `.env`; credentials are supplied only
through environment variables.

| Variable | Used by | Purpose (default) |
|---|---|---|
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | Compose | Database name, user and password (set your own password) |
| `POSTGRES_PORT` | Compose | Host port for PostgreSQL on localhost (`54329`) |
| `API_PORT` | Compose | Host port for the upload API on localhost (`8000`) |
| `DATABASE_URL` | monitor, worker | SQLAlchemy URL (built by Compose from the Postgres variables) |
| `DATA_ROOT` | all app services | Root of `incoming/` and `invoices/` (`/data`) |
| `MONITOR_POLL_INTERVAL_SECONDS` | monitor | Scan interval (`2`) |
| `FILE_STABILITY_SECONDS` | monitor | Time a file must stay unchanged before ingestion (`3`) |
| `MAX_FILE_SIZE_BYTES` | monitor | Maximum size of one incoming file (`52428800`) |
| `LOG_LEVEL` | all | Log level (`INFO`) |
| `WORKER_ID` | worker | Worker identifier (container hostname) |
| `WORKER_POLL_INTERVAL_SECONDS` | worker | Idle poll interval (`2`) |
| `MAX_PROCESSING_ATTEMPTS` | worker | Retry bound (`3`) |
| `STALE_JOB_TIMEOUT_SECONDS` | worker | Lease timeout before stale recovery (`300`) |
| `OCR_LANGUAGES` | worker | Tesseract language codes (`eng`) |
| `OCR_DPI` | worker | Rasterization DPI for scanned PDFs (`200`) |
| `EXTRACTION_MAX_PAGES` | worker | Page limit per document (`25`) |
| `PDF_MIN_MEANINGFUL_CHARACTERS` | worker | Minimum embedded-text characters to skip OCR (`40`) |
| `PDF_MIN_PRINTABLE_RATIO` | worker | Minimum printable-character ratio to skip OCR (`0.8`) |
| `TEST_DATABASE_URL` | tests | PostgreSQL URL for integration tests |

## Tests

```bash
python -m pip install -r requirements-dev.txt
pytest                      # PostgreSQL tests skip unless TEST_DATABASE_URL is set
pytest -m "not integration" # unit tests only
```

Unit tests cover the API, ingestion rules, the monitor, state transitions, document dispatch,
PDF/DOCX extraction, OCR fallback, deterministic normalization, provenance and `Decimal` handling.
Integration tests (marked `integration`) cover concurrent claims, retries/recovery and atomic
extraction persistence against PostgreSQL, plus OCR with the real local Tesseract binary:

```bash
docker compose up -d postgres
TEST_DATABASE_URL=postgresql+psycopg://<user>:<password>@localhost:54329/<db> pytest -m integration
```

The OCR integration tests are not skipped automatically and need the `tesseract` binary on
`PATH`.

## Limitations and next steps

- Extracted invoices stop at `TRANSLATING`; translation, validation, human review, RAG indexing,
  reporting and a UI are not implemented (see `plan/`).
- Field extraction is rule-based and deterministic; no ML/LLM model is used yet.
- The upload API only writes to `data/incoming/`; it does not report processing status.
- Files that fail ingestion (for example over `MAX_FILE_SIZE_BYTES`) are recorded in
  `ingestion_failures` but stay in `data/incoming/`, so the monitor will retry them on later scans.
