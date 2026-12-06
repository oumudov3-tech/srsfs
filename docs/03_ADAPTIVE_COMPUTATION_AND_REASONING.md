# 03 — Adaptive Computation and Reasoning

**Status:** Initial research specification; design-only.

## 1. Computation is a task-specific constructed process

The system must not solve every problem through one universal cognitive sequence. It constructs a task-specific computation from admitted mechanisms and revises that computation as new evidence arrives.

A task computation is a typed dependency-and-control graph:

\[
\mathcal{C}_q=(V_q,E_q,\mathsf{Contract}_q,\mathsf{Budget}_q)
\]

A node can be a learned transformation, exact algorithm, symbolic inference, numerical solver, retrieval operation, simulator, program, procedure, experiment design, or verifier. Edges describe typed data dependencies, state dependencies, or control conditions.

This graph is not a multi-agent framework. Its nodes are computational mechanisms with explicit operational semantics. Parallel execution is used only where dependencies, side effects, and state ownership allow it.

## 2. Mechanism contract

Every executable mechanism must declare:

| Field | Requirement |
|---|---|
| Identity and version | Stable ID, semantic version, implementation/build identity |
| Input/output | Typed schemas, units, coordinate frames, denotations |
| Preconditions | Conditions under which execution is meaningful |
| Postconditions | Guaranteed properties on successful completion |
| Transformation | Operational semantics or reference algorithm |
| Effects | State reads/writes, external effects, and information loss |
| Epistemic output | Claim type, provenance, uncertainty, and evidence produced |
| Approximation | Soundness, completeness, numerical error, or approximation class |
| Cost | Expected and worst-case compute, memory, I/O, latency, and energy profile |
| Termination | Bounds, cancellation, timeout, and partial-result behavior |
| Failure | Explicit failure statuses and recovery behavior |
| Verification | Appropriate oracle, tests, proof checker, or outcome evaluator |
| Learning | Whether and how parameters or procedure state can be updated |

A name such as "abduction" or "deep reasoning" is not a mechanism contract.

## 3. Mechanism eligibility before selection

The controller must never rank all available mechanisms and simply choose the highest score. It first filters for admissibility:

1. input/output types and semantic preconditions match;
2. assumptions are supported or explicitly accepted;
3. required evidence and provenance are available;
4. permission, data-rights, safety, and side-effect policy allow execution;
5. mechanism maturity is sufficient for the risk level;
6. required verification is possible;
7. resource and termination constraints can be met.

If any hard gate fails, the mechanism is not eligible. A high predicted utility cannot override a permission or safety violation.

## 4. Candidate construction and selection

Candidate mechanisms can come from:

- trusted built-in operations;
- previously validated procedures and skills;
- adapted versions of known mechanisms;
- learned models and solver configurations;
- combinations of compatible mechanisms;
- bounded search over program or operator descriptions;
- newly synthesized candidate procedures;
- human-provided or externally supplied methods after validation.

Selection uses task-conditioned evidence about expected outcome quality, uncertainty, information value, cost, robustness, recoverability, and dependence between candidate failures.

Avoid a universal scalar score. Use hard constraints first, then multi-objective/Pareto comparison or a task-specific decision rule with declared weights. Preserve candidate diversity when independent failure modes matter. Do not treat consensus among correlated systems as independent confirmation.

## 5. Reasoning operations

The architecture should support multiple reasoning semantics. A task invokes the operations it needs; this is a catalogue of capabilities, not a mandatory order.

### Deduction

Derive conclusions licensed by explicit premises, axioms, and inference rules. Return a derivation trace. Unknown or unsupported fragments remain unknown.

### Induction

Infer a general model or rule from examples under declared sampling assumptions, hypothesis class, and inductive bias. Report its tested generalization scope; finite samples do not prove unrestricted laws.

### Abduction

Generate competing explanations for observations. Return assumptions and discriminating predictions, not only one high-ranked story.

### Analogy and transfer

Construct partial mappings between source and target structures. Identify preserved relations, broken correspondences, and domain-shift risks. Transferred claims remain candidates until target evidence supports them.

### Constraint reasoning

Solve satisfaction, optimization, and consistency problems while keeping hard constraints separate from soft costs. Return infeasibility or unknown honestly.

### Mathematical and numerical reasoning

Use exact arithmetic, symbolic transformations, interval/validated numerics, approximation, or floating-point solvers according to the required claim. A floating-point result is not an exact proof.

### Search and planning

Use methods suited to the problem: dynamic programming, graph search, branch-and-bound, SAT/SMT, Monte Carlo tree search, optimization, or learned search policies. Record pruning assumptions and completeness guarantees.

### Simulation and counterfactual reasoning

Run models on isolated state copies. Distinguish ordinary forward prediction from intervention-based counterfactual analysis. A simulation result is not an observation of the real world.

### Programmatic reasoning

Construct, execute, debug, test, and verify programs or reusable algorithms in restricted environments. Separate unit tests, property tests, differential tests, formal proofs, and real-world validation.

### Scientific reasoning

Maintain competing hypotheses, uncertainty, alternative mechanisms, experiment proposals, measurement plans, and the distinction between exploratory evidence and confirmatory tests.

## 6. Adaptive execution rather than a fixed pipeline

A task can follow many paths. A typical example may look like:

\[
\text{goal/evidence}
\rightarrow \text{representation}
\rightarrow \text{candidate models}
\rightarrow \text{computation}
\rightarrow \text{test}
\]

But this is only one possible path. New evidence can cause the controller to retrieve, re-encode, decompose, change the model, run a different solver, request clarification, acquire an observation, or stop.

The controller uses event and result conditions rather than marching through a fixed list of phases:

- candidate produced;
- dependency became available;
- prediction matured;
- verifier rejected a claim;
- uncertainty crossed a task-specific threshold;
- budget or deadline changed;
- counterexample exposed a missing distinction;
- action produced an unexpected effect;
- no eligible method remains.

An execution graph can be revised, but every revision is recorded and bounded.

## 7. Parallel alternatives and conflict handling

For difficult tasks, the controller may execute diverse candidate methods on isolated snapshots.

Each candidate returns:
- result and claim type;
- input evidence and assumptions;
- method and version;
- uncertainty and known limitations;
- resource cost;
- validation result;
- dependencies and failure correlations.

Results are not averaged when they express incompatible semantics. Conflicting candidates trigger diagnosis: compare assumptions, evidence, model scope, independent test coverage, and verifier quality. If conflict remains decision-critical, acquire evidence, ask, take a reversible low-risk step, or abstain.

## 8. Verification is claim-specific

There is no universal verifier.

| Claim type | Suitable verification |
|---|---|
| Formal theorem | Trusted proof checker over explicit axioms and definitions |
| Program behavior | Spec tests, property tests, differential tests, sandbox execution, optional formal verification |
| Numerical result | Error bounds, interval/validated numerics, independent solver, dimensional checks |
| Prediction | Prospective or held-out observations, calibration, proper scoring |
| Causal effect | Identification assumptions plus suitable intervention or natural experiment evidence |
| Perceptual claim | Ground-truth labels, sensor correspondence, independent modality or measurement |
| Concept/generalization | Unseen instances, contrast sets, compositional and distribution-shift tests |
| Physical action | State feedback, constraint checks, safety envelope, and observed outcome |
| Textual explanation | Traceability to accepted claims and evidence; fluency is not verification |

The mechanism that generates a result should not be its sole evaluator when the consequence is important. Independent evaluation may be statistical, formal, experimental, or human, depending on the claim.

## 9. Mechanism and procedure acquisition

The system can improve from repeated successful computation:

1. identify reusable structure across task traces;
2. propose a procedure with input/output types and pre/postconditions;
3. minimize or normalize the candidate;
4. evaluate on training cases;
5. search for counterexamples or adversarial inputs;
6. validate on held-out and regression cases;
7. measure complexity and resource bounds;
8. promote as a versioned procedure or reject it.

For synthesis, use bounded grammars, typed search, execution feedback, and counterexample-guided refinement where appropriate. CEGIS is a useful model: the synthesizer proposes a candidate and a verifier returns counterexamples; it does not imply that every open-ended algorithm can be synthesized efficiently.

New primitive computation is a higher research bar than a macro or composition. It requires a precisely described semantic extension, compatibility analysis, independent validation, and a protected integration process.

## 10. State mutation and transactions

Each state artifact has an owner. A mechanism may request an update to an artifact it does not own; it cannot directly mutate peer state.

Execution uses:
- immutable input snapshots or versioned reads;
- tentative working state for speculative computation;
- atomic commit for accepted state deltas;
- append-only evidence and event records;
- compare-and-swap/version checks for persistent updates;
- cancellation, checkpoint, replay, and rollback semantics.

Failure to validate a reasoning step discards its uncommitted delta, not the evidence that led to it. Prediction-evaluation failure does not retroactively rewrite an accepted observation.

## 11. Adaptive compute allocation

Compute should be spent where its expected benefit justifies its cost.

Possible decisions include:
- answer directly;
- retrieve evidence;
- use an exact solver;
- run multiple independent methods;
- deepen iterative/latent computation;
- simulate candidate actions;
- synthesize a procedure;
- acquire new information;
- request clarification;
- abstain.

The controller predicts both the likely quality and the cost of a method. It should stop when further compute has low expected value, when sufficient evidence meets the task's declared requirement, or when the safe budget is exhausted. It should not stop merely because the internal state appears stable.

## 12. Key risks and controls

| Risk | Control |
|---|---|
| Search explosion | Typed bounds, budgets, pruning proofs/assumptions, candidate caps |
| Correlated candidate failure | Diversity and independent oracle checks |
| Invalid abstraction | Counterexamples and representation revision |
| Self-confirming verifier | Generator/verifier separation, external oracles |
| Stale procedure | Versioned dependencies and regression tests |
| Partial side effects | Effect contracts, idempotency, checkpoint and compensation |
| Endless reasoning | Progress criteria, repetition/stuck detection, cost/deadline stop |
| Complexity without benefit | Ablations and matched simpler baselines |

## 13. Open design questions

- Which operation semantics must exist in the trusted bootstrap?
- How should adaptive execution be learned without overfitting to its own evaluator?
- How can task-local assemblies reuse work without turning into a rigid global module taxonomy?
- Which synthesis methods scale beyond small bounded domains?
- How should correlated uncertainty and shared model dependencies be represented?
- When is parallel exploration worth its synchronization and memory cost?
