# Contributing

**Version:** 1.0.0
**Author:** VibeFit Engineering Team
**Status:** Active
**Last Updated:** 2026-07-03

**Purpose:** Define how engineers contribute code and documentation to the VibeFit monorepo — branching, commits, review, and release conventions — so contributions are consistent and reviewable without back-and-forth on process.

---

## 1. Branching Model

VibeFit uses **trunk-based development** with short-lived feature branches merging into `develop`, and periodic `release/*` branches cut for staging/production promotion (see `13_Deployment.md` §2–§3).

```mermaid
gitGraph
    commit id: "main"
    branch develop
    checkout develop
    commit id: "feat: wardrobe upload"
    branch feat/tryon-tier2
    checkout feat/tryon-tier2
    commit id: "wip: enhanced render"
    commit id: "test: render fallback"
    checkout develop
    merge feat/tryon-tier2
    branch release/2026-07-a
    checkout release/2026-07-a
    commit id: "chore: release prep"
    checkout main
    merge release/2026-07-a tag: "v2026.07.a"
```

### Branch Naming
| Prefix | Use |
|---|---|
| `feat/` | New feature work |
| `fix/` | Bug fixes |
| `chore/` | Tooling, deps, non-user-facing changes |
| `refactor/` | Internal restructuring, no behavior change |
| `docs/` | Documentation-only changes |
| `hotfix/` | Urgent production fix, branched from `main` |

Feature branches should live no longer than **5 business days**; longer-running work is split into smaller, flag-gated increments (`NFR-MAINT-003`) rather than one large branch.

---

## 2. Commit Conventions

VibeFit follows **Conventional Commits**:

```
<type>(<scope>): <short summary>

<optional body>

<optional footer — e.g., Closes #123>
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, `ci`.

**Examples:**
```
feat(wardrobe): add underused-item surfacing to closet insights
fix(tryon): correct fallback trigger when garment image is low-res
docs(api): document travel packing assistant endpoints
```

Commit messages are linted in CI (`commitlint`); non-conforming commits block merge on the PR.

---

## 3. Pull Request Process

1. Open a PR against `develop` (or `main` for `hotfix/*`) with a filled-out PR template: summary, linked issue/requirement ID (e.g., `FR-WARDROBE-007`), screenshots/recordings for UI changes, and a testing checklist.
2. Automated CI must pass in full (lint, unit, integration, SAST/SCA, coverage threshold) before review is requested — see `14_Testing_Strategy.md`.
3. At least **one approving review** from a `CODEOWNERS`-mapped reviewer is required; PRs touching PII/biometric data, payments, or auth additionally require a Security Engineering review (`12_Security_Architecture.md`).
4. PRs should be scoped to a single logical change; large PRs (>500 lines diff, excluding generated/lock files) are expected to be split unless justified in the description.
5. Squash-merge is the default merge strategy to keep `develop` history linear and readable.

### PR Review Checklist (Reviewer)
- [ ] Meets the linked functional/non-functional requirement
- [ ] Tests added/updated and meaningful (not just coverage padding)
- [ ] No secrets, credentials, or raw sensitive sample data committed
- [ ] Accessibility and error/loading/empty states considered for UI changes
- [ ] Feature is behind a flag if it changes user-facing behavior
- [ ] Documentation (`docs/`, API spec, changelog) updated if behavior changed

---

## 4. Coding Standards

- **TypeScript/JavaScript:** ESLint + Prettier configs shared via `packages/config`; strict TypeScript mode enabled repo-wide (`strict: true`), no implicit `any`.
- **Python:** `ruff` for linting/formatting, `mypy` for type checking on all AI service code; Pydantic models required for all API request/response schemas.
- **No commented-out code** merged to `develop` — use version control history instead.
- **No `console.log`/`print` debugging statements** in merged code — use the structured logger (`NFR-OBS-001`).

---

## 5. Testing Expectations for Contributors

Per `14_Testing_Strategy.md`: every PR introducing new business logic includes corresponding unit tests; every PR introducing/changing an API contract includes or updates the relevant integration/contract test. PRs that only refactor with no behavior change may rely on existing test coverage, verified by the reviewer.

---

## 6. Working with Feature Flags

New user-facing features must be wrapped in a feature flag from the first PR that introduces UI for them (`06_Frontend_Architecture.md` §14). The flag's default state, target rollout plan, and removal timeline (once fully rolled out, dead flags are removed within one release cycle) should be noted in the PR description.

---

## 7. Documentation Contributions

Documentation in `docs/` is versioned alongside code and follows the same PR review process. Material changes to an `Active` document require sign-off from the owning discipline listed in `README.md` §9. When a feature changes behavior described in the PRD, TRD, API spec, or architecture docs, the PR **must** update the relevant document(s) — documentation drift is treated as a bug.

---

## 8. Issue Triage & Labels

| Label | Meaning |
|---|---|
| `P0` | Blocking, drop-everything |
| `P1` | High priority, current sprint |
| `P2` | Normal priority, backlog |
| `bug` / `feature` / `tech-debt` / `security` | Type classification |
| `needs-design` / `needs-product` | Blocked pending non-engineering input |

---

## 9. Code of Conduct

Contributors are expected to engage respectfully and constructively in reviews, issues, and discussions. Disagreements are resolved through evidence and product/technical reasoning, escalated to the relevant discipline lead (per `README.md` §9 ownership) if unresolved at the PR level, never through unilateral overrides of another contributor's owned area.

---

## 10. Getting Help

- Architecture questions → `#eng-architecture`
- AI/ML questions → `#ai-engineering`
- Design system questions → `#design-eng`
- General onboarding → start at `README.md` and follow the "New Engineer Onboarding" reading path.

---

*Previous: [`18_Project_Structure.md`](18_Project_Structure.md) · Next: [`Glossary.md`](Glossary.md)*
