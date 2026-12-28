# SPEC.md — Renewal & Rate-Shock Radar (Canada FDX Prototype)

## 1. Product Vision
An India Account Aggregator–inspired, read-only mortgage renewal copilot for everyday Canadians.
It uses consent-gated, FDX-aligned mock banking data to detect upcoming mortgage maturities,
model payment-shock scenarios, and generate a structured renewal & negotiation checklist.

## 2. Non-Goals & Safety Guardrails
- Synthetic data only: No real bank APIs, live credentials, or PII.
- Read-only scope: Phase 1 of Canada's framework is read-only; no payment initiation or auto-switching.
- Decision support, not advice: Clearly label rate/payment estimates as illustrative simulations.

## 3. Core User Flows
1. Consent Grant (AA-Style): User selects purpose ("Mortgage renewal readiness"), scopes accounts
   (mortgage loan, primary chequing, optional TFSA/HISA), picks duration (e.g., 30/90 days), and approves.
2. Renewal Radar Dashboard: Shows maturity countdown, current rate/term, estimated payment delta
   under stress scenarios (e.g., +50 bps, +100 bps, flat), and cash-flow buffer from chequing.
3. Offer & Lump-Sum Simulator: Compare lender renewal quotes (fixed vs. variable, amortization impact,
   optional lump-sum prepayment before renewal).
4. Consent Ledger: Inspect active grants, expiration countdowns, data-minimization toggles, and
   one-click revocation (which immediately purges/blocks dashboard reads).

## 4. Data & Contract Layer (/docs/specs/ + Mock Server)
- Store FDX-aligned sample fixtures and OpenAPI/schema notes in /docs/specs/ (do not redistribute
  restricted spec files; reference local placeholders until you download FDX specs directly).
- Mock API endpoints:
  - POST /consents, GET /consents, POST /consents/{id}/revoke
  - GET /accounts (loan, deposit, savings)
  - GET /accounts/{id}/transactions (recurring housing & income cash flows)
- Error states to test: expired consent, revoked token, missing escrow/tax-reserve metadata, empty history.

## 5. Acceptance Criteria (Demo-Ready)
- Revoking consent immediately hides live account figures and shows an audit event.
- Changing renewal rate/term updates monthly payment, cash-flow coverage ratio, and renewal checklist.
- Browser walkthrough passes desktop + mobile viewports with zero console/runtime errors.
