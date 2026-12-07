# EvalPulse

An interview portfolio project for evaluating prompt changes: version prompts and datasets, run evaluations (deterministic mock by default, bounded Gemini runs optional), compare a candidate against a baseline with an explicit release policy, and get a cited RAG diagnosis of failures.

- `python/evalpulse/` — the FastAPI API and evaluation engine. Start with `engine.py` (run claims, evaluation, persistence), `api.py` (auth, run creation, comparisons), `tasks.py` (Celery dispatch and retries), `comparisons.py` (release thresholds).
- `services/api/`, `services/worker/` — process entry points and Dockerfiles. `apps/web/` — Next.js dashboard. `packages/api-client/` — typed client.
- `migrations/` — Alembic. `tests/unit/`, `tests/integration/` — pytest. `tests/e2e/` — Playwright against Docker Compose.
- PostgreSQL is the source of truth; Redis holds only replaceable queue, cache, cancellation and progress state.

Reference files are listed at the end. Open them only when the task needs them.

## 1. Commands

Verified on Windows, Python 3.12, Node 22. Run from the repo root; use the venv's Python (`.venv/Scripts/python.exe`).

- `python -m ruff check .` and `python -m ruff format --check .` — lint and format (CI runs both)
- `python -m mypy python/evalpulse` — strict typing
- `python -m pytest` — full suite on a temporary SQLite database (about 1 minute; 43 pass, 1 skipped). For one area: `python -m pytest tests/integration/test_retries.py`
- `npm run lint`, `npm run typecheck`, `npm run build`
- `npm test --workspace @evalpulse/api-client` — client tests
- `node --test scripts/audit-production.test.mjs` and `node scripts/audit-production.mjs` — production dependency audit policy (CI runs both)
- `docker compose up --build` — full stack: web on 3000, API on 8000 (`/docs`). Needs `.env` from `.env.example`.
- `npm run test:install --workspace @evalpulse/e2e` once, then `npm test --workspace @evalpulse/e2e` — Playwright against the running stack

Postgres integration, container builds and the e2e run are covered by CI (`.github/workflows/ci.yml`) when Docker isn't available locally.

## 2. Project conventions

- Database work goes through SQLAlchemy models plus an Alembic migration in `migrations/versions/`. Never change the schema without a migration.
- Results are persisted before progress is published. Keep that order: Redis state must always be rebuildable from PostgreSQL.
- Diagnostic agent tools are bound to the authenticated run. Never let a model-supplied ID choose which run or project is read.
- Mock inference is the default. Live Gemini runs need `LLM_ENABLED=true` and stay inside the model allow-list, token limits, run caps and daily quotas.
- Each change is one increment: acceptance criteria → implement → test → fix → verify → inspect the diff → commit. Behavioural bugs get a failing regression test first.
- Record bugs and hurdles in `docs/engineering-journal.md` while the evidence is fresh, and keep `docs/verification.md` limited to commands that actually ran.
- Commit messages are plain technical messages (`fix:`, `test:`, `docs:`), with the reason and verification in the body for substantial changes. Stage specific files.

## 3. Gotchas

- A `.venv` copied from another drive or machine breaks with "No Python at ..." (the old one pointed at a removed `C:\Python312`). Rebuild it: `py -3.12 -m venv --clear .venv`, then `.venv/Scripts/python.exe -m pip install -e ".[dev]"`.
- Pytest ignores `DATABASE_URL` and uses a temporary SQLite file. For PostgreSQL, set `TEST_DATABASE_URL` to a disposable database whose name ends in `_test`; the fixtures drop its tables. SQLite passing doesn't prove PostgreSQL locking or broker behaviour.
- In tests, import application modules inside fixtures, after the database URL is chosen. Top-level imports either bind the wrong engine or fail Ruff E402.
- On Windows, close SQLite connections explicitly (`contextlib.closing`); otherwise temporary-directory cleanup fails with `PermissionError`.
- If `npm` binaries are "not recognized", run `npm ci` to restore the Windows command shims.
- The web workspace test runs with `--passWithNoTests`; a pass there is not UI coverage.
- Docker builds failed with BuildKit I/O and read-only errors when C: had no free space. Check disk space first; don't prune images or volumes without asking.
- `AGENTS.md` still mentions the `shaoyu/rework` and `me` branches. They no longer exist; `main` is the working branch.

## 4. Guardrails

- Never read, print or commit `.env*` files (`.env.example` is fine). If a credential was ever tracked, report it as compromised; deleting it later is not a fix.
- Never point `TEST_DATABASE_URL` at an application database, and never reset `running` runs without proving their owner has stopped.
- `git push`, merges into `main`, history rewrites, deploy config (`render.yaml`, `infra/`, Dockerfiles, `.github/workflows/`) and live Gemini calls need the user's approval.
- Don't claim verification that didn't run. Keep local, synthetic and production evidence separate, and never invent usage, customer impact or performance numbers.
- Before finishing, remove unused code and imports, merge duplicate helpers, and delete commented-out code. No new dependencies without asking.
- Debugging-practice defects stay on their own branch and are never merged unresolved. Don't reveal a case's solution before the user has investigated it.

## Reference files

- `AGENTS.md` — the full development, debugging-branch and interview-prep workflow. Read before starting a feature, rework increment or debugging case.
- `docs/architecture.md` — process layout and data flow. Read before changing how the API, worker and database interact.
- `docs/ai-integration.md` — Gemini, RAG, agent tools, cost and abuse controls. Read before touching anything under live AI or diagnosis.
- `docs/operations.md` — local and process-level setup, failure recovery. Read when the stack won't start or a run is stuck.
- `docs/verification.md` — what has been verified and its limits. Read before claiming something is tested, and update it after real runs.
- `docs/engineering-journal.md` — every bug and hurdle with evidence. Read when a problem looks familiar; add an entry for new ones.
- `docs/debugging/README.md` — practice defect cases and how to reproduce them safely. Read only when working on a debugging case; solutions are in `docs/debugging/solutions/`.
- `docs/adr/` — why PostgreSQL is authoritative and why the provider is deterministic. Read before reversing either decision.
- `docs/render.md` — Render and Neon deployment. Read only for deploy work.
- `docs/interview-guide.md`, `docs/resume-evidence.md`, `docs/benchmarks/README.md` — interview material and measured results. Read only when asked to update them.
- `.github/workflows/ci.yml` — what CI runs. Read when something passes locally but fails in CI.
