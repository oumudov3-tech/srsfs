# 08 — Complete System Architecture and Runtime

**Status:** Proposed integrated architecture; design-only.  
**Authority:** Integrates documents 01–07. This document defines system-wide boundaries and execution semantics.

## 1. System definition

The system is a continuously learnable, evidence-governed intelligence runtime. It receives observations and requests, constructs task-local state, chooses and composes computational mechanisms, predicts and tests consequences, communicates results, and may propose persistent capability updates.

Its central computational object remains the task-scoped adaptive computation from document 01. The architecture is not a fixed chain of cognitive modules. The layers below define ownership and service boundaries, not a mandatory order of thought.

## 2. Logical planes

### A. Interaction and input plane
Accepts text, structured data, code, images, audio, video, sensor streams, environment events, and authorized action feedback. It preserves source material and acquisition metadata.

### B. Evidence and identity plane
Owns immutable evidence records, source attribution, timestamps, modality metadata, rights, identity hypotheses, lineage, and deletion/retention obligations. It never decides that an interpretation is true merely because a parser produced it.

### C. Representation and model plane
Maintains modality-native representations, object/event structures, temporal state, probabilistic beliefs, symbolic/formal objects, causal hypotheses, programs, and predictive models. It provides explicit typed bridges between them.

### D. Cognitive execution plane
Builds and executes task-specific computational graphs. It includes retrieval, deduction, induction, abduction, analogy, numerical computation, search, simulation, planning, synthesis, and claim-specific verification as selectable mechanisms.

### E. Metacognitive control plane
Monitors task progress, model validity, uncertainty, resource consumption, method reliability, conflicts, and stopping conditions. It selects the next admissible computation; it does not certify its own output.

### F. Agency and interaction plane
Maintains authorized goals, evaluates possible actions, obtains approvals where required, executes through constrained interfaces, observes outcomes, and updates task state.

### G. Learning and memory plane
Stores episodes, concepts, procedures, skills, models, and meta-knowledge. It distinguishes temporary task adaptation from persistent updates and governs consolidation, regression checks, promotion, and rollback.

### H. Assurance and governance plane
Enforces permissions, safety constraints, trusted bootstrap rules, independent evaluation, audit integrity, data rights, and update authorization. It has veto power over execution and promotion.

### I. Runtime and infrastructure plane
Schedules CPU/GPU/distributed jobs, manages memory tiers, data locality, checkpoints, transactions, fault recovery, and resource accounting.

These planes communicate through typed artifacts and versioned contracts. No plane may silently reinterpret another plane's evidence or permissions.

## 3. Runtime lifecycle

A task begins by creating a task contract:
- requested outcome and success predicate;
- requester and authority;
- input evidence and provenance;
- assumptions, constraints, and risk class;
- allowed actions and prohibited outcomes;
- evidence standard and evaluator;
- deadline, resource budget, cancellation policy.

The runtime then creates a task workspace referencing relevant long-term artifacts. Input interpretation produces candidate meanings and uncertainties. The controller proposes eligible mechanisms and a dependency/control graph. Mechanisms execute on snapshots and return typed results. Claim-specific evaluators assess critical results. New evidence may revise the workspace and graph. The system may answer, act, request clarification, provide a qualified partial result, or abstain.

This is an event-driven execution model, not a mandatory sequence. A task may start with retrieval, perception, a proof checker, a simulator, or a direct response.

## 4. Core artifact types

Every persistent or task-local artifact has:
- globally unique identifier and schema version;
- semantic type and declared denotation;
- owner and access policy;
- source/evidence lineage;
- creation time and validity interval where applicable;
- model/mechanism version;
- epistemic status;
- uncertainty and known limitations;
- dependency references;
- lifecycle state: candidate, admitted, superseded, rejected, expired, or deleted/tombstoned.

An artifact's schema validity does not establish its truth. An artifact's provenance does not establish its accuracy. These are separate properties.

## 5. Task state and execution events

Task state is a versioned projection over evidence and artifacts, not a monolithic mutable global memory. Each execution event records:
- task and snapshot IDs;
- mechanism and version;
- input artifact versions;
- resource reservation and actual usage;
- proposed state delta;
- output artifacts and claim statuses;
- validation results;
- effects and side effects;
- completion, failure, cancellation, or timeout status.

A mechanism cannot write arbitrary global state. It emits a proposed delta to the owner of the target artifact. Commit requires version checks and applicable validation gates.

## 6. Control policy

The metacognitive controller selects among:
- retrieve or request missing evidence;
- build or revise a representation;
- invoke a specialized mechanism;
- execute alternative candidates;
- deepen or stop iterative computation;
- simulate or plan;
- ask the user or authorized operator;
- perform a permitted reversible action;
- verify a claim;
- return a partial result or abstain.

Hard eligibility constraints are evaluated before utility. Safety, rights, permissions, and resource ceilings cannot be overridden by a high predicted score.

## 7. Completion semantics

A task can finish as:
- **VERIFIED:** required claims passed their declared evaluators;
- **SUPPORTED:** evidence supports the result, but formal proof or direct confirmation is unavailable;
- **PARTIAL:** only a subset of requested outcomes is supported;
- **UNRESOLVED:** competing hypotheses remain;
- **NEEDS_INPUT:** clarification, permission, or evidence is required;
- **ABSTAINED:** the system cannot responsibly provide the requested result;
- **FAILED/CANCELLED:** execution did not complete.

The user-facing explanation must not upgrade these statuses. It must state the scope and relevant limitations.

## 8. Minimal trusted bootstrap

A minimal trusted bootstrap is required before learned mechanisms can operate. Its initial responsibilities are deliberately narrow:
1. parse and validate artifact envelopes;
2. enforce identity, access, and permission checks;
3. create isolated task snapshots;
4. schedule bounded jobs;
5. enforce sandbox and effect policies;
6. maintain transaction and audit records;
7. invoke trusted verification interfaces;
8. preserve protected configuration and recovery points.

The bootstrap is not assumed to be infallible. Hardware, firmware, operating system, compilers, cryptographic primitives, and external evaluators are explicit trust assumptions. The bootstrap is versioned, tested, and protected from ordinary learning updates.

## 9. Architectural invariants

- Evidence and interpretation are distinct.
- Predictions and simulations are not observations.
- Correlation is not causation.
- Candidate generation is not verification.
- Similarity is not identity.
- Memory retrieval is not truth.
- A task-local update is not automatically a durable update.
- A capability claim requires an appropriate evaluation.
- Permissions and safety constraints dominate optimization.
- Resource usage and failure are recorded.
- A failed speculative branch cannot mutate trusted global state.

## 10. End-to-end trace: unfamiliar mechanical problem

Given a request to diagnose why an unfamiliar mechanism intermittently stops:
1. Input plane preserves the video, sound, sensor readings, and operator description as separate evidence.
2. Perception proposes component identities and event intervals, with confidence and unresolved ambiguity.
3. Temporal representation aligns the events and measurements; it does not yet assert a cause.
4. Retrieval finds potentially relevant validated physical models and prior episodes, filtered by domain and provenance.
5. Abduction proposes several competing causes and their discriminating predictions.
6. A dynamics model predicts behavior under each candidate; uncertainty and validity limits are attached.
7. The controller identifies the cheapest safe measurement that distinguishes the leading hypotheses.
8. If authorized, the system requests or performs the measurement; otherwise it asks the operator.
9. New observations update the task-local beliefs. A causal conclusion is made only if the evidence and assumptions identify it.
10. A separate verifier checks units, calculations, model scope, and whether the recommended action violates constraints.
11. The system returns the supported diagnosis, alternatives, confidence limitations, and evidence trail.
12. A reusable diagnostic procedure is proposed only after multiple validated cases and held-out transfer tests.

This trace demonstrates how perception, reasoning, world models, action, verification, and learning cooperate without pretending that every task follows the same pipeline.

## 11. Remaining research risks

The integrated architecture is still a hypothesis. Its main risks are orchestration overhead, representation mismatch, evaluator dependence, persistent-learning interference, model validity under distribution shift, and the difficulty of defining trustworthy bootstrap boundaries. Each requires ablations and independent evaluation before implementation maturity is increased.
