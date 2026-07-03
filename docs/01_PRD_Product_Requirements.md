# PRD — Product Requirements Document

**Version:** 1.0.0
**Author:** VibeFit Product Team
**Status:** Active
**Last Updated:** 2026-07-03

**Purpose:** Provide complete, unambiguous functional requirements and user stories for every VibeFit feature, sufficient for engineering to plan and build without further clarification.

---

## 1. Scope

This PRD covers all features listed in the VibeFit feature inventory. Each feature includes: description, user stories, functional requirements (FR), acceptance criteria, and edge cases. Non-functional requirements are covered separately in `02_TRD_Technical_Requirements.md`.

### 1.1 Requirement ID Convention

Requirements are labeled `FR-<MODULE>-<NUMBER>` (e.g., `FR-WARDROBE-003`). Module codes:

| Code | Module |
|---|---|
| AUTH | Authentication & Accounts |
| PROF | User Profile & Style Profile |
| QUIZ | Style Quiz |
| AVATAR | Avatar Creation |
| COLOR | AI Color Analysis |
| BODY | Body Shape Analysis |
| WARDROBE | Digital Wardrobe & AI Closet Management |
| TRYON | Virtual Try-On |
| RECO | AI Outfit Recommendation / Stylist |
| CHAT | AI Personal Stylist Chat |
| OCCASION | Occasion-based Suggestions |
| WEATHER | Weather-aware Suggestions |
| TRAVEL | Travel Packing Assistant |
| DAILY | Daily Outfit Suggestions / OOTD |
| RATE | Outfit Rating |
| MOOD | Fashion Moodboards |
| FEED | Fashion Inspiration Feed |
| MARKET | Local Designer Marketplace |
| SHOP | Shopping Integration |
| WISH | Wishlist |
| SAVE | Saved Looks |
| SEARCH | Search |
| BOOKMARK | Bookmarking |
| SHARE | Sharing |
| NOTIF | Notifications |
| SETTINGS | Settings |
| THEME | Dark Mode |

---

## 2. Authentication & Accounts (AUTH)

### User Stories
- As a new user, I want to sign up with email, phone, or social login so that I can start using VibeFit quickly.
- As a returning user, I want to securely log in and stay logged in across sessions.
- As a user, I want to reset my password if I forget it.
- As a user, I want to delete my account and have my data removed.

### Functional Requirements
- **FR-AUTH-001**: System shall support registration via email/password, phone/OTP, Google, and Apple Sign-In.
- **FR-AUTH-002**: Passwords must meet minimum complexity (≥8 characters, at least one number and one letter); enforced client- and server-side.
- **FR-AUTH-003**: System shall issue short-lived access tokens (JWT, 15 min TTL) and long-lived refresh tokens (30 days, rotated on use).
- **FR-AUTH-004**: System shall support multi-factor authentication (TOTP or SMS OTP) as an optional, user-enabled setting.
- **FR-AUTH-005**: System shall support "Forgot Password" via time-limited (15 min) email/SMS reset link.
- **FR-AUTH-006**: System shall support full account deletion, triggering a data-erasure workflow per `12_Security_Architecture.md`, completed within 30 days.
- **FR-AUTH-007**: System shall lock an account for 15 minutes after 5 consecutive failed login attempts.
- **FR-AUTH-008**: System shall require re-authentication for sensitive actions (account deletion, password change, payment methods).

### Acceptance Criteria
- Given valid credentials, when a user logs in, then they receive a valid access + refresh token pair within 500ms (p95).
- Given an expired access token, when a request is made, then the client silently refreshes using the refresh token without user-visible interruption.
- Given 5 failed login attempts, when a 6th attempt is made, then the system rejects it with a lockout message and countdown.

### Edge Cases
- Duplicate sign-up attempt with an existing verified email → prompt to log in instead.
- Social login email collides with existing password-based account → offer account linking flow with verification.
- Refresh token reused after rotation (replay attack) → invalidate entire token family, force re-login.

---

## 3. User Profile & Style Profile (PROF)

### User Stories
- As a user, I want a profile that reflects my style identity so recommendations feel personal.
- As a user, I want to edit my profile details, preferences, and privacy settings at any time.

### Functional Requirements
- **FR-PROF-001**: Profile shall store display name, username (unique), avatar reference, bio, style archetype(s), body shape result, color season result, and preferred sizes.
- **FR-PROF-002**: Style Profile shall be derived from Style Quiz answers, Color Analysis, Body Shape Analysis, and refined by ongoing behavioral signals (accepted/rejected recommendations, ratings).
- **FR-PROF-003**: Users shall be able to mark profile visibility as Private, Followers-only, or Public.
- **FR-PROF-004**: Users shall be able to re-take the Style Quiz at any time; retaking updates but does not erase historical style-evolution data.
- **FR-PROF-005**: System shall show a "Style Confidence Score" reflecting how much data the AI has to personalize recommendations (e.g., Quiz complete, Wardrobe items logged, Ratings given).

### Acceptance Criteria
- Given a user completes the Style Quiz, when they view their profile, then their derived style archetype(s) are displayed within 2 seconds.
- Given a user changes profile visibility to Private, then their profile and saved looks are not discoverable in Search or Feed by other users.

---

## 4. Style Quiz (QUIZ)

### User Stories
- As a new user, I want a short, engaging quiz that captures my style preferences so my recommendations start personalized from day one.

### Functional Requirements
- **FR-QUIZ-001**: Quiz shall consist of 12–18 questions covering: aesthetic preference (visual selection), color preference, fit preference (fitted/relaxed), lifestyle context (student/professional/creative/etc.), budget range, and body comfort areas.
- **FR-QUIZ-002**: Quiz shall be completable in under 3 minutes on mobile.
- **FR-QUIZ-003**: Quiz answers shall feed the Style Profile and the initial cold-start vector for the Recommendation Engine (see `08_AI_Architecture.md`).
- **FR-QUIZ-004**: Users shall be able to skip individual questions; skipped questions reduce Style Confidence Score but do not block quiz completion.
- **FR-QUIZ-005**: Quiz shall be resumable if abandoned mid-way (state persisted for 7 days).

### Acceptance Criteria
- Given a user completes the quiz, when they finish, then a Style Profile summary screen is shown before returning to the home feed.

---

## 5. Avatar Creation (AVATAR)

### User Stories
- As a user, I want a digital avatar that resembles my body so Virtual Try-On looks accurate to me.

### Functional Requirements
- **FR-AVATAR-001**: System shall support avatar creation via (a) guided body-measurement input, (b) photo-based estimation (2 photos: front, side), or (c) manual body-type + size selection.
- **FR-AVATAR-002**: Photo-based avatar creation shall process images ephemerally for measurement extraction and shall not retain raw body photos beyond processing unless the user explicitly opts to save them (see `12_Security_Architecture.md`).
- **FR-AVATAR-003**: Avatar shall support skin tone calibration (linked to Color Analysis) and customizable hair/body presentation for visualization comfort.
- **FR-AVATAR-004**: Users shall be able to edit or regenerate their avatar at any time.
- **FR-AVATAR-005**: Avatar data feeds Virtual Try-On rendering pipeline as a parametric body mesh.

### Acceptance Criteria
- Given a user submits two calibration photos, when processing completes, then an avatar is generated within 20 seconds (p95) with a visible progress indicator.
- Given photo-based creation fails (poor lighting, angle), then the system provides specific retry guidance and offers manual fallback.

---

## 6. AI Color Analysis (COLOR)

### User Stories
- As a user, I want to know which colors suit my skin tone so I can shop and style with confidence.

### Functional Requirements
- **FR-COLOR-001**: System shall analyze a user-submitted selfie (neutral lighting guidance provided) to estimate undertone and seasonal color category (e.g., Deep Autumn, Light Spring — using a 12-season or 4-season model, configurable).
- **FR-COLOR-002**: Result shall include a personalized color palette (recommended colors) and colors to avoid, with rationale.
- **FR-COLOR-003**: Color Analysis result shall directly influence Outfit Recommendation scoring and Wardrobe item tagging (garments tagged with dominant color are cross-referenced against the palette).
- **FR-COLOR-004**: Users shall be able to manually override their detected season if they disagree.
- **FR-COLOR-005**: Raw selfies used for analysis shall be deletable independently of the derived palette result.

### Acceptance Criteria
- Given a clear, well-lit selfie, when analysis completes, then a color season and palette (minimum 8 recommended colors) is returned within 10 seconds.
- Given poor lighting conditions detected, then the system prompts for retake before running analysis.

---

## 7. Body Shape Analysis (BODY)

### Functional Requirements
- **FR-BODY-001**: System shall estimate body shape category (e.g., Hourglass, Pear, Rectangle, Inverted Triangle, Apple) from either guided measurements or photo estimation.
- **FR-BODY-002**: Result shall include styling guidance (silhouettes, cuts, fabrics that flatter the shape) and shall feed the Recommendation Engine's fit-scoring.
- **FR-BODY-003**: Users shall be able to manually override the detected body shape.
- **FR-BODY-004**: Body Shape Analysis shall be presented with affirming, non-judgmental language; no numeric "flaws" framing.

### Acceptance Criteria
- Given measurement input, when submitted, then body shape classification and styling guidance are returned within 3 seconds.

---

## 8. Digital Wardrobe & AI Closet Management (WARDROBE)

### User Stories
- As a user, I want to catalogue my clothes so the app can suggest outfits from what I already own.
- As a user, I want the app to auto-tag items I photograph so cataloguing isn't tedious.

### Functional Requirements
- **FR-WARDROBE-001**: Users shall be able to add wardrobe items via camera capture, photo library upload, or manual entry.
- **FR-WARDROBE-002**: System shall auto-tag uploaded garment photos with category, subcategory, color(s), pattern, material (if inferable), and season suitability using computer vision (see `08_AI_Architecture.md`).
- **FR-WARDROBE-003**: Users shall be able to edit/correct auto-generated tags; corrections shall be used as feedback signals to improve tagging models.
- **FR-WARDROBE-004**: System shall automatically background-remove garment photos to produce a consistent flat-lay/cutout thumbnail.
- **FR-WARDROBE-005**: Wardrobe shall support organization via categories, custom tags/collections, and favorites.
- **FR-WARDROBE-006**: System shall track cost-per-wear and last-worn date per item (opt-in "wear logging").
- **FR-WARDROBE-007**: AI Closet Management shall surface underutilized items ("haven't worn in 90 days") and suggest outfit combinations to re-integrate them.
- **FR-WARDROBE-008**: Users shall be able to mark items as archived, donated, or sold without deleting historical outfit records referencing them.
- **FR-WARDROBE-009**: Wardrobe items shall be usable as inputs for Virtual Try-On.

### Acceptance Criteria
- Given a garment photo is uploaded, when auto-tagging completes, then category, color, and pattern tags are pre-filled with ≥85% top-1 accuracy on category (measured against labeled validation set).
- Given a user has 20+ wardrobe items, when they open Closet Management, then underused items are surfaced within the first screen.

---

## 9. Virtual Try-On (TRYON)

### User Stories
- As a user, I want to see how an outfit looks on my avatar before buying or wearing it.

### Functional Requirements
- **FR-TRYON-001**: System shall render a selected outfit (wardrobe item(s) or marketplace/catalog item(s)) onto the user's avatar.
- **FR-TRYON-002**: Try-On shall support single-item preview and full-outfit (multi-layer) preview.
- **FR-TRYON-003**: Try-On rendering shall complete within 8 seconds (p95) for standard garments.
- **FR-TRYON-004**: Users shall be able to rotate/view the avatar from multiple angles (front, 3/4, side) where supported by the rendering tier.
- **FR-TRYON-005**: Try-On results shall be saveable to "Saved Looks" and shareable.
- **FR-TRYON-006**: System shall gracefully degrade to a simplified 2D overlay preview if generative 3D rendering is unavailable or the garment is unsupported.

### Acceptance Criteria
- Given a wardrobe item and an avatar exist, when a user taps "Try On," then a rendered preview appears within the performance budget with a loading state shown throughout.
- Given a rendering failure, then the user sees a clear error state with retry, not a blank/broken screen.

---

## 10. AI Outfit Recommendation / AI Fashion Stylist (RECO)

### User Stories
- As a user, I want outfit suggestions that match my style, body, coloring, and what I own.

### Functional Requirements
- **FR-RECO-001**: System shall generate ranked outfit recommendations combining: Style Profile, Color Analysis, Body Shape Analysis, wardrobe inventory, occasion context, and weather context.
- **FR-RECO-002**: Each recommendation shall include a human-readable rationale (e.g., "This palette complements your Deep Autumn coloring").
- **FR-RECO-003**: Users shall be able to accept, reject, or request an alternative for any recommendation; rejections shall include an optional reason (fit, color, occasion mismatch, already own similar).
- **FR-RECO-004**: Recommendation feedback (accept/reject/rating) shall update the user's preference model within 24 hours (batch) or in near-real-time for session-level re-ranking.
- **FR-RECO-005**: System shall recommend both wardrobe-only outfits (zero-cost) and hybrid outfits (owned + suggested purchase) with owned items visually distinguished.

### Acceptance Criteria
- Given a user requests a recommendation, then at least 3 distinct outfit options are returned within 3 seconds (p95), each with a rationale string.

---

## 11. AI Personal Stylist Chat (CHAT)

### User Stories
- As a user, I want to ask styling questions in natural language and get personalized answers.

### Functional Requirements
- **FR-CHAT-001**: System shall provide a conversational interface where users can ask style questions (e.g., "What goes with this skirt?") referencing their wardrobe and profile context.
- **FR-CHAT-002**: Chat shall be able to invoke underlying tools: wardrobe lookup, recommendation engine, try-on trigger, and marketplace search.
- **FR-CHAT-003**: Chat shall maintain conversation context within a session and support multi-turn refinement ("make it more casual").
- **FR-CHAT-004**: Chat responses referencing specific garments shall render inline visual cards (not text-only descriptions).
- **FR-CHAT-005**: System shall clearly disclose AI-generated nature of the chat and provide an easy path to human support/escalation for non-styling issues.

### Acceptance Criteria
- Given a styling question referencing a wardrobe item, when submitted, then the response includes at least one actionable, visually-rendered suggestion within 4 seconds (p95, streaming first token faster).

---

## 12. Occasion-based Outfit Suggestions (OCCASION)

### Functional Requirements
- **FR-OCCASION-001**: Users shall be able to select or describe an occasion (e.g., "job interview," "wedding guest," "casual brunch") to receive tailored outfit suggestions.
- **FR-OCCASION-002**: System shall maintain a taxonomy of occasion types with associated formality levels, informing recommendation constraints.
- **FR-OCCASION-003**: Users shall be able to save frequently used occasions as shortcuts.

---

## 13. Weather-aware Outfit Suggestions (WEATHER)

### Functional Requirements
- **FR-WEATHER-001**: System shall fetch current and forecast weather for the user's location (with permission) or a manually selected location.
- **FR-WEATHER-002**: Recommendations shall factor temperature, precipitation, and wind into garment layering and material suggestions.
- **FR-WEATHER-003**: Users shall be able to disable location-based weather and input conditions manually, preserving functionality without location tracking.

### Acceptance Criteria
- Given location permission is granted, when a user opens Daily Outfit Suggestions, then weather-adjusted recommendations load using data no older than 60 minutes.

---

## 14. Travel Packing Assistant (TRAVEL)

### User Stories
- As a user, I want an AI-generated packing list and outfit plan for a trip so I don't overpack or forget essentials.

### Functional Requirements
- **FR-TRAVEL-001**: Users shall input trip destination, dates, and trip type (business, leisure, adventure, mixed).
- **FR-TRAVEL-002**: System shall fetch destination weather forecast/climate norms and generate a day-by-day outfit plan drawing primarily from the user's wardrobe.
- **FR-TRAVEL-003**: System shall generate a consolidated packing checklist (garments + accessories) minimizing item count via outfit-combination overlap (capsule logic).
- **FR-TRAVEL-004**: Packing list shall be exportable/shareable and checkable off within the app.

### Acceptance Criteria
- Given a 5-day trip is created, then a day-by-day outfit plan and a deduplicated packing list are generated within 5 seconds.

---

## 15. Daily Outfit Suggestions / OOTD Generator (DAILY)

### Functional Requirements
- **FR-DAILY-001**: System shall generate a daily outfit suggestion each morning (configurable time) factoring weather, calendar context (if connected), and wardrobe.
- **FR-DAILY-002**: OOTD Generator shall allow on-demand generation of a "look" for immediate posting/sharing, independent of the daily automated suggestion.
- **FR-DAILY-003**: Users shall be able to regenerate/shuffle suggestions and lock specific items while regenerating others.

---

## 16. Outfit Rating (RATE)

### Functional Requirements
- **FR-RATE-001**: Users shall be able to rate any generated or saved outfit (1–5 stars) and optionally add tags (e.g., "loved the colors," "not my occasion").
- **FR-RATE-002**: Community-facing outfits (shared looks, marketplace items) shall support aggregate public ratings distinct from private AI-training ratings.
- **FR-RATE-003**: Ratings shall feed the personalization loop described in `08_AI_Architecture.md`.

---

## 17. Fashion Moodboards (MOOD)

### Functional Requirements
- **FR-MOOD-001**: Users shall be able to create moodboards by collecting images (from Feed, Marketplace, Wardrobe, or external upload).
- **FR-MOOD-002**: System shall support AI-assisted moodboard analysis, extracting a dominant palette and style descriptors to refine the Style Profile.
- **FR-MOOD-003**: Moodboards shall be organizable, renameable, and shareable/private.

---

## 18. Fashion Inspiration Feed (FEED)

### Functional Requirements
- **FR-FEED-001**: Feed shall surface style-aligned content: curated editorial looks, marketplace items, and (opt-in) community-shared looks.
- **FR-FEED-002**: Feed ranking shall prioritize style-profile alignment over recency/popularity, distinguishing VibeFit from trend-driven feeds.
- **FR-FEED-003**: Users shall be able to provide explicit feedback (like/not interested) to refine feed content.
- **FR-FEED-004**: Feed items shall be bookmarkable, shareable, and addable to Moodboards or Wishlist.

---

## 19. Local Designer Marketplace (MARKET)

### User Stories
- As a designer, I want a storefront to showcase and sell my pieces to style-aligned buyers.
- As a shopper, I want to discover independent/local designers matching my style.

### Functional Requirements
- **FR-MARKET-001**: Designers shall be able to apply for a Marketplace seller account, subject to a curation/verification review.
- **FR-MARKET-002**: Seller accounts shall support storefront creation: brand profile, product listings (images, price, sizes, materials, shipping info).
- **FR-MARKET-003**: Buyers shall browse Marketplace via style-matched discovery, location proximity (for local pickup where offered), and category/search filters.
- **FR-MARKET-004**: Marketplace shall support standard commerce flows: cart, checkout, order tracking, returns policy display per seller.
- **FR-MARKET-005**: Marketplace items shall be try-on eligible where product imagery meets Virtual Try-On input requirements.
- **FR-MARKET-006**: System shall support seller payouts, commission calculation, and dispute/refund handling workflows.

### Acceptance Criteria
- Given a verified seller publishes a listing, then it becomes discoverable in Search and style-matched Feed within 5 minutes.

---

## 20. Shopping Integration (SHOP)

### Functional Requirements
- **FR-SHOP-001**: System shall integrate with external retail partners via affiliate/API partnerships to surface shoppable recommendations beyond the Marketplace.
- **FR-SHOP-002**: External shoppable items shall be clearly labeled with source retailer and shall deep-link to the retailer's purchase flow (VibeFit does not process payment for external items).
- **FR-SHOP-003**: Price and availability data for external items shall be refreshed at least every 24 hours; stale/unavailable items shall be hidden automatically.

---

## 21. Wishlist (WISH)

### Functional Requirements
- **FR-WISH-001**: Users shall be able to save any Marketplace, external shopping, or Feed item to a Wishlist.
- **FR-WISH-002**: Wishlist items shall support price-drop and back-in-stock notifications (opt-in).
- **FR-WISH-003**: Wishlist shall support multiple named lists (e.g., "Wedding Season," "Winter Capsule").

---

## 22. Saved Looks (SAVE)

### Functional Requirements
- **FR-SAVE-001**: Users shall be able to save any generated, try-on, or manually assembled outfit as a "Look."
- **FR-SAVE-002**: Saved Looks shall be organizable into collections and shall be re-usable as a base for Daily Suggestions or Occasion planning.

---

## 23. Search (SEARCH)

### Functional Requirements
- **FR-SEARCH-001**: Global search shall query across Wardrobe, Marketplace, Feed, Designers, and Moodboards with unified, categorized results.
- **FR-SEARCH-002**: Search shall support text queries, filters (category, color, price, size), and visual/image-based search ("find items like this").
- **FR-SEARCH-003**: Search shall provide autocomplete and recent-search history (clearable by user).

### Acceptance Criteria
- Given a text query, then results render within 500ms (p95) for cached/common queries and 1.5s (p95) for cold queries.

---

## 24. Bookmarking (BOOKMARK)

### Functional Requirements
- **FR-BOOKMARK-001**: Any Feed, Marketplace, or Moodboard content shall be bookmarkable to a general "Saved" collection, distinct from Wishlist (purchase intent) and Saved Looks (outfit intent).

---

## 25. Sharing (SHARE)

### Functional Requirements
- **FR-SHARE-001**: Looks, moodboards, and marketplace items shall be shareable via native share sheet (in-app link + external platforms).
- **FR-SHARE-002**: Shared links shall render a public preview card (image + short description) without requiring the recipient to have an account, subject to the sharer's privacy settings.
- **FR-SHARE-003**: Users shall be able to generate shareable "lookbook" collections combining multiple looks.

---

## 26. Notifications (NOTIF)

### Functional Requirements
- **FR-NOTIF-001**: System shall support push, email, and in-app notifications for: daily outfit ready, wishlist price drop, order status, marketplace messages, chat responses, and social interactions (if applicable).
- **FR-NOTIF-002**: Users shall have granular per-category notification controls in Settings.
- **FR-NOTIF-003**: Notification delivery shall respect user-configured quiet hours.

---

## 27. Settings (SETTINGS)

### Functional Requirements
- **FR-SETTINGS-001**: Settings shall include: Account, Privacy & Data, Notifications, Appearance (theme), Units (metric/imperial), Language, Connected Accounts, Subscription/Billing.
- **FR-SETTINGS-002**: Privacy & Data settings shall allow users to export their data and initiate account/data deletion (see `12_Security_Architecture.md`).

---

## 28. Dark Mode (THEME)

### Functional Requirements
- **FR-THEME-001**: App shall support Light, Dark, and System-default themes, switchable in Settings without app restart.
- **FR-THEME-002**: All screens and components shall meet WCAG 2.2 AA contrast requirements in both themes (see `16_Accessibility.md`).

---

## 29. Cross-Feature Dependency Map

```mermaid
graph LR
    QUIZ --> PROF
    COLOR --> PROF
    BODY --> PROF
    AVATAR --> TRYON
    PROF --> RECO
    WARDROBE --> RECO
    WEATHER --> RECO
    OCCASION --> RECO
    RECO --> DAILY
    RECO --> TRAVEL
    RECO --> CHAT
    WARDROBE --> TRYON
    MARKET --> TRYON
    RATE --> RECO
    FEED --> MOOD
    FEED --> WISH
    MARKET --> WISH
    MARKET --> SHOP
    SEARCH --> MARKET
    SEARCH --> WARDROBE
    SEARCH --> FEED
```

---

## 30. Out of Scope for v1.0

- Full 3D volumetric AR try-on (in-store mirror integration) — targeted Year 3 per Roadmap.
- Multi-user shared wardrobes (e.g., family closets).
- Native video-based OOTD generation (image-based only in v1.0).
- International shipping logistics within Marketplace (initial launch regions only).

---

*Previous: [`00_Product_Vision.md`](00_Product_Vision.md) · Next: [`02_TRD_Technical_Requirements.md`](02_TRD_Technical_Requirements.md)*
