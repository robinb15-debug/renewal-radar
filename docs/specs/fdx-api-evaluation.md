# FDX-Aligned Read-Only API Evaluation & Mock Contract Notes

> **Owner:** Tech Lead Agent · **Status:** Draft v1.0 (`[Provisional — Gate 1]`)  
> **Traceability:** [SPEC.md](file:///d:/Renewal%20Radar/SPEC.md) §2–§4 · [AGENTS.md](file:///d:/Renewal%20Radar/AGENTS.md) · [open-questions.md](file:///d:/Renewal%20Radar/docs/product/open-questions.md) · [solution-approach.md](file:///d:/Renewal%20Radar/docs/product/solution-approach.md)  
> **Redistribution Notice:** Original design notes and synthetic contract placeholders only. Zero restricted FDX specification files are reproduced here.

---

## 1. Executive Summary & Read-Only Scope Confirmation

`[Grounded Fact]` Canada's **Consumer-Driven Banking Framework (CDBF) Phase 1** is **strictly read-only**, covering chequing/savings, online investments, and lending/credit. Key verified anchors:
- **Oversight & Dispute Body:** Bank of Canada supervises participating entities; **OBSI** handles external complaints.
- **Technical Standard:** **FDX** designated via FDX Canada Council (**Nov 20, 2026**).
- **Prohibited / Deferred:** Screen-scraping is prohibited; **payment initiation / write actions are deferred to Phase 2**.

> **Zero Payment / Write Endpoints Guarantee:**  
> This prototype contract exposes **zero** payment initiation, fund transfer, account mutation, credit application, or automated lender-switching endpoints. The only state mutations in our mock server are **consent-lifecycle controls** (`POST /consents`, `POST /consents/{id}/revoke`, and provisional `PATCH /consents/{id}`).

---

## 2. Spec Pattern Evaluation: FDX v6 vs. India AA vs. UK/AU CDR

We adopt **FDX-aligned resource shapes** for banking data, **India AA (ReBIT) patterns** for the consent UX & grant model *(patterns only — not AA/Sahamati infrastructure)*, and borrow minimal transparency ideas from **UK/AU CDR**.

| Dimension | FDX v6 *(Data Standard — CA)* | India AA / ReBIT *(Pattern Borrow)* | UK Open Banking / AU CDR *(Reference)* | Prototype Decision |
| --- | --- | --- | --- | --- |
| **Role in Prototype** | Primary read-only account/loan/transaction vocabulary | Consent object & user-journey pattern | Plain-language scoping & audit clarity | FDX-shaped reads + AA-shaped consent grants |
| **Read-Only Fit** | Covers deposit, loan, investment accounts & transactions | Built for consent-gated FIU read access | Mature read-only account/transaction scopes | `[Grounded Fact]` Matches CDBF Phase 1 exactly |
| **Consent Metadata** | Strong OAuth/consent record concepts; variable lender UI conventions | Explicit `Purpose` (`code` + `text`), `FIDataRange` (`from`/`to`), `fetchType` (`ONE_TIME` / `PERIODIC`), `Frequency` | Strong duration caps & dashboard-level revocation | **Adopt India AA fields** inside `ConsentGrant` |
| **Revocation Semantics** | Revocable at data holder; immediate token invalidation expected | Explicit `REVOKED` state + consent artefact audit trail | Single-click dashboard revocation (`CDR` Consumer Dashboard) | **Server-enforced revocation + immutable anonymized audit log** |
| **CA Mortgage Depth** | General loan fields exist; Canadian-specific fields (escrow, charge type, prepayment cap, penalty method) are inconsistent/optional | Not mortgage-focused | Not Canada-specific | **Explicit gap flags + `MISSING`/`UNKNOWN` fallbacks** (§4 below) |

### India AA Patterns Borrowed Inside `ConsentGrant` (Patterns Only)
- **`purpose`**: `{ code: "MORTGAGE_RENEWAL_READINESS", text: "Assess mortgage renewal shock, cash-flow buffer, and options (read-only)" }`
- **`fiDataRange`**: `{ from: "2026-06-01", to: "2026-12-28" }` (bounds transaction lookback window)
- **`fetchType`**: `"ONE_TIME" | "PERIODIC"` (default `"PERIODIC"` for demo refresh; `"ONE_TIME"` supported conceptually)
- **`frequency`**: `{ unit: "DAY", value: 1 }` (illustrative read cadence within the active 30/90-day window)

---

## 3. Lean 3-Pillar Minimum Field Matrix `[Provisional — Gate 1]`

Aligned to the PM's leaner **3-pillar spine** (*Top Context Strip → Pillar 1 → Pillar 2 → Pillar 3*), minimizing requested data to only what each view needs:

| Surface | User Question | Minimum Fields Required | Source Account Scope | Optional / Fallback Handling |
| --- | --- | --- | --- | --- |
| **Top Context Strip** | *When do I renew & is access active?* | `maturityDate`, `daysToMaturity`, `consentStatus`, `expiresAt`, `accountScopeSummary` | `mortgage_loan` + `ConsentGrant` | Banner switches to blocked state if revoked/expired. |
| **Pillar 1 — Affordability & Buffer** | *How much can I afford to pay?* (incl. lump sum vs. runway & breathing-room lever) | Loan: `principalBalance`, `interestRatePct`, `compounding`, `remainingAmortMonths`, `scheduledPaymentAmount`, `paymentFrequency`, `escrowStatus`, `monthlyEscrowAmount?`, `prepaymentCapPct?` · Chequing: recurring `amount`, `category`, `date` (for income/bills buffer) · Optional TFSA/HISA: `currentBalance` | `mortgage_loan` *(req)*, `chequing` *(req)*, `savings_tfsa_hisa` *(opt)* | Missing escrow → never `$0` (`MISSING` badge + optional manual input). Empty txns → `N/A` ratio. Excluded TFSA/HISA → manual lump-sum still works. |
| **Pillar 2 — Stay / Switch / Shop** | *Stay / switch / shop around?* (incl. 90–120d rate hold, neutral scorecard, switch break-even) | `maturityDate` (rate-hold window), `chargeType`, `insuranceStatus`, `currentLenderLabel`, synthetic comparison quotes (`lenderLabel`, `ratePct`, `termMonths`, `rateType`, `switchFeeEstimate`, `prepaymentCapPct`, `portabilityFlag`, `rateHoldDays`) | `mortgage_loan` + synthetic quote set *(no bank API write)* | `chargeType: "UNKNOWN"` triggers OSFI B-20 switch-friction warning. Neutral scorecard — **no B-lender stereotyping**. |
| **Pillar 3 — Rate Structure** | *What rate structure fits me?* (fixed vs. variable, term length, break-penalty risk) | `rateType` (`FIXED` / `VRM` / `ARM`), `termMonths`, `penaltyMethod`, `compoundingBasis`, synthetic alternate terms/rates | `mortgage_loan` + simulator params | `penaltyMethod: "MISSING"` prompts user to verify IRD vs. 3 months' interest. Variable carries lender-terms caveat. |

---

## 4. Four Canadian Mortgage Data Gaps & Fallback Handling

Mock lender payloads intentionally model realistic FDX gaps so the prototype proves safe degradation rather than silent assumptions:

| # | Canadian Mortgage Gap | Synthetic Payload Representation | Fallback Rule & UI Contract |
| --- | --- | --- | --- |
| **1** | **Property-tax / escrow metadata** | `escrowStatus: "PROVIDED" \| "MISSING"`, `monthlyEscrowAmount: number \| null` | **Never render missing escrow as `$0`.** Show warning badge (*"Not provided by lender — budget separately"*). Allow optional local-only manual input tagged **"User-entered estimate"** (`[Provisional — OQ-09]`). |
| **2** | **Charge type (Standard vs. Collateral / HELOC-linked)** | `chargeType: "STANDARD" \| "COLLATERAL" \| "UNKNOWN"`, `insuranceStatus: "INSURED" \| "UNINSURED" \| "UNKNOWN"` | On `UNKNOWN`, display fallback warning tied to **OSFI B-20 straight-switch friction** (ask lender/broker before assuming discharge-free switch exemption). On `COLLATERAL`, warn of legal/appraisal/HELOC unlinking friction. |
| **3** | **Annual prepayment privilege cap** | `prepaymentCapPct: number \| null` *(typical closed CA range: 10–20%)* | When `null`, apply `[Illustrative Assumption: 15% cap placeholder]` with an explicit warning and allow **manual override** from the user's mortgage contract. Note that *at maturity*, open payout rules generally apply. |
| **4** | **Penalty calculation method** | `penaltyMethod: "IRD" \| "THREE_MONTH_INTEREST" \| "OPEN_AT_MATURITY" \| "MISSING"` | On `MISSING`, show an explicit prompt in Pillar 3 & Checklist (*"Confirm IRD vs. 3 months' interest in your mortgage contract before choosing term length"*). Never guess penalty dollars silently. |

---

## 5. Consolidated Mock REST API Contract (Original Notes)

Base path: `/api/v1` · Auth simulation header: `X-Consent-Id: <consentId>` on all protected reads.  
> **Doc-Drift Note:** [solution-approach.md](file:///d:/Renewal%20Radar/docs/product/solution-approach.md) lines 17 & 25 reference `OQ-04` for data-minimization toggle semantics. In [open-questions.md](file:///d:/Renewal%20Radar/docs/product/open-questions.md), **`OQ-03`** covers data-minimization toggle semantics (`PATCH /consents/{id}`) and **`OQ-04`** covers revocation persistence & audit-trail contract. This contract follows `open-questions.md` IDs.

| Method & Path | Status | Gate / Middleware | Purpose & Key Request / Response Fields | Audit Event Emitted |
| --- | --- | --- | --- | --- |
| `POST /consents` | Core (`SPEC.md` §4) | Public (creates grant) | Create AA-style read-only grant. **Req:** `personaId`, `purpose {code, text}`, `accountIds[]`, `durationDays` (`30\|90`), `fiDataRange`, `fetchType`, `frequency`. **Res `201`:** `ConsentGrant` (`status: "ACTIVE"`, `expiresAt`). | `CONSENT_GRANTED` |
| `GET /consents` | Core (`SPEC.md` §4) | Public (anonymized metadata) | List active/expired/revoked consent records (no financial balances or transaction figures). Includes `consentId`, `status`, `purpose`, `scopedAccountTypes[]`, `createdAt`, `expiresAt`, `revokedAt?`. | None |
| `PATCH /consents/{id}` | `[Provisional — OQ-03]` | Active consent required | Data-minimization scope update (e.g., toggle optional `TFSA/HISA` off/on in place without re-onboarding). Rejects if attempting to remove required `mortgage_loan` or `chequing`, or if already revoked/expired (`409`/`403`). **Res `200`:** updated `ConsentGrant`. | `SCOPE_UPDATED` |
| `POST /consents/{id}/revoke` | Core (`SPEC.md` §4) | Idempotent on existing ID | Immediately transitions consent to `REVOKED`, invalidates future reads at the API/data layer, and clears any server read-cache for that grant. **Res `200`:** anonymized revoked `ConsentGrant` + audit event ref. | `CONSENT_REVOKED` |
| `GET /audit-events` | Supporting (`SPEC.md` §5; `OQ-04`) | Public (anonymized log) | Returns chronological immutable audit events (`eventId`, `consentId`, `type`, `timestamp`, `summary`). Zero account balances, names, or PII — safe to inspect post-revocation. Supports optional `?consentId=`. | None |
| `GET /accounts` | Core (`SPEC.md` §4) | **Consent Guard Middleware** | Returns **only** accounts inside the active consent's `accountIds[]` scope (omits excluded `TFSA/HISA` server-side). Returns loan gap fields (`escrowStatus`, `chargeType`, `prepaymentCapPct`, `penaltyMethod`) + `deposit`/`savings` summaries. | `READ_BLOCKED_REVOKED` / `READ_BLOCKED_EXPIRED` on denial |
| `GET /accounts/{id}/transactions` | Core (`SPEC.md` §4) | **Consent Guard + Scope Check** | Returns transactions bounded by `fiDataRange` for an account in active scope (recurring income & housing cash flows). Returns `403` if account is excluded from scope, even if consent is active. Empty list `[]` returns `200` cleanly. | `READ_BLOCKED_*` on denial; optional `DATA_READ_EMPTY` on `[]` |

*(No demo-state mutation endpoints leak into the core contract. Any optional synthetic scenario switcher for QA/demo lives under clearly isolated `/api/v1/_demo/scenario` — never enabled as a bank write action.)*

### Minimal Synthetic Example Shapes
```json
// POST /api/v1/consents -> 201 Created (illustrative synthetic shape)
{
  "consentId": "cns_syn_9f2a",
  "personaId": "priya-marco-on",
  "status": "ACTIVE",
  "purpose": { "code": "MORTGAGE_RENEWAL_READINESS", "text": "Read-only renewal shock & buffer review" },
  "fetchType": "PERIODIC",
  "frequency": { "unit": "DAY", "value": 1 },
  "fiDataRange": { "from": "2026-06-01", "to": "2026-12-28" },
  "scopedAccountIds": ["acc_mtg_01", "acc_chq_01"],
  "durationDays": 90,
  "createdAt": "2026-12-28T01:55:00Z",
  "expiresAt": "2027-03-28T01:55:00Z"
}
```
```json
// Structured API Denial Payload (403 Forbidden)
{
  "error": {
    "code": "CONSENT_REVOKED",
    "message": "Access revoked. Account data cannot be read for this consent.",
    "consentId": "cns_syn_9f2a",
    "auditEventId": "evt_syn_402",
    "timestamp": "2026-12-28T02:01:14Z"
  }
}
```

---

## 6. Error & Empty-State Contract Matrix

| Scenario | HTTP Status | Error / Signal Code | Server Data Returned | UI Guarantee |
| --- | --- | --- | --- | --- |
| **Missing/Unknown Consent Header** | `401` | `CONSENT_REQUIRED` | Zero financial fields | Prompt Consent Grant flow |
| **Expired Consent** | `403` | `CONSENT_EXPIRED` | Zero financial fields; `auditEventId` | Clear live figures; show expiry copy + Start New Consent |
| **Revoked Token / Consent** | `403` | `CONSENT_REVOKED` | Zero financial fields; `auditEventId` | Immediate purge of live UI figures + link to audit log |
| **Account Outside Scope (Data Minimization)** | `403` | `ACCOUNT_NOT_SCOPED` | Omitted from `GET /accounts`; blocked on `/transactions` | Calm excluded-account note; manual lump sum still works |
| **Missing Escrow / Tax Reserve** | `200` | `escrowStatus: "MISSING"` | Loan P&I returned; `monthlyEscrowAmount: null` | **Never display `$0`**; warn + optional manual estimate |
| **Unknown Charge Type** | `200` | `chargeType: "UNKNOWN"` | Loan returned with flag | Show OSFI B-20 switch-friction verification warning |
| **Empty Transaction History** | `200` | `transactions: []` | Empty array (`count: 0`) | Payment-shock math works; coverage ratio shows `N/A` |
| **Disallowed Write / Payment Call** | `404` / `405` | `READ_ONLY_PHASE_1` | No route registered | CDBF Phase 1 strictly read-only |
