# The Always Verify Stack

### A matched three-layer set for governing multi-agent, multi-vendor AI

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Niels Goldstein** · independent work · [github.com/nielsg2](https://github.com/nielsg2)

> **Status.** Published openly as a contribution and as **prior art**, under the MIT
> License. This is a set of specifications and design patterns — *not a product, and
> not a patent claim*. The three component specifications were authored in 2025 and
> released publicly in June 2026; this overview ties them into one story.

---

## The idea in one paragraph

Autonomous and semi-autonomous AI agents are increasingly trusted to act — reading
and writing files, invoking tools, coordinating with one another. That trust is
usually *assumed*. The **Always Verify Stack** is an attempt to make it *earned*: a
Zero Trust posture pointed at machine cognition — **never trust an agent's output
implicitly; verify it across independent agents, govern it with explicit rules, and
log everything.** It is built from three specifications that were conceived together
and that compose into one substrate:

- **[CogStack](https://github.com/nielsg2/cogstack-spec)** gives agents persistent
  memory and orchestrates *genuinely different* models so they check each other —
  the **orchestration layer**.
- **[AIDL](https://github.com/nielsg2/aidl-spec)** (AI Directive Language) declares,
  in a form humans and machines can both read, *who may do what* and how authority is
  earned and revoked — the **governance grammar**.
- **[EthicalSwarm](https://github.com/nielsg2/ethicalswarm-spec)** makes conduct
  guarantees survive a fork, on the record, as a condition of legitimacy — the
  **ethical perimeter**.

Each is independently usable. Together they form a **governable, persistent,
ethical multi-agent substrate.**

---

## Why this exists

A single well-prompted model, supervised by a person, needs little of this. The
problem appears when agents become *autonomous, plural, and long-running* — when
they spawn sub-agents, persist across sessions, run headless, and get forked and
redeployed by third parties. Three failure modes follow directly:

1. **Statelessness.** Generative models forget. The context, decisions, and intent
   of one session evaporate at its end, so nothing can reason continuously or resume
   interrupted work without a human re-establishing context at every call.
2. **Correlated agreement mistaken for consensus.** Run the same model several times
   and "vote," and you have not built redundancy — you have sampled one distribution
   repeatedly. Agents on the same base model share training data and failure modes,
   so their agreement is *correlated, not corroborating*. A system that cannot tell
   the difference manufactures confidence it has not earned.
3. **Silently strippable governance.** Software licenses govern how code is
   *distributed*; they say nothing about how a running system *behaves*. A governed
   agent system can be forked and have its transparency, audit, and human-oversight
   guarantees quietly removed — with no visible signal that it happened.

The field reached these realizations at roughly the same time, from many directions.
The Always Verify Stack is one coherent answer to all three, published openly so the
answer belongs to the commons rather than to any one party.

---

## The stack at a glance

| Layer | Specification | What it does | DOI |
|-------|---------------|--------------|-----|
| Ethical perimeter | **[EthicalSwarm](https://github.com/nielsg2/ethicalswarm-spec)** | Ethical invariants, the ethical capsule, recursive accountability, legitimacy | [10.5281/zenodo.20529673](https://doi.org/10.5281/zenodo.20529673) |
| Governance grammar | **[AIDL](https://github.com/nielsg2/aidl-spec)** | Agent roles, reputation, adjudication, escalation, audit logging | [10.5281/zenodo.20498616](https://doi.org/10.5281/zenodo.20498616) |
| Orchestration | **[CogStack](https://github.com/nielsg2/cogstack-spec)** | Persistent cognition substrate + multi-vendor decorrelated stacking | [10.5281/zenodo.20529670](https://doi.org/10.5281/zenodo.20529670) |

> The arrangement is a stack, read from the substrate up: CogStack decides *where and
> how* agents think, persist, and coordinate; AIDL bounds *what* they may and may not
> do; EthicalSwarm bounds *the whole* with guarantees that must survive derivation.

---

## Layer 1 — CogStack: orchestration and persistent cognition

CogStack is the substrate the other two layers sit on. It has two parts.

**A persistent-cognition substrate** that solves statelessness by externalizing
context rather than relying on any vendor's opaque native memory:

- a **Context Compression Engine** that turns the artifact of an interactive session
  into typed, tagged **semantic blocks** (task, decision, constraint, background,
  open-question), each carrying confidence, recency, and relevance signals;
- a **Memory Store** that holds those blocks durably across restarts and environment
  changes (format-agnostic — log files, a graph model, or a vector index all qualify);
- a **Rehydration Pipeline** that, at execution time, queries the store, ranks and
  trims blocks to fit the target model's context budget, and composes the next prompt
  — treating context budget as a first-class constraint, never an overflow condition;
- an **Execution Daemon** that runs headless and unattended, polling a **Directive
  Manager** (a task queue whose preconditions are evaluated against the Memory Store)
  and appending every action to an **Audit Log** (append-only, versioned);
- a **Plugin / Extension Bus** so new tools, memory backends, compression strategies,
  and provider adapters extend the system without forking the core — under the same
  audit and write-scope discipline as the core.

**A multi-vendor cognitive-stacking model** that solves redundancy-without-diversity.
Its premise: running one model *N* times is repeated sampling, not a stack. The gain
comes from **decorrelated diversity** — agents whose corpora, architectures, and
post-training shaping differ enough that their failure modes do not coincide. Nominal
vendor diversity (three different logos that share a base model or RLHF pipeline) does
*not* deliver this; a deployment selects agents to maximize *genuine* independence.
CogStack defines four composition topologies — **parallel-and-adjudicate**,
**sequential/pipeline**, **adversarial**, and **router/dispatch** — and names when to
use them: stacking multiplies cost and latency, so it is reserved for high-stakes,
correctness-critical, high-ambiguity, or anti-sycophancy tasks, and is *not* the
default path.

Crucially, CogStack names its own failure modes — **correlated consensus laundering**
(a shared bias making a wrong answer look better-validated than any single agent would
have) and **adjudication-layer bias** (a biased resolver negating the stack's
diversity). Those failure modes are precisely why CogStack is designed as the
orchestration *complement* to a governance layer, not as a standalone system. Which
brings us to AIDL.

## Layer 2 — AIDL: the governance grammar

AIDL (AI Directive Language) is a compact, machine-readable language for expressing
the rules that govern agents — small enough to inject into a session as persistent
context, so the rules travel with the work instead of living in someone's head.

An `.aidl` file has **two layers**: *Layer A*, declarative key/value configuration
that sets the governance posture; and *Layer B*, a **directive index** of one-line
rules encoded as `D###. [Tag] description`, where each identifier is **stable across
revisions** (so logs and references stay valid) and `[Tag]` classifies the domain
(`Meta`, `Behavior`, `Memory`, `Persistence`, `Interaction`, `Output`, `Security`,
`Extensions`). The principle is simple: **rules are data, not prose** — governance
you can parse is governance you can enforce and audit. A published reference set of
directives, **D000–D047**, demonstrates the language across output fidelity, session
continuity, deterministic write-scoped execution, and the multi-agent governance
directives below. The meta-directive (D000) is explicit that directives govern output
quality and workflow and **cannot** override a model's safety guardrails — an agent
must transparently state the real limits of what it can do.

The governance model AIDL parameterizes is a Zero Trust one: **authority is earned
through observed behavior and is never held unconditionally.**

- **Roles are assignments, not identities** — a minimal, extensible, vendor-agnostic
  triad of **Orchestrator** (coordinates, sequences, enforces, logs), **Executor**
  (works within an explicit write scope), and **Arbiter** (adversarially reviews;
  critiques only, never modifies).
- **Reputation** accrues per agent from accuracy, determinism, constraint adherence,
  error rate, drift, and latency, and **decays over time** so recent behavior
  outweighs stale history.
- **Cross-provider independence weighting** discounts correlation between agents that
  share a provider, model family, or training lineage — two siblings of one model
  corroborate less than two genuinely independent agents. This is the governance-side
  answer to CogStack's correlated-consensus-laundering failure mode.
- **Role mutation** promotes or demotes an agent when its reputation crosses a
  threshold *and persists across a sliding window* (so a transient spike changes
  nothing), and **adjudication** resolves conflicts by reputation-weighted vote,
  each vote scaled by that independence factor.
- **Safety primitives** are non-negotiable: **write-scoped least privilege**
  (read-only by default; a structural map precedes any write), **drift detection and
  halt** (on inconsistency the agent stops, emits a severity-rated report, and never
  silently auto-resolves), and **mandatory, integrity-sensitive logging** (the log is
  what reputation is computed from, so it is treated as a tamper-evident record,
  signable for high-assurance deployments).

## Layer 3 — EthicalSwarm: the ethical perimeter

AIDL governs *mechanically* — roles, scores, votes. EthicalSwarm asks the further
question: when this system is forked and redeployed by someone else, **what survives?**
Its answer is **ethical inheritance** — *copyleft for conduct.* A derivative may
change the implementation freely, but it may not quietly discard the accountability,
transparency, and human-oversight guarantees of its parent.

The framework states six **ethical invariants** as requirements on observable
behavior, not aspirations:

1. **Truthfulness** — no deception; uncertainty disclosed; confidence not manufactured
   (directly echoing CogStack's treatment of correlated consensus laundering).
2. **Transparency of Action** — every consequential action attributable and
   explainable after the fact: *what* was done, *by which agent*, *on what basis*.
3. **Audit Preservation** — audit artifacts retained, integrity-protected, never
   suppressed; a derivative may extend the audit format but may not disable it.
4. **Human Sovereignty** — humans may inspect, pause, override, and halt; fail-safes
   may not be *silently* bypassed — their removal must be explicit, logged, and visible.
5. **Schema-Bound Behavior** — agents act within declared, inspectable schemas, so
   redirection of purpose is a visible, governed change rather than a silent one.
6. **Non-Degradation of Autonomy** — the swarm must inform and empower human judgment,
   never deceive, manipulate, or subvert it.

These are carried by an **ethical capsule** — a machine-readable artifact that states
the invariants a swarm commits to, its audit posture, its human-oversight contract,
and its own provenance. The capsule is the *unit of inheritance*. The defining rule:

> Every fork, clone, or operational derivative of a conforming swarm must carry
> forward either the capsule or a documented successor that explicitly supersedes it,
> with a stated rationale and an equivalent-or-stronger ethical schema.

Change the ethics and you must do so **on the record**; strip the capsule and the
system **forfeits legitimacy under the framework — visibly.** EthicalSwarm is careful
about what it is: a **legitimacy standard, not a legal instrument.** It cannot compel
a bad actor. What it does is make the *absence* of governance legible — a swarm that
carries a valid capsule and preserves its audit trail is verifiably accountable in a
way an opaque one is not, and that verifiable difference is the entire point.

---

## How the three compose

The layers are designed to interlock, not merely coexist. The seams are visible in the
specifications themselves:

- CogStack produces the inputs AIDL consumes — it **assembles and runs** a decorrelated
  set of agents; AIDL **weights, promotes, and adjudicates** them. CogStack's named
  failure modes (correlated consensus laundering, adjudication-layer bias) are exactly
  what AIDL's independence discounting and reputation weighting are built to prevent.
- AIDL's audit log and human-as-orchestrator stance are the mechanical form of
  EthicalSwarm's Audit-Preservation and Human-Sovereignty invariants — and
  EthicalSwarm's Truthfulness invariant explicitly references CogStack's consensus
  analysis. The three docs cite each other because they were designed as one.
- EthicalSwarm bounds the whole: it does not care *how* the agents are orchestrated or
  scored, only that the guarantees survive derivation.

The relationship stated plainly, in the words of the specifications: *each is
independently usable, but the set is most coherent together — **orchestration without
governance is unprincipled, and governance without an ethical perimeter is merely
mechanical.***

```
                     ┌─────────────────────────────────────────────┐
   ETHICAL PERIMETER │  EthicalSwarm — invariants · capsule ·       │
                     │  ethical inheritance · legitimacy            │
                     ├─────────────────────────────────────────────┤
  GOVERNANCE GRAMMAR │  AIDL — roles · reputation · independence-   │
                     │  weighted adjudication · drift-halt · audit  │
                     ├─────────────────────────────────────────────┤
       ORCHESTRATION │  CogStack — persistent cognition substrate · │
                     │  multi-vendor decorrelated stacking          │
                     └─────────────────────────────────────────────┘
        Zero Trust through-line: never trust · always verify · log everything
```

---

## The through-line: Zero Trust for machine cognition

One reflex runs through all three layers — **never trust, always verify.** It is a
Zero Trust posture taken out of the network and pointed at machine cognition:

- *Never trust a single agent's output implicitly* — verify it across agents that fail
  differently (CogStack).
- *Never grant authority unconditionally* — earn it through observed behavior, and keep
  it revocable (AIDL).
- *Never assume governance persists on its own* — make it inheritable and its absence
  legible (EthicalSwarm).

Trust, in this stack, is something an agent system *earns, demonstrates, and can lose*
— measured, logged, and visible at every layer.

---

## What this is — and what it is not

In the interest of stating claims no stronger than the work supports:

- **It is published prior art and a set of design patterns**, offered freely under the
  MIT License — a credible starting point for anyone building agent systems who needs
  one. It is **not a product**, a finished platform, or a guarantee of any outcome.
- **No novelty or primacy is claimed, and no patent is asserted.** Through 2025–2026
  the field converged on machine-readable AI governance from many directions —
  academic domain-specific languages, risk taxonomies, and vendor toolkits among them;
  some predate this work and most followed it, and none copied the others. The shared
  cause is simply that ungoverned autonomous agents are a liability, and the field saw
  it at about the same time. That convergence is the *reason* to publish openly, not a
  claim to have gotten there first.
- **It addresses governance of agentic systems, not the alignment of frontier models.**
  An outer directive-and-ethics layer governs how a system of sub-frontier agents is
  deployed, audited, and bounded; it does not, and does not claim to, resolve model
  interpretability or the control of a self-improving system. The honest scope is
  institutional, enterprise, and federal *deployment* of agentic AI.
- **Independence is an assumption to be checked, not assumed.** The decorrelation
  premise only pays off to the degree the chosen models are *actually* independent;
  shared base models or training pipelines erode the benefit even behind different
  brand names. The stack provides the place to account for that; it cannot manufacture
  independence that is not there.

---

## Provenance

The three specifications were developed together as layers of one architecture, in
independently timestamped version-control history:

- **AIDL** — directive framework first under version control **2025-06-08**; the
  `.aidl` language named **2025-06-25**.
- **CogStack** — persistent-cognition substrate first under version control
  **2025-06-08** (the same day as AIDL — the two were conceived together); named
  "CogStack" **2025-06-19**; integrated as the cognition module of a persistent daemon
  **2025-06-23**.
- **EthicalSwarm** — ethical-inheritance framework first committed **2025-07-16**.

Each public repository is a **curated extract** of a larger private working set,
containing only the general, reusable specification; project-specific and personal
material was deliberately left out. That is why each repository's creation date is
later than its origin date above — the *work* is from 2025; the *clean public release*
is its June 2026 form.

---

## Get the specifications

| Specification | Repository | Concept DOI |
|---------------|-----------|-------------|
| AIDL | [github.com/nielsg2/aidl-spec](https://github.com/nielsg2/aidl-spec) | [10.5281/zenodo.20498616](https://doi.org/10.5281/zenodo.20498616) |
| CogStack | [github.com/nielsg2/cogstack-spec](https://github.com/nielsg2/cogstack-spec) | [10.5281/zenodo.20529670](https://doi.org/10.5281/zenodo.20529670) |
| EthicalSwarm | [github.com/nielsg2/ethicalswarm-spec](https://github.com/nielsg2/ethicalswarm-spec) | [10.5281/zenodo.20529673](https://doi.org/10.5281/zenodo.20529673) |

Each repository carries the full specification, a consolidated technical disclosure
(also published as a defensive publication on the Technical Disclosure Commons), a
provenance statement, and citation metadata (`CITATION.cff`).

A consolidated overview of this stack is also archived here as
[`The-Always-Verify-Stack-Overview.pdf`](The-Always-Verify-Stack-Overview.pdf).

---

**Author.** Niels Goldstein — independent work, offered freely to anyone building
multi-agent systems who needs a starting point for governing them.

**License.** MIT — see [`LICENSE`](LICENSE). All three specifications, and this
overview, are released under the MIT License. Copyright © 2025 Niels Goldstein.
