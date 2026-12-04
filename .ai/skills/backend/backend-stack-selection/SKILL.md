---
name: backend-stack-selection
description: Use to choose the backend framework for an API, with justification — language/ecosystem first (Node/TypeScript or Python), then Express (small/medium, lightweight, fast delivery) vs NestJS (many domains, multiple developers, DI, queues, WebSockets, strong conventions), or FastAPI (Python teams or Python-only libraries, typed validation, generated OpenAPI). Flags other fits. No universal default.
---

# Backend Stack Selection

## Purpose

Choose the backend framework — **Express**, **NestJS**, or **FastAPI** — for the API's real requirements, with a justified recommendation. Feeds `../../stack-recommendation` (backend area) and the matching foundation skill. Requires user approval before implementation (Gate 2).

## When to Use

- At the start of any backend project, or when adding a backend service.
- When re-evaluating an existing backend's framework for a migration.
- **Not** after the framework is approved and unchanged.

## Inputs

- Requirement baseline (`../../requirements-analysis`) and selected applications (`../../application-selection`).
- Existing backend findings (`existing-backend-audit`) if any.
- Domain count, team size, async/realtime needs, expected lifespan and growth.

## Discovery Questions

- How many distinct domains/modules will the API have, now and in a year?
- How many developers will work on it concurrently?
- Are queues, WebSockets, scheduled jobs, or microservices in scope?
- Is fast initial delivery or long-term structural consistency the priority?
- Does the team already know one framework well?
- Which language does the team and the surrounding code use (Node/TypeScript or Python)? Does the API need Python-only libraries (ML/data/scientific)?
- Must the backend share types or code with a TypeScript frontend?

## Responsibilities

- Evaluate **Express**: small/medium APIs, lightweight architecture, fast delivery, limited module count, freedom to shape structure (paired with `backend-api-architecture` so it stays layered).
- Evaluate **NestJS**: large modular systems, multiple developers, dependency injection, first-class queues/WebSockets/scheduling, many domains, strong conventions that keep teams consistent.
- Evaluate **FastAPI** (Python): Python teams or codebases, Python-only libraries in the request path (ML inference, data, scientific), typed request/response validation with Pydantic, OpenAPI generated from the code, and sync or async handlers. Trade-off: no shared types with a TypeScript frontend except through the OpenAPI contract (`api-contracts`).
- Recommend one framework with justification and the trade-offs of the others.
- Hand off to `express-foundation`, `nestjs-foundation`, or `fastapi-foundation`.

## Required Workflow

1. Gather language/ecosystem constraints, domain count, team size, async/realtime needs, delivery constraints.
2. Settle the language first (it constrains everything after it), then score the candidate frameworks against those requirements — not against preference.
3. Recommend one, with trade-offs and the conditions that would flip the choice.
4. Record the recommendation for Gate 2 approval.
5. Hand off to the matching foundation skill.

## Decision Rules

- **No universal default.** Evaluate the requirements; any of the three can be the right answer.
- **Language before framework.** An existing Python codebase or team, or Python-only libraries the API must call, points to FastAPI. An existing Node/TypeScript codebase or team, or type sharing with a TypeScript frontend, points to Express/NestJS. Splitting languages across services needs its own justification.
- Lean **Express** when: few modules, small team, straightforward CRUD/API surface, speed of delivery dominates, and heavyweight structure would be overhead.
- Lean **NestJS** when: many domains/modules, multiple developers needing shared conventions, dependency injection aids testability, or queues/WebSockets/scheduling are core (its ecosystem covers them coherently).
- Team familiarity is a legitimate tiebreaker — not a trump card over structural mismatch.
- Express + discipline can serve growing systems; NestJS on a 3-endpoint service is ceremony. Match weight to load.
- Lean **FastAPI** when the language decision is Python. It covers small to medium APIs in a flat layout and grows into a package-per-domain layout (`fastapi-foundation`); when a Python project needs a full-stack framework (admin, ORM, auth built in), flag Django instead of forcing FastAPI.

## Rules

- Recommend, don't pre-select; the user approves at Gate 2.
- No dependency installation or scaffolding here.
- Justify against actual requirements; record what would change the answer.

## Anti-Patterns

- Defaulting to either framework "because we always use it."
- Choosing NestJS for a tiny API to be "future-proof" with no growth evidence.
- Choosing Express for a many-domain, many-developer system and reinventing DI/module conventions ad hoc.
- Choosing a framework in a language the team does not use, or calling Python ML code from Node through a fragile bridge instead of evaluating FastAPI.
- Deciding before domain count and team shape are known.

## Validation Checklist

- [ ] Domains, team size, async/realtime needs gathered.
- [ ] Express path evaluated (lightweight, fast delivery, limited modules).
- [ ] Language/ecosystem settled first (Node/TypeScript or Python), with the reason.
- [ ] NestJS path evaluated (modularity, DI, queues, WebSockets, conventions).
- [ ] FastAPI path evaluated when Python is in play (team, libraries, typed validation, OpenAPI).
- [ ] One framework recommended with justification + trade-offs.
- [ ] No universal default applied.
- [ ] Recorded for Gate 2.

## Definition of Done

A recorded, justified framework recommendation (Express, NestJS, or FastAPI) tied to the API's real requirements, with trade-offs noted and approval pending — ready to hand to the matching foundation skill.

## Related Skills

`../../stack-recommendation`, `../../application-selection`, `express-foundation`, `nestjs-foundation`, `fastapi-foundation`, `existing-backend-audit`, `backend-api-architecture`, `queues`, `realtime-communication`.

## Related Knowledge

`../../../knowledge/` (team constraints, existing services, growth expectations).

## Related References

`../../../references/backend/` (framework comparison notes, when populated).

## Context Loading Guidance

- **Requires:** requirement baseline, selected apps, domain/team/async summary.
- **Does not require:** the full backend skill set, app source, unrelated references.
- **May load:** `existing-backend-audit` (existing service), one foundation skill after the decision.
- **Stop when:** the framework recommendation is recorded for Gate 2.

## Token Efficiency Guidance

Decide from the requirements summary. Keep the recommendation to the decisive factors (domains, team, async needs); link references rather than pasting framework docs.
