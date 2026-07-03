# TRD — Technical Requirements Document

**Version:** 1.0.0
**Author:** VibeFit Engineering Leadership
**Status:** Active
**Last Updated:** 2026-07-03

**Purpose:** Define non-functional requirements, technical constraints, and quality attributes that the VibeFit platform must satisfy, translating product requirements (`01_PRD`) into engineering-grade constraints.

---

## 1. Overview

This document defines the "-ilities" of the system: performance, scalability, availability, security, maintainability, observability, and compliance. It is the contract engineering teams design against.

---

## 2. Performance Requirements

| Interaction | Target (p95) | Target (p99) |
|---|---|---|
| App cold start (mobile) | ≤ 2.5s | ≤ 4s |
| API response — read (cached) | ≤ 150ms | ≤ 400ms |
| API response — read (uncached) | ≤ 500ms | ≤ 1.2s |
| API response — write | ≤ 600ms | ≤ 1.5s |
| Outfit Recommendation generation | ≤ 3s | ≤ 5s |
| Virtual Try-On render | ≤ 8s | ≤ 15s |
| Wardrobe item auto-tagging | ≤ 5s | ≤ 10s |
| Chat first-token latency | ≤ 1.2s | ≤ 2.5s |
| Search results | ≤ 500ms (cached) / 1.5s (cold) | ≤ 2s |
| Image upload → thumbnail available | ≤ 3s | ≤ 6s |

Detailed budgets and optimization strategy are in `15_Performance.md`.

---

## 3. Scalability Requirements

- **NFR-SCALE-001**: System shall support horizontal scaling of all stateless services via container orchestration (Kubernetes), with autoscaling triggered on CPU (>70%) and request-queue depth.
- **NFR-SCALE-002**: Database read replicas shall be provisioned to scale read-heavy workloads (Feed, Search, Recommendations) independently of write throughput.
- **NFR-SCALE-003**: AI inference services shall scale independently from core CRUD services, using GPU-backed autoscaling node pools with scale-to-zero for low-traffic model endpoints.
- **NFR-SCALE-004**: System shall be designed to support 1M MAU at launch architecture with a documented scaling path to 20M MAU (see `03_System_Architecture.md` §8).
- **NFR-SCALE-005**: Media (images, try-on renders) shall be served via CDN with edge caching; origin storage shall not be a bottleneck under peak load.

---

## 4. Availability & Reliability

| Component | Target Availability | Notes |
|---|---|---|
| Core API (Auth, Profile, Wardrobe) | 99.9% | Critical path |
| Recommendation Service | 99.5% | Degrades gracefully to cached/rule-based fallback |
| Virtual Try-On Service | 99.0% | Degrades to 2D overlay fallback |
| Chat Service | 99.0% | Degrades to "unavailable, try later" with graceful UX |
| Marketplace / Payments | 99.95% | Financial integrity critical |

- **NFR-AVAIL-001**: All critical-path services shall have documented and tested fallback/degraded modes (no hard failures on AI service outage).
- **NFR-AVAIL-002**: System shall implement circuit breakers between core services and AI/ML services to prevent cascading failure.
- **NFR-AVAIL-003**: RTO (Recovery Time Objective) for full platform outage: 1 hour. RPO (Recovery Point Objective): 5 minutes for transactional data.
- **NFR-AVAIL-004**: Multi-AZ deployment required for all production infrastructure; multi-region disaster recovery required for data stores holding transactional/PII data.

---

## 5. Data Requirements

- **NFR-DATA-001**: All PII and biometric-adjacent data (body measurements, facial imagery for color analysis, avatar data) shall be encrypted at rest (AES-256) and in transit (TLS 1.3).
- **NFR-DATA-002**: Raw images used for ephemeral analysis (color analysis selfies, avatar calibration photos) shall be purged from processing storage within 24 hours unless the user explicitly opts to retain them.
- **NFR-DATA-003**: System shall support data portability (structured export) and full erasure within 30 days of a deletion request, per applicable data protection regulation (GDPR/DPDP-aligned).
- **NFR-DATA-004**: All data stores shall have automated daily backups with 30-day retention and quarterly restore drills.
- **NFR-DATA-005**: Data schema shall support internationalization (locale-aware fields for size systems, currency, language) from v1.0 (see §9).

---

## 6. Security Requirements

Summary here; full detail in `12_Security_Architecture.md`.

- **NFR-SEC-001**: All endpoints require authentication except explicitly public routes (public share links, marketing pages).
- **NFR-SEC-002**: System shall implement OWASP ASVS Level 2 controls at minimum for all externally facing services.
- **NFR-SEC-003**: All third-party dependencies shall be scanned for vulnerabilities on every build (SCA); critical/high vulnerabilities block deployment.
- **NFR-SEC-004**: Secrets shall never be stored in source control; managed via a secrets manager with rotation policies.
- **NFR-SEC-005**: All AI model inputs/outputs involving user imagery shall pass through content-safety filtering before storage or display.

---

## 7. Observability Requirements

- **NFR-OBS-001**: All services shall emit structured logs (JSON), distributed traces (OpenTelemetry), and metrics (Prometheus format) to a centralized observability stack.
- **NFR-OBS-002**: Every user-facing request shall be traceable end-to-end via a correlation/trace ID propagated across service boundaries.
- **NFR-OBS-003**: SLO dashboards shall exist per service with automated alerting on error-budget burn rate.
- **NFR-OBS-004**: AI service responses shall log model version, latency, and confidence scores for offline quality monitoring (without logging raw sensitive imagery beyond retention policy).

---

## 8. Maintainability & Extensibility

- **NFR-MAINT-001**: Backend shall follow domain-driven, modular service boundaries (see `07_Backend_Architecture.md`) to allow independent deployment and ownership per domain.
- **NFR-MAINT-002**: All public APIs shall be versioned (`/v1`, `/v2`) with a documented deprecation policy (minimum 6 months notice before removal).
- **NFR-MAINT-003**: Feature flag infrastructure shall gate all new user-facing features, enabling progressive rollout and kill-switch capability without redeployment.
- **NFR-MAINT-004**: Code coverage minimum: 80% for core domain logic, 60% overall, enforced in CI (see `14_Testing_Strategy.md`).

---

## 9. Internationalization (i18n) Readiness

- **NFR-I18N-001**: All user-facing strings shall be externalized into locale resource files from v1.0, even if only one locale ships at launch.
- **NFR-I18N-002**: Data models shall support locale-specific sizing systems (US/UK/EU/Asia size charts) with a normalized internal size representation.
- **NFR-I18N-003**: Currency and unit (metric/imperial) shall be configurable independent of display language.
- **NFR-I18N-004**: UI layouts shall accommodate text expansion (up to +35%) and right-to-left (RTL) layout mirroring without structural rework.

---

## 10. Compliance Requirements

- **NFR-COMPLY-001**: Platform shall comply with GDPR (EU users) and India's Digital Personal Data Protection Act (DPDP) principles, including lawful basis for processing biometric-adjacent data (explicit consent).
- **NFR-COMPLY-002**: Marketplace payment flows shall comply with PCI-DSS via a certified payment processor (no raw card data touches VibeFit servers).
- **NFR-COMPLY-003**: Accessibility compliance target: WCAG 2.2 Level AA (see `16_Accessibility.md`).
- **NFR-COMPLY-004**: AI features shall include disclosure of AI-generated/AI-assisted content per emerging AI transparency regulations.

---

## 11. Platform & Device Support

| Platform | Minimum Version | Notes |
|---|---|---|
| iOS | iOS 16+ | React Native |
| Android | Android 10+ (API 29) | React Native |
| Web (Desktop) | Last 2 major versions of Chrome, Safari, Edge, Firefox | Next.js |
| Web (Mobile browser) | iOS Safari 16+, Chrome Android | Responsive, mobile-first |

- **NFR-PLAT-001**: Core flows (Wardrobe, Recommendations, Try-On) shall function on 4G network conditions with graceful degradation on 3G (reduced image quality, deferred non-critical loads).

---

## 12. Technical Constraints

- **NFR-CONSTRAINT-001**: Virtual Try-On generative model inference shall run on GPU infrastructure; cost-per-render shall be tracked and budgeted, with rate-limiting per user tier to control cost.
- **NFR-CONSTRAINT-002**: AI features must operate within a defined cost-per-active-user budget, reviewed quarterly against unit economics.
- **NFR-CONSTRAINT-003**: All AI model providers (internal or third-party) shall have documented data-usage agreements prohibiting training on user imagery without explicit opt-in.

---

## 13. Definition of Done (Engineering)

A feature is considered done when:

1. Functional requirements from `01_PRD` are met and demoed.
2. Automated tests (unit, integration, and relevant E2E) pass in CI.
3. Accessibility checks (automated + manual spot-check) pass per `16_Accessibility.md`.
4. Observability instrumentation (logs, metrics, traces) is in place.
5. Feature is behind a feature flag with documented rollout plan.
6. Security review completed for any feature touching PII, biometric-adjacent data, or payments.
7. Documentation (API spec, changelog) is updated.

---

## 14. Requirements Traceability

Each `NFR-*` in this document maps to architecture decisions in `03_System_Architecture.md` and validation strategy in `14_Testing_Strategy.md` and `15_Performance.md`. Traceability is maintained via requirement IDs referenced in PR descriptions and architecture decision records (ADRs).

---

*Previous: [`01_PRD_Product_Requirements.md`](01_PRD_Product_Requirements.md) · Next: [`03_System_Architecture.md`](03_System_Architecture.md)*
