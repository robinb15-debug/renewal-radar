# Solution Approach, MVP Scope & Verification Plan

> **Document Owner:** Product Manager Agent  
> **Traceability:** [SPEC.md](file:///d:/Renewal%20Radar/SPEC.md) (Sections 3, 4, 5) · [AGENTS.md](file:///d:/Renewal%20Radar/AGENTS.md)  
> **Note:** This document intentionally stays **technology-agnostic** (no stack, framework, or database selection). Implementation architecture belongs to the Tech Lead Agent.

---

## 1. Prioritized MVP Scope (Mapped to `SPEC.md` Core Flows)

Priority tiers: **Must-Have (Demo)** = required to satisfy `SPEC.md` Section 5; **Nice-to-Have (Stretch)** = improves polish if budget allows; **Out-of-Scope** = explicitly excluded in Phase 1.

| Flow / Area | Must-Have (Demo) | Nice-to-Have (Stretch) | Out-of-Scope (Phase 1) | Mock Contract Touchpoints (`SPEC.md` §4) |
| --- | --- | --- | --- | --- |
| **1. Consent Grant (AA-Style)** | Purpose selector (locked/defaulted to *"Mortgage renewal readiness"*); account scoping (`mortgage loan` + `primary chequing` required, `TFSA/HISA` optional toggle); duration selector (`30` / `90` days); plain-language summary ("read-only, synthetic, no credentials"); explicit Approve action; persona selector for demo switching. | Inline field-level preview tooltip (*"exact data elements read"*). | Real OAuth/bank redirects; credential entry; multi-purpose third-party marketing consent; indefinite duration. | `POST /consents` (create grant + emit grant audit event); `GET /accounts` (gated preview/discovery once granted). |
| **2. Renewal Radar Dashboard** | Maturity countdown & T-120 rate-hold indicator; current rate, term, remaining balance & amortization; payment-shock comparison (`flat`, `+50 bps`, `+100 bps`) using **semi-annual compounding** for fixed rates; monthly chequing cash-flow buffer & coverage ratio; escrow/property-tax reserve line (or explicit missing-metadata warning); persistent *illustrative simulation* & *synthetic data* badge. | `-50 bps` easing toggle; sparkline/bar visual of recurring cash flows; accelerated bi-weekly toggle. | Live market rate feeds; credit-score checks; payment execution; automated lender alerts/email. | `GET /accounts`, `GET /accounts/{id}/transactions`, `GET /consents` (verified active before every read). |
| **3. Offer & Lump-Sum Simulator** | Compare baseline renewal offer vs. alternative quotes (fixed vs. variable, selectable term length, remaining amortization display); optional lump-sum prepayment input *before/at renewal* with prepayment-cap warning (e.g., 10–20% annual cap) and optional TFSA/HISA buffer check when scoped; **live recalculation** of monthly payment, coverage ratio, and Renewal Checklist. | Save/compare up to 3 custom user-entered quotes; rough "break-even vs. switch fee" estimator. | Submitting mortgage applications; e-signing renewal letters; lender lead-gen referrals; prescriptive "best offer" ranking. | Uses scoped data from `GET /accounts` + `GET /accounts/{id}/transactions`; simulation math & quote parameters (note: contract owner to decide stateless client vs. mock simulation endpoint). |
| **4. Consent Ledger** | List active/expired/revoked grants with consent ID, purpose, scoped accounts, expiry countdown; **data-minimization toggles** (toggle optional `TFSA/HISA` scope off/on); **one-click Revoke** that enforces **immediate API/data-layer blocking/purge** of dashboard reads and displays the resulting audit event; audit trail list (grant, scope change, revoked, blocked read, expired). | Filter audit trail by event type; download audit log summary. | Multi-institution accreditation portal; dispute submission to OBSI (only informational reference link). | `GET /consents`, `POST /consents/{id}/revoke` *(Note: `SPEC.md` §4 does not yet specify a scope-update endpoint or audit-event endpoint—flagged in `OQ-04` and Tech Lead handoff)*. |
| **5. Error, Empty & Edge States** | Demonstrable handling for all 4 `SPEC.md` scenarios (`expired consent`, `revoked token`, `missing escrow/tax-reserve metadata`, `empty transaction history`) plus optional-account-excluded state. | Demo helper panel/toggle (clearly marked *Simulator Controls*) to trigger error states deterministically during walkthroughs. | Real network outage orchestration / retry queues. | Structured error payloads from `GET /accounts` and `GET /accounts/{id}/transactions` when consent is invalid/expired/revoked. |

### `SPEC.md` Contract Gap Note for Tech Lead
`SPEC.md` Section 4 lists `POST /consents`, `GET /consents`, `POST /consents/{id}/revoke`, `GET /accounts`, and `GET /accounts/{id}/transactions`. Three small contract details need explicit design decisions during architecture:
1. **Data-minimization toggle update:** Whether toggling `TFSA/HISA` uses a consent-scope update endpoint or revoke-and-reissue (`OQ-04`).
2. **Audit event read model:** Whether audit events are embedded in `GET /consents` or served via a dedicated `GET /consents/{id}/audit` (or `/audit-events`) endpoint.
3. **Demo error-state triggers:** Clean, safe mechanism to demonstrate `expired consent`, `revoked token`, `missing escrow`, and `empty transaction history` without mutating code.

---

## 2. Key Canadian Mortgage & Product Factors

| Factor | Grounded Canadian Convention vs. Illustrative Assumption | Product Behaviour Requirement |
| --- | --- | --- |
| **Fixed-rate compounding** | **`[Grounded Fact]`** Under Section 6 of the federal *Interest Act*, Canadian blended fixed-rate mortgages compound **semi-annually, not in advance** (not monthly like US mortgages). Example: nominal `5.00%` → semi-annual `2.50%` → EAR `(1.025)^2 - 1 = 5.0625%` → effective monthly factor `(1 + r/2)^(1/6) - 1 ≈ 0.0041239`. | Show a visible assumption note/tooltip naming *"semi-annual compounding (fixed)"*. Never silently use `r/12` on fixed rates. |
| **Variable-rate nuances** | **`[Grounded Fact]`** Variable-rate compounding depends on lender contract terms (commonly **monthly** compounding). Two structures exist: **VRM** (fixed payment; principal/interest split shifts, potential trigger-rate risk) vs. **ARM** (payment adjusts automatically with prime). | Clearly label simulated variable quotes with *"(illustrative; assumes monthly compounding — confirm lender terms)"* and display sensitivity note (*rates can move during the term*). |
| **120-day rate-hold window** | **`[Grounded Fact]`** Many Canadian lenders offer up to a **120-day rate hold** before maturity, letting borrowers lock a ceiling rate while still benefiting if rates drop before closing. | Display clear renewal-window milestones on Dashboard/Checklist: `>120 days` (Prep early), `120–61 days` (Rate-hold window open), `60–31 days` (Compare quotes & initiate switch review), `≤30 days` (Urgent—avoid passive auto-renewal). |
| **Prepayment privilege caps** | **`[Grounded Fact]`** Closed Canadian mortgages commonly allow **10%–20% annual lump-sum prepayment** without penalty (exact cap varies by lender contract; *at* maturity, open payout rules generally apply). | Simulator accepts an optional lump sum, flags **`[Illustrative Assumption: 15% cap placeholder]`** if entered amount exceeds typical annual caps during an active term, and notes whether paying *at maturity* avoids early-prepayment penalties. |
| **Escrow / property-tax reserves** | **`[Grounded Fact]`** Some borrowers pay municipal property taxes via lender-managed escrow (PIT); others pay the municipality directly (leaving escrow metadata absent from loan APIs). | Separate **P&I** from **Property Tax / Escrow** clearly. When escrow metadata is absent, **never show `$0`**—display a warning state (*"Not provided by lender — budget separately"*) and adjust checklist prompts. |
| **Straight renewal vs. switch friction & OSFI B-20** | **`[Grounded Fact]`** Effective Nov 21, 2024, OSFI B-20 exempts uninsured **straight switches at renewal** between federally regulated lenders from the federal stress test (stand-alone mortgage, no amortization/principal increase beyond nominal fees). Collateral-charge / combined HELOC-linked loans or refinances face discharge, legal/appraisal, or underwriting friction. | Surface charge type (`Standard` vs. `Collateral / Combined`) and insurance status (`Insured` vs. `Uninsured`). Trigger specific checklist warnings for collateral charges, amortization extensions, or equity take-out. |
| **Illustrative disclaimers** | **`[Grounded Fact]`** Phase 1 is read-only decision support; giving prescriptive financial advice carries regulatory risk. | Every simulation view, rate delta, coverage ratio, and checklist footer displays *"Illustrative simulation using synthetic data — not financial, legal, or tax advice."* Avoid directive phrasing (*"You should choose…"*). |

---

## 3. Detailed User-Facing Error & Empty States

All states below must be clear, calm, non-technical, and preserve the API-layer security invariants.

| State | Trigger / Mock Contract Signal | Data Visibility (API-Layer Invariant) | User-Facing Copy (Headline + Guidance) | Primary Recovery Action | Audit Event Expected |
| --- | --- | --- | --- | --- | --- |
| **Expired Consent** | `GET /accounts` or `/transactions` called after `expires_at` (`401`/`403` structured expired code). | **Blocked at API layer.** Zero live account balances, rates, or transaction totals shown. | **Headline:** *"Your read-only access has expired."*<br>**Body:** *"Your selected 30/90-day consent window ended on [Date]. Your figures have been cleared for your privacy. You can grant a new time-bound consent whenever you're ready."* | **Renew Consent (Start New Grant)** · Secondary: *View Consent Ledger* | `CONSENT_EXPIRED` / `READ_BLOCKED_EXPIRED` |
| **Revoked Token** | Any protected read after `POST /consents/{id}/revoke` (`401`/`403` structured revoked code). | **Immediately blocked & purged.** Live dashboard figures, cash-flow buffer, and optional savings balances disappear immediately—replaced by safe empty state. | **Headline:** *"Access revoked — account data cleared."*<br>**Body:** *"You revoked consent [ID] at [Time]. No banking data is being read or displayed. An audit record has been saved to your Consent Ledger."* | **View Audit Event in Ledger** · Secondary: *Start Fresh Consent* | `CONSENT_REVOKED` (+ `READ_BLOCKED_REVOKED` if attempted) |
| **Missing Escrow / Tax-Reserve Metadata** | `GET /accounts` returns mortgage loan with `null`/omitted property-tax or escrow fields. | Loan P&I and cash-flow reads remain active; **total monthly housing cost excludes unconfirmed taxes** and wears an explicit incomplete-data badge. | **Headline:** *"Property-tax / escrow details not provided."*<br>**Body:** *"Your mock lender did not include a property-tax reserve balance. Monthly figures below reflect principal & interest only — confirm municipal tax bills separately so you don't under-budget."* | **Add Property-Tax Question to Checklist** *(optional manual estimate flagged in `OQ-09`)* | None required (data-quality warning logged softly if helpful) |
| **Empty Transaction History** | `GET /accounts/{id}/transactions` succeeds (`200`) with empty array `[]` (e.g., new chequing account or sparse window). | Loan balance/rate/payment-shock simulation still works; **cash-flow coverage ratio & recurring housing/income breakdown show `N/A — Insufficient history`**. | **Headline:** *"No transaction history available."*<br>**Body:** *"We couldn't find recurring income or housing transactions for this account. Payment-shock math still works above, but cash-flow buffer estimates cannot be calculated yet."* | **Try Offer Simulator (Manual View)** · Secondary: *Check Scoped Account* | `DATA_READ_EMPTY` (optional informational) |
| **Optional Account Excluded *(Data Minimization Active)*** | User deselects `TFSA/HISA` during Consent Grant or via Consent Ledger toggle. | `TFSA/HISA` account omitted from API response and excluded from simulator liquidity checks. | **Headline:** *"Optional savings excluded by your privacy settings."*<br>**Body:** *"You chose not to share TFSA/HISA data. Core renewal readiness still works—lump-sum prepayment can still be typed manually."* | **Re-enable in Consent Ledger** (optional, zero pressure) | `SCOPE_UPDATED` (if toggled post-grant) |

---

## 4. Structured Renewal & Negotiation Checklist Contents

The checklist is a **read-only, dynamic action plan** that updates immediately whenever consent scope, scenario rate/term, lump-sum input, or account metadata changes.

### Checklist Sections
1. **Timing & Rate-Hold Readiness** (T-180 / T-120 / T-60 / T-30 milestones)
2. **Offer Verification & True Cost** (compounding, term length, fixed vs. variable risk, prepayment privileges, portability/penalty terms)
3. **Switch vs. Stay Friction** (charge type, insurance status, OSFI B-20 straight-switch eligibility criteria, fees)
4. **Liquidity & Prepayment Planning** (lump-sum cap check, emergency-fund impact)
5. **Cash-Flow & Property-Tax Buffer** (coverage ratio check, non-escrow tax bills, lean-month variance)
6. **Questions to Ask Your Lender / Broker** (neutral negotiation prompts—no prescriptive lender selection)

### Dynamic Adaptation Matrix

| Dynamic Input / Condition | Checklist Change Triggered |
| --- | --- |
| **Maturity `> 120` days** | Shows *"Calendar reminder: 120-day rate-hold window opens on [Date]"*; marks urgent auto-renewal item dormant. |
| **Maturity `≤ 120` days (and `> 30` days)** | Activates *"Request written 120-day rate hold from current lender + 2 comparison quotes"* as high priority. |
| **Maturity `≤ 30` days** | Flags **Urgent Window**: *"Verify lender auto-renewal default clause so you don't passively roll into a short-term/posted rate."* |
| **Standard charge + uninsured + no increase** | Notes **OSFI B-20 straight-switch exemption may apply** (confirm federally regulated lenders + internal underwriting). |
| **Collateral charge / combined HELOC-linked** | Adds **Switch-Friction Alert**: *"Ask about discharge/legal registration fees, whether a HELOC stays linked, and full qualification requirements (straight-switch exemption generally does not apply)."* |
| **Simulated rate/term changed in Offer Simulator** | Updates checklist header summary with simulated payment, monthly delta vs. current payment, coverage ratio, and term-specific prompts (e.g., variable trigger-rate / rate-cap question when variable is selected; penalty calculation method — IRD vs. 3 months' interest — when fixed is selected). |
| **Lump sum `> 0`** | Adds *"Confirm penalty-free prepayment limit (often 10–20% annually) vs. lump-sum payout at maturity"* and warns if entered amount exceeds the illustrative cap. |
| **TFSA/HISA scoped & lump sum reduces buffer below threshold** | Adds caution prompt: *"Simulated lump sum leaves ~[X] months of core housing buffer in shared savings — verify emergency fund needs before committing."* |
| **TFSA/HISA excluded (data minimization)** | Replaces balance-aware caution with neutral prompt: *"Savings account not shared — verify emergency buffer independently before committing a lump sum."* |
| **Missing escrow / property-tax metadata** | Injects required item: *"Confirm annual municipal property-tax bill and payment schedule (not included in mock loan data)."* |
| **Cash-flow coverage ratio below warning threshold** *(see `OQ-05`)* | Elevates *"Budget stress review"* prompt noting tight monthly surplus under the simulated rate. |
| **Consent revoked / expired** | Clears live dollar-linked checklist figures so no stale financial data lingers post-revocation. |

---

## 5. Product-Level Success Metrics & Demo-Readiness Checklist

### Prototype / Concept-Validation Metrics (Post-Demo User Sessions)
| Metric | Why It Matters | Target Signal *(Illustrative)* |
| --- | --- | --- |
| **Consent Comprehension** | Proves AA-inspired UX beats opaque walls of legalese. | Demo testers correctly state: (a) read-only, (b) what accounts are shared, and (c) how to revoke in `< 30s`. |
| **Time-to-Insight** | Everyday Canadians shouldn't need a spreadsheet tutorial. | Tester identifies maturity countdown, payment delta at `+100 bps`, and top checklist item within `2 minutes`. |
| **Revocation Trust Score** | Core differentiator of privacy-first design. | 100% of testers notice dashboard figures vanish immediately upon revocation and locate the audit entry. |
| **Zero Dark-Pattern Compliance** | Aligns with ethical Consumer-Driven Banking principles. | 0 forced optional-account toggles; 0 credential inputs; 0 multi-step revoke barriers; 0 prescriptive advice claims. |

### Demo-Readiness Acceptance Checklist (Tied Directly to `SPEC.md` §5)
- [ ] **Consent Grant flow complete:** User selects purpose, scopes required vs. optional accounts, picks `30` or `90` days, and approves without any password/credential prompt.
- [ ] **Revocation invariant proven (UI + API):** Clicking **Revoke** immediately hides all live account figures on the Dashboard/Simulator/Checklist, blocks subsequent API reads at the data layer, and displays a timestamped audit event in the Consent Ledger.
- [ ] **Dynamic recalculation proven:** Changing renewal rate, term (fixed vs. variable), or lump-sum amount immediately updates monthly payment (Canadian semi-annual compounding for fixed), cash-flow coverage ratio, and the Renewal & Negotiation Checklist.
- [ ] **All 4 `SPEC.md` error/empty states demonstrably reachable:** `expired consent`, `revoked token`, `missing escrow/tax-reserve metadata`, and `empty transaction history` (plus `TFSA/HISA excluded` state).
- [ ] **Disclaimer & synthetic hygiene:** Visible *"illustrative simulation — synthetic data only — not financial advice"* labelling across simulation views; zero real PII, credentials, or restricted FDX spec files.
- [ ] **Viewport & stability bar:** End-to-end browser walkthrough passes both **desktop** and **mobile** viewports with **zero console or runtime errors**.
