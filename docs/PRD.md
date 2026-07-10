# PRD — Financial Intelligence Operating System (FIOS)

**Version:** 1.0 draft · **Date:** 2026-07-10 · **Author:** DEN
**Status:** For review

---

## 0. The Sharpened Concept

**One line:** FIOS answers a single question, continuously: *"What is the best next use of my money?"*

The original vision is strong but tries to be everything at once (11 engines, global coverage, street-level real estate data). The refinement below keeps the core insight — **capital allocation as the product, not asset recommendations** — and makes three sharpening moves:

1. **The core primitive is the "Next Best Capital Action" (NBCA).** Every interaction resolves to one ranked, explained action: "pay down this debt before investing," "your emergency fund gap is your highest-return asset right now," "close your insurance gap before adding equity exposure." This is the unit of value, the thing no robo-advisor or portfolio tracker produces, and the thing users can evaluate FIOS on.
2. **The moat is the reasoning + user model, not the data.** Market data is commoditized. What compounds is (a) a structured, longitudinal model of the user's full financial life and (b) an explanation engine that shows causal chains, confidence, and invalidation conditions. Specialist engines are a *content architecture* for that reasoning — not eleven separate products.
3. **Ship one country, three engines, guidance-not-advice.** v1 is India (largest underserved retail investing population, clear instrument set: equity/gold/FD-debt), positioned as financial *education and decision support* — never "buy X" — which keeps v1 outside regulated investment-advice territory while that licensing path is explored in parallel.

**Positioning vs. adjacent products:**

| | Robo-advisor | Portfolio tracker | ChatGPT-style copilot | **FIOS** |
|---|---|---|---|---|
| Scope | Investable assets only | What you already own | Ad-hoc Q&A, no memory of your finances | All capital: cash, debt, insurance, education, business |
| Output | Auto-managed portfolio | Dashboards | Generic answers | Ranked next action + causal explanation |
| Persistence | Account-level | Account-level | None | Longitudinal user financial model |

---

## 1. Problem Statement

Individuals make dozens of interdependent capital decisions — invest vs. prepay debt, insure vs. self-insure, upskill vs. save — but every existing tool optimizes one silo (a portfolio, a budget, a policy). No product reasons across the whole balance sheet of a person's life, so people systematically misallocate: they buy equity while carrying 14% credit-card debt, hold no term insurance while SIP-ing into mutual funds, or ignore that a ₹80K certification outperforms any market return. The cost is measured in decades of compounding lost to fixable allocation errors, and the pain is most acute for the mass-affluent who can't afford a human financial planner.

## 2. Goals

1. **User goal:** A user with a complete profile receives a personalized, explained NBCA ranking within their first session — target: 80% of onboarded users see their first NBCA within 15 minutes.
2. **User goal:** Recommendations are *understood*, not just received — target: ≥60% of users can pass the one-tap "did this explanation make sense?" check, and ≥40% expand at least one "why" chain per session.
3. **Business goal:** 30-day retention ≥35% for users who complete profiling (the product only works if the user model stays current).
4. **Business goal:** ≥25% of monthly active users take a self-reported action on an NBCA within 90 days (the trust metric that unlocks premium pricing).
5. **Trust goal:** Zero recommendations that name a specific security, property, or token in v1; 100% of recommendations carry confidence level, invalidation conditions, and opportunity-cost framing.

## 3. Non-Goals (v1)

1. **No brokerage, execution, or money movement.** Regulatory burden and trust risk dwarf the benefit; FIOS decides and explains, users execute elsewhere.
2. **No specific-instrument recommendations** (no "buy TCS," no "buy this flat"). This is both the philosophy and the line that keeps v1 in education/decision-support territory rather than licensed investment advice.
3. **No multi-country support.** Country layers are an architecture requirement (P2) but a single-market product decision. India only.
4. **No real estate, crypto, business, or education engines in v1.** The street-level real estate hierarchy alone is a multi-year data project; it's the flagship *later* feature, not the wedge.
5. **No autonomous portfolio rebalancing or agentic actions.** FIOS proposes; it never disposes.
6. **No short-term prediction or trading signals.** Explicitly excluded by design philosophy; also attracts the wrong users.

## 4. Users & User Stories

**Persona A — "First-decade earner" (primary):** 24–35, salaried, 3–15 LPA, investing via apps but with no framework; carries some debt; under-insured.

- As a first-decade earner, I want to know whether my next ₹20K should go to my credit card, my emergency fund, or a SIP, so that I stop guessing which one matters most.
- As a first-decade earner, I want the system to tell me *why* it ranked debt repayment above investing (with the actual numbers), so that I trust it enough to act.
- As a first-decade earner, I want my plan to update when my salary, expenses, or goals change, so that advice never goes stale.

**Persona B — "Mass-affluent optimizer" (secondary):** 30–45, 15–50 LPA, has investments across equity/gold/FDs, wants CFO-level reasoning without a human advisor's fees.

- As an optimizer, I want to see my whole capital picture (investments, debt capacity, insurance gaps) scored against my goals, so that I can find my biggest misallocation.
- As an optimizer, I want asset-class-level guidance ("increase defensive allocation because real yields fell") with the macro evidence attached, so that I can execute it myself in my own brokerage.
- As an optimizer, I want to see what would invalidate a recommendation, so that I know when to revisit it.

**Edge/error stories:**

- As a user with incomplete profile data, I want FIOS to state which recommendations are low-confidence *because of what it doesn't know about me*, and ask for exactly that, so that I'm never given false precision.
- As a user in financial distress (income shock, unpayable debt), I want the system to switch out of investment framing into stabilization guidance, so that it never recommends investing money I need to survive.
- As a user asking "should I buy Reliance stock?", I want a graceful refusal that reframes to asset-class reasoning, so that the product's boundary is a feature, not a dead end.

## 5. System Architecture (buildability view)

```
┌─────────────────────────────────────────────────┐
│  Output & Explanation Layer                     │
│  NBCA card: action → why → evidence →           │
│  confidence → invalidators → opportunity cost   │
├─────────────────────────────────────────────────┤
│  Engine 1: Universal Decision Engine (UDE)      │
│  Deterministic allocation hierarchy + LLM       │
│  reasoning. Owns ranking. Country-agnostic.     │
├───────────────┬──────────────┬──────────────────┤
│ Equity Engine │ Gold Engine  │ Fixed-Income Eng.│  ← v1 engines
│ (asset-class  │ (macro       │ (rates, yield    │
│  level only)  │  drivers)    │  curve, credit)  │
├───────────────┴──────────────┴──────────────────┤
│  Country Layer (India): tax, instruments        │
│  (SGB, PPF, EPF, ELSS), regulation, inflation   │
├─────────────────────────────────────────────────┤
│  User Model: income, expenses, debts, assets,   │
│  insurance, goals, risk profile, life stage —   │
│  versioned, longitudinal                        │
└─────────────────────────────────────────────────┘
```

**Key buildability decisions:**

- **UDE is rules-first, LLM-second.** The allocation hierarchy (emergency fund → high-interest debt → insurance gaps → goal-matched investing) is deterministic and auditable; the LLM personalizes, explains, and handles the long tail. This makes outputs testable and prevents hallucinated math — all arithmetic runs in code, never in the model.
- **Specialist engines are structured knowledge + data feeds + prompt/RAG modules**, not separate ML systems. Each engine = knowledge graph (drivers, indicators, historical regimes) + a small set of live data series (e.g., for gold: real yields, USD index, central-bank purchases) + reasoning templates. This is buildable by a small team; "expert AI per instrument" as originally framed is not.
- **Every NBCA is a typed object**, not free text: `{action, amount_range, rationale_chain[], evidence[], confidence, invalidation_conditions[], alternatives[], opportunity_cost}`. The UI renders it; evals score it; the audit log stores it.
- **Explanation is the product surface.** "Why" chains are first-class data (claim → evidence → source), enabling the progressive-disclosure UI (summary → reasoning → raw evidence).

## 6. Requirements

### P0 — Must-Have (v1 cannot ship without)

| # | Requirement | Acceptance criteria (abridged) |
|---|---|---|
| P0-1 | **Guided financial profiling** capturing income, expenses, debts, assets, insurance, dependents, goals, risk tolerance, tax residency | Given a new user, when they complete onboarding, then a complete user-model object exists and completion takes ≤15 min; partial profiles are allowed and flagged |
| P0-2 | **Universal Decision Engine** producing a ranked NBCA list from the user model | Given any complete profile, when NBCAs generate, then every ranking is reproducible from the deterministic hierarchy + logged reasoning; identical profiles yield identical rankings |
| P0-3 | **Explanation layer** on every recommendation | Every NBCA displays: what/why/evidence, confidence (high-med-low with stated basis), ≥1 invalidation condition, ≥1 alternative, opportunity cost vs. the #2 action |
| P0-4 | **Three specialist engines** (equity, gold, fixed income) at asset-class level with India country layer | Given a question in-scope for an engine, then the answer cites current driver data ≤7 days old and never names a specific security |
| P0-5 | **Guardrails** | Given a request for a specific stock/property/token pick, then the system declines and reframes to asset-class reasoning; given distress signals (debt > capacity, income loss), then investment NBCAs are suppressed in favor of stabilization actions; all financial arithmetic computed in code, not by the LLM |
| P0-6 | **Profile update loop** | Given a changed input (salary, new debt, goal), when saved, then affected NBCAs re-rank and the change is diff-visible ("this moved because…") |
| P0-7 | **Compliance framing** | Every session surfaces the education/decision-support disclaimer; audit log retains every NBCA + reasoning chain shown to each user |

### P1 — Nice-to-Have (fast follows)

- **Account aggregation** (India AA framework / manual CSV import) to auto-populate and refresh the user model — the single biggest retention lever after v1.
- **Scenario simulator**: "what if I get a 20% raise / buy a car / markets drop 30%" → NBCA re-rank preview.
- **Insurance gap engine** (coverage-gap math is deterministic and high-impact; deferred only for scope).
- **Weekly "capital brief"**: push digest of what changed in the user's NBCA ranking and why.
- **Confidence calibration display**: track and show the system's historical calibration to the user.

### P2 — Future Considerations (design for, don't build)

- **Country-layer abstraction**: all India-specific logic (tax, instruments, inflation) lives behind a country interface from day one, so market #2 is configuration + content, not re-architecture.
- **Real estate engine** with hierarchical geography (the original World→Unit tree) — flagship differentiator, gated on a data-acquisition strategy.
- **Crypto, business-investment, and education-ROI engines** — same engine interface (knowledge graph + drivers + data feeds + reasoning templates).
- **Regulated advice tier**: pursue RIA registration (India) to unlock specific-instrument recommendations as a premium product.
- **Advisor/B2B2C mode**: human financial planners using FIOS as their reasoning engine — plausible earlier revenue than consumer premium.

## 7. Success Metrics

**Leading (evaluate at 30 days post-launch):**

- Profiling completion rate ≥ 60% of signups (measure: onboarding funnel).
- Time to first NBCA ≤ 15 min for 80% of completers.
- "Explanation understood" tap-through ≥ 60%; "why"-chain expansion ≥ 40% of sessions.
- Guardrail integrity: 0 specific-instrument recommendations in sampled-output audits (weekly 200-output human review).

**Lagging (evaluate at 90 days):**

- 30-day retention of profiled users ≥ 35% (stretch: 45%).
- Self-reported NBCA action rate ≥ 25% of MAU.
- Profile freshness: ≥ 50% of MAU updated ≥1 profile field in trailing 30 days.
- NPS ≥ 40 among users with ≥3 sessions.

**Quality bar (continuous):** eval suite of ≥200 synthetic user profiles with expert-annotated correct NBCA rankings; ≥90% top-1 agreement required before any engine/prompt change ships.

## 8. Risks & Constraints

- **Regulatory (highest):** India's SEBI IA regulations draw the line at personalized investment advice. v1's asset-class-plus-education framing is designed to stay on the right side, but **legal review of the exact output format is a launch blocker.** The same applies per-market for expansion (SEC/RIA in the US, FCA in the UK).
- **Trust/harm:** a wrong confident answer about someone's life savings is worse than no answer. Mitigations: deterministic math, confidence display, invalidation conditions, distress-mode guardrails, human eval loop.
- **Data cost:** macro/market series for three engines are cheap and available; the temptation to add engines ahead of data quality is the main scope-creep vector (see Non-Goal 4).
- **Cold start:** value depends on profile completeness; mitigated by partial-profile NBCAs with explicit "low confidence because you haven't told me X."

## 9. Open Questions

- **[Legal — blocking]** Does the v1 output format (asset-class guidance + amounts + personalized ranking) require SEBI IA registration, or does education/decision-support framing suffice? Exact wording constraints?
- **[Product — blocking]** Business model for v1: free with premium tier, paid-only, or B2B2C via advisors? Affects onboarding depth and metric targets.
- **[Engineering — non-blocking]** Build vs. buy for India market data feeds (rates, gold, indices, inflation)?
- **[Data/ML — non-blocking]** Source of expert annotations for the NBCA eval suite — in-house CFP consultant vs. panel?
- **[Design — non-blocking]** How much of the reasoning chain shows by default vs. behind progressive disclosure without overwhelming Persona A?

## 10. Timeline & Phasing

- **Phase 0 (weeks 1–6):** User model schema, deterministic allocation hierarchy, NBCA object spec, engine interface spec + eval harness (§11.4), eval suite v0, legal opinion on output format. Run Appendix A blueprints for gold and fixed income.
- **Phase 1 (weeks 7–16) — private beta:** Profiling flow, UDE + explanation layer, gold + fixed-income engines built to M3 via the §11.1 pipeline, guardrails, 100-user beta against the eval bar.
- **Phase 2 (weeks 17–26) — v1 launch:** Equity engine, profile-update loop, audit logging, public launch in India.
- **Phase 3 (post-launch):** P1 items in order of retention impact: account aggregation → weekly brief → scenario simulator → insurance engine.

Dependencies: legal opinion gates Phase 1 exit; data-feed contracts gate Phase 2.

---

## 11. Intelligence Engine Development Plan

Every specialist engine (gold, equity, fixed income now; real estate, crypto, business, education later) is built through the same repeatable pipeline, driven by the master prompt in Appendix A. An engine may only feed the Universal Decision Engine after passing its maturity gate — this enforces the core principle that asset understanding matures independently before it touches user-facing advice.

### 11.1 Per-Engine Pipeline (6–8 weeks per engine)

| Stage | Work | Output | Gate to next stage |
|---|---|---|---|
| **1. Research blueprint** (wk 1–2) | Run the Appendix A master prompt against the asset; domain-expert review of the result | Knowledge model, driver map, data-source inventory, reasoning methodology, risk/scenario framework, failure modes | Expert sign-off: "nothing material missing" |
| **2. Knowledge build** (wk 2–4) | Encode the knowledge model: driver graph, historical regimes, causal templates, country layer | Structured knowledge base + reasoning templates (RAG-ready) | Every driver has ≥1 data series and ≥1 causal chain |
| **3. Data integration** (wk 3–5) | Contract/ingest the blueprint's data feeds; freshness monitoring; confidence scoring per source | Live driver dashboard, ≤7-day data freshness | All P0 drivers live; stale-data alerts firing |
| **4. Evaluation** (wk 5–7) | Build the engine's eval set: historical episodes ("explain gold in Q1-2022"), current-state questions, falsifiability checks | ≥100 evaluated Q&A pairs, expert-annotated | ≥90% expert agreement; 0 specific-instrument outputs; every thesis carries invalidation conditions |
| **5. Integration** (wk 7–8) | Expose engine to UDE through the standard engine interface; shadow-mode against real user queries | Engine live behind UDE | 2-week shadow run with no eval-bar regressions |

### 11.2 Maturity Levels

- **M0 Blueprint:** research document exists (stage 1 complete).
- **M1 Static:** answers historical/structural questions from the knowledge base.
- **M2 Live:** synthesizes current data; detects driver changes; scenarios update.
- **M3 Self-critical:** produces counter-arguments, calibrated confidence, and tracked invalidation conditions; calibration is measured monthly against realized outcomes.

Only M3 engines serve production NBCA reasoning. M2 engines may serve educational content flagged as such.

### 11.3 Team & Cadence

Minimum viable team per engine wave: 1 domain expert (contract is fine), 1 knowledge/prompt engineer, 1 data engineer, shared eval infrastructure. Engines are built in waves of 2–3 in parallel (they share the pipeline and infra, not the domain work).

- **Wave 1 (Phase 1):** Gold + Fixed Income — smallest driver sets, cheapest data, fastest path to proving the pipeline.
- **Wave 2 (Phase 2):** Equity (asset-class level) — larger driver graph, same pipeline.
- **Wave 3 (post-launch):** Insurance, then Real Estate blueprint (data-acquisition strategy is the gate, not the pipeline).

### 11.4 Standing Infrastructure (built once, in Phase 0)

- **Engine interface spec:** every engine exposes the same API — `current_state()`, `drivers()`, `scenarios()`, `answer(question) → {claim, causal_chain, evidence[], confidence, invalidators[]}`.
- **Eval harness:** shared runner scoring accuracy, calibration, citation integrity, and guardrail compliance.
- **Regime-change monitor:** shared anomaly/structural-break detection over each engine's driver series.
- **Calibration ledger:** every dated, probabilistic engine claim is logged and scored when resolvable — the engine's public track record and the source of its confidence weights.

---

## Appendix A — Engine Research Master Prompt

*Run once per asset class at the start of stage 1. The output is the engine's founding research blueprint.*

> **Design a World-Class Financial Intelligence Engine**
>
> You are researching and designing the best possible AI Intelligence Engine for a single asset class (e.g., Gold, Equities, Real Estate, Crypto, Bonds, Commodities, Private Businesses).
>
> This is NOT an advisor, planner, or recommendation engine. Its sole purpose is to become the deepest intelligence system for understanding one asset — the equivalent of an autonomous research team dedicated to that domain.
>
> The engine must:
>
> 1. Understand the asset from first principles — what it is, how its market works, who participates, and why it has value.
> 2. Continuously synthesize historical data, real-time data, macro and micro signals, regulation, geopolitics, market psychology, and industry structure into one coherent picture.
> 3. Reason causally, not correlationally — and always past first-order effects into second- and third-order consequences, feedback loops, and cross-market spillovers.
> 4. Output multiple probability-weighted scenarios with explicit assumptions — never a single prediction.
> 5. Make every thesis falsifiable: state what evidence would invalidate it and which signals to monitor next.
> 6. Quantify uncertainty and confidence, and update both as new information arrives (Bayesian updating).
> 7. Detect regime changes, structural breaks, and anomalies in real time.
> 8. Explain *why*, not just *what* — every insight must carry its causal chain and cite its evidence.
> 9. Argue against itself: actively seek contradicting evidence and identify its own blind spots.
> 10. Produce decision-grade intelligence, not raw data.
>
> Your task: independently research and derive everything needed to build this engine. **Do not assume an architecture — derive it.** Determine what knowledge it must hold, what data sources and variables matter, what reasoning frameworks and models fit this asset, how it synthesizes and validates its conclusions, and how it improves over time.
>
> **Deliverable:** a complete research and engineering blueprint containing (a) the asset's knowledge model and driver map, (b) data source inventory with quality/confidence handling, (c) reasoning and forecasting methodology, (d) risk and scenario framework, (e) self-validation and continuous-learning design, and (f) known failure modes.
>
> **Evaluation criteria:** the design succeeds if a domain expert reading its output learns something non-obvious, can trace every claim to evidence, and knows exactly what would change the engine's mind.
>
> This engine will later become one module in a larger Financial Intelligence Operating System, where a separate Decision Engine consumes its outputs — so asset understanding stays objective while user-specific advice stays personalized. Design it to stand alone first.

---

*Parking lot (good ideas, explicitly not now): time-as-capital modeling, family/household multi-user profiles, voice interface, community benchmarking ("people like you allocate…"), advisor marketplace.*
