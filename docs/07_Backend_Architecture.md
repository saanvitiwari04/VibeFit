# Backend Architecture

**Version:** 1.0.0
**Author:** VibeFit Backend Engineering Team
**Status:** Active
**Last Updated:** 2026-07-03

**Purpose:** Define the internal architecture of VibeFit's backend services: module structure, domain boundaries, coding conventions, and inter-service contracts.

---

## 1. Domain-Driven Boundaries

Backend services are organized around bounded contexts that map directly to the service inventory in `03_System_Architecture.md`. Each service owns its data exclusively — no service reads another's database directly; all cross-domain access happens via API calls or published events.

```mermaid
graph TB
    subgraph Identity Context
        Auth[Auth Service]
        UserProfile[User & Profile Service]
    end
    subgraph Wardrobe Context
        Wardrobe[Wardrobe Service]
    end
    subgraph Styling Context
        Reco[Recommendation Service]
        Chat[Stylist Chat Service]
    end
    subgraph Commerce Context
        Marketplace[Marketplace Service]
    end
    subgraph Discovery Context
        Feed[Feed Service]
        Search[Search Service]
    end
    subgraph Engagement Context
        Notification[Notification Service]
    end

    Wardrobe -.API.-> UserProfile
    Reco -.API.-> Wardrobe
    Reco -.API.-> UserProfile
    Chat -.API.-> Reco
    Chat -.API.-> Wardrobe
    Marketplace -.event.-> Notification
    Feed -.event.-> Search
```

---

## 2. Service Internal Layering (NestJS Services)

Each NestJS service follows a consistent layered structure:

```
services/wardrobe/
├── src/
│   ├── modules/
│   │   ├── items/
│   │   │   ├── items.controller.ts     # HTTP layer — request/response, DTO validation
│   │   │   ├── items.service.ts        # Application/business logic
│   │   │   ├── items.repository.ts     # Data access layer (Prisma/TypeORM)
│   │   │   ├── dto/                    # Request/response DTOs (class-validator)
│   │   │   └── events/                 # Published/consumed domain events
│   │   └── closet-insights/
│   ├── common/
│   │   ├── guards/                     # AuthGuard, RolesGuard
│   │   ├── interceptors/               # Logging, tracing, response transform
│   │   ├── filters/                    # Global exception filter → standard error envelope
│   │   └── pipes/                      # Validation pipes
│   ├── config/
│   └── main.ts
├── test/
└── Dockerfile
```

**Layering rules:**
- Controllers never contain business logic — only request parsing, DTO validation, and delegation.
- Services never access the database directly — always through a repository interface, enabling test doubles.
- Cross-cutting concerns (auth, logging, tracing) are implemented as guards/interceptors, not duplicated per-endpoint.

---

## 3. Python AI Service Layering (FastAPI)

```
ai-services/recommendation/
├── app/
│   ├── api/
│   │   └── v1/routes.py            # FastAPI routers
│   ├── domain/
│   │   ├── ranking.py               # Core recommendation ranking logic
│   │   └── rationale_generator.py
│   ├── infra/
│   │   ├── vector_store.py          # pgvector/Pinecone client
│   │   ├── cache.py                 # Redis client
│   │   └── model_registry.py        # Model version resolution
│   ├── schemas/                     # Pydantic request/response models
│   └── main.py
├── tests/
└── Dockerfile
```

Full AI-specific architecture (model serving, training pipeline) is documented in `08_AI_Architecture.md`.

---

## 4. API Layer Conventions

- **DTO Validation:** All inbound requests validated via `class-validator` (NestJS) / Pydantic (FastAPI) before reaching business logic; invalid requests short-circuit with `VALIDATION_ERROR` (see `05_API_Specification.md` §2.1).
- **Global Exception Filter:** Transforms all thrown exceptions (domain errors, DB errors, unexpected errors) into the standard error envelope; unexpected errors are logged with full stack trace but return a sanitized message to the client.
- **Idempotency:** Write endpoints implement idempotency-key checking via a Redis-backed dedup store (24h TTL), per `05_API_Specification.md` §1.
- **Authorization:** Enforced via a `RolesGuard`/dependency that checks resource ownership (e.g., a wardrobe item's `user_id` must match the authenticated principal) before allowing mutation — never trust client-supplied IDs without ownership verification.

---

## 5. Event-Driven Backbone

| Event | Producer | Consumers | Purpose |
|---|---|---|---|
| `wardrobe.item.uploaded` | Wardrobe Service | Vision Service | Trigger auto-tagging pipeline |
| `wardrobe.item.tagged` | Vision Service | Wardrobe Service, Recommendation Service | Update item record, invalidate reco cache |
| `wardrobe.item.worn` | Wardrobe Service | Analytics Pipeline | Wear-history tracking for closet insights |
| `outfit.rated` | Recommendation/Wardrobe | Recommendation Service (training pipeline), Analytics | Personalization feedback loop |
| `tryon.session.requested` | Try-On Service (API) | Try-On Worker | Async render job |
| `tryon.session.completed` | Try-On Worker | Notification Service, Client (via push/poll) | Notify render ready |
| `order.paid` | Marketplace Service | Notification Service, Designer Payout Job | Order fulfillment kickoff |
| `user.account.deletion_requested` | User Service | All services (fan-out) | Cascade data erasure per `12_Security_Architecture.md` |

All events carry a standard envelope: `{ event_id, event_type, occurred_at, trace_id, payload }`, published to Kafka topics namespaced per domain (`wardrobe.*`, `marketplace.*`, etc.) with schema validation (Avro/JSON Schema) enforced via a schema registry to prevent breaking consumers.

---

## 6. Background Workers

| Worker Pool | Responsibility | Trigger |
|---|---|---|
| Vision Processing Workers | Auto-tagging, background removal | `wardrobe.item.uploaded` |
| Try-On Render Workers | GPU-backed garment compositing | `tryon.session.requested` |
| Notification Dispatch Workers | Push/email/SMS fan-out | Various domain events |
| Analytics Ingestion Workers | Write behavioral events to data lake | All rating/feedback/wear events |
| Payout Reconciliation Job | Nightly batch computing designer payouts | Scheduled (cron) |
| Wishlist Price-Watch Job | Poll retail partner prices, trigger notifications | Scheduled (hourly) |

---

## 7. Inter-Service Communication Contracts

- Internal service-to-service calls use **gRPC** with Protobuf-defined contracts stored in a shared `proto/` package, versioned alongside services to guarantee compile-time contract safety.
- Service discovery via Kubernetes DNS + service mesh (Istio) sidecar for mTLS between services (see `12_Security_Architecture.md`).
- All inter-service calls carry the originating `trace_id` and `user_id` (as an opaque claim) for observability and authorization propagation.

---

## 8. Configuration Management

- Environment-specific configuration loaded via a typed config module (validated at boot; service fails fast if required config is missing).
- Secrets (DB credentials, API keys, signing keys) injected via the secrets manager (see `12_Security_Architecture.md`) — never via plain environment variables in source-controlled files.
- Feature flags resolved via a dedicated flag service SDK, queried per-request with local caching (30s TTL) to avoid latency overhead.

---

## 9. Error Handling Philosophy

- **Fail fast on programmer errors** (invalid config, contract violations) — surfaced loudly in CI/staging.
- **Fail gracefully on operational errors** (downstream timeout, transient DB issue) — retried with backoff, circuit-broken if persistent, and surfaced to the client as `SERVICE_DEGRADED` with a fallback where product requirements demand it (AI services).
- **Never swallow errors silently** — all caught exceptions are logged with context; a metric counter is incremented per error type for SLO tracking.

---

## 10. Backend Testing Conventions

Covered fully in `14_Testing_Strategy.md`; backend-specific notes:

- Repository layer tested against a real (containerized) PostgreSQL instance in CI, not mocks, to catch query-level issues.
- Service layer tested with repository test doubles for fast unit coverage.
- Contract tests (Pact or equivalent) validate gRPC/REST contracts between services to catch breaking changes before deployment.

---

*Previous: [`06_Frontend_Architecture.md`](06_Frontend_Architecture.md) · Next: [`08_AI_Architecture.md`](08_AI_Architecture.md)*
