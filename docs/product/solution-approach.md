# Solution Approach, 3-Pillar Spine & Verification Plan

> **Document Owner:** Product Manager Agent  
> **Traceability:** [SPEC.md](file:///d:/Renewal%20Radar/SPEC.md) (Sections 3, 4, 5) · [AGENTS.md](file:///d:/Renewal%20Radar/AGENTS.md) · [open-questions.md](file:///d:/Renewal%20Radar/docs/product/open-questions.md)  
> **Status:** Updated for User-Approved **3-Pillar Spine (`v2.0`)**  
> **Note:** This document intentionally stays **technology-agnostic** (no stack, framework, or database selection). Implementation architecture belongs to the Tech Lead Agent.

---

## 1. Core Product Spine: `#3 Enables #2` (User-Approved)

The prototype is anchored on a single product insight: **read-only consent / FDX / AA trust (`#3`) enables real renewal decision support (`#2`).** Rather than presenting disconnected calculator screens, the experience organizes every homeowner decision beneath a thin context strip and **3 plain-English pillars**:

> **Top Context Strip (always visible):** *Maturity countdown (`T-X days · Rate-hold window`) + Read-only consent status (`Active / Revoked / Expired` · active scope badge)*

| Pillar | Homeowner Question | Decisions Nested Here *(All 10 Ranked Inputs)* | Read-Only Data Unlock (`#3 → #2`) |
| --- | --- | --- | --- |
| **Pillar 1** | **How much can I afford to pay?** | • **#1 Max sustainable payment:** real budget ceiling from actual income & spending *(not bank stress-test math)*<br>• **#4 Lump sum vs. cash runway:** trade savings for lower monthly payment without draining emergency buffer *(adjusted balance flows into Pillars 2 & 3)*<br>• **#10 Breathing-room lever:** amortization reset / payment frequency safety valve if strained | Recurring net income + non-housing spending from **chequing**; property-tax/escrow reserve (flagged if missing); *optional* **TFSA/HISA** savings |
| **Pillar 2** | **What are my options?** | • **#2 When to move (90–120d rate hold):** lock a ceiling early to shop freely & avoid auto-renewal<br>• **#9 Early renewal vs. wait:** weigh waived early penalties vs. waiting for maturity quotes<br>• **#3 Neutral offer scorecard:** compare Big 5, non-Big-5 & B-lenders fairly *(no stereotyping)*<br>• **#7 Switch cost vs. savings break-even:** legal, discharge, appraisal & collateral-charge fees vs. real savings | Loan **maturity date**, current contract rate, balance, insured status, **charge type** (standard vs. collateral), income regularity |
| **Pillar 3** | **What rate structure fits me?** | • **#5 Fixed vs. variable:** payment certainty vs. rate-drop upside, sized to Pillar 1 headroom<br>• **#6 Term length (1–2 / 3 / 5 yr):** align re-pricing horizon to life & rate uncertainty<br>• **#8 Break-penalty / flexibility risk:** IRD vs. 3 months’ interest exposure if life changes mid-term | Pillar 1 **coverage headroom**, loan terms, plus optional user-entered mobility note |

### Neutral Offer Scorecard (No Lender Stereotyping)
Canadian lenders—whether **Big 5, credit unions / monolines (non-Big-5), or B-lenders**—price across programs based on funding and portfolio risk mix. **Never label B-lenders as “always pricier” or “last resort.”** Every quote (pre-seeded synthetic or user-entered) is evaluated side-by-side on four neutral dimensions:

| Scorecard Dimension | What Is Compared (Illustrative, Non-Prescriptive) |
| --- | --- |
| **1. Net Rate + Fees** | Quoted rate, compounding convention, estimated switch/legal/discharge/appraisal fees, lender fee offsets |
| **2. Penalty Method** | Mid-term break calculation (**IRD** vs. **3 months’ interest**; posted-rate vs. discounted-rate IRD warning) |
| **3. Flexibility & Prepayment** | Annual lump-sum cap (often 10–20%), payment-increase options, portability / blend-and-extend rules |
| **4. Eligibility Fit** | Standard vs. collateral charge, OSFI B-20 uninsured straight-switch fit, insured status, income-type fit (salaried vs. self-employed) |

---

## 2. Prioritized MVP Scope (Traceable to `SPEC.md` §3 Core Flows)

The 3-pillar spine maps cleanly onto the 4 core flows in `SPEC.md` Section 3 without adding extra scope:

| `SPEC.md` §3 Core Flow | Primary Spine Role | Must-Have (Demo Ready) | Nice-to-Have (Stretch) | Out-of-Scope (Phase 1) | Mock Contract Touchpoints (`SPEC.md` §4) |
| --- | --- | --- | --- | --- | --- |
| **1. Consent Grant (AA-Style)** | **`#3` Entry Gate** | Purpose (*"Mortgage renewal readiness"*); required (`mortgage` + `chequing`) vs. optional (`TFSA/HISA`) toggles; `30` / `90` day duration; read-only summary; persona switcher. | Inline field-level preview tooltip. | Real OAuth / passwords; marketing scope; indefinite duration. | `POST /consents` · `GET /accounts` (gated) |
| **2. Renewal Radar Dashboard** | **Context Strip + Pillar 1** | Maturity countdown & T-120 rate-hold cue; flat / `+50` / `+100 bps` shock (semi-annual fixed); real budget ceiling & coverage ratio from chequing; escrow line or missing-metadata warning. | `-50 bps` easing chip; cash-flow sparkbar; accel. bi-weekly toggle. | Live rate feeds; credit scores; automated alerts. | `GET /consents` · `GET /accounts` · `GET /accounts/{id}/transactions` |
| **3. Offer & Lump-Sum Simulator** | **Pillar 1 Lever + Pillars 2 & 3** | Lump-sum input (prepayment cap + optional TFSA runway); **Neutral Offer Scorecard** (fixed vs. variable, term length, fees, penalty method, fit); live recalculation of payment, coverage ratio & Checklist. | Save 3 custom quotes; switch break-even slider. | Loan applications; e-signing; prescriptive *"best lender"* ranking. | Scoped reads from `GET /accounts` + `/transactions` |
| **4. Consent Ledger** | **`#3` Ongoing Control** | Active/expired/revoked list; expiry countdown; **data-minimization toggle** (`TFSA/HISA`); **one-click Revoke** (API block/purge + audit event); immutable audit log. | Event filter; audit export. | OBSI filing portal; accreditation UI. | `GET /consents` · `POST /consents/{id}/revoke` *(scope-update endpoint flagged in **`OQ-03`**)* |
| **5. Error & Empty States** | **Trust Guardrails** | All 4 `SPEC.md` §4 states (`expired consent`, `revoked token`, `missing escrow`, `empty history`) + `optional account excluded`. | Safe demo trigger bar. | Live network retry queues. | Structured `401/403` & empty `[]` |

### `SPEC.md` Contract Gap Notes for Tech Lead
1. **Data-minimization toggle update (`OQ-03`):** Whether toggling `TFSA/HISA` uses an in-place API scope update (e.g., `PATCH /consents/{id}` emitting `SCOPE_UPDATED`) or revoke-and-reissue.
2. **Audit event read model (`OQ-04`):** Whether audit entries are embedded in `GET /consents` or served via a dedicated `GET /consents/{id}/audit` endpoint; retain anonymized audit metadata post-revoke while blocking/purging financial reads.
3. **Deterministic demo triggers:** Safe, non-invasive way to showcase `expired consent`, `revoked token`, `missing escrow`, and `empty transaction history` during walkthroughs.

---

## 3. Key Canadian Mortgage & Product Factors

| Factor | Grounded Fact vs. Illustrative Assumption | Product Behaviour Requirement |
| --- | --- | --- |
| **Fixed-rate compounding** | **`[Grounded Fact]`** Under Section 6 of the federal *Interest Act*, Canadian blended fixed-rate mortgages compound **semi-annually, not in advance** (e.g., `5.00%` nom → EAR `5.0625%`, monthly factor `(1 + r/2)^(1/6) - 1 ≈ 0.0041239`). | Disclose *"semi-annual compounding (fixed)"*; never silently use `r/12`. |
| **Variable-rate nuances** | **`[Grounded Fact]`** Compounding varies by lender (often monthly). Distinguish **VRM** (fixed payment; trigger-rate risk) vs. **ARM** (payment shifts with prime). | Label illustrative variable quotes with lender-terms caveat & prime-shift sensitivity note (`OQ-08`). |
| **120-day rate-hold window** | **`[Grounded Fact]`** Many Canadian lenders hold a ceiling rate up to 120 days pre-maturity, letting borrowers shop safely and benefit if rates fall. | Milestones on Context Strip & Checklist: `>120d` prep, `120–61d` hold open, `60–31d` compare/switch review, `≤30d` urgent auto-renewal alert. |
| **Prepayment privilege caps** | **`[Grounded Fact]`** Closed mortgages commonly allow **10%–20% annual lump-sum prepayment** without penalty (*at* maturity, open payout rules generally apply). | Flag **`[Illustrative: 15% cap placeholder]`** when pre-maturity lump sum exceeds typical cap; note maturity timing advantage. |
| **Escrow / property-tax reserves** | **`[Grounded Fact]`** Borrowers paying municipal taxes directly leave lender escrow metadata blank. | Separate P&I from Property Tax / Escrow. **Never show `$0`** when metadata is absent. |
| **Switch friction & OSFI B-20** | **`[Grounded Fact]`** Effective Nov 21, 2024, OSFI B-20 exempts qualifying uninsured **straight switches at renewal** between federally regulated lenders from the federal stress test (stand-alone mortgage, no amort./principal increase beyond nominal fees). Collateral / HELOC-linked loans add legal & discharge friction. | Surface charge type (`Standard` vs. `Collateral / Combined`) and insured status inside Pillar 2 scorecard & Checklist. |
| **Illustrative disclaimers** | **`[Grounded Fact]`** Phase 1 is read-only decision support, not financial advice. | Label every estimate/checklist *"Illustrative simulation using synthetic data — not financial, legal, or tax advice."* No prescriptive recommendations. |

---

## 4. User-Facing Error, Empty & Revocation States

| State | Trigger / Mock Signal | API-Layer Data Invariant | User-Facing Headline & Guidance | Recovery Action | Audit Event |
| --- | --- | --- | --- | --- | --- |
| **Expired Consent** | Protected read after `expires_at` (`401`/`403`) | **Blocked.** Zero balances, rates, or cash-flow totals returned or rendered. | *"Your read-only access has expired."* Window ended; figures cleared for privacy. | Renew Consent · View Ledger | `CONSENT_EXPIRED` / `READ_BLOCKED_EXPIRED` |
| **Revoked Token** | Read after `POST /consents/{id}/revoke` (`401`/`403`) | **Immediately blocked & purged.** Live figures vanish across Dashboard, Simulator & Checklist. | *"Access revoked — account data cleared."* Audit record saved. | View Audit Event · Start Fresh | `CONSENT_REVOKED` (+ `READ_BLOCKED_REVOKED`) |
| **Missing Escrow / Tax Metadata** | Loan `null`/omitted escrow fields | P&I + cash flow remain active; **never shows `$0`**. | *"Property-tax / escrow details not provided."* Confirm municipal tax bills separately. | Add Tax Check to Checklist (+ `OQ-09` input) | Optional data-quality note |
| **Empty Transaction History** | `GET /accounts/{id}/transactions` → `200 []` | Loan math still works; **coverage ratio shows `N/A — Insufficient history`**. | *"No transaction history available."* Cash-flow buffer cannot be computed yet. | Use Offer Simulator · Check Scope | `DATA_READ_EMPTY` (optional) |
| **Optional Account Excluded** | `TFSA/HISA` toggled off at grant or in Ledger (`OQ-03`) | Account omitted from API payloads; manual lump-sum typing still works. | *"Optional savings excluded by your privacy settings."* Core renewal readiness stays active. | Re-enable in Ledger (zero pressure) | `SCOPE_UPDATED` |

---

## 5. Dynamic Renewal & Negotiation Checklist

Read-only action plan grouped across **Timing & Rate-Hold**, **Affordability & Cash Buffer**, **Neutral Offer Comparison**, **Switch Friction & Charge Type**, **Rate Structure & Penalties**, and **Questions to Ask**.

| Dynamic Trigger | Checklist Change |
| --- | --- |
| Maturity `> 120d` / `120–31d` / `≤ 30d` | Shifts from *"mark T-120 hold date"* → *"request written hold + 2 quotes"* → *"urgent auto-renewal default check"* |
| Standard charge + uninsured vs. Collateral / HELOC | Notes possible **OSFI B-20 straight-switch exemption** vs. **discharge/legal fee & qualification alert** |
| Fixed vs. variable / term changed in Pillar 3 | Swaps prompts between **IRD vs. 3-mo interest** penalties and **VRM trigger-rate / prime sensitivity** |
| Lump sum `> 0` (with or without TFSA scoped) | Flags prepayment cap vs. paying at maturity; warns on buffer months *only* when TFSA/HISA is shared |
| Missing escrow / low coverage ratio (`OQ-05`) | Injects municipal tax-bill verification & elevates *"Budget stress review"* prompt |
| Consent revoked / expired | Strips all live dollar figures immediately so zero stale data lingers |

---

## 6. Success Metrics & Demo-Readiness Checklist (`SPEC.md` §5)

| Validation Metric | Target Signal *(Illustrative)* |
| --- | --- |
| **Consent Comprehension** | Testers state read-only scope, shared accounts & revoke step in `< 30s` |
| **Time-to-Insight** | Testers identify maturity countdown, Pillar 1 payment ceiling & top checklist prompt in `< 2 min` |
| **Revocation Trust** | 100% see live figures vanish immediately on revoke & locate the audit entry |
| **Zero Dark Patterns** | 0 forced optional toggles, 0 credential inputs, 0 B-lender stereotypes, 0 prescriptive advice claims |

**Demo-Ready Acceptance Checklist:**
- [ ] **Consent Grant (`#3`):** Purpose, required vs. optional accounts, `30`/`90`d duration, zero password prompts.
- [ ] **Revocation invariant (UI + API):** Clicking **Revoke** clears live figures across all 3 pillars & Checklist immediately, blocks API reads, and logs a timestamped audit event.
- [ ] **Dynamic recalculation:** Changing rate, term, fixed/variable, or lump sum updates monthly payment (semi-annual fixed), coverage ratio, and Checklist live.
- [ ] **All 4 `SPEC.md` error/empty states reachable:** `expired consent`, `revoked token`, `missing escrow`, `empty transaction history` (+ `TFSA/HISA excluded`).
- [ ] **Disclaimers & neutrality:** Visible *"illustrative simulation — synthetic data — not financial advice"* tags; neutral offer scorecard; zero real PII or restricted FDX specs.
- [ ] **Viewport & stability:** Passes **desktop + mobile** walkthroughs with **zero console/runtime errors**.
