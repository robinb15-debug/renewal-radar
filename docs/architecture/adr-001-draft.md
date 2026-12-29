# ADR-001 (Draft): Lean Prototype Architecture & Domain Math Boundaries

> **Status:** `Draft — pending Gate 1/2`  
> **Owner:** Tech Lead Agent  
> **Traceability:** [SPEC.md](file:///d:/Renewal%20Radar/SPEC.md) · [AGENTS.md](file:///d:/Renewal%20Radar/AGENTS.md) · [fdx-api-evaluation.md](file:///d:/Renewal%20Radar/docs/specs/fdx-api-evaluation.md) · [open-questions.md](file:///d:/Renewal%20Radar/docs/product/open-questions.md)

---

## 1. Context & Constraints

We are building a **local, zero-PII, read-only prototype** demonstrating Canada's CDBF Phase 1 / FDX-aligned mortgage renewal radar with India AA–style consent UX. Priorities:
1. Fast, reliable local demo (desktop + mobile, zero external service dependencies).
2. True **API/data-layer consent revocation** (never UI-only hiding).
3. Clean, testable **Canadian mortgage math** isolated from React components.
4. Lean footprint with crisp file-ownership boundaries for a 4-role build-agent roster.

### Doc-Drift & Product Alignment Notes (Flagged for Gate 1)
- **`OQ-03` vs. `OQ-04` drift:** [solution-approach.md](file:///d:/Renewal%20Radar/docs/product/solution-approach.md) lines 17 & 25 cite `OQ-04` for data-minimization toggle semantics. [open-questions.md](file:///d:/Renewal%20Radar/docs/product/open-questions.md) assigns **`OQ-03`** to data-minimization toggle semantics (`PATCH /consents/{id}`) and **`OQ-04`** to revocation persistence & audit-trail contract. This ADR uses `open-questions.md` as canonical until PM syncs the prose.
- **3-pillar spine `[Provisional — Gate 1]`:** PM is finalizing a leaner flow: **Top Context Strip** (`T-X days` + read-only consent status) → **Pillar 1** (*How much can I afford to pay?*) → **Pillar 2** (*Stay / switch / shop around?*) → **Pillar 3** (*What rate structure fits me?*). Layout boundaries below stay flexible enough to accommodate final copy without architecture churn.

---

## 2. Decision: Lean Cohesive Local-Demo Stack

| Layer | Recommended Choice | Why (Concise) |
| --- | --- | --- |
| **Frontend UI** | **Vite + React + TypeScript** | Instant HMR, lightweight SPA bundle, zero SSR complexity for a local read-only demo, strict shared types with server/math. |
| **Styling** | **CSS Modules / Design Tokens (vanilla CSS)** | Matches our zero-bloat keynote aesthetic; responsive desktop + mobile with zero runtime overhead. |
| **Mock API Server** | **Node.js + Hono + TypeScript** *(Express 5 acceptable fallback)* | Tiny, modern Web-Standard middleware pipeline, native TypeScript ergonomics via `tsx`, runs on localhost with zero DB setup. |
| **State Store** | **In-memory repository inside `server/`** *(seeded from `server/data/`)* | Fast, deterministic demo reset, guarantees zero persistence of synthetic financial data across restarts; anonymized audit log retained in memory per session (`OQ-04`). |
| **Unit / Contract Tests** | **Vitest** | Fast single-runner coverage for Canadian mortgage math, consent-revocation middleware, and schema contracts. |
| **E2E Browser QA** | **Playwright** | Verifies full consent → dashboard → simulator → revoke flow on **desktop & mobile** viewports with zero console/runtime errors (`SPEC.md` §5). |

### Rejected Alternatives
| Option | Why Rejected |
| --- | --- |
| **Next.js (App Router / SSR)** | Adds SSR/RSC complexity and server-component caching risks around immediate post-revocation data clearing — unnecessary for a local prototype. |
| **Client-Only MSW / Fake Fetch** | Weakens demonstration of the **real API-layer revocation invariant**; reviewers prefer inspecting real HTTP `403 CONSENT_REVOKED` responses. |
| **Python FastAPI + Separate TS Frontend** | Splits language runtimes and duplicates mortgage/type contracts across two ecosystems. |
| **Postgres / SQLite + Docker** | Heavyweight setup for a synthetic, single-presenter prototype that explicitly resets between walkthroughs. |

---

## 3. Repository Folder Layout (Aligned to Zero-Overlap Ownership)

```text
renewal-radar/
├── docs/
│   ├── product/                  # Product Manager (read-only for build agents)
│   ├── specs/
│   │   ├── README.md
│   │   ├── fdx-api-evaluation.md
│   │   └── fixtures/             # [specs-data-agent] Synthetic JSON seeds
│   ├── architecture/             # Tech Lead
│   ├── stakeholder-deck.html     # PM living deck
│   └── technical-deck.html       # Tech Lead living deck
├── server/
│   ├── data/                     # [specs-data-agent] Seed loader + typed synthetic datasets
│   ├── middleware/               # [backend-math-agent] consentGuard.ts (revocation/expiry/scope)
│   ├── routes/                   # [backend-math-agent] consents, audit, accounts, transactions
│   ├── store/                    # [backend-math-agent] in-memory consent + immutable audit store
│   └── index.ts                  # [backend-math-agent] Hono server entry (localhost:8787)
├── src/
│   ├── lib/mortgage/             # [backend-math-agent] Pure deterministic CA math + types
│   ├── app/                      # [frontend-ui-agent] Shell, routing/state, API client, disclaimers
│   ├── components/               # [frontend-ui-agent] Context strip, 3 pillars, Consent Ledger
│   └── styles/                   # [frontend-ui-agent] Tokens & responsive CSS
└── tests/
    ├── unit/                     # [qa-audit-agent] Math edge cases + schema validation
    ├── api/                      # [qa-audit-agent] Revocation, expiry, scope-minimization tests
    └── e2e/                      # [qa-audit-agent] Playwright desktop + mobile walkthroughs
```

---

## 4. Server-Side Revocation Middleware Invariant

`[Grounded Fact]` Per `AGENTS.md` Guardrail #5, revocation **must** be enforced at the API/data layer — never merely hidden in React state.

```mermaid
flowchart LR
    UI["Browser UI (React)"] -->|"GET /api/v1/accounts\nX-Consent-Id"| G["consentGuard Middleware"]
    G --> C1{"Consent exists?"}
    C1 -- No --> E401["401 CONSENT_REQUIRED\n(no data)"]
    C1 -- Yes --> C2{"Status == REVOKED?"}
    C2 -- Yes --> A1["Emit READ_BLOCKED_REVOKED"] --> E403R["403 CONSENT_REVOKED\n(no data)"]
    C2 -- No --> C3{"now > expiresAt?"}
    C3 -- Yes --> A2["Mark EXPIRED + emit\nCONSENT_EXPIRED / READ_BLOCKED"] --> E403E["403 CONSENT_EXPIRED\n(no data)"]
    C3 -- No --> F["Scope Filter\n(only scopedAccountIds)"]
    F --> D["Read synthetic store\n+ apply fiDataRange"]
```

### Hard Rules
1. **Single middleware chokepoint:** Every `/api/v1/accounts*` handler mounts `consentGuard`. No route reads `server/data/` directly without passing through `consentGuard`.
2. **Immediate client purge on revoke:** `POST /consents/{id}/revoke` marks `status = "REVOKED"`, records `revokedAt`, emits immutable anonymized `CONSENT_REVOKED`, and returns `200`. Frontend clears all in-memory account/cash-flow state immediately (and discards stale in-flight fetches via AbortController / consent-epoch check).
3. **Zero PII in audit trail:** `GET /audit-events` returns only `eventId`, `consentId`, `type`, `timestamp`, and neutral summary strings — safe to stay visible after revocation (`OQ-04`).
4. **Read-only route surface:** No `POST/PUT/PATCH/DELETE` route exists for payments, transfers, accounts, or lender switching.

---

## 5. Canadian Mortgage Math Boundaries (`src/lib/mortgage/`)

All math lives in **pure, side-effect-free TypeScript functions** with explicit assumption metadata returned alongside every numeric result (so UI components never silently display unqualified numbers):

| Module | Responsibility | Key Domain Rule / Caveat |
| --- | --- | --- |
| `compounding.ts` | Effective periodic rate & P&I payment calculation | **`[Grounded Fact]` Fixed-rate:** semi-annual compounding per *Interest Act* s. 6 → `i_m = (1 + r/2)^(1/6) - 1`. **Variable:** `[Illustrative Assumption]` monthly compounding (`r/12`) flagged *"confirm lender terms (VRM vs. ARM)"*. |
| `prepayment.ts` | Lump-sum impact (balance, payment, interest saved), cap check & runway impact | Typical closed CA annual cap 10–20%; defaults to `[Illustrative Assumption: 15%]` when `prepaymentCapPct` is `null`, with manual override. Computes remaining TFSA/HISA runway months *only when scoped*. |
| `coverage.ts` | Cash-flow buffer, coverage ratio & breathing-room lever | Provisional default (`OQ-05`): `(netMonthlyIncome − nonHousingFixedBills) ÷ (simulatedPI + escrowIfKnown)`. Returns `escrowIncluded: boolean` + `status: "COMFORTABLE" \| "TIGHT" \| "STRAINED" \| "INSUFFICIENT_HISTORY"`. Bands (`≥1.35×`, `1.10–1.34×`, `<1.10×`) are illustrative. |
| `scorecard.ts` | Neutral lender-offer comparison & switch break-even | Compares **objective fields only**: rate, compounding, effective monthly P&I, total interest over term, prepayment cap, portability, rate-hold window, estimated switch fees (`discharge + legal + appraisal`), and **break-even months**. **No B-lender stereotyping or prescriptive "Winner" ranking.** |
| `checklist.ts` | Pure rule engine generating Pillar 1–3 checklist items | Reacts deterministically to `daysToMaturity` (`>120`, `120–61`, `60–31`, `≤30`), `chargeType` (`STANDARD` / `COLLATERAL` / `UNKNOWN`), `escrowStatus`, `penaltyMethod`, `lumpSum`, and consent scope. |

---

## 6. Cross-Cutting Non-Functional Decisions
- **CORS / Proxy:** Vite dev proxy forwards `/api/*` → `http://localhost:8787` so frontend uses same-origin relative URLs.
- **Formatting:** `en-CA` locale (`CAD $`, `YYYY-MM-DD`), Canadian terminology (*chequing*, *amortization*, *TFSA*, *HISA*, Quebec *hypotheque* note per `OQ-01`).
- **Disclaimers:** Shared constant exported from `src/lib/mortgage/constants.ts` ensures every simulation surface renders *"Illustrative simulation using synthetic data — not financial, legal, or tax advice."*
- **Error Hygiene:** Deterministic demo error scenarios (`expired`, `revoked`, `missing escrow`, `empty txns`) injected via persona/scenario selection without dirty code paths.

---

## 7. Open Technical Decisions for Gate 1 / Gate 2
1. Confirm **Hono** vs. **Express 5** for the tiny local mock server *(default: Hono)*.
2. Confirm **`OQ-03` (`PATCH /consents/{id}`)** in-place toggle vs. revoke-and-reissue *(default: `PATCH` per `open-questions.md`)*.
3. Confirm **`OQ-05` coverage ratio formula & bands** and **3-pillar UI framing** before locking `frontend-ui-agent` brief.
4. Confirm whether `docs/product/solution-approach.md` lines 17 & 25 should be corrected by PM to say `OQ-03`.
