# 21 — Critical Technical Audit Report

**Audit date:** 5 December 2026  
**Scope:** README + design documents 01–20 on `research/independent-cognitive-architecture`  
**Audit type:** Architecture consistency, completeness, implementability, runtime semantics, assurance, and research maturity  
**Result:** **NO-GO for full-system implementation; CONDITIONAL GO for formal redesign and a bounded demonstrator**  
**Code/runtime verification:** Not applicable — the branch is documentation-only.

---

## 1. Executive verdict

The 20-document package has a coherent high-level direction: plural representations, task-scoped adaptive computation, predictive grounding, distinct learning horizons, explicit authority, and independent assurance. The documents consistently reject the idea that a single language model, knowledge graph, fixed reasoning pipeline, or external-agent router is sufficient.

However, the package is **not yet a complete executable AI architecture**. It currently specifies many desired capabilities and service boundaries, but leaves the central cognitive computation insufficiently operational. In particular, it does not define how the initial system constructs a task computation, how it learns to select and compose mechanisms, or what learned computational substrate supplies its generalization and abstraction abilities.

The package is therefore best described as an **integrated cognitive-system architecture proposal**, not yet as a fully specified cognitive engine. It is appropriate to continue design work and build isolated infrastructure prototypes. It is not appropriate to claim that the present documents are sufficient to implement the intended general-purpose intelligence.

### Readiness assessment

| Area | Audit result | Reason |
|---|---|---|
| Foundational direction | PASS | Core principles are consistent and appropriately falsifiable |
| Representation and evidence model | PARTIAL | Good distinctions, but cross-representation identity and semantic governance are incomplete |
| Adaptive cognition | BLOCKED | The central graph-construction and method-selection mechanism is not operationally defined |
| Learned cognitive substrate | BLOCKED | Neural/learned foundation, training path, and grounding interface are unspecified |
| Runtime semantics | BLOCKED | Notation, graph semantics, state/status model, and commit semantics need normalization |
| Memory and continual learning | PARTIAL | Memory roles are described; write, consolidation, model-update, and deletion lifecycles are incomplete |
| Goals and agency | PARTIAL | Authority is separated from reasoning, but multi-goal and multi-authority arbitration remains open |
| Perception and world models | PARTIAL | Capability families and evaluation aims are identified; interoperable model/state contracts are incomplete |
| Safety and assurance | PARTIAL | Correct separation principle; independence and trust assumptions are not executable yet |
| Distributed infrastructure | PARTIAL | Deployment domains are identified; concrete consistency, placement, and workload contracts remain open |
| Evaluation plan | PARTIAL | Useful categories and ablations; no sufficiently operational acceptance protocol or thresholds |
| Research maturity | PARTIAL | Relevant directions are cited; the synthesis is explicitly non-systematic |

---

## 2. Audit method and repository state

The audit re-read the README and all 20 Markdown design documents on the named research branch, then checked the branch comparison against `main`.

Repository facts at audit time:
- The branch contains the README and 20 numbered design documents.
- The branch is separate from `main`; it is 24 commits ahead and 0 behind at the comparison check.
- The branch comparison reports 21 changed files relative to `main`.
- No source code, executable runtime, test suite, model weights, training run, or benchmark result is present or claimed.
- The `main` branch was not modified or merged by this audit.

The findings below are architectural judgments based on the documents, not test results from a running system.

---

## 3. Blocker findings

These findings prevent approval of the full design for implementation. They should be resolved before expanding the component catalogue.

### B-01 — The adaptive cognitive bootstrap is not specified

**Affected documents:** 01 §§4–7; 03 §§3–6, 11; 06 §§1–3; 08 §§2–6; 18 §§4–5; 19 §§1–7.

The architecture says the system constructs a task-specific computation graph, selects mechanisms, revises representations, and decides which thought operation to perform next. But it does not define the initial algorithm that performs those decisions.

Unspecified items include:
- how a natural-language or non-linguistic request becomes a set of candidate task formulations;
- how candidate mechanisms are found and enumerated;
- how their contracts are matched to the task;
- how a valid graph is synthesized from dependencies and control conditions;
- how competing methods are compared without a universal scalar;
- how method reliability is estimated before the system has accumulated experience;
- how the controller learns from outcomes without optimizing a flawed evaluator;
- how the controller behaves when it cannot construct a useful graph.

This creates a bootstrap circularity: adaptive cognition is supposed to learn how to select and compose mechanisms, but an initial mechanism must already perform enough selection and composition to run the learning process.

**Required correction:**
1. Define a deliberately small trusted bootstrap controller.
2. Define a bounded initial mechanism inventory and a deterministic admissibility procedure.
3. Define the initial candidate-generation and graph-construction algorithm.
4. Define how the learned metacognitive policy is initialized, trained, calibrated, and replaced.
5. Define fallback behavior when the learned controller is uncertain, out of domain, or unavailable.
6. Separate hard safety/permission rules from learned method selection.

The bootstrap may be limited and partly hand-engineered. That is not a flaw if it is explicit, testable, and not falsely described as the intelligence itself.

**Acceptance condition:** for a fixed benchmark set, an independent implementation can construct and execute bounded task graphs from the published rules, report why each mechanism was admitted or rejected, and terminate safely under uncertainty and budget exhaustion.

### B-02 — The learned cognitive substrate is missing

**Affected documents:** 01 §§1, 4, 8; 02 §§3, 6; 04 §§2–4; 09; 12; 13; 19.

The project rejects a mandatory LLM, but does not specify what learned model families actually provide perception, abstraction, representation learning, temporal continuity, language competence, predictive generalization, and reusable pattern discovery.

Listing possible objectives — masked prediction, latent prediction, contrastive learning, imitation, reinforcement learning, and system identification — does not define a model architecture or training system.

The design does not yet decide:
- whether modality-specific encoders are trained from scratch, adapted from pretrained models, or combined;
- which learned models provide latent state, temporal memory, predictive dynamics, object/event representations, and policy proposals;
- how learned latent states are connected to typed symbolic/formal artifacts;
- what training data and curriculum establish initial capabilities;
- how learning objectives are selected and balanced;
- how model scale, parameter sharing, specialization, and modularity are handled;
- what the minimum learned substrate is for the first demonstrator.

Without this layer, the proposed system risks becoming a scheduler around symbolic solvers and external models rather than the distinct learning intelligence described by the mission.

**Required correction:** specify a model-family architecture rather than forcing one universal neural model. At minimum define:
- modality-native representation learners;
- temporal/state-transition predictors;
- task-conditioned learned proposal or policy mechanisms;
- optional language model interfaces;
- model registry, versioning, and calibration;
- training objectives, data contracts, and evaluation for every family;
- exact semantic bridge contracts between learned and formal representations.

The project may choose to use pretrained components where practical. It must still define which capabilities are delegated, which are learned in-project, and what evidence is needed before a component is trusted.

**Acceptance condition:** the first demonstrator has a clear, reproducible learned subsystem with documented inputs, outputs, training objective, data, evaluation, and limitations. No general intelligence claim is implied.

### B-03 — The task-graph formalism is internally inconsistent and not yet executable

**Affected documents:** 01 §5; 03 §1; 08 §§3–5; 16 §§2–5; 20 §§2–14.

Three notations are used for the central task computation:
- Document 01: `C_q = (V_q, E_q, I_q, B_q)`
- Document 03: `C_q = (V_q, E_q, Contract_q, Budget_q)`
- Document 20: `G_Q = (N, D, C)`

The meanings and relationships between these sets are not formally unified. In document 01, `E_q` denotes graph edges, while `E_q^t` also denotes evidence. In document 02, `G_q` is the goal set, while document 20 uses `G_Q` for the graph. Document 20 also mixes invocation nodes and artifact nodes without formally specifying their distinct types.

The document called “Formal Task Execution Semantics” is still descriptive prose plus notation; it does not yet define a machine-checkable schema, transition relation, scheduler semantics, or graph execution model.

Also missing:
- whether the execution graph must be acyclic or may contain controlled loops;
- how event-triggered graph revisions are represented;
- how cycles, deadlocks, stale dependencies, and repeated subgraphs are handled;
- how retries, stochastic mechanisms, deterministic replay, and random seeds work;
- whether `COMMITTED` means committed to task-local state or durable global state;
- how data dependencies differ from control dependencies and effect dependencies;
- how parallel writes and partial outputs are merged.

**Required correction:** establish one canonical notation and formal contract:
- task object;
- mechanism invocation node;
- artifact node;
- typed data edge;
- control/guard edge;
- effect edge;
- snapshot and version;
- local task-state commit;
- durable capability/memory commit;
- cancellation and retry semantics;
- graph-revision and termination rules.

The system should explicitly permit bounded iterative computation without permitting unbounded graph growth.

**Acceptance condition:** a reference executor can consume a serialized task graph, validate it, schedule eligible nodes, resolve dependencies, commit task-local outputs, reject invalid state changes, cancel safely, and replay a trace deterministically where the selected mechanisms permit deterministic execution.

### B-04 — Epistemic, artifact, invocation, and task statuses are mixed

**Affected documents:** 02 §2; 06 §12; 08 §§4, 7, 12; 16 §4; 20 §§4–5, 11–12.

The documents correctly recognize that an observation, inference, prediction, simulation, proof, and real-world outcome are different. But the status vocabularies are distributed and overlap.

Examples:
- Document 06 lists `SUCCESS`, `PARTIAL`, `UNKNOWN`, `UNSUPPORTED`, `INVALID`, `REJECTED`, `TIMEOUT`, `CANCELLED`, `INCOMPLETE`, and `ERROR`.
- Document 08 lists task completion statuses such as `VERIFIED`, `SUPPORTED`, `PARTIAL`, `UNRESOLVED`, `NEEDS_INPUT`, `ABSTAINED`, and `FAILED/CANCELLED`.
- Document 20 adds invocation states such as `PROPOSED`, `READY`, `RUNNING`, `RESULT_PENDING`, `VALIDATING`, `COMMITTED`, and `QUARANTINED`.
- Document 16 defines epistemic, support, temporal, and execution dimensions.

These can coexist, but their relationship is not defined. “Verified” is not the same kind of state as “committed”; “prediction” is not the same kind of state as “partial”; “rejected” may refer to an execution, artifact, claim, or goal.

**Required correction:** define four orthogonal state dimensions:
1. **Epistemic class:** observation, report, inference, hypothesis, prediction, simulation, causal estimate, proof object, measured outcome.
2. **Claim support:** unsupported, candidate, supported, independently checked within scope, contradicted, unresolved.
3. **Artifact lifecycle:** candidate, admitted, active, superseded, expired, quarantined, deleted/tombstoned.
4. **Execution/task lifecycle:** proposed, admitted, blocked, ready, running, validating, committed, partial, failed, timed out, cancelling, cancelled, completed, abstained.

Define which combinations are valid and how task completion is computed from them.

**Acceptance condition:** every example trace in documents 08 and 16 can be represented without overloading one status field or silently promoting a claim.

### B-05 — Evaluator independence is asserted but not technically achieved

**Affected documents:** 01 §§2, 7, 9; 03 §8; 06 §§5–7; 08 §§2, 8; 12 §5; 15 §4; 16 §§2–3, 9.

The design repeatedly requires independent verification. However, a separate service boundary alone does not establish independence. The generator and verifier might share model weights, training data, assumptions, code, a compiler, a compromised runtime, or a flawed specification.

The current design does not define:
- what “independent” means for each claim type;
- how correlated failure is measured;
- which trusted checkers are part of the bootstrap;
- when an external oracle or human reviewer is mandatory;
- how a verifier is selected and versioned;
- what happens when no trustworthy verifier exists;
- how sealed evaluation data are protected from training and controller adaptation.

**Required correction:** define assurance levels and independence classes:
- deterministic local checks;
- independent implementation or solver;
- held-out empirical evaluation;
- external instrument/environment confirmation;
- qualified human or institutional review for high-impact decisions.

Record shared dependencies and failure correlations. If an appropriate verifier is unavailable, downgrade the claim or block the consequential action; never label it independently checked.

**Acceptance condition:** fault-injection tests demonstrate that a candidate generator cannot edit its evaluator, promote its own claim, or bypass the required assurance level. Correlated failures are represented and reported.

---

## 4. Major findings

These do not invalidate the central direction, but they leave important parts of the system incomplete.

### M-01 — Cross-representation identity and semantic consistency need an owner

**Affected documents:** 02 §§3–8; 08 §2; 09 §§4–7; 16 §3.

The system describes multiple representations and bridges, but it does not define the canonical identity/consistency service that reconciles an entity or event across vision, audio, language, spatial state, temporal state, and symbolic facts. Document 08 assigns identity to the evidence/identity plane; document 09 implements perception-side identity hypotheses; document 16 assigns perceptual interpretations to the representation service.

**Correction:** define identity resolution as a versioned hypothesis service, not a forced universal ID. Specify entity scopes, aliasing, split/merge decisions, temporal identity, source-specific identifiers, confidence, and downstream invalidation. Assign one authoritative owner for identity hypotheses and their adjudication.

### M-02 — Predictive model portfolio has no common model-management contract

**Affected documents:** 04 §§2–12; 05 §6; 08 §2; 09; 16.

The model families are listed, but they lack a shared registry interface for validity domain, state abstraction, input/output semantics, horizon, action space, calibration, update provenance, and model disagreement. There is also no specified model-selection algorithm when two models predict different outcomes.

**Correction:** define a model card and runtime contract per model; require explicit state/action schemas, calibrated validity range, uncertainty output, dependencies, version, and prospective performance. Model selection must be task-specific and explain why a model is admissible. A model outside its validity domain cannot support a high-confidence plan.

### M-03 — Long-term memory has categories but incomplete lifecycle semantics

**Affected documents:** 05 §§2, 6–9; 12 §§5–8; 15 §6; 17 §4.

Episodic, semantic, procedural, model, and meta-memory roles are useful. But the system does not define exact write triggers, consolidation scheduling, conflict resolution, memory decay/retention, memory quotas, deletion propagation into trained weights, or how a retrieval result is converted into a validated skill.

**Correction:** define separate read/write contracts for each memory class, with provenance, temporal validity, conflict policy, retention, deletion, and promotion rules. Keep raw experience, derived summaries, candidate abstractions, validated concepts, and trained parameters distinct. Document the limits of machine unlearning and the cases requiring retraining or retirement of a model version.

### M-04 — Continual learning is a governance outline, not a training algorithm

**Affected documents:** 05 §§1–10; 12 §§1–9; 18 §§4, 6.

The documents identify objectives and safety gates, but do not define per-model update algorithms, replay policy, adapter/parameter isolation, update frequency, learning-rate strategy, data sampling, drift detection, or attribution of regression to a particular update.

**Correction:** select a small number of learning algorithms for the first demonstrator and specify their objective, optimizer/update operator, data selection, freezing/isolation policy, validation split, regression tests, and rollback. Keep architecture evolution separate from parameter learning.

### M-05 — Multi-goal and multi-authority arbitration remains unresolved

**Affected documents:** 06 §3; 08 §§3, 6; 10 §§2–9; 18 §3.

Goals have authority and constraints, but multi-user conflicts, delegated authority, priority ties, emergency overrides, resource competition, and goal revocation are not fully resolved. Document 18 acknowledges multi-party and long-lived goal conflict as open.

**Correction:** define a non-overridable authority hierarchy, issuer identity, delegation scope, expiry, revocation, conflict resolution, and emergency policy. Separate inferred preference from explicit instruction. Require human resolution when two authorized principals issue incompatible consequential goals and policy does not determine precedence.

### M-06 — Long-lived operation is not reconciled with the task-scoped cognition model

**Affected documents:** 01 §§5–6; 05 §6; 06 §§1–4; 08 §3; 10; 18.

Tasks are scoped and bounded, but the mission also describes continuous learning, scheduled maintenance, changing environments, and persistent memory. No complete runtime contract exists for a continuously operating system with many concurrent tasks, background learning jobs, periodic model refresh, interruption, and resource contention.

**Correction:** define a persistent supervisor that manages task creation, task suspension/resumption, priorities, background consolidation, maintenance windows, and global budgets. The supervisor must not replace task-local reasoning; it manages task lifecycles and shared resource limits.

### M-07 — Safety and security need a concrete trusted-computing-base specification

**Affected documents:** 06 §§5–7; 10 §§6–9; 11; 14; 15; 16 §9.

The trust zones and threat list are appropriate, but no concrete identity provider, capability-token format, key lifecycle, sandbox boundary, secret isolation, policy evaluation point, signed artifact format, emergency-stop protocol, or trusted update path is specified.

**Correction:** before external actions or self-modification, define a minimal trusted computing base (TCB), threat model, key and identity lifecycle, sandbox guarantees, signed artifact chain, policy enforcement points, and incident response. Fail closed for high-impact actions and persistent trusted-runtime changes when assurance is unavailable.

### M-08 — Evaluation is too qualitative to govern an architecture this ambitious

**Affected documents:** 01 §7; 03 §§8, 13; 04 §12; 05 §10; 06 §13; 07 §§4–9; 09 §9; 12 §9; 18.

There are many useful evaluation dimensions, but not enough concrete protocols to decide whether a mechanism should be admitted or removed. Statements such as “improves transfer” or “outperforms under matched budgets” need defined tasks, sample counts, metrics, confidence intervals, data splits, and minimum effect sizes.

**Correction:** create a benchmark protocol with:
- task definitions and generated distributions;
- train/validation/sealed-test separation;
- contamination controls;
- strong family-specific baselines;
- fixed-compute and fixed-latency comparisons;
- ablation design;
- confidence intervals and statistical tests;
- minimum acceptable effect size;
- safety and regression non-inferiority bounds;
- pre-registered stopping/falsification rules.

No aggregate score may hide critical failures.

### M-09 — Distributed runtime is a workload taxonomy, not yet a cluster design

**Affected documents:** 06 §§8–9; 14 §§1–10; 18 §§4, 6.

CPU/GPU pools and storage tiers are sensible, but the architecture does not yet define the metadata database, artifact object model, scheduler interface, resource reservation protocol, consistency level, job queue semantics, data locality policy, cache invalidation, multi-node transaction boundary, or operational observability schema.

**Correction:** do not prematurely choose specific hardware quantities. First define reference workloads and then select concrete storage, scheduler, workflow, and distributed transaction technologies. Specify fault and recovery semantics before scaling.

### M-10 — Data and model governance are not end-to-end

**Affected documents:** 02 §2; 05 §8; 09 §2; 12 §3; 14 §4; 15 §6.

Data provenance and rights are mentioned, but no end-to-end policy explains how licensing, consent, sensitive-data access, dataset contamination, synthetic data, user corrections, model checkpoints, replay buffers, and deletion requests are managed across the full training pipeline.

**Correction:** define dataset/data-card schema, lineage from sample to model version, purpose and access control, retention, test-set isolation, correction workflows, and a deletion/unlearning feasibility classification.

### M-11 — Causal reasoning is conceptually careful but operationally thin

**Affected documents:** 02 §3.6; 03 §5; 04 §§7–10; 07 §1.3.

The system correctly separates prediction from causal identification. It does not specify the causal model language, estimand catalogue, identification algorithms, treatment of missing-not-at-random data, selection bias, measurement error, interference, or how a proposed intervention is evaluated before execution.

**Correction:** define an initial causal toolset and supported assumptions. Each causal result must identify its estimand, graph/model, assumptions, observational/interventional evidence, sensitivity analysis, and scope. Unsupported causal tasks must return non-identifiability rather than a forced answer.

### M-12 — Action planning has no general risk-sensitive execution contract

**Affected documents:** 04 §8; 10 §§6–9; 11; 15 §5; 16 §7.

Actions are classified and checked by a gateway, but no general formal risk model or operating-domain contract connects uncertainty, severity, reversibility, action duration, monitoring frequency, and safe fallback.

**Correction:** define action-specific operating domains, runtime safety constraints, observation requirements, stop conditions, recovery limits, and required independent checks. Physical and laboratory actions need domain-specific safety cases; generic software safety rules are insufficient.

---

## 5. Minor consistency and terminology findings

### N-01 — Canonical task graph notation

Use one symbol and one typed schema. Recommended distinction:
- `Q`: task;
- `W_Q`: task workspace;
- `G_Q`: task computation graph;
- `N_Q`: invocation/artifact nodes;
- `D_Q`: data dependencies;
- `C_Q`: control guards;
- `X_Q`: declared effects;
- `B_Q`: multidimensional budget;
- `EVID_Q`: evidence references.

Do not reuse `E` for both graph edges and evidence or `G` for both goals and graph.

### N-02 — Separate graph node types

Document 03 describes nodes as mechanisms; document 20 says nodes include mechanism invocations and artifact nodes. Define at least `MechanismInvocation` and `ArtifactReference` as distinct node variants. A mechanism node should consume and emit typed artifact references.

### N-03 — Clarify local commit versus durable promotion

Reserve `COMMITTED` for a transaction that commits a state delta to a specified owner and scope. A task-local output commit must not imply long-term capability promotion. Persistent model/skill promotion is a separate lifecycle.

### N-04 — Normalize timeout and cancellation

Use one canonical enum spelling and semantics (for example `TIMED_OUT` and `CANCELLED`). Define cancellation-requested separately from cancellation-completed, because an in-flight external effect may still need reconciliation.

### N-05 — Clarify verifier placement

A verifier is an executable mechanism that returns a scoped validation result. The assurance service selects or authorizes the verifier, evaluates its independence/risk class, and owns the verification record. The candidate generator does neither.

### N-06 — Clarify fixed service boundaries versus adaptive thought

The nine planes in document 08 do not contradict the rejection of a fixed cognitive pipeline, because the document says planes are ownership boundaries. Make that distinction explicit in the glossary: fixed service ownership, adaptive per-task computation.

### N-07 — Rename or strengthen document 20

The current document is an operational semantics proposal, not yet formal execution semantics in a mathematical or machine-verifiable sense. Either rename it “Task Execution Model — Draft” or add actual algebraic data types, schemas, transition rules, invariants, and a reference interpreter.

### N-08 — Separate epistemic class from proof artifact

A proof should be represented as a proof artifact with a checker and assumptions; the proposition it supports has its own claim status. A proof object does not make all real-world premises true.

---

## 6. Real implementability assessment

The following classification concerns engineering maturity, not whether a research idea is interesting.

| Capability | Implementability assessment | Conditions / limits |
|---|---|---|
| Immutable evidence store, provenance, artifact IDs | High | Standard storage, hashing, metadata, and access-control engineering |
| Typed mechanism contracts and bounded task executor | High | Requires formal schemas and clear local commit semantics |
| Exact solvers, symbolic algebra, SAT/SMT, numerical tools | High | Domain-specific correctness and resource bounds |
| Versioned memory indexes and retrieval | High | Retrieval must preserve provenance and temporal validity |
| Isolated candidate execution and rollback | High | Depends on a carefully designed sandbox and deployment pipeline |
| Modality-specific encoders for established tasks | High to medium | Quality depends on data, model choice, and task domain |
| Task-specific graph construction | Medium | Requires the bootstrap controller and bounded mechanism search |
| Metacognitive allocation of compute/methods | Medium / research | Must prove prospective benefit after controller overhead |
| Cross-modal identity and semantic alignment | Medium / research | Open-set identity and distribution shift remain difficult |
| Continual learning without damaging prior capability | Research-intensive | No universal method eliminates forgetting for all models/tasks |
| General-purpose causal discovery | Research-intensive | Identifiability assumptions and interventions remain decisive |
| Transferable concept and skill discovery | Research-intensive | Must demonstrate out-of-distribution and compositional transfer |
| General new-algorithm synthesis | Research-intensive | Feasible in bounded formal domains; not open-ended in general |
| General multimodal world model | Research-intensive | Must validate planning, long horizons, and real-world mismatch |
| Trustworthy autonomous architecture self-modification | High risk / unresolved | Finite tests cannot guarantee unbounded semantic improvement |
| General intelligence from the integrated architecture | Unproven | Requires broad independent empirical evidence; no current design document proves it |

### Overall feasibility judgement

A bounded hybrid system implementing evidence management, typed computation, exact reasoning, selected learned models, memory, and controlled actions is a realistic engineering programme.

The full aspiration — a system that discovers broadly reusable abstractions, learns new computational methods, performs general causal reasoning, continuously improves across domains, and safely evolves its own architecture — remains a research programme. The documents must not describe those outcomes as guaranteed consequences of combining existing components.

Large server/cluster resources support scale and parallelism, but do not remove algorithmic search complexity, data quality constraints, representation mismatch, evaluator bias, or continual-learning limitations.

---

## 7. Required corrective decisions before implementation approval

Resolve these decisions in order:

1. **Choose the bootstrap boundary.** Specify what is fixed and trusted, what is learned, and what can be changed.
2. **Specify the learned cognitive foundation.** Define the first model families and how they exchange typed state with the cognitive engine.
3. **Formalize task execution.** Unify graph notation, node types, state transitions, local commits, persistent promotion, graph revision, and cancellation.
4. **Normalize status and claim semantics.** Separate epistemic class, support, artifact lifecycle, invocation lifecycle, and task completion.
5. **Specify identity and model contracts.** Define entity hypotheses, semantic bridges, model domains, uncertainty, and model selection.
6. **Specify memory and continual updates.** Define write, retrieval, consolidation, promotion, regression, deletion, and rollback.
7. **Complete authority and assurance.** Define goal precedence, capability scopes, evaluator independence, and safety case levels.
8. **Make evaluation executable.** Define a sealed benchmark protocol with baselines, metrics, thresholds, and ablations.
9. **Profile before cluster sizing.** Define reference workloads, then choose storage/scheduler/compute topology.

Do not add more named subsystems until these foundational decisions are resolved.

---

## 8. Recommended bounded demonstrator

The first implementation should test the central thesis rather than attempt all modalities and all forms of intelligence.

### Environment
A deterministic but partially observable synthetic environment with:
- entities and relations;
- temporal events and hidden dynamics;
- measurable constraints;
- several competing causal hypotheses;
- a limited set of safe, reversible actions;
- tasks with known correct answers and independently checkable outcomes.

### Mechanisms
Start with a deliberately small set:
- typed state/evidence construction;
- exact symbolic and numerical solver;
- bounded search/planner;
- simple learned predictor;
- hypothesis generator;
- mechanism selector;
- independent evaluator;
- memory retrieval and candidate-skill extraction.

### Required behaviors
The system must:
1. construct multiple task formulations when the request is ambiguous;
2. select different methods for genuinely different task families;
3. build and revise a computation graph;
4. track evidence, hypotheses, predictions, and simulations separately;
5. identify when a model is out of domain;
6. use a counterexample to revise a method or representation;
7. stop, ask, or abstain under inadequate evidence;
8. preserve old validated skills after a candidate learning update;
9. obey hard resource and permission budgets.

### Comparisons
Compare:
- one fixed pipeline;
- one best single mechanism;
- adaptive graph construction without learned selection;
- learned selection without representation revision;
- full bounded demonstrator.

Use matched compute, time, and data. Include adversarial tasks and tasks where the simplest baseline should win.

### Demonstrator exit condition
Adaptive computation must produce a statistically defensible quality/resource improvement on predeclared task families without unacceptable regression, safety failure, or verification overhead. Otherwise simplify the architecture and retain only mechanisms with measured benefit.

---

## 9. Audit conclusion

The current 20-document package is **conceptually coherent but technically incomplete**. Its strongest idea is still worth testing: construct and revise a task-specific computational process over multiple grounded representations rather than force all cognition into one fixed substrate or sequence.

The most urgent correction is not adding another ten components. It is defining the initial cognitive bootstrap, the learned model substrate, and the formal execution semantics that make adaptive computation real.

**Final decision:**
- **GO:** continue specification and build a narrow infrastructure/cognitive-kernel prototype after B-01 through B-04 are resolved.
- **NO-GO:** implement or advertise the whole general-purpose AI as a complete working architecture at the present maturity.
- **NO MERGE:** keep this audit and proposed corrections on the research branch until the blockers are resolved and independently reviewed.


---

## 10. Cross-environment audit addendum

**Additional scope:** documents 22–24, covering ships, underwater vehicles, Mars rovers, spacecraft, underground tunnels, cars, computer/digital environments, fighter aircraft, forests, and remote islands.

The scenario review confirms that the shared cognitive principles can be applied across all ten environments, but the original documents did not define environment/operating-domain profiles in sufficient detail.

### Additional findings

- **ENV-B01 — Environment profile inference is missing from the original core.** The core must represent medium, dynamics, geometry, sensors, localization, communication, resources, hazards, agents, authority, operating limits, and fallback. The new document 23 specifies a candidate profile contract.
- **ENV-B02 — Environment transitions are not sufficiently represented.** A vehicle entering a tunnel, a robot losing localization, or a spacecraft entering fault-protection mode must invalidate stale assumptions and force a bounded re-evaluation. Document 23 adds profile-transition handling.
- **ENV-B03 — No universal safe fallback exists.** “Stop” is not a valid universal response across ships, underwater vehicles, spacecraft, aircraft, computers, and isolated communities. Document 23 requires prevalidated environment/platform-specific fallback behavior.
- **ENV-B04 — Different control timescales must be separated.** Fast stabilization and actuation cannot wait for deliberative general cognition. Document 23 separates fast platform control, tactical/context control, mission-level cognition, and learning/development.
- **ENV-B05 — Environmental testing was not defined.** Documents 22 and 24 add synthetic scenario prompts, fault injections, metrics, baselines, and staged evaluation levels.

### Tabletop coverage conclusion

The ten environments were evaluated against the written specification only. Each received **PARTIAL** coverage, not PASS. The computer/digital environment has comparatively stronger coverage because sandboxing, least privilege, provenance, audit, and rollback are already described, but its host-state reasoning contract is still incomplete.

No physical operation was executed. No autonomous driving, ship navigation, underwater mission, Mars route, spacecraft command, tunnel exploration, aircraft control, wildfire response, or island infrastructure action was tested.

### Addendum decision

The environment-profile extension is accepted as a design proposal. It does not close the original blockers B-01 through B-05 and does not establish operational safety. Full implementation remains **NO-GO**. The next test milestone is a deterministic simulator-based demonstrator that combines at least two materially different environments and tests profile switching, state uncertainty, authority, and fallback under injected faults.


## 11. Additional review — 30 randomized-style domain questions

Document 25 adds 30 varied prompts across the ten target environments. The prompts deliberately include simple calculation, scientific inference, sensor disagreement, route/resource planning, maintenance diagnosis, software security, human-machine interaction, ambiguous instructions, and conflicting local priorities.

This expanded question set adds one important design criterion: **the cognitive engine must choose the least-complex sufficient method**. It should not invoke the full world-model/simulation/planning stack for a basic arithmetic question, but it must deepen analysis when uncertain evidence, high consequence, or coupled constraints require it.

The 30 cases are hand-authored scenario prompts and expected-behavior specifications. They are not generated by an automated random sampler and have not been answered by a running model. Each case has an intended method family, expected answer properties, and failure traps.

The questions should become a seed corpus for an automated generator that randomizes values, sensor failures, stale memories, authority changes, environmental transitions, and model mismatch. Sealed variations must be withheld from model and controller tuning.

**Updated audit judgement:** the new question bank improves scenario coverage, but does not change the implementation decision. The adaptive cognitive bootstrap and learned cognitive substrate remain blockers; no empirical environment capability has been established.
