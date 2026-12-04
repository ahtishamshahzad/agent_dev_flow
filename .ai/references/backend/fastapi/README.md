# References — Backend / FastAPI

> Topic reference folder. Agents read this folder **only when the active task needs it** (`../../../system/CONTEXT_MANAGEMENT_RULES.md`, `TOKEN_OPTIMIZATION_RULES.md`) — never the whole tree. **Do not create fake reference content.**

## What belongs here

FastAPI service reference material: module layout (flat `db`/`models`/`schemas`/`services`/`main` and the package-per-domain layout), session-dependency patterns, Pydantic v2 schema conventions, domain-error → HTTP mapping, race-safe business rules, OpenAPI documentation conventions, and pytest setup against a real database.

## Contents

| File | What it is |
|------|------------|
| [`event-registration-example.md`](event-registration-example.md) | Worked example: event CRUD + registrations with duplicate/capacity/not-found rules, mapped to the M1–M8 acceptance baseline in `fastapi-foundation`. |

## Supported file types

Markdown (`.md`) for notes and patterns; small code snippets in fenced blocks; diagrams.

## Naming conventions

`kebab-case` by concern (`session-dependency.md`, `error-mapping.md`, `<domain>-example.md`).

## How agents should use it

Read when building or reviewing a FastAPI service, alongside `../../../skills/backend/fastapi-foundation` and `../../../skills/backend/backend-api-architecture`. Only relevant once FastAPI is the **approved** framework — it is never a default (`../../../skills/backend/backend-stack-selection`).

## References are not requirements

Material here is **context, not commitment.** A pattern captured here does **not** authorize a framework choice, a field list, or a refactor. Requirements, approved scenarios, and gate approval govern the build (`../../../system/QUALITY_GATES.md`). Cite when it informs the work; never let it silently drive scope. **Never store secrets here.**
