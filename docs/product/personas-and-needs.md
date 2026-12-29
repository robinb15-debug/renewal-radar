# Borrower Personas, Needs & Trust Factors

> **Document Owner:** Product Manager Agent  
> **Traceability:** [SPEC.md](file:///d:/Renewal%20Radar/SPEC.md) (Sections 1, 3, 4) · [AGENTS.md](file:///d:/Renewal%20Radar/AGENTS.md)  
> **Data Warning:** All personas, institutions, balances, rates, and cash flows below are **100% synthetic** Canadian profiles for prototype discovery and demo fixtures. Zero real PII.

---

## 1. Synthetic Canadian Borrower Personas

Three distinct personas cover the real spectrum of Canadian mortgage renewals, map cleanly to the approved **3-pillar spine** (*Pillar 1 Affordability · Pillar 2 Options · Pillar 3 Rate Structure*), and naturally exercise every edge case and error state in `SPEC.md`.

### Persona A — Priya & Marco Patel (*"The 5-Year Fixed Cliff Household"*)
| Attribute | Synthetic Snapshot (`en-CA`, CAD) |
| --- | --- |
| **Location / Housing** | Mississauga, Ontario — detached suburban home |
| **Mortgage Type** | Uninsured, **stand-alone standard charge**, 5-year fixed |
| **Current Rate / Maturity** | **2.19%** nominal (semi-annual compounding) · matures in **95 days** *(inside the 120-day rate-hold window)* |
| **Balance / Amortization** | **$540,000** remaining · **19 years** remaining amortization · monthly P&I (~$2,895/mo illustrative) |
| **Escrow / Property Tax** | Lender-collected tax reserve metadata present (**$485/mo** illustrative) |
| **Cash Flow & Liquidity** | Dual-income salaried household (~$9,800/mo net chequing inflows; childcare + fixed bills leaving modest surplus) · **$28,000** combined in TFSA/HISA *(optional scope)* |
| **Anxieties** | *"Our payment could jump $600–$900/month right alongside daycare. If we put $20,000 toward renewal, do we wipe out our safety net?"* |
| **Goals** | Quantify exact payment delta at flat / +50 / +100 bps, test lump-sum prepayment impact vs. keeping an emergency buffer, and verify eligibility for an OSFI B-20 uninsured **straight switch**. |
| **Primary Pillar Highlight** | **Pillar 1 (Affordability + Lump-Sum Runway):** Tests 90-day full-scope grant, payment ceiling under daycare costs, $20k lump sum (~$130/mo relief vs. $8k left in TFSA), and straight-switch Checklist. |

### Persona B — David Chen (*"The Collateral-Charge / Irregular-Income Switcher"*)
| Attribute | Synthetic Snapshot (`en-CA`, CAD) |
| --- | --- |
| **Location / Housing** | Burnaby, British Columbia — urban condo |
| **Mortgage Type** | Uninsured, **collateral charge (combined loan plan / HELOC-linked)**, 5-year fixed |
| **Current Rate / Maturity** | **3.49%** nominal (semi-annual compounding) · matures in **140 days** *(just before the 120-day rate-hold window opens)* |
| **Balance / Amortization** | **$410,000** remaining · **21 years** remaining amortization · monthly P&I (~$2,292/mo illustrative) |
| **Escrow / Property Tax** | **Missing metadata** *(pays municipality directly; not held in lender escrow)* |
| **Cash Flow & Liquidity** | Self-employed consultant with **lumpy monthly inflows** in primary chequing (~$7,200/mo average, fluctuating $4,500–$11,000/mo) · **$35,000** HISA tax/buffer reserve *(optional scope)* |
| **Anxieties** | *"I want to shop around early, but I heard my HELOC-linked mortgage makes switching expensive—and my bank's calculator forgets property tax and my uneven income."* |
| **Goals** | Catch the T-120 rate-hold milestone early, understand **straight-switch vs. collateral-charge friction** (no automatic B-20 stress-test exemption), account for missing property-tax reserve, and test whether cash-flow coverage holds during a lean income month. |
| **Primary Pillar Highlight** | **Pillar 2 (Options + Missing Escrow):** Triggers `missing escrow` warning, flags **collateral-charge switch friction** in neutral scorecard (no automatic B-20 exemption), T-140 prep window, and lumpy cash flow. |

### Persona C — Amélie Gagnon (*"The First-Renewal Privacy Skeptic"*)
| Attribute | Synthetic Snapshot (`en-CA`, CAD) |
| --- | --- |
| **Location / Housing** | Montreal, Quebec — duplex/condo unit *(note: Quebec civil-law hypotheque/notary nuance flagged in [open-questions.md](file:///d:/Renewal%20Radar/docs/product/open-questions.md))* |
| **Mortgage Type** | **Insured** high-ratio mortgage, 5-year fixed (first-ever renewal) |
| **Current Rate / Maturity** | **2.89%** nominal (semi-annual compounding) · matures in **48 days** *(urgent window; bank renewal letter already arrived)* |
| **Balance / Amortization** | **$265,000** remaining · **20 years** remaining amortization · monthly P&I (~$1,453/mo illustrative) |
| **Escrow / Property Tax** | Lender-collected tax reserve present (**$290/mo** illustrative) |
| **Cash Flow & Liquidity** | Steady single income (~$5,100/mo net chequing inflows) · **$42,000** in TFSA/HISA *(initially **excluded** via data-minimization toggle)* |
| **Anxieties** | *"Why would a renewal tool need to peek at my TFSA or keep permanent access to my chequing account? I just want to know if my bank's letter is fair before the deadline."* |
| **Goals** | Grant the **minimum viable scope** (mortgage + chequing only, **30-day** duration), compare bank's offered rate vs. 3-year fixed vs. variable term, read a clear action checklist before T-0, and **revoke consent immediately** once she exports/reviews her checklist. |
| **Primary Pillar Highlight** | **Pillar 3 + Consent Control:** Excludes TFSA/HISA via data-minimization toggle (`30`-day grant), compares fixed vs. variable term options, and triggers one-click Revoke (immediate purge + audit log). |

---

## 2. Jobs-to-be-Done (JTBD) & Value vs. Status Quo

| Job-to-be-Done (JTBD) | Status Quo Pain | Tangible Benefit of Renewal & Rate-Shock Radar |
| --- | --- | --- |
| **"When my renewal is 1–6 months away, show me what could happen to my real monthly budget—not just an abstract payment number."** | Bank letter arrives late with one rate; generic calculators ignore actual chequing cash flow and property taxes. | Combines remaining balance, semi-annual Canadian compounding, stress scenarios (`flat / +50 / +100 bps`), and recurring chequing cash-flow coverage ratio in one view. |
| **"Help me compare staying vs. switching offers and decide whether a lump sum actually helps."** | Hard to model term length, fixed vs. variable sensitivity, prepayment privilege caps (often 10–20%), and switch friction side-by-side. | Interactive Offer & Lump-Sum Simulator shows payment, amortization, interest-saved, and prepayment-cap warnings—keeping savings buffers visible when scoped. |
| **"Turn the math into concrete questions before I negotiate with my lender or broker."** | Borrowers walk into renewal calls unsure what to ask about 120-day rate holds, collateral charges, or B-20 switch eligibility. | Dynamic Renewal & Negotiation Checklist adapts automatically to maturity window, charge type, missing tax-reserve data, rate/term choice, and liquidity. |
| **"Let me explore my options without handing over passwords or permanent access to my finances."** | Screen-scraping tools demand login credentials and opaque ongoing access; users distrust "connect your bank" prompts. | AA-inspired, read-only FDX consent grant with explicit purpose, optional account toggles, 30/90-day expiry, visible audit trail, and instant API-enforced revocation. |

---

## 3. Trust & Consent-UX Factors

Whether a Canadian borrower grants—or immediately abandons—account access hinges on tangible design choices, not legal fine print.

### Why a Borrower **Grants** Access vs. **Abandons / Revokes**

| Factor | Builds Trust (Grants Access) | Breaks Trust (Abandons / Revokes) |
| --- | --- | --- |
| **Access Boundary** | Clear upfront badge: *"Read-only. Cannot move money, make payments, or switch lenders."* | Ambiguous wording implying transaction permissions or auto-switching. |
| **Credentials & Security** | Zero password entry; clear statement that access is consent-based and FDX-aligned (synthetic data in demo). | Any flow resembling a bank login form / screen-scraping credential prompt. |
| **Purpose & Specificity** | Single stated purpose (*"Mortgage renewal readiness"*) naming exact fields read per account (e.g., balance/rate/maturity, recurring deposits/housing outflows). | Blanket *"access all financial data for analytics and partner offers"* language. |
| **Data Minimization** | Optional accounts (`TFSA/HISA`) are **clearly marked optional and toggleable** without breaking core dashboard features. | Forcing full-portfolio access or silently blocking the user when they exclude savings. |
| **Duration & Control** | User picks finite duration (`30` or `90` days), sees live expiry countdown, and knows revocation is **one click** in the Consent Ledger. | Auto-renewing/indefinite access, buried revocation settings, or guilt-trip confirmation modals ("dark patterns"). |
| **Proof of Control** | Instant visual confirmation when revoked—dashboard numbers disappear immediately, API reads fail safely, and an audit event records the action. | Dashboard still displays cached figures after clicking "Revoke" (destroys credibility instantly). |
| **Neutral Framing** | Neutral *"illustrative simulation — not financial advice"* tags with transparent compounding assumptions. | Pushy "Best Deal — Switch Now!" banners or sponsored-lender bias. |
| **Missing-Data Honesty** | Explicitly flags *"Property-tax / escrow metadata not provided by mock lender"* instead of silently displaying `$0`. | Silently understating total housing cost and eroding borrower confidence when real bills hit. |

### UX Requirements Handed Off to Design / Architecture
1. **Progressive trust:** Explain *why* each account is requested inline beside its checkbox before the user clicks **Approve Consent**.
2. **Degraded-but-useful mode:** Excluding optional TFSA/HISA must cleanly hide lump-sum-source balance hints while keeping Dashboard, Offer Simulator (with manual lump-sum input), and Checklist working.
3. **Zero dark patterns on revoke:** One primary **Revoke Access** control inside the Consent Ledger; optional concise confirmation explaining immediate data removal—never multi-step friction.
4. **Visible provenance & freshness:** Always display consent ID (short masked/synthetic code), active scope summary, expiry countdown, and synthetic-data disclaimer ribbon.
