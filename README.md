# FIOS — Financial Intelligence Operating System

This repo currently holds the planning layer for FIOS: the base product spec, its evaluation, and the development plan and approval gates derived from it. No application code has been written yet — this is Gate 0 (PRD Approval), the first checkpoint in `docs/APPROVAL-PLAN.md`.

## Docs

- [`docs/PRD.md`](docs/PRD.md) — the base product requirements document (v1.0 draft).
- [`docs/PRD-EVALUATION.md`](docs/PRD-EVALUATION.md) — evaluation of the PRD: strengths, blocking gaps, and internal-consistency issues to resolve before Phase 0 exits.
- [`docs/PLAN-TREE.md`](docs/PLAN-TREE.md) — the development work breakdown, structured bottom-up from fundamentals (schemas, interfaces, guardrails) through core engine, specialist engines, product surface, launch, and growth.
- [`docs/APPROVAL-PLAN.md`](docs/APPROVAL-PLAN.md) — the gated approval process for development: what must be true, who signs off, and what artifact proves each gate before the next phase of work starts.

## Where things stand

Read `docs/PRD-EVALUATION.md` §"Blocking gaps" first — four items need an owner and a date before Phase 0 (the fundamentals layer in `docs/PLAN-TREE.md`) can be called complete: legal engagement on SEBI IA classification, the business-model decision, a formal security/privacy requirement, and an audit-log retention policy.
