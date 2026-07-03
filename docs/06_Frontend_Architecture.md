# Frontend Architecture

**Version:** 1.0.0
**Author:** VibeFit Frontend Engineering Team
**Status:** Active
**Last Updated:** 2026-07-03

**Purpose:** Define the architecture, folder structure, state management, and engineering conventions for the VibeFit mobile app (React Native) and web app (Next.js).

---

## 1. Platform Strategy

VibeFit ships two client applications sharing a common design system and business-logic layer:

| App | Framework | Primary Use Case |
|---|---|---|
| Mobile | React Native + TypeScript | Primary product experience (camera-driven Wardrobe capture, Try-On, daily use) |
| Web | Next.js + TypeScript | Marketplace discovery/SEO, desktop styling sessions, designer storefront management |

A shared **core package** (`packages/core`) contains platform-agnostic business logic (API clients, state stores, validation schemas, style-system tokens) consumed by both apps to minimize duplication.

```mermaid
graph TB
    subgraph Monorepo
        Core[packages/core<br/>API client, stores, schemas, tokens]
        UIKit[packages/ui-native<br/>React Native components]
        UIWeb[packages/ui-web<br/>React DOM components]
        Mobile[apps/mobile]
        WebApp[apps/web]
    end
    Core --> Mobile
    Core --> WebApp
    UIKit --> Mobile
    UIWeb --> WebApp
```

---

## 2. Mobile-First Responsive Design

- All layouts are designed at a 375px baseline (mobile) and progressively enhanced for tablet (768px) and desktop (1024px+) breakpoints on the web app.
- Touch targets minimum 44x44px; primary actions reachable within thumb zone on mobile.
- Web app reuses the same design tokens (`10_Design_System.md`) to maintain visual consistency across platforms.

---

## 3. State Management

| State Category | Tool | Rationale |
|---|---|---|
| Server/remote state (API data) | TanStack Query (React Query) | Caching, background refetch, optimistic updates, request deduplication |
| Global client state (auth session, theme, feature flags) | Zustand | Lightweight, minimal boilerplate, works identically across RN/Web |
| Form state | React Hook Form + Zod schema validation | Performant uncontrolled forms, shared validation schemas with backend contracts |
| Local ephemeral UI state | React `useState`/`useReducer` | Component-scoped, no need for global store |

```mermaid
graph LR
    UI[UI Components] --> Query[TanStack Query<br/>Server State Cache]
    UI --> Store[Zustand<br/>Client State]
    Query --> APIClient[Core API Client]
    APIClient --> Gateway[API Gateway]
    Store --> Persist[Persisted Storage<br/>SecureStore / localStorage]
```

---

## 4. Folder Structure (Mobile App)

```
apps/mobile/
├── src/
│   ├── app/                    # Navigation entry, route definitions (React Navigation)
│   ├── screens/
│   │   ├── auth/
│   │   ├── onboarding/         # Style Quiz, Avatar Creation, Color/Body Analysis
│   │   ├── home/                # Daily Suggestions, OOTD
│   │   ├── wardrobe/
│   │   ├── tryon/
│   │   ├── stylist-chat/
│   │   ├── feed/
│   │   ├── marketplace/
│   │   ├── moodboards/
│   │   ├── profile/
│   │   └── settings/
│   ├── components/              # Screen-specific composite components
│   ├── hooks/                   # Shared custom hooks (useWardrobe, useTryOn, etc.)
│   ├── navigation/               # Stack/tab navigator definitions
│   ├── services/                # Screen-adjacent service wrappers over core API client
│   ├── theme/                   # RN-specific theme bridging design tokens
│   └── utils/
├── assets/
├── ios/
├── android/
└── app.json
```

---

## 5. Folder Structure (Web App)

```
apps/web/
├── app/                          # Next.js App Router
│   ├── (marketing)/               # Public marketing/landing pages (SSR/SSG)
│   ├── (app)/                     # Authenticated app shell (CSR-heavy)
│   │   ├── wardrobe/
│   │   ├── tryon/
│   │   ├── feed/
│   │   ├── marketplace/
│   │   └── settings/
│   ├── designer/                  # Designer storefront management (SSR for public storefront pages)
│   ├── api/                       # Next.js route handlers (BFF layer, if needed)
│   └── layout.tsx
├── components/
├── hooks/
├── styles/
└── middleware.ts                  # Auth guard, locale detection
```

---

## 6. Rendering Strategy (Web)

| Route Type | Rendering Mode | Rationale |
|---|---|---|
| Marketing/landing pages | Static Site Generation (SSG) | SEO, fast first paint |
| Public Marketplace listing/storefront pages | Server-Side Rendering (SSR) with ISR (revalidate 60s) | SEO for product discovery, near-real-time price/stock |
| Authenticated app (Wardrobe, Try-On, Feed) | Client-Side Rendering (CSR) within app shell | Highly interactive, personalized, not SEO-relevant |
| Chat, Try-On session views | CSR with streaming (SSE/WebSocket) | Real-time updates |

---

## 7. Component Architecture

Components follow a three-tier hierarchy:

1. **Primitives** (`ui-native`/`ui-web`): Button, Input, Card, Avatar, Badge — pure presentational, token-driven, no business logic.
2. **Composite Components** (app-level `components/`): WardrobeItemCard, OutfitRecommendationCard, TryOnViewer — compose primitives with light logic (formatting, local interaction state).
3. **Screens/Pages**: Compose composites, wire to hooks/stores, handle navigation and data-fetching orchestration.

```mermaid
graph TB
    Screen[Screen: WardrobeScreen] --> Composite1[WardrobeGrid]
    Screen --> Composite2[UnderusedItemsBanner]
    Composite1 --> Primitive1[ItemCard]
    Composite1 --> Primitive2[EmptyState]
    Primitive1 --> Base1[Image]
    Primitive1 --> Base2[Badge]
```

---

## 8. Key Hooks (Examples)

| Hook | Responsibility |
|---|---|
| `useWardrobeItems(filters)` | Fetch paginated wardrobe items via TanStack Query |
| `useUploadWardrobeItem()` | Mutation for image upload with optimistic "processing" state and polling until `status=ready` |
| `useDailyRecommendations()` | Fetch/cache daily outfit suggestions, respects weather permission state |
| `useTryOnSession(outfitId)` | Kick off a try-on render job and poll/subscribe until ready |
| `useStylistChat(conversationId)` | Manage streaming chat messages via WebSocket/SSE |
| `useFeatureFlag(key)` | Read resolved feature flag value from the flag provider |
| `useTheme()` | Access resolved light/dark theme tokens |

---

## 9. Offline & Resilience Behavior

- TanStack Query persists cache to device storage (RN: MMKV; Web: IndexedDB) enabling read access to previously loaded Wardrobe/Feed data while offline.
- Write actions performed offline (e.g., logging a wear event) are queued via a mutation outbox and retried on reconnect, with optimistic UI updates rolled back on failure.
- Network status banner informs users of degraded connectivity without blocking already-cached views.

---

## 10. Error Handling & Loading States

- Every data-fetching screen implements three explicit states: `loading` (skeleton, not spinner, for perceived performance), `error` (retry affordance + human-readable message), `empty` (contextual guidance, e.g., "Your wardrobe is empty — add your first item").
- AI-dependent screens (Try-On, Chat, Recommendations) implement a fourth `degraded` state per `NFR-AVAIL-001`, showing cached/fallback content with a non-blocking notice rather than a hard error.
- A global Error Boundary captures unhandled render errors, logs to Sentry with breadcrumb context, and displays a branded fallback screen with a reload action.

---

## 11. Performance Practices

- Route-based code splitting (dynamic imports) for all non-critical screens.
- Image handling: responsive `srcset`/RN `FastImage` with CDN-driven resizing; lazy loading below the fold.
- List virtualization (`FlashList` on mobile, `react-virtual` on web) for Wardrobe, Feed, and Marketplace grids.
- Memoization (`React.memo`, `useMemo`) applied to expensive composite components (e.g., Try-On viewer, outfit rationale renderers).
- Full performance budgets defined in `15_Performance.md`.

---

## 12. Internationalization Implementation

- All strings routed through `i18next` with namespaced resource files (`common`, `wardrobe`, `tryon`, etc.).
- Locale-aware formatting (dates, currency, units) via a shared `formatters` utility in `packages/core`, backing NFR-I18N requirements from `02_TRD_Technical_Requirements.md`.
- RTL support implemented via platform-native layout direction APIs (`I18nManager` on RN, CSS logical properties on Web) rather than manual left/right overrides.

---

## 13. Testing Approach (Frontend-Specific)

See `14_Testing_Strategy.md` for full pyramid; frontend specifics:

- **Component tests:** React Testing Library (Web) / React Native Testing Library (Mobile), colocated with components.
- **Visual regression:** Chromatic/Storybook snapshots for the shared UI kit.
- **E2E:** Detox (Mobile), Playwright (Web), covering critical flows (onboarding, wardrobe upload, try-on, checkout).

---

## 14. Feature Flag Integration

All new screens/features are wrapped with a `<FeatureGate flag="tryon_v2">` component backed by a remote flag service (see `02_TRD_Technical_Requirements.md` NFR-MAINT-003), enabling kill-switch behavior and staged rollout without app store releases where possible (via remote config for JS-level toggles; native changes still require release).

---

*Previous: [`05_API_Specification.md`](05_API_Specification.md) · Next: [`07_Backend_Architecture.md`](07_Backend_Architecture.md)*
