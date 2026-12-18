# PROJECT HORIZON 2035
## Stage A · R2 — Systems-Trust & Reliability Analyst
**Territory Cards (divergence only) · Bound to `00_METHODOLOGY.md` v1.1 · `01_STAGE_A_ARCHITECTURE.md` v1.1**

---

## 0. Role remit and calibration

R2 investigates domains where the blocker is **not raw capability** but production-grade reliability, trust, verification, orchestration, provenance, private deployment, human oversight, and failure-mode engineering. R2 is **H1-facing** (see §0.2 and §8.3 of the methodology): its findings are evidence *for or against* H1, never an assumption of it.

Calibration applied per the external review:

- **Grounded in deployable 2026 reality.** Every card is assessed against what a solo/small team could actually touch now, not against theoretical importance.
- **Three temporal classes** — used on every card:

  - **(1) Already exists in deployed AI systems** — problems a builder faces *today*.
  - **(2) Practically important within 1–3 years** — becoming real as agents/regulation bite.
  - **(3) Longer-horizon research** — real but not deployable-leverage now.

- **Prefer (1) and (2).** Cards here lean hard into (1)/(2); (3) is marked and never the load-bearing part.
- **No scoring, no founder-fit filtering, no products.** These are Territories (capability frontiers), not products.

Binding rules observed: FACT / INFERENCE / SPECULATION tags; dated sources; D1 convergence test; capability-transition line; all five cards CORE-ADJACENT (R2 is CORE-ADJACENT by design).

---

## T-201 — Agentic System Observability & Runtime Governance

- **Bias tag:** CORE-ADJACENT · **Temporal:** (1) + (2)

**Capability frontier:** making non-deterministic, tool-using, multi-step agents *observable and governable at runtime* — traceability, policy enforcement, mid-flight human interrupts, and rollback.

**Enabling technologies (4):**
1. Agent frameworks with structured traces (LangChain/LangGraph, LlamaIndex, OpenAI Agents SDK).
2. Tracing/observability layers (LangSmith, Langfuse, Arize Phoenix) + OpenTelemetry GenAI semantic conventions.
3. Policy/runtime-guardrail engines.
4. Human-in-the-loop interrupt protocols.

**Convergence claim (D1 test):** Runtime governance of agents needs (a) agents that *act* via tools, **and** (b) structured traces of those actions, **and** (c) a policy/interrupt layer that can intervene mid-flight. Remove any one → it's just logging. **[INFERENCE, strong]**

**Why this is a frontier now (T1):** Computer-use and tool-using agents shipped in production (Claude Computer Use Oct 2024; OpenAI Operator Jan 2025), and enterprises running agentic fleets immediately hit the "I can't see why it did that" wall. The field is now benchmarking *operational reliability beyond task accuracy* (UI-CUBE, arXiv 2511.17131, Nov 2025) **[FACT]** — itself evidence the gap is unsolved.

**Temporal classification:**
- **(1) Already deployed:** basic tracing + eval tooling exists and is in real use; OpenTelemetry + LangSmith "dual observability" is already a documented production pattern **[FACT — ADR, 2025]**.
- **(2) 1–3 years:** runtime policy enforcement, mid-flight interrupts, cross-agent orchestration governance as multi-agent fleets go to production.
- **(3) Longer horizon:** self-governing agent fleets with formally verified behavior.

**Capability transition:** 2023–2024 (not possible): agents too flaky to need production-grade observability. 2026 (becoming possible): tracing is table-stakes; the unsolved part is *runtime control*, not logs. 2030–2035 (may become possible): governance as a default layer of every agent stack **[SPECULATION, medium]**.

**Candidate beneficiaries/pains (preliminary):** any org running agents on consequential workflows — the "black box in production" pain. *Preliminary only.*

**Domain-expertise risk:** low — squarely systems/ops.

**Reference signals (FACT, dated):**
- "Dual Observability: OpenTelemetry + LangSmith" — [ADR, 2025](https://raw.githubusercontent.com/vishnu2kmohan/mcp-server-langgraph/refs/heads/main/adr/adr-0003-dual-observability.md).
- UI-CUBE (operational-reliability benchmarking) — [arXiv 2511.17131, Nov 2025](https://arxiv.org/abs/2511.17131).

**Status tags:**
- FACT: tracing/eval tooling ships and is used.
- INFERENCE (strong): the binding frontier is *runtime control/governance*, not data collection.
- SPECULATION (medium): governance becomes a default agent layer by 2030–2035.

**Distinctness risk (flagged):** model providers and established observability vendors (Datadog, LangChain, Arize) are racing into this space; high risk of being absorbed as a *feature of a platform* rather than a standalone territory.

**Open questions:** Is there a durable wedge *outside* the incumbent observability stacks (e.g., cross-vendor, local-first, or domain-specific governance)?

---

## T-202 — Verification, Guardrails & Failure-Mode Engineering for AI Actions

- **Bias tag:** CORE-ADJACENT · **Temporal:** (1) + (2)

**Capability frontier:** verifying that an AI's *action* — code, SQL, tool call, config change — is correct and safe **before it takes effect**, and engineering against failure modes.

**Enabling technologies (4):**
1. Structured output / constrained decoding.
2. Guardrail libraries (NeMo Guardrails, Guardrails AI) and eval/red-teaming harnesses.
3. Execution sandboxes and dry-run/rollback infrastructure.
4. Policy-as-code for AI actions.

**Convergence claim (D1 test):** Action-verification needs (a) agents that produce *side effects* (not just text), **and** (b) structured/eval'able outputs, **and** (c) an environment that can dry-run and roll back. Remove any one → verification is advisory, not enforcement. **[INFERENCE, strong]**

**Why this is a frontier now (T1):** Agents crossed the line from *generating text* to *taking actions* (writing code, running commands). The stakes shift from "wrong sentence" to "wrong side effect." Compounding-failure math makes this structural, not incidental **[INFERENCE, strong]**: if a 10-step task needs each step to succeed independently, a 95%/step reliability yields ~60% end-to-end (0.95¹⁰ ≈ 0.60), and 20 steps yields ~36%. So per-step verification is the *only* lever that scales reliability. **[INFERENCE — arithmetic from an assumed per-step rate; the assumption itself is the thing to measure]**

**Temporal classification:**
- **(1) Already deployed:** guardrails + evals exist but mostly target *content safety* (toxicity, PII, jailbreaks), not *action correctness*.
- **(2) 1–3 years:** action-level verification — validating code/SQL/config changes, blast-radius control, dry-run + rollback for AI-driven operations.
- **(3) Longer horizon:** formal verification of agentic behavior.

**Capability transition:** 2023–2024 (not possible): agents rarely acted with consequences; verification was a research concern. 2026 (becoming possible): action-verification is the acute gap as agents touch infra/code/data. 2030–2035 (may become possible): verification gates as standard safety rails **[SPECULATION, medium]**.

**Candidate beneficiaries/pains (preliminary):** orgs letting AI write code, SQL, or config — the "confident and wrong" failure. *Preliminary only.*

**Domain-expertise risk:** low — this is the founder's diagnostic/repair intuition applied to AI.

**Reference signals (FACT, dated):**
- AI-agent failure modes in production — [Trantor, 2025](https://www.trantorinc.com/blog/ai-agent-failure-modes-what-goes-wrong-design-resilience).
- Compounding agent failure math — [LayerLens, 2025](https://layerlens.ai/blog/compounding-failure-math-agents).

**Status tags:**
- FACT: content-safety guardrails ship; action-verification is comparatively immature.
- INFERENCE (strong): per-step verification is the scaling lever for reliability.
- SPECULATION (medium): verification gates become standard by 2030–2035.

**Distinctness risk (flagged):** guardrails/eval tooling is already commoditizing inside model platforms; the *open, cross-model, action-level* verification wedge is more defensible but narrower.

**Open questions:** What is the actual per-step reliability of deployed agents on consequential tasks — and who can measure it independently?

---

## T-203 — Provenance, Audit & Accountability for AI Decisions and Content

- **Bias tag:** CORE-ADJACENT · **Temporal:** (1) + (2)

**Capability frontier:** verifiable traceability of *data → model → output*, for compliance, liability, and content authenticity — "why did the system decide this, and who is accountable?"

**Enabling technologies (4):**
1. Content-provenance standards (C2PA / Content Credentials).
2. Signed metadata and cryptographic attestation.
3. Audit-logging infrastructure for model/decision lifecycle.
4. Regulatory obligations (EU AI Act) creating mandatory logging/documentation.

**Convergence claim (D1 test):** Accountability needs (a) systems whose outputs matter legally/commercially, **and** (b) a technical provenance standard, **and** (c) regulation that makes provenance *mandatory* rather than voluntary. Remove any one → provenance is a nice-to-have. **[INFERENCE, strong]**

**Why this is a frontier now (T1):** The EU AI Act's main phase makes **most rules applicable on 2 August 2026**, including logging, human-oversight, technical-documentation, and machine-detectability of synthetic content obligations **[FACT — Review of AI Law, 2026-08-02]**. C2PA content credentials are already adopted across major camera makers and platforms **[FACT — C2PA Adoption Tracker]**. Compliance is transitioning from voluntary to enforceable *this year*.

**Temporal classification:**
- **(1) Already deployed:** C2PA content provenance is real and shipping (camera + platform adoption).
- **(2) 1–3 years:** decision-level audit and compliance tooling as the AI Act's main phase (Aug 2026) turns logging/documentation into a market; deepfake-reporting and synthetic-content machine-detectability duties.
- **(3) Longer horizon:** cryptographic proof across the *entire* decision chain, not just content.

**Capability transition:** 2023–2024 (not possible): provenance was voluntary and mostly a research/standards topic. 2026 (becoming possible): regulation makes provenance/audit a *compliance requirement*. 2030–2035 (may become possible): end-to-end verifiable accountability as default **[SPECULATION, medium]**.

**Candidate beneficiaries/pains (preliminary):** regulated deployers, media/publishers, platforms needing machine-detectable synthetic content. *Preliminary only.*

**Domain-expertise risk:** moderate — legal/compliance nuance is new to the founder, but the *technical* layer (signed metadata, audit logs, attestation) is systems work.

**Reference signals (FACT, dated):**
- "EU AI Act's Main Phase Begins: Most Rules Become Applicable on 2 August 2026" — [Review of AI Law, 2026-08-02](https://www.reviewofailaw.com/Tool/Evidenza/Single/view_html?id_evidenza=6208).
- [C2PA Adoption Tracker](https://c2pa.ai/adoption-tracker).

**Status tags:**
- FACT: provenance standard exists and is adopted; regulation becomes enforceable Aug 2026.
- INFERENCE (strong): regulation converts provenance/audit from voluntary to required.
- SPECULATION (medium): end-to-end decision-chain attestation becomes default by 2030–2035.

**Distinctness risk (flagged):** content provenance is being absorbed by platform/OS vendors (camera + big-tech); the *decision-audit* layer is less absorbed but also less standardized yet.

**Open questions:** Will decision-audit standardize (creating a big compliance wedge) or fragment by jurisdiction (creating many small wedges)?

---

## T-204 — Private, Sovereign & Air-Gapped AI Operations

- **Bias tag:** CORE-ADJACENT · **Temporal:** (1) + (2)

**Capability frontier:** running AI where data *cannot leave* — self-hosted, on-prem, air-gapped, sovereign — with the governance, isolation, and controls that regulated and security-critical environments demand.

**Enabling technologies (4):**
1. Open-weight models + local inference runtimes (Ollama, llama.cpp, vLLM).
2. Enterprise self-hosted RAG stacks with authz (LDAP/AD, RBAC, department isolation).
3. Sovereign-AI stacks and policy (EU "sovereign AI" initiative; openSUSE sovereign platform).
4. Quantization/hardware making self-hosting economical.

**Convergence claim (D1 test):** Private AI needs (a) open weights good enough to use, **and** (b) local runtimes + authz mature enough for enterprise, **and** (c) data-sovereignty demand (regulation/defense) that forbids cloud. Remove any one → "private AI" is a preference, not a necessity. **[INFERENCE, strong]**

**Why this is a frontier now (T1):** Fully-offline enterprise RAG stacks with LDAP/RBAC already exist as deployable products **[FACT — e.g., self-hosted LlamaIndex+Ollama enterprise RAG, 2025]**. Sovereign AI is an explicit EU policy object (openSUSE picked for a sovereign AI platform, Jul 2025) **[FACT]**. And self-hosting crossed economic viability: a 7B model breaks even vs. API at ~50% GPU utilization **[FACT — Introl, 2026-02-09]**.

**Temporal classification:**
- **(1) Already deployed:** air-gapped/self-hosted RAG and private LLM deployments are common in regulated/defense sectors today.
- **(2) 1–3 years:** governance/compliance layers *on top of* self-hosted AI (EU AI Act alignment, data-isolation guarantees, model governance) become the differentiator as sovereign-AI demand grows.
- **(3) Longer horizon:** a full sovereign AI ecosystem independent of US/CN clouds.

**Capability transition:** 2023–2024 (not possible): open models too weak + self-hosting too expensive for most. 2026 (becoming possible): open weights + cost collapse make private AI economically reachable; sovereignty demand is rising. 2030–2035 (may become possible): private/sovereign AI as a standard enterprise option, not an exception **[SPECULATION, medium]**.

**Candidate beneficiaries/pains (preliminary):** regulated industries, defense, government, data-sovereignty-constrained regions. *Preliminary only.*

**Domain-expertise risk:** lowest of all R2 cards — this is the founder's 30-year home turf (servers, networks, remote administration, Windows) fused with his recent local-AI work.

**Reference signals (FACT, dated):**
- "Sovereign AI Platform Picks openSUSE" — [openSUSE News, 2025-07-11](https://news.opensuse.org/2025/07/11/sovereign-ai-platform-picks-opensuse/).
- Enterprise self-hosted/air-gapped RAG with LDAP/RBAC — [reference stack, 2025](https://github.com/rogers0602/llamaindex_rag).
- Self-host breakeven economics — [Introl, 2026-02-09](https://introl.com/blog/inference-unit-economics-true-cost-per-million-tokens-guide).

**Status tags:**
- FACT: air-gapped/self-hosted AI deploys today; sovereign-AI is an active policy target.
- INFERENCE (strong): governance/compliance on private AI is the emerging differentiator.
- SPECULATION (medium): private/sovereign AI becomes a standard option by 2030–2035.

**Distinctness risk (flagged):** lower than T-201/T-202 — incumbents are less dominant *in the air-gapped/sovereign niche*, and the founder's systems background is a genuine moat here.

**Open questions:** Does the niche stay fragmented (many small sovereign stacks) or consolidate into a platform a small team could still build into?

---

## T-205 — Human Oversight & Control Planes for Autonomous Systems

- **Bias tag:** CORE-ADJACENT · **Temporal:** (1) + (2)

**Capability frontier:** the *interface and control layer* between humans and increasingly autonomous agents — delegation, approval, situation awareness, escalation, and meaningful oversight without approval-fatigue.

**Enabling technologies (4):**
1. Human-in-the-loop interrupt protocols in agent frameworks.
2. Agent-state summarization / situation-awareness displays.
3. Approval/escalation UX design.
4. Regulatory human-oversight duties (EU AI Act).

**Convergence claim (D1 test):** Oversight needs (a) agents autonomous enough to warrant supervision, **and** (b) a way to *summarize* agent state for a human, **and** (c) a control mechanism (approve/interrupt/escalate). Remove any one → oversight is either unnecessary or theater. **[INFERENCE, strong]**

**Why this is a frontier now (T1):** Autonomy is increasing (Operator, computer use), while regulation *mandates* human oversight for high-risk systems (EU AI Act main phase, Aug 2026) **[FACT]**. The tension between "more autonomy" and "mandatory oversight" creates an unsolved design space — today's approval-UX doesn't scale past a handful of agents.

**Temporal classification:**
- **(1) Already deployed:** basic approve/reject human-in-the-loop exists in agent frameworks (e.g., agentic-fleet HITL issues) **[FACT — 2025]**.
- **(2) 1–3 years:** oversight *at scale* — supervising many agents, escalation design, attention economics; becomes mandatory for high-risk systems under the AI Act.
- **(3) Longer horizon:** calibrated autonomy — humans supervising swarms with verified trust; trust-calibration is a research problem.

**Capability transition:** 2023–2024 (not possible): agents too weak to need serious oversight interfaces. 2026 (becoming possible): oversight UX is a real bottleneck as agent fleets scale and regulation lands. 2030–2035 (may become possible): oversight/control planes as a distinct discipline **[SPECULATION, medium]**.

**Candidate beneficiaries/pains (preliminary):** operators of agent fleets; any high-risk deployment that must keep a human meaningfully in the loop. *Preliminary only.*

**Domain-expertise risk:** low-to-moderate — systems/ops intuition applies, but the human-factors dimension is adjacent territory.

**Reference signals (FACT, dated):**
- Human-in-the-loop capability requests in agentic frameworks — [agentic-fleet issue, 2025](https://github.com/Qredence/agentic-fleet/issues/179).
- EU AI Act human-oversight obligations (main phase Aug 2026) — [Review of AI Law, 2026-08-02](https://www.reviewofailaw.com/Tool/Evidenza/Single/view_html?id_evidenza=6208).

**Status tags:**
- FACT: basic HITL exists; regulation mandates human oversight Aug 2026.
- INFERENCE (strong): oversight-at-scale is an unsolved design space.
- SPECULATION (medium): oversight/control planes become a discipline by 2030–2035.

**Distinctness risk (flagged):** high — this is being pulled both by agent frameworks (interrupt primitives) and by platform UI vendors; the *standalone* wedge is unclear.

**Open questions:** Is the durable wedge "oversight for *many* agents" (fleet control), or "oversight for *high-stakes* agents" (certification-grade human review)?

---

## 1. R2 H1-facing assessment (honest, H1 not protected)

**H1:** *"The highest-leverage territory class may be the last-mile operationalization of now-accessible AI into domains demanding systems-grade trust."*

R2's read, treating H1 strictly as a testable hypothesis:

- **Supporting H1 (the problem is real and large):** reliability/verification is *empirically* the binding constraint, not raw capability. Compounding-failure math makes per-step verification the scaling lever **[INFERENCE]**. The field is now benchmarking operational reliability (UI-CUBE) **[FACT]**. Regulation (EU AI Act, Aug 2026) turns trust/oversight/provenance from optional to mandatory **[FACT]**. On the *problem-existence* axis, H1 is strongly supported.

- **Undermining H1 (the *distinct territory* axis is weaker than H1 implies):** three of five cards (T-201 observability, T-202 guardrails, T-205 oversight) face **high absorption risk** — model providers, observability vendors, and OS/framework vendors are all racing into these layers, and several are becoming *features of platforms* rather than standalone territories. The "small entrant" window is contested and possibly closing.

- **Where the territory claim is strongest:** T-204 (private/sovereign/air-gapped) is the most distinct and the most founder-leveraged — incumbents are less dominant in the air-gapped/sovereign niche, and the founder's systems background is a real moat. T-203 (provenance/audit) has a regulatory tailwind but is partly absorbed at the content layer.

**Net (preliminary, at territory stage — not scoring, not selection):** R2 does **not** protect H1. The evidence says the trust/reliability *problem space* is genuine and large, but the *"distinct, non-absorbed, small-entrant-friendly territory"* version of H1 is **narrower than the hypothesis suggests** — concentrated in private/sovereign operations and, more tenuously, in decision-audit, while observability/guardrails/oversight face serious absorption. H1 survives in weakened, conditional form. This is a candidate for formal falsification testing in later stages.

---

## 2. R2 self-check

- All five cards CORE-ADJACENT (expected for R2). No OUTLIER inflation.
- No D-scores, no G-gates, no founder-fit filtering, no selection.
- Temporal classes (1)/(2)/(3) applied on every card; (3) never load-bearing.
- H1 assessed without protection, including the case against it.

---

*Awaiting external review. R3 is not executed.*
