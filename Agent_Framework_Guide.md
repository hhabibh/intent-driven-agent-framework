# The Intent‑Driven Agent Framework — Guide

A fuller companion to the one‑pager. Where the one‑pager is the *checklist you keep open*, this guide explains **why** each phase and invariant exists, gives **heuristics** for the judgment calls, and walks a neutral **worked example** end‑to‑end.

This framework was distilled from building and operating a large fleet of production agents — every principle below maps to a mistake that was made, caught, and fixed. It is deliberately **domain‑agnostic**: it works whether your agent approves refunds, books travel, triages tickets, writes code, or drafts reports.

---

## 0 · What a framework is, and what it must be useful for

A **framework** is a reusable, opinionated structure that converts **intent into outcome independently of who executes it**. It does three jobs:

1. **Decomposes** a fuzzy goal ("build an agent") into a bounded, ordered set of decisions and artifacts — so you always know the next step and when a stage is done.
2. **Supplies the guardrails** (invariants) that make each decision safe — the "always fail‑closed here," "verify after every step" rules that stop you re‑discovering known failure modes.
3. **Provides an objective completion test** — so "done" is a gate, not a vibe.

It is **not**:
- a **template** (a fill‑in artifact — the framework tells you how to *produce and validate* artifacts);
- a **checklist** (flat and decision‑free — a framework is layered and has heuristics for judgment);
- a **reference implementation** (one example output — a framework is the process that yields correct outputs);
- a **rigid recipe** (it should *surface* judgment points, not remove them).

**Useful for** (the acceptance criteria for the framework itself): intent→outcome fidelity, repeatability across people, an objective definition of done, error‑prevention by construction, reviewability/onboarding, and holding up at scale.

---

## The worked example (neutral)

Throughout, we build a **Refund Request Agent**: a customer emails asking for a refund; the agent decides whether to approve it within policy, executes approved refunds, and escalates edge cases to a human. Simple, universal, and it exercises every part of the framework (a decision, an irreversible action, a human gate, a verify step, an audit trail).

---

## 1 · INTENT — anchor the outcome before anything else

**Ask:** What outcome, for whom, and what is explicitly *out of scope*?

**Why:** Most rework traces back to a fuzzy or unstated intent, not to code. If you can't write the success test, you don't yet understand the agent — and you'll build something adjacent to what was wanted.

**Do:**
- One‑sentence **intent**: *"Resolve in‑policy refund requests without a human, and escalate everything else, within one business hour."*
- **Target user / consumer** of the outcome: the customer (gets a decision) and the finance team (gets clean records).
- **Non‑goals** (the fence): *does not* handle chargebacks, *does not* change prices, *does not* refund above £X without a human.
- **Success test**: a concrete, measurable statement — *"On a labelled set of past requests, the agent's decision matches the human's ≥ N% of the time, with **zero** wrongful auto‑refunds above policy."*
- **Traceability**: keep an **opportunity → solution** map so every capability you later build traces back to this intent — if no intent asked for it, don't build it.

**Heuristics:**
- Write the **non‑goals first if you're stuck** — they're often clearer than the goals and they bound scope.
- The success test must be **falsifiable**. "Handles refunds well" is not a test; "matches the human baseline ≥ 90% with zero over‑policy payouts" is.

**Gate:** intent + non‑goals + a falsifiable success test exist in writing.

---

## 2 · CONTRACT — define the edges and the authority boundary

**Ask:** What does the agent consume, produce, hand off, and what must it *never* do?

**Why:** Agents fail at their *seams*. Ambiguous ownership ("who actually writes the record?") and dangling I/O ("this output goes… somewhere") cause the most expensive, latest‑caught defects. Pin the contract before drawing the flow.

**Do:**
- **Inputs** with a source each: refund request (email intake), customer record (CRM), refund policy (policy store).
- **Outputs** with a consumer each: decision (→ customer notifier), refund instruction (→ payments system), escalation (→ human queue), audit record (→ ledger).
- **Hand‑offs**: to whom, with what payload, expecting what back (if anything).
- **Authority boundary** — the "never do" list, made structural: *may read CRM; may issue refunds ≤ £X; may **not** exceed £X, alter prices, or touch chargebacks.* Enforce with least‑privilege credentials, not just prose.
- **Ubiquitous‑language glossary** — fix the domain vocabulary so every term ("refund", "chargeback", "policy") means exactly one thing across every agent, spec, and artifact. An ambiguous word becomes an ambiguous contract.

**Heuristics:**
- **Every output needs a named consumer; every input needs a named source.** A dangling one is either a missing integration or a scope error — resolve it now.
- **Separate deciding from acting, and measuring from changing.** The thing that *decides* a refund should be distinct from the thing that *pays* it, and both distinct from the thing that *reports* on it. This separation makes each piece testable and auditable, and stops one component grading its own work.
- Give the agent the **narrowest credential** that still lets it finish the job.

**Gate:** no dangling inputs/outputs; ownership of every write is unambiguous; the "never do" list is enforced by permissions, not hope.

---

## 3 · DESIGN — the flow, the gates, and how it fails safely

**Ask:** What are the steps, where are the decisions, and what happens when something goes wrong?

**Why:** Happy‑path design is easy and misleading. The value — and the safety — lives in the branches: the decision no one covered, the action that failed silently, the loop that never terminated.

**Do — lay out the spine:** `ingest → reason → decide → act → verify → emit`.
- **Ingest**: validate and normalise the input; reject/clarify malformed requests, **and confirm ambiguous *intent* before acting** — on free‑form surfaces most misfires come from an unclear request, not bad logic, so restate what you're about to do and let the user correct it first. **Guard the trust boundary** — sanitise inbound data, detect prompt‑injection, and redact sensitive fields before anything downstream sees them.
- **Reason**: gather context (CRM, policy) and form a proposed decision *with a rationale*.
- **Decide** (gate): approve / deny / escalate. **Cover every branch** — an unhandled outcome is a latent bug.
- **Human‑in‑the‑loop**: any **irreversible or high‑stakes** action (refund above a threshold, anything hard to claw back) routes to a person *before* acting.
- **Act**: perform the refund via the payments system.
- **Verify — don't trust**: confirm the refund actually posted by reading state back, *not* by trusting the API's `200 OK`. If verification fails → rollback/compensate → escalate.
- **Emit**: write the decision, the rationale, and the outcome to the audit ledger; notify the customer. **Validate outbound** content against a schema/safety check before it leaves the boundary.

**Safety design (bake in, don't bolt on):**
- **Fail‑closed (hard vs soft)**: unknown policy, missing data, expired authorization → **stop and escalate**, never "approve because unsure." Distinguish a **hard** fail‑closed (irreversible/high‑stakes → halt + escalate) from a **soft** one (deny the step but return the denial as a *recoverable signal* the agent can reason around) — safety without dead‑ending every recoverable case.
- **Bound every loop**: if the agent retries or re‑reasons, cap iterations and add a **circuit breaker** so a bad state can't spin forever or fan out unboundedly.
- **Idempotency**: issuing the same refund twice must be impossible — key actions on a request id, dedupe, make retries safe.

**Heuristics:**
- **In‑loop human gate only when the decision sits on a live, perishable state** (a customer waiting, money about to move). Open‑ended, durable work (a report that's just as valid in three days) should hand off to a queue, not block the run.
- **A decision node with an uncovered branch is the #1 source of silent failure.** Enumerate outcomes exhaustively.
- Design the **rollback before the action** — if you can't describe how to undo it, you're not ready to automate it.

**Gate:** every decision covers all outcomes; every action has a verify + a failure/rollback path; the default for unknown/unsafe states is to stop.

---

## 4 · BUILD — assemble it without drift

**Ask:** How do I turn the design into a running agent without it silently diverging from the design?

**Why:** Two failure modes dominate the build: **big‑bang authoring** (a large write truncates or mis‑anchors and you debug a corpse) and **drift** (someone hand‑edits a generated file and the spec no longer matches reality).

**Do:**
- **Single source of truth.** Author *one* spec (the agent's definition). **Generate** everything downstream from it — scaffolding, wiring, diagrams, docs. **Never hand‑edit generated output**; change the spec and regenerate.
- **Thin slices, verify after each.** Build the smallest end‑to‑end path first (ingest → decide → emit with a stub action), get it green, then add one capability at a time — the real action, then verify, then rollback, then the human gate. After **every** slice, run the check.
- **Make generators idempotent**: regenerating from an unchanged spec should produce no diff. That's how you trust regeneration.

**Heuristics:**
- If an edit "can't find the anchor," your change was too big — shrink the slice.
- The moment you feel the urge to tweak a generated file by hand, that's a **spec gap** — fix it in the spec.
- Anything that isn't gate‑checked will eventually break silently. If a config file matters, add it to the objective checks.

**Gate:** parses/runs green after each slice; a regenerate produces no unexpected diff; the spec and the artifacts agree.

---

## 5 · PROVE — show it achieves the intent, safely, before you trust it

**Ask:** Does it actually achieve the Phase‑1 intent, and is it safe to let it act?

**Why:** The first live action should **not** be the first test. And a score you can't trust is worse than no score — it manufactures false confidence.

**Do:**
- **Acceptance suite**: run the agent over representative/real inputs and check the **Phase‑1 success test** literally (e.g. matches the human baseline ≥ N%, zero over‑policy payouts). Assert the safety invariants hold (fail‑closed fires, loops bound, rollback works).
- **Test adversarially**: where feasible, **inject faults and verify the agent recovers to a known‑good "golden state"** rather than only checking happy‑path outputs — a fault‑injection loop exercises exactly the branches Phase 3 worried about.
- **Deterministic where it must be**: pin the parts that must be repeatable so tests aren't flaky.
- **Honest evaluation**: when you compare the agent to a human/ground‑truth baseline, **never show the agent the answer.** Withhold the label from the prompt; measure agreement blind. (A grader that sees the answer key produces meaningless scores.) Grade **multi‑tier**: combine **deterministic metrics** (exact, repeatable checks) with a **model‑as‑judge** for qualities that resist a hard assertion — both blind, both against ground truth. Where there is no ground‑truth key (open‑ended generation), treat the model‑as‑judge as a *quality heuristic*, not proof.
- **The trust gradient** — earn autonomy, don't grant it:
  1. **Shadow** — the agent runs on real inputs but its decisions are *recorded, not executed*; a human still owns the outcome. You measure agreement and, crucially, *categorise the disagreements* (a wrong auto‑approval is far worse than an over‑cautious escalation).
  2. **Assisted** — the agent acts on low‑risk cases, humans confirm the rest.
  3. **Autonomous** — full autonomy on the proven envelope, **still measured, still revocable.**

**Heuristics:**
- **Not all disagreements are equal.** Separate *unsafe* misses (the agent would have taken a bad irreversible action) from *conservative* ones (it escalated something a human would have closed). Zero unsafe misses matters more than a high headline agreement number.
- **Traceability earns trust, not just performance.** However good the numbers, no one promotes a black box — expose the agent's steps and rationale so a human can follow them. Step‑level traceability is a *precondition* for moving up the gradient, not just an audit artifact.
- **Shadow before live is non‑negotiable for irreversible actions.** It costs nothing and it surfaces exactly the edge cases the intent test should cover.

**Gate:** acceptance suite green against the Phase‑1 success test; ran in shadow/dry‑run before any live action; disagreements categorised with **zero unsafe misses** before promotion.

---

## Coda · OPERATE & EVOLVE

Shipping is the start of the loop, not the end.
- **Observe against intent**: measure the same success test in production, continuously. Drift is normal; detecting it is the job.
- **Autonomy is earned and revocable**: if measured performance degrades, demote the agent down the trust gradient automatically — protect the outcome first.
- **Capture deferrals explicitly**: every "we'll do that later" is a decision, not a gap — write it down so it's visible and can be scheduled, not silently forgotten.
- **Feed corrections back**: human overrides and edge cases are the highest‑value signal — route them back into the agent's rules/knowledge (and, where warranted, into tuning the underlying model).

---

## Runtime capabilities — the platform that executes the method

The five phases are *what* to decide; these capabilities are *what runs* underneath so the method holds at enterprise scale and sane cost. Two rules keep them from quietly turning the framework into "one architecture you must build":

- **Proportionality.** Adopt the *smallest* set of capabilities that makes your gates green. A second agent, a model gateway, a fine‑tuning flywheel — add each only when a gate can't otherwise be met, and write down why. A single agent on a single model is the *right* answer far more often than it looks.
- **Capability, not product.** Every capability below is a *function*. The concrete tool (a specific container runtime, tracing backend, or tuning technique) is an implementation detail chosen per deployment; swapping it must never move a phase boundary, a gate, or an invariant. Naming a product in a derived design is an implementation note, never an architectural dependency.

**Isolated execution & versioned workspace** *(serves Design/Build; enforces fail‑closed, least privilege, idempotent & auditable).* Every task runs in a disposable, scoped environment on its own branch or snapshot, so work is reversible and two tasks can't collide. *(Examples — not prescriptive: any container/micro‑VM sandbox; any branch/worktree/snapshot mechanism.)*

**Trust‑boundary guardrails** *(serves Design; enforces fail‑closed, verify‑don't‑trust).* Sanitise and validate everything crossing *in* (injection detection, sensitive‑data redaction) and everything crossing *out* (schema and safety validation). The boundary is where an agent is most easily subverted; guard it explicitly rather than trusting upstream or the model.

**Model routing & cost economics** *(serves Design/Build/Operate; enforces least privilege, verify‑don't‑trust, bound‑every‑loop).* Put a provider‑agnostic gateway in front of every model — it owns balancing, rate limits, and fallback, and makes providers interchangeable. Route by task difficulty across capability tiers (*small / mid / frontier*): the majority of well‑scoped subtasks belong on the smallest capable model, and that small‑model optimisation is where most of the cost saving lives. The exact split is a **tunable parameter**, never a hardcoded law — measure it, don't memorise it.

**Compositional orchestration (only when the DoD needs it)** *(serves Design/Build/Prove; enforces separation of concerns, honest evaluation, HITL on the irreversible).* When one agent can't cleanly satisfy the Definition of Done, introduce a **coordinator** that routes work to domain agents over a natural‑language bus, and give each agent **micro‑context isolation** — only the context its task needs, which kills context rot and inheritance bloat. Keep the thing that *produces* work distinct from the thing that *judges* it (a **generator ↔ evaluator** split that negotiates an explicit DoD, with the evaluator blind to any answer key). This is the same *"don't let a component grade its own work"* rule from Contract, made structural. If a single agent meets the DoD, that *is* the right design — resist adding agents you don't need.

**Context budget & working‑set management** *(serves Design/Operate; enforces objective done, idempotent & auditable).* Treat the context window as the **scarce resource** every other mechanism competes for: rebuild the working set each turn, evict or summarise stale content as it grows, and — the key discipline — **truncate a large tool output *before* it reaches the context while writing the full result to the audit log**. The model sees a bounded, relevant view; the audit sees everything. This reconciles a bounded context with full auditability instead of trading one for the other.

**Memory distillation** *(serves Operate; enforces single source of truth, honest evaluation).* Consolidate episodic run logs into durable *semantic* facts; the raw transcript is not the memory. Distilled memory keeps context small (feeding the small‑model economics above) and keeps what the agent "knows" reviewable.

**Structured tracing & continuous evaluation** *(serves Prove/Operate; enforces verify‑don't‑trust, objective done, honest evaluation).* Emit tree‑based telemetry — latency, tokens, and the decisions taken — for every run, and feed it into the blind multi‑tier evaluation from Phase 5, run continuously. Sustained drift **auto‑demotes** the agent down the trust gradient. *(Examples — not prescriptive: any tracing/observability backend.)*

**Data flywheel (optional maturity)** *(serves Operate).* Once traces accumulate, they can fuel preference optimisation and parameter‑efficient tuning of the downstream models. Treat this as an *earned* maturity step, not a starting requirement — technique and provider are interchangeable, and most agents deliver their intended outcome long before they need it.

### Method × capability — which capability serves which gate

Each capability exists to make a phase gate green. If a capability doesn't trace to a gate, you probably don't need it (proportionality).

| Capability | Phase(s) served | Gate it helps make green | Core or optional |
|---|---|---|---|
| Isolated execution & versioned workspace | Design · Build | Every action has a verify + rollback path; regenerate yields no diff | Core |
| Trust‑boundary guardrails | Design | Unsafe/unknown inputs stop rather than proceed (fail‑closed) | Core |
| Model routing & cost economics | Design · Build · Operate | Runs green economically; bounded, fallback‑safe calls | Core |
| Compositional orchestration | Design · Build · Prove | All branches covered; nothing grades its own work | Optional (only if one agent can't meet the DoD) |
| Context budget & working set | Design · Operate | Bounded context without losing auditability | Core |
| Memory distillation | Operate | Continuous success test stays cheap and reviewable | Optional |
| Structured tracing & continuous evaluation | Prove · Operate | Acceptance green; auto‑demote on drift | Core |
| Data flywheel | Operate | Sustained improvement of the proven envelope | Optional maturity |

---

## The invariants, expanded (why each earns its place)

1. **Single source of truth** — one authored spec; generate the rest; never hand‑edit generated output. *Drift between spec and artifact is a top defect source.*
2. **Thin slices** — smallest working path first; verify after every change. *Big‑bang writes fail opaquely.*
3. **Objective done** — completion is an automated check. *"Looks done" ships bugs.*
4. **Fail‑closed** — unsure/unauthorized → stop safely; default deny. *The safe default must be inaction.*
5. **Least privilege** — only the access the task needs. *Bounds the blast radius of any error or compromise.*
6. **Human‑in‑the‑loop on the irreversible** — gate high‑stakes actions on a person. *Automation earns irreversible authority, it isn't given it.*
7. **Verify‑don't‑trust** — confirm the *effect*, not the tool's status code. *Tools report success they didn't achieve.*
8. **Bound every loop** — max iterations + circuit breaker. *Agents left to loop will run away in cost or forks.*
9. **Idempotent & auditable** — safe to retry; consequential steps leave a record. *Retries are inevitable; duplicates and unexplained actions are unacceptable.*
10. **Honest evaluation** — never leak the answer to what's being graded; measure vs ground truth. *A dishonest eval is worse than none.*

---

## How to use this

- Keep **the one‑pager** open while you build; it's the operational checklist.
- Read **this guide** when a phase's judgment call isn't obvious, or when onboarding someone.
- Treat the framework as **versioned**: when you hit a new failure mode, add the invariant/anti‑pattern that would have prevented it. The framework should get wiser every time an agent surprises you.
