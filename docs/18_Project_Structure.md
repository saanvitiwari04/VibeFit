# Project Structure

**Version:** 1.0.0
**Author:** VibeFit Engineering Team
**Status:** Active
**Last Updated:** 2026-07-03

**Purpose:** Document the monorepo layout, naming conventions, and local development setup so any engineer can navigate and run the codebase without additional guidance.

---

## 1. Monorepo Overview

VibeFit uses a single monorepo (managed via Turborepo/Nx) housing all client apps, backend services, AI services, and shared packages, enabling atomic cross-cutting changes (e.g., an API contract change and its consuming frontend update) in one PR.

```
vibefit/
├── apps/
│   ├── mobile/                    # React Native app
│   └── web/                       # Next.js app
├── services/
│   ├── auth/                      # NestJS
│   ├── user-profile/              # NestJS
│   ├── wardrobe/                  # NestJS
│   ├── marketplace/                # NestJS
│   ├── notification/               # NestJS
│   ├── search/                     # NestJS
│   └── feed/                       # NestJS
├── ai-services/
│   ├── recommendation/             # Python/FastAPI
│   ├── vision-tagging/             # Python/FastAPI
│   ├── color-body-analysis/        # Python/FastAPI
│   ├── virtual-tryon/              # Python/FastAPI
│   └── stylist-chat/               # Python/FastAPI
├── packages/
│   ├── core/                       # Shared API client, stores, schemas, formatters
│   ├── ui-native/                  # React Native design-system components
│   ├── ui-web/                     # React DOM design-system components
│   ├── design-tokens/              # Style Dictionary source + generated outputs
│   ├── proto/                      # Shared gRPC/Protobuf contracts
│   └── config/                     # Shared ESLint/TSConfig/Prettier configs
├── infra/
│   ├── terraform/                  # IaC definitions per environment
│   ├── k8s/                        # Kubernetes manifests / Helm charts
│   └── argo/                       # GitOps Argo CD application definitions
├── docs/                           # This documentation set
├── .github/
│   └── workflows/                  # CI/CD pipeline definitions
├── docker-compose.yml               # Local dev orchestration
├── turbo.json
├── package.json
└── README.md
```

---

## 2. Naming Conventions

| Item | Convention | Example |
|---|---|---|
| Services/apps folders | kebab-case | `virtual-tryon`, `user-profile` |
| React/RN components | PascalCase file + export | `OutfitRecommendationCard.tsx` |
| Hooks | camelCase, `use` prefix | `useDailyRecommendations.ts` |
| API routes | kebab-case, plural nouns | `/wardrobe-items`, `/tryon-sessions` (documented canonical form in `05_API_Specification.md` uses `/wardrobe/items` nested style — services must match the published spec exactly) |
| Database tables | snake_case, singular | `wardrobe_item`, `outfit_rating` |
| Event topics | dot-namespaced | `wardrobe.item.uploaded` |
| Feature flags | snake_case, feature-scoped | `tryon_v2`, `chat_proactive_suggestions` |
| Environment variables | SCREAMING_SNAKE_CASE | `DATABASE_URL`, `JWT_SIGNING_KEY` |

---

## 3. Per-Service Structure Reference

See `07_Backend_Architecture.md` §2–§3 for the canonical internal layout of NestJS core services and FastAPI AI services respectively. Every service additionally includes:

```
<service>/
├── README.md              # Service-specific purpose, local run instructions, owned data
├── Dockerfile
├── docker-compose.override.yml   # Service-specific local dependencies, if any
└── CHANGELOG.md            # Notable changes per release
```

---

## 4. Local Development Setup

### 4.1 Prerequisites
- Node.js 20 LTS, pnpm 9+
- Python 3.12, Poetry
- Docker & Docker Compose
- A `.env` file per service, copied from each service's `.env.example`

### 4.2 Setup Steps

```bash
# Clone
git clone git@github.com:vibefit/vibefit.git
cd vibefit

# Install JS dependencies across the monorepo
pnpm install

# Install Python dependencies for each AI service
cd ai-services/recommendation && poetry install && cd ../..

# Copy environment templates
find . -name ".env.example" -exec sh -c 'cp "$1" "${1%.example}"' _ {} \;

# Start local infra (Postgres, Redis, Kafka, mock AI inference stubs)
docker-compose up -d

# Run database migrations
pnpm --filter services/* run migrate

# Start all services in dev mode
pnpm dev
```

### 4.3 Running a Single Service
```bash
pnpm --filter wardrobe dev        # NestJS service
poetry run uvicorn app.main:app --reload   # FastAPI AI service (from its directory)
```

### 4.4 Running the Mobile App
```bash
cd apps/mobile
pnpm ios      # or pnpm android
```

---

## 5. Dependency Management

- JS/TS dependencies managed via `pnpm` workspaces; shared dependency versions enforced via a root `pnpm-workspace.yaml` and Syncpack checks in CI to prevent version drift across packages.
- Python dependencies managed per-service via Poetry with locked `poetry.lock` files; no shared Python dependency tree across AI services to keep each service's model/library versions independently upgradable.

---

## 6. Code Ownership

A `CODEOWNERS` file at the repository root maps each top-level directory to its owning team, enforcing mandatory review from the relevant team on any PR touching that path:

```
/apps/mobile/            @vibefit/frontend
/apps/web/                @vibefit/frontend
/services/                @vibefit/backend
/ai-services/             @vibefit/ai-engineering
/packages/ui-*/           @vibefit/design-eng
/infra/                   @vibefit/platform
/docs/                    @vibefit/product @vibefit/backend
```

---

## 7. Build & Task Orchestration

Turborepo orchestrates cross-package build/test/lint tasks with dependency-aware caching, so a change in `packages/core` correctly invalidates and rebuilds only the dependent apps/services, keeping CI fast on large PRs. Remote caching is enabled so CI and local developer builds share cache artifacts.

---

*Previous: [`17_Roadmap.md`](17_Roadmap.md) · Next: [`19_Contributing.md`](19_Contributing.md)*
