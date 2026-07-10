# PRD Evaluation — FIOS v1.0 draft (2026-07-10)

Evaluation of `docs/PRD.md` against buildability, internal consistency, and launch risk. This is the base document the plan tree and approval gates (below) are derived from.

## Verdict

**Strong draft, not yet approvable as-is.** The scoping discipline (§0, §3) and the rules-first/LLM-second architecture (§5) are the right calls — they make the product testable instead of a prompt wrapped in a promise. But three things currently sit as "open questions" while the timeline (§10) proceeds as if they were already resolved. Those need to close **before** Phase 0 is called done, not during it. See §"Blocking gaps" below.

## Strengths

- **One sharp primitive (NBCA).** Every requirement, metric, and UI element traces back to a single typed object (§5, §6 P0-3). This is unusual PRD discipline — most "AI advisor" docs describe a vibe, not a schema.
- **Deterministic core, generative shell.** "All financial arithmetic computed in code, not by the LLM" (P0-5) is the single most important sentence in the doc. It's what makes the eval bar (§7, §11.1 stage 4) meaningful instead of aspirational.
- **Maturity gating (M0→M3, §11.2)** stops the classic failure mode of shipping a plausible-sounding but uncalibrated engine straight to production. "Only M3 engines serve production NBCA reasoning" is enforceable because it's tied to a measured eval-agreement threshold, not a subjective review.
- **Non-goals are load-bearing, not filler** (§3). Excluding execution, specific-instrument picks, multi-country, and four asset classes is what makes a 6-week Phase 0 plausible at all.
- **Metrics are falsifiable** (§7): specific percentages, specific windows, a named audit cadence (weekly 200-output review). This is rare and should be preserved as-is through planning.

## Blocking gaps (must close before Phase 0 exit)

1. **Legal opinion has no owner or engagement plan.** §9 marks SEBI IA classification as "[Legal — blocking]" and §10 says it gates Phase 1 exit, but nothing in the document names who is retained, when engagement starts, or what the fallback is if the opinion says v1's framing *does* require registration. Recommendation: engage a securities-law counsel in the first week of Phase 0, not the last — a 6-week runway is not enough lead time if the answer requires reframing the entire output format (P0-3).
2. **Business model is undecided but architecture assumes an answer.** §9 flags "free / paid / B2B2C" as blocking for onboarding depth and metric targets, yet P0-1 already specifies a ≤15-minute profiling flow and §7 already sets retention/action-rate targets. Recommendation: force this decision in parallel with, not after, Phase 0 — profiling UX and the metrics dashboard both fork on the answer.
3. **No security/privacy requirement for the user model.** The user model (§5, P0-1) stores income, debts, insurance, dependents — high-sensitivity PII plus financial data — yet the PRD has no requirement for encryption at rest, access control, data residency, or breach handling. This is a gap the PRD itself doesn't flag as an open question, which is more concerning than the ones it does flag. Recommend adding as a new P0 requirement, not deferring to engineering discretion.
4. **Audit log retention is unspecified.** P0-7 requires an audit log of every NBCA + reasoning chain shown to every user but gives no retention period, deletion policy, or user-data-export mechanism. Given the regulatory framing in §8, this should be defined alongside the legal opinion, not left implicit.

## Secondary gaps (resolve during Phase 0, non-blocking for kickoff)

- **Distress-mode trigger logic is named but not specified.** P0-5 requires investment NBCAs to be suppressed "given distress signals (debt > capacity, income loss)" — but "capacity" isn't defined anywhere in the deterministic hierarchy (§5). This needs to be a concrete formula before it's a testable acceptance criterion, and it belongs in the same Phase 0 workstream as the allocation hierarchy itself.
- **Data feed build-vs-buy is marked non-blocking but gates Phase 2** (§10 dependency line contradicts the "non-blocking" label in §9). Recommend resolving this in Phase 0/Wave 1, since Wave 1 engine work (§11.3) can't reach the Data Integration stage (§11.1 stage 3) without it.
- **Eval annotation source is undecided** (§9) but the entire quality bar (§7, §11.1 stage 4) depends on expert-annotated ground truth existing before any engine reaches M3. This is effectively a Phase 0 dependency even though it's labeled non-blocking.
- **India Account Aggregator (AA) framework** is mentioned only as a P1 retention lever (§6) but AA integration requires RBI-licensed-AA participation/partnership, which has its own lead time. Worth a design note now even though build is deferred.
- **No staffing/budget attached to the "minimum viable team per engine wave"** (§11.3). The org can't commit to the Wave 1/2/3 cadence without knowing headcount is funded.

## Internal consistency check

- §9 and §10 disagree on blocking status for the data-feed question (see above) — reconcile in the next PRD revision.
- §7's "quality bar" (≥200 profiles, ≥90% top-1 agreement) is stated as a continuous gate but only appears operationally in §11.1 stage 4 for *engines*; it's unclear whether the same bar applies to the UDE's allocation hierarchy itself (P0-2) or only to specialist-engine answers. Recommend clarifying scope in the next revision.
- P0-2's acceptance criterion ("identical profiles yield identical rankings") is achievable given the rules-first design, but only if the LLM's role is strictly explanation/personalization and never alters ranking order — this constraint should be made explicit as an architectural invariant, not just implied by "UDE owns ranking."

## Recommendation

Proceed to planning (plan tree + approval gates, below) with **Gate 0** requiring: legal engagement started, business-model decision forced onto the Phase 0 timeline, and security/privacy + audit-retention added as explicit P0 requirements in the next PRD revision. Everything else in the document is buildable as written.
