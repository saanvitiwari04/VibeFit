# API Specification

**Version:** 1.0.0
**Author:** VibeFit Backend Engineering Team
**Status:** Active
**Last Updated:** 2026-07-03

**Purpose:** Define the REST API contract exposed by the VibeFit API Gateway, including endpoints, request/response schemas, authentication, error handling, and versioning conventions, sufficient for frontend and third-party integration without further clarification.

---

## 1. Conventions

- **Base URL:** `https://api.vibefit.app/v1`
- **Format:** JSON request/response bodies; `Content-Type: application/json` unless uploading media (`multipart/form-data`).
- **Auth:** Bearer JWT in `Authorization: Bearer <token>` header, except public endpoints explicitly marked.
- **Pagination:** Cursor-based via `?cursor=<opaque>&limit=<n>` (default limit 20, max 100). Responses include `next_cursor`.
- **Idempotency:** All `POST` write endpoints accept an `Idempotency-Key` header; duplicate keys within 24h return the original response.
- **Versioning:** URI-based (`/v1`, `/v2`). Breaking changes require a new major version; additive changes (new optional fields) do not.
- **Rate Limits:** Default 120 requests/minute per authenticated user; AI-heavy endpoints (Try-On, Chat, Recommendations) limited to 20 requests/minute per user, returned via `X-RateLimit-*` headers.

---

## 2. Standard Response Envelope

**Success:**
```json
{
  "data": { },
  "meta": { "request_id": "req_8f2c1a", "next_cursor": "eyJvZmZzZXQiOjIwfQ==" }
}
```

**Error:**
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The 'category' field is required.",
    "details": [{ "field": "category", "issue": "missing" }],
    "request_id": "req_8f2c1a"
  }
}
```

### 2.1 Standard Error Codes

| HTTP Status | Code | Meaning |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Malformed or missing request fields |
| 401 | `UNAUTHENTICATED` | Missing/invalid/expired token |
| 403 | `FORBIDDEN` | Authenticated but not authorized for resource |
| 404 | `NOT_FOUND` | Resource does not exist |
| 409 | `CONFLICT` | State conflict (e.g., duplicate username) |
| 422 | `UNPROCESSABLE` | Semantically invalid (e.g., unsupported image format) |
| 429 | `RATE_LIMITED` | Rate limit exceeded |
| 500 | `INTERNAL_ERROR` | Unexpected server error |
| 503 | `SERVICE_DEGRADED` | Dependent AI service unavailable; fallback attempted or unavailable |

---

## 3. Authentication

### `POST /auth/register` (public)
Request:
```json
{ "email": "user@example.com", "password": "Str0ngPass!", "display_name": "Ananya" }
```
Response `201`:
```json
{ "data": { "user_id": "usr_123", "access_token": "...", "refresh_token": "...", "expires_in": 900 } }
```

### `POST /auth/login` (public)
Request: `{ "email": "user@example.com", "password": "Str0ngPass!" }`
Response `200`: same shape as register.

### `POST /auth/refresh` (public)
Request: `{ "refresh_token": "..." }`
Response `200`: `{ "access_token": "...", "refresh_token": "...", "expires_in": 900 }`

### `POST /auth/logout`
Invalidates the current refresh token family. Response `204`.

### `POST /auth/password/forgot` (public)
Request: `{ "email": "user@example.com" }` → Response `202` (always, to avoid email enumeration).

### `POST /auth/password/reset` (public)
Request: `{ "token": "...", "new_password": "..." }` → Response `200`.

### `POST /auth/mfa/enable` / `POST /auth/mfa/verify`
Standard TOTP enrollment flow; returns QR provisioning URI and verifies a submitted code.

---

## 4. User & Style Profile

### `GET /users/me`
Response `200`:
```json
{
  "data": {
    "id": "usr_123",
    "display_name": "Ananya",
    "username": "ananya.style",
    "profile_visibility": "public",
    "style_profile": {
      "archetypes": ["Minimalist", "Old Money"],
      "style_confidence_score": 0.72
    },
    "avatar_id": "avt_456",
    "color_analysis": { "season": "Deep Autumn" },
    "body_analysis": { "shape": "Hourglass" }
  }
}
```

### `PATCH /users/me`
Partial update of profile fields (`display_name`, `bio`, `profile_visibility`, `preferred_sizes`, `units`).

### `DELETE /users/me`
Initiates account deletion workflow. Response `202`, with `deletion_scheduled_at`.

### `POST /users/me/quiz`
Submit Style Quiz answers. Request: `{ "answers": [{ "question_id": "q1", "value": "..." }, ...] }`. Response includes updated `style_profile`.

### `GET /users/{userId}` (public profile, respects visibility)
Returns public-safe subset of profile fields.

---

## 5. Avatar

### `POST /avatars` (multipart)
Fields: `method` (`photo` | `measurements` | `manual`), `front_image`, `side_image` (if `photo`), or `measurements` JSON (if `measurements`).
Response `202`: `{ "avatar_id": "avt_456", "status": "processing" }`

### `GET /avatars/{avatarId}`
Response `200`:
```json
{ "data": { "id": "avt_456", "status": "ready", "mesh_asset_url": "https://cdn.../mesh.glb", "body_shape": "Hourglass" } }
```

### `PUT /avatars/{avatarId}`
Regenerate/update avatar with new inputs (same body schema as `POST`).

---

## 6. Color & Body Analysis

### `POST /analysis/color` (multipart: `selfie_image`)
Response `202`: `{ "analysis_id": "col_789", "status": "processing" }`

### `GET /analysis/color/{analysisId}`
```json
{
  "data": {
    "id": "col_789",
    "status": "ready",
    "season_category": "Deep Autumn",
    "recommended_palette": ["#5B3A29", "#8A6D3B", "#3E4A34"],
    "avoid_palette": ["#FFD1DC"]
  }
}
```

### `PATCH /analysis/color/{analysisId}`
User override: `{ "season_category": "Warm Spring", "user_override": true }`

### `POST /analysis/body`
Request: `{ "method": "measurements", "measurements": { "bust_cm": 92, "waist_cm": 70, "hips_cm": 98 } }` (or `avatar_id` reference for photo-derived).
Response: body shape classification + styling guidance, same override pattern as color analysis.

---

## 7. Wardrobe

### `POST /wardrobe/items` (multipart: `image`, optional metadata)
Response `202`: `{ "item_id": "wdr_001", "status": "processing" }`

### `GET /wardrobe/items?category=&color=&status=&cursor=&limit=`
Paginated list of wardrobe items.

### `GET /wardrobe/items/{itemId}`
Full item detail including tags, wear stats.

### `PATCH /wardrobe/items/{itemId}`
Update/correct tags: `{ "category": "outerwear", "colors": ["black"], "archived": false }`

### `DELETE /wardrobe/items/{itemId}`
Soft-deletes (archives) by default; `?hard=true` for permanent deletion.

### `GET /wardrobe/underused?days=90`
Returns items not worn within the given window, per `FR-WARDROBE-007`.

### `POST /wardrobe/items/{itemId}/wear`
Logs a wear event: `{ "worn_on": "2026-07-03" }`.

---

## 8. Recommendations & Stylist

### `GET /recommendations/daily?location=&occasion=`
```json
{
  "data": {
    "outfits": [
      {
        "outfit_id": "otf_001",
        "items": [{ "wardrobe_item_id": "wdr_001", "layer_order": 1 }],
        "rationale": "This palette complements your Deep Autumn coloring.",
        "weather_context": { "temp_c": 24, "condition": "clear" }
      }
    ]
  }
}
```

### `POST /recommendations/{outfitId}/feedback`
Request: `{ "action": "accept" | "reject" | "alternative", "reason": "fit" }`

### `GET /recommendations/occasion?type=job_interview`
Occasion-based suggestions, same response shape as `/recommendations/daily`.

### `POST /travel/plans`
Request: `{ "destination": "Goa, India", "start_date": "2026-08-01", "end_date": "2026-08-06", "trip_type": "leisure" }`
Response: day-by-day outfit plan + consolidated packing checklist.

### `POST /chat/messages`
Request: `{ "conversation_id": "conv_001", "message": "What goes with this skirt?" }`
Response (streaming via SSE/WebSocket in production; simplified REST shape shown):
```json
{
  "data": {
    "conversation_id": "conv_001",
    "reply": "This olive skirt pairs beautifully with your cream blouse.",
    "referenced_items": ["wdr_014", "wdr_022"],
    "suggested_outfit_id": "otf_045"
  }
}
```

---

## 9. Virtual Try-On

### `POST /tryon/sessions`
Request: `{ "outfit_id": "otf_001" }` or `{ "item_ids": ["wdr_001", "lst_045"] }`
Response `202`: `{ "session_id": "try_900", "status": "processing" }`

### `GET /tryon/sessions/{sessionId}`
```json
{ "data": { "id": "try_900", "status": "ready", "render_urls": { "front": "https://cdn.../front.png", "side": "https://cdn.../side.png" } } }
```

---

## 10. Outfit Rating, Saved Looks, Moodboards

### `POST /outfits/{outfitId}/ratings` — `{ "stars": 5, "feedback_tags": ["loved_the_colors"] }`
### `POST /looks` — save an outfit as a Look: `{ "outfit_id": "otf_001", "title": "Interview Ready" }`
### `GET /looks?collection=`
### `POST /moodboards` — `{ "title": "Winter Capsule" }`
### `POST /moodboards/{id}/items` — `{ "source_type": "feed_item", "source_ref_id": "fd_331" }`

---

## 11. Feed, Search, Bookmarks

### `GET /feed?cursor=&limit=`
Personalized feed items (editorial, marketplace, community).

### `POST /feed/{itemId}/interaction` — `{ "action": "like" | "not_interested" | "bookmark" }`

### `GET /search?q=&type=wardrobe,marketplace,feed,designer&filters[color]=black`
Unified cross-domain search.

### `POST /search/visual` (multipart: `image`) — image-based similarity search.

---

## 12. Marketplace

### `POST /designers/apply` — designer onboarding application.
### `GET /designers/{id}` — public storefront.
### `POST /listings` (designer-authenticated) — create listing.
### `GET /listings?query=&filters=` — public listing search.
### `POST /orders` — `{ "items": [{ "listing_id": "lst_045", "quantity": 1, "size": "M" }], "shipping_address": { } }`
### `GET /orders/{id}` — order status/tracking.
### `POST /orders/{id}/cancel`

---

## 13. Wishlist, Notifications, Settings

### `POST /wishlist` — `{ "listing_id": "lst_045", "list_name": "Wedding Season", "notify_price_drop": true }`
### `GET /wishlist?list_name=`
### `GET /notifications` / `PATCH /notifications/{id}/read`
### `PATCH /settings/notifications` — per-category toggle payload.
### `GET/PATCH /settings/privacy` — data export request, deletion request, visibility defaults.

---

## 14. Webhooks (Marketplace / Payments)

| Event | Payload Summary |
|---|---|
| `order.paid` | order_id, amount, buyer_id |
| `order.shipped` | order_id, tracking_number |
| `payout.completed` | designer_id, amount, period |
| `listing.flagged` | listing_id, reason (moderation) |

Webhook payloads are signed via HMAC-SHA256 (`X-VibeFit-Signature` header); consumers must verify signature before processing.

---

## 15. Authentication & Authorization Matrix (Summary)

| Endpoint Group | Auth Required | Notes |
|---|---|---|
| `/auth/*` (except refresh/logout) | No | Public entry points |
| `/users/me*`, `/wardrobe/*`, `/avatars/*`, `/analysis/*` | Yes | Owner-only access enforced at service layer |
| `/tryon/*`, `/recommendations/*`, `/chat/*` | Yes | Rate-limited AI endpoints |
| `/listings` (GET), `/designers/{id}` (GET), `/feed` (GET, public content) | No (optional auth improves personalization) | Public discovery |
| `/listings` (POST/PATCH), `/orders` (designer views) | Yes + `role:designer` | Role-based authorization |
| `/orders` (buyer) | Yes | Owner-only |
| Webhooks | Signature-based, not JWT | See §14 |

---

## 16. Deprecation Policy

- Deprecated fields/endpoints are marked with a `Deprecation` and `Sunset` HTTP header for a minimum of 6 months before removal.
- Breaking changes are only introduced in a new API major version (`/v2`), with both versions run in parallel during the migration window.

---

*Previous: [`04_Database_Design.md`](04_Database_Design.md) · Next: [`06_Frontend_Architecture.md`](06_Frontend_Architecture.md)*
