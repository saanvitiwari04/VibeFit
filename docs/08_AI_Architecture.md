# AI Architecture

**Version:** 1.0.0
**Author:** VibeFit AI Engineering Team
**Status:** Active
**Last Updated:** 2026-07-03

**Purpose:** Define the architecture, models, data pipelines, and evaluation strategy for all AI/ML systems powering VibeFit's styling intelligence.

---

## 1. AI System Inventory

| System | Function | Model Class |
|---|---|---|
| Garment Vision & Auto-Tagging | Detect category, color, pattern, material from wardrobe photos | Fine-tuned vision classifier / detector (CNN or ViT-based) |
| Background Removal | Produce clean garment cutouts | Segmentation model (e.g., U²-Net class architecture) |
| Color Analysis | Estimate skin undertone/season from selfie | Facial-region color extraction + classification model |
| Body Shape Analysis | Classify body shape from photos/measurements | Landmark estimation + rule-informed classifier |
| Style Embedding Model | Represent garments/users in shared style-vector space | Contrastive embedding model (CLIP-style, fashion fine-tuned) |
| Recommendation Ranking | Rank candidate outfits per user context | Learned-to-rank model over embeddings + business rules |
| Virtual Try-On Generator | Composite garments onto avatar | Generative diffusion-based garment warping/compositing model |
| Stylist Chat Agent | Conversational styling assistant | LLM-based agent with tool-calling orchestration |

---

## 2. Guiding Principles

1. **Hybrid over black-box.** Recommendation ranking blends learned signals with explainable business rules (occasion formality constraints, color-palette matching) so every suggestion has a human-readable rationale (`FR-RECO-002`).
2. **Human override always wins.** Any AI-derived attribute (color season, body shape, garment tags) can be corrected by the user, and overrides take precedence in all downstream systems.
3. **Graceful degradation.** Every AI system has a defined fallback (cached result, rule-based heuristic, or "unavailable" state) so core app functionality never hard-fails on model unavailability (`NFR-AVAIL-001`).
4. **Privacy-preserving by default.** Biometric-adjacent inputs (selfies, body photos) are processed ephemerally wherever possible; only derived, non-reversible attributes are persisted (see `12_Security_Architecture.md`).
5. **Feedback loops are first-class.** Explicit (ratings, accept/reject) and implicit (wear logs, dwell time) signals continuously refine personalization.

---

## 3. High-Level AI Data Flow

```mermaid
graph TB
    subgraph Inputs
        WardrobePhoto[Wardrobe Photo]
        Selfie[Color Analysis Selfie]
        BodyPhoto[Body/Avatar Photos]
        UserFeedback[Ratings & Feedback Events]
        QuizAnswers[Style Quiz Answers]
    end

    subgraph Processing
        Vision[Vision & Tagging Model]
        ColorModel[Color Analysis Model]
        BodyModel[Body Shape Model]
        Embedding[Style Embedding Model]
        Ranker[Recommendation Ranker]
        TryOnModel[Try-On Generator]
        ChatAgent[Stylist Chat Agent]
    end

    subgraph Stores
        VecDB[(Vector Store)]
        ProfileDB[(Style Profile DB)]
        FeatureStore[(Feature Store)]
        EventLake[(Event Data Lake)]
    end

    WardrobePhoto --> Vision --> Embedding --> VecDB
    Selfie --> ColorModel --> ProfileDB
    BodyPhoto --> BodyModel --> ProfileDB
    QuizAnswers --> ProfileDB
    UserFeedback --> EventLake

    ProfileDB --> FeatureStore
    VecDB --> Ranker
    FeatureStore --> Ranker
    EventLake --> Ranker

    Ranker --> ChatAgent
    Embedding --> TryOnModel
    ProfileDB --> TryOnModel

    EventLake -.nightly retrain.-> Ranker
    EventLake -.periodic retrain.-> Embedding
```

---

## 4. Garment Vision & Auto-Tagging

- **Pipeline:** Upload → object detection (localize garment) → classification heads (category, subcategory, pattern, material) → color extraction (dominant color clustering on masked region) → background removal → thumbnail generation.
- **Training data:** Licensed fashion catalog imagery + anonymized, consented user-corrected tags (feedback loop from `FR-WARDROBE-003`).
- **Evaluation metric:** Top-1 category accuracy (target ≥85%, per `FR-WARDROBE-002` acceptance criteria), color-extraction ΔE (perceptual color distance) against human-labeled ground truth.
- **Fallback:** If confidence below threshold, item is saved with `status=needs_review` and minimal tags, prompting the user to manually complete tagging rather than blocking upload.

---

## 5. Color & Body Analysis

- **Color Analysis:** Extracts skin-region pixels from a guided selfie under lighting-quality checks (rejects/flags poor lighting before inference), maps to undertone (warm/cool/neutral) and a seasonal palette category. Output is a discrete season label plus a generated palette (complementary color theory applied on top of the base classification, not purely model-generated, to guarantee palette coherence).
- **Body Shape Analysis:** Uses pose/landmark estimation (from photos) or direct measurement ratios (bust/waist/hip) to classify into a body-shape taxonomy, paired with a curated styling-guidance knowledge base (not freeform-generated, to guarantee tone and accuracy per `FR-BODY-004`).
- Both systems persist only the derived classification + palette/guidance — raw imagery is deleted per the retention policy in `04_Database_Design.md` §6.

---

## 6. Style Embedding & Recommendation Ranking

### 6.1 Embedding Space
A shared embedding space represents wardrobe items, marketplace listings, and users (as an aggregate "style vector") such that stylistic similarity corresponds to vector proximity. The embedding model is fine-tuned on fashion-domain image-text pairs (contrastive learning) so embeddings capture aesthetic attributes (silhouette, formality, color harmony) beyond raw category.

### 6.2 User Style Vector Construction
```mermaid
graph LR
    Quiz[Quiz Answers] --> Weighted[Weighted Feature Combination]
    ColorSeason[Color Season] --> Weighted
    BodyShape[Body Shape] --> Weighted
    WardrobeEmb[Avg. Wardrobe Item Embeddings] --> Weighted
    Feedback[Rating-Weighted Interaction History] --> Weighted
    Weighted --> UserVector[User Style Vector]
```

The user vector is recomputed on a rolling basis (near-real-time for explicit feedback via incremental update; nightly batch recompute for full recalibration).

### 6.3 Ranking Pipeline

1. **Candidate generation:** Retrieve top-N wardrobe items/listings via approximate nearest-neighbor search against the user vector.
2. **Constraint filtering:** Apply hard constraints — occasion formality, weather suitability, size availability, already-rejected-recently exclusion.
3. **Learned ranking:** A gradient-boosted or lightweight neural ranker scores candidates using features: embedding similarity, color-palette match, historical acceptance rate for similar outfits, novelty/diversity bonus.
4. **Rationale generation:** Top-ranked outfits are paired with a templated-yet-personalized rationale string, populated from the specific matching signals (e.g., palette match, occasion fit), avoiding free-form hallucinated claims.
5. **Response assembly:** Minimum 3 diverse outfit options returned per `FR-RECO-005` acceptance criteria (must include at least one wardrobe-only, zero-new-purchase option).

### 6.4 Cold-Start Strategy
New users without wardrobe/feedback history receive recommendations seeded purely from Style Quiz + Color/Body Analysis, with explicit "help me refine this" prompts to accelerate feedback collection in the first sessions.

---

## 7. Virtual Try-On Generator

- **Pipeline:** Avatar mesh (from Avatar Creation) + garment image/mesh → garment warping to body pose → generative compositing (diffusion-based refinement for realistic draping, shadows, fabric behavior) → multi-angle render output.
- **Tiered quality strategy:**
  - **Tier 1 (default):** Fast 2D-informed compositing (~seconds) for immediate feedback.
  - **Tier 2 (on-demand "Enhance"):** Higher-fidelity generative render (~8–15s) for save/share-quality output.
- **Unsupported inputs:** Garments without sufficient product imagery (e.g., low-resolution marketplace photos) fall back to a flat-lay overlay preview rather than failing outright (`FR-TRYON-006`).
- **Content safety:** All generated renders pass through an automated content-safety filter before being returned/stored, rejecting any output with anomalous or inappropriate generation artifacts.

---

## 8. Stylist Chat Agent

### 8.1 Architecture
The Chat Agent is an LLM-orchestrated system with tool-calling access to internal services, not a standalone freeform chatbot.

```mermaid
sequenceDiagram
    participant User
    participant ChatAPI as Chat Service
    participant LLM as Orchestrating LLM
    participant Tools as Internal Tools<br/>(Wardrobe, Reco, TryOn, Search)

    User->>ChatAPI: "What goes with this skirt?"
    ChatAPI->>LLM: Prompt + conversation context + user style profile
    LLM->>Tools: Call wardrobe_lookup(item="skirt")
    Tools-->>LLM: Skirt details + embedding
    LLM->>Tools: Call recommendation_engine(anchor_item, style_profile)
    Tools-->>LLM: Candidate pairings
    LLM->>LLM: Compose grounded natural-language response
    LLM-->>ChatAPI: Response + referenced_items + suggested_outfit_id
    ChatAPI-->>User: Rendered reply with inline item cards
```

### 8.2 Grounding & Safety
- All factual claims about the user's wardrobe/profile are grounded via tool calls, not model memory, to prevent hallucinated garment references.
- System prompt enforces scope boundaries (styling topics only); off-topic or sensitive requests are redirected, with an easy escalation path to human support for account/order issues.
- AI-generated nature is disclosed in the chat UI per `FR-CHAT-005`.

### 8.3 Conversation Memory
- Session-level context retained in-memory for the active conversation.
- Long-term memory (recurring preferences mentioned in chat, e.g., "I don't like turtlenecks") is extracted asynchronously and written back into the Style Profile as structured preference signals, subject to user visibility/control in Settings.

---

## 9. Feedback & Continuous Learning Loop

```mermaid
graph LR
    A[User Action:<br/>Accept/Reject/Rate/Wear] --> B[Event Lake]
    B --> C[Nightly Feature Aggregation]
    C --> D[Ranker Retraining Job]
    D --> E[Offline Evaluation vs. Holdout]
    E -->|Passes quality gate| F[Shadow Deployment]
    F -->|A/B test wins| G[Full Rollout]
    E -->|Fails quality gate| H[Rejected — investigate]
```

- All model updates go through offline evaluation against a held-out labeled/interaction dataset before shadow deployment (serving predictions without affecting the user, logged for comparison) and staged A/B rollout.
- Rollback is automatic if a live model version's acceptance-rate or latency SLO regresses beyond threshold.

---

## 10. Model Serving Infrastructure

- Models served via containerized inference endpoints on GPU-backed node pools, autoscaled independently per model (`NFR-SCALE-003`).
- Model registry tracks version, training data snapshot reference, and evaluation metrics for every deployed model, enabling reproducibility and rollback.
- Inference requests are batched where latency budget allows (e.g., nightly re-embedding jobs) and served individually for real-time paths (Try-On, Chat, live Tagging preview).

---

## 11. Responsible AI & Fairness

- Body Shape and Color Analysis models are evaluated for performance parity across a diverse validation set spanning skin tones, body types, and ages, with fairness metrics tracked per release (not only aggregate accuracy).
- Styling guidance content is reviewed by human fashion editors for inclusive, non-judgmental language across all body-shape and size categories (`FR-BODY-004`).
- The Recommendation Engine includes a diversity/novelty term to avoid over-narrowing users into a single aesthetic, and does not use protected attributes (beyond user-consented style/body attributes) as ranking features.

---

*Previous: [`07_Backend_Architecture.md`](07_Backend_Architecture.md) · Next: [`09_UI_UX_Guidelines.md`](09_UI_UX_Guidelines.md)*
