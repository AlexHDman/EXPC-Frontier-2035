# PROJECT HORIZON 2035
## Iteration 01 — Research Methodology & Evaluation Criteria
**Version 1.1 · Authority: Research Director · Applies to: all research agents, all iterations**

---

## 0. Purpose and Scope

This document is the binding standard for every research agent working on PROJECT HORIZON 2035. It defines, once and centrally:

1. **The epistemic discipline** — how every claim is tagged and graded.
2. **The ontology** — what a *Territory*, *Opportunity*, and *Finalist* are.
3. **The funnel** — how 30 → 20 → 10 → 7 proceeds, with gates and rules.
4. **The evaluation criteria** — binary gates and weighted scoring.
5. **The four non-negotiable tests** every idea must pass.
6. **Evidence and source standards.**
7. **Bias controls & anti-history-bias rules** — including the outlier quota and the testable hypothesis H1.
8. **The rejection checklist** (anti-patterns / banned generic roles).
9. **Artifact schemas** — what every research agent must output.
10. **Confidence, versioning, and traceability.**

### 0.1 Frozen scope

As of v1.1, the following are **frozen** and may not be changed without an explicit decision by the Research Director, recorded as a new version:

- The epistemic discipline (§1).
- The Territory → Opportunity → Finalist ontology (§2).
- The six binary gates (§4).
- The D1–D7 criteria and their weights (§5.1).
- The four tests — Why now / Why you / Why not already done / What kills it (§6).
- The recalibrated definition of technical ambition (D4 in §5.2).

### 0.2 Sequential review gate (process constraint)

Stage work proceeds **sequentially**. The human founder and an external strategic reviewer inspect and challenge each stage before the next begins. No autonomous parallel fan-out without explicit instruction. This is a process constraint, not a criterion change, and it overrides any workflow suggestion that would skip review.

This document **does not select anything**. Selection happens in later iterations. This document makes selection *possible to do rigorously*.

---

## 1. Epistemic Discipline: FACT / INFERENCE / SPECULATION

Every claim in every artifact must be tagged with exactly one of three labels. These labels are **not** a measure of importance — only of epistemic status.

### 1.1 Definitions

| Tag | Definition | Required support |
|---|---|---|
| **FACT** | A claim verifiable *now* from a source that can be pointed to, with a date. | Source + date. "As of 2025-XX, <source> reports <X>." |
| **INFERENCE** | A conclusion derived from ≥2 facts plus explicitly stated premises. | State the premises. State confidence: strong / moderate / weak. |
| **SPECULATION** | A proposition not yet established by fact or tight inference. | State confidence (low / medium / high) **and** a falsification condition ("this is wrong if…"). |

### 1.2 Rules (non-negotiable)

1. **No untagged claims.** A paragraph without tags is not research; it is decoration.
2. **A proposal may contain speculation**, but must have at least one load-bearing **FACT**-grounded premise. A house of pure speculation is rejected on sight.
3. **Tags never upgrade silently.** A claim tagged SPECULATION in one document may not appear as INFERENCE in the next without new evidence. Re-derive or re-cite.
4. **FACT is not "true forever."** FACT means "verifiable at a stated point in time." The AI landscape moves fast (inference cost, open-model capability, agentic reliability). Stale facts must be re-verified before reuse.
5. **Label the mechanism, not just the outcome.** "This will be globally useful" is SPECULATION. "Open-weight models now run locally on consumer hardware (FACT), therefore a privacy-preserving X becomes deployable without cloud dependency (INFERENCE)" is research.

---

## 2. Ontology: Three Levels

| Level | Symbol | Definition |
|---|---|---|
| **Territory** | T | A broad emerging technological space, defined by a *capability frontier* and the 2–4 *enabling technologies* that opened it. Not a product. Not a job. |
| **Opportunity** | O | A concrete, buildable direction inside a Territory: a **named beneficiary**, a **named pain or unmet need**, a **named mechanism** by which the builder's capabilities address it, and a defensible **why-now**. |
| **Finalist** | F | An Opportunity that survived deep scrutiny (kill-test, red team, downside, defensibility) and has a **designed falsifiable experiment** and a **named riskiest assumption**. |

**Funnel mapping:** 30 Territories (T) → 20 Opportunities (O) → 10 high-potential Opportunities → 7 Finalists (F) → experiments → final selection.

A Territory contains many Opportunities. An Opportunity without a Territory is unanchored; a Territory without a derivable Opportunity is a hobby.

---

## 3. The Funnel: Stages and Gates

### Stage A — 30 Territories (breadth, low bar)
- **Goal:** divergence. Map the landscape of emerging capability. Cross-fertilize; include adjacent domains; be deliberately generous.
- **Inclusion bar:** plausible + non-trivial + not obviously forbidden (G4 below).
- **Reject only:** forbidden infrastructure, or pure generic role (G5).
- **Mandatory outlier quota:** at least **20–25%** of the 30 Territories must be OUTLIER — from areas that do **not** obviously match the founder's PC/Windows/IT/infrastructure background. See §8.1.
- **Domain-expertise neutrality:** do **not** reject an unfamiliar Territory merely because the founder lacks current domain expertise. At Territory stage we map the future, not what he can build tomorrow. Record expertise risk as an open question, not a rejection. See §8.2.
- **Output:** one **Territory Card (T-card)** each — see §10.1.
- **Do not score yet.** Divergence is corrupted by premature convergence.

### Stage B — 20 Opportunities (convergence filter)
- **Goal:** convert Territories into buildable directions.
- **Gate:** every Opportunity must pass **all six binary gate criteria** (§4).
- **Each Opportunity must name:** beneficiary + pain + mechanism + why-now. If you cannot name all four, it is not an Opportunity yet.
- **Output:** one **Opportunity Brief (O-brief)** each — see §10.2.

### Stage C — 10 High-Potential Opportunities (weighted scoring)
- **Goal:** rank by weighted criteria (§5), keep top 10.
- **Also flag:** near-misses and ties for red-teaming — the second-best idea is often the red team for the best.
- **Each gets a first-pass kill-test** (§6, T4).

### Stage D — 7 Finalists (deep scrutiny)
- **Goal:** destroy weak ideas; keep only those that survive hostility.
- **Required per candidate:** steelman → red team → pre-mortem → defensibility analysis → experiment design.
- **Promotion is earned by surviving attack, not by enthusiasm.**

### Stage E — Experiments & Final Selection (later iterations)
- **Goal:** evidence-driven selection, not preference-driven.
- **Standard:** each Finalist gets a falsifiable experiment (defined in §6.4). Selection is based on experimental evidence against the *riskiest assumption*, not on demos of the easy parts.

---

## 4. Gate Criteria (binary, pass/fail)

Applied at **30→20**, and **re-checked at every later stage** (an idea that fails a gate at Stage C is dropped regardless of score).

| ID | Gate | Passes only if |
|---|---|---|
| **G1** | **Founder-fit** | The territory genuinely rewards this founder's leverage: 30+ years of systems integration, diagnostics, servers, networks, remote administration, troubleshooting complex systems, **plus** recent applied-AI (local models, RAG, agents, voice, multimodal, automation). It must **not** be gated on deep ML-research credentials the founder does not hold. |
| **G2** | **Small-team buildability** | A credible prototype is reachable by **1–3 people in ~3–12 months**, not 5 years and not 50 people. |
| **G3** | **Modest prototype budget** | Prototype cost is measured in **thousands to low tens-of-thousands of dollars**, not millions. |
| **G4** | **No forbidden infrastructure** | Does **not** require manufacturing chips, training frontier foundation models, or billion-dollar data-center/capital moats. |
| **G5** | **Not a rejected generic role** | Fails the rejection checklist (§9). |
| **G6** | **Start-small → scale-international** | Can begin in one narrow niche/region/use-case and expand **without re-architecting**. A path to international scale exists and is nameable. |

A single failed gate = rejection. Gates are not weighted; they are absolute. This is how we keep the funnel honest.

**Note on timing:** G1 (founder-fit) is applied at the **Opportunity stage (30→20)**, not at Territory generation (Stage A). This ordering is deliberate and frozen — it is what permits genuine outliers to enter the map in the first place (§8.2).

---

## 5. Scoring Criteria (weighted, 1–5 rubric)

Applied at **20→10** and **10→7**. Scores are recorded with a short justification referencing evidence and tags.

### 5.1 Weight table

| ID | Criterion | Weight |
|---|---|---|
| **D1** | Convergence & timing (why-now) | 20% |
| **D2** | Founder leverage & buildability | 20% |
| **D3** | Global usefulness & importance | 20% |
| **D4** | Technical ambition & intellectual depth | 10% |
| **D5** | Defensibility & 10-year durability | 10% |
| **D6** | Scaling path (small → international) | 10% |
| **D7** | Risk-adjusted viability (downside & kill factors) | 10% |

Weights are **frozen** as of v1.1 (§0.1). Any change requires an explicit Research Director decision recorded as a new version with rationale.

### 5.2 Definitions and scoring anchors

**D1 — Convergence & timing (why-now).** Score high when the opportunity is only possible *now* because several emerging technologies matured simultaneously.
- 1 = possible a decade ago; nothing new enables it.
- 3 = one enabling shift, but other pieces were already there.
- 5 = ≥2 independent shifts (capability, cost, openness, hardware, regulation, data availability) converged such that **removing any one collapses the opportunity**.
- **Convergence test (required):** "Name ≥2 emerging technologies whose simultaneous availability creates a new capability, and show that removing any one breaks it." This is the brief's central requirement made mechanical.

**D2 — Founder leverage & buildability.** Score high when the territory rewards the *integrator-generalist* profile rather than requiring a specialist.
- 1 = requires frontier ML research or a domain PhD.
- 3 = usable by a strong generalist but with real specialist friction.
- 5 = the core challenge is exactly this founder's profile: **the last-mile integration, reliability, and operationalization of AI into a domain that demands systems-grade trust.** A systems problem nobody has made reliable can be *more* ambitious than a novel algorithm.

**D3 — Global usefulness & importance.** Score high for **non-incremental magnitude** with a named mechanism.
- 1 = nice-to-have; incremental; value captured mostly by someone else.
- 3 = real but bounded pain for a real group.
- 5 = order-of-magnitude improvement or capability-opening for a broad, durable beneficiary population, with a **named mechanism of benefit** (not "helping humanity" in the abstract).
- **Importance = Magnitude × Breadth × Durability × Counterfactual.** *Counterfactual:* would this be missed if this person did not build it? If yes → higher importance.

**D4 — Technical ambition & intellectual depth.** Calibrated to this founder — **not** algorithmic novelty.
- 1 = thin wrapper; shallow.
- 3 = real integration/engineering challenge.
- 5 = a hard, unsolved **systems/reliability/verification/orchestration** problem at the frontier of what current AI can be *made* to do. Ambition is measured as **distance from current capability to the target**, not as paper-novelty.

**D5 — Defensibility & 10-year durability.** Score high for moats that do **not** require a capital war-chest.
- 1 = value is fully captured by the foundation-model provider or a hyperscaler.
- 3 = some proprietary asset, but replicable.
- 5 = a compounding moat available to a small builder: deep domain data, reliability/trust record, integration depth, proprietary feedback loops, regulatory/clinical relationships, niche network effects, operational knowledge that compounds. **Name the moat; "first mover" is not a moat.**

**D6 — Scaling path.** Score high for a clean wedge → adjacent-expansion path.
- 1 = must boil the ocean on day one.
- 3 = plausible but forced expansion.
- 5 = a narrow high-value wedge whose expansion is **natural and adjacent** (more geographies, more modalities, more domains) without architectural change.

**D7 — Risk-adjusted viability.** Score high when the downside is bounded and the kill-factors are known and mitigable.
- 1 = a single regulatory, technical, or platform-dependency event kills it outright, and you can't see it coming.
- 3 = known risks, partial mitigation.
- 5 = bounded downside; kill-factors identified, monitored, and mitigable; no single point of failure.
- **This dimension can be overridden by the kill-test in §6** regardless of score.

---

## 6. The Four Non-Negotiable Tests

Every **Opportunity** (and, more rigorously, every **Finalist**) must answer all four. An unanswered question = incomplete work, not a passing grade.

**T1 — Why now.** Which specific capability, cost, openness, hardware, data, or regulatory shift makes this possible in **2026–2035** but *not* in 2020? Name the enabling shifts. Vague "AI is getting better" fails.

**T2 — Why you (this founder / this small team).** What specific leverage does this exact profile hold that a random, well-funded startup lacks? If a generic team with $50M could trivially do it, the answer is insufficient.

**T3 — Why not already done.** What is the *real* barrier — technical, reliability, regulatory, trust, distribution, incentive misalignment — that has kept others out? **"Nobody thought of it" is never an acceptable answer.** If there is no barrier, either it's already done or it's not worth doing.

**T4 — What kills it.** The concrete condition under which this dies (e.g., a specific model provider changes terms; a specific regulation passes; a reliability threshold proves unreachable; a specific incumbent ships it). **If you cannot name a kill condition, you have not thought hard enough.** This answer becomes the basis for the experiment.

### 6.4 Experiment standard (Finalists, Stage E)
Each Finalist's experiment must:
1. Target the **riskiest assumption**, not the easiest demo.
2. Be **falsifiable**: define in advance the evidence that would cause abandonment.
3. Be **cheap and fast**: weeks, not quarters; within the G3 budget.
4. Produce **FOR/AGAINST evidence**, not a marketing video.

---

## 7. Evidence and Source Standards

1. **Prefer primary/technical sources:** papers, reproduced benchmarks, vendor documentation, price sheets, regulatory texts, real deployments, hardware spec sheets.
2. **Distinguish three signal classes:**
   - *Measured* (benchmark reproduced, deployed and observed).
   - *Claimed* (vendor roadmap, press release).
   - *Marketing* (aspirational).
3. **Timestamp everything.** Inference-cost, open-model, and agentic-reliability claims decay fastest; re-verify before reuse.
4. **Flag replication status:** single demo vs. independently reproduced vs. production-proven at scale.
5. **For "global usefulness," require a named beneficiary population and a named mechanism.** Abstract do-goodery is SPECULATION and must be labeled as such.
6. **Acknowledge the null case.** Every recommendation must cite at least one piece of evidence *against* itself.

---

## 8. Bias Controls & Anti-History-Bias Rules

### 8.1 Outlier quota (mandatory)
- At least **20–25%** of generated Territories must be **OUTLIER** — drawn from areas that do **not** obviously match the founder's PC/Windows/IT/infrastructure background.
- Indicative outlier domains (guidance, not an exhaustive list): AI for scientific discovery, biology, longevity, cognition, human-AI symbiosis, robotics, physical AI, energy, space, novel human-computer interaction, collective intelligence, knowledge preservation.
- Every T-card carries a bias tag: **CORE-ADJACENT** or **OUTLIER**.
- Before Stage A is declared complete, the 30-territory set is **checked against the quota**. If short, **more OUTLIER territories are generated** — never demote CORE-ADJACENT to fill the gap, and never skip the check.

### 8.2 Founder-history bias prohibition
- **Never reject or downrank an unfamiliar Territory merely because the founder currently lacks domain expertise.** At Territory stage we map the future, not what he can build tomorrow.
- G1 (founder-fit) is applied only at the **Opportunity stage**, by design (§4).
- The correct treatment of domain-expertise risk is a **recorded open question on the T-card**, not a rejection.

### 8.3 Testable hypothesis H1 (not a conclusion)
- **H1:** "The highest-leverage territory class may be the last-mile operationalization of now-accessible AI into domains demanding systems-grade trust."
- **Status:** SPECULATION (medium confidence). Preserved as a *hypothesis to be tested*, never treated as a conclusion or a filter.
- **Do not optimize the territory search around H1.** The search must be capable of **disproving** H1. The outlier quota (§8.1) is the primary mechanism keeping the search honest against H1.
- **Falsification condition:** H1 is wrong if ≥1 OUTLIER or non-integration territory scores comparably or higher on D1–D7 in later stages without leaning on the founder's integration background.

### 8.4 Steelman before red team; pre-mortem
- State the strongest version of every idea before attacking it.
- Assume the project failed in 2030; write the obituary; find that cause now.

---

## 9. Rejection Checklist (Anti-Patterns)

Reject automatically if the idea **is** or **reduces to**:

1. Prompt engineer, chatbot developer, generic web developer, ordinary SaaS, generic business automation, IT support, freelance AI services — the banned list from the brief.
2. A **thin wrapper** over a foundation model with no durable moat.
3. **"Sounds futuristic"** without a named beneficiary, pain, and mechanism.
4. An idea whose **entire value is captured by the foundation-model provider** (the wrapper dies when the model improves).
5. **Demo-grade only** — cannot reach the production reliability the target domain demands.
6. **Interest without substance** — the founder *likes* the topic but the opportunity fails G/D gates on its own. (See §12.)

---

## 10. Artifact Schemas (what every research agent outputs)

All artifacts are plain UTF-8 Markdown, stored under this project's workspace, following the naming convention in §13. Every field is filled; "n/a" is written only with a one-line reason.

### 10.1 Territory Card (T-card)
```
# T-XXX — <Territory name>
Bias tag:            [CORE-ADJACENT | OUTLIER]
Capability frontier:
Enabling technologies (2–4):
Why this is a frontier now (T1):
Convergence claim (D1 test):
Candidate beneficiaries/pains (preliminary):
Domain-expertise risk (open question, if any):
Reference signals (FACT, sourced, dated):
Status tags: [FACT/INFERENCE/SPECULATION with sources/confidence/falsification]
Open questions:
```

### 10.2 Opportunity Brief (O-brief)
```
# O-XXX — <Opportunity name> (from T-XXX)
Beneficiary:          Pain/need:
Mechanism (how it helps):
Why now (T1):         Why you (T2):
Why not done (T3):    What kills it (T4):
Gate results (G1–G6): [PASS/FAIL + one line each]
Scores (D1–D7):       [score + justification]
Evidence (tagged):
Confidence summary:   Riskiest assumption:
```

### 10.3 Finalist Dossier (F-dossier)
```
# F-XXX — <Finalist name> (from O-XXX)
Steelman (strongest version):
Red team (strongest attack + response):
Pre-mortem (assume 2030 failure → cause):
Defensibility & moat (D5):
Kill condition & monitoring plan (T4):
Designed experiment (falsifiable, cheap, fast):
Score ledger (all D1–D7, with tags):
Confidence summary:   Abandonment conditions:
```

---

## 11. Confidence and Uncertainty

Every artifact ends with:
- A **confidence summary** (high / medium / low) for the overall recommendation.
- The **single riskiest assumption** stated in one sentence.
- The **abandonment condition** — what evidence would cause us to drop it.

No artifact is complete without these three lines.

---

## 12. Founder Interest vs. Viability (explicit separation)

The founder's interests — AI, science, medicine, longevity, space, human origins, history, cognition, fundamental questions — are **motivation-sustaining lenses** and **domain-scanning inputs**, not scoring criteria.

- Interest matters for **10-year persistence**: a territory the founder finds intellectually dead will be abandoned. That is real.
- But interest **never** overrides a failed gate or a failed kill-test. An idea can be fascinating *and* fail G1–G6; then it is a fascinating hobby, not a Project Horizon candidate.
- Where interest genuinely overlaps a passing opportunity, note it as a **persistence bonus** in the O-brief — but do not let it inflate D-scores.

---

## 13. Versioning, Traceability, and Workflow

1. **Versioning:** this document is `v1.1`. Any change to criteria, weights, gates, or frozen scope increments the version and records a one-line rationale. Agents always cite the version they used.
2. **Traceability:** every claim cites criteria by ID (`D3`, `G1`, `T4`). Reviewers can trace any decision back to the gate/score/test that produced it.
3. **Naming convention:** artifacts are `NN_type_shortname.md` (e.g., `01_methodology.md`, `02_territories.md`). The index (`README.md`) lists the current funnel state.
4. **Single source of truth:** this document governs. If an agent's instructions conflict with it, this document wins; flag the conflict to the Research Director.
5. **Divergence then convergence, always in that order.** Never converge before Stage A is complete. Never select before the funnel has actually been run.
6. **Sequential review:** each stage is inspected and challenged by the human founder and an external strategic reviewer before the next begins (§0.2). H1 (§8.3) is tested, not assumed, across all stages.

---

### Changelog
- **v1.0** — Initial methodology and criteria. Research Director, Iteration 01.
- **v1.1** — Frozen scope declared; added sequential-review gate (§0.2); added Bias Controls & Anti-History-Bias Rules (§8): mandatory 20–25% outlier quota, founder-history bias prohibition, and H1 preserved as a testable hypothesis whose search must be capable of disproving it.
