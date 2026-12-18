# PROJECT HORIZON 2035
## Stage A · R1 — Capability-Frontier Analyst
**Territory Cards (divergence only) · Bound to `00_METHODOLOGY.md` v1.1 · `01_STAGE_A_ARCHITECTURE.md` v1.1**

---

## 0. Role remit and reading notes

R1 maps **raw AI/ML capability frontiers**: what capability is newly available or plausibly arriving 2026–2035, and which *new capabilities* (not products) they unlock.

Binding rules observed here:

- **Divergence only.** No D1–D7 scores. No G1–G6 gates. No founder-fit filtering. No opportunity selection.
- **These are Territories, not products.** "Candidate beneficiaries/pains" below are *preliminary scanning signals*, not Opportunities. Opportunity derivation is Stage B's job.
- **Bias tags:** R1 is CORE-ADJACENT-leaning by design. All five cards here are tagged CORE-ADJACENT. This is expected and *not* a quota problem — the 20–25% OUTLIER quota is structurally served by roles R3–R8 (§3 of the architecture).
- **Epistemic tags:** every claim is tagged FACT / INFERENCE / SPECULATION. Important FACTs carry source + date. Where a source was fetched in-session it is linked; canonical model releases are cited by name + date.
- **Capability transition** on every card: *2023–2024 → 2026 → 2030–2035.*

---

## T-101 — On-Device & Private Frontier Intelligence

- **Bias tag:** CORE-ADJACENT

**Capability frontier:** frontier-grade reasoning and multimodal understanding that runs *locally* on consumer/workstation hardware (NPUs, GPUs) with no cloud round-trip — enabling private, offline, low-latency, sovereign AI.

**Enabling technologies (4):**
1. Open-weight frontier-class models (DeepSeek-R1/V3, Qwen, Llama, Mistral).
2. Quantization & efficient-inference techniques (4/8-bit, speculative decoding, continuous batching).
3. Consumer NPU/edge silicon (Copilot+ PC NPUs, Apple Neural Engine, Qualcomm Hexagon, NVIDIA RTX/Jetson).
4. Local inference runtimes (llama.cpp, Ollama, MLX, ONNX Runtime, vLLM).

**Convergence claim (D1 test):** On-device frontier intelligence exists only because (a) open weights reached near-frontier capability, **and** (b) quantization/hardware made them runnable locally at usable latency, **and** (c) privacy/sovereignty/latency demand exists. Remove any one → the territory collapses. **[INFERENCE, strong]**

**Why this is a frontier now (T1):** In 2023–2024 local models were far behind the closed frontier and NPUs were weak/underused. By early 2026, open-weight reasoning models approach the closed frontier on many benchmarks, and *task-specific micro-models ship in production on-device* **[FACT]**: Microsoft's Mu (330M encoder-decoder SLM) runs entirely on the NPU at >100 tokens/s (200+ on a Surface Laptop 7) with sub-500 ms responses **[FACT — Microsoft Windows Blog, 2025-06-23]**.

**Capability transition:**
- **2023–2024 (not practically possible):** running a model close to frontier quality fully offline on a laptop/NPU as a *reliable component* of software; local models were chat novelties.
- **2026 (becoming possible):** production-grade task-specific on-device models (Mu); 7–70B open models on workstations/single GPUs; quantization cuts inference cost 60–70% and speculative decoding cuts latency 2–3× **[FACT — Introl, 2026-02-09]**; self-hosting a 7B model breaks even vs. API at ~50% GPU utilization.
- **2030–2035 (may become possible):** always-on, genuinely private personal AI with frontier-level local reasoning; per-generation hardware/quantization compounding (FP4-class ≈ 4×) makes this the *default*, not the exception. **[SPECULATION, medium; falsified if open-weight capability stalls relative to the closed frontier]**

**Candidate beneficiaries/pains (preliminary):** privacy/sovereignty-constrained actors (health, legal, defense, regulated sectors), offline/remote/air-gapped environments, low-latency interactive use. *Preliminary only.*

**Domain-expertise risk:** none for the founder — squarely within his local-AI + systems background.

**Reference signals (FACT, dated):**
- Microsoft "Introducing Mu language model…" — [Windows Experience Blog, 2025-06-23](https://blogs.windows.com/windowsexperience/2025/06/23/introducing-mu-language-model-and-how-it-enabled-the-agent-in-windows-settings/).
- DeepSeek-R1 (open-weight reasoning model) released Jan 2025 under MIT license.
- "Inference Unit Economics" (Dec 2025 update): GPT-4-class performance ~$0.40/M tokens vs. ~$20 in late 2022 — [Introl, 2026-02-09](https://introl.com/blog/inference-unit-economics-true-cost-per-million-tokens-guide).

**Status tags:**
- FACT: open-weight models run locally at production latency (Mu; DeepSeek-R1).
- INFERENCE (strong): privacy/sovereignty demand + collapsing cost make *private* frontier intelligence economically attractive.
- SPECULATION (medium): local frontier reasoning becomes default by 2030–2035.

**Open questions:** Does open-weight capability keep pace with the closed frontier through 2030? Do NPU programming models become genuinely cross-vendor? Does "private AI" stay a differentiator or get absorbed by OS vendors?

---

## T-102 — Long-Horizon Agentic Reasoning & Tool Orchestration

- **Bias tag:** CORE-ADJACENT

**Capability frontier:** agents that decompose multi-step goals, use tools/APIs/computers, and maintain coherence over hours-to-days tasks — with *reasoning depth* bought by inference-time compute.

**Enabling technologies (4):**
1. Reasoning models with test-time compute (o1/o3, DeepSeek-R1).
2. Tool-use / function-calling and execution environments.
3. Agent scaffolds and protocols (e.g., Anthropic MCP, Nov 2024).
4. Memory/retrieval and long-context windows.

**Convergence claim (D1 test):** Long-horizon agency needs (a) models that *reason* rather than only autocomplete, **and** (b) a standard way to connect tools/data, **and** (c) cheap enough tokens to spend on long reasoning chains. Remove any one → it collapses back into chat. **[INFERENCE, strong]**

**Why this is a frontier now (T1):** Reasoning models (o1 Sep 2024; o3 Dec 2024; open-weight DeepSeek-R1 Jan 2025) made "think longer" a real axis; computer-use agents shipped (Claude Computer Use Oct 2024; OpenAI Operator Jan 2025); MCP standardized tool/data access (Nov 2024). **But reliability remains the binding constraint** — the field is now benchmarking *operational reliability beyond task accuracy* (UI-CUBE, arXiv 2511.17131, Nov 2025), which is itself evidence the gap is unsolved **[INFERENCE, strong]**.

**Capability transition:**
- **2023–2024 (not practically possible):** agents that could reliably chain tools over long horizons; most "agents" were prompt-loop demos with low task success.
- **2026 (becoming possible):** tool-using agents for *bounded, well-scoped* tasks; orchestration of several model/tool calls is routine, but end-to-end success on realistic multi-step tasks remains below production thresholds in hard domains.
- **2030–2035 (may become possible):** multi-hour/multi-day autonomous workflows with verified outcomes; reliability becomes a *solved-enough* engineering discipline rather than an open research problem. **[SPECULATION, medium; falsified if realistic-task success rates plateau below production thresholds]**

**Candidate beneficiaries/pains (preliminary):** anyone doing multi-step digital work — ops, research, compliance, data work — whose workflow is currently blocked on human glue between tools. *Preliminary only.*

**Domain-expertise risk:** low — but note this territory *overlaps R2* (systems-trust); the frontier here is capability, R2 owns the reliability layer.

**Reference signals (FACT, dated):**
- OpenAI o1 announcement (Sep 2024); DeepSeek-R1 release (Jan 2025).
- Anthropic Model Context Protocol (Nov 2024).
- UI-CUBE: enterprise computer-use-agent benchmarking beyond task accuracy — [arXiv 2511.17131, Nov 2025](https://arxiv.org/abs/2511.17131).

**Status tags:**
- FACT: reasoning + computer-use agents exist and ship.
- INFERENCE (strong): reliability/verification is the unsolved frontier, not raw capability.
- SPECULATION (medium): verified long-horizon autonomy becomes production-grade by 2030–2035.

**Open questions:** Where exactly does the reliability ceiling sit — is it a model problem or a systems/verification problem? (Directly relevant to H1.)

---

## T-103 — Real-Time Multimodal Perception & Synthesis

- **Bias tag:** CORE-ADJACENT

**Capability frontier:** continuous, low-latency *perception and generation* across audio, vision, and speech — speech-to-speech dialogue, video understanding, and video/image synthesis at interactive speeds.

**Enabling technologies (4):**
1. Natively multimodal foundation models (GPT-4o-class, Gemini).
2. Streaming / real-time inference (Realtime-style APIs, speculative decoding).
3. Video diffusion / autoregressive generation (Sora, Veo, Runway).
4. Low-latency speech models (frozen-LLM speech-to-speech, e.g., Freeze-Omni 2025).

**Convergence claim (D1 test):** Real-time multimodal interaction needs (a) models that *natively* fuse modalities, **and** (b) inference fast enough for sub-second interaction, **and** (c) generation quality crossing the "usable" bar. Remove any one → no interactive frontier. **[INFERENCE, strong]**

**Why this is a frontier now (T1):** Native multimodal models shipped (GPT-4o, May 2024); real-time speech APIs shipped (OpenAI Realtime, Oct 2024); video generation reached consumer visibility (Sora announced Feb 2024, released Dec 2024). Latency is still the hard part: speculative decoding cuts latency 2–3× **[FACT — Introl, 2026-02-09]**, and low-latency speech-to-speech is an active research target (Freeze-Omni, ICML 2025) **[FACT]**.

**Capability transition:**
- **2023–2024 (not practically possible):** natural, low-latency speech-to-speech and usable video synthesis; multimodal was mostly captioning + disconnected pipelines.
- **2026 (becoming possible):** real-time voice assistants and near-real-time video synthesis; latency and coherence still degrade with complexity and length.
- **2030–2035 (may become possible):** seamless continuous multimodal copresence (always-on audio+video understanding), photoreal long-form video generation, real-time universal translation as an ambient utility. **[SPECULATION, medium; falsified if latency/quality hit a hard plateau]**

**Candidate beneficiaries/pains (preliminary):** accessibility (hearing/speech), real-time translation, remote collaboration, content production, human-machine interfaces. *Preliminary only.*

**Domain-expertise risk:** moderate — the founder's recent speech-to-text/voice work is directly relevant; some threads here are genuinely his home turf.

**Reference signals (FACT, dated):**
- OpenAI GPT-4o announcement (May 2024); OpenAI Realtime API (Oct 2024).
- Freeze-Omni low-latency speech-to-speech — [PMLR v267, 2025](https://proceedings.mlr.press/v267/wang25aw.html).
- "Inference Unit Economics" (speculative decoding 2–3× latency) — [Introl, 2026-02-09](https://introl.com/blog/inference-unit-economics-true-cost-per-million-tokens-guide).

**Status tags:**
- FACT: real-time speech and video-gen models exist and ship.
- INFERENCE (strong): latency + long-form coherence are the remaining frontier.
- SPECULATION (medium): ambient continuous multimodal becomes a default interface by 2030–2035.

**Open questions:** Does the latency/coherence gap close via hardware, algorithms, or both? Which modality (voice vs. video) crosses the "usable everywhere" threshold first?

---

## T-104 — Autonomous Software Engineering (Code-Capable Agents)

- **Bias tag:** CORE-ADJACENT

**Capability frontier:** agents that reliably plan, write, test, debug, and operate software across real codebases — from single-file edits toward multi-repo, verified change.

**Enabling technologies (4):**
1. Code-specialized / reasoning models (Claude, GPT-Codex lineage, o-series, open Qwen-Coder/DeepSeek-Coder).
2. Execution sandboxes and test/CI infrastructure.
3. Agent scaffolds over codebases (Devin-style, editor-native agents).
4. Benchmarking that is hard enough to measure (SWE-bench Verified).

**Convergence claim (D1 test):** Autonomous SWE needs (a) models strong enough at code, **and** (b) sandboxes that let them *execute and verify*, **and** (c) long-horizon reasoning cheap enough to run whole sessions. Remove any one → it's autocomplete, not engineering. **[INFERENCE, strong]**

**Why this is a frontier now (T1):** Coding-agent capability rose sharply from 2024 (SWE-bench Verified scores went from ~33% GPT-4o-class in mid-2024 to ~49% Claude 3.5 Sonnet in Oct 2024 and higher through 2025) **[FACT, approximate — reported]**. Early autonomous agents shipped (Devin, Mar 2024). By late 2025 the frontier models were explicitly "Codex/Opus"-class coding models **[FACT — reported]**.

**Capability transition:**
- **2023–2024 (not practically possible):** an agent that could take a real ticket and produce a *verified* patch across a large repo; early agents were impressive demos with low end-to-end reliability.
- **2026 (becoming possible):** reliable single-repo issue-to-PR on well-specified tasks; human review still required for correctness/security; multi-file architectural change remains hard.
- **2030–2035 (may become possible):** "software as a supervised industrial process" — agents as first-class engineers on multi-repo systems with verification gates; the scarce skill shifts from writing code to *specifying and verifying* it. **[SPECULATION, medium; falsified if verification of generated code plateaus below trust thresholds]**

**Candidate beneficiaries/pains (preliminary):** every software org's throughput/maintenance/legacy-modernization burden; individual builders multiplying capability. *Preliminary only.*

**Domain-expertise risk:** low — this is the founder's home turf (decades of systems + AI-assisted programming).

**Reference signals (FACT, dated):**
- Devin (Cognition) announced Mar 2024.
- SWE-bench Verified progression through 2024–2025 (reported).
- Late-2025 coding-model releases (GPT-5.1 Codex / Claude Opus 4.5) — reported.

**Status tags:**
- FACT: code-capable agents exist, ship, and measurably improve.
- INFERENCE (strong): the frontier is *verification and reliability across large codebases*, not token generation.
- SPECULATION (medium): verification-gated software production becomes normal by 2030–2035.

**Open questions:** Is the binding constraint model capability, context limits, or verification infrastructure? What is the actual end-to-end reliability on legacy, messy codebases (vs. clean benchmarks)?

---

## T-105 — Persistent Machine Memory & Knowledge Substrates

- **Bias tag:** CORE-ADJACENT

**Capability frontier:** durable, queryable, self-updating machine memory over long time scales and large corpora — turning unstructured information into a reliable, persistent substrate other systems can build on.

**Enabling technologies (4):**
1. Long-context models (1M+ token windows).
2. Retrieval / RAG and vector + graph indexes.
3. Embedding models and structured-knowledge extraction.
4. Agent memory frameworks (self-editing memory stores).

**Convergence claim (D1 test):** A real memory substrate needs (a) large effective context, **and** (b) retrieval that finds the *right* information at the *right* time, **and** (c) write/update mechanisms that keep it from decaying into noise. Remove any one → memory is just a bigger prompt. **[INFERENCE, strong]**

**Why this is a frontier now (T1):** Nominal context exploded (Gemini 1.5 Pro 1M tokens, Feb 2024), but *effective* context falls short of nominal — "lost in the middle" and effective-context-length research (STRING, ICLR 2025) show the gap **[FACT]**. RAG matured, but retrieval *quality and freshness* remain unsolved for production. Memory is now the acknowledged missing piece for durable agents **[INFERENCE, strong]**.

**Capability transition:**
- **2023–2024 (not practically possible):** a system with persistent, reliable memory over months and millions of documents; long context was expensive and retrieval brittle.
- **2026 (becoming possible):** hybrid long-context + retrieval systems that are "good enough" for bounded domains; cross-session memory for agents is emerging but fragile.
- **2030–2035 (may become possible):** trustworthy machine memory as infrastructure — self-maintaining, provenance-tracked, contradiction-aware knowledge substrates that organizations and individuals rely on. **[SPECULATION, medium; falsified if effective-context/retrieval reliability stalls]**

**Candidate beneficiaries/pains (preliminary):** organizations drowning in unstructured knowledge; individuals building durable personal archives; any agent that must not forget. *Preliminary only.*

**Domain-expertise risk:** low — the founder's RAG/local-AI work sits directly here.

**Reference signals (FACT, dated):**
- Gemini 1.5 Pro 1M-token context announced Feb 2024.
- "Investigating Why the Effective Context Length of LLMs Falls Short" (STRING, ICLR 2025) — [GitHub summary](https://github.com/psychofict/llm-effective-context-length).

**Status tags:**
- FACT: nominal long context exists; effective context underperforms it.
- INFERENCE (strong): reliable, persistent memory is the unsolved substrate layer.
- SPECULATION (medium): memory becomes trustworthy infrastructure by 2030–2035.

**Open questions:** Is memory fundamentally a retrieval problem, a context-engineering problem, or a write/maintenance problem? What does "trustworthy" memory require (provenance? contradiction handling? forgetting policies)?

---

## 1. R1 self-check (honesty note)

- All five cards are **CORE-ADJACENT** — expected for R1. No OUTLIER inflation attempted.
- **H1 is not privileged here.** None of these cards *assume* systems-trust operationalization is the highest-leverage class; they describe capability frontiers and explicitly flag that reliability/verification is an *open* question on T-102/T-104/T-105. That open question is exactly what R2 and R3–R8 exist to test against.
- **No scoring, no gates, no selection** performed.

---

*Awaiting external review. R2 is not executed.*
