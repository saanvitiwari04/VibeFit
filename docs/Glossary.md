# Glossary

**Version:** 1.0.0
**Author:** VibeFit Product & Engineering Team
**Status:** Active
**Last Updated:** 2026-07-03

**Purpose:** Define shared vocabulary used across VibeFit's product, design, and engineering documentation to ensure consistent terminology and prevent ambiguity.

---

## A

**Avatar** — A user's digital body representation (parametric mesh) generated from photos, measurements, or manual selection, used as the rendering target for Virtual Try-On.

**AI Closet Management** — The intelligence layer over the Digital Wardrobe that surfaces underused items, suggests re-integration outfits, and tracks wear statistics.

**Auto-Tagging** — The computer-vision pipeline that automatically labels a wardrobe photo with category, color, pattern, and material.

---

## B

**Body Shape Analysis** — The AI system that classifies a user's body shape (e.g., Hourglass, Pear, Rectangle) from measurements or photos and returns styling guidance.

**Bounded Context** — A domain-driven design term for a service's exclusive ownership boundary over a set of data and business logic (see `07_Backend_Architecture.md` §1).

---

## C

**Capsule Logic** — The packing-optimization approach used by the Travel Packing Assistant to minimize the number of items needed by maximizing outfit-combination overlap.

**Color Season / Color Analysis** — The AI-derived classification of a user's undertone and best-suited color palette (e.g., "Deep Autumn"), used to inform recommendations.

**Cold Start** — The state of a new user with no wardrobe or feedback history yet; recommendations are seeded from Style Quiz and Color/Body Analysis alone.

**Cost-per-Wear** — A wardrobe-utility metric tracking a garment's purchase cost divided by the number of times it has been worn/logged.

---

## D

**Designer (Marketplace)** — A verified seller account on the Local Designer Marketplace with a storefront and product listings.

**Digital Wardrobe** — The catalogued collection of a user's owned garments within VibeFit, each represented as a `WARDROBE_ITEM` record.

**Degraded Mode** — A defined fallback UX/behavior state a feature enters when its underlying AI or external dependency is unavailable, ensuring the app never hard-fails (`NFR-AVAIL-001`).

---

## E

**Embedding** — A numeric vector representation of a garment, listing, or user's style, positioned in a shared vector space such that stylistic similarity corresponds to vector proximity.

**Event Envelope** — The standard message structure (`event_id`, `event_type`, `occurred_at`, `trace_id`, `payload`) used for all asynchronous domain events published to Kafka.

**Expand-Contract Pattern** — A zero-downtime database migration strategy: add new schema elements → backfill/dual-write → switch reads → remove old elements in a later release.

---

## F

**Feature Flag** — A remotely configurable toggle gating a feature's visibility/behavior, enabling progressive rollout and kill-switch capability without a full deployment.

**Feed (Fashion Inspiration Feed)** — The personalized content stream surfacing editorial looks, marketplace items, and community content, ranked by style-profile alignment.

---

## G

**Graceful Degradation** — See Degraded Mode.

---

## L

**Look (Saved Look)** — A user-saved outfit combination, referencing an `OUTFIT` record, organizable into collections.

**Listing** — A single product entry published by a Marketplace designer, including price, images, and available sizes.

---

## M

**Marketplace** — See Local Designer Marketplace: the curated commerce platform connecting buyers with independent/local fashion designers.

**Moodboard** — A user-curated collection of style-reference images used both for personal inspiration and as an input signal to refine the Style Profile.

**MAU** — Monthly Active Users.

---

## N

**NDCG (Normalized Discounted Cumulative Gain)** — An offline ranking-quality metric used to evaluate the Recommendation Engine against historical acceptance data.

**North Star Metric** — VibeFit's primary success metric: Weekly Styling Actions per Active User (see `00_Product_Vision.md` §8).

---

## O

**Occasion** — A tagged context (e.g., "job interview," "wedding guest") used to constrain and tailor outfit recommendations by formality and appropriateness.

**OOTD (Outfit of the Day)** — A user-generated or AI-generated single "look" intended for immediate wear and/or sharing, distinct from the automated Daily Outfit Suggestion.

**Outfit Rationale** — The human-readable explanation accompanying every AI-generated outfit recommendation, grounding the suggestion in specific signals (e.g., color-palette match).

---

## P

**Personalization Loop** — The continuous feedback cycle where explicit (ratings) and implicit (wear logs, dwell time) signals refine the user's Style Profile and future recommendations.

**PII (Personally Identifiable Information)** — Data that can identify an individual; handled per the data classification tiers in `12_Security_Architecture.md` §4.

---

## R

**Rationale** — See Outfit Rationale.

**Recommendation Ranker** — The model/logic layer that scores and orders candidate outfits for a given user and context.

**RBAC (Role-Based Access Control)** — The authorization model assigning permissions based on user roles (`user`, `designer`, `admin`, etc.).

**RPO / RTO** — Recovery Point Objective / Recovery Time Objective: disaster-recovery targets defining maximum tolerable data loss and downtime respectively.

---

## S

**Style Archetype** — A descriptive label (e.g., "Minimalist," "Old Money") derived from the Style Quiz and behavioral signals, summarizing a user's aesthetic identity.

**Style Confidence Score** — An in-app metric reflecting how much personalization data the AI has about a user (quiz completion, wardrobe size, ratings given).

**Style Profile** — The composite record of a user's derived style identity: archetypes, color season, body shape, and preference weights, feeding all recommendation systems.

**Style Quiz** — The onboarding questionnaire capturing initial aesthetic, fit, lifestyle, and budget preferences.

---

## T

**Try-On Session** — A single Virtual Try-On render request/result, referencing an outfit or item set composited onto the user's avatar.

**Tier 1 / Tier 2 Rendering** — The two-speed Virtual Try-On rendering strategy: Tier 1 is a fast default composite; Tier 2 is an on-demand, higher-fidelity generative render.

---

## U

**Underused Item** — A wardrobe item not worn/logged within a configurable window (default 90 days), surfaced by AI Closet Management for re-integration.

---

## V

**Vector Store / Vector DB** — The specialized database (pgvector or Pinecone) storing and enabling similarity search over style/garment embeddings.

**Virtual Try-On (VTO)** — The feature rendering a selected outfit onto the user's avatar for pre-purchase/pre-wear visualization.

---

## W

**Wardrobe Item** — A single catalogued garment record in the Digital Wardrobe, including images, tags, and wear history.

**WCAG 2.2 AA** — Web Content Accessibility Guidelines version 2.2, Level AA — VibeFit's accessibility conformance target (`16_Accessibility.md`).

**Wishlist** — A user-curated list of Marketplace or external shopping items saved for potential future purchase, supporting price-drop notifications.

---

*Previous: [`19_Contributing.md`](19_Contributing.md) · Back to: [`README.md`](../README.md)*
