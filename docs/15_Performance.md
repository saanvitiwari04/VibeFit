# Performance

**Version:** 1.0.0
**Author:** VibeFit Engineering Team
**Status:** Active
**Last Updated:** 2026-07-03

**Purpose:** Define performance budgets, optimization strategies, and monitoring approach across frontend, backend, and AI systems to ensure VibeFit feels fast and responsive under real-world conditions.

---

## 1. Performance Philosophy

Performance is treated as a **feature**, not an afterthought — particularly critical for VibeFit because several core interactions (Try-On rendering, AI recommendations, wardrobe tagging) are inherently compute-heavy. The strategy is to make the *perceived* experience fast (skeleton states, progressive rendering, optimistic UI) even when *actual* processing takes several seconds, while continuously working to reduce actual latency.

---

## 2. Performance Budgets

Restated from `02_TRD_Technical_Requirements.md` §2 with implementation guidance:

| Interaction | Budget (p95) | Primary Levers |
|---|---|---|
| App cold start | ≤ 2.5s | Bundle size reduction, native splash-to-interactive optimization, deferred non-critical module loading |
| API read (cached) | ≤ 150ms | Redis caching, CDN edge caching for public data |
| API read (uncached) | ≤ 500ms | Indexed queries, connection pooling, read replicas |
| Outfit Recommendation | ≤ 3s | Precomputed embeddings, cached candidate sets, async rationale generation with streaming |
| Virtual Try-On render | ≤ 8s | Tiered rendering (fast Tier 1 default), GPU autoscaling, render result caching for repeat views |
| Wardrobe auto-tagging | ≤ 5s | Async pipeline (non-blocking upload), model optimization (quantization, batching) |
| Chat first-token | ≤ 1.2s | Streaming responses, warm model endpoints, tool-call result caching |
| Search | ≤ 500ms (cached) / 1.5s (cold) | Search index optimization, query result caching, autocomplete precomputation |

---

## 3. Frontend Performance Techniques

### 3.1 Core Web Vitals Targets (Web App)

| Metric | Target |
|---|---|
| Largest Contentful Paint (LCP) | ≤ 2.5s |
| Interaction to Next Paint (INP) | ≤ 200ms |
| Cumulative Layout Shift (CLS) | ≤ 0.1 |
| Time to First Byte (TTFB) | ≤ 600ms |

### 3.2 Techniques
- Route-based code splitting; only the active screen's JS bundle is loaded eagerly.
- Image optimization: CDN-driven responsive resizing, modern formats (AVIF/WebP with fallback), lazy loading below the fold, blur-up placeholders for garment images to avoid layout shift.
- List virtualization for Wardrobe/Feed/Marketplace grids (`FlashList`/`react-virtual`) to keep DOM/native view count bounded regardless of list length.
- Memoization of expensive renders (Try-On viewer, outfit rationale computation) to prevent unnecessary re-renders on unrelated state changes.
- Prefetching: next-likely screens (e.g., Try-On after viewing a recommendation) are prefetched during idle time via `requestIdleCallback`/React Query prefetch.

---

## 4. Backend Performance Techniques

- **Caching layers:** Redis caches hot recommendation results (TTL 6h or invalidated on wardrobe change), user session data, and frequently accessed profile data.
- **Database optimization:** Indexes aligned to actual query patterns (`04_Database_Design.md` §5), connection pooling (PgBouncer), read replicas for read-heavy services (Feed, Search, Recommendations).
- **N+1 query prevention:** Data-loader/batching patterns enforced for any endpoint returning nested relational data (e.g., outfit with items with wardrobe details).
- **Async-first for heavy operations:** Any operation exceeding ~1s (tagging, try-on rendering) is modeled as an async job with a polling/push-based completion signal rather than a blocking synchronous request (`03_System_Architecture.md` §4).

---

## 5. AI/ML Performance Techniques

- **Model optimization:** Quantization and distillation applied to vision/tagging models to reduce inference latency without materially impacting accuracy (validated against the quality gates in `14_Testing_Strategy.md` §6).
- **Batching:** Where request patterns allow (e.g., nightly re-embedding), inference requests are batched to maximize GPU throughput; real-time paths (Chat, Try-On) use dedicated low-latency single-request serving.
- **Caching:** Style embeddings are precomputed and cached, recomputed incrementally only when underlying wardrobe/profile data changes, avoiding redundant inference on every recommendation request.
- **Tiered Try-On rendering:** Default fast-path rendering keeps the common case within budget; expensive high-fidelity rendering is opt-in ("Enhance"), per `08_AI_Architecture.md` §7.

---

## 6. Load & Capacity Planning

```mermaid
graph LR
    Traffic[Projected Peak Traffic] --> LoadTest[Load Testing<br/>k6/Locust]
    LoadTest --> Bottleneck{Bottleneck<br/>Identified?}
    Bottleneck -->|DB| DBScale[Add read replicas /<br/>optimize queries]
    Bottleneck -->|AI Inference| GPUScale[Adjust GPU autoscaling<br/>policy / model optimization]
    Bottleneck -->|API Layer| APIScale[Horizontal pod autoscaling<br/>tuning]
    DBScale --> Retest[Re-run Load Test]
    GPUScale --> Retest
    APIScale --> Retest
    Retest --> Bottleneck
```

- Capacity planning reviewed quarterly against actual traffic growth, with load tests re-run ahead of known high-traffic periods (e.g., seasonal fashion events, marketing campaigns).

---

## 7. Network Resilience (Low-Bandwidth Conditions)

Per `02_TRD_Technical_Requirements.md` NFR-PLAT-001:

- Adaptive image quality: lower-resolution garment images served automatically on detected slow connections (Network Information API / RN NetInfo).
- Critical flows (Wardrobe view, Recommendations) function on 3G with extended but bounded loading states; non-critical assets (high-res Try-On preview) are deferred until explicitly requested.
- Request payloads minimized (field selection/GraphQL-style partial responses considered for bandwidth-sensitive endpoints where REST over-fetching is significant).

---

## 8. Monitoring & Continuous Performance Management

- Real User Monitoring (RUM) captures actual client-side performance (Core Web Vitals, RN frame drops, screen transition timing) across the real user population, segmented by device tier and network condition.
- Synthetic monitoring runs critical-path performance checks against Production every 5 minutes from multiple geographic locations.
- Performance regressions are treated as release-blocking bugs when they breach the budgets in §2, tracked via the same severity process as functional bugs.
- Dashboards (Grafana) visualize p50/p95/p99 latency per endpoint and per AI model, reviewed weekly in an engineering performance review.

---

*Previous: [`14_Testing_Strategy.md`](14_Testing_Strategy.md) · Next: [`16_Accessibility.md`](16_Accessibility.md)*
