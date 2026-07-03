# Database Design

**Version:** 1.0.0
**Author:** VibeFit Data Engineering Team
**Status:** Active
**Last Updated:** 2026-07-03

**Purpose:** Define the data model, schema, relationships, indexing strategy, and storage architecture for VibeFit's persistent data.

---

## 1. Storage Architecture Overview

| Store | Purpose | Technology |
|---|---|---|
| Primary OLTP | Transactional core data (users, wardrobe, orders) | PostgreSQL 16 |
| Vector Store | Style/garment embeddings for similarity search | pgvector extension on PostgreSQL (launch), Pinecone (scale) |
| Cache | Session data, hot recommendation results, rate-limit counters | Redis |
| Object Storage | Images (garments, avatars, try-on renders) | S3-compatible |
| Search Index | Full-text and faceted search | OpenSearch |
| Event Log | Behavioral events (ratings, feedback, wear logs) for AI training | Kafka topics → Data Lake (Parquet on S3) |

---

## 2. Entity Relationship Diagram (Core Domain)

```mermaid
erDiagram
    USER ||--o| STYLE_PROFILE : has
    USER ||--o| AVATAR : has
    USER ||--o{ WARDROBE_ITEM : owns
    USER ||--o{ SAVED_LOOK : creates
    USER ||--o{ MOODBOARD : creates
    USER ||--o{ WISHLIST : maintains
    USER ||--o{ NOTIFICATION_PREF : configures
    USER ||--o{ QUIZ_RESPONSE : submits
    USER ||--o| COLOR_ANALYSIS : has
    USER ||--o| BODY_ANALYSIS : has
    USER ||--o{ OUTFIT_RATING : gives
    USER ||--o{ ORDER : places
    USER ||--o| DESIGNER_PROFILE : "may become"

    WARDROBE_ITEM ||--o{ ITEM_TAG : "tagged with"
    WARDROBE_ITEM }o--o{ OUTFIT : "included in"
    OUTFIT ||--o{ OUTFIT_ITEM : contains
    OUTFIT ||--o| OUTFIT_RATING : "rated by"
    SAVED_LOOK }o--|| OUTFIT : references

    DESIGNER_PROFILE ||--o{ LISTING : publishes
    LISTING ||--o{ ORDER_ITEM : "sold as"
    ORDER ||--o{ ORDER_ITEM : contains
    LISTING }o--o{ WISHLIST : "saved in"

    MOODBOARD ||--o{ MOODBOARD_ITEM : contains

    USER {
        uuid id PK
        string email
        string phone
        string username
        string password_hash
        string display_name
        string profile_visibility
        timestamp created_at
        timestamp updated_at
        boolean deleted
    }

    STYLE_PROFILE {
        uuid id PK
        uuid user_id FK
        string[] style_archetypes
        jsonb preferences
        float style_confidence_score
        timestamp updated_at
    }

    AVATAR {
        uuid id PK
        uuid user_id FK
        jsonb body_measurements
        string body_shape
        string skin_tone_ref
        string mesh_asset_url
        timestamp created_at
    }

    WARDROBE_ITEM {
        uuid id PK
        uuid user_id FK
        string category
        string subcategory
        string[] colors
        string pattern
        string material
        string image_url
        string thumbnail_url
        string status
        date last_worn
        int wear_count
        boolean archived
        timestamp created_at
    }

    OUTFIT {
        uuid id PK
        uuid user_id FK
        string source
        string occasion
        jsonb rationale
        timestamp created_at
    }

    OUTFIT_ITEM {
        uuid id PK
        uuid outfit_id FK
        uuid wardrobe_item_id FK
        uuid listing_id FK
        int layer_order
    }

    COLOR_ANALYSIS {
        uuid id PK
        uuid user_id FK
        string season_category
        jsonb recommended_palette
        jsonb avoid_palette
        boolean user_override
        timestamp created_at
    }

    BODY_ANALYSIS {
        uuid id PK
        uuid user_id FK
        string body_shape
        jsonb styling_guidance
        boolean user_override
        timestamp created_at
    }

    DESIGNER_PROFILE {
        uuid id PK
        uuid user_id FK
        string brand_name
        string verification_status
        jsonb payout_details
        timestamp approved_at
    }

    LISTING {
        uuid id PK
        uuid designer_id FK
        string title
        string description
        numeric price
        string currency
        jsonb sizes_available
        string[] image_urls
        string status
        timestamp created_at
    }

    ORDER {
        uuid id PK
        uuid buyer_id FK
        string status
        numeric total_amount
        string currency
        jsonb shipping_address
        timestamp created_at
    }

    ORDER_ITEM {
        uuid id PK
        uuid order_id FK
        uuid listing_id FK
        int quantity
        numeric unit_price
    }

    OUTFIT_RATING {
        uuid id PK
        uuid user_id FK
        uuid outfit_id FK
        int stars
        string[] feedback_tags
        timestamp created_at
    }

    MOODBOARD {
        uuid id PK
        uuid user_id FK
        string title
        string visibility
        timestamp created_at
    }

    MOODBOARD_ITEM {
        uuid id PK
        uuid moodboard_id FK
        string source_type
        string source_ref_id
        string image_url
        timestamp added_at
    }

    WISHLIST {
        uuid id PK
        uuid user_id FK
        string list_name
        uuid listing_id FK
        boolean notify_price_drop
        timestamp added_at
    }

    QUIZ_RESPONSE {
        uuid id PK
        uuid user_id FK
        jsonb answers
        timestamp submitted_at
    }
```

---

## 3. Schema Notes by Domain

### 3.1 Identity & Profile
- `USER.password_hash` uses Argon2id.
- `STYLE_PROFILE.preferences` is a flexible JSONB field capturing evolving preference weights (fit, budget range, aesthetic tags) to avoid frequent schema migrations as personalization signals expand.
- Soft-delete pattern (`deleted` boolean + `deleted_at`) used on `USER` to preserve referential integrity during the 30-day erasure grace window, after which a hard-delete job anonymizes/removes the row per `12_Security_Architecture.md`.

### 3.2 Wardrobe
- `WARDROBE_ITEM.status` enum: `processing`, `ready`, `failed`, `archived`.
- Indexed on `(user_id, status)` and `(user_id, category)` for fast wardrobe listing and filtering.
- `wear_count` and `last_worn` are updated via an async event consumer from outfit-logging events, not synchronously on every read.

### 3.3 Outfits & Recommendations
- `OUTFIT.source` enum: `ai_recommendation`, `user_created`, `try_on_session`, `daily_suggestion`, `travel_plan`.
- `OUTFIT_ITEM` supports either a `wardrobe_item_id` (owned) or `listing_id` (marketplace/external) — exactly one must be non-null (enforced via `CHECK` constraint).

### 3.4 Marketplace
- `LISTING.status` enum: `draft`, `active`, `sold_out`, `removed`.
- Financial fields (`price`, `total_amount`, `unit_price`) use `NUMERIC(12,2)` to avoid floating-point currency errors.
- Order state machine: `pending_payment → paid → fulfilled → shipped → delivered → completed`, with `cancelled` and `refunded` as terminal branch states.

### 3.5 AI-Derived Data
- `COLOR_ANALYSIS` and `BODY_ANALYSIS` store only derived results, never raw biometric images (raw images live transiently in object storage with a short TTL policy, see §6).
- `user_override` flags allow the user's manual correction to take precedence over model output in downstream recommendation logic.

---

## 4. Vector Store Schema

| Field | Type | Description |
|---|---|---|
| `entity_id` | uuid | References wardrobe_item, listing, or user (style vector) |
| `entity_type` | enum | `wardrobe_item`, `listing`, `user_style` |
| `embedding` | vector(768) | Style/visual embedding |
| `model_version` | string | Embedding model version for reproducibility |
| `updated_at` | timestamp | Last recompute time |

Indexed via IVFFlat/HNSW (pgvector) for approximate nearest-neighbor search. Full detail on embedding generation is in `08_AI_Architecture.md`.

---

## 5. Indexing Strategy

| Table | Index | Purpose |
|---|---|---|
| `USER` | UNIQUE(`email`), UNIQUE(`username`), UNIQUE(`phone`) | Lookup + uniqueness constraints |
| `WARDROBE_ITEM` | BTREE(`user_id`, `status`), GIN(`colors`) | Wardrobe listing, color-based filtering |
| `LISTING` | GIN(`title`, `description`) full-text, BTREE(`designer_id`, `status`) | Marketplace search & seller dashboard |
| `OUTFIT_RATING` | BTREE(`outfit_id`), BTREE(`user_id`, `created_at`) | Rating aggregation, personalization feedback queries |
| `ORDER` | BTREE(`buyer_id`, `created_at`), BTREE(`status`) | Order history, ops dashboards |
| Vector table | HNSW(`embedding`) | Similarity search |

---

## 6. Data Retention & Lifecycle

| Data Category | Retention Policy |
|---|---|
| Raw calibration/analysis photos (avatar, color analysis) | Deleted within 24h post-processing unless user opts to retain |
| Derived analysis results (season, body shape) | Retained until account deletion or user-initiated deletion |
| Chat transcripts | Retained 90 days for quality/support, then anonymized |
| Behavioral event log (ratings, feedback) | Retained 24 months for model training, aggregated/anonymized thereafter |
| Order/transaction records | Retained per financial/tax regulation (typically 7 years), access-restricted |
| Deleted account data | Hard-deleted or irreversibly anonymized within 30 days |

---

## 7. Migration Strategy

- Schema migrations managed via versioned migration tool (e.g., Prisma Migrate / Flyway), applied through CI/CD with mandatory backward-compatibility for one deploy cycle (expand-contract pattern: add new columns/tables nullable → backfill → switch reads → remove old columns in a later release).
- All migrations require a rollback script and a staging dry-run against a production-data-shaped dataset before production application.

---

## 8. Data Partitioning (Scale Path)

As outlined in `03_System_Architecture.md` §8, at scale:

- `WARDROBE_ITEM`, `OUTFIT`, and `OUTFIT_RATING` are partitioned by `user_id` hash across shards once single-instance write throughput becomes a bottleneck.
- `ORDER`/`ORDER_ITEM` tables are partitioned by time (monthly range partitions) to keep hot transactional data small and enable efficient archival of old orders.

---

*Previous: [`03_System_Architecture.md`](03_System_Architecture.md) · Next: [`05_API_Specification.md`](05_API_Specification.md)*
