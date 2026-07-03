# Roadmap

**Version:** 1.0.0
**Author:** VibeFit Product Team
**Status:** Active
**Last Updated:** 2026-07-03

**Purpose:** Communicate the phased delivery plan for VibeFit, sequencing features by dependency and business priority, from MVP through long-term vision.

---

## 1. Roadmap Principles

- **Ship the core loop first.** Understanding yourself (Quiz, Color/Body Analysis) → organizing what you own (Wardrobe) → getting recommendations must all exist before peripheral features (Marketplace, Moodboards) matter.
- **De-risk AI-heavy features early.** Virtual Try-On and the Recommendation Engine carry the highest technical risk; prototyping and quality validation start in Phase 0, ahead of full feature buildout.
- **Every phase ships something usable.** No phase is purely infrastructure with no user-facing value.

---

## 2. Phase Overview

```mermaid
gantt
    title VibeFit Delivery Roadmap
    dateFormat  YYYY-MM-DD
    axisFormat  %b %Y

    section Phase 0 - Foundations
    Core infra, Auth, Design System     :p0a, 2026-07-06, 6w
    AI R&D spikes (Vision, Try-On, Reco):p0b, 2026-07-06, 8w

    section Phase 1 - MVP Core Loop
    Style Quiz, Style Profile           :p1a, after p0a, 3w
    Color & Body Analysis               :p1b, after p0b, 4w
    Digital Wardrobe + Auto-Tagging     :p1c, after p1b, 5w
    AI Outfit Recommendation            :p1d, after p1c, 4w
    Daily Suggestions / OOTD            :p1e, after p1d, 2w

    section Phase 2 - Visualization & Planning
    Avatar Creation                     :p2a, after p1e, 4w
    Virtual Try-On (Tier 1)             :p2b, after p2a, 6w
    Weather-aware Suggestions           :p2c, after p1e, 2w
    Occasion-based Suggestions          :p2d, after p2c, 2w
    Outfit Rating & Feedback Loop       :p2e, after p1e, 2w

    section Phase 3 - Discovery & Commerce
    Fashion Inspiration Feed            :p3a, after p2b, 4w
    Wishlist, Saved Looks, Bookmarking  :p3b, after p2e, 3w
    Search                              :p3c, after p3b, 3w
    Shopping Integration                :p3d, after p3c, 4w
    Local Designer Marketplace          :p3e, after p3d, 6w

    section Phase 4 - Depth & Delight
    AI Personal Stylist Chat            :p4a, after p3a, 6w
    Travel Packing Assistant            :p4b, after p2d, 3w
    Fashion Moodboards                  :p4c, after p3a, 3w
    Virtual Try-On (Tier 2 Enhanced)    :p4d, after p3e, 5w
    Sharing, Dark Mode polish           :p4e, after p3b, 2w
```

---

## 3. Phase Detail

### Phase 0 — Foundations (Weeks 1–8)
**Goal:** De-risk technical unknowns and establish infrastructure before feature velocity ramps.
- Core platform infra (K8s cluster, CI/CD, API Gateway, Auth Service).
- Design System v1 (tokens, core component library).
- AI R&D spikes: garment vision feasibility, try-on rendering approach selection, recommendation architecture prototyping.
- **Exit criteria:** Auth works end-to-end; design tokens integrated into both apps; AI spikes produce a go/no-go recommendation on model approach for each system.

### Phase 1 — MVP Core Loop (Weeks 6–18, overlapping Phase 0 tail)
**Goal:** Deliver the minimum viable "understand yourself → organize wardrobe → get recommended outfits" loop.
- Style Quiz, Style Profile.
- Color Analysis, Body Shape Analysis.
- Digital Wardrobe + AI Closet Management (auto-tagging).
- AI Outfit Recommendation / Fashion Stylist.
- Daily Outfit Suggestions, OOTD Generator (basic).
- **Exit criteria:** A new user can complete onboarding and receive a wardrobe-grounded outfit recommendation within their first session; meets acceptance criteria in `01_PRD` §4–§10, §15.

### Phase 2 — Visualization & Planning (Weeks 18–30)
**Goal:** Add the visualization and planning layer that differentiates VibeFit from static styling apps.
- Avatar Creation.
- Virtual Try-On (Tier 1 fast rendering).
- Weather-aware Suggestions, Occasion-based Suggestions.
- Outfit Rating feeding the personalization loop.
- **Exit criteria:** Try-On meets performance budget (`15_Performance.md` §2) at acceptable quality bar (`14_Testing_Strategy.md` §6); recommendations demonstrably improve with rating feedback in A/B testing.

### Phase 3 — Discovery & Commerce (Weeks 26–44, overlapping Phase 2 tail)
**Goal:** Open the platform outward — discovery, saving, and transacting.
- Fashion Inspiration Feed.
- Wishlist, Saved Looks, Bookmarking.
- Search (cross-domain).
- Shopping Integration (external retail partners).
- Local Designer Marketplace (pilot region).
- **Exit criteria:** Marketplace pilot processes real transactions end-to-end with payout reconciliation validated; Feed engagement meets baseline targets defined in `00_Product_Vision.md` §8.

### Phase 4 — Depth & Delight (Weeks 38–56, overlapping Phase 3 tail)
**Goal:** Deepen engagement and polish the premium experience.
- AI Personal Stylist Chat (full conversational agent).
- Travel Packing Assistant.
- Fashion Moodboards.
- Virtual Try-On Tier 2 (enhanced generative quality).
- Sharing polish, Dark Mode refinement, cross-platform parity pass.
- **Exit criteria:** Chat grounding accuracy meets quality gate; NPS/Style Confidence Score baseline established for future iteration.

---

## 4. Post-Launch Horizon (Year 2–3)

Aligned with the long-term vision in `00_Product_Vision.md` §10:

- Advanced generative Try-On (video/3D, AR mirror integration).
- Proactive Stylist Chat (agent-initiated suggestions, not purely reactive).
- Marketplace geographic expansion, B2B styling API for retail partners.
- Cross-platform interoperable style graph; sustainability/cost-per-wear insights.

---

## 5. Dependencies & Sequencing Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Try-On model quality lags schedule | Delays Phase 2 exit | Tier 1 fallback (flat-lay overlay) ships as an acceptable interim experience; Tier 2 decoupled to Phase 4 |
| Wardrobe auto-tagging accuracy below target | Degrades Recommendation quality perception | `needs_review` fallback UX ships from day one; manual tagging always available |
| Marketplace designer supply is thin at launch | Weak discovery experience | Curated seed-designer partnerships negotiated ahead of Phase 3 launch, not organic-only growth |
| AI infra cost exceeds budget at scale | Margin pressure | Tiered rendering, caching, and per-user rate limits designed in from Phase 0 (`02_TRD` NFR-CONSTRAINT-001/002) |

---

## 6. Roadmap Governance

This roadmap is reviewed and re-prioritized at the end of each phase based on user feedback, A/B test results, and business metrics. Material re-sequencing requires Product + Engineering leadership sign-off and is reflected here as a dated revision, not silently altered.

---

*Previous: [`16_Accessibility.md`](16_Accessibility.md) · Next: [`18_Project_Structure.md`](18_Project_Structure.md)*
