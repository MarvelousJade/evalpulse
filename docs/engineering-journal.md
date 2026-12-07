# Engineering journal

## Evidence conventions

Record observations separately from hypotheses and hypothetical consequences. Local tests, synthetic demonstrations, and production observations are different kinds of evidence. Historical documentation is not a fresh verification result.

Implementation records below do not establish what the project owner personally investigated or learned. Personal investigation notes have a separate section for the owner to complete. Intentionally introduced defects must be explicitly identified and must not be attributed to the implementation branch.

## Patch Next.js 16.4.6 after a second round of advisories — 2026-12-07 UTC

### Problem and reproduction

CI run `47730657480` for a docs-only pull request (revision `886b381`) failed `web-check` at
`node scripts/audit-production.mjs`. The change touched no code, so the failure had to come from
advisory data. Python and PostgreSQL jobs passed; Compose and container jobs were skipped because
they depend on `web-check`.

Locally, the production audit on `main`'s lockfile exited 1 for `next`. The registry listed seven
moderate advisories covering versions up to 16.4.4: GHSA-mfr8-8qww-v76h, GHSA-vc7v-qv4w-wrv8,
GHSA-7qx7-33qx-rqx2, GHSA-f3mh-rxg3-f5g2, GHSA-pc58-hwjq-p385, GHSA-rhh4-g77r-r9qj and
GHSA-vvgp-ww4w-46vf (cache disclosure and poisoning with `use cache`, image-optimizer SVG bypass,
Edge runtime cookie exposure, response injection when forwarding fetched responses). This is an
audit finding, not demonstrated exploitability or evidence of compromise.

### Root cause, fix, and tradeoffs

Same pattern as the October entry below: the 16.4.3 pin was clean when chosen and became vulnerable
when new advisories were published. `npm view` showed 16.4.5, 16.4.6 and 16.5.0 as available.
Chose the 16.4.6 patch release, the newest in the pinned minor line, over the 16.5.0 minor release
to keep the change a patch update. Aligned both Next.js pins and `eslint-config-next` at 16.4.6 and
refreshed the lockfile with `npm install`. Kept the audit gate and its tests unchanged.

The full audit still reports 11 development package records (one critical `cross-spawn`, one high
`zod`, nine moderate in the typescript-eslint, Vitest and `minimatch` chains). They are outside the
production gate and this focused patch. Do not describe the full audit as clean.

### Verification

Windows, Node 22.23.3, npm 12.2.0: before the change, `node scripts/audit-production.mjs` failed on
`next`. After it, `npm ci`, six audit-policy tests, production audit (zero vulnerabilities),
workspace lint and typing, five client tests, and the Next.js 16.4.6 webpack build passed. No Python,
Docker, browser or live deployment checks were rerun; hosted CI success requires a fresh run.

### Lesson and provenance

A pinned framework needs repeated patching as advisories arrive; the audit gate caught this on an
unrelated docs PR, which is the gate working as intended. Provenance: newly published dependency
advisories against an existing pin, not an intentionally introduced defect or a production incident.

## Restore the production dependency audit after new Next.js advisories

### Problem and reproduction

GitHub CI run `40240837113` at merged revision `714f625` failed `web-check` at
`node scripts/audit-production.mjs`. Public job metadata confirms `npm ci` and all six audit-policy
tests passed, while lint, typing, client tests, and build were skipped. Python and PostgreSQL jobs
succeeded. Compose/container jobs were blocked by their dependency on `web-check`; the Kubernetes
job is also restricted to manual workflow dispatch.

Locally, `node scripts/audit-production.mjs` exited 1 for pinned Next.js 16.4.0. The live registry
report listed GHSA-2464-fhr4-w9xw (critical image optimization issue), GHSA-p3m5-59mp-jv5r (high
Server Actions denial of service), and GHSA-673q-mjm6-r5xr (critical typed-array cache issue).
This is an audit finding, not demonstrated exploitability or evidence of compromise.

### Investigation and root cause

`gh run list` could not authenticate, so used unauthenticated public GitHub Actions REST metadata
to identify the exact failing step, then reproduced that command locally. No private credentials
were read or needed. The audit test suite passed before remediation, narrowing the failure to the
installed package/advisory data rather than policy logic or the new Python benchmark.

Next.js 16.4.0 was pinned in both root and web manifests. New audit data classified that version as
vulnerable; earlier clean audit results were point-in-time observations, not lasting guarantees.
`npm view next@16.4.3 version engines --json` and the matching ESLint config query confirmed the
patch exists and supports the local Node version. No claim is made that the resume measurement
changes introduced these vulnerabilities.

### Fix, alternatives, and tradeoffs

Aligned both Next.js pins and `eslint-config-next` at 16.4.3, and refreshed the lockfile with
`npm install --ignore-scripts`. The refresh changed eight packages. Kept the production audit and
its tests unchanged. A patch update is smaller than a framework migration; an audit exception,
disabling the gate, or a forced automated major update would not be justified.

The full audit now reports three development package records (two moderate, one high):
`@vitest/mocker`, `vitest`, and `zod`. These are not production dependency findings and remain outside
this focused runtime patch. Do not describe the full dependency audit as clean. No exploit,
customer impact, or credential compromise was observed.

### Verification and evidence

Windows, Node 22.23.3, npm 12.2.0:

```shell
npm ci
node --test scripts/audit-production.test.mjs
node scripts/audit-production.mjs
npm run lint
npm run typecheck
npm test --workspace @evalpulse/api-client
npm run build
npm audit --json
```

Clean install passed; six audit-policy tests passed; production audit passed with zero
vulnerabilities; workspace lint and typing passed; five client tests passed; the optimized Next.js
16.4.3 webpack build and client build passed. The full audit exited 1 with the three development
records above. npm warned that ESLint 9.39.5 is unsupported and that local npm 12 blocked the
`unrs-resolver` postinstall under its allowScripts policy; lint and build nevertheless completed.
No runtime code or Python code changed; no Python, Docker, browser, or live deployment checks were
rerun. Hosted CI success still requires a fresh run of this commit.

### Lesson, provenance, and interview explanation

An unchanged lockfile can fail an audit when advisory data changes. Reproduce the failing job step,
patch the affected dependency without bypassing policy, and distinguish dependency findings from
confirmed exploitation. The existing audit-policy regression tests and real pre/post audit command
provide the relevant failure/pass evidence; no artificial application regression was added.

References: `.github/workflows/ci.yml`, `scripts/audit-production.mjs`,
`scripts/audit-production.test.mjs`, root/web package manifests, and `package-lock.json`.
Provenance: newly reported dependency vulnerabilities in an existing pin, not an intentionally
introduced defect or a production incident. Personal investigation notes remain separate.

Concise explanation: “CI's security gate rejected the installed framework after new advisories.
Job metadata and a local reproduction isolated the failure. A compatible patch and matching lint
config restored the production audit without weakening it; local web checks passed, with separate
development advisories still disclosed.”

## Resume measurement increment — 2026-10-25 UTC

### Purpose, acceptance, and scope

The request was to collect defensible quantifiable results and document resume claims. EvalPulse
helps developers compare prompt versions using stable datasets and release criteria. This increment
measures existing behavior rather than changing the runtime or manufacturing a performance gain.
Acceptance assertions require six distinct 50-case runs (one warm-up plus five measured trials),
complete passing results, and a recovery experiment preserving 25 result and score identities with
51 provider calls for 50 final results. There is deliberately no speed threshold.

Git status was clean at `af69de0` on `main`. Inspected README, architecture/workflow guidance,
verification history, recent Git history, engine, configuration, fixtures, and workflow/retry tests.
No `shaoyu/rework` branch existed locally, so created it from the current baseline. Existing debugging
checkpoint/fix history was already integrated; no additional intentionally broken implementations
were needed for this measurement-only scope.

### Engineering hurdle: restoring an executable verification environment

**Observed problem/reproduction:** `.venv/Scripts/python.exe --version` failed because its recorded
base executable `C:\\Python312\\python.exe` no longer existed. `python --version` reached only a Windows
Store alias; `py` and Docker were unavailable on PATH. Searching installed-program locations found
no usable Python. This is a local environment failure, not an application defect.

**Attempts/evidence:** downloaded uv into ignored `.pi/tools`. PowerShell `Expand-Archive` failed to
load its module; Git Bash `unzip` successfully extracted the archive. `uv python install 3.12`
installed Python 3.12.15. Created `.pi/measure-venv` and installed `.[dev]` without touching the
existing `.venv`. The package installer fell back from hardlinks to copying across filesystems;
installation completed successfully.

**Typing hurdle:** passing script paths and tests importing `scripts.measure_resume` to mypy first
produced duplicate module identities (`measure_resume` versus `scripts.measure_resume`). Adding
`--explicit-package-bases` while retaining the application directory target produced
`python.evalpulse.database` versus `evalpulse.database`. Selecting modules consistently and setting
`MYPYPATH=python` resolved both without adding empty package files or changing runtime imports.

**Decision/tradeoffs:** use an isolated disposable environment rather than repairing the user's old
one. Dependencies were resolved from existing ranges, not the historical environment; the report
records key versions, but not a full transitive lock or RAM/background load. This is repeatable
procedure evidence, not a bit-for-bit hardware benchmark. No application defect or credential
compromise was observed during this increment.

### Measurement design and evidence

- `scripts/measure_resume.py` clears destructive PostgreSQL opt-in and live-model settings, invokes
  the opt-in benchmark with existing disposable database fixtures, and publishes JSON only on success.
- The report records base revision, dirty status, source hashes, environment, raw trial durations,
  provider-call counts, and pytest output. Existing evidence cannot be overwritten.
- Extended the existing mock-run helper with an optional idempotency key. Otherwise repeated trials
  could accidentally reuse the same completed run. The benchmark explicitly checks distinct run IDs;
  this was prevented during design, not encountered as a misleading measured result.
- Timing covers only direct `execute_run`, including persistence and aggregation, not HTTP setup.
  One excluded warm-up and five short runs establish an absolute baseline.
- The temporary exception is an intentional test stimulus in a mock provider, not an intentionally
  introduced application defect. Existing correct recovery behavior is being verified, not repaired.

**Observed result:** 50 mock cases in median 0.661336 seconds, range 0.638399–0.723325 seconds.
Derived median rate: 4,536 cases/minute, not an observed sustained one-minute load test. Recovery
preserved 25 result IDs and 25 score IDs, completed 50 passing results, and made 51 provider calls;
completed checkpoint cases each had exactly one call. No before/after performance, real-model
quality, dollar savings, or customer impact was measured.

### Verification

Using `.pi/measure-venv/Scripts/python.exe` as `python`:

```shell
python scripts/measure_resume.py --output docs/benchmarks/local-mock-evidence.json
python -m pytest tests/unit/test_resume_measurement.py -v
python -m pytest --cov=evalpulse --cov-report=term-missing
python -m ruff check python tests scripts
python -m ruff format --check python tests scripts
MYPYPATH=python python -m mypy --explicit-package-bases -p evalpulse -m scripts.measure_resume -m tests.helpers -m tests.benchmarks.test_resume_evidence -m tests.unit.test_resume_measurement
```

Benchmark: one passed in 9.53 seconds. Three runner-safeguard tests passed. Final ordinary suite:
43 passed, one opt-in benchmark skipped, 82% statement coverage across 1,401 application statements,
48.30 seconds. One known Starlette/httpx deprecation warning remains. Strict typing passed across
19 source files; lint and formatting passed. The benchmark artifact predates the three new runner
unit tests; its source manifest accurately records the files present when it ran. Measured engine,
helper, runner, and benchmark hashes match the final implementation.

No frontend code changed and no frontend checks were rerun. Docker, PostgreSQL, browser execution,
worker termination, concurrent delivery, sustained load, and live models were not verified here.

### Lesson, references, and interview explanation

Use absolute measurements when there is no fair baseline. Validate record identity and provider
calls, not just successful terminal status. Explicitly separate short local orchestration timings
from sustained throughput and production reliability. Future work should measure a live worker and
PostgreSQL before making claims about the deployed asynchronous system.

References: `docs/resume-evidence.md`, `docs/benchmarks/README.md`,
`docs/benchmarks/local-mock-evidence.json`, `docs/benchmarks/python-checks.txt`,
`scripts/measure_resume.py`, `tests/benchmarks/test_resume_evidence.py`,
`tests/unit/test_resume_measurement.py`, `tests/helpers.py`. Provenance: measurement tooling and local
environment hurdles in this increment; no runtime fix. Personal investigation notes remain separate.

Concise explanation: “I defined claims and acceptance checks first, timed fixed mock workloads,
then injected a temporary error to verify that completed database records were reused. The results
support local performance and checkpoint-preservation claims, not production scale or crash recovery.”
Adapt first-person wording only to personal work actually completed.

### Authorized integration into main

After explicit merge authorization, merged `shaoyu/rework` (`6f0a89b`) into `main` with
`--no-ff --no-commit` and no conflicts. Before committing, reran Ruff lint, formatting (36 files),
strict mypy (19 source files), and the full SQLite suite: 43 passed, one opt-in benchmark skipped,
82% statement coverage, 45.66 seconds. The benchmark also passed separately in 8.03 seconds;
its additional local report is intentionally retained only in ignored
`.pi/merge-resume-evidence.json`, leaving the documented original measurements unchanged.
The known deprecation warning remains. Inspected the staged diff and whitespace checks before
creating the merge commit. No push, frontend checks, or live-stack verification was performed.

## Rework kickoff

### Problem and constraints

The project already implements prompt versioning, evaluation, comparison, and optional diagnosis. The rework objective is to make its core workflow easier to understand and defend in an interview without replacing useful behavior merely for novelty.

A pre-existing uncommitted change in `apps/web/tsconfig.json` must be preserved and excluded from task commits. No `shaoyu/rework` branch existed at kickoff; it was created from `bda615b`. The repository's main branch is `master`; integration there requires authorization.

### Investigation and evidence

Inspected repository instructions, Git status and recent history, README, architecture and verification documents, architecture decisions, package scripts, CI configuration, the HTTP smoke script, browser workflow test, and the dashboard's orchestration code. Core backend and test review identified configuration isolation, retry-state, concurrent idempotency, and comparison-compatibility concerns; only test isolation has been reproduced and fixed in this increment.

Observed that the primary demonstration already uses deterministic mock responses and exact-match evaluation. Live Gemini integration is optional. CI separates Python checks, web checks, PostgreSQL integration, Compose browser tests, and optional Kubernetes smoke coverage.

Historical verification documents describe earlier runs. Their counts and results will not be presented as current results without rerunning the corresponding checks.

### Decision and alternatives

Begin with baseline verification and a bounded plan, not an architecture rewrite. Preserve the existing background-worker design until evidence justifies changes. A synchronous API would reduce process count but would change the existing execution and progress model; that cost is not currently justified.

### Verification

The initial Python baseline used Python 3.12.10 under Windows `cmd.exe`. Ruff lint passed, Ruff reported 30 files already formatted, and strict mypy passed across 15 source files. The process was stopped after static review found unsafe database selection in the test harness. No completed pytest result is available; this attempt does not establish a passing test baseline. Full-stack smoke and browser verification also remain outstanding.

The first web baseline ran under Windows `cmd.exe` with Node 24.19.0 and npm 11.17.0:

```shell
npm run lint
npm run typecheck
npm test --workspace @evalpulse/api-client
npm run build
```

Lint failed because Windows could not resolve the local `eslint` and `tsc` executables. The chained type checks, tests, and build did not run. This is an observed environment blocker, not evidence of an application defect. The initial hypothesis was that the existing dependency installation lacked usable Windows command shims; reinstalling from the lockfile subsequently restored the executables.

Recovery: `npm ci` using the existing lockfile restored usable local executables. The rerun passed workspace lint and type checks, all 5 API-client tests, and the optimized Next.js 16.3.1 production build. The API-client build/type check also passed. No browser test ran in this command.

The installation reported 13 vulnerabilities (1 moderate, 9 high, 3 critical) and a deprecated ESLint version. These are actual package-audit findings, not demonstrated application exploitation. Both audit checks completed and failed. `node scripts/audit-production.mjs` rejected `next`, `sharp`, and `source-map-js`. The full `npm audit --json` confirmed 13 vulnerable package records. Production findings include Next.js ranges below 16.3.6, Sharp below 0.35.5, and source-map-js below 1.2.2. Development findings include Vitest/mocker and Tinypool plus lint-tool transitive dependencies. Audit suggestions include Next.js 16.4.0 and a major Vitest upgrade; suggestions still require compatibility review and verification. No exploitation, exposure of a specific deployment, or compromise is established by these reports. Remediation belongs in a separate focused dependency increment; do not widen the audit allowlist or use `npm audit fix --force` as an unexplained remediation.

### Local stack verification blocker

Docker 29.6.1 and Docker Compose v5.3.0 are installed. `docker info --format "{{.ServerVersion}}"` failed because the `dockerDesktopLinuxEngine` named pipe was absent. This establishes that the selected Docker daemon is unavailable, not that application containers are broken. No containers were started. The subsequent chained Compose validation did not run. Standalone `docker compose --env-file .env.example -p evalpulse-rework config --quiet` then passed. This validates configuration rendering only, not image builds or running services.

Plan: use a separate `evalpulse-rework` Compose project with documented placeholder configuration for a synthetic demonstration once the local daemon is available. Do not reuse application database credentials or delete existing volumes. Full-stack PostgreSQL/Redis, HTTP smoke, and browser results remain unverified.

### Tradeoffs and remaining risks

Keeping the existing stack preserves functionality but requires understanding queue delivery, durable state, and browser progress handling. In-process SQLite tests cannot establish PostgreSQL locking behavior or Redis/Celery delivery reliability. Optional external model calls cannot be used as deterministic correctness evidence.

### Lesson and interview explanation

The first engineering decision is to establish what already works and what evidence supports it before simplifying. The goal is one understandable release-decision workflow, not more technologies.

### References and provenance

- `docs/rework-plan.md`
- `docs/architecture.md`
- `docs/adr/0001-postgres-authority.md`
- `docs/adr/0002-deterministic-provider.md`
- `.github/workflows/ci.yml`
- `scripts/smoke.py`
- `tests/e2e/workflow.spec.ts`

This entry records a planning hurdle, not a discovered software defect or an intentional defect.

## Defect: test setup selected inherited application storage

### Problem

Expected: verification must not modify application data. Actual: the test harness retained an inherited `DATABASE_URL`, then dropped and recreated all mapped tables.

### Reproduction

The regression test creates a disposable SQLite database containing a `projects` table with a sentinel column and row. A subprocess inherits its URL, imports the test harness, and invokes its destructive setup. Before the fix, querying the sentinel failed with `sqlite3.OperationalError: no such column: marker`: setup had replaced the table with the application schema. No real application database was used for this reproduction.

Command (Windows, repository virtual environment):

```shell
.venv\Scripts\python.exe -c "import runpy,tempfile; from pathlib import Path; suite=runpy.run_path('tests/unit/test_database_isolation.py'); directory=tempfile.TemporaryDirectory(); suite['test_inherited_application_database_is_not_modified'](Path(directory.name))"
```

### Investigation and root cause

Static review identified `os.environ.setdefault("DATABASE_URL", ...)` before application imports and `Base.metadata.drop_all(engine)` in the autouse fixture. `setdefault` preserves inherited configuration. Application imports construct the SQLAlchemy engine once, so changing configuration afterward would be too late. The disposable reproduction confirmed the path rather than relying on the static hypothesis alone.

### Fix

Select a fresh temporary SQLite database before application imports. Ignore the application's inherited database URL. An explicit `TEST_DATABASE_URL` permits PostgreSQL integration against a disposable database with a name ending in `_test`; invalid target types and names are rejected before application imports. Dispose pooled connections before cleaning temporary storage at session end.

CI explicitly opts into its existing dedicated PostgreSQL database. Migration configuration stays separate, preserving the PostgreSQL integration path rather than silently converting it to SQLite.

### Tradeoffs

A separate opt-in variable adds setup work but makes destructive intent explicit. The `_test` suffix is only a guardrail, not proof of safe ownership. The operator must provision disposable storage. Temporary SQLite keeps ordinary verification free of database services but cannot prove PostgreSQL concurrency behavior.

### Verification

The pre-fix disposable reproduction failed as expected and demonstrated replacement of the sentinel table. The first post-fix run passed formatting but stopped at Ruff E402: module-level application imports followed configuration statements. Moved application imports into fixtures to preserve safe initialization order without suppressing lint. Also corrected the yielding client fixture's return annotation. These were fixed within the uncommitted increment; later checks in that attempt did not run. Fresh checks passed under Windows with Python 3.12.10: Ruff lint, Ruff format check (31 files), strict mypy across 15 application source files, and `pytest --cov=evalpulse --cov-report=term-missing` (21 tests, 80% statement coverage across 1,386 statements, 155.38 seconds). The sentinel-preservation regression and three invalid-target cases passed. One Starlette/httpx deprecation warning was reported; it did not fail tests. Strict mypy also passed for the two changed test files, and the staged diff passed whitespace checks. No PostgreSQL integration result is claimed yet.

### Lesson and interview explanation

Configuration precedence is a safety boundary when tests perform destructive setup. Reproduce the dangerous path with disposable sentinel data, override configuration before engine construction, and preserve explicit integration coverage rather than hiding the hazard with a change in test backend.

### References and provenance

- `tests/conftest.py`
- `tests/unit/test_database_isolation.py`
- `.github/workflows/ci.yml`
- `docs/verification.md`

This was an existing implementation defect found during rework, not an intentionally introduced defect. The reproduction confirms risk on disposable SQLite storage; it does not establish that real application data was lost.

## Minor mistake: SQLite regression-test handles stayed open

The first disposable reproduction also reported Windows `PermissionError` during temporary-directory cleanup. Investigation showed that Python's SQLite connection context manager handles commit/rollback but does not close the connection. The regression test now wraps connections with `contextlib.closing` so handles close explicitly. This is a mistake in the uncommitted test increment, not an application incident. Explicit closure has no meaningful design tradeoff. The corrected regression passed in the full 21-test run without the earlier temporary-directory cleanup error.

## Dependency remediation: audited runtime and development packages

### Problem and reproduction

The restored lockfile installation passed functional checks but failed the repository's production dependency audit. Reproduce with `node scripts/audit-production.mjs` and `npm audit --json`. The production report rejected Next.js, Sharp, and source-map-js; the complete report contained 13 vulnerable package records. This is dependency-advisory evidence, not proof of exploitation or a deployed incident.

### Investigation and evidence

Inspected the exact advisory ranges, npm's suggested fixes, and package registry metadata:

```shell
npm view next@16.4.0 engines dependencies --json
npm view sharp@0.35.5 engines --json
npm view vitest@4.1.11 engines dependencies --json
npm view eslint-config-next@16.4.0 dependencies --json
npm view source-map-js@1.2.2 version --json
```

Next.js and Sharp require Node >=20.9.0; Vitest 4.1.11 supports Node 22 and 24, matching the project range. Vitest 4.1.11 depends on the patched mocker version and no longer lists Tinypool. This metadata supports trying the upgrade but does not prove application compatibility. The current production audit also contained an obsolete Next/PostCSS exception tied to an older Next release. Lockfile review showed Vitest selected Vite 8.3.3, whose Node requirement is >=22.12.0 within the supported project major versions. Tightened the root Node minimum from 22 to 22.12 to avoid advertising unsupported earlier Node 22 releases. Verification ran on Node 24.19.0; Node 22 compatibility is based on engine metadata and remains CI's execution path.

### Decision and fix in progress

Align Next.js and eslint-config-next at 16.4.0, update the explicit Sharp pin to 0.35.5, and upgrade both Vitest consumers to ^4.1.11. Refresh the lockfile without automatic force-fixes. Remove the obsolete advisory exception rather than widening it; fail the audit when npm reports an audit error or cannot complete normally.

Acceptance criteria: production audit passes with no exceptions; web lint, type checks, client tests, and production build pass; installation and lockfile agree; remaining full-audit findings are identified rather than hidden. Review the Vitest major upgrade for actual test compatibility.

### Tradeoffs and alternatives

A smaller patch-only update is preferred when it eliminates the reported vulnerabilities. Registry evidence supports Next 16.4.0 and Vitest 4.1.11; the latter changes a major version, so test verification is essential. Keeping vulnerable versions merely to avoid tooling changes leaves the audit failure unresolved. A forced automated update could introduce unrelated major upgrades and is not justified. Overrides must not substitute incompatible transitive versions without evidence.

### Verification

`npm install --ignore-scripts` refreshed the lockfile: 9 packages added, 16 removed, and 25 changed. The production audit passed with no vulnerabilities and no advisory exceptions. Workspace lint and typing, all 5 client tests under Vitest 4.1.11, script syntax validation, and the Next.js 16.4.0 production build passed. The web unit-test command exited successfully with no test files; it is not evidence of UI test coverage.

Six audit-policy tests passed: clean report, vulnerable dependency, registry error, failed command, terminated command, and invalid JSON. CI now runs those tests before the real audit.

Installation still reported 7 high-severity development dependency findings. The full report identified @next/eslint-plugin-next, eslint-config-next, fast-glob, micromatch, braces, brace-expansion, and js-yaml. Registry inspection showed `braces` latest is 3.0.3, still in the affected range. npm suggested downgrading eslint-config-next to 14.2.35 for that chain; this would misalign it with Next 16 and is not accepted. A range-respecting `npm update brace-expansion js-yaml --ignore-scripts` changed three transitive packages and eliminated those two package findings. Clean `npm ci --ignore-scripts` then passed, followed by all 6 audit-policy tests, the production audit, workspace lint and typing, all 5 client tests, and the Next.js 16.4.0 build. The final `npm audit --json` exited 1 with 5 high-severity package records in the unpatched braces chain: braces, micromatch, fast-glob, @next/eslint-plugin-next, and eslint-config-next. These are five package records propagated from the same underlying advisory, not five independent demonstrated exploits. The complete audit is not passing. No audit exceptions or unsupported major overrides were added. Docker runtime verification remains blocked by the unavailable daemon.

### Lesson, references, and provenance

Functional correctness and dependency security are separate checks. A successful build does not establish a clean audit, and an audit finding does not establish exploitation. Evidence must include exact package versions, affected ranges, compatibility constraints, and actual post-update results.

- Previous test-isolation increment: `902813e`.
- `package.json`, `apps/web/package.json`, `packages/api-client/package.json`, and `package-lock.json`.
- `scripts/audit-production.mjs`.

These findings arose from existing dependencies during baseline verification, not from intentionally introduced defects. Personal investigation claims remain reserved for completed notes.

## Minor mistake: documentation validation command syntax

The first interview-guide structure check did not execute because its Python command used `%%` instead of a valid parity expression. The traceback showed a `SyntaxError` before any checks ran. Replaced the expression with a bitwise parity check and reran it; unique headings, balanced code fences, and existing local link targets passed. The guide-only whitespace check also passed. This is an uncommitted verification-command mistake, not a project defect. There is no meaningful design tradeoff; keep shell quoting separate from embedded-language syntax and never report a failed command as verification.

## Portfolio documentation: one workflow and bounded evidence

### Hurdle and decision

The existing documentation explains technologies but does not provide one short reading path tying purpose, implementation, failure investigation, and verified evidence together. Prepared `docs/interview-guide.md` with introductions, an architecture map, component contracts and failure cases, an ordered reading path, three factual engineering stories, demonstration steps, questions, and a one-page summary.

Use the guide for quick preparation and the journal for detailed evidence. Personal investigation claims remain separate; no personal motivation or experience was invented. The README now links both documents and replaces an unsupported blanket retry-safety claim with the distinction between result checkpointing and demonstrated recovery behavior.

### Tradeoffs and verification

A short guide cannot carry every hypothesis and command, so it links the journal and verification notes. Historical functional results, fresh rework results, blocked runtime checks, and unresolved dependency advisories remain distinct. Combined README/guide/plan checks passed for unique headings, balanced code fences, existing local-link targets, and scoped whitespace. The README and plan diffs were reviewed. No Markdown-specific formatter or linter is configured in the repository; these were structural and manual documentation checks, not application test reruns. No new application behavior is included in this documentation increment.

### References and provenance

- Safe test-storage fix: `902813e`.
- Dependency remediation: `801d4d2`.
- `README.md`, `docs/interview-guide.md`, `docs/rework-plan.md`, and `docs/verification.md`.

This is a documentation and explanation hurdle, not a production incident. Debugging investigations remain deferred until the working baseline is accepted.

## Investigation: incompatible runs could produce a misleading release decision

### Problem and acceptance criteria

A regression gate is meaningful only when baseline and candidate use the same workload and scoring definitions. Static inspection found that the comparison endpoint checks project membership and completed status but does not compare dataset version IDs or evaluator snapshots.

Expected: reject incompatible comparisons with HTTP 422 and persist no decision. Preserve comparisons across different prompt versions when dataset and evaluator definitions match.

### Reproduction

`tests/integration/test_comparisons.py` creates real immutable versions and runs through the API, executes the deterministic engine directly, then requests comparisons. Cases cover different dataset versions, different evaluator types, different regex options, and a compatible control. The differing workloads or scoring rules are chosen so each candidate scores 1.0 despite a lowercase prompt change; the compatible control scores 0.0.

```shell
.venv\Scripts\python.exe -m pytest tests/integration/test_comparisons.py -q
```

All three incompatible cases failed their rejection assertion: the API returned HTTP 201 and persisted comparison decisions instead of HTTP 422. Pass-rate checks passed at 1.0 for these incompatible workloads or scoring rules. Some final decisions were false because measured mock latency exceeded the default threshold; no claim is made that every reproduced comparison falsely approved a release. The defect is creating a decision for incomparable runs in the first place.

This is an in-process API/engine reproduction, not a live-broker experiment or production incident. Shared HTTP setup was moved to `tests/helpers.py` so the existing workflow and new regressions do not duplicate helpers.

### Root cause and fix

The endpoint treated project membership and completion as sufficient comparability. Aggregate rates do not encode which cases or scoring definitions produced them. Added dataset-version and evaluator-snapshot equality checks before aggregate comparison and persistence. Different prompt versions remain valid candidates.

### Tradeoffs and alternatives

Exact equality is small, explicit, and preserves immutable provenance. It intentionally rejects equivalent dataset copies and reordered scoring definitions. Digest-based or semantic equivalence could permit more comparisons, but requires rules for case identity, order, tags, options, and scoring semantics; that complexity is not justified for this increment. No schema or provider behavior changes are needed.

### Verification, lesson, and interview explanation

Fresh checks passed on Windows/Python 3.12.10: Ruff lint, Ruff format check (34 files), strict mypy across 18 application and changed-test source files, and the full pytest coverage run (25 tests, 81% coverage across 1,390 statements, 121.90 seconds). All three incompatible cases now reject with HTTP 422 and persist no comparison; the compatible control and existing workflow pass. One Starlette/httpx deprecation warning remains. The lesson is that a metric comparison needs an experimental contract: hold workload and scoring fixed before interpreting differences. First reproduce acceptance of incompatible inputs, then reject them at the decision boundary and prove that rejection leaves no persisted decision.

### References and provenance

- `python/evalpulse/api.py`: `create_comparison`.
- `tests/integration/test_comparisons.py` and `tests/integration/test_workflow.py`.
- `tests/helpers.py` and `docs/architecture.md`.

This defect existed before the continuation and was reproduced during ordinary rework. It was not intentionally introduced as an isolated fault. No production impact or personal investigation experience is inferred.

### Minor implementation mistake

An exact-text edit initially matched both `prompt` and `candidate_prompt` assignments and was rejected without changing the file. Used indentation-specific matches and reapplied successfully. No behavioral bug resulted; no meaningful tradeoff exists.

### Continuation runtime check

A fresh `docker info --format "{{.ServerVersion}}"` attempt timed out after 45 seconds with no server version. Unlike the earlier missing-pipe error, this provides no specific daemon error; readiness is unproven. A read-only process check showed Docker Desktop and `com.docker.backend` processes present and responding. That does not establish engine/API readiness or a specific root cause. The combined output did not establish a service status. No restart, container mutation, or volume deletion was performed. Do not rerun readiness commands merely to wait or treat the timeout as a passing check.

### Branch boundary

The user renamed local `master` to `me`. Work continues on `shaoyu/rework`; remote branches are unchanged, and integration into `me` still requires authorization. Historical kickoff references to `master` describe the branch name at that time.

## Investigation: caught temporary provider errors strand running runs

### Expected behavior and reproduction

An ordinary temporary provider error should permit the configured retry to continue, without re-evaluating committed cases. Static inspection found that execution commits `running`, then only rolls back the current transaction on a temporary error. Celery retries subsequently attempt a queued-only claim, so rollback alone cannot release the previously committed claim.

Created deterministic tests with a provider that fails once before the first result or after one checkpoint. The first attempt is expected to raise the temporary error and release the run to queued; the next attempt should complete while retaining existing result/score IDs and the original start time. The pre-fix reproduction completed: both cases failed because the run remained `running` instead of `queued`. This confirms that rollback did not undo the previously committed claim:

```shell
.venv\Scripts\python.exe -m pytest tests/integration/test_retries.py -k temporary_errors_release -q
```

Additional acceptance tests cover the bound Celery task's three-retry budget using eager request contexts (no broker), a second-session delivery during an active provider call, cancellation between attempts, terminal redelivery, and a stranded running-row boundary. These are synthetic in-process checks, not a live-worker or PostgreSQL concurrency proof.

### Root cause, correction, and tradeoffs

Rollback only affects the current uncommitted transaction; the run's `running` claim was already committed. Retry scheduling and execution ownership were therefore inconsistent.

The temporary-error handler now releases only the run whose current execution caught the error and remains running, commits a retry event, then rethrows for existing Celery backoff. The bound task passes retry eligibility into execution. On exhaustion, execution persists terminal failure before releasing ownership; releasing first would allow another claimant before failure is recorded. Queued-only claims, committed case checkpoints, and cancellation intent are preserved. The claim update uses `coalesce` so an existing start time is retained rather than reset at each attempt.

The ownership assumption is explicit: only the successful queued-only claimant executes the run, and no external code forcibly resets its running state. After the retry-release commit, the old invocation performs no further run/result/event writes.

This no-schema-change correction intentionally does not recover killed owners or close the database-release/broker-scheduling gap. General recovery would require explicit ownership/leases with fencing or an equivalent proven mechanism. A duplicate delivery after a legitimate release may claim queued work first; the atomic queued-only claim still selects one owner. The retry budget belongs to a Celery task chain, not a durable global per-run attempt counter across independent deliveries. Provider calls interrupted before checkpointing may repeat; no stronger cost or exactly-once guarantee is claimed.

### Lesson and interview explanation

Retries combine delivery scheduling with durable execution ownership. Rolling back the current case does not undo an earlier committed claim. Reproduce a transient failure before and after a checkpoint, release only the caught-error owner's claim, preserve completed work, and terminate exhausted attempts before allowing another owner. Explain the explicit limits: no generic reclamation, no exactly-once external calls, and no durable global attempt cap.

### Runtime blocker investigation

`docker context show` selected `desktop-linux`. `wsl --list --verbose` showed the `docker-desktop` distribution stopped, while the normal development distribution was running. This explains why Docker Desktop GUI processes being present did not prove a usable Linux backend. `docker desktop start` exited successfully but only reported “Docker Desktop is already running.” It did not establish a recovered engine, so no new readiness pass is claimed and the command is not repeated merely to wait. Starting the engine in the Desktop UI or an explicitly authorized restart is needed next. No restart/reset, container deletion, or volume removal was performed. Engine readiness still requires a real API response.

### References and provenance

- `python/evalpulse/engine.py`, `python/evalpulse/tasks.py`.
- `tests/integration/test_retries.py`.
- Previous comparison fix: `f6c6e99`.

The two pre-fix reproductions failed at the expected state assertion. Post-fix verification passed on Windows/Python 3.12.10: Ruff lint, Ruff format check (35 files), strict mypy across 16 application/changed-test source files, all 9 focused retry tests, and the full suite (34 tests, 82% statement coverage across 1,401 statements, 191.06 seconds). Checkpoints and score IDs, original start time, cancellation intent, the task-chain retry budget, duplicate active delivery, and terminal/unreleased states passed their assertions. One Starlette/httpx deprecation warning remains. No live-broker, worker-kill, or PostgreSQL concurrency check ran. This is existing behavior reproduced during ordinary development, not an intentionally introduced defect or a production incident.

## Authorized Docker restart and full-stack verification

### Runtime recovery

The user explicitly authorized a Docker Desktop restart. `docker desktop restart` completed, then `docker info --format "Server={{.ServerVersion}} OSType={{.OSType}}"` returned `Server=29.6.1 OSType=linux`. This resolves the engine-readiness blocker; it does not itself verify application containers.

No containers or volumes were deleted. Full-stack verification uses a separate `evalpulse-rework` Compose project, web/API ports 13000/18000, the documented placeholder environment, an explicit local migration URL, and disabled live inference. Real `.env` contents are not used for this stack.

### Build-context hurdle

Before building, inspection found that `.dockerignore` excluded source-control and dependency directories but not environment files or local task/cloud metadata. Targeted Dockerfile COPY instructions reduce image exposure, but do not justify sending private files to the builder.

Added recursive `.env*` exclusions while retaining documented `.env.example` files, plus `.pi` and `.neon` exclusions. This is preventive hardening; no credential exposure, tracking, or compromise is established by the finding.

### Verification and tradeoffs

The isolated application build/start failed. Python package installation reported `OSError: [Errno 5] Input/output error`, and both Python and web build steps failed writing `/var/lib/docker/buildkit/containerd-overlayfs/metadata_v2.db` with `read-only file system`. The engine's successful version response did not establish writable build storage. Full-stack application startup and browser checks were not verified; further builds are paused rather than forcing writes or resetting storage. The BuildKit bind-mounted context probe executed all exclusion assertions successfully: real environment files and local metadata were absent while the example environment was present. The probe did not copy the context into an image layer. Image export then failed with `commit failed: input/output error`, so the overall probe build failed and no completed image artifact is claimed. Read-only capacity inspection reported C: free space = 0 bytes and G: free space = 101,397,356,544 bytes. `docker system df` also failed while reading snapshot storage with an input/output error. Disk exhaustion is a likely contributor, not proof that Docker's filesystem is otherwise healthy. Free host space before another build; any reset, destructive cleanup, or data relocation needs separate authorization and backups. No pruning, volume deletion, or Docker reset is authorized or performed. Recursive exclusion is deliberately conservative; runtime configuration belongs in environment injection rather than baked-in files. No meaningful functionality tradeoff is intended.

### References and provenance

- `.dockerignore`, `compose.yaml`, and the three application Dockerfiles.
- Probe artifact: `.pi/verification/Dockerfile.context-probe` (uncommitted local verification support).

The Docker startup hurdle was an observed local environment issue, not an application or production incident. Full-stack and debugging results will be recorded only after they run.

## Continuation: partial space recovery and run-submission race

### Docker storage readiness

A fresh host-capacity check reported C: free space = 2,516,295,680 bytes and G: free space = 104,680,407,040 bytes. The chained Docker engine query timed out after 60 seconds, so Docker storage usage did not run. Some host space was freed, but usable Docker storage is not established. A single Desktop restart/readiness sequence under the existing restart authorization timed out after 240 seconds without a new engine version or storage report. The sequence is not repeated blindly, and no recovered runtime is claimed. C: remains tight for builds; free more host space or use Docker Desktop's supported disk-image relocation workflow with backups and explicit authorization. No pruning, reset, volume deletion, or relocation was performed.

### Run-submission problem and hypothesis

Static inspection found that `create_run` flushes the new uniquely keyed run before entering its `IntegrityError` handler. A competing request can commit after the initial lookup returns no existing run; the losing insert would then fail at flush outside recovery rather than returning the committed winner.

### Reproduction and acceptance criteria

`tests/integration/test_idempotency.py` injects a separate-session committed run, dispatch intent, and queued event immediately before the original flush. It then expects the API to return the winner and leave exactly one of each record. A second synthetic case raises an unrelated integrity failure and expects it to propagate without partial persistence.

```cmd
.venv\Scripts\python.exe -m pytest tests/integration/test_idempotency.py -q
```

The competing-commit case failed with an unhandled `IntegrityError` at `api.py`'s explicit `db.flush()`: SQLite's unique constraint on `(created_by_id, idempotency_key)` rejected the losing insertion before the recovery handler was entered. The unrelated-failure control passed. The injection controls a realistic interleaving but is not a live concurrent HTTP/load experiment. The unrelated error is a labelled synthetic test condition, not an observed incident.

### Tradeoffs and provenance

Moved insertion, explicit flush, dispatch/event creation, and commit inside the same recovery boundary while retaining database uniqueness and rollback. The failure handler can now look up the committed winner after a flush collision; it still re-raises if no matching run exists. No locks, schema changes, or new dependencies were added. Fresh checks passed on Windows/Python 3.12.10: Ruff lint, Ruff format check (36 files), strict mypy across 16 application/changed-test source files, both focused idempotency cases, and all 36 Python tests (82% coverage across 1,401 statements, 183.71 seconds). Recovery returned the committed winner and left one run/dispatch/event; the unrelated-error control propagated without partial records. The existing sequential workflow passed. One Starlette/httpx warning remains. Live PostgreSQL contention and broker behavior were not tested. A pre-insert lookup alone cannot guarantee uniqueness under contention; the database constraint is the authority. This is an existing implementation defect reproduced during rework, not an intentionally introduced isolated defect or production incident.

### Lesson, interview explanation, and references

A SQLAlchemy flush can execute constraint-checked SQL before commit. Recovery must cover the point where the error can actually occur, not merely the final commit. Reproduce the interleaving deterministically, move all related writes inside the rollback/recovery boundary, and verify both successful deduplication and propagation of unrelated failures.

- `python/evalpulse/api.py`: `create_run`.
- `tests/integration/test_idempotency.py`.
- Existing sequential coverage: `tests/integration/test_workflow.py`.

## Full-stack baseline: runtime recovered

### Environment and acceptance checklist

After host storage recovery, Docker readiness and storage inspection passed: Linux engine 29.8.2; C: free space = 6,181,007,360 bytes; G: free space = 104,745,066,496 bytes. The isolated `evalpulse-rework` stack then built and started successfully, including migrations and API/PostgreSQL/Redis readiness. Build parallelism was limited; no pruning, reset, volume deletion, or relocation was performed.

Acceptance checks:

- [x] Live HTTP mock evaluation through PostgreSQL, Redis, and the worker.
- [x] Existing Playwright reviewer workflow against the isolated dashboard.
- [x] Full Python suite on a separate `evalpulse_rework_test` PostgreSQL database.
- [x] Complete build-context exclusion probe, including image export.

All four runtime acceptance checks passed. Fresh repository checks also passed: Ruff lint/formatting (36 files), strict mypy (16 application/changed-test files), workspace lint/typing, all five client tests, all six audit-policy tests, and the production dependency audit with no vulnerabilities. The working baseline meets its acceptance criteria. No application changes were needed to recover the runtime baseline; only the temporary runner's fixture mounts/tracer selection changed. The application remains on ports 18000/13000, with Gemini disabled and a documented local placeholder session secret. Browser downloads were placed on G: rather than the space-constrained C: drive.

Minor workflow mistake: a documentation update initially failed to parse because of a quoting typo; no files changed. Correcting the invocation applied the intended updates. This was not an application defect.

### Live HTTP evidence

`.venv\Scripts\python.exe scripts\smoke.py http://localhost:18000` passed. The public HTTP workflow submitted baseline and candidate runs and waited for actual asynchronous completion through the running stack. Baseline pass rate was 1.0, candidate pass rate 0.0; the persisted comparison rejected the regression. Output: `status=ok`, `decision=failed`. The failed release decision is the expected result, not a failed smoke test. This validates one local mock broker/worker workflow, not worker-loss recovery or exactly-once external calls.

### Build-context and running-service evidence

The BuildKit bind-mounted probe passed all exclusion assertions and completed image export/unpack to `evalpulse-rework-context-probe`. Root and nested private `.env*` files, `.pi`, and `.neon` were absent; `.env.example` remained available. This completes the earlier probe that had passed assertions but failed export during storage exhaustion. It verifies these context exclusions, not the absence of every possible secret or an image security scan.

Compose inspection showed API/PostgreSQL/Redis healthy and web/worker running. Runtime versions: Python 3.12.10, Node 22.17.0, PostgreSQL 17.5, Redis 8.0.6. A read-only query of the application database `evalpulse` found six completed runs from the three workflows (HTTP, Playwright, and browser inspection), while the separate `_test` database was used for destructive test setup. A post-build capacity check reported C: free space = 6,349,979,648 bytes and G: free space = 103,979,749,376 bytes. No healthy filesystem under arbitrary load, crash recovery, or production readiness is inferred from these local checks.

### PostgreSQL runner fixture correction

The first isolated PostgreSQL run completed with 33 passing and three failing tests. All failures reported an empty RAG knowledge base: the runner mounted `python`, `tests`, and `pyproject.toml` into `/workspace` but omitted `docs`, which the retrieval/diagnostic tests use as runtime fixtures. This was a temporary verification-runner setup mistake, not a reproduced application or PostgreSQL defect. Mounted `docs` read-only and reran the full suite against the same dedicated `_test` database; all 36 tests passed at 82% coverage across 1,401 statements (55.86 seconds, Linux/Python 3.12.10). The runner used pytest 8.4.2, pytest-cov 6.3.0, httpx 0.28.1, and coverage 7.16.2.

Coverage also warned that its native tracer could not map a shared object from the protected `/tmp` mount. The rerun selects `COVERAGE_CORE=pytrace`, preserving the container's read-only/non-executable temporary-storage protection rather than weakening it. The native-tracer warning disappeared on the corrected run. The first incomplete run's 75% coverage is not used as successful baseline evidence. The Starlette/httpx warning is distinct and remained the sole warning. This validates the controlled flush interleaving on PostgreSQL too; it does not prove every concurrent request/broker scenario.

Lesson: mount fixture/data dependencies as well as source and tests when reproducing a host test environment in a hardened container. Keep failed harness attempts in the record rather than changing application behavior to accommodate absent fixtures.

### Browser regression evidence

The existing Playwright test `reviewer detects a prompt regression` passed: one test, 11.6 seconds; total runner time 20.8 seconds. It exercised login, project creation, immutable versions, dataset import, both asynchronous evaluations, and the failed release report against `http://localhost:13000`. Browser binaries and test output were directed into the uncommitted local verification directory on G:.

```cmd
set "PLAYWRIGHT_BROWSERS_PATH=%cd%\.pi\playwright-browsers"
set "E2E_BASE_URL=http://localhost:13000"
call node_modules\.bin\playwright.cmd test --config tests\e2e\playwright.config.ts --output .pi\verification\playwright-results
```

### Browser inspection evidence

The full reviewer workflow also completed through the rendered dashboard: login, project creation, immutable prompt versions, three-case dataset import, both evaluations, and comparison. Both runs displayed `completed`; baseline pass rate was 100%, candidate pass rate 0%; the report displayed `Regression detected` and `FAIL`, with separate policy outcomes. Gemini remained unavailable. This is a local mock demonstration, not production performance evidence.

A full-page screenshot was saved to `.pi/verification/full-stack-regression.png` (150,625 bytes); artifact metadata verified it existed. The inspection's browser session was closed after saving the screenshot. Local artifacts are not committed.

## Debugging investigations: baseline controls

Created `shaoyu/learning` from verified baseline `7d26f9b`. Prepared simulated reports, reproduction commands, and acceptance criteria in `docs/debugging`, without solutions. The new regressions cover a mixed critical/ordinary-case policy calculation and owner/nonmember/viewer access to run metadata/results; `tests/helpers.py` shares mock-run setup rather than duplicating helpers. The policy baseline is explicitly synthetic and holds latency/error evidence equal to isolate the critical gate. Authentication uses disposable local test users, not real accounts.

Before introducing either fault, verify all four new parameterized cases against the correct baseline, plus formatting, lint, typing, and the full coverage suite. The initial control run passed formatting/lint/typing and both critical-policy cases, but the two authorization cases failed because their expected status was incorrectly assumed to be 403. Inspection of `authorize_project` showed the existing nonmember contract is 404. Corrected the test and reproduction instructions, preserving application behavior; this is an ordinary uncommitted test-expectation mistake, not an intentionally introduced fault. Fresh Ruff formatting/lint (38 files) and strict mypy (18 application/changed-test/helper files) passed. All four focused controls passed (28.99 seconds), and the full SQLite suite passed all 40 tests at 82% coverage across 1,401 statements (194.61 seconds). The known Starlette/httpx warning remained. The expanded suite also passed all 40 tests on disposable PostgreSQL at 82% coverage (63.50 seconds), with only the known warning. Both database backends therefore pass the added controls before either fault is introduced. Each intentional fault will then receive its own preserved failing checkpoint and separate verified fix. Neither fault will be deployed to the running Docker stack or described as an existing implementation defect.

## Case 01: intentional critical-policy checkpoint

**Provenance:** intentionally introduced on `shaoyu/learning` after correct control checkpoint `001c483`; never deployed or present in the working `shaoyu/rework` tree.

**Problem/reproduction:** the reproduction report in `docs/debugging/01-critical-policy.md` describes a passing critical case alongside two ordinary failures. Run `python -m pytest tests/integration/test_critical_aggregate.py -v`; positive and negative controls passed before this change.

**Intentional change and hypothesis:** reused the full result population as the divisor for the critical score in `calculate_aggregate`. The expected semantic failure is a diluted critical pass rate despite the critical case passing. This models a plausible aggregate-refactoring mistake, not an arbitrary crash or an observed incident. Ruff formatting/lint (38 files) and strict application typing (15 files) passed, but the focused regression produced the intended result: one failure and one passing negative control in 5.11 seconds. The passing-critical case stored `critical_pass_rate=0.3333333333333333` rather than `1.0`, while its overall `1/3` score was correct. The zero-critical-pass control still passed. Preserve the faulty checkpoint as `learning/01-faulty`; this failure is intentional and is not a release-quality checkpoint. The running Docker stack continues using the correct baseline image.

### Case 01 correction and evidence boundaries

Faulty checkpoint `79e46e9` is preserved by `learning/01-faulty`. The first incorrect value is the persisted aggregate, before policy evaluation: the numerator counts critical successes but the faulty divisor counts all results. Restored the divisor to the critical result population, preserving the empty-critical fallback and overall score. This restores behavior already present in the implementation branch, not a defect that affected its working tree.

The diagnosis, progressive hints, tradeoffs, and lesson are separate from reproduction instructions in `docs/debugging/solutions/01-critical-policy.md`. Fresh verification passed: both focused cases (7.51 seconds), all 40 SQLite tests at 82% coverage across 1,401 statements (146.39 seconds), Ruff lint/formatting (38 files), and strict mypy (18 application/test/helper files). The known Starlette/httpx warning remained. Preserve the separate correction as `learning/01-fixed`; fresh PostgreSQL/full-stack checks are still required for the final merged state. No dependency, schema, or policy change was needed. No production impact or performance improvement is claimed.

## Case 02: intentional run-access checkpoint

**Provenance:** intentionally introduced on `shaoyu/learning` after verified case 01 fix `3e366ce` (`learning/01-fixed`). The first case remains corrected; the only unresolved intentional fault is case 02. Neither fault was deployed or present in the working implementation branch.

**Problem/reproduction:** the simulated report and controls in `docs/debugging/02-run-access.md` cover owner, nonmember, unknown-run, and legitimate viewer access to metadata/results. Run `python -m pytest tests/integration/test_run_authorization.py -v`. These controls passed on both databases before introducing the fault.

**Intentional change and hypothesis:** omitted the project membership check from the shared `authorized_run` lookup while leaving authentication and missing-run handling intact. This models a plausible endpoint/helper refactoring mistake: an active identity is mistaken for permission to read a particular resource. Expect both nonmember route checks to return 200 rather than the established 404. Ruff lint/formatting (38 files) and strict application typing (15 files) passed. Both focused route regressions failed as intended in 6.25 seconds: the authenticated nonmember received 200 rather than 404 for metadata and results. Owner-access and login assertions succeeded before those failures; unknown-run/viewer controls had passed before introduction and will be rerun after correction. Preserve this deliberately non-deployable checkpoint as `learning/02-faulty`. The running Docker stack remains the correct baseline.

Minor documentation mistake caught during staged review: the case 02 worktree example retained its safety warning on the closing code-fence line. Moved the warning into a separate paragraph before committing; fence checks passed for all three staged documents, alongside the scoped diff check. This was an uncommitted documentation-edit mistake, not the intentional authorization defect.

### Case 02 correction and evidence boundaries

Faulty checkpoint `f2bbc8e` is preserved by `learning/02-faulty`. Restored project membership authorization in `authorized_run` before returning data, preserving nonmember 404, missing-run handling, and legitimate member reads. The guard is shared by metadata/results and other run-scoped callers; regressions explicitly cover the two reported read routes, not every caller or side channel. This restores behavior already present in the implementation branch; it is not a repair to a main-branch production defect.

Separate diagnosis, progressive hints, tradeoffs, lesson, and interview explanation are in `docs/debugging/solutions/02-run-access.md`. Fresh verification passed: both focused routes and their owner/nonmember/unknown-run/viewer assertions (5.15 seconds), all 40 SQLite tests at 82% coverage across 1,401 statements (125.28 seconds), Ruff formatting/lint (39 files including the local helper), and strict mypy (18 application/test/helper files). The known Starlette/httpx warning remained. A separate read-only diff check confirmed both API and engine match baseline `7d26f9b` exactly. Preserve this separate correction as `learning/02-fixed`; merged-state PostgreSQL and full-stack checks remain required. No schema, dependency, role-system, or authentication change was needed. Both intentional defects must be resolved and the complete diff inspected before merging; the running stack never received either faulty implementation.

## Corrected branch integration and final refresh

Reviewed the complete nine-file debugging-branch diff and five commits. Both faulty checkpoints and separate corrections are preserved: `79e46e9`/`3e366ce` and `f2bbc8e`/`2bf8967`, with faulty/fixed tags for both cases. All four controls passed before introduction on SQLite/PostgreSQL, each fault reproduced its designated failure, and each correction passed focused/full SQLite tests and quality checks.

Merged the corrected state into `shaoyu/rework` with `50a70f9`, whose parents are `7d26f9b` and `2bf8967`. A post-merge diff confirmed application code across `python`, `services`, `apps`, and `packages` exactly matches the verified baseline. The genuine integration is four regression cases, shared mock-run setup, reproduction instructions, and separate solutions/hints; no unresolved intentional fault or new infrastructure was merged. No faulty image was deployed. Main branch `me` and remotes remain untouched.

The final merged-state refresh covers SQLite/PostgreSQL suites, formatting/lint/typing, client/audit-policy tests, production audit, and the isolated container rebuild. The merged stack rebuild and readiness passed, including migration completion; API/PostgreSQL/Redis were healthy and web/worker running. Fresh HTTP/Playwright checks ran against the rebuilt stack. The merged PostgreSQL suite passed all 40 tests at 82% coverage across 1,401 statements (59.70 seconds, Linux/Python 3.12.10), with only the known Starlette/httpx warning. Fresh live HTTP smoke also passed (`status=ok`, expected `decision=failed`), confirming asynchronous baseline/candidate completion and regression rejection through the rebuilt stack. The merged Playwright workflow passed one test (6.7 seconds; total 8.3 seconds). Fresh merged SQLite verification passed all 40 tests at 82% coverage across 1,401 statements (145.69 seconds, Windows/Python 3.12.10), with the known warning. Ruff lint/formatting passed (39 files including the local helper), strict mypy passed across 19 application/test/helper files, workspace lint/typing passed, all five client tests and six audit-policy tests passed, and production audit reported no vulnerabilities. All agreed merged-state functional/quality gates passed; the full audit limitation below remains. These timings are local observations, not performance improvements or production evidence.

The refreshed full `npm audit --json` still failed with five high-severity development records: `braces`, `micromatch`, `fast-glob`, `@next/eslint-plugin-next`, and `eslint-config-next`. Advisory: GHSA-vfj7-8cjw-p6xm, stack-exhaustion denial of service through deeply nested patterns, affected `braces <=3.0.3`. Its suggested lint-config downgrade to 14.2.35 is incompatible with the selected Next.js 16 stack; no force fix, unsupported override, or exception was added. The separate refreshed production audit passed with no vulnerabilities. This is not a clean full dependency audit.

### Final scope and handoff

The agreed local portfolio scope is complete: verified core workflow, focused ordinary fixes, accurate evidence/interview guide, two reproduced intentional investigations, separate verified corrections, and a history-preserving merge with fresh checks. Investigation entry point: `docs/debugging/README.md`; read `docs/interview-guide.md` for the project overview. Preserve the distinction between naturally reproduced implementation defects and intentional isolated faults. Personal reflection is not supplied on the user's behalf.

The final documentation refresh changes no application code. Real credentials/environment files, local browser binaries/screenshots/traces/task logs, and any pre-existing user configuration changes are excluded from commits. No pruning, reset, volume deletion, deployment to production, remote push, or merge into `me` was performed. The isolated stack remains available on ports 13000/18000. Development advisories, worker-loss/scheduling recovery, broad contention/scale, and live Gemini/model-quality evidence remain explicit limitations; Kubernetes and production security/load verification were not part of the accepted local baseline.

## Authorized main-branch integration

The user authorized merging `shaoyu/rework` into local main branch `me`, preserving commits, comments, faulty/fixed tags, and the existing merge topology. A separate worktree protects the original checkout's line-ending-only changes, including `apps/web/tsconfig.json`. The merge uses two parents rather than squashing or rewriting history. The integration changes documentation wording only relative to `d629a38`; application code, test controls, and code comments remain unchanged. Documentation uses neutral engineering terminology while retaining accurate intentional-fault provenance and existing branch/tag references. Product documentation about optional model-powered diagnosis remains because it describes functionality, not authorship. No remote push is authorized.

Fresh main-worktree verification passed: Ruff lint, Ruff formatting (38 files), strict mypy (19 source files), and all 40 SQLite tests at 82% coverage across 1,401 statements. The known Starlette/httpx warning remained. Markdown fence checks passed for all 13 staged documents, scoped diff checks passed, and a comparison against `d629a38` confirmed no changes to application code, tests, scripts, or code comments. Earlier PostgreSQL/full-stack/client/audit results above apply to the identical application code and are not represented as newly rerun here.

Minor documentation-update invocation mistake: a quoting typo prevented the command from parsing; no files changed. The corrected invocation applied the intended text updates before review.

## Personal investigation notes

Not yet provided. Record your own reproduction steps, hypotheses, findings, changes, verification, and reflections here or link separate investigation notes. Interview statements about personal work must be based on these notes rather than inferred from implementation records.
