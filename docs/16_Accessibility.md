# Accessibility

**Version:** 1.0.0
**Author:** VibeFit Design & Engineering Team
**Status:** Active
**Last Updated:** 2026-07-03

**Purpose:** Define VibeFit's accessibility commitments, technical requirements, and validation process to achieve and maintain WCAG 2.2 Level AA conformance across all platforms.

---

## 1. Commitment

VibeFit is committed to being usable by people with a wide range of abilities, including visual, auditory, motor, and cognitive disabilities. Accessibility is treated as a baseline requirement for every feature, not a post-launch remediation task (`NFR-COMPLY-003`).

---

## 2. Conformance Target

**WCAG 2.2 Level AA**, applied consistently across the mobile apps (via platform accessibility APIs — iOS UIAccessibility/Android Accessibility) and the web app (via semantic HTML + ARIA).

---

## 3. Key Requirements by WCAG Principle

### 3.1 Perceivable
- **Color contrast:** All text/background and meaningful UI-component/background pairs meet ≥4.5:1 (normal text) or ≥3:1 (large text, UI components/graphics), verified for both Light and Dark themes (`10_Design_System.md` §2.3).
- **Non-text content:** All meaningful images (garment photos, avatar renders, try-on results) have descriptive alt text; decorative images are marked as such (`alt=""`) to be skipped by screen readers.
- **Color independence:** State is never communicated by color alone (e.g., "Needs Review" wardrobe items use an icon + text label, not just an amber border).
- **Text resizing:** UI supports up to 200% text scaling (web) / platform Dynamic Type (iOS) / font scale (Android) without loss of content or functionality — no fixed-height text containers that clip scaled text.
- **AI-generated imagery alt text:** Try-On renders and avatar images generate structured alt text describing the outfit (e.g., "Avatar wearing a cream blouse and olive midi skirt") rather than a generic "image" label, per `09_UI_UX_Guidelines.md` §9.

### 3.2 Operable
- **Keyboard accessibility (Web):** All interactive elements reachable and operable via keyboard alone, in a logical tab order matching visual layout; visible focus indicators on every focusable element (never `outline: none` without a replacement indicator).
- **No gesture-only actions:** Every swipe gesture (accept/reject recommendation, dismiss card) has an equivalent tappable button (`FR` requirement carried from `09_UI_UX_Guidelines.md` §9).
- **Touch target size:** Minimum 44x44px (iOS) / 48x48dp (Android) / 24x24px CSS (Web, per WCAG 2.2 SC 2.5.8) for all interactive elements.
- **Timing:** No time-limited interactions without an option to extend (e.g., MFA code entry provides ample time and a resend option); auto-advancing content (onboarding carousels) is pausable.
- **Motion:** All decorative/non-essential animations respect the OS-level "Reduce Motion" setting (`10_Design_System.md` §7).

### 3.3 Understandable
- **Consistent navigation:** Tab bar and core navigation patterns remain consistent across screens; no context-dependent reordering of primary navigation.
- **Input assistance:** Form fields have persistent (not placeholder-only) labels, clear inline error messages identifying the field and the fix needed, and input format hints shown proactively (e.g., password requirements) rather than only on error.
- **Reading level:** Microcopy written in plain language (per voice/tone guidelines in `09_UI_UX_Guidelines.md` §7), avoiding unnecessary jargon in user-facing AI rationale text.

### 3.4 Robust
- **Semantic structure:** Web app uses semantic HTML5 elements (`<nav>`, `<main>`, `<button>`) and correct ARIA roles/attributes only where semantic HTML is insufficient (e.g., custom Try-On rotate control gets `role="slider"` with `aria-valuenow`).
- **Screen reader compatibility:** All custom components (swipeable cards, bottom sheets, custom sliders) implement correct accessibility roles, states, and live-region announcements (e.g., "Outfit saved to your Looks" announced via `aria-live` / native accessibility announcement API) for dynamic content changes.
- **Name, Role, Value:** Every custom interactive component exposes an accessible name, role, and current value/state to assistive technology, tested against VoiceOver (iOS), TalkBack (Android), and NVDA/VoiceOver (Web).

---

## 4. Feature-Specific Accessibility Notes

| Feature | Consideration |
|---|---|
| Virtual Try-On viewer | Rotate/zoom gestures paired with accessible buttons (Next Angle, Zoom In/Out); rendered result described via structured alt text |
| Style Quiz | Visual-selection questions (e.g., aesthetic mood boards) include text alternatives/labels for each option, not image-only choices |
| Color Analysis result | Palette swatches include color names/hex alongside the visual swatch, not color-only presentation |
| Wardrobe grid | Each item card's accessible name includes category + color (e.g., "Black leather jacket"), not just "Item" |
| Stylist Chat | Streaming responses announced incrementally in a way that doesn't overwhelm screen reader users (chunked live-region updates, not per-character) |
| Camera capture (Wardrobe upload) | Manual entry fallback always available for users unable to use camera-based capture |

---

## 5. Testing & Validation Process

```mermaid
flowchart LR
    Design[Design Review] --> AutomatedDev[Automated Checks<br/>during Development - axe-core]
    AutomatedDev --> CI[CI Gate<br/>blocks new critical/serious violations]
    CI --> ManualQA[Manual QA<br/>Screen reader + keyboard walkthrough]
    ManualQA --> ReleaseGate[Release Accessibility Sign-off]
    ReleaseGate --> PostLaunch[Periodic Full Audit<br/>quarterly]
```

- **Automated:** `axe-core` integrated into frontend CI (`14_Testing_Strategy.md` §8); blocks merges introducing new critical/serious violations.
- **Manual:** Each release cycle, QA performs a screen-reader walkthrough (VoiceOver + TalkBack) and keyboard-only navigation pass on all new/changed core flows.
- **Periodic audit:** Quarterly full-app accessibility audit, including testing with real assistive-technology users where feasible, tracked to remediation with severity-based SLAs mirroring the security remediation process.

---

## 6. Accessibility in the Design Process

- Design review checklist (`09_UI_UX_Guidelines.md` §10) includes explicit accessibility criteria before a screen is considered ready for development.
- Figma components in the shared library include accessibility annotations (expected ARIA role, focus order, alt-text guidance) alongside visual specs, so engineers implement correctly without guesswork.

---

## 7. Accessibility Statement

VibeFit publishes a public Accessibility Statement describing current conformance status, known limitations, and a contact channel for users to report accessibility barriers, reviewed and updated at least twice yearly.

---

*Previous: [`15_Performance.md`](15_Performance.md) · Next: [`17_Roadmap.md`](17_Roadmap.md)*
