# UI/UX Guidelines

**Version:** 1.0.0
**Author:** VibeFit Design Team
**Status:** Active
**Last Updated:** 2026-07-03

**Purpose:** Establish interaction design principles, patterns, and heuristics that ensure VibeFit feels premium, minimal, modern, and luxurious across every screen.

---

## 1. Experience Principles

| Principle | In Practice |
|---|---|
| **Calm over cluttered** | Generous whitespace; no more than one primary action per screen; secondary actions visually subordinate |
| **Show, don't overwhelm** | Recommendations are limited to 3–5 curated options, never infinite grids as the default view |
| **Earned motion** | Animation is used to communicate state change (item added, render complete) — never decorative-only |
| **Confidence through clarity** | Every AI suggestion includes a visible rationale; the user never has to wonder "why this?" |
| **The user is always in control** | AI proposes; the user disposes — every AI action is reversible or requires explicit acceptance |

---

## 2. Interaction Patterns

### 2.1 Progressive Disclosure
Complex flows (Style Quiz, Avatar Creation, Travel Packing) are broken into short, single-focus steps with clear progress indication, never a single long form.

### 2.2 AI Rationale Pattern
Every AI-generated suggestion (outfit recommendation, color palette, chat reply referencing items) surfaces a short, specific rationale string adjacent to the suggestion — never presented as an unexplained black-box output.

### 2.3 Loading & Processing States
Because several core actions are asynchronous (wardrobe tagging, try-on rendering, color analysis), the UI must never leave the user staring at an ambiguous spinner:

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Uploading: user submits photo
    Uploading --> Processing: upload complete
    Processing --> Ready: AI processing complete
    Processing --> NeedsReview: low-confidence result
    Processing --> Failed: processing error
    Ready --> [*]
    NeedsReview --> Ready: user confirms/edits tags
    Failed --> Uploading: user retries
```

Each state has a distinct, purpose-built UI treatment (skeleton loaders during Processing, an editable review card for NeedsReview, a clear retry affordance for Failed).

### 2.4 Confirmation vs. Friction
Reversible, low-stakes actions (saving a look, adding to wishlist) execute immediately with an undo toast. Irreversible or high-stakes actions (account deletion, marketplace order placement) require explicit confirmation with consequence stated in plain language.

---

## 3. Navigation Model

```mermaid
graph TB
    TabBar[Bottom Tab Bar] --> Home[Home<br/>Daily Suggestions, OOTD]
    TabBar --> Wardrobe[Wardrobe<br/>Closet, Try-On entry]
    TabBar --> Discover[Discover<br/>Feed, Marketplace]
    TabBar --> Stylist[Stylist<br/>Chat, Moodboards]
    TabBar --> Profile[Profile<br/>Style Profile, Settings]
```

- Five-tab primary navigation keeps the core loop (see, own, plan, discover, manage) reachable within one tap.
- Try-On is accessed contextually (from an outfit, wardrobe item, or marketplace listing) rather than as its own tab, since it is always performed *on* something.
- Search is globally accessible via a persistent header affordance rather than consuming a tab slot.

---

## 4. Onboarding Flow Design

Onboarding is designed to deliver a "wow" personalization moment within the first session:

1. Account creation (minimal friction — social login prioritized).
2. Style Quiz (≤3 minutes, visual/tap-based, not text-heavy).
3. Optional Color Analysis + Body Shape Analysis (clearly marked optional but framed with value: "Unlock precise recommendations").
4. Avatar Creation (can be deferred; a placeholder avatar is used until completed).
5. Immediate payoff screen: first personalized outfit recommendation shown before any wardrobe upload is required, using Marketplace/catalog items to prove value instantly.
6. Prompt to add first Wardrobe items, framed as "make this even more you."

This sequencing ensures value is demonstrated before the higher-effort ask (wardrobe cataloguing).

---

## 5. Empty States

Every list-based screen has a designed empty state that guides the next action rather than showing a blank void:

| Screen | Empty State Message | Primary CTA |
|---|---|---|
| Wardrobe | "Your digital closet is empty. Add your first piece and let's get styling." | Add Item (camera) |
| Saved Looks | "No looks saved yet. Try on an outfit and save what you love." | Go to Recommendations |
| Wishlist | "Nothing here yet — tap the heart on anything you're eyeing." | Explore Feed |
| Moodboards | "Start a moodboard to capture the vibe you're building toward." | Create Moodboard |

---

## 6. Error & Degraded-State UX

- AI service degradation never presents a raw error code; copy is written in plain, reassuring language (e.g., "Styling suggestions are taking a bit longer than usual — here are your recently saved looks in the meantime.")
- Form validation errors appear inline, adjacent to the offending field, at the moment of blur — not only on submit.
- Network loss is communicated via a persistent, dismissible banner, not a modal that blocks cached content.

---

## 7. Microcopy Voice & Tone

VibeFit's voice is: **knowledgeable, warm, and never condescending** — like a trusted stylist friend, not a salesperson or a clinical algorithm.

| Do | Avoid |
|---|---|
| "This olive tone brings out the warmth in your coloring." | "Color Match Score: 87%" |
| "You haven't worn this in a while — let's bring it back." | "Item unused for 90 days." |
| "Let's find your fit." | "Please select body type." |

All body-shape and fit-related copy is reviewed against an inclusivity checklist: no language implying a "flaw" to correct, no gendered assumptions unless the user has specified preferences.

---

## 8. Gestures & Micro-interactions

| Gesture | Action |
|---|---|
| Swipe right on recommendation card | Accept / Save to Looks |
| Swipe left on recommendation card | Reject (prompts optional reason) |
| Long-press wardrobe item | Quick actions menu (wear log, archive, try-on) |
| Pull-to-refresh (Feed, Wardrobe) | Refresh content |
| Pinch/drag on Try-On viewer | Rotate/zoom avatar |

---

## 9. Accessibility-First Interaction Design

Full compliance detail in `16_Accessibility.md`; core interaction commitments:

- No interaction is gesture-only without a tappable-button equivalent (e.g., swipe-to-accept always has a visible Accept button).
- All AI-generated imagery (try-on renders, avatars) includes descriptive alt text summarizing the outfit for screen reader users.
- Color is never the sole indicator of state (e.g., "needs review" uses an icon + text label, not just an amber tint).

---

## 10. Design Review Checklist

Before a screen ships, it must pass:

- [ ] Single, clear primary action identifiable within 2 seconds of viewing
- [ ] Loading, error, empty, and (if AI-dependent) degraded states all designed
- [ ] Copy reviewed against voice/tone and inclusivity guidelines
- [ ] Meets contrast and touch-target accessibility minimums in both Light and Dark themes
- [ ] Responsive behavior verified at 375px, 768px, and 1024px+ breakpoints

---

*Previous: [`08_AI_Architecture.md`](08_AI_Architecture.md) · Next: [`10_Design_System.md`](10_Design_System.md)*
