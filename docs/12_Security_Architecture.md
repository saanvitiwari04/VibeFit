# Security Architecture

**Version:** 1.0.0
**Author:** VibeFit Security Engineering Team
**Status:** Active
**Last Updated:** 2026-07-03

**Purpose:** Define VibeFit's security architecture, threat model, data protection controls, and privacy-by-design measures, with particular attention to the sensitivity of body/biometric-adjacent data.

---

## 1. Security Principles

1. **Privacy by design.** Biometric-adjacent data (selfies, body photos, measurements) is treated as maximally sensitive; minimized, ephemeral where possible, and never used beyond its consented purpose.
2. **Defense in depth.** No single control is relied upon; network, application, and data-layer protections are layered.
3. **Least privilege.** Every service, user role, and integration has the minimum access necessary.
4. **Secure by default.** New features ship with restrictive defaults (e.g., new profile fields default to private) requiring explicit user action to loosen.
5. **Assume breach.** Systems are designed to limit blast radius and enable rapid detection/response, not solely to prevent intrusion.

---

## 2. Threat Model Summary (STRIDE-Based)

| Threat Category | Key Risks | Primary Mitigations |
|---|---|---|
| Spoofing | Account takeover, fake designer storefronts | MFA, strong password policy, designer verification review |
| Tampering | Manipulated try-on renders, tag injection | Signed URLs for media, server-side validation of all AI outputs before persistence |
| Repudiation | Disputed marketplace orders/payments | Immutable audit log for financial transactions |
| Information Disclosure | Leakage of body/biometric data, wardrobe contents | Encryption at rest/in transit, strict access control, ephemeral photo storage |
| Denial of Service | AI endpoint flooding (costly GPU inference) | Rate limiting, WAF, autoscaling with cost ceilings |
| Elevation of Privilege | Unauthorized access to admin/designer functions | RBAC enforced server-side, never trusting client-supplied roles |

---

## 3. Authentication & Session Security

- Passwords hashed with **Argon2id** (memory-hard, tuned per OWASP guidance).
- Access tokens: JWT, 15-minute TTL, signed with rotated asymmetric keys (RS256).
- Refresh tokens: opaque, stored hashed server-side, 30-day TTL, rotated on every use with **refresh token family invalidation** on detected reuse (replay attack indicator).
- Optional MFA (TOTP/SMS) for all accounts; **mandatory MFA** for designer/seller accounts and any account with administrative privileges.
- Session revocation supported (log out of all devices), immediately invalidating all outstanding refresh tokens for the account.

---

## 4. Data Classification

| Class | Examples | Handling |
|---|---|---|
| **Restricted** | Raw body/face photos, precise body measurements, payment card data | Ephemeral processing only; encrypted at rest if temporarily stored; never logged; PCI scope isolated to payment processor |
| **Confidential** | Derived body shape/color season, wardrobe contents, chat transcripts, order history | Encrypted at rest, access-controlled, retained per policy in `04_Database_Design.md` §6 |
| **Internal** | Aggregated/anonymized analytics, model training metrics | Access limited to authorized engineering roles |
| **Public** | Published marketplace listings, public profile content (per user's own visibility setting) | No special handling beyond integrity controls |

---

## 5. Data Flow — Sensitive Image Handling

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant AnalysisSvc as Color/Body Analysis Service
    participant EphemeralStore as Ephemeral Encrypted Storage
    participant ProfileDB

    Client->>Gateway: Upload selfie (TLS 1.3)
    Gateway->>AnalysisSvc: Forward (short-lived signed URL, not raw bytes through gateway logs)
    AnalysisSvc->>EphemeralStore: Store encrypted, TTL=24h
    AnalysisSvc->>AnalysisSvc: Run inference
    AnalysisSvc->>ProfileDB: Persist ONLY derived result (season, palette)
    AnalysisSvc-->>Client: Return result
    Note over EphemeralStore: Auto-purge job deletes raw image within 24h<br/>unless user explicitly opts to retain
```

- Raw images are never included in application logs, error reports, or analytics events.
- If a user opts to retain their calibration photos (for faster avatar regeneration), retained images are stored in the Confidential tier with the same encryption standard but without the 24h TTL, and are deletable independently at any time from Settings.

---

## 6. Encryption Standards

| Layer | Standard |
|---|---|
| Data in transit | TLS 1.3 minimum, HSTS enforced, certificate pinning on mobile clients for API Gateway host |
| Data at rest (database) | AES-256, transparent data encryption at the storage layer |
| Data at rest (object storage) | AES-256 server-side encryption, per-object access via short-lived signed URLs (max 15 min TTL) |
| Secrets | Managed secrets service (e.g., AWS Secrets Manager/HashiCorp Vault) with automatic rotation |
| Inter-service traffic | mTLS via service mesh |

---

## 7. Access Control

- **RBAC roles:** `user`, `designer`, `support_agent`, `content_moderator`, `admin`. Role checks enforced server-side on every request; never inferred from client state.
- **Resource-level authorization:** Ownership checks (e.g., a wardrobe item's `user_id`) enforced in the service layer for every read/write, independent of role, to prevent horizontal privilege escalation (user A accessing user B's data).
- **Admin access:** All internal admin tooling requires MFA, is accessible only via VPN/private network, and every admin action is logged to an immutable audit trail with actor, action, target, and timestamp.

---

## 8. Application Security Controls

- **OWASP ASVS Level 2** baseline for all externally facing services (`NFR-SEC-002`).
- Input validation and output encoding enforced at the API boundary (DTO validation, per `07_Backend_Architecture.md` §4) to prevent injection (SQL, NoSQL, command).
- Parameterized queries / ORM usage exclusively — no raw string-concatenated SQL.
- Content Security Policy (CSP), X-Frame-Options, and standard security headers enforced on the web app.
- File upload validation: strict MIME-type and file-signature checking (not extension-based), size limits, and malware/AV scanning on all uploaded media before processing.
- AI-generated content (try-on renders, chat responses) passes through a content-safety filter before being surfaced to users or persisted (per `08_AI_Architecture.md` §7).

---

## 9. Dependency & Supply Chain Security

- Software Composition Analysis (SCA) scanning on every build (e.g., Snyk/Dependabot); critical/high vulnerabilities block merge (`NFR-SEC-003`).
- Container images built from minimal base images, scanned for OS-level vulnerabilities before deployment.
- Signed commits and branch protection rules required on all production-deploying branches.
- Third-party AI model providers reviewed for data-handling agreements; contractual prohibition on training on VibeFit user imagery without explicit separate opt-in (`NFR-CONSTRAINT-003`).

---

## 10. Payment Security

- All payment card handling delegated to a PCI-DSS Level 1 certified payment processor via tokenization; raw card data never transits or is stored on VibeFit infrastructure (`NFR-COMPLY-002`).
- Designer payout details (bank/account info) are stored encrypted and access-restricted to the payout reconciliation job and the designer's own account view.

---

## 11. Privacy & Regulatory Compliance

- **Consent management:** Explicit, granular consent captured for biometric-adjacent processing (Color/Body Analysis, Avatar photo-based creation), separate from general Terms of Service acceptance, with the ability to withdraw consent at any time (which halts and purges related processing).
- **Data Subject Rights:** Users can (a) export their data in a structured format, (b) request correction of inaccurate derived data (already supported via override fields), and (c) request full deletion — all self-serviceable in Settings, fulfilled within regulatory timeframes (GDPR: without undue delay, max 1 month; extendable per DPDP requirements).
- **Data residency:** Where required by regulation, user data for residents of specific jurisdictions is stored in region-specific infrastructure (addressed in the multi-region scaling path, `03_System_Architecture.md` §8).
- **Children's data:** VibeFit is not directed at children under 16; age-gating is enforced at registration, and accounts found to belong to underage users are suspended and data purged.

---

## 12. Incident Response

```mermaid
flowchart LR
    Detect[Detection<br/>Alerts, Monitoring, Reports] --> Triage[Triage & Severity Classification]
    Triage --> Contain[Containment<br/>Isolate affected systems/credentials]
    Contain --> Eradicate[Eradication<br/>Remove root cause]
    Eradicate --> Recover[Recovery<br/>Restore normal operation]
    Recover --> PostMortem[Post-Incident Review<br/>Blameless retrospective]
    PostMortem --> Notify{Regulatory/User<br/>Notification Required?}
    Notify -->|Yes| Disclose[Notify affected users/regulators<br/>per legal timelines]
    Notify -->|No| Close[Close incident, update runbooks]
    Disclose --> Close
```

- Security incidents are classified SEV1–SEV4; SEV1 (active data breach or full outage with data-risk implications) triggers immediate executive and legal notification.
- A documented breach-notification runbook ensures compliance with applicable notification timelines (e.g., 72 hours under GDPR).

---

## 13. Security Testing

- Annual third-party penetration testing covering API, mobile, and web surfaces.
- Continuous automated DAST/SAST scanning integrated into CI/CD (see `14_Testing_Strategy.md` and `13_Deployment.md`).
- Bug bounty program (post-launch maturity milestone) to crowdsource vulnerability discovery.

---

*Previous: [`11_User_Flows.md`](11_User_Flows.md) · Next: [`13_Deployment.md`](13_Deployment.md)*
