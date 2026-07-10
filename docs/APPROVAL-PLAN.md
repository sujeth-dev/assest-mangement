# FIOS Development Approval Plan

Defines the gates development must pass through, who must approve each one, and what artifact proves the gate is satisfied. Gates are derived from PRD blocking dependencies (`docs/PRD.md` §8–§10) and the gaps in `docs/PRD-EVALUATION.md`. No work in a downstream plan-tree node (`docs/PLAN-TREE.md`) should start until its listed gate is approved — this is what makes "approval" mean something rather than being a rubber stamp after the fact.

## Roles

| Role | Responsibility here |
|---|---|
| **Product Owner (PO)** | Owns scope, non-goals, business model, metric targets |
| **Legal Counsel** | SEBI IA classification, output-format wording, data-retention/compliance requirements |
| **Engineering Lead** | Architecture, staffing, build-vs-buy calls, technical exit criteria |
| **Domain Expert(s)** | Per-engine sign-off on blueprint quality and eval agreement (contract role per §11.3) |
| **Security/Privacy Reviewer** | Data handling, encryption, access control, retention design |

On a small team these roles can collapse to fewer people, but each **approval** below should still be a distinct, recorded decision — not implied by silence.

## Gate 0 — PRD Approval *(current gate)*

| | |
|---|---|
| **Must be true** | PRD evaluation (`docs/PRD-EVALUATION.md`) reviewed; blocking gaps acknowledged with an owner and target date: (1) legal engagement scheduled, (2) business-model decision forced onto the Phase 0 calendar, (3) security/privacy added as a formal P0 requirement, (4) audit-log retention period defined |
| **Approver** | Product Owner |
| **Artifact** | This repo's `docs/` set, plus a PRD revision or addendum closing the four blocking gaps |
| **Unlocks** | Phase 0 / plan-tree node `0.x Fundamentals` |

## Gate 1 — Fundamentals Complete (Phase 0 exit)

| | |
|---|---|
| **Must be true** | All of plan-tree `0.1`–`0.9` built and reviewed: user model schema, deterministic allocation hierarchy (with distress "capacity" formula concretized), NBCA object spec frozen, engine interface spec frozen, eval harness runs end-to-end against a stub engine, country-layer interface defined, guardrail substrate passes adversarial test set, security/privacy design reviewed, calibration ledger schema exists. **Legal opinion on output format received** (may still be "requires changes" — see fallback below). Eval-suite v0 annotation source secured. Data-feed build-vs-buy decided. |
| **Approver** | Engineering Lead (technical completeness) **and** Legal Counsel (regulatory sign-off, non-delegable) |
| **Artifact** | Frozen schemas/specs committed to repo; signed legal memo; eval harness demo |
| **Fallback if legal says v1 format needs registration** | Do not proceed to Gate 2 on the current output-format assumption — PO convenes a scope-revision decision (reframe output, pursue RIA registration path from §6 P2 early, or delay) before Phase 1 work starts |
| **Unlocks** | Phase 1 — plan-tree nodes `1.x UDE`, `2.1`/`2.2` Wave 1 engines |

## Gate 2 — Business Model Decision

| | |
|---|---|
| **Must be true** | Free/premium, paid-only, or B2B2C decided; onboarding depth (plan-tree `4.1`) and metric targets (PRD §7) confirmed consistent with the choice |
| **Approver** | Product Owner (with Engineering Lead for feasibility) |
| **Artifact** | One-page decision record |
| **Timing** | Runs in parallel with Gate 1, must close no later than Gate 1 — profiling UX (`4.1`) cannot be finalized without it |
| **Unlocks** | Finalized onboarding flow work within Phase 1 |

## Gate 3 — Wave 1 Engine Maturity (Gold, Fixed Income independently)

| | |
|---|---|
| **Must be true** | Each engine independently reaches M3 (PRD §11.2): ≥100 expert-annotated Q&A pairs, ≥90% expert agreement, 0 specific-instrument outputs, every thesis carries invalidation conditions, 2-week shadow-mode run with no eval-bar regressions |
| **Approver** | Domain Expert for that engine (technical/content sign-off) **and** Engineering Lead (integration sign-off) |
| **Artifact** | Eval report per engine, shadow-mode log |
| **Unlocks** | Engine serves live NBCA reasoning behind the UDE (plan-tree `2.1`/`2.2` → production) |

## Gate 4 — Private Beta Entry (Phase 1 exit)

| | |
|---|---|
| **Must be true** | UDE + explanation layer + guardrails live; ≥1 Wave 1 engine at M3 (both preferred); 100-user beta cohort identified |
| **Approver** | Product Owner + Engineering Lead |
| **Artifact** | Beta readiness checklist |
| **Unlocks** | Phase 1 private beta run |

## Gate 5 — Data Feed Contracts (Build vs. Buy)

| | |
|---|---|
| **Must be true** | Decision made and contracted/implemented for India market data feeds (rates, gold, indices, inflation) — flagged in the PRD as non-blocking but the plan tree treats it as a hard dependency for Phase 2 (`2.3 Equity Engine` data-integration stage) |
| **Approver** | Engineering Lead (with Finance if a paid vendor contract is involved) |
| **Artifact** | Signed vendor contract or in-house ingestion pipeline spec |
| **Unlocks** | `2.3` Equity Engine data-integration stage |

## Gate 6 — Equity Engine Maturity

Same structure as Gate 3, applied to the Equity engine (plan-tree `2.3`, Wave 2).

## Gate 7 — Public Launch (Phase 2 exit)

| | |
|---|---|
| **Must be true** | All plan-tree `5.x Launch Readiness` items true: final legal review of the *shipped* output format (not just the Phase-0 opinion — confirm no drift), guardrail audit shows 0 specific-instrument outputs across a sampled-output review, audit logging verified live in production, compliance disclaimer verified surfacing every session |
| **Approver** | Legal Counsel (final) + Product Owner + Security/Privacy Reviewer |
| **Artifact** | Launch readiness checklist, signed; guardrail audit report |
| **Unlocks** | Public launch, India |

## Gate 8 — Post-Launch Growth Prioritization

| | |
|---|---|
| **Must be true** | Lagging metrics from PRD §7 available (30-day retention, action rate, profile freshness, NPS) |
| **Approver** | Product Owner |
| **Artifact** | Metrics review, prioritized P1 backlog matching PRD §10 Phase 3 ordering (aggregation → weekly brief → scenario simulator → insurance engine) |
| **Unlocks** | `6.x Growth` work |

## Standing rule: quality bar applies at every engine gate, forever

Per PRD §7, the ≥90% top-1 eval agreement bar is continuous, not a one-time launch gate — it must hold before **any** engine or prompt change ships, including post-launch changes to already-live engines. Treat every production prompt/engine change as implicitly re-triggering the relevant slice of Gate 3/6, scored by the eval harness (`0.5`), even though it isn't a distinct numbered gate above.

## Summary timeline view

```
Gate 0 (PRD approval) ──▶ Phase 0 ──▶ Gate 1 (Fundamentals) ─┬─▶ Phase 1 ──▶ Gate 4 (Beta entry)
                          Gate 2 (Business model, parallel) ─┘         │
                                                              Gate 3 (Wave 1 engines, per-engine)
                                                                        │
                          Gate 5 (Data feeds) ──▶ Phase 2 ──▶ Gate 6 (Equity engine)
                                                                        │
                                                              Gate 7 (Launch) ──▶ Gate 8 (Growth priority)
```
