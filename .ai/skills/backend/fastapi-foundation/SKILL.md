---
name: fastapi-foundation
description: Use to plan a Python FastAPI service after FastAPI is approved — the module layout (db, models, schemas, services, main), thin routes over a service layer, SQLAlchemy 2.0 sessions as dependencies, separate Pydantic v2 create/update/response schemas, domain errors mapped to correct status codes, and OpenAPI docs that serve as the contract. Plans only; scaffolds nothing without task approval.
---

# FastAPI Foundation

## Purpose

Define the foundation of an approved FastAPI service so every endpoint is built the same way. Each request passes the same layers in the same order:

```
HTTP → main.py (route: parse, depend, delegate) → services.py (rules, transactions)
     → models.py (SQLAlchemy) → db.py (engine, session, settings) → PostgreSQL
     ↑ schemas.py validates what comes in and shapes what goes out
```

Routes stay thin, business rules live in one place, the database enforces what it can, and `/docs` documents the API accurately. This is the Python counterpart of `express-foundation` and `nestjs-foundation`.

## When to Use

- After `backend-stack-selection` chose FastAPI and Gate 2 approved it.
- When auditing an existing FastAPI service against this baseline (after `existing-backend-audit`).
- **Not** before the stack decision, and not for Django/Flask (different conventions — flag them in `backend-stack-selection`).

## Inputs

- Approved stack decision and architecture (`../../architecture-design`), including the database (`../../database/database-selection`).
- The approved Gherkin scenarios for the behavior (`../../../system/GHERKIN_RULES.md`) — business rules come from them, not from this skill.
- Domain list, expected size, team size, and whether async I/O is a real requirement.
- Version baseline from `../../technology-governance`: latest stable FastAPI, Pydantic v2, SQLAlchemy 2.x, verified at plan time. This skill pins no versions.

## Discovery Questions

- How many domains (resources with their own rules)? This decides between the flat layout and the package layout.
- Sync or async database access: is high-concurrency I/O a measured need, or is sync with the threadpool enough?
- Who owns schema changes: Alembic migrations (default for anything shared) or `create_all` (prototype only, recorded as such)?
- Is authentication in scope (adds 401/403 and a security dependency)?
- What uniqueness and capacity rules must hold under concurrent requests?

## Layout

### Flat layout (default: one or two domains, one small team)

| Module | Owns | Never contains |
|--------|------|----------------|
| `db.py` | Settings (`pydantic-settings`, read from env, fail fast), `engine` (`pool_pre_ping=True`), `SessionLocal`, `Base(DeclarativeBase)`, the `get_db()` dependency (yield, always close) | Queries, business rules |
| `models.py` | SQLAlchemy 2.0 typed models (`Mapped[...]`, `mapped_column`), relationships, **DB constraints** (`nullable=False`, `UniqueConstraint`, `CheckConstraint`, `ForeignKey(..., ondelete=...)`) | Pydantic, HTTP |
| `schemas.py` | Pydantic v2 models: `XCreate`, `XUpdate`, `XResponse` per resource, plus one `ErrorResponse`; field constraints; OpenAPI examples | ORM queries, HTTP status logic |
| `services.py` | Business logic and all DB operations; transaction boundaries (commit/rollback); domain exceptions (`NotFoundError`, `ConflictError`) | `Request`, `HTTPException`, status codes |
| `main.py` | `FastAPI(...)` app with metadata, `lifespan`, tags; routes that parse → call one service function → return; exception handlers mapping domain errors to HTTP | SQL, business rules, `try/except` per route |

Add `tests/` (pytest) alongside. Dependency direction is one-way: `main → services → models → db`, and `schemas` is imported by `main` and `services`. Nothing imports `main`.

### Package layout (grow into it when triggered)

Move to it when there are more than two domains, any module passes ~400 lines, or several developers work in parallel:

```
app/
  main.py              # app factory, include_router, exception handlers
  core/config.py       # settings
  core/db.py           # engine, session, Base, get_db
  core/errors.py       # domain exceptions + handlers
  events/              # one package per domain
    router.py  schemas.py  models.py  service.py
  registrations/
    router.py  schemas.py  models.py  service.py
tests/
```

The layering rules are identical; only the grouping changes. Record which layout was chosen and why.

## Responsibilities

### Database and models (`db.py`, `models.py`)
- One engine per process; sessions per request through `get_db()` as an `Annotated[Session, Depends(get_db)]` alias. No global session, and no session created inside a service.
- `sessionmaker(autoflush=False, expire_on_commit=False)` so response models can read attributes after commit.
- Every rule the database can hold goes in the database too: `NOT NULL`, unique pairs (for example `(event_id, email)`), `CHECK (max_capacity > 0)`, and FKs with an explicit `ondelete`. Service checks give readable errors; constraints keep data correct under races.
- Connection string comes from settings (`postgresql+psycopg://...`). It is never hard-coded and never logged.
- Schema changes go through Alembic once the service is shared. Any `create_all` is a recorded prototype shortcut.

### Schemas (`schemas.py`)
- **Separate models per direction:** `Create` (client input, no `id`), `Update` (what may change), `Response` (`model_config = ConfigDict(from_attributes=True)`, includes `id`). Never return ORM objects without a `response_model`, and never accept a `Response` model as input.
- Input schemas use `ConfigDict(extra="forbid", str_strip_whitespace=True)`. Unknown fields become 422, and a whitespace-only title fails `min_length=1`.
- Constrain at the field: `Field(min_length=1, max_length=200)`, `Field(gt=0)`, `EmailStr`, `AwareDatetime` (or a documented timezone rule). Cross-field or "date must be in the future" rules go in `field_validator`/`model_validator`, and only if a scenario requires them.
- PUT replaces, so `Update` requires the same fields as `Create`. PATCH (if offered) uses all-optional fields and `model_dump(exclude_unset=True)`.
- Every input and response schema carries one realistic example (`json_schema_extra={"examples": [...]}`).

### Services (`services.py`)
- One function per use case (`create_event`, `register_for_event`, ...), each taking `db: Session` and schema objects and returning ORM objects or raising a domain exception.
- Services raise **domain exceptions, not `HTTPException`**. That keeps them framework-free and unit-testable, and keeps the error mapping in one place.
- Each service function owns its transaction: commit on success, rollback on failure. Routes never commit.
- **Race-safe rules:** check-then-insert is not enough on its own.
  - For uniqueness, keep the readable pre-check and also catch `IntegrityError` on commit, roll back, and raise `ConflictError`.
  - For capacity, lock the parent row (`db.get(Event, id, with_for_update=True)`), count, then insert in the same transaction.
- Rules that span resources live here, for example refusing to lower `max_capacity` below the current registration count (409).

### Routes and app (`main.py`)
- Each route: declare path, `response_model`, `status_code`, `summary`, `description`, `tags`, and documented error `responses`; call one service function; return. Routes contain no logic and no `try/except`.
- Status codes: `201` create, `200` read and update, `204` delete (no body), `404` missing resource, `409` rule or uniqueness conflict, `422` validation (FastAPI's own), `401`/`403` only when auth exists. Contract: `rest-api-design`.
- One exception handler per domain error, all returning the same shape: `{"detail": "<readable message>"}`. That matches FastAPI's own `HTTPException` and 422 bodies, so clients parse a single `detail` key. Unexpected errors return a generic 500 and are logged server-side (`backend-error-handling`).
- App metadata (`title`, `version`, `description`, `openapi_tags`) and a `lifespan` context for startup/shutdown. Do not use the deprecated `on_event` hooks.

### Sync vs async
- Default: **sync** SQLAlchemy with `def` routes. FastAPI runs them in a threadpool, which is correct and simple for CRUD.
- Switch to `async def` with `AsyncSession` (and an async driver) only for a measured concurrency need, and then do it end to end.
- **Never** call a blocking session or client inside an `async def` route: it stalls the event loop for every request.

### Quality (PEP 8 and beyond)
- Module, class, and public-function docstrings say *why* and state the contract (args, returns, raises). Comments explain non-obvious decisions, such as the row lock, not what the code does.
- Type hints everywhere. Formatting and linting with `ruff` (and type checking with `mypy`, if approved) are tool choices recorded at Gate 2, not assumed.
- No duplication: a shared "get or 404" lives once in services (`get_event_or_raise`) and is reused.

## Required Workflow

1. Confirm the FastAPI approval, the architecture, and the approved scenarios.
2. Choose the flat or package layout and record why.
3. Map each scenario to a service function, its schemas, its route, and its status codes (a table, not code).
4. Define the constraints each rule needs: field level (schema), service level (readable error), and database level (correct under races).
5. Define the error contract: domain exceptions → handlers → `{"detail": ...}`.
6. Define the docs contract: tags, summaries, examples, and documented error responses per route.
7. Define tests (`backend-unit-testing`, `backend-integration-testing`): pytest with FastAPI's `TestClient`, overriding `get_db` to a real PostgreSQL test database that is rolled back per test. Cover each scenario, including every 404, 409, and 422 path.
8. Record the plan. Implementation follows approved tasks only (Gate 4).

## Decision Rules

- Flat layout until a growth trigger fires. Do not start with a package tree for a two-resource API.
- If a rule can be a DB constraint, it is one, *and* the service checks first for a readable error.
- Business rule violations are 409. Input that fails the schema is 422. A missing parent or target is 404, checked before any other rule.
- Services never import FastAPI. Routes never import SQLAlchemy query constructs.
- `async def` only when every awaited call is async.

## Rules

- No scaffolding, `pip install`, or dependency manifest before Gate 4.
- Secrets and the DB URL come from the environment through settings. `.env` is git-ignored and an `.env.example` is committed.
- No ORM object leaves a route without a `response_model`.
- Every endpoint appears in `/docs` with a summary, a tag, a response model, and an example.

## Anti-Patterns

- Business logic or queries in route functions ("fat routes").
- One `Event` schema used for create, update, *and* response, which lets clients send `id` or leaks internal fields.
- Raising `HTTPException` deep inside services, or catching broad `Exception` and returning 200.
- Capacity checked by counting without a lock, so two concurrent requests both take the last seat.
- Duplicate registration blocked only in Python, with no unique constraint behind it.
- Blocking DB calls inside `async def` routes.
- `create_all` in production, a module-level global session, or a hard-coded database URL.
- Returning 200 with an error message, or 404 for a validation failure.

## Validation Checklist (acceptance baseline)

- [ ] **M1 Architecture:** `db.py`, `models.py`, `schemas.py`, `services.py`, `main.py` (or the recorded package layout) exist; routes are thin; all business logic is in services; dependency direction is one-way.
- [ ] **M2 CRUD:** every resource endpoint (POST, GET list, GET one, PUT, DELETE) works against PostgreSQL with the planned fields.
- [ ] **M3 Nested resources:** child endpoints (for example `POST/GET /events/{id}/registrations`, `DELETE /registrations/{id}`) work end to end.
- [ ] **M4 Business rules:** duplicates → 409, capacity → 409, missing parent → 404; each is race-safe (constraint or row lock).
- [ ] **M5 Validation:** empty or whitespace strings rejected; dates valid; numeric bounds (`> 0`) enforced; required fields required; unknown fields rejected; separate Create/Update/Response schemas.
- [ ] **M6 Errors:** 200/201/204/404/409/422 used correctly (401/403 only with auth); every error body is `{"detail": ...}` with a readable message; no stack traces leaked.
- [ ] **M7 Docs:** `/docs` loads; every route has a summary, description, tag, response model, and example payload; error responses are documented.
- [ ] **M8 Quality:** module/class/function docstrings, meaningful comments, clear names, PEP 8 (ruff clean), no duplication, explicit exception handling.
- [ ] Tests cover every scenario and failure path against a real database. Nothing installed or scaffolded before Gate 4.

## Definition of Done

A recorded FastAPI foundation plan covering the layout and its rationale, the scenario → service → route → status table, the constraint placement, the error and docs contracts, and the test plan. It drives approved implementation tasks, and the built service passes the checklist above.

## Related Skills

`backend-stack-selection`, `backend-api-architecture`, `rest-api-design`, `api-contracts`, `backend-validation`, `backend-error-handling`, `backend-unit-testing`, `backend-integration-testing`, `../../database/relational-schema-design`, `../../database/transactions`, `../../database/concurrency`, `../../database/database-migrations`, `../../testing/gherkin-specifications`.

## Related Knowledge

`../../../knowledge/` (domain boundaries, team conventions).

## Related References

`../../../references/backend/fastapi/`, including a worked event-registration example that maps M1–M8 to concrete module contracts.

## Context Loading Guidance

- **Requires:** approved stack decision, the approved scenarios, the architecture summary.
- **Does not require:** other framework foundations, mobile/web packs, unrelated references.
- **May load:** `backend-error-handling` (error contract), `../../database/concurrency` (locking), the FastAPI reference folder.
- **Stop when:** the foundation plan is recorded.

## Token Efficiency Guidance

Plan in tables (module ownership, scenario → route → status). Load the worked example only when building an equivalent CRUD + child-resource service, not for every FastAPI task.
