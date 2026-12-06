# 01 — Foundational Thesis and Design Decisions

**Status:** Initial research specification; M1 at most.  
**Authority:** Foundational design thesis for this branch.  
**Implementation:** None.  
**Architecture name:** Undecided.

## 1. Design objective

The project takes the most useful ambition behind HS-DRA—an AI that can reorganize its internal models and computational procedures through experience—as a starting point. It does not assume that the HS-DRA implementation shape is correct.

The objective is a general-purpose intelligence architecture that can:

- construct useful internal representations from different kinds of evidence;
- learn predictive models of entities, events, processes, and environments;
- reason with exact symbolic methods where exactness matters and learned approximation where it is appropriate;
- construct task-specific computational procedures rather than rely on one fixed reasoning sequence;
- test its own hypotheses and predictions against evidence;
- acquire reusable concepts, skills, and algorithms;
- learn continuously without silently corrupting previously reliable capabilities;
- communicate through language without making language generation the mandatory form of internal thought.

This is a research target, not a claim that the proposed architecture already has these abilities.

## 2. What is retained from HS-DRA

The following HS-DRA ideas remain valuable:

1. **Explicit computational operations.** Every mechanism should have defined inputs, outputs, semantics, preconditions, effects, failure behavior, and resource bounds.
2. **Prediction and feedback.** Models should be judged by what they predict about observations and consequences, not by internal coherence alone.
3. **Structural learning.** Learning may change concepts, procedures, model structure, and computational pathways—not only numerical parameters.
4. **Multiple computational styles.** Symbolic inference, numerical dynamics, learned approximation, search, simulation, and programmatic computation should cooperate when a task requires them.
5. **Evidence preservation.** Failed reasoning must not erase the observations that exposed the failure.
6. **Controlled adaptation.** Persistent changes need independent tests, versioning, and rollback.

These are design commitments worth keeping. They do not require preserving HS-DRA's exact state schema, operator list, or phase sequence.

## 3. Critical reassessment of HS-DRA

HS-DRA was a stronger and more honest formulation than the original claim that relations themselves perform computation. Its selected form correctly separated operator execution from continuous dynamics. However, its design also exposes limitations that should not be inherited uncritically.

### 3.1 Relational-state centrality is too restrictive

A typed relational state is useful for objects, structured facts, constraints, and compositional reasoning. It is not necessarily the best native representation for raw sensory information, continuous physical processes, distributions, high-dimensional perceptual structure, program execution, or temporal trajectories.

**Decision:** relations are a first-class representation family, not the universal ontology of the entire intelligence.

### 3.2 A fixed operator catalogue creates a capability ceiling

A finite catalogue is appropriate for a safe first demonstrator, but it cannot be the final account of open-ended computational development. Composing fixed operators is useful, but it is not equivalent to discovering a new algorithm or primitive.

**Decision:** distinguish built-in trusted operations, learned procedures, synthesized candidate programs, and genuinely new computational primitives. The last category remains a research hypothesis and must not be claimed merely because a macro was created.

### 3.3 A fixed nine-phase cycle is too rigid

A well-defined lifecycle is useful for implementation and auditing. However, perception, retrieval, simulation, verification, experiment design, and learning do not always occur in one universal order. A task may need to inspect evidence before planning, run independent solvers in parallel, change representation mid-task, or stop and ask for missing information.

**Decision:** use a task-specific dependency graph and an adaptive controller. Define mandatory safety and transaction boundaries, not a mandatory cognitive sequence.

### 3.4 Prediction error is not a universal learning objective

Prediction error is useful for predictive models, but other targets need other criteria: proof validity, intervention outcomes, reward, constraint satisfaction, reconstruction, calibration, compression, task success, or data consistency.

**Decision:** every learning process declares its own target, evidence, objective, update rule, validity domain, and evaluation oracle.

### 3.5 Concept discovery must be more than pattern compression

MDL and structural similarity can help generate compact hypotheses. Compression alone does not establish that a concept is meaningful, causal, transferable, or grounded.

**Decision:** concept proposals require contrastive examples, essential-feature tests, counterexamples, compositional transfer tests, and evidence from the relevant domain.

### 3.6 The initial I/O scope is not sufficient for a general system

A system whose first design only accepts structured records and restricted text cannot claim general multimodal grounding.

**Decision:** preserve modality-native evidence and support a staged path from text, tables, and code to images, audio, video, temporal streams, and interactive observations. Do not force all modalities into one universal latent space.

## 4. Proposed foundational principle

The candidate principle is:

> **Intelligence is the evidence-governed construction and adaptive execution of task-specific computational processes over plural, grounded representations and predictive models, with learning that improves the representations, models, procedures, and strategies used in future tasks.**

The computational unit is not a relation, neuron, token, agent, or operator in isolation. It is a **typed, task-scoped mechanism execution** that transforms an explicitly identified part of the task state under declared semantics and constraints.

Relations, continuous dynamics, learned latent transformations, exact algorithms, simulators, and programs can all participate in such a mechanism. None is assumed to be universally sufficient.

## 5. Task-scoped adaptive computational fabric

For each task \(q\), the system constructs a temporary computational assembly:

\[
\mathcal{C}_q = (\mathcal{V}_q,\mathcal{E}_q,\mathcal{I}_q,\mathcal{B}_q)
\]

where:

- \(\mathcal{V}_q\) contains admitted mechanism instances and task artifacts;
- \(\mathcal{E}_q\) describes typed data dependencies and control dependencies;
- \(\mathcal{I}_q\) contains invariants, evidence requirements, and verification obligations;
- \(\mathcal{B}_q\) contains resource, time, action, and risk budgets.

This graph is an executable task plan, not the system's entire knowledge representation and not a fixed team of agents.

The task assembly is built and revised as evidence changes. It can branch, execute independent mechanisms concurrently, request new evidence, change representation, synthesize a candidate procedure, or terminate with a partial result or abstention.

A conceptual transition is:

\[
(\Sigma_q^{t},\mathcal{C}_q^{t},E_q^{t})
\xrightarrow{\text{admitted mechanism}}
(\Sigma_q^{t+1},\mathcal{C}_q^{t+1},E_q^{t+1})
\]

where \(\Sigma_q\) is the task-local view of relevant state and \(E_q\) is the evidence and execution record. This notation is descriptive, not a claim of a proven universal law.

## 6. Two coupled but distinct learning horizons

### Online task adaptation

During a task, the system may revise hypotheses, update temporary beliefs, change the computation graph, select another method, or acquire evidence. Persistent model changes are not automatic.

### Long-term capability development

Across tasks, the system may propose updates to representations, world models, concepts, procedures, memory organization, and strategy policies. Each update is isolated, evaluated against held-out and regression evidence, versioned, and either promoted or rejected.

The distinction prevents one uncertain task result from silently rewriting the entire intelligence.

## 7. Five initial research hypotheses

- **H1 — Adaptive computation:** Under matched resources, a system that constructs task-specific computational assemblies will outperform strong fixed-composition baselines on a diverse set of tasks, without unacceptable coordination overhead.
- **H2 — Representation pluralism:** A system that can preserve and use native structured, continuous, probabilistic, temporal, and program representations will generalize better than one forced into a single representation on tasks requiring materially different semantics.
- **H3 — Predictive grounding:** Action-conditioned predictive models, calibrated uncertainty, and selective information acquisition will improve planning and error correction in unfamiliar environments.
- **H4 — Procedure acquisition:** Learning and validating reusable procedures will improve transfer to new tasks that share underlying structure.
- **H5 — Metacognitive allocation:** A controller that learns when to deepen, branch, verify, retrieve, experiment, ask, or stop will improve the quality/resource frontier over fixed compute allocation.

All five are falsifiable. Failure of an ablation or baseline comparison should lead to removing or simplifying the corresponding mechanism.

## 8. What is deliberately not assumed

- No claim that this is a new scientific paradigm.
- No claim that relational, neural, dynamical, world-model, or programmatic systems are five independent ontological substrates.
- No universal scalar loss or confidence score.
- No mandatory LLM, autoregressive token loop, language-based chain of thought, or external agent framework.
- No unrestricted self-modification.
- No assumption that larger memory or more compute automatically creates general intelligence.
- No claim of AGI before broad, independent, long-horizon evaluation.

## 9. Architectural selection rule

A mechanism is included only when it has:

1. a distinct semantic responsibility;
2. a clear representation and transformation contract;
3. an independent evaluation method;
4. a measurable benefit over a simpler alternative;
5. acceptable resource, integration, security, and maintenance costs.

A mechanism that fails these tests may be merged, replaced, deferred, or removed. The architecture is not rewarded for having more components.
