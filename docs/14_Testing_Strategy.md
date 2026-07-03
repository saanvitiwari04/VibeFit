# Testing Strategy

**Version:** 1.0.0
**Author:** VibeFit QA & Engineering Team
**Status:** Active
**Last Updated:** 2026-07-03

**Purpose:** Define the testing pyramid, coverage expectations, tooling, and quality gates that ensure VibeFit ships reliably across frontend, backend, and AI systems.

---

## 1. Testing Pyramid

```mermaid
graph TB
    E2E[E2E Tests<br/>~5% of suite<br/>Critical user journeys]
    Integration[Integration/Contract Tests<br/>~25% of suite<br/>Service boundaries, DB, external APIs]
    Unit[Unit Tests<br/>~70% of suite<br/>Business logic, components, utilities]
    Unit --> Integration --> E2E
```

| Layer | Scope | Tooling | Owner |
|---|---|---|---|
| Unit | Pure functions, components, service methods (mocked deps) | Jest (Node/RN), Pytest (Python) | Feature engineers |
| Integration/Contract | Service-to-DB, service-to-service (gRPC contracts), API endpoint behavior | Jest + Testcontainers, Pact | Feature engineers + QA |
| E2E | Full critical user journeys across real (staging) stack | Playwright (Web), Detox (Mobile) | QA + Feature engineers |
| Manual/Exploratory | Usability, edge-case discovery, accessibility spot-checks | Human testers | QA |

---

## 2. Coverage Targets

Per `02_TRD_Technical_Requirements.md` NFR-MAINT-004:

| Scope | Minimum Coverage |
|---|---|
| Core domain logic (services, business rules) | 80% |
| Overall codebase | 60% |
| Critical financial paths (Marketplace orders, payments) | 95%, with mandatory integration tests for every state transition |
| AI service request/response contracts | 100% schema validation coverage |

Coverage is enforced in CI; PRs that drop coverage below threshold on touched files are blocked from merge.

---

## 3. Unit Testing Conventions

- **Backend:** Services tested against repository interfaces using in-memory test doubles; no real database in unit tests (that's the integration layer's job).
- **Frontend:** Components tested for rendering correctness, user-interaction behavior (via Testing Library queries simulating real user interaction, not implementation details), and accessibility roles.
- **AI services:** Deterministic components (ranking logic, rationale templating) unit tested with fixed inputs/expected outputs; model inference itself is tested via evaluation harnesses (§6), not unit tests.

---

## 4. Integration & Contract Testing

- **Database integration:** Repository layer tested against a real, containerized PostgreSQL instance (Testcontainers) in CI to catch query correctness, migration issues, and constraint violations.
- **Service contracts:** Pact-based contract tests verify that service consumers (e.g., Chat Service calling Recommendation Service) and providers agree on request/response shape before either side deploys — contract-breaking changes fail CI on the provider side.
- **External integrations:** Weather API, payment processor, and retail partner integrations tested against sandboxed/mocked endpoints with recorded fixture responses (VCR-style) to keep tests deterministic and fast.

---

## 5. End-to-End Testing

### 5.1 Critical Journeys Covered

| Journey | Priority |
|---|---|
| Sign up → Style Quiz → First Recommendation | P0 |
| Upload wardrobe item → auto-tag → appears in recommendations | P0 |
| Daily outfit suggestion → accept → saved look | P0 |
| Virtual Try-On render (success + fallback path) | P0 |
| Stylist Chat multi-turn conversation | P1 |
| Marketplace: browse → try-on → checkout → order confirmation | P0 |
| Designer: apply → approved → publish listing | P1 |
| Account deletion → grace window → restore | P1 |
| Notification preference toggling → delivery suppressed correctly | P2 |

- E2E suite runs against Staging on every release-branch deploy, and a reduced smoke subset (P0 only) runs against Production immediately post-deploy (synthetic monitoring).

### 5.2 E2E Test Data Strategy
Staging E2E tests use dedicated, seeded test accounts (never real user data) with deterministic wardrobe/profile fixtures to keep assertions stable despite AI non-determinism (AI-dependent assertions check structural correctness — e.g., "at least 3 outfits returned, each with a rationale" — rather than exact AI output matching).

---

## 6. AI/ML Quality Assurance

AI systems require evaluation methodology distinct from deterministic software testing:

| System | Evaluation Method | Quality Gate |
|---|---|---|
| Garment Vision & Tagging | Held-out labeled test set, top-1/top-3 accuracy per category | ≥85% top-1 category accuracy before promotion (`FR-WARDROBE-002`) |
| Color Analysis | Human-expert-labeled validation set, perceptual color distance (ΔE) | Within acceptable ΔE threshold; fairness parity across skin-tone bins |
| Body Shape Analysis | Human-expert-labeled validation set, classification accuracy | Fairness parity across body-type/size bins |
| Recommendation Ranker | Offline: NDCG against historical acceptance data. Online: A/B test on acceptance rate, engagement | Must not regress acceptance rate vs. current production model |
| Virtual Try-On | Human-rated realism/quality score (sampled review), automated artifact/content-safety detection | Minimum quality score threshold; zero tolerance on content-safety failures |
| Stylist Chat | Grounding accuracy (are referenced items real/correct), human-reviewed conversation sampling | 100% of item references must be tool-grounded (no hallucinated garments) |

All model promotions follow the shadow-deployment → A/B → full-rollout pipeline defined in `08_AI_Architecture.md` §9, gated by these quality metrics in addition to standard software CI checks.

---

## 7. Performance Testing

- Load testing (k6/Locust) run against Staging before major releases, simulating realistic traffic mixes (browsing-heavy, upload-heavy, AI-request-heavy scenarios) validating against budgets in `15_Performance.md`.
- AI endpoint load tests specifically validate GPU autoscaling behavior and queueing under burst load, ensuring degraded-mode fallback triggers correctly rather than timing out silently.

---

## 8. Accessibility Testing

- Automated accessibility checks (axe-core) integrated into the frontend CI pipeline, blocking merges on new critical/serious violations.
- Manual accessibility audits (screen reader walkthroughs — VoiceOver/TalkBack, keyboard-only navigation) performed each release cycle on core flows, per `16_Accessibility.md`.

---

## 9. Security Testing

- SAST/SCA scans on every CI run (`12_Security_Architecture.md` §9).
- DAST scanning against Staging on a scheduled basis.
- Annual third-party penetration test; findings tracked to remediation with severity-based SLAs (Critical: 7 days, High: 30 days, Medium: 90 days).

---

## 10. Test Environment & Data Management

- Synthetic data generators produce realistic wardrobe/profile fixtures for Development/Staging, avoiding any use of real user data outside Production.
- Staging occasionally uses anonymized production samples (PII scrubbed, images replaced with licensed stock imagery) strictly for realistic-scale performance testing, governed by the same access controls as Production per `12_Security_Architecture.md`.

---

## 11. Release Quality Gate Summary

A release may not proceed to Production unless:

1. All CI checks pass (lint, unit, integration, SAST/SCA).
2. E2E P0 suite passes on Staging.
3. Coverage thresholds met on all touched files.
4. No open Critical/High security findings.
5. Accessibility automated checks pass with zero new critical/serious violations.
6. Any AI model change has passed its defined evaluation quality gate (§6).
7. Product/QA sign-off recorded on the release checklist.

---

*Previous: [`13_Deployment.md`](13_Deployment.md) · Next: [`15_Performance.md`](15_Performance.md)*
