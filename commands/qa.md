# QA — Automated Test Runner

Run targeted tests for changed code. Detects the stack, writes tests if needed, runs them, and reports results.

Optional: `$ARGUMENTS` to narrow scope (e.g., a specific file or module name).

**Modes:**
- No arguments or a file path: standard QA (mocked API calls, auto-triggered)
- `smoke`: run smoke tests with real Anthropic API calls (manual only, never auto-triggered)
- `setup-only`: just install test infra, don't write or run tests
- `run-only`: skip writing tests, just run existing ones

---

## Step 1 — Detect what changed

Run these commands to identify changed files:
```
git diff --name-only (staged + unstaged)
git diff --name-only HEAD~1 (last commit)
```

If `$ARGUMENTS` is provided, filter to only files matching that scope.

Categorize each changed file:
- **Python backend** — `backend/**/*.py`, `api/`, `pipeline/`, `models/`, `workers/`
- **Python standalone** — `*.py` files not in a framework structure (e.g., `app.py`, scripts)
- **TypeScript** — `*.ts`, `*.tsx` files
- **Streamlit** — files that import `streamlit`
- **Config/docs** — `*.md`, `*.json`, `*.yaml`, `*.yml`, `*.toml`, `*.cfg`, `*.ini`, `*.env`, `CLAUDE.md`, `BACKLOG.md`

**If only config/docs changed:** Report "No testable code changes" and stop.

## Step 2 — Detect stack and existing test infra

Check for:
- `conftest.py` or `tests/` directory
- `pytest.ini` or `pyproject.toml` with pytest config
- `package.json` with test scripts or TypeScript config
- `requirements.txt` or `pyproject.toml` for Python deps
- `docker-compose.yml` or `docker-compose.yaml`

Determine if this is **first-time setup** or **incremental** (tests already exist).

## Step 3 — First-time setup (only if no test infra exists)

### For FastAPI/Python projects with PostgreSQL:

1. Add to `requirements.txt` (if not already present): `pytest`, `pytest-asyncio`, `httpx`
2. Create `pytest.ini`:
   ```ini
   [pytest]
   asyncio_mode = auto
   testpaths = tests
   ```
3. Create `tests/__init__.py` (empty)
4. Create `tests/conftest.py` with:
   - PostgreSQL test database fixture using the same Docker Compose DB but a separate test database (e.g., `myapp_test`)
   - Read the project's `database.py` to understand the existing DB setup, then mirror it for test DB
   - Async session factory pointed at test DB
   - `client` fixture using `httpx.AsyncClient` with the FastAPI app, overriding the DB session dependency
   - Auto-cleanup: create all tables before test session, drop after
   - `db` fixture providing an `AsyncSession`

### For standalone Python (no framework):
- Add `pytest` to requirements
- Create `tests/__init__.py` and empty `tests/conftest.py`

### For Next.js/TypeScript:
- No test file setup — just run `tsc --noEmit`
- If `tsconfig.json` exists, use it

### For Streamlit:
- Skip — report as "manual verification recommended"

## Step 4 — Write targeted tests for changed files

For each changed file that is testable, write tests:

| File type | Test strategy | Test location |
|-----------|--------------|---------------|
| API routes (`api/routes/*.py`) | Test each endpoint: status codes, response shape, error cases (404, 422) | `tests/test_{route_name}.py` |
| Pipeline modules (`pipeline/*.py`) | Mock Anthropic API calls, test input/output transformation | `tests/test_{module_name}.py` |
| SQLAlchemy models (`models/*.py`) | Test create + read via ORM | `tests/test_models.py` |
| Utils / pure logic | Test with normal + edge case inputs | `tests/test_{module_name}.py` |
| TypeScript files | `tsc --noEmit` only | No test files written |
| Streamlit files | Skip | Manual verification |

### Test writing rules:
- **5-15 lines per test function** — keep them focused
- **Descriptive names:** `test_create_post_returns_201`, `test_missing_content_returns_422`
- **No mocks except external APIs** — Anthropic calls get mocked, everything else (DB, filesystem) uses real dependencies
- **Do not test:** private functions, framework boilerplate, config files, imports
- **If test file already exists:** Add new tests to it, don't overwrite existing passing tests
- **Read the source file first** to understand the actual function signatures, models, and response shapes — don't guess

## Step 4b — Write smoke tests (only when `$ARGUMENTS` is `smoke`)

Skip this step for standard QA runs. This only applies when you explicitly run `/qa smoke`.

### Purpose
Smoke tests make **real Anthropic API calls** to verify that prompts produce usable output. They catch prompt regressions and quality issues that mocked tests cannot.

### Setup (first time only)
- Add `@pytest.mark.smoke` marker to `pytest.ini`:
  ```ini
  [pytest]
  asyncio_mode = auto
  testpaths = tests
  markers =
      smoke: real API calls — run manually with /qa smoke
  ```

### Test file: `tests/test_smoke.py`

Write smoke tests for each pipeline module that calls Anthropic. Read the source files first to understand function signatures.

| Module | Input | Quality checks |
|--------|-------|----------------|
| `content_analyzer.py` | A short brain dump (2-3 sentences about a real topic) | Returns at least 1 idea; each idea has a non-empty title and hook |
| `generator.py` | A simple topic/idea string | Response is 200-2000 chars; contains no placeholder text like "INSERT" or "TODO"; is not empty or whitespace |
| `hook_validator.py` | A sample hook line | Returns a score or pass/fail result; doesn't raise an unhandled exception |

### Smoke test rules
- Mark every test with `@pytest.mark.smoke`
- **No mocking** — real API key, real calls
- Pre-check: if `ANTHROPIC_API_KEY` is not set in environment, skip all smoke tests with `pytest.skip("ANTHROPIC_API_KEY not set")`
- Keep it small: 3-5 tests total to minimize cost (~$0.01-0.05 per run)
- Assertions should be **generous** — check structure and basic sanity, not exact wording (AI output varies)
- If `tests/test_smoke.py` already exists, add new tests for newly changed pipeline modules only

## Step 5 — Run tests

### Prerequisites check:
- For projects using PostgreSQL: verify DB is accessible (`docker compose ps` or `pg_isready -h localhost`)
- If DB is not running, report this and stop — do not attempt to start Docker

### Run:
- **Standard Python QA:** `python -m pytest tests/ -v --tb=short -m "not smoke"` from the project root (or relevant subdirectory like `backend/`)
- **Smoke mode:** `python -m pytest tests/test_smoke.py -v --tb=short -m smoke`
  - Pre-check: verify `ANTHROPIC_API_KEY` is set in the environment. If not, report "Smoke tests require ANTHROPIC_API_KEY" and stop.
- **TypeScript:** `npx tsc --noEmit` from the frontend directory
- Run Python and TypeScript independently if both changed

## Step 6 — Report results

Format the report as:

```
## QA Results

**Stack:** [detected stack]
**Files tested:** [list of changed files that were tested]
**Tests written:** N new tests across M files

**Result:** PASS / FAIL

### Failures (if any)
- test_name: one-line error summary

### Skipped (intentional)
- [reason for each skip, e.g., "Streamlit UI — manual verification"]

### Smoke results (only for `/qa smoke`)
**API calls made:** N
**Estimated cost:** ~$0.0X
**Quality checks:** [list each check and pass/fail]
```

## Step 7 — Handle failures

If any tests fail:
1. Read the failure output carefully
2. Determine if the **test is wrong** (bad assertion, wrong fixture) or the **code is wrong** (actual bug)
3. Fix the appropriate side
4. Re-run tests
5. Repeat until all pass
6. Report what was fixed

**Do NOT proceed or report "done" until all tests pass.**

If a test failure reveals an actual bug in the feature code, fix the bug and note it in the report.

---

## Important notes
- This command should work in ANY project — detect the stack dynamically
- Never install global packages — use project-local dependencies
- If `$ARGUMENTS` is "setup-only", just do Steps 1-3 and stop
- If `$ARGUMENTS` is "run-only", skip writing tests and just run existing ones
- If `$ARGUMENTS` is "smoke", run Step 4b instead of Step 4, use smoke run command in Step 5. Smoke mode is **never auto-triggered** — only when you explicitly run `/qa smoke`
- Smoke tests require `ANTHROPIC_API_KEY` in the environment — skip gracefully if missing
