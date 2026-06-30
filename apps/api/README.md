# @medilink/api — Backend Application

## Purpose

The API application is the backend service for MediLink OS. It provides RESTful endpoints for all domain operations, AI inference orchestration, real-time event dispatch, background job scheduling, and third-party integration.

## Future Contents

- `src/api/` — FastAPI route handlers organized by domain.
- `src/core/` — Application configuration, middleware, dependency injection.
- `src/domains/` — Domain-specific business logic (auth, patient, clinical, pharmacy, lab, billing, communication, ward, staff, audit, metrics).
- `src/infra/` — Database, cache, and external service clients.
- `src/ai/` — AI service layer, prompt management, model routing, caching.
- `src/lib/` — Shared utilities and helpers.

## Ownership

Backend team.

## Tech Stack

FastAPI, Python, PostgreSQL, Redis, Pydantic, Groq, OpenAI, Anthropic, Twilio, Pusher, Sentry.
