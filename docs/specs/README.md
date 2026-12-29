# `/docs/specs/` — FDX-Aligned Specs & Local Placeholder Guide

> **Owner:** Tech Lead Agent (`specs-data-agent` owns `docs/specs/fixtures/**` once approved at Gate 1/2)  
> **Traceability:** [SPEC.md](file:///d:/Renewal%20Radar/SPEC.md) §4 · [AGENTS.md](file:///d:/Renewal%20Radar/AGENTS.md)  
> **Repository Visibility:** Public — strictly synthetic, non-copyrighted artifacts only.

---

## 1. Non-Negotiable Redistribution Policy

`[Grounded Fact]` Per [AGENTS.md](file:///d:/Renewal%20Radar/AGENTS.md) Guardrail #4 and [SPEC.md](file:///d:/Renewal%20Radar/SPEC.md) §4:

- **Do NOT commit or paste copyrighted/restricted Financial Data Exchange (FDX) specification files** (official OpenAPI YAML/JSON bundles, member-only PDFs, or verbatim schema dumps) into this directory.
- **What IS allowed here:**
  - Original FDX-aligned design notes and gap analyses (e.g., [fdx-api-evaluation.md](file:///d:/Renewal%20Radar/docs/specs/fdx-api-evaluation.md)).
  - Original minimal field-mapping tables and mock REST contract notes.
  - Synthetic JSON seed fixtures (fake households, fake balances, fake account IDs — zero PII, zero real institution names).
- **If you want to cross-check against official FDX v6 specs locally:** Download them directly from FDX into `docs/specs/local-fdx/` and ensure that folder stays gitignored before copying anything inside it.

---

## 2. Directory Guide (Current & Planned)

| Path | Status | Owner | Purpose |
| --- | --- | --- | --- |
| `docs/specs/README.md` | Active | `tech-lead` | Policy reminder and directory map (this file). |
| `docs/specs/fdx-api-evaluation.md` | Active | `tech-lead` | Read-only spec comparison (FDX v6 vs. India AA vs. UK/AU CDR), 3-pillar field matrix, 4 Canadian mortgage gaps, mock REST contract, error matrix. |
| `docs/specs/fixtures/` | Planned (Wave 1) | `specs-data-agent` | Synthetic, non-PII persona & error-state JSON fixtures (Priya & Marco ON, David BC, Amélie QC, plus deterministic error scenarios). |
| `docs/specs/local-fdx/` | Optional local-only *(gitignored)* | Human developer | Drop-in placeholder for any locally downloaded official FDX reference files. **Never commit.** |

---

## 3. Evidence Tag Convention

All files under `docs/specs/` label claims consistently:
- **`[Grounded Fact]`** — Verified regulatory, statutory, or repository fact.
- **`[Illustrative Assumption]`** — Placeholder modeling assumption used for synthetic demos (e.g., 15% prepayment cap, illustrative rates).
- **`[Provisional — Gate 1]`** — Design choice awaiting final product/human sign-off (e.g., `OQ-01`–`OQ-12` or PM's leaner 3-pillar spine).

---

## 4. Safety Checklist Before Adding Any File Here
1. Zero real bank credentials, OAuth tokens, API keys, or personal data.
2. Zero restricted/copyrighted FDX OpenAPI files or verbatim excerpts.
3. Read-only contract only — **no payment initiation, transfer, or lender-switch write endpoints**.
4. Neutral lender labels only (*"Bank A (Incumbent)"*, *"Lender B (Switch)"*) — no real Canadian bank trademarks or stereotyping.
