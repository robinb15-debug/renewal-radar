# Build-Agent Roster, Ownership Matrix & Wave Plan

> **Owner:** Tech Lead Agent · **Status:** Draft — ready to author `.agents/agents/*.md` **after Gate 1/2 approval**  
> **Traceability:** [adr-001-draft.md](file:///d:/Renewal%20Radar/docs/architecture/adr-001-draft.md) · [fdx-api-evaluation.md](file:///d:/Renewal%20Radar/docs/specs/fdx-api-evaluation.md) · [AGENTS.md](file:///d:/Renewal%20Radar/AGENTS.md)

---

## 1. Lean 5-Role Build & UX Roster & Zero-Overlap Ownership

Every UX/build/QA role owns a **disjoint directory slice** — zero concurrent edits to the same file. Shared root configs (`package.json`, `tsconfig.json`, `vite.config.ts`) and living decks remain orchestrator/owner-controlled.

| Agent Role | Exclusive Write Paths | Does NOT Touch | Core Responsibility |
| --- | --- | --- | --- |
| **`ux-designer`** | `docs/ux/**` | `src/**`, `server/**`, `docs/product/**`, `docs/architecture/**`, `docs/specs/**`, `docs/*.html` | **(Wave 0.5 — Pre-Code):** Translate `prd.md` into 2–3 clickable, responsive offline HTML prototype options + `flow-options.md` so the user finalizes the UX before UI/MW coding begins. |
| **`specs-data-agent`** | `docs/specs/fixtures/**`<br>`server/data/**` | `server/middleware/**`, `server/routes/**`, `src/**`, `tests/**`, `docs/product/**`, `docs/ux/**` | Author synthetic Canadian persona datasets (Priya & Marco ON, David BC, Amélie QC), 4 gap/error scenarios, and typed seed loader. Zero PII, zero copyrighted FDX dumps. |
| **`backend-math-agent`** | `server/**` *(except `server/data/**`)*<br>`src/lib/mortgage/**` | `server/data/**`, `docs/specs/fixtures/**`, `src/app/**`, `src/components/**`, `src/styles/**`, `tests/**` | Implement pure Canadian mortgage math + types, Hono mock REST API, `consentGuard` revocation middleware, in-memory store, and immutable anonymized audit log. |
| **`frontend-ui-agent`** | `src/app/**`<br>`src/components/**`<br>`src/styles/**` | `server/**`, `src/lib/mortgage/**`, `docs/specs/**`, `tests/**`, `docs/product/**`, `docs/ux/**` | Build responsive desktop + mobile UI matching the finalized `docs/ux/` HTML prototype: Consent Grant, Top Context Strip, 3-pillar dashboard/simulator/scorecard, dynamic checklist, Consent Ledger, error states, disclaimers. |
| **`qa-audit-agent`** | `tests/**` | `server/**`, `src/**`, `docs/specs/fixtures/**`, `docs/product/**`, `docs/ux/**` | Independent verification: Vitest math/edge-case tests, API revocation/scope security tests, Playwright desktop + mobile walkthroughs (`0` console/runtime errors) for UAT readiness. |

*(Protected files outside all 4 roles: `AGENTS.md`, `SPEC.md`, `docs/product/**`, `docs/architecture/**`, `docs/stakeholder-deck.html`, `docs/technical-deck.html`.)*

---

## 2. Inputs, Deliverables & Definition of Done (DoD)

| Role | Key Inputs | Deliverables | Definition of Done |
| --- | --- | --- | --- |
| **`specs-data-agent`** | `docs/specs/fdx-api-evaluation.md`, `docs/product/personas-and-needs.md`, Gate 1 `OQ-01/02/06/10` | JSON fixtures for 3 personas + synthetic quote sets + 4 error-state fixtures (`expired`, `revoked`, `missing escrow`, `empty txns`) + `server/data/index.ts` loader | Zero real bank names or PII; neutral lender labels only; covers Standard/Collateral/`UNKNOWN`, Provided/`MISSING` escrow, and `MISSING` penalty method; schema passes TS check. |
| **`backend-math-agent`** | `adr-001-draft.md`, `fdx-api-evaluation.md`, `server/data/` types | `src/lib/mortgage/{types,compounding,prepayment,coverage,scorecard,checklist,constants}.ts`; `server/{index,store/*,middleware/consentGuard,routes/*}.ts` | Semi-annual fixed compounding matches *Interest Act* s. 6; variable caveat returned; **zero payment/write routes**; every `/accounts*` route uses `consentGuard`; revoking blocks next HTTP call with `403 CONSENT_REVOKED` + audit event. |
| **`frontend-ui-agent`** | Typed API/math contracts (`src/lib/mortgage/types.ts`), `docs/product/solution-approach.md` | App shell + API client (`AbortController` purge on revoke), Consent Grant, Context Strip, 3 pillars, Consent Ledger, Simulator Error Switcher | Works at desktop (`1280×800`) and mobile (`390×844`); missing escrow never shows `$0`; neutral scorecard (no B-lender stereotyping); visible *"illustrative simulation — synthetic data"* badges; revoking clears UI immediately. |
| **`qa-audit-agent`** | Running mock API + Vite UI, `SPEC.md` §5 acceptance criteria | `tests/unit/*.test.ts`, `tests/api/*.test.ts`, `tests/e2e/*.spec.ts` + concise QA findings report | Passes all unit math assertions, proves API-layer `403` post-revocation & excluded-account blocking, passes desktop + mobile Playwright flows with **0 console/page errors**, verifies disclaimer presence & zero forbidden strings. |

---

## 3. Wave Execution Plan

```text
Wave 1 (Parallel)        Sync 1         Wave 2 (Parallel)           Sync 2         Wave 3 (Sequential)
┌──────────────────┐   ┌──────────┐   ┌────────────────────┐     ┌──────────┐   ┌──────────────────┐
│ specs-data-agent │──▶│ Contract │──▶│ backend-math-agent │────▶│ Wired    │──▶│  qa-audit-agent  │
│ (fixtures/data)  │   │ & Types  │   │ (Hono API + guard) │     │ Local    │   │ (Vitest +        │
├──────────────────┤   │ Freeze   │   ├────────────────────┤     │ Demo     │   │  Playwright      │
│ backend-math     │──▶│          │──▶│ frontend-ui-agent  │────▶│ Smoke    │   │  Desktop+Mobile) │
│ (pure math+types)│   └──────────┘   │ (3-pillar UI)      │     └──────────┘   └──────────────────┘
└──────────────────┘                  └────────────────────┘
```

1. **Bootstrap (Orchestrator, pre-Wave 1):** Scaffold `package.json`, `tsconfig.json`, `vite.config.ts`, Vitest & Playwright configs.
2. **Wave 1 (Parallel):** `specs-data-agent` builds synthetic fixtures while `backend-math-agent` builds pure math & shared TS contract types (`src/lib/mortgage/**`). Zero dependency conflict.
3. **Sync Checkpoint 1:** Freeze `src/lib/mortgage/types.ts` + confirm `server/data/` exports match contract.
4. **Wave 2 (Parallel):** `backend-math-agent` completes `server/**` Hono routes + `consentGuard` while `frontend-ui-agent` builds the 3-pillar UI against the frozen typed contract + Vite proxy.
5. **Sync Checkpoint 2:** Verify live API wiring locally, especially `POST /consents/{id}/revoke` → `403` + immediate UI purge.
6. **Wave 3 (`qa-audit-agent`):** Full Vitest + Playwright suite. Route any defect strictly back to the owning role (never let QA patch `src/` or `server/`).

### When to Use `/swarm` vs. Sequential Subagents
- **Use parallel subagents / `/swarm`:** Inside **Wave 1** (`specs-data-agent` + pure math) and **Wave 2** (`server/**` API + `src/**` UI) because file ownership is strictly disjoint and contracts are frozen at Sync 1.
- **Use sequential handoff:** At **Bootstrap**, **Sync Checkpoints 1 & 2**, and **Wave 3 (`qa-audit-agent`)** — verifying integration before fan-out prevents wasted rework from API/type drift.

---

## 4. Ready-to-Author `.agents/agents/*.md` Prompt Briefs *(Post-Gate 1/2)*

> Do **not** create `.agents/agents/*.md` until the user approves Gate 1/2 (`adr-001-draft.md` + `open-questions.md`). Paste each brief directly into its matching agent file once approved.

### `specs-data-agent.md`
- **Scope:** Own `docs/specs/fixtures/**` and `server/data/**` only.
- **Mission:** Build synthetic, zero-PII Canadian mortgage renewal fixtures matching `src/lib/mortgage/types.ts` and `docs/specs/fdx-api-evaluation.md`: (1) Priya & Marco (ON, standard charge, escrow provided), (2) David (BC, collateral charge, `escrowStatus: "MISSING"`), (3) Amélie (QC, urgent ≤30d, *hypotheque* note, `UNKNOWN` penalty/charge), plus neutral lender quote sets (`Bank A (Incumbent)`, `Lender B (Switch)`, `Lender C (Variable)`) and deterministic empty-transaction/expired fixtures.
- **Guardrails:** No restricted FDX files, no real bank names, no PII, never write `$0` for missing escrow (`null` + `"MISSING"`).

### `backend-math-agent.md`
- **Scope:** Own `server/**` (excluding `server/data/**`) and `src/lib/mortgage/**` only.
- **Mission:** Implement pure Canadian mortgage math (fixed semi-annual compounding per *Interest Act* s. 6, variable monthly-compounding caveat, lump-sum & runway, cash-flow coverage ratio, neutral offer scorecard with switch break-even, dynamic checklist engine) and the Hono mock REST API (`/consents`, `/consents/{id}`, `/consents/{id}/revoke`, `/audit-events`, `/accounts`, `/accounts/{id}/transactions`).
- **Guardrails:** Enforce `consentGuard` on every `/accounts*` route; emit immutable anonymized audit events; expose **zero** payment/write routes; no edits to `server/data/**` or `src/components/**`.

### `frontend-ui-agent.md`
- **Scope:** Own `src/app/**`, `src/components/**`, and `src/styles/**` only.
- **Mission:** Build a crisp, accessible, desktop + mobile React SPA matching the prototype's calm dark-modern aesthetic: Consent Grant flow (AA-style, no credentials), Top Context Strip (`T-X days` + consent badge), Pillar 1 (affordability, lump sum vs. runway, breathing-room lever), Pillar 2 (90–120d rate hold, neutral scorecard, break-even), Pillar 3 (fixed vs. variable, term, penalty risk), dynamic checklist, Consent Ledger (toggle optional `TFSA/HISA`, one-click Revoke, audit log), and calm error/empty states.
- **Guardrails:** Display *"Illustrative simulation — synthetic data — not financial advice"* prominently; abort in-flight requests and clear all figures immediately on revoke; never render missing escrow as `$0`; no B-lender stereotyping; zero runtime/console errors.

### `qa-audit-agent.md`
- **Scope:** Own `tests/**` only.
- **Mission:** Write Vitest unit tests (semi-annual compounding precision, missing escrow/penalty/charge fallbacks, prepayment cap warnings, break-even math), API contract tests (`401`/`403` on missing/expired/revoked consent, `ACCOUNT_NOT_SCOPED` when `TFSA/HISA` toggled off, `0` payment routes, anonymized audit log), and Playwright E2E walkthroughs on desktop (`1280×800`) and mobile (`390×844`) asserting zero console/page errors and immediate post-revocation data clearing.
- **Guardrails:** Read-only against `src/` and `server/`; report defects cleanly by owning agent role.
