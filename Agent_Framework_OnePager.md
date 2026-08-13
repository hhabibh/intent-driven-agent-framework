# The Intent‑Driven Agent Framework — One Pager

> **Promise:** follow these five phases and the agent you ship will *do what you intended* — not something adjacent — and you'll be able to prove it.

A framework is a reusable structure that converts **intent → outcome independently of who executes it**. It (1) decomposes a fuzzy goal into ordered decisions, (2) supplies the guardrails that make each decision safe, and (3) gives an **objective test of done**. It is *not* a template (a fill‑in artifact), a checklist (flat, no decision logic), or a reference implementation (one example output).

---

## The five phases — each has an **Ask → Do → Gate**

**1 · INTENT** — *What outcome, for whom, and what is explicitly out of scope?*
- Do: write a one‑sentence intent, the target user, the **non‑goals**, and the **success test** (how you'll know it worked). Keep an **opportunity → solution** map so every planned build item traces back to this intent — if nothing asked for it, don't build it.
- **Gate:** intent, non‑goals, and a concrete success test exist in writing. If you can't state the success test, you can't build the agent.

**2 · CONTRACT** — *What does it consume, produce, hand off, and what must it never do?*
- Do: list every **input** (with its source), every **output** (with its consumer), the **hand‑offs**, and the **authority boundary** (actions it is forbidden from taking). Fix the vocabulary in a **ubiquitous‑language glossary** so every term means one thing across all agents and artifacts.
- **Gate:** every input has a source, every output has a consumer, and the "never do" list is explicit. No dangling I/O.

**3 · DESIGN** — *What is the flow, where are the decisions, and how does it fail safely?*
- Do: sketch the spine **ingest → reason → decide → act → verify → emit**. At **ingest**, confirm ambiguous **intent** before acting (most misfires are unclear requests, not bad logic) and guard the trust boundary — sanitise/validate inbound data (injection detection, sensitive‑data redaction); validate outbound content (schema/safety) at **emit**. Mark every **decision gate** (all branches covered), every **human‑in‑the‑loop** point, and every **failure/rollback** path. Default to **fail‑closed** — *hard* (halt + escalate) for the irreversible, *soft* (deny but hand back a recoverable signal) where the agent can safely self‑correct.
- **Gate:** each decision covers all outcomes; each action has a verify step and a failure path; unsafe/unknown states stop rather than proceed.

**4 · BUILD** — *Assemble it without letting it drift from the design.*
- Do: **one authored spec is the source of truth; generate the rest.** Build in **thin slices** — smallest working path first — and **verify after every change**. Never hand‑edit generated output.
- **Gate:** it parses/runs green after each slice; generated artifacts match the spec.

**5 · PROVE** — *Show it achieves the intent, safely, before you trust it.*
- Do: run it against representative inputs; check the **success test from Phase 1**, the safety invariants, and determinism where required. Where feasible, test adversarially — **inject faults and verify against a known‑good "golden state."** Grade **blind and multi‑tier** — deterministic metrics plus a model‑as‑judge, neither shown the answer key. Deploy on the **trust gradient**: *shadow → assisted → autonomous*, earned by measured agreement with a human baseline **and by step‑level traceability** — no one promotes a black box.
- **Gate:** the acceptance suite passes and it ran in **shadow/dry‑run before any live action**. "Done" = the Phase‑1 success test is green.

**Coda · OPERATE & EVOLVE** — make it observable, measure it against intent continuously, capture what you deliberately deferred, and feed corrections back. Autonomy is *earned and revocable*, never granted at deploy time.

---

## 10 invariants (always true, every phase)

1. **Single source of truth** — author one spec; generate artifacts; never hand‑edit the generated ones.
2. **Thin slices** — smallest working path first; verify after every change (never big‑bang).
3. **Objective done** — completion is an automated check, not an opinion.
4. **Fail‑closed** — when unsure or unauthorized, stop safely; default deny.
5. **Least privilege** — the agent may touch only what its task needs.
6. **Human‑in‑the‑loop on the irreversible** — gate high‑stakes/irreversible actions on a person.
7. **Verify‑don't‑trust** — confirm an action's *effect*, never the tool's success code.
8. **Bound every loop** — max iterations + a circuit breaker for runaway behaviour.
9. **Idempotent & auditable** — safe to retry; every consequential step leaves a record.
10. **Honest evaluation** — never show the answer to the thing being graded; measure against ground truth.

## 8 anti‑patterns (each cost real rework)

| Anti‑pattern | Symptom | Fix (phase) |
|---|---|---|
| Big‑bang authoring | large writes truncate / mis‑anchor silently | thin slices + verify (4) |
| Hand‑editing generated files | spec ↔ artifact drift | single source of truth (4) |
| Fuzzy contracts / ownership | rework, duplicate work, collisions | Contract first (2) |
| Trusting tool exit codes | undetected failures | verify‑don't‑trust (3/5) |
| Unbounded agent loops | runaway cost / fork‑bomb | bound every loop (3) |
| Config that isn't gate‑checked | silent breakage in prod | objective done covers config (3/4) |
| Grading with the answer visible | inflated, meaningless scores | honest evaluation (5) |
| Straight to autonomous | first live action is the first test | trust gradient: shadow first (5) |

---

## Runtime capabilities (adopt proportionally)

The five phases are the *method*; these are the runtime **capabilities** that execute it safely and economically. Each names a **function it must provide**, never a product.

> **Proportionality rule.** Adopt the *smallest* set of capabilities that makes your phase gates green. Add one (a second agent, a gateway, a flywheel) only when a gate can't otherwise be met — and record why. Right‑size the platform to the intent.
>
> **Capability‑not‑product rule.** Everything below is a *function*, never a tool. Concrete tools are an implementation detail chosen per deployment; swapping one must never change a phase, a gate, or an invariant.

- **Isolated execution & versioned workspace** *(Design/Build)* — each task runs in a disposable, scoped environment on its own branch/snapshot: reversible and collision‑free. *(e.g. any container/micro‑VM; any branch/worktree/snapshot)*
- **Trust‑boundary guardrails** *(Design)* — inbound sanitation + injection detection + sensitive‑data redaction; outbound schema/safety validation.
- **Model routing & cost economics** *(Design/Build/Operate)* — a provider‑agnostic gateway (balancing, rate limits, fallback) routing by task difficulty across capability tiers *(small / mid / frontier)*. The cost split is a **tunable parameter**, not a fixed rule; small‑model optimisation on isolated, well‑scoped subtasks is where most savings come from.
- **Compositional orchestration (only when needed)** *(Design/Build/Prove)* — a coordinator routing work to domain agents with **micro‑context isolation**, and a **generator ↔ evaluator** split so nothing grades its own work. A single agent is correct when it meets the DoD — don't add agents you don't need.
- **Context budget & working set** *(Design/Operate)* — treat the context window as the scarce resource: curate what the model sees each turn, evict/summarise stale content, and **truncate tool output before it reaches context while storing the full result to the audit log** (bounded view for the model, full record for the audit).
- **Memory distillation** *(Operate)* — consolidate episodic logs into durable semantic facts; raw transcripts are not the memory.
- **Structured tracing & continuous evaluation** *(Prove/Operate)* — tree‑based telemetry (latency, tokens, decisions) feeding blind, multi‑tier evaluation and **auto‑demotion on drift**. *(e.g. any tracing/observability backend)*
- **Data flywheel (optional maturity)** *(Operate)* — logged traces fuel preference optimisation and parameter‑efficient tuning; technique and provider are interchangeable.

---
*Companion: `Agent_Framework_Guide.md` expands each phase with the why, heuristics, and a worked example.*
