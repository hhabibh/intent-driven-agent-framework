# The Intent‑Driven Agent Framework

A concise, **domain‑agnostic** framework for building agents that reliably **achieve their intent** — usable by anyone, in any domain (approving refunds, booking travel, triaging tickets, writing code, drafting reports).

Distilled from building and operating a large fleet of production agents: every principle maps to a real mistake that was made, caught, and fixed.

## At a glance

```mermaid
flowchart TD
    I["1 · INTENT<br/><small>outcome · target user · non-goals · success test</small>"]
    C["2 · CONTRACT<br/><small>inputs · outputs · hand-offs · authority boundary</small>"]
    D["3 · DESIGN<br/><small>ingest→reason→decide→act→verify→emit · fail-closed</small>"]
    B["4 · BUILD<br/><small>single source of truth · thin slices · generate, don't hand-edit</small>"]
    P["5 · PROVE<br/><small>acceptance test · shadow → assisted → autonomous</small>"]
    O(["OPERATE & EVOLVE<br/><small>observe vs intent · auto-demote on drift · feed corrections back</small>"])

    I -->|gate: falsifiable success test| C
    C -->|gate: no dangling I/O; ownership clear| D
    D -->|gate: all branches + verify + rollback| B
    B -->|gate: green after each slice| P
    P -->|gate: zero unsafe misses| O
    O -.->|corrections & drift feed back into intent| I

    classDef phase fill:#e8f0fe,stroke:#1a73e8,stroke-width:1px,color:#202124;
    classDef coda fill:#e6f4ea,stroke:#188038,stroke-width:1px,color:#202124;
    class I,C,D,B,P phase;
    class O coda;
```

**The trust gradient (Phase 5 → Operate): autonomy is *earned and revocable*, never granted at deploy time.**

```mermaid
flowchart LR
    S["SHADOW<br/><small>runs on real inputs;<br/>records, does NOT act</small>"]
    A["ASSISTED<br/><small>acts on low-risk;<br/>human confirms the rest</small>"]
    AU["AUTONOMOUS<br/><small>full autonomy on the<br/>proven envelope</small>"]
    S -->|zero unsafe misses vs human baseline| A
    A -->|sustained agreement| AU
    AU -.->|drift / unsafe miss → auto-demote| A
    A -.->|drift → auto-demote| S
```

## Contents
- **[Agent_Framework_OnePager.md](Agent_Framework_OnePager.md)** — the tight, keep‑it‑open checklist: 5 phases (Intent · Contract · Design · Build · Prove), each with an Ask → Do → Gate, plus 10 invariants and 8 anti‑patterns.
- **[Agent_Framework_Guide.md](Agent_Framework_Guide.md)** — the fuller companion: the *why* behind each phase, heuristics for the judgment calls, a neutral worked example (a Refund Request Agent), and the invariants expanded.

## The one‑line version
> Follow **Intent → Contract → Design → Build → Prove** — with the 10 invariants always on — and the agent you ship does what you intended, and you can prove it before you trust it.

## How to use it
- Keep the **one‑pager** open while you build.
- Reach for the **guide** when a judgment call isn't obvious, or when onboarding someone.
- Treat it as **versioned**: each new failure mode you hit should add the invariant or anti‑pattern that would have prevented it.
