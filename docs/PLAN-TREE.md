# FIOS Development Plan Tree

Derived from `docs/PRD.md` §5, §6, §10, §11 and the gaps identified in `docs/PRD-EVALUATION.md`. Structured bottom-up: **fundamentals first** (the substrate nothing else can be built without), then the layers that depend on them, then growth/expansion work. Each node names its PRD source and its exit condition.

```
FIOS
│
├── 0. FUNDAMENTALS  (Phase 0 — nothing above this layer can start until these exist)
│   │
│   ├── 0.1 User Model Schema                              [PRD §5, P0-1]
│   │       income, expenses, debts, assets, insurance, dependents,
│   │       goals, risk tolerance, tax residency — versioned & longitudinal
│   │       exit: schema reviewed, partial-profile handling defined
│   │
│   ├── 0.2 Deterministic Allocation Hierarchy              [PRD §5, P0-2, P0-5]
│   │       emergency fund → high-interest debt → insurance gaps →
│   │       goal-matched investing; "capacity" formula for distress-mode
│   │       (gap flagged in evaluation — must be concretized here)
│   │       exit: hierarchy is pure code, unit-tested, no LLM in the math path
│   │
│   ├── 0.3 NBCA Object Spec                                [PRD §5]
│   │       {action, amount_range, rationale_chain[], evidence[],
│   │        confidence, invalidation_conditions[], alternatives[],
│   │        opportunity_cost}
│   │       exit: schema frozen — UI, evals, and audit log all consume it
│   │
│   ├── 0.4 Engine Interface Spec                           [PRD §11.4]
│   │       current_state() / drivers() / scenarios() /
│   │       answer(question) → {claim, causal_chain, evidence[],
│   │       confidence, invalidators[]}
│   │       exit: interface frozen before any specialist engine is built
│   │
│   ├── 0.5 Eval Harness                                    [PRD §11.4, §7]
│   │       shared scorer: accuracy, calibration, citation integrity,
│   │       guardrail compliance; feeds the ≥90% top-1 agreement bar
│   │       exit: harness runnable against a stub engine end-to-end
│   │
│   ├── 0.6 Country Layer Abstraction (India-first)         [PRD §5, P2]
│   │       tax, instruments (SGB/PPF/EPF/ELSS), regulation, inflation
│   │       behind a country interface even though only India ships v1
│   │       exit: interface defined so market #2 is config, not rewrite
│   │
│   ├── 0.7 Compliance & Guardrail Substrate                [PRD P0-5, P0-7]
│   │       specific-instrument refusal/reframe, distress-mode switch,
│   │       education/decision-support disclaimer, audit log write path
│   │       exit: guardrail unit tests pass on the adversarial prompt set
│   │
│   ├── 0.8 Security & Data Privacy Substrate  ★ new — see evaluation gap
│   │       encryption at rest/in transit, access control, PII handling,
│   │       audit-log retention policy, data export/delete for users
│   │       exit: added to PRD as formal P0; design reviewed before any
│   │             real user data is stored
│   │
│   └── 0.9 Regime-Change Monitor + Calibration Ledger      [PRD §11.4]
│           shared anomaly detection over driver series; logs every
│           dated probabilistic claim for later resolution
│           exit: ledger schema exists, even if empty at launch
│
├── 1. CORE ENGINE — Universal Decision Engine (UDE)         [PRD §5, P0-2]
│   │   depends on: 0.1, 0.2, 0.3, 0.7
│   ├── 1.1 Ranking logic (consumes 0.2, outputs 0.3 objects)
│   ├── 1.2 LLM personalization/explanation layer
│   │       (explains and personalizes only — never reorders; see
│   │        invariant flagged in evaluation)
│   └── 1.3 Profile-update / re-rank diff loop              [P0-6]
│
├── 2. SPECIALIST ENGINES                                    [PRD §11]
│   │   depends on: 0.4, 0.5, 0.6, 0.9 — each engine independently
│   │   matures M0→M3 (§11.2) before touching the UDE
│   │
│   ├── 2.1 Wave 1 — Gold Engine                 [Phase 1]
│   │       research blueprint → knowledge build → data integration →
│   │       eval (≥100 Q&A, ≥90% agreement) → shadow-mode integration
│   │
│   ├── 2.2 Wave 1 — Fixed Income Engine         [Phase 1]
│   │       same 5-stage pipeline as 2.1, run in parallel
│   │
│   └── 2.3 Wave 2 — Equity Engine (asset-class level)   [Phase 2]
│           same pipeline, larger driver graph
│
├── 3. EXPLANATION & OUTPUT LAYER                             [PRD §5, P0-3]
│   │   depends on: 0.3, 1.2
│   ├── 3.1 NBCA card rendering (summary → reasoning → evidence)
│   ├── 3.2 Progressive disclosure UX (open design question, PRD §9)
│   └── 3.3 Confidence / invalidator / opportunity-cost display
│
├── 4. PRODUCT SURFACE                                        [PRD P0-1, P0-6, P0-7]
│   │   depends on: 0.1, 0.7, 0.8, 3.x
│   ├── 4.1 Guided profiling / onboarding flow (≤15 min target)
│   ├── 4.2 Profile edit + re-rank diff UI
│   └── 4.3 Compliance disclaimer surfacing, per-session
│
├── 5. LAUNCH READINESS                                       [Phase 2 exit]
│   │   depends on: everything above at M3 for shipped engines
│   ├── 5.1 Legal sign-off on output format (blocking, see evaluation)
│   ├── 5.2 Guardrail audit: 0 specific-instrument outputs, sampled
│   ├── 5.3 Audit logging live in production
│   └── 5.4 Public launch, India
│
└── 6. GROWTH / P1+ (post-launch, ordered by retention impact)  [PRD §6, §10]
    ├── 6.1 Account aggregation (India AA) — biggest retention lever
    ├── 6.2 Weekly capital brief (push digest)
    ├── 6.3 Scenario simulator ("what if…")
    ├── 6.4 Insurance gap engine (Wave 3)
    └── 6.5 [P2, design-only for now] multi-country, real estate,
              crypto, RIA-registered advice tier, B2B2C/advisor mode
```

## Why this ordering (fundamentals-first rationale)

- **0.x exists because nothing above it is meaningful without it.** You cannot build a specialist engine (2.x) without an engine interface (0.4) and eval harness (0.5) to hold it to a standard. You cannot render an NBCA card (3.x) without the NBCA schema (0.3) being frozen. You cannot let real users profile themselves (4.x) without a security substrate (0.8) — this is the one node the PRD itself doesn't name but the plan tree adds, per the evaluation.
- **1.x (UDE) sits above fundamentals but below specialist engines** because the PRD explicitly allows the UDE to ship and reason (at asset-class level, low confidence) before any engine reaches M3 — the deterministic hierarchy alone produces valid NBCAs (debt vs. emergency fund vs. insurance) with zero specialist-engine input.
- **2.x engines mature independently and in parallel waves**, per §11.3 — they share infrastructure (0.4, 0.5) but not domain work, so Gold and Fixed Income (Wave 1) do not block each other.
- **3.x and 4.x can be built in parallel with 2.x** once 0.3 (NBCA spec) is frozen, since they consume the object shape, not the engines themselves.
- **5.x is a gate, not a build phase** — it's the checklist that must be true before 6.x (growth) work starts, matching PRD §10's Phase 2 exit criteria.
- **6.x is explicitly sequenced by retention impact**, per PRD §10 Phase 3 ordering — account aggregation first because profile freshness (a §7 lagging metric) depends on it.

## Cross-reference to PRD phases

| Plan tree node | PRD phase | Weeks (PRD §10) |
|---|---|---|
| 0.x Fundamentals | Phase 0 | 1–6 |
| 1.x UDE, 2.1/2.2 Wave 1 engines, 3.x/4.x (beta scope) | Phase 1 | 7–16 |
| 2.3 Equity engine, 4.2 update loop, 5.x launch readiness | Phase 2 | 17–26 |
| 6.x Growth | Phase 3 | post-launch |
