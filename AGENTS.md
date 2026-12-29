# AGENTS.md — Renewal & Rate-Shock Radar

Always-on project rules shared by every agent working in this repository.

## Source of Truth
- Read `SPEC.md` before doing any work. It defines product vision, non-goals, core flows, mock API contracts, and demo-ready acceptance criteria.
- Keep all work traceable to `SPEC.md`. Flag conflicts or ambiguities instead of silently inventing requirements.

## Non-Negotiable Safety & Regulatory Guardrails
1. **Synthetic data only:** Never connect to real bank APIs, request live credentials, or include real PII.
2. **Read-only scope:** Phase 1 of Canada's Consumer-Driven Banking Framework is read-only. Never design or implement payment initiation, fund transfers, or automated lender switching.
3. **Decision support, not financial advice:** Label all rate, payment, coverage, and checklist outputs as *illustrative simulations* — never prescriptive advice.
4. **No restricted spec redistribution:** Under `docs/specs/`, store only original FDX-aligned notes, local placeholders, and synthetic fixtures. Never paste or redistribute copyrighted/restricted FDX specification files.
5. **Consent revocation invariant:** Revoking consent must be enforced at the API/data layer (immediately blocking/purging reads and emitting an audit event), never merely hidden in the UI.

## Canadian Mortgage Domain Rules
- Explicitly document compounding and convention assumptions (e.g., Canadian fixed-rate mortgages compound semi-annually by statute, not monthly like US mortgages; variable-rate compounding depends on lender terms).
- Surface Canadian-specific factors where relevant: 120-day rate-hold windows, prepayment privilege caps (often 10–20% annual lump-sum without penalty), straight renewal vs. collateral-charge / switch friction, property tax / escrow reserves, and OSFI B-20 stress-test nuances for switches.
- Keep all currency, terminology ("chequing", "amortization", "term", "TFSA", "HISA"), and dates consistent with Canadian usage.

## Multi-Agent Workspace Ownership & Handoffs
| Agent | Writes To | Does NOT Modify |
| --- | --- | --- |
| `product-manager` | `docs/product/**`, `docs/stakeholder-deck.html` | `docs/architecture/`, `docs/technical-deck.html`, `docs/specs/`, `docs/ux/`, app code |
| `tech-lead` | `docs/architecture/**`, `docs/technical-deck.html` (and high-level contract notes in `docs/specs/` if needed) | `docs/product/`, `docs/stakeholder-deck.html`, `docs/ux/`, app code |
| `ux-designer` | `docs/ux/**` | `docs/product/`, `docs/architecture/`, `docs/specs/`, `docs/*.html`, app code |
| Build/QA agents | *Assigned later by `docs/architecture/agent-roster.md`* | Files outside assigned ownership |

## Living Stakeholder Decks (Offline Dark Keynote HTML)
- Both decks live side-by-side under `docs/` as **self-contained, single-file HTML** presentations (no external CDN dependencies, modern dark keynote theme, arrow-key/click nav, speaker notes toggle, `@media print` PDF support, and a link to the companion deck):
  - **Functional / Product Deck:** `docs/stakeholder-deck.html` — created and updated by `product-manager` every time it creates or updates a deliverable under `docs/product/`.
  - **Technical Architecture Deck:** `docs/technical-deck.html` — created and updated by `tech-lead` every time it creates or updates a deliverable under `docs/architecture/` or `docs/specs/`.
- Clearly label illustrative simulations, synthetic data, and evidence tags (`[Grounded Fact]`, `[Illustrative Assumption]`, `[Open Decision]`) on slides as well as in Markdown docs.

- Communicate handoffs through committed Markdown files, not assumptions from prior chat history.
- Record unresolved decisions in `open-questions.md` (or an ADR's Open Questions section) so the user can approve at human gates.
- Subagents must not run `git commit` or `git push`; the user and orchestrator manage Git checkpoints after review.
- Remember this repository is **public** — never commit secrets, tokens, or personal data.
