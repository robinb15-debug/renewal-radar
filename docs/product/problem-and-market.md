# Problem Statement & Canadian Market Context

> **Document Owner:** Product Manager Agent  
> **Traceability:** [SPEC.md](file:///d:/Renewal%20Radar/SPEC.md) (Sections 1, 2, 4) · [AGENTS.md](file:///d:/Renewal%20Radar/AGENTS.md)  
> **Status:** Draft for User Review (Gate 1 — Pre-Architecture)

### Evidence & Labelling Key
Throughout `docs/product/`, every material claim is distinguished as:
- **`[Grounded Fact]`** — Verified Canadian law, regulator milestone, or published Bank of Canada / OSFI research.
- **`[Illustrative Assumption]`** — Prototype default or synthetic scenario used for simulation; requires confirmation or replacement in any real deployment.
- **`[Open Decision]`** — Trade-off escalated in [open-questions.md](file:///d:/Renewal%20Radar/docs/product/open-questions.md).

---

## 1. Problem Statement

### Who Hurts & When
Canadian residential mortgage holders entering the **180-to-30-day window before term maturity** face a high-stakes financial decision under compressed timelines and asymmetric information. Because Canadian mortgages commonly renew every 3–5 years (rather than amortizing over a single 30-year fixed rate as in the US), borrowers repeatedly re-price large balances against shifting interest-rate environments.

### Why Existing Tools Fall Short

| Status Quo Alternative | What It Gives Borrowers | Where It Breaks Down at Renewal |
| --- | --- | --- |
| **Incumbent bank renewal letter** | Usually arrives late (often 30–60 days before maturity) with a single lender's offer—sometimes close to posted rather than discounted rates. | Anchors the borrower late, omits competitors, obscures remaining amortization/lump-sum levers, and provides no view of household cash-flow capacity. |
| **Generic online mortgage calculators** | Fast monthly principal-and-interest (P&I) estimate from manually typed numbers. | Ignores actual chequing income/expense volatility, property-tax/escrow reserves, and liquid savings. Many US-built calculators silently use monthly compounding instead of Canada's statutory semi-annual compounding for fixed rates. |
| **Manual spreadsheets** | Customizable if the borrower is financially fluent. | Error-prone on Canadian compounding, tedious to keep current with real cash flows, lacks consent-safe automation, and still requires translating raw math into renewal negotiation questions. |
| **Legacy screen-scraping apps** | Automated account aggregation across institutions. | Requires handing over banking login credentials—creating security, liability, and privacy concerns that deter cautious borrowers. |

### Core Product Thesis
**Renewal & Rate-Shock Radar** gives everyday Canadians a **read-only, consent-first renewal copilot**: it combines scoped, FDX-aligned mock banking data (mortgage loan, primary chequing cash flows, and optional TFSA/HISA savings) to surface maturity countdowns, illustrate payment-shock scenarios using Canadian compounding conventions, compare renewal/lump-sum options, and produce a tailored renewal & negotiation checklist—without ever asking for bank passwords, initiating payments, or giving financial advice.

---

## 2. Canadian Market Scoping & Renewal Context

### 2.1 Why the Renewal Wave Creates Acute Payment Shock
- **`[Grounded Fact]` Scale of the renewal wave:** Bank of Canada analysis reported that roughly **60% of all outstanding mortgages in Canada** were scheduled to renew across **2025 and 2026**, spanning pandemic-era 5-year contracts originated near historic rate lows.
- **`[Grounded Fact]` Asymmetric shock across borrowers:** Roughly **60% of renewing households** in that wave faced payment increases (relative to late-2024 benchmarks). **Five-year fixed-rate borrowers** absorbed the sharpest adjustment—averaging **15% to 20% higher monthly payments**—while many variable-rate/variable-payment holders saw flat or modest payment decreases (5% to 7%).
- **`[Grounded Fact]` Debt-service squeeze despite underwriting buffers:** For renewing households facing increases, the Bank of Canada projected the median mortgage debt service (MDS) ratio rising from **~15.3% toward ~18% by late 2026**. Although >90% of those borrowers originally passed the federal mortgage stress test, real household budgets still absorb tighter monthly headroom due to elevated living costs.
- **`[Illustrative Assumption]` Product relevance beyond peak wave:** Because Canadian terms roll over continuously every 1–5 years, payment-shock awareness, offer comparison, and consent-safe cash-flow checks remain evergreen consumer needs beyond 2026.

### 2.2 Canada's Consumer-Driven Banking Framework (Phase 1 Read-Only)
- **`[Grounded Fact]` Read-only initial phase:** Under the federal *Consumer-Driven Banking Act* and proposed regulations (*Canada Gazette*, Part I), Phase 1 covers **read-only data sharing** across chequing/savings, online investment products, and lending products via standardized APIs. High-risk screen scraping is slated to be phased out.
- **`[Grounded Fact]` Write access deferred:** Payment initiation, fund transfers, and automated account/mortgage switching belong to later phases—not Phase 1.
- **`[Grounded Fact]` Governance & standards milestones:**
  - The **Bank of Canada** is designated as the primary regulator supervising framework participants (with FCAC retaining broader financial consumer protection mandates).
  - The **Ombudsman for Banking Services and Investments (OBSI)** is designated as the independent external complaints body.
  - On **November 20, 2026**, the federal government designated the **Financial Data Exchange (FDX)**—operating through the **FDX Canada Council**—as Canada's official technical standards body with Canadian-resident voting governance.
- **`[Grounded Fact]` Straight-switch stress-test context:** Effective **November 21, 2024**, OSFI's Guideline B-20 exempted qualifying uninsured mortgages from the Minimum Qualifying Rate (MQR) stress test for **straight switches at renewal** between federally regulated lenders—provided the loan is stand-alone (not HELOC-linked/combined) with no increase in amortization or principal (beyond nominal fees). *Note: lenders still apply internal underwriting checks, and collateral-charge / combined loans face extra switch friction.*

### 2.3 Provincial Nuances (Scoped Flag)
- **`[Grounded Fact]`** Federal rules (*Interest Act*, OSFI B-20, Consumer-Driven Banking Framework) apply nationwide, while **property registration, discharge/legal closing costs, and municipal property-tax billing** vary by province (notably **Quebec**, which uses civil-law *hypotheque* and notary closing mechanics distinct from land-titles systems in other provinces).
- **`[Open Decision]`** See `OQ-01` in [open-questions.md](file:///d:/Renewal%20Radar/docs/product/open-questions.md) to confirm Canada-wide baseline vs. Quebec/provincial callouts in MVP copy.

---

## 3. Inspiration from India's Account Aggregator (AA) Model → Canada

India's Account Aggregator ecosystem demonstrated that consumer-permissioned data sharing earns trust when consent is **structured, narrow, temporary, inspectable, and instantly revocable**. Because Canada's Consumer-Driven Banking Framework adopts **FDX** rather than India's NBFC-AA architecture, this prototype adapts AA's *consent-UX and governance principles* to Canada's FDX-aligned, read-only model:

| AA Principle (Inspiration) | Concrete Translation in Renewal & Rate-Shock Radar | Architectural Implication (Stack-Agnostic) |
| --- | --- | --- |
| **Purpose-bound consent artefact** | Every grant captures an explicit, human-readable purpose (`"Mortgage renewal readiness"`), named provider, selected accounts, data categories, and issuance timestamp. | Consent must be a first-class persisted record (`POST /consents`, `GET /consents`), not a boolean flag in UI state. |
| **Data minimization** | Core required scope is **mortgage loan + primary chequing**; **TFSA/HISA savings** and historical depth are explicitly optional toggles. | API responses and simulation inputs must honor active scope filters—excluded accounts must not leak into calculations. |
| **Time-bound access** | Borrowers choose a finite validity window (e.g., `30` or `90` days) with a live countdown in the Consent Ledger and automatic expiry enforcement. | Every protected data read must validate `status == active` and `now < expires_at`, returning a structured expired-consent error otherwise. |
| **Instant, one-click revocation** | Revoking consent immediately terminates access, clears live account figures from view, and leaves a visible audit event (`POST /consents/{id}/revoke`). | Revocation must be enforced at the **API/data layer** (blocking/purging reads immediately), never merely hidden in client UI. |
| **Auditability & transparency** | The Consent Ledger shows grant history, active scope, expiry countdown, access/revocation events, and data-minimization changes. | State transitions (grant, scope update, data-read denied, revoke, expire) must append immutable audit entries. |
| **Zero credential sharing** | No bank username, password, or security-question input anywhere—eliminating screen-scraping patterns. | Mock auth uses opaque consent/token identifiers only; never collect or display password fields. |
| **Data-blind intermediary ethos** | Even as a prototype app (not an NBFC-AA), it mirrors minimal retention: only the data needed to compute illustrative simulations is read while consent is active. | Revocation must purge or invalidate cached financial payloads in client state and block downstream reads. |

---

## 4. Non-Goals & Regulatory / Trust Boundaries

| Boundary | Status | Rationale & Rule |
| --- | --- | --- |
| Real bank APIs, live credentials, or real PII | **Strictly Out of Scope** | Prototype uses synthetic Canadian household fixtures only; public repository hygiene forbids secrets or personal data. |
| Payment initiation, fund transfers, lump-sum execution, or automated lender switching | **Strictly Out of Scope** | Phase 1 of Canada's Consumer-Driven Banking Framework is read-only. Actionable outputs stop at checklists and negotiation prompts. |
| Financial, legal, or tax advice / personalized lender recommendations | **Strictly Out of Scope** | All rate, payment, coverage, lump-sum, and checklist outputs must be labelled **illustrative simulations**—never prescriptive advice (e.g., never "you should pick Lender X"). |
| Credit scoring, broker lead-generation, or live rate scraping/feeds | **Out of Scope (MVP)** | Avoids commercial bias, external fragility, and licensing implications; renewal offers use clearly labelled synthetic quotes or user-entered figures. |
| Redistributing copyrighted/restricted FDX spec files | **Prohibited** | `docs/specs/` may contain only original FDX-aligned notes, local placeholders, and synthetic schemas/fixtures. |
| UI-only consent hiding | **Prohibited** | Violates `AGENTS.md` revocation invariant. Blocked reads must originate from the API/data layer with an emitted audit event. |
| Multi-user authentication, real KYC, or accreditation flows | **Out of Scope (MVP)** | Synthetic single-session demo with selectable borrower personas keeps focus on consent governance and renewal decision-support. |
