# Product Requirements Document (PRD) — Renewal & Rate-Shock Radar

> **Document Owner:** Product Manager Agent · **Version:** `v2.1` (Complete Functional PRD)  
> **Traceability:** [SPEC.md](file:///d:/Renewal%20Radar/SPEC.md) · [AGENTS.md](file:///d:/Renewal%20Radar/AGENTS.md) · [problem-and-market.md](file:///d:/Renewal%20Radar/docs/product/problem-and-market.md) · [personas-and-needs.md](file:///d:/Renewal%20Radar/docs/product/personas-and-needs.md) · [solution-approach.md](file:///d:/Renewal%20Radar/docs/product/solution-approach.md) · [open-questions.md](file:///d:/Renewal%20Radar/docs/product/open-questions.md) · [fdx-api-evaluation.md](file:///d:/Renewal%20Radar/docs/specs/fdx-api-evaluation.md)  
> **Scope Note:** This PRD is **technology-agnostic** (no stack, framework, or database selection). It defines functional behaviour, user flows, module inputs/outputs, business rules, and acceptance criteria for downstream architecture and build agents.

---

## 1. PRD Overview & Spine Summary

### 1.1 Core Product Thesis (`#3 Enables #2`)
**Renewal & Rate-Shock Radar** is an India Account Aggregator (AA)–inspired, **read-only Canadian mortgage renewal copilot**. Rather than asking for bank passwords or presenting disconnected calculators, it demonstrates how **narrow, purpose-bound, revocable read-only consent (`#3`)** unlocks **real household renewal decision support (`#2`)**.

### 1.2 Locked 3-Pillar Spine & Top Context Strip
Every homeowner screen and calculation is organized beneath a persistent **Top Context Strip** and **3 plain-English pillars**:

- **Top Context Strip (always visible):** Maturity countdown (`T-X days · Rate-hold window` milestone) + Read-only consent status badge (`ACTIVE / REVOKED / EXPIRED` · active account scope summary).
- **Pillar 1 — How much can I afford to pay?** Real monthly budget ceiling from chequing income/bills, stress-shock scenarios (`flat / +50 / +100 bps`), lump-sum prepayment vs. emergency cash runway, and amortization/frequency breathing-room lever. *(Lump-sum adjusted balance flows forward into Pillars 2 & 3.)*
- **Pillar 2 — What are my options?** Timing (`90–120d` rate-hold window, early renewal vs. wait), **Neutral Offer Scorecard** (Big 5, non-Big-5, and B-lenders compared fairly with zero stereotyping), and switch cost vs. savings break-even (surfacing OSFI B-20 straight-switch vs. collateral-charge friction).
- **Pillar 3 — What rate structure fits me?** Fixed vs. variable (`VRM` vs. `ARM`), term length (`1–2 / 3 / 5 yr`), and mid-term break-penalty risk (`IRD` vs. `3 months' interest`), sized to Pillar 1 headroom.

### 1.3 Non-Negotiable Scope Boundaries & Guardrails
| Guardrail | Functional Requirement |
| --- | --- |
| **Synthetic Data Only** | 100% synthetic Canadian borrower personas (`en-CA`, CAD). Zero real bank APIs, zero live credentials, zero real PII. |
| **Read-Only Phase 1** | Matches Canada's Consumer-Driven Banking Framework (CDBF) Phase 1: zero payment initiation, fund transfers, loan applications, or automated lender switching. |
| **Decision Support, Not Advice** | Every rate, payment, coverage, lump-sum, and checklist output must display: *"Illustrative simulation using synthetic data — not financial, legal, or tax advice."* |
| **Canadian Conventions** | Fixed-rate mortgages compound **semi-annually** (*Interest Act* s. 6). Variable-rate comparisons carry an explicit lender-terms caveat. |
| **Neutral Lender Scorecard** | Never stereotype B-lenders as "always pricier" or "last resort." All lender types are scored on identical objective dimensions. |
| **Server-Side Revocation Invariant** | Revoking consent must immediately block/purge financial reads at the API/data layer and emit an immutable anonymized audit event—never merely hide figures in UI state. |

---

## 2. Typical End-to-End User Journey & Flow

### 2.1 Step-by-Step Happy Path (`#3 → #2 → #3`)
1. **Persona Switcher & Landing (`#3` Entry Gate):** User selects a synthetic Canadian household (default: **Priya & Marco Patel, ON**; alternatives: **David Chen, BC** or **Amélie Gagnon, QC**) and views a zero-credential welcome screen explaining read-only CDBF Phase 1 boundaries.
2. **AA-Style Consent Grant:** User reviews purpose (`"Mortgage renewal readiness"`), required accounts (`mortgage_loan`, `chequing`), optional account toggle (`savings_tfsa_hisa`), lookback window (`fiDataRange`), and finite duration (`30` or `90` days), then clicks **Approve Consent** (`POST /consents`).
3. **Top Context Strip Activation:** App displays `T-X days` to maturity, rate-hold window status (e.g., `120–61d: Rate hold open`), and active consent badge (`ACTIVE · 90d · Scope`).
4. **Pillar 1 — Affordability & Lump-Sum Simulator:** User inspects baseline renewal quote vs. `flat / +50 / +100 bps` stress scenarios, reviews **Housing-Ready Coverage Ratio** from chequing cash flows, tests a **Lump-Sum Prepayment** (against annual cap & TFSA/HISA runway if scoped), and optionally tests the **Breathing-Room Lever** (amortization/frequency).
5. **Pillar 2 — Options, Rate-Hold & Neutral Scorecard:** User checks `90–120d` rate-hold timing, compares 3 pre-seeded or user-edited synthetic quotes (Big 5 / non-Big-5 / B-lender) on the **4-dimension Neutral Offer Scorecard**, and reviews switch break-even + OSFI B-20 / collateral-charge fit.
6. **Pillar 3 — Rate Structure & Penalty Risk:** User compares Fixed vs. Variable (`VRM` / `ARM`) and term lengths (`1–2 / 3 / 5 yr`), checking `IRD` vs. `3 months' interest` break-penalty exposure against Pillar 1 headroom.
7. **Dynamic Renewal & Negotiation Checklist:** Throughout steps 4–6, changing any rate, term, lump-sum, or manual escrow input live-updates the payment, coverage ratio, and tailored action checklist.
8. **Consent Ledger (Minimization, Revocation & Reset):** User opens the Consent Ledger, toggles `savings_tfsa_hisa` off/on (`PATCH /consents/{id}`) to verify server-side omission, clicks **Revoke Access** (`POST /consents/{id}/revoke`) to verify immediate purge of all live figures + anonymized audit log entry (`GET /audit-events`), and can click **Reset Demo State** to restart cleanly.

### 2.2 Flow & Branching Diagram (Happy Path + Error / Empty / Revoked States)

```text
[1. Persona Switcher / Landing]
   (Priya & Marco ON | David BC | Amélie QC)
            │
            ▼
[2. AA-Style Consent Grant] ──(Purpose + Req: Mortgage, Chequing + Opt: TFSA/HISA + 30/90d)
            │
            ▼ POST /consents -> ACTIVE
[3. Top Context Strip] <───────────────────────────────────────────────────────────┐
   (T-X days · Rate-hold window · Consent Badge)                                   │
            │                                                                      │
            ├──[API Guard: 401/403 EXPIRED or REVOKED]──────────────────────────┐  │
            │                                                                   ▼  │
            ▼ ACTIVE                                            [M7 Blocked State] │
   ┌────────────────────────────────────────────────────────┐   • Purge all live $ │
   │ [4. Pillar 1: Affordability & Lump Sum]                │   • Show reason +    │
   │   • Escrow MISSING? -> Warn (never $0) + manual input  │     Audit Event link │
   │   • Empty Txns []?  -> Coverage = "N/A" (P&I stays on) │   • Renew / Reset    │
   │   • TFSA Excluded?  -> Omit balance; manual lump-sum OK│                      │
   └────────┬───────────────────────────────────────────────┘                      │
            │ (Adjusted Balance + Coverage Headroom flow forward)                  │
            ▼                                                                      │
   ┌────────────────────────────────────────────────────────┐                      │
   │ [5. Pillar 2: Options & Neutral Scorecard]             │                      │
   │   • 90-120d Rate Hold · Early Renewal vs Wait          │                      │
   │   • 4-Dim Neutral Scorecard (No B-lender stereotyping) │                      │
   │   • ChargeType: STANDARD (B-20) / COLLATERAL / UNKNOWN │                      │
   └────────┬───────────────────────────────────────────────┘                      │
            │                                                                      │
            ▼                                                                      │
   ┌────────────────────────────────────────────────────────┐                      │
   │ [6. Pillar 3: Rate Structure & Penalty Risk]           │                      │
   │   • Fixed (semi-annual) vs Variable (VRM/ARM caveat)   │                      │
   │   • Term (1-2/3/5 yr) · Penalty (IRD / 3-mo / MISSING) │                      │
   └────────┬───────────────────────────────────────────────┘                      │
            │ (Any Pillar 1/2/3 edit live-updates M6)                              │
            ▼                                                                      │
   [7. Dynamic Renewal & Negotiation Checklist (M6)]                               │
            │                                                                      │
            ▼                                                                      │
   [8. Consent Ledger (M1)]                                                        │
     ├── Toggle TFSA/HISA Off/On (PATCH /consents/{id}) ───────────────────────────┘
     ├── Click "Revoke Access" (POST /consents/{id}/revoke) ──> [M7 Blocked State] + Audit Log
     └── Click "Reset Demo State" ────────────────────────────> [1. Persona Switcher / Landing]
```

---

## 3. High-Level Module / Feature Breakdown (`M1`–`M7`)

### `M1` — Consent Grant, Ledger & Audit Engine
| Attribute | Specification |
| --- | --- |
| **Purpose / User Feature** | Enables AA-style, purpose-bound, time-limited read-only consent creation, ongoing inspection, data-minimization toggling, one-click revocation, and immutable anonymized audit logging. |
| **Inputs** | • **User controls:** `personaId`, `scopedAccountIds[]` (required: `mortgage_loan`, `chequing`; optional: `savings_tfsa_hisa`), `durationDays` (`30 \| 90`), `TFSA/HISA` toggle in Ledger, **Revoke Access** action, **Reset Demo State** action.<br>• **System / AA-pattern defaults:** `purpose` (`{ code: "MORTGAGE_RENEWAL_READINESS", text }`), `fiDataRange` (`from`/`to`), `fetchType` (`PERIODIC \| ONE_TIME`), `frequency` (`{ unit: "DAY", value: 1 }`). |
| **Outputs** | • `ConsentGrant` record (`consentId`, `status`: `ACTIVE \| REVOKED \| EXPIRED`, `createdAt`, `expiresAt`, `revokedAt?`, `scopedAccountTypes[]`).<br>• Live expiry countdown & active scope badge in Top Context Strip.<br>• Chronological anonymized audit log (`eventId`, `consentId`, `type`: `CONSENT_GRANTED \| SCOPE_UPDATED \| CONSENT_REVOKED \| CONSENT_EXPIRED \| READ_BLOCKED_*`, `timestamp`, `summary`). |
| **Business Rules** | 1. **Zero credentials:** Never display username, password, or security-question inputs.<br>2. **Required vs. Optional:** Cannot deselect `mortgage_loan` or `chequing`; `savings_tfsa_hisa` is freely toggleable at grant and in Ledger (`PATCH /consents/{id}` emits `SCOPE_UPDATED`).<br>3. **Server-side revocation invariant:** `POST /consents/{id}/revoke` immediately transitions status to `REVOKED`, invalidates/purges all financial data reads at the API layer, and logs `CONSENT_REVOKED`.<br>4. **Post-revocation privacy (`OQ-04`):** Retain **anonymized audit metadata only** (zero balances, names, or PII) and provide an explicit **Reset Demo State** control for repeatable walkthroughs. |

---

### `M2` — Read-Only Account & Cash-Flow Ingestion
| Attribute | Specification |
| --- | --- |
| **Purpose / User Feature** | Fetches scoped FDX-aligned mock banking data (`GET /accounts`, `GET /accounts/{id}/transactions`), enforces active consent & data-minimization scope server-side, and tags Canadian mortgage metadata gaps cleanly. |
| **Inputs** | • **Auth header:** `X-Consent-Id: <consentId>`.<br>• **FDX Read-Only Loan Fields:** `principalBalance`, `interestRatePct`, `compounding`, `remainingAmortMonths`, `scheduledPaymentAmount`, `paymentFrequency`, `maturityDate`, `currentLenderLabel`, `rateType`, `termMonths`, `escrowStatus`, `monthlyEscrowAmount`, `chargeType`, `insuranceStatus`, `prepaymentCapPct`, `penaltyMethod`.<br>• **FDX Read-Only Deposit / Savings Fields:** `chequing` recurring `transactions[]` (`amount`, `category`, `date` within `fiDataRange`); optional `savings_tfsa_hisa` `currentBalance`. |
| **Outputs** | • Scoped account payload + aggregated recurring net monthly income & non-housing fixed bills.<br>• Explicit gap flags: `escrowStatus` (`PROVIDED \| MISSING`), `chargeType` (`STANDARD \| COLLATERAL \| UNKNOWN`), `prepaymentCapPct` (`number \| null`), `penaltyMethod` (`IRD \| THREE_MONTH_INTEREST \| OPEN_AT_MATURITY \| MISSING`).<br>• Exclusion flag when `savings_tfsa_hisa` is out of scope. |
| **Business Rules** | 1. **Consent Guard:** Every read validates `status === "ACTIVE"` and `now < expiresAt`; otherwise returns `401/403` with zero financial fields and emits `READ_BLOCKED_*`.<br>2. **Data-Minimization Filter:** If `savings_tfsa_hisa` is excluded, omit it from `GET /accounts` and return `403 ACCOUNT_NOT_SCOPED` on `/transactions`.<br>3. **No Silent Zeroing:** Missing `monthlyEscrowAmount` must return `escrowStatus: "MISSING"` and `null`—never `0`.<br>4. **Read-Only Guarantee:** Zero write, payment, or transfer endpoints exist. |

---

### `M3` — Affordability, Stress-Shock & Lump-Sum Simulator *(Pillar 1)*
| Attribute | Specification |
| --- | --- |
| **Purpose / User Feature** | Answers *"How much can I afford to pay?"* using real chequing cash flows, Canadian semi-annual compounding, stress-shock deltas, lump-sum vs. cash-runway trade-offs, and a breathing-room lever. |
| **Inputs** | • **From `M2`:** `principalBalance`, `interestRatePct`, `remainingAmortMonths`, `scheduledPaymentAmount`, `escrowStatus`, `monthlyEscrowAmount`, `prepaymentCapPct`, recurring net monthly income, non-housing fixed bills, optional `TFSA/HISA` `currentBalance`.<br>• **Synthetic Baseline (`OQ-06`):** Baseline renewal quote (e.g., `4.49%` illustrative) + stress chips (`flat`, `+50 bps`, `+100 bps`, optional `-50 bps`).<br>• **User Controls:** Lump-sum prepayment `$`, optional manual property-tax estimate (`OQ-09`), breathing-room lever (amortization extension / payment frequency toggle). |
| **Outputs** | • Simulated monthly P&I, payment delta vs. current contract payment, and total monthly housing cost (P&I + tax/escrow when known).<br>• **Housing-Ready Coverage Ratio** + status band badge (`Comfortable`, `Tight`, `Strained`, or `N/A`).<br>• Adjusted principal balance (passed to `M4` & `M5`), prepayment-cap warning, and post-lump-sum TFSA/HISA runway (if scoped).<br>• *"Illustrative simulation using synthetic data — not financial, legal, or tax advice."* |
| **Business Rules** | 1. **Canadian Fixed Compounding (*Interest Act* s. 6):** Monthly rate factor `i = (1 + r/2)^(1/6) - 1`; Effective Annual Rate `EAR = (1 + r/2)^2 - 1`. Never use `r/12` for fixed rates.<br>2. **Housing-Ready Coverage Ratio (`OQ-05`):** `(Recurring net monthly income - Non-housing fixed bills) / (Simulated mortgage P&I + tax/escrow when known)`. Bands: **`>= 1.35x` Comfortable**, **`1.10x–1.34x` Tight**, **`< 1.10x` Strained**.<br>3. **Missing Escrow (`OQ-09`):** Never display `$0`. Show warning badge; if user enters manual estimate, tag it **"User-entered estimate (not from bank API)"**.<br>4. **Prepayment Cap:** If `prepaymentCapPct` is `null`, apply `[Illustrative: 15% cap placeholder]` and warn if pre-maturity lump sum exceeds cap (noting open payout at maturity).<br>5. **TFSA/HISA Omission:** When excluded, hide savings balance/runway hints; manual lump-sum input still works cleanly. |

---

### `M4` — Renewal Options, Rate-Hold & Neutral Offer Scorecard *(Pillar 2)*
| Attribute | Specification |
| --- | --- |
| **Purpose / User Feature** | Answers *"What are my options?"* by surfacing `90–120d` rate-hold timing, comparing renewal offers neutrally across lender types, and evaluating switch costs vs. savings break-even. |
| **Inputs** | • **From `M2` & `M3`:** `maturityDate` (`daysToMaturity`), `chargeType`, `insuranceStatus`, `currentLenderLabel`, adjusted `principalBalance` after lump sum.<br>• **Synthetic / Editable Quotes (`OQ-10`):** 3 pre-seeded neutral synthetic quotes (**Big 5**, **Non-Big-5 / Credit Union / Monoline**, **B-Lender**) with editable `ratePct`, `termMonths`, `rateType`, `switchFeeEstimate`, `prepaymentCapPct`, `portabilityFlag`, `rateHoldDays`. |
| **Outputs** | • Rate-hold milestone banner (`>120d` prep, `120–61d` hold open, `60–31d` compare/switch, `<=30d` urgent auto-renewal alert).<br>• **4-Dimension Neutral Offer Scorecard:** (1) Net Rate + Fees, (2) Penalty Method, (3) Flexibility & Prepayment, (4) Eligibility Fit.<br>• Switch break-even estimate & OSFI B-20 / collateral-charge friction badge. |
| **Business Rules** | 1. **Zero B-Lender Stereotyping:** Never label B-lenders as "always pricier" or "last resort," and never rank a prescriptive "Best Lender."<br>2. **OSFI B-20 Straight-Switch Context:** If `chargeType === "STANDARD"` and `insuranceStatus === "UNINSURED"`, note potential straight-switch stress-test exemption (Nov 21, 2024 rule). If `COLLATERAL` or `UNKNOWN`, warn of legal/discharge/HELOC-unlinking friction.<br>3. **Quebec Note (`OQ-01`):** For QC persona (`Amélie`), display concise informational note on civil-law *hypotheque* / notary closing mechanics.<br>4. **Live Recalculation:** Editing any quote rate/term/fee updates monthly payment, `M3` coverage ratio, and `M6` Checklist immediately. |

---

### `M5` — Rate Structure & Break-Penalty Risk Analyzer *(Pillar 3)*
| Attribute | Specification |
| --- | --- |
| **Purpose / User Feature** | Answers *"What rate structure fits me?"* by aligning fixed vs. variable choice, term length (`1–2 / 3 / 5 yr`), and mid-term break-penalty exposure to `M3` affordability headroom. |
| **Inputs** | • **From `M2` & `M3`:** `rateType`, `termMonths`, `penaltyMethod`, adjusted `principalBalance`, `M3` Coverage Ratio headroom.<br>• **User Controls:** Selected rate structure (`FIXED` vs. `VARIABLE` — `VRM` or `ARM`), selected term (`1–2 yr`, `3 yr`, `5 yr`), optional mobility/move-likelihood note. |
| **Outputs** | • Side-by-side payment certainty vs. rate-sensitivity summary.<br>• Penalty-method risk callout (`IRD` vs. `THREE_MONTH_INTEREST` vs. `MISSING`).<br>• Explicit variable-rate disclosure (`VRM` trigger-rate risk vs. `ARM` immediate payment shift). |
| **Business Rules** | 1. **Variable-Rate Assumption (`OQ-08`):** Use explicitly labelled illustrative **monthly-compounding** assumption for MVP variable quotes + caveat: *"Variable compounding varies by lender; payments or amortization can shift with prime."*<br>2. **Penalty Method Fallback:** If `penaltyMethod === "MISSING"`, never guess penalty dollars; prompt user to verify posted-rate vs. discounted-rate IRD vs. 3 months' interest in their contract.<br>3. **Live Sync:** Changing structure or term immediately updates `M3` payment/coverage and `M6` Checklist prompts. |

---

### `M6` — Dynamic Renewal & Negotiation Checklist
| Attribute | Specification |
| --- | --- |
| **Purpose / User Feature** | Converts live math and metadata flags into a structured, read-only action plan and lender/broker negotiation script grouped across 6 categories. |
| **Inputs** | • **From `M1`–`M5`:** `daysToMaturity`, `chargeType`, `insuranceStatus`, `escrowStatus`, `prepaymentCapPct`, `penaltyMethod`, `M3` Coverage Ratio band, lump-sum `$`, selected rate type & term, `TFSA/HISA` scope status, consent status. |
| **Outputs** | • Interactive read-only checklist grouped under: **Timing & Rate-Hold**, **Affordability & Cash Buffer**, **Neutral Offer Comparison**, **Switch Friction & Charge Type**, **Rate Structure & Penalties**, and **Questions to Ask**. |
| **Business Rules** | 1. **Dynamic Triggers:**<br>   - Maturity `>120d` → *"Mark T-120 rate-hold date"*; `120–31d` → *"Request written hold + 2 quotes"*; `<=30d` → *"Urgent auto-renewal default check"*.<br>   - `STANDARD` + `UNINSURED` → notes OSFI B-20 straight-switch eligibility; `COLLATERAL`/`UNKNOWN` → adds discharge/legal fee check.<br>   - `escrowStatus === "MISSING"` → injects municipal tax-bill verification.<br>   - Coverage `< 1.10x` (`Strained`) → elevates *"Budget stress & breathing-room review"*.<br>   - Lump sum `> 0` → flags annual cap vs. maturity timing; warns on cash buffer *only* if `TFSA/HISA` is scoped.<br>2. **Revocation Purge:** On `REVOKED` or `EXPIRED`, immediately strip all live dollar figures from checklist items. |

---

### `M7` — Error, Empty & Missing-Metadata State Handler
| Attribute | Specification |
| --- | --- |
| **Purpose / User Feature** | Guarantees safe, transparent degradation across every `SPEC.md` §4 error/empty state and Canadian metadata gap without crashes or misleading `$0` values. |
| **Inputs** | • API error codes (`401 CONSENT_REQUIRED`, `403 CONSENT_EXPIRED`, `403 CONSENT_REVOKED`, `403 ACCOUNT_NOT_SCOPED`, `404/405 READ_ONLY_PHASE_1`).<br>• Data-quality signals (`escrowStatus: "MISSING"`, `chargeType: "UNKNOWN"`, `penaltyMethod: "MISSING"`, `transactions: []`). |
| **Outputs** | • Clear user-facing state banners, recovery CTAs (*Renew Consent*, *View Audit Log*, *Reset Demo State*, *Add Tax Check to Checklist*), and zero stale financial figures on blocked states. |
| **Business Rules** | 1. **Expired / Revoked:** Immediately clear all live balances, payments, and ratios across `M3`, `M4`, `M5`, and `M6`; show anonymized audit reference.<br>2. **Empty Transaction History (`[]`):** Keep `M3` loan P&I math active; render Coverage Ratio as **`N/A — Insufficient history`**.<br>3. **Missing Escrow:** Never render `$0`; show warning badge + optional manual input tagged *"User-entered estimate"*.<br>4. **Zero Console/Runtime Errors:** All error/empty paths must render cleanly on desktop and mobile viewports. |

---

## 4. Traceability to `SPEC.md` §5 Acceptance Criteria

| `SPEC.md` §4 / §5 Requirement | Verification Scenario | Owning Modules |
| --- | --- | --- |
| **AA-Style Consent Grant (`§3.1`)** | User selects purpose, required (`mortgage` + `chequing`) & optional (`TFSA/HISA`) accounts, `30/90d` duration, and approves with zero password prompts. | `M1`, `M2` |
| **Revoking consent immediately hides live account figures & shows audit event (`§5.1`)** | Clicking **Revoke Access** in Consent Ledger blocks API reads (`403 CONSENT_REVOKED`), purges live dollar figures across `M3`–`M6`, and appends `CONSENT_REVOKED` to the anonymized audit log. | `M1`, `M2`, `M7` |
| **Changing renewal rate/term updates monthly payment, coverage ratio, and checklist (`§5.2`)** | Editing rate, term, fixed/variable, or lump sum in `M3`/`M4`/`M5` recalculates semi-annual fixed payment, Housing-Ready Coverage Ratio, and dynamic `M6` Checklist items live. | `M3`, `M4`, `M5`, `M6` |
| **Error State: Expired Consent (`§4`)** | Protected read after `expiresAt` returns `403 CONSENT_EXPIRED`, clears live figures, and prompts consent renewal. | `M1`, `M2`, `M7` |
| **Error State: Revoked Token (`§4`)** | Protected read with revoked consent ID returns `403 CONSENT_REVOKED` and logs `READ_BLOCKED_REVOKED`. | `M1`, `M2`, `M7` |
| **Error State: Missing Escrow / Tax-Reserve Metadata (`§4`)** | `escrowStatus: "MISSING"` (e.g., David Chen) never shows `$0`; displays warning + optional `"User-entered estimate"` input + Checklist prompt. | `M2`, `M3`, `M6`, `M7` |
| **Error State: Empty Transaction History (`§4`)** | `GET /accounts/{id}/transactions` returning `200 []` keeps loan math active and sets Coverage Ratio to `N/A — Insufficient history`. | `M2`, `M3`, `M7` |
| **Data-Minimization Toggle (`OQ-03`)** | Toggling `TFSA/HISA` off omits savings from `GET /accounts`, emits `SCOPE_UPDATED`, and keeps manual lump-sum simulation working. | `M1`, `M2`, `M3` |
| **Desktop + mobile walkthrough with zero console/runtime errors (`§5.3`)** | Full `#3 → #2 → #3` walkthrough + all error states pass on desktop and mobile viewports with 0 console/runtime errors. | `M1`–`M7` |
