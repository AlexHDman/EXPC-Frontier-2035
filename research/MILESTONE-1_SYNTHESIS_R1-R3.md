# PROJECT HORIZON 2035
## MILESTONE 1 — Synthesis of R1 + R2 + R3
**Checkpoint only: no new territories · no scoring · no founder-fit gates · Bound to `00_METHODOLOGY.md` v1.1**

---

## 1. What we have explored

**R1 — AI capability frontier.** Since 2023–24, open-weight models approached the closed frontier, reasoning models made "think longer" a real axis, and inference cost fell ~10×/year. In 2026 a small team can run near-frontier models locally, ship real-time multimodal, and use code/tool-capable agents. **Why it matters:** raw capability stopped being the bottleneck — the hard problems moved to reliability, integration, and domain fit.

**R2 — Trust, reliability, governance.** Since 2023–24, AI crossed from answering to acting, and regulation (EU AI Act) made oversight and provenance mandatory from August 2026. In 2026 observability and guardrails exist, but runtime control and action-verification are immature. **Why it matters:** the binding constraint is now *trust* — verification, audit, human control — not model quality.

**R3 — Life sciences & medicine.** Since 2023–24, open biological models (AlphaFold3 weights Nov 2024; Evo 2 Feb 2025), ambient scribes, and wearable/CGM data matured. In 2026 a small team can build on open biomedical data and models without a wet lab. **Why it matters:** software/data/analysis entry points opened in a domain of huge human value, with trust and regulation as the gate.

## 2. The 15 territories — human summary

- **T-101** — Running capable AI fully on your own device, no cloud. Became real as open models + NPUs matured; matters for privacy, offline, and low latency.
- **T-102** — Agents that plan and use tools over long tasks. Reasoning models made this possible; reliability is still the wall.
- **T-103** — Real-time voice and video understanding and generation. Works now; latency and long-form coherence are the remaining limits.
- **T-104** — AI that writes, tests, and fixes software. Improving fast; the hard part is verifying correctness on real, messy codebases.
- **T-105** — Durable machine memory that remembers and updates knowledge over time. Long context exists; *effective* memory is still unsolved.
- **T-201** — Seeing into and governing running agents (traces, policy, interrupts). Tools exist; runtime control is the gap; absorption risk is high.
- **T-202** — Verifying an AI's action is correct before it happens. Content guardrails exist; action-verification (code/SQL/config) is immature.
- **T-203** — Provenance and audit: "why did the AI decide this?" Regulation (Aug 2026) turns this from optional into mandatory.
- **T-204** — Running AI where data cannot leave: private, sovereign, air-gapped. Deployable today; the founder's systems background is a real moat.
- **T-205** — The human control layer over autonomous agents. Basic approve/reject exists; oversight-at-scale is unsolved and possibly absorbed by platforms.
- **T-301** — Ambient clinical documentation and workflow (notes, coding, prior-auth). Adopted at scale; gated by EMR access, HIPAA, and clinician trust.
- **T-302** — AI that reads the language of biology (proteins, DNA) for interpretation and design. Open models + data; wet-lab validation is the wall.
- **T-303** — AI over personal health data (wearables, glucose, aging) for prevention. Wellness-grade is buildable now; medical claims hit the FDA line.
- **T-304** — AI that synthesizes biomedical literature into trustworthy, cited answers. Open data; correctness and provenance are the frontier.
- **T-305** — Software for finding new uses for existing drugs. The software layer is cheap; the value and capital sit at wet-lab validation.

## 3. Recurring patterns (with evidence strength)

| Pattern | Appears in | Strength |
|---|---|---|
| Local / private AI | T-101, T-204, T-303 | **STRONG** |
| Persistent memory / continuity | T-105, T-303, T-304 | **MODERATE** (efficacy unproven) |
| Domain specialization | T-302, T-301, T-304 | **MODERATE** |
| Agentic action (answering → acting) | T-102, T-104, T-301 | **STRONG** |
| Verification & trust | T-201, T-202, T-203, T-205, T-304 | **STRONG** as problem; **WEAK** as standalone territory |
| Domain-shaped regulation | T-203, T-301, T-204 | **STRONG** |
| Longitudinal data | T-303, T-105 | **WEAK** |
| Human oversight | T-205, T-301 | **MODERATE** |

## 4. What has weakened or failed

- **H1 weakened (conditional):** trust/reliability is a real, large problem, but its *distinctness as a small-entrant territory* is in question — absorption risk is high. Not re-strengthened.
- **Likely to become platform features:** T-201 (observability), T-202 (guardrails), T-205 (oversight), T-103 (multimodal) — incumbents are racing in.
- **Major structural entry barriers:** T-301 (EMR/HIPAA/health-system sales), T-305 (wet-lab validation capital).
- **Important but unrealistic for a small entrant now:** T-305, T-301 at scale, T-102 (verified long-horizon agents).

## 5. What looks most interesting (no numeric ranking)

- **A. Practical / near-term:** T-101, T-204, T-104, T-303 (wellness), T-304.
- **B. Promising but requires learning:** T-302, T-304, T-203 (legal nuance), T-303 (physiology).
- **C. Important but too far / too capital-intensive:** T-305, T-301 at scale, T-102.
- **D. Uncertain — needs more research:** T-105, T-205, T-201/T-202 (absorption), T-103.

## 6. Emerging map (thematic clusters only — not final territories)

1. **Capability** — raw model power and its new applications (R1 core).
2. **Trust & verification** — reliability, audit, provenance, control (R2 core).
3. **Continuity / memory** — T-105, T-303, T-304.
4. **Domain specialization** — T-302, T-301, T-304.
5. **Private / local intelligence** — T-101, T-204, T-303.
6. **Human oversight & control** — T-205, T-301, and the "acting needs control" pattern.

## 7. What R4–R6 must test

- **R4 (Cognition / Human-AI symbiosis):** test the *continuity/memory* pattern from the human side — does memory augmentation help or cost cognition? Strengthen private/local (personal data); **falsify** "augmentation is free." Key question: *is persistent context a real human need, or a founder-bias artifact?*
- **R5 (Physical / Embodied AI):** test whether *agentic action* generalizes from digital to physical; test trust/verification in physical safety (new domain-shaped trust). Strengthen "acting needs control"; **falsify** small-entrant physical entry without manufacturing. Key question: *is there a software/simulation wedge into the physical world, or is it structurally capital-gated?*
- **R6 (Novel HCI / Interfaces):** test whether natural/multimodal interfaces are a durable territory or a platform feature. Strengthen human-oversight + private/local; **falsify** the "natural interface" founder interest. Key question: *does interface innovation create a durable small-entrant territory, or get absorbed by OS/platform vendors?*

## 8. Milestone 1 → Milestone 2 bridge

Milestone 2 (R4 + R5 + R6) must not be a separate research island. Each M2 module must explicitly **test, challenge, or extend** a Milestone-1 pattern and report whether it **strengthens, weakens, or leaves unresolved** that pattern — with evidence, not assertion.

Concretely: **R4** tests *continuity* and *domain-shaped trust*; **R5** tests *agentic action* and *trust-in-the-physical*; **R6** tests *oversight/control*, *private/local*, and *absorption risk*.

**A good Milestone-2 result** = each of the six clusters in §6 is independently supported, weakened, or unresolved, with the reasons recorded; the 30-territory map is complete; and we have made no selection. A poor result = new domains added without touching the M1 patterns, or patterns asserted without evidence.

---

## 9. Резюме для основателя (на русском)

**Где мы сейчас.** Прошли три из восьми исследовательских модулей этапа A (R1 — возможности ИИ, R2 — доверие и надёжность, R3 — биология и медицина). Собрано 15 территорий — кандидатов. Ничего пока не выбрано, ничего не отброшено окончательно. Это промежуточная контрольная точка, а не решение.

**Что мы уже нашли.** Главный сдвиг: способность моделей перестала быть узким местом. Модели стали открытыми, дешёвыми и запускаются локально; «думающие» модели появились; ИИ научился действовать (писать код, пользоваться инструментами), а не только отвечать. Поэтому самое трудное теперь — не «сделать умнее», а сделать *надёжно, проверяемо и в нужном месте*: надёжность, аудит, контроль человека, приватность. Параллельно в биологии и медицине открылся вход через софт и открытые данные — без своей лаборатории и без клинических испытаний.

**Какие 3–5 идей повторяются.**
1. **Локальный/приватный ИИ** — модели на своём устройстве, данные не уходят наружу (T-101, T-204, T-303).
2. **Непрерывность и память** — долгая память системы и человека (T-105, T-303, T-304). Повторяется, но пока не доказано, что это работает.
3. **Специализированный интеллект** — модели под конкретную область (биология, медицина), а не только универсальные (T-302, T-301, T-304).
4. **От ответов — к действиям.** ИИ начал действовать, значит, нужен контроль и проверка результата (T-102, T-104, T-301).
5. **Доверие формируется под конкретную область** — доверие в медицине устроено иначе, чем в управлении агентами (T-203, T-301, T-204).

**Что пока не подтвердилось.** Наша исходная гипотеза H1 — что самое выгодное поле для малой команды это «доведение ИИ до системного доверия» — ослабла. Проблема реальна и большая, но как *отдельная* территория она под вопросом: наблюдение за агентами, защитные фильтры и человеческий контроль рискуют стать обычными функциями больших платформ. Несколько территорий (наблюдаемость, фильтры, надзор) выглядят так, будто их скоро поглотят крупные компании.

**Зачем нужны R4–R6.** Чтобы проверить найденные закономерности с новых сторон. R4 (мышление и симбиоз человека с ИИ) проверит, реальна ли «долгая память» или это наше смещение; R5 (физический мир, роботы) проверит, выходит ли «ИИ действует» за пределы софта без завода; R6 (новые интерфейсы) проверит, отдельная ли это территория или просто функция операционных систем.

**Что будет хорошим результатом Milestone 2.** Каждая из шести главных тем будет либо подтверждена, либо ослаблена, либо останется неясной — с доказательствами, а не словами. Мы получим полную карту из ~30 территорий, всё ещё без преждевременного выбора. Плохой результат — если мы добавим новые области, но не проверим ни одну закономерность из первых трёх модулей.

---

*Awaiting external review. R4 remains paused; not executed.*
