# 18 — Design Closure, Research Gates, and Implementation Roadmap

**Status:** Proposed roadmap; no implementation has begun.

## 1. What "complete design" means

The architecture is design-complete only when every capability has:
- a precise responsibility and owner;
- inputs, outputs, and artifact semantics;
- state and update ownership;
- mechanism contracts and inter-plane interfaces;
- normal, partial, and failure behavior;
- trust, permission, and safety boundaries;
- resource and scaling assumptions;
- independent evaluation criteria;
- explicit unknowns and falsification conditions.

A complete design is not a claim of a complete or already capable AI. The architecture in this repository is an integrated specification that must still be challenged by formal review and experiments.

## 2. Architecture decisions now fixed provisionally

1. No single representation is the universal knowledge substrate.
2. The main unit of problem solving is a task-scoped, typed, adaptive computational assembly.
3. Predictive models are a portfolio, not one universal world model.
4. Goals and authority are explicit; inferred intent does not grant permission.
5. Planning and action execution are separate.
6. Language is a communication and reasoning capability, not mandatory internal thought.
7. Memory is provenance-aware and multi-role; retrieval does not imply truth.
8. Learning has task-local and persistent horizons.
9. Persistent updates require target-specific independent evaluation and rollback.
10. Security, authorization, and trust roots are outside ordinary self-modification.
11. The target is a powerful server/cluster; actual capacity is established by workload profiling.
12. No claim of AGI or general intelligence is made before broad external evaluation.

These are design decisions for the current research branch. They may be revised only with an explicit rationale and impact analysis.

## 3. Decisions still open

- Exact bootstrap implementation and trusted computing base.
- Formal schema language and artifact serialization.
- Which learned representation families provide measurable value.
- The smallest useful mechanism set for the first demonstrator.
- The task-graph scheduler and its online learning method.
- World-model partitioning and cross-domain transfer.
- Goal conflict policy for multi-party and long-lived tasks.
- Persistent-memory consolidation algorithms.
- Continual-learning method per model family.
- Independent evaluator design and governance.
- Data acquisition and licensing strategy.
- Hardware topology after workload profiling.

Open questions are not hidden by assigning arbitrary components or parameters.

## 4. Implementation sequence

### I0 — Specification and threat-model audit
Resolve terminology, schemas, ownership, trust boundaries, failure states, and contradictions. Produce a formal glossary and traceability matrix.

Exit: every requirement maps to a document, owner, contract, and test.

### I1 — Trusted substrate
Implement artifact envelopes, provenance, versioned snapshots, access control, transactions, audit, scheduler budgets, sandbox interface, and cancellation.

Exit: fault-injection and security tests pass; no learning capability is needed yet.

### I2 — Bounded cognitive kernel
Implement a small typed mechanism registry and task-graph executor with exact algorithms, retrieval, symbolic constraints, and independent verification.

Exit: task-specific composition matches or beats fixed baselines under matched budgets on predeclared tasks.

### I3 — Memory and concept substrate
Add episodic, semantic, procedural, model, and meta-memory with source-linked retrieval, stale dependency handling, and controlled consolidation.

Exit: memory improves held-out future tasks and preserves temporal/provenance correctness.

### I4 — Learned perception and representation
Add one or more modality-native encoders and validated semantic bridges.

Exit: cross-modal grounding and representation transfer beat simpler baselines on held-out data.

### I5 — Predictive and causal models
Add temporal dynamics, action-conditioned prediction, uncertainty, model selection, and controlled experiments.

Exit: prospective prediction and downstream planning improve under distribution shift; non-identifiable causal claims are flagged.

### I6 — Agency and action gateway
Add goal contracts, planner, adapters, permission enforcement, closed-loop feedback, and safe recovery.

Exit: simulated and staged real environments demonstrate reliable bounded interaction with independent safety checks.

### I7 — Learning and skill acquisition
Add concept/skill abstraction, bounded synthesis, continual updates, and regression-controlled promotion.

Exit: new skills transfer while protected prior capabilities remain stable.

### I8 — Metacognition and distributed scale
Add learned method selection, compute allocation, multi-candidate exploration, cluster scheduling, and long-horizon execution.

Exit: quality/resource frontier improves over fixed policies after all coordination and verification costs are counted.

### I9 — Broad independent evaluation
Evaluate cross-domain generalization, long-horizon autonomy, multimodal grounding, causal and mathematical reasoning, safety, reliability, and continual adaptation.

Exit: external evaluators reproduce the claims across task families. Until then, no general-intelligence claim.

## 5. First demonstrator scope

The first demonstrator should be intentionally narrow but architecturally representative:
- a synthetic environment with objects, events, constraints, and hidden dynamics;
- multiple representation types;
- exact and learned candidate mechanisms;
- task-specific graph construction and revision;
- parallel alternative hypotheses;
- prediction and counterexample feedback;
- independent verification;
- task-local state transactions;
- resource limits and explicit abstention.

It must test whether adaptive composition adds value. It must not be marketed as a miniature AGI.

## 6. Required engineering artifacts before implementation

- architecture glossary and typed schema catalogue;
- component/interface contract specification;
- threat model and trust-boundary diagram;
- data and model provenance policy;
- task-graph execution semantics;
- transaction and cancellation specification;
- evaluator independence plan;
- baseline/ablation benchmark protocol;
- workload and cluster capacity model;
- operational failure and incident playbooks.

## 7. Release discipline

Every design revision records:
- decision changed;
- prior and new behavior;
- evidence supporting the change;
- rejected alternatives;
- affected documents and interfaces;
- new tests and risks.

No branch is declared final merely because its document count grows. A design review can remove components if their complexity is not justified.

## 8. Final status

The current package is an integrated design proposal at documentation maturity. It is not a working AI, not a trained model, and not an experimentally validated cognitive architecture. The next correct step is an independent contradiction and completeness audit, followed by formal schemas and a bounded demonstrator—not immediate claims of full intelligence.
