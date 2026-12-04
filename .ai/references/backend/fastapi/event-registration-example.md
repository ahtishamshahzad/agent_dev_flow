# Worked Example — Event Registration API (FastAPI + PostgreSQL)

> Reference, not a requirement (`README.md`). Shows how `../../../skills/backend/fastapi-foundation` lands in code for a two-resource API. Field names and rules here come from one brief; a real project takes them from its approved scenarios. Versions are not pinned — take the baseline from `../../../skills/technology-governance`.

## The brief, as scenarios (excerpt)

The behavior is specified first (`../../../system/GHERKIN_RULES.md`); code follows.

```gherkin
Feature: Event registration

  Scenario: Registering twice for the same event is refused
    Given an event "PyCon Meetup" with capacity 10
    And "ana@example.com" is registered for "PyCon Meetup"
    When "ana@example.com" registers for "PyCon Meetup" again
    Then the registration is refused as a conflict
    And "PyCon Meetup" still has 1 registration

  Scenario: Registering for a full event is refused
    Given an event "PyCon Meetup" with capacity 1
    And "ana@example.com" is registered for "PyCon Meetup"
    When "ben@example.com" registers for "PyCon Meetup"
    Then the registration is refused because the event is full

  Scenario: Registering for an event that does not exist is refused
    When "ana@example.com" registers for an event that does not exist
    Then the registration is refused as not found
```

## Scenario → service → route → status

| Use case | Service | Route | Success | Failures |
|---|---|---|---|---|
| Create event | `create_event` | `POST /events` | 201 | 422 |
| List events | `list_events` | `GET /events` | 200 | — |
| Get event | `get_event_or_raise` | `GET /events/{event_id}` | 200 | 404 |
| Replace event | `update_event` | `PUT /events/{event_id}` | 200 | 404, 409 (capacity below registrations), 422 |
| Delete event | `delete_event` | `DELETE /events/{event_id}` | 204 | 404 |
| Register | `register_for_event` | `POST /events/{event_id}/registrations` | 201 | 404, 409 duplicate, 409 full, 422 |
| List registrations | `list_registrations` | `GET /events/{event_id}/registrations` | 200 | 404 |
| Cancel registration | `delete_registration` | `DELETE /registrations/{registration_id}` | 204 | 404 |

## `db.py` — settings, engine, session

```python
"""Database connection and configuration.

Settings are read from the environment once at import; a missing DATABASE_URL
fails startup instead of failing the first request.
"""
from collections.abc import Iterator
from typing import Annotated

from fastapi import Depends
from pydantic_settings import BaseSettings, SettingsConfigDict
from sqlalchemy import create_engine
from sqlalchemy.orm import DeclarativeBase, Session, sessionmaker


class Settings(BaseSettings):
    """Runtime configuration, loaded from env vars or a git-ignored .env."""

    model_config = SettingsConfigDict(env_file=".env", extra="ignore")
    database_url: str  # e.g. postgresql+psycopg://user:pass@localhost:5432/events


settings = Settings()

engine = create_engine(settings.database_url, pool_pre_ping=True)
SessionLocal = sessionmaker(bind=engine, autoflush=False, expire_on_commit=False)


class Base(DeclarativeBase):
    """Declarative base for all ORM models."""


def get_db() -> Iterator[Session]:
    """Yield one session per request and always close it."""
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()


SessionDep = Annotated[Session, Depends(get_db)]
```

## `models.py` — rules the database holds

```python
"""SQLAlchemy models. Constraints here keep data correct even under races."""
from datetime import datetime

from sqlalchemy import CheckConstraint, DateTime, ForeignKey, String, Text, UniqueConstraint
from sqlalchemy.orm import Mapped, mapped_column, relationship

from db import Base


class Event(Base):
    """An event people can register for, up to max_capacity."""

    __tablename__ = "events"
    __table_args__ = (CheckConstraint("max_capacity > 0", name="ck_event_capacity_positive"),)

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(200))
    description: Mapped[str | None] = mapped_column(Text)
    date: Mapped[datetime] = mapped_column(DateTime(timezone=True))
    location: Mapped[str] = mapped_column(String(200))
    max_capacity: Mapped[int]

    registrations: Mapped[list["Registration"]] = relationship(
        back_populates="event", cascade="all, delete-orphan", passive_deletes=True
    )


class Registration(Base):
    """One attendee's place at one event; an email registers once per event."""

    __tablename__ = "registrations"
    __table_args__ = (UniqueConstraint("event_id", "email", name="uq_registration_event_email"),)

    id: Mapped[int] = mapped_column(primary_key=True)
    event_id: Mapped[int] = mapped_column(ForeignKey("events.id", ondelete="CASCADE"), index=True)
    name: Mapped[str] = mapped_column(String(120))
    email: Mapped[str] = mapped_column(String(254))

    event: Mapped[Event] = relationship(back_populates="registrations")
```

## `schemas.py` — one model per direction

```python
"""Pydantic schemas: input (Create/Update) is strict, output (Response) is shaped."""
from pydantic import AwareDatetime, BaseModel, ConfigDict, EmailStr, Field

STRICT_INPUT = ConfigDict(extra="forbid", str_strip_whitespace=True)


class EventBase(BaseModel):
    """Fields shared by event input and output."""

    title: str = Field(min_length=1, max_length=200)
    description: str | None = Field(default=None, max_length=2000)
    date: AwareDatetime
    location: str = Field(min_length=1, max_length=200)
    max_capacity: int = Field(gt=0)


EVENT_EXAMPLE = {
    "title": "PyCon Meetup",
    "description": "Monthly Python talks.",
    "date": "2027-03-14T18:00:00+00:00",
    "location": "Lahore",
    "max_capacity": 50,
}


class EventCreate(EventBase):
    """Body for POST /events."""

    model_config = STRICT_INPUT | {"json_schema_extra": {"examples": [EVENT_EXAMPLE]}}


class EventUpdate(EventBase):
    """Body for PUT /events/{id}: a full replacement, so every field is required."""

    model_config = STRICT_INPUT | {"json_schema_extra": {"examples": [EVENT_EXAMPLE]}}


class EventResponse(EventBase):
    """An event as returned by the API."""

    model_config = ConfigDict(from_attributes=True)
    id: int


class RegistrationCreate(BaseModel):
    """Body for POST /events/{id}/registrations."""

    model_config = STRICT_INPUT | {
        "json_schema_extra": {"examples": [{"name": "Ana Khan", "email": "ana@example.com"}]}
    }
    name: str = Field(min_length=1, max_length=120)
    email: EmailStr


class RegistrationResponse(BaseModel):
    """A registration as returned by the API."""

    model_config = ConfigDict(from_attributes=True)
    id: int
    event_id: int
    name: str
    email: EmailStr


class ErrorResponse(BaseModel):
    """The one error shape every 404/409 uses, matching FastAPI's own `detail`."""

    detail: str
```

`EmailStr` needs Pydantic's email extra. Normalise email case in the service (`email.lower()`) so the unique constraint sees one form.

## `services.py` — rules, transactions, race safety

```python
"""Business logic and database operations. Framework-free: raises domain errors."""
from collections.abc import Sequence

from sqlalchemy import func, select
from sqlalchemy.exc import IntegrityError
from sqlalchemy.orm import Session

import schemas
from models import Event, Registration


class NotFoundError(Exception):
    """The requested resource does not exist (mapped to 404)."""


class ConflictError(Exception):
    """The request breaks a business rule (mapped to 409)."""


def get_event_or_raise(db: Session, event_id: int, *, lock: bool = False) -> Event:
    """Return the event or raise NotFoundError. `lock` takes a row lock for the transaction."""
    event = db.get(Event, event_id, with_for_update=lock)
    if event is None:
        raise NotFoundError(f"Event {event_id} not found")
    return event


def _registration_count(db: Session, event_id: int) -> int:
    return db.scalar(select(func.count()).where(Registration.event_id == event_id)) or 0


def create_event(db: Session, data: schemas.EventCreate) -> Event:
    """Insert a new event; the schema has already validated every field."""
    event = Event(**data.model_dump())
    db.add(event)
    db.commit()
    return event


def list_events(db: Session) -> Sequence[Event]:
    """Return all events, soonest first."""
    return db.scalars(select(Event).order_by(Event.date)).all()


def update_event(db: Session, event_id: int, data: schemas.EventUpdate) -> Event:
    """Replace an event. Capacity may not drop below current registrations."""
    event = get_event_or_raise(db, event_id, lock=True)
    taken = _registration_count(db, event_id)
    if data.max_capacity < taken:
        db.rollback()
        raise ConflictError(f"max_capacity cannot be below the {taken} existing registrations")
    for field, value in data.model_dump().items():
        setattr(event, field, value)
    db.commit()
    return event


def delete_event(db: Session, event_id: int) -> None:
    """Delete an event; the FK cascade removes its registrations."""
    db.delete(get_event_or_raise(db, event_id))
    db.commit()


def register_for_event(db: Session, event_id: int, data: schemas.RegistrationCreate) -> Registration:
    """Register an attendee: 404 if no event, 409 if duplicate or full.

    The event row is locked so two concurrent requests cannot both take the
    last seat; the unique constraint backs the duplicate check under races.
    """
    event = get_event_or_raise(db, event_id, lock=True)
    email = data.email.lower()
    duplicate = db.scalar(
        select(Registration.id).where(Registration.event_id == event_id, Registration.email == email)
    )
    if duplicate is not None:
        db.rollback()
        raise ConflictError(f"{email} is already registered for this event")
    if _registration_count(db, event_id) >= event.max_capacity:
        db.rollback()
        raise ConflictError("Event is full")
    registration = Registration(event_id=event_id, name=data.name, email=email)
    db.add(registration)
    try:
        db.commit()
    except IntegrityError:
        db.rollback()
        raise ConflictError(f"{email} is already registered for this event") from None
    return registration


def list_registrations(db: Session, event_id: int) -> Sequence[Registration]:
    """Return an event's registrations; 404 if the event does not exist."""
    get_event_or_raise(db, event_id)
    return db.scalars(
        select(Registration).where(Registration.event_id == event_id).order_by(Registration.id)
    ).all()


def delete_registration(db: Session, registration_id: int) -> None:
    """Cancel one registration, freeing its seat; 404 if it does not exist."""
    registration = db.get(Registration, registration_id)
    if registration is None:
        raise NotFoundError(f"Registration {registration_id} not found")
    db.delete(registration)
    db.commit()
```

## `main.py` — thin routes, one error mapping, documented

```python
"""API endpoints and application entry point. Routes parse, delegate, return."""
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager

from fastapi import FastAPI, Request, status
from fastapi.responses import JSONResponse

import schemas
import services
from db import SessionDep


@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    """Startup/shutdown hook. Schema is owned by Alembic migrations, not create_all."""
    yield


app = FastAPI(
    title="Event Registration API",
    version="1.0.0",
    description="Create events and manage attendee registrations.",
    lifespan=lifespan,
    openapi_tags=[
        {"name": "events", "description": "Create, read, replace, and delete events."},
        {"name": "registrations", "description": "Register attendees and cancel registrations."},
    ],
)

NOT_FOUND = {404: {"model": schemas.ErrorResponse, "description": "Resource not found"}}
CONFLICT = {409: {"model": schemas.ErrorResponse, "description": "Business rule conflict"}}


@app.exception_handler(services.NotFoundError)
async def not_found_handler(_: Request, exc: services.NotFoundError) -> JSONResponse:
    """Map NotFoundError to 404 with the shared {"detail"} shape."""
    return JSONResponse(status_code=status.HTTP_404_NOT_FOUND, content={"detail": str(exc)})


@app.exception_handler(services.ConflictError)
async def conflict_handler(_: Request, exc: services.ConflictError) -> JSONResponse:
    """Map ConflictError to 409 with the shared {"detail"} shape."""
    return JSONResponse(status_code=status.HTTP_409_CONFLICT, content={"detail": str(exc)})


@app.post("/events", response_model=schemas.EventResponse, status_code=status.HTTP_201_CREATED,
          tags=["events"], summary="Create an event")
def create_event(data: schemas.EventCreate, db: SessionDep):
    """Create an event. Title must be non-empty and capacity greater than zero."""
    return services.create_event(db, data)


@app.get("/events", response_model=list[schemas.EventResponse], tags=["events"],
         summary="List events")
def list_events(db: SessionDep):
    """List all events, soonest first."""
    return services.list_events(db)


@app.get("/events/{event_id}", response_model=schemas.EventResponse, responses=NOT_FOUND,
         tags=["events"], summary="Get one event")
def get_event(event_id: int, db: SessionDep):
    """Return one event by id."""
    return services.get_event_or_raise(db, event_id)


@app.put("/events/{event_id}", response_model=schemas.EventResponse,
         responses=NOT_FOUND | CONFLICT, tags=["events"], summary="Replace an event")
def update_event(event_id: int, data: schemas.EventUpdate, db: SessionDep):
    """Replace every field of an event. Capacity cannot drop below current registrations."""
    return services.update_event(db, event_id, data)


@app.delete("/events/{event_id}", status_code=status.HTTP_204_NO_CONTENT, responses=NOT_FOUND,
            tags=["events"], summary="Delete an event")
def delete_event(event_id: int, db: SessionDep) -> None:
    """Delete an event and its registrations."""
    services.delete_event(db, event_id)


@app.post("/events/{event_id}/registrations", response_model=schemas.RegistrationResponse,
          status_code=status.HTTP_201_CREATED, responses=NOT_FOUND | CONFLICT,
          tags=["registrations"], summary="Register for an event")
def register(event_id: int, data: schemas.RegistrationCreate, db: SessionDep):
    """Register an attendee. Refused if already registered or the event is full."""
    return services.register_for_event(db, event_id, data)


@app.get("/events/{event_id}/registrations", response_model=list[schemas.RegistrationResponse],
         responses=NOT_FOUND, tags=["registrations"], summary="List an event's registrations")
def list_registrations(event_id: int, db: SessionDep):
    """List registrations for one event."""
    return services.list_registrations(db, event_id)


@app.delete("/registrations/{registration_id}", status_code=status.HTTP_204_NO_CONTENT,
            responses=NOT_FOUND, tags=["registrations"], summary="Cancel a registration")
def delete_registration(registration_id: int, db: SessionDep) -> None:
    """Cancel one registration, freeing its seat."""
    services.delete_registration(db, registration_id)
```

## Tests — one per scenario, real database

- `tests/conftest.py`: a session bound to a PostgreSQL test database inside an outer transaction that is rolled back after each test; `app.dependency_overrides[get_db]` yields it; `TestClient(app)` drives HTTP.
- One test per scenario row above, named after it, including every 404, 409, and 422 path (empty title, `max_capacity: 0`, missing field, unknown field, invalid email).
- A concurrency test for "last seat" (two threads registering for a capacity-1 event, exactly one 201) proves the row lock is there. It needs separate connections, so run it outside the rolled-back fixture.

## How this maps to M1–M8

| Item | Where it is satisfied |
|---|---|
| M1 Architecture | Five modules, one-way imports; routes are one service call each |
| M2 Event CRUD | `main.py` event routes + `services.py` event functions; fields per `models.Event` |
| M3 Registrations | Nested POST/GET under the event; DELETE by registration id |
| M4 Business rules | `register_for_event`: 404 → duplicate 409 → full 409; row lock + unique constraint |
| M5 Validation | `STRICT_INPUT`, `min_length=1`, `gt=0`, `AwareDatetime`, `EmailStr`; separate Create/Update/Response |
| M6 Errors | 201/200/204 set per route; domain errors → 404/409 `{"detail"}`; 422 from FastAPI |
| M7 Docs | `openapi_tags`, `summary` + docstring descriptions, `response_model`, examples, documented 404/409 |
| M8 Quality | Module/class/function docstrings, comments on non-obvious choices, `get_event_or_raise` reused, typed throughout |
