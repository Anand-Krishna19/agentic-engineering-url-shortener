# Agentic URL Shortener

A governed URL-shortening prototype built with TypeScript, Fastify, PostgreSQL, and Redis. It combines a URL-shortener application plane with a stateful orchestration design for requirements, approvals, policy evaluation, evidence, and release-readiness workflows.

> **Implementation status:** the core short-link flows and orchestration foundation are implemented, but the project is not currently release-ready. The final engineering assessment, feature specification, ADRs, and test evidence document remaining gaps.

## Features

- Create normalized short links through `POST /v1/links`
- Redirect to valid, unexpired destinations through `GET /{short_code}`
- Return `410` for expired links and structured problem responses for failures
- Generate cryptographically random, case-sensitive, 7-character base62 codes
- Retry short-code collisions with a bounded 3-attempt limit
- Use PostgreSQL transactions for idempotent link creation
- Capture redirects and fail analytics captures safely
- Reject unsafe destinations, including private, loopback, link-local, and service-local targets
- Enforce human approval gates and audit state transitions in the orchestration model
- Provide liveness, readiness, and metrics health endpoints

## Technology

- Node.js 20+
- TypeScript
- Fastify
- PostgreSQL 16
- Redis 7
- Vitest
- Docker Compose

## Prerequisites

- Node.js 20 or later
- npm
- Docker with the Compose plugin

## Local Setup

1. Install dependencies:

   ```bash
   npm ci
   ```

2. Create the local environment file:

   ```bash
   cp .env.example .env
   ```

3. Replace the placeholder passwords in `.env`. The file is ignored by Git.

4. Start PostgreSQL and Redis:

   ```bash
   docker compose up -d
   docker compose ps
   ```

PostgreSQL listens only on `127.0.0.1:5432`, and Redis listens only on `127.0.0.1:6379`. Redis is configured as an ephemeral cache without snapshots or append-only persistence.

## Validation

Run all lint, type-check, and test checks:

```bash
npm run verify
```

Run an individual check:

```bash
npm run lint
npm run typecheck
npm test
```

The database-backed tests require Docker. The Compose configuration initializes PostgreSQL on first start of an empty data volume.

## API

### Operations

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/healthz` | Liveness check |
| `GET` | `/readyz` | Readiness check |
| `GET` | `/metrics` | Prometheus-compatible metrics output; currently a stub |

### Short links

Create a link:

```bash
curl --request POST http://127.0.0.1:8080/v1/links \
  --header 'Content-Type: application/json' \
  --header 'Idempotency-Key: create-example-001' \
  --data '{
    "url": "https://example.com/article",
    "expires_at": "2027-03-31T23:59:59Z"
  }'
```

Resolve a link:

```bash
curl --include http://127.0.0.1:8080/<short_code>
```

A successful redirect uses HTTP `302` with `Location` and `Cache-Control: no-store`. Invalid URLs, unsafe destinations, expired links, and persistence failures use stable problem-response reasons.

The server entry point in `src/server.ts` is currently the local start implementation. It binds to `127.0.0.1:8080` by default. A package-level `npm start` command and the planned control-plane CLI are not yet implemented.

## Architecture

The application plane separates HTTP adapters, application handlers and services, domain logic, and persistence adapters:

```text
src/
  shortener/
    adapters/    Fastify and PostgreSQL adapters
    app/         Application handlers and services
    domain/      URL, code, expiry, analytics, and idempotency logic
  orchestrator/
    engine/      Dependency graph and workflow state machine
    gates/       Human approval gate
    persistence/ Audit chain and run store
    reliability/ Retries and compensation ledger
  kernel/
    clock/       Wall-clock and simulated-clock ports
    db/          PostgreSQL connection infrastructure
```

Key design decisions are recorded in `docs/adr/`. The approved feature specification and implementation plan are in `specs/001-agentic-url-shortener/`.

## Documentation

- [Setup and implementation status](docs/setup.md)
- [Architecture decision records](docs/adr/README.md)
- [Feature specification](specs/001-agentic-url-shortener/spec.md)
- [Implementation plan](specs/001-agentic-url-shortener/plan.md)
- [API contracts](specs/001-agentic-url-shortener/contracts/README.md)
- [Final engineering summary](docs/assessment/final-engineering-summary.md)
- [Reviewer navigation guide](docs/assessment/reviewer-navigation-guide.md)

## Current Limitations

The final assessment records the release-readiness blockers:

- The `/metrics` endpoint is a stub without collectors.
- Full retry/backoff behavior, rate limiting, and the statistics endpoint still need completed implementation and executed tests.
- The policy engine, dynamic replanning, compensation workflows, and complete control-plane CLI remain partial or planned.
- Some scenario implementations and release-evidence outputs are incomplete.

See `docs/assessment/final-engineering-summary.md` for the complete status and known gaps.

## License

No license is currently declared in this repository.
