# VibeFit

**Version:** 1.0.0
**Author:** VibeFit Product & Engineering Team
**Status:** Active Development
**Last Updated:** 2026-07-03

**Purpose:** This README serves as the entry point to the complete VibeFit product and engineering documentation set. It orients new contributors, stakeholders, and engineers to the product vision, documentation structure, and how to navigate the repository.

---

## 1. What is VibeFit?

VibeFit is an AI-powered fashion platform designed to make styling **intelligent, personalized, and accessible**. Unlike traditional shopping applications that optimize for browsing and conversion, VibeFit optimizes for **self-understanding** — helping users learn what suits them, organize what they already own, visualize outfits before committing to them, and discover clothing that fits their identity rather than a trending feed.

> **Core philosophy:** *"Fashion should be personalized — not overwhelming."*

VibeFit is built for:

| Segment | Primary Need |
|---|---|
| Students | Affordable, versatile styling on a budget |
| Young professionals | Building a capsule wardrobe, workwear guidance |
| Fashion enthusiasts | Deep customization, trend exploration, moodboards |
| Online shoppers | Reducing purchase regret via try-on and fit guidance |
| Content creators | OOTD generation, shareable looks, aesthetic consistency |
| Designers | Marketplace visibility, audience discovery |

The product experience is intentionally **premium, minimal, modern, and luxurious** — closer to a boutique styling atelier than a marketplace app.

---

## 2. Documentation Map

All documentation lives under `docs/`. Documents are numbered in the recommended reading order, from product intent through to operational concerns.

```
vibefit/
├── README.md                              ← You are here
└── docs/
    ├── 00_Product_Vision.md               Product mission, philosophy, positioning
    ├── 01_PRD_Product_Requirements.md     Full functional requirements, user stories
    ├── 02_TRD_Technical_Requirements.md   Non-functional requirements, constraints
    ├── 03_System_Architecture.md          High-level system design, service topology
    ├── 04_Database_Design.md              Schema, ERDs, data modeling
    ├── 05_API_Specification.md            REST/GraphQL contracts, endpoints
    ├── 06_Frontend_Architecture.md        Mobile + web app architecture
    ├── 07_Backend_Architecture.md         Service architecture, domain boundaries
    ├── 08_AI_Architecture.md              ML/AI systems: styling, vision, chat
    ├── 09_UI_UX_Guidelines.md             Interaction design principles
    ├── 10_Design_System.md                Tokens, components, visual language
    ├── 11_User_Flows.md                   End-to-end user journeys
    ├── 12_Security_Architecture.md        Threat model, auth, data protection
    ├── 13_Deployment.md                   Infra, CI/CD, environments
    ├── 14_Testing_Strategy.md             Test pyramid, QA process
    ├── 15_Performance.md                  Performance budgets, optimization
    ├── 16_Accessibility.md                WCAG 2.2 AA compliance plan
    ├── 17_Roadmap.md                      Phased delivery plan
    ├── 18_Project_Structure.md            Repository & folder conventions
    ├── 19_Contributing.md                 Contribution guidelines
    └── Glossary.md                        Shared vocabulary
```

---

## 3. Documentation Reading Paths

Different roles should enter the documentation at different points:

```mermaid
flowchart LR
    subgraph Product
        A[00_Product_Vision] --> B[01_PRD]
        B --> L[11_User_Flows]
    end

    subgraph Design
        L --> I[09_UI_UX_Guidelines]
        I --> J[10_Design_System]
    end

    subgraph Engineering
        B --> C[02_TRD]
        C --> D[03_System_Architecture]
        D --> E[04_Database_Design]
        D --> F[05_API_Specification]
        D --> G[06_Frontend_Architecture]
        D --> H[07_Backend_Architecture]
        D --> K[08_AI_Architecture]
    end

    subgraph Operations
        D --> M[12_Security_Architecture]
        M --> N[13_Deployment]
        N --> O[14_Testing_Strategy]
        O --> P[15_Performance]
        P --> Q[16_Accessibility]
    end

    subgraph Planning
        Q --> R[17_Roadmap]
        R --> S[18_Project_Structure]
        S --> T[19_Contributing]
    end
```

**Recommended paths:**

- **New Engineer Onboarding:** `00 → 01 → 02 → 03 → 18 → 19` then the module doc relevant to your team (`06`, `07`, or `08`).
- **New Designer Onboarding:** `00 → 01 → 11 → 09 → 10`.
- **Security Review:** `02 → 03 → 04 → 05 → 12`.
- **Investor / Stakeholder Overview:** `00 → 01 → 17`.

---

## 4. Product Snapshot

### 4.1 Feature Inventory

VibeFit ships the following core feature set (detailed specifications in `01_PRD_Product_Requirements.md`):

**AI & Styling Intelligence**
- AI Fashion Stylist & AI Outfit Recommendation Engine
- AI Personal Stylist Chat (conversational styling assistant)
- AI Color Analysis (seasonal palette analysis)
- Body Shape Analysis
- Outfit Rating (AI-scored + community-scored)

**Wardrobe & Closet**
- AI Closet Management
- Digital Wardrobe (catalogued owned garments)
- Virtual Try-On
- Avatar Creation

**Discovery & Planning**
- Occasion-based Outfit Suggestions
- Weather-aware Outfit Suggestions
- Travel Packing Assistant
- Daily Outfit Suggestions
- OOTD (Outfit of the Day) Generator
- Fashion Inspiration Feed
- Fashion Moodboards

**Personalization**
- Style Quiz
- Style Profile
- Wishlist
- Saved Looks

**Commerce & Community**
- Shopping Integration
- Local Designer Marketplace

**Platform Foundations**
- User Profiles & Authentication
- Settings & Notifications
- Search & Bookmarking
- Sharing
- Dark Mode

### 4.2 High-Level System Overview

```mermaid
graph TB
    subgraph Client Layer
        MobileApp[Mobile App - iOS/Android]
        WebApp[Web App]
    end

    subgraph Edge
        CDN[CDN / Edge Cache]
        GW[API Gateway]
    end

    subgraph Core Platform
        AuthSvc[Auth Service]
        UserSvc[User & Profile Service]
        WardrobeSvc[Wardrobe Service]
        StylingSvc[Styling & Recommendation Service]
        TryOnSvc[Virtual Try-On Service]
        FeedSvc[Feed & Discovery Service]
        MarketplaceSvc[Marketplace Service]
        NotificationSvc[Notification Service]
        SearchSvc[Search Service]
    end

    subgraph AI Layer
        RecoEngine[Recommendation Engine]
        VisionModels[Computer Vision Models]
        ColorAnalysis[Color/Body Analysis Models]
        ChatAgent[AI Stylist Chat Agent]
        TryOnModel[Virtual Try-On Generative Model]
    end

    subgraph Data Layer
        PostgresDB[(PostgreSQL)]
        VectorDB[(Vector DB)]
        ObjectStore[(Object Storage - Images)]
        Redis[(Redis Cache)]
        SearchIndex[(Search Index)]
    end

    MobileApp --> CDN
    WebApp --> CDN
    CDN --> GW
    GW --> AuthSvc
    GW --> UserSvc
    GW --> WardrobeSvc
    GW --> StylingSvc
    GW --> TryOnSvc
    GW --> FeedSvc
    GW --> MarketplaceSvc
    GW --> NotificationSvc
    GW --> SearchSvc

    StylingSvc --> RecoEngine
    WardrobeSvc --> VisionModels
    StylingSvc --> ColorAnalysis
    StylingSvc --> ChatAgent
    TryOnSvc --> TryOnModel

    RecoEngine --> VectorDB
    VisionModels --> ObjectStore
    ChatAgent --> VectorDB
    TryOnModel --> ObjectStore

    UserSvc --> PostgresDB
    WardrobeSvc --> PostgresDB
    MarketplaceSvc --> PostgresDB
    StylingSvc --> Redis
    SearchSvc --> SearchIndex
```

Full architectural rationale is in `03_System_Architecture.md`; AI subsystem detail is in `08_AI_Architecture.md`.

---

## 5. Technology Stack Summary

| Layer | Technology Choice | Rationale (summary — full detail in TRD) |
|---|---|---|
| Mobile App | React Native + TypeScript | Single codebase for iOS/Android, strong ecosystem |
| Web App | Next.js (React) + TypeScript | SSR for SEO on public/marketplace pages, fast CSR for app shell |
| API Gateway | Kong / managed API Gateway | Centralized auth, rate limiting, routing |
| Backend Services | Node.js (NestJS) + Python (FastAPI for AI services) | NestJS for domain services, Python for ML-heavy services |
| Primary Database | PostgreSQL | Relational integrity for users, wardrobe, orders |
| Vector Database | pgvector / Pinecone | Style embeddings, similarity search for recommendations |
| Cache | Redis | Session cache, hot recommendation cache |
| Object Storage | S3-compatible storage | Garment images, avatar renders, try-on outputs |
| Search | OpenSearch/Elasticsearch | Full-text + faceted search over catalog and wardrobe |
| AI/ML Serving | Managed inference (containerized models) | Vision models, generative try-on, embeddings |
| Messaging/Queue | Kafka / SQS | Async processing for image pipelines, notifications |
| CI/CD | GitHub Actions | Automated build, test, deploy pipelines |
| IaC | Terraform | Reproducible infrastructure across environments |
| Observability | OpenTelemetry, Grafana, Prometheus, Sentry | Metrics, tracing, logging, error tracking |

Full justification and version constraints are documented in `02_TRD_Technical_Requirements.md` and `07_Backend_Architecture.md`.

---

## 6. Repository Conventions

- **Branching model:** Trunk-based development with short-lived feature branches (`feat/`, `fix/`, `chore/`) — see `19_Contributing.md`.
- **Commit style:** Conventional Commits (`feat:`, `fix:`, `docs:`, `refactor:`, `test:`).
- **Documentation-as-code:** All docs are markdown, versioned alongside application code, reviewed via pull request.
- **Diagrams:** Authored in Mermaid so they render natively in GitHub and stay diff-friendly.

---

## 7. Getting Started (Engineering)

Detailed local setup instructions live in `18_Project_Structure.md` and `19_Contributing.md`. At a high level:

1. Clone the monorepo.
2. Install dependencies per workspace (`apps/mobile`, `apps/web`, `services/*`).
3. Run `docker-compose up` to start local Postgres, Redis, and mock AI inference services.
4. Copy `.env.example` to `.env` and populate local secrets (never commit real secrets — see `12_Security_Architecture.md`).
5. Run database migrations.
6. Start services individually or via the root dev orchestration script.

---

## 8. Document Status Legend

Throughout this documentation set, each document declares a status:

| Status | Meaning |
|---|---|
| Draft | Under active authoring, not yet reviewed |
| In Review | Complete draft, pending stakeholder sign-off |
| Active | Approved and current source of truth |
| Deprecated | Superseded; retained for historical context |

---

## 9. Ownership & Governance

- **Product documentation** (`00`, `01`, `11`, `17`) is owned by Product Management.
- **Design documentation** (`09`, `10`) is owned by Design.
- **Technical documentation** (`02`–`08`, `12`–`16`, `18`) is owned by Engineering, reviewed by Security and Architecture leads.
- **Process documentation** (`19`, `Glossary`) is jointly owned.

All documents require review from the relevant owning discipline before status can move from `Draft` to `Active`. Material changes to `Active` documents require a pull request and at least one approving review from the document owner.

---

## 10. License & Confidentiality

This repository and its documentation are proprietary and confidential to VibeFit. Distribution outside of authorized team members, contractors under NDA, and approved investors is prohibited unless explicitly designated public (e.g., open-source components, if any, will be licensed separately).

---

*Next document: [`docs/00_Product_Vision.md`](docs/00_Product_Vision.md)*