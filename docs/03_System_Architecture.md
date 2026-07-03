# System Architecture

**Version:** 1.0.0
**Author:** VibeFit Principal Architecture Team
**Status:** Active
**Last Updated:** 2026-07-03

**Purpose:** Describe the high-level system architecture, service topology, communication patterns, and key architectural decisions underpinning VibeFit.

---

## 1. Architectural Style

VibeFit adopts a **modular microservices architecture** organized around business domains (domain-driven design), with a clear separation between:

- **Core Platform Services** (CRUD-heavy, transactional): Auth, User, Wardrobe, Marketplace, Notifications.
- **AI/ML Services** (compute-heavy, model-serving): Recommendation Engine, Vision/Tagging, Color/Body Analysis, Try-On Generation, Stylist Chat.
- **Edge/Client Layer**: Mobile app, Web app, CDN.

This separation allows independent scaling (AI services are GPU-bound and bursty; core services are CPU/IO-bound and steady) and independent deployment cadence.

---

## 2. High-Level Architecture Diagram

```mermaid
graph TB
    subgraph Clients
        iOS[iOS App]
        Android[Android App]
        Web[Web App - Next.js]
    end

    subgraph Edge
        CDN[CDN]
        WAF[WAF / DDoS Protection]
        GW[API Gateway<br/>AuthN, Rate Limiting, Routing]
    end

    subgraph CorePlatform[Core Platform Services - NestJS]
        Auth[Auth Service]
        UserProfile[User & Profile Service]
        Wardrobe[Wardrobe Service]
        Marketplace[Marketplace Service]
        Notification[Notification Service]
        Search[Search Service]
        Feed[Feed Service]
    end

    subgraph AIServices[AI Services - Python/FastAPI]
        Reco[Recommendation Engine]
        Vision[Vision & Auto-Tagging]
        ColorBody[Color & Body Analysis]
        TryOn[Virtual Try-On Generator]
        Chat[Stylist Chat Agent]
    end

    subgraph AsyncLayer[Async Processing]
        Queue[(Kafka / SQS)]
        Workers[Background Workers]
    end

    subgraph DataStores[Data Stores]
        PG[(PostgreSQL - Primary OLTP)]
        Vec[(Vector DB - pgvector/Pinecone)]
        Cache[(Redis)]
        Obj[(Object Storage - S3)]
        Idx[(Search Index - OpenSearch)]
    end

    subgraph ExternalIntegrations
        Weather[Weather API]
        Payments[Payment Processor]
        RetailPartners[Retail Partner APIs]
        PushProviders[Push/Email/SMS Providers]
    end

    iOS --> CDN
    Android --> CDN
    Web --> CDN
    CDN --> WAF --> GW

    GW --> Auth
    GW --> UserProfile
    GW --> Wardrobe
    GW --> Marketplace
    GW --> Notification
    GW --> Search
    GW --> Feed
    GW --> Reco
    GW --> Chat
    GW --> TryOn

    Wardrobe --> Vision
    UserProfile --> ColorBody
    Reco --> Vec
    Chat --> Vec
    Chat --> Reco
    Chat --> Wardrobe

    Wardrobe --> Queue
    TryOn --> Queue
    Vision --> Queue
    Queue --> Workers
    Workers --> Obj
    Workers --> PG

    Auth --> PG
    UserProfile --> PG
    Wardrobe --> PG
    Marketplace --> PG
    Marketplace --> Payments
    Feed --> Idx
    Search --> Idx
    UserProfile --> Cache
    Reco --> Cache

    Wardrobe --> Obj
    TryOn --> Obj
    ColorBody --> Obj

    Reco --> Weather
    Marketplace --> RetailPartners
    Notification --> PushProviders
```

---

## 3. Service Inventory

| Service | Responsibility | Data Owned | Tech |
|---|---|---|---|
| Auth Service | Registration, login, tokens, MFA, session management | Credentials, sessions | NestJS + PostgreSQL |
| User & Profile Service | Profile, Style Profile, Settings | Profiles, preferences | NestJS + PostgreSQL |
| Wardrobe Service | Digital Wardrobe CRUD, Closet Management logic | Wardrobe items, wear history | NestJS + PostgreSQL + S3 |
| Recommendation Service | Outfit recommendation, ranking | Recommendation cache, embeddings | Python/FastAPI + pgvector + Redis |
| Vision & Auto-Tagging Service | Garment detection, tagging, background removal | Model artifacts (stateless) | Python/FastAPI + GPU |
| Color & Body Analysis Service | Color season, body shape classification | Analysis results (linked to Profile) | Python/FastAPI + GPU |
| Virtual Try-On Service | Avatar rendering, garment compositing | Render cache | Python/FastAPI + GPU + S3 |
| Stylist Chat Service | Conversational agent orchestration | Chat transcripts (retention-limited) | Python/FastAPI + LLM orchestration |
| Feed Service | Personalized content ranking | Feed interaction events | NestJS + OpenSearch |
| Search Service | Cross-domain search | Search indices | NestJS + OpenSearch |
| Marketplace Service | Listings, orders, payouts | Listings, orders, transactions | NestJS + PostgreSQL |
| Notification Service | Push/email/SMS orchestration | Notification preferences, delivery logs | NestJS + Queue |

---

## 4. Communication Patterns

- **Synchronous (REST/gRPC)**: Client-facing requests via API Gateway to core services; internal service-to-service calls for request/response needs (e.g., Wardrobe → Vision for real-time tagging preview) use gRPC for lower latency.
- **Asynchronous (Event-driven)**: Non-blocking, long-running, or fan-out operations (image processing pipelines, notification dispatch, analytics events, try-on rendering jobs) use Kafka/SQS with a Background Worker pool.
- **Event Sourcing (selective)**: Wardrobe wear-history and recommendation-feedback events are appended to an event log (in addition to relational state) to support the AI training pipeline described in `08_AI_Architecture.md`.

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant Wardrobe
    participant Queue
    participant Vision
    participant Storage

    Client->>Gateway: POST /wardrobe/items (image)
    Gateway->>Wardrobe: Create item (status=processing)
    Wardrobe->>Storage: Store raw image
    Wardrobe->>Queue: Publish ImageUploaded event
    Wardrobe-->>Client: 202 Accepted (item id, status=processing)
    Queue->>Vision: Consume ImageUploaded
    Vision->>Vision: Detect, tag, remove background
    Vision->>Storage: Store processed thumbnail
    Vision->>Queue: Publish ItemTagged event
    Queue->>Wardrobe: Consume ItemTagged
    Wardrobe->>Wardrobe: Update item (status=ready, tags)
    Wardrobe-->>Client: Push notification / poll returns ready
```

---

## 5. API Gateway Responsibilities

- Centralized authentication (JWT validation) and authorization delegation.
- Rate limiting per user/IP/API key tier.
- Request routing and load balancing to backend services.
- Request/response logging and trace-ID injection.
- Protocol translation (REST for clients; internal gRPC where applicable).

---

## 6. Data Flow: AI-Driven Recommendation Request

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant RecoSvc as Recommendation Service
    participant Cache as Redis
    participant VecDB as Vector DB
    participant Wardrobe
    participant WeatherAPI

    Client->>Gateway: GET /recommendations/daily
    Gateway->>RecoSvc: Forward request (userId, context)
    RecoSvc->>Cache: Check cached recommendation
    alt Cache hit and fresh
        Cache-->>RecoSvc: Cached result
    else Cache miss
        RecoSvc->>Wardrobe: Fetch wardrobe inventory
        RecoSvc->>WeatherAPI: Fetch current weather
        RecoSvc->>VecDB: Query style-embedding similarity
        RecoSvc->>RecoSvc: Rank & compose outfits + rationale
        RecoSvc->>Cache: Store result (TTL 6h or invalidate on wardrobe change)
    end
    RecoSvc-->>Gateway: Recommendations
    Gateway-->>Client: Recommendations
```

---

## 7. Environments

| Environment | Purpose | Data | Access |
|---|---|---|---|
| Local | Developer machines | Synthetic/mock | Engineers |
| Development | Shared integration testing | Synthetic | Engineers, QA |
| Staging | Pre-production validation, mirrors prod topology | Anonymized/sampled | Engineers, QA, Product |
| Production | Live user traffic | Real | Restricted (see `12_Security_Architecture.md`) |

Full CI/CD and environment promotion flow is documented in `13_Deployment.md`.

---

## 8. Scaling Path

| Stage | MAU | Architectural Adjustments |
|---|---|---|
| Launch | ≤ 100K | Single-region deployment, managed Postgres, shared GPU pool for AI |
| Growth | 100K – 1M | Read replicas, dedicated GPU node pools per AI service, CDN edge expansion |
| Scale | 1M – 5M | Database sharding for Wardrobe/Marketplace by user-hash, regional API Gateway deployments |
| Global Scale | 5M – 20M+ | Multi-region active-active core services, regional data residency compliance, dedicated model-serving fleets per region |

---

## 9. Key Architectural Decisions (ADR Summary)

| ID | Decision | Rationale |
|---|---|---|
| ADR-001 | Separate core services (NestJS) from AI services (Python/FastAPI) | Different scaling profiles, language ecosystems (ML tooling in Python) |
| ADR-002 | Use event-driven pipeline for image processing | Avoids blocking client on GPU-bound vision inference |
| ADR-003 | Use pgvector initially over dedicated vector DB | Reduces operational surface at launch; migration path to Pinecone documented if latency/scale demands it |
| ADR-004 | API Gateway as single ingress point | Centralizes cross-cutting concerns (auth, rate limit, observability) |
| ADR-005 | Graceful degradation for all AI-dependent features | Product requirement NFR-AVAIL-001; core app must remain usable if AI services degrade |

---

## 10. Failure Domains & Resilience

- Each service is deployed with independent health checks, circuit breakers (via service mesh, e.g., Istio/Linkerd), and bulkheading to prevent cascading failures.
- AI services are treated as **non-critical-path dependencies** from the perspective of core services: Wardrobe CRUD works even if Vision tagging is down (items simply remain "untagged" until reprocessed).
- Retry policies use exponential backoff with jitter; idempotency keys required on all write endpoints to safely support retries.

---

*Previous: [`02_TRD_Technical_Requirements.md`](02_TRD_Technical_Requirements.md) · Next: [`04_Database_Design.md`](04_Database_Design.md)*
