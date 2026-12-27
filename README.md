# ⭐ Astraeus

> *Astraeus converges. The colony emerges.*

**A research lab for local intelligence, autonomous engineering, and verifiable software.**

The goal is a lights-out software factory: agents that can discover work, organize around it, build, test, and hand back independently verified results. The point is not to generate more code. It is to deliver more correct, useful work with less human intervention.

**Receipts over vibes.**

## 🧭 The architecture

```mermaid
flowchart TD
    A[Goals and constraints] --> B[Shared work and knowledge]
    B --> C[Self-organizing workers]
    C --> D[Deterministic admission and resource leases]
    D --> E[Isolated execution]
    E --> F[Independent verification]
    F -->|Accepted evidence| G[Durable receipts]
    F -->|Failed check| B
    G --> B
```

Workers should be able to discover dependencies, propose new tasks, request help, and retire when their work is done. Authorization and resource ownership stay deterministic. Acceptance stays independent.

[Self-Managing Agent Teams (SMAT)](https://arxiv.org/abs/2612.34628) is a useful research reference for this separation of responsibilities.

## 🔬 Active research

| Area | What we are building toward |
| :--- | :--- |
| **Spark** | A resource-aware software factory with durable handoffs, recovery, bounded execution, and independent review. |
| **Local intelligence** | A repeatable model and inference-engine laboratory. Compare coding ability, long-context reasoning, tool use, quantization, and CPU/GPU placement on real hardware. |
| **Blood Lab** | Explore [Blood](https://blood-lang.org), Rust, and Lean through real engineering problems, differential tests, and formal verification. |
| **Dojos** | Reinforcement learning, retro-game emulation, algorithmic puzzles, scientific computing, and competitive problem solving. |
| **Digital manufacturing** | An experimental design-to-print pipeline: geometry, slicing, printer control, and simulation. Verify each boundary before physical deployment. |

The lab is local-first, with cloud execution where it makes sense. Model quality, memory use, latency, and accepted work per compute-hour matter more than parameter counts alone.

## 🧪 How we measure progress

- Pin inputs, toolchains, and source revisions.
- Test against reference implementations and held-out cases.
- Include negative controls; a verifier must reject deliberately broken results.
- Record actual resource use and distinguish synthetic tests from real-world outcomes.
- Preserve evidence across failures, restarts, and handoffs.
- Track upstream changes when porting software across languages.

These are active experiments, not production-readiness claims. A passing component test does not establish that the entire system works unattended.

## 🏛 Foundations

Earlier Astraeus research established the colony primitives, event-sourced coordination, declarative task contracts, retrieval pipelines, and experiment registries that inform the current work.

The portfolio also includes artificial life, NES learning environments, distributed ARC experiments, and scientific competition dojos. Most research repositories are private while their source, evidence, and licensing are prepared for broader release.

[Explore the public repositories](https://github.com/AstraeusDotDev?tab=repositories) · [Blood fork](https://github.com/AstraeusDotDev/blood)

---

## Operating doctrine

- Discover and organize work collaboratively.
- Grant authority explicitly; fail closed at uncertain boundaries.
- Verify independently; record what happened.
- Prefer small, reversible increments to heroic rewrites.
- Keep human judgment sovereign.

```
     ✦
      ·
   · ····          the star sends signal,
  ▄▄▄▄▄▄▄▄            the colony answers.
```
