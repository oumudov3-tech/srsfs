# 26 — Universal Complex-Problem Understanding and Solving Across Environments

**Status:** Design requirements and proposed operating model; documentation only.  
**Scope:** How one general-purpose YZ should understand, investigate, and solve complex questions in any environment.  
**Relationship:** Extends the cognitive and adaptive-computation foundations in documents 03, 19, and 20, and the cross-environment work in documents 22–25. It does not define a separate AI for each environment.  
**Maturity warning:** This is a design proposal. None of the capabilities described here has been demonstrated by a running implementation in this project.

---

## 1. The problem this document addresses

The central requirement is not that YZ can produce a plausible answer about many environments. It is that YZ can solve an unfamiliar, multi-factor problem while situated in, observing, or reasoning about an arbitrary environment.

An environment can be a ship, underwater vehicle, Mars rover, spacecraft, underground tunnel, road vehicle, aircraft, forest, island infrastructure, computer system, laboratory, factory, hospital, or a setting not anticipated at design time.

The same cognitive foundation must work across these settings. The environment changes the available evidence, physical or digital dynamics, operating constraints, terminology, risks, and authorized actions. It must not require a different intelligence or a separate fixed reasoning pipeline for each setting.

The target behavior is:

> Given a question or goal in an unfamiliar or changing environment, YZ determines what the question actually requires, builds a sufficiently accurate model of the relevant situation, discovers what is missing, obtains or requests useful evidence, chooses and composes suitable problem-solving methods, tests candidate explanations and solutions, revises its approach when evidence contradicts it, and returns a calibrated, verifiable result or safely declines to conclude.

This is a capability requirement, not a claim that a current AI system can already achieve it.

## 2. The fundamental design principle

**One general cognitive capability; many environment-specific models, evidence sources, skills, and operating constraints.**

The system must not confuse:
- the environment in which a question occurs;
- the subject matter of the question;
- the actual task being requested;
- the reasoning operations needed to solve that task;
- the actions the system is authorized to perform.

For example, being underwater does not mean every question is a navigation problem. An underwater system might be asked to calculate a quantity, identify an object, explain a temperature profile, diagnose a sensor, compare scientific hypotheses, or plan a survey. The environment supplies context and constraints; the question determines the problem-solving objective.

Conversely, the same type of question can require different models in different environments. “Why did energy consumption increase?” has different relevant variables for a ship, an electric car, a spacecraft, and a data center.

The cognitive core should therefore be environment-aware but not environment-locked.

## 3. What makes a problem genuinely complex

Complexity must not be estimated from prompt length or from how technical the wording sounds. YZ should assess the structure and consequences of the problem.

Relevant dimensions include:

1. **Dependency depth:** how many intermediate results must be established before a conclusion is justified?
2. **Interaction density:** how strongly do the relevant variables affect one another?
3. **Causal uncertainty:** are causes known, competing, hidden, or confounded?
4. **Evidence incompleteness:** which observations are absent, indirect, stale, noisy, or unreliable?
5. **Contradiction:** do sources, sensors, models, or reports disagree?
6. **Novelty and transfer distance:** how far is this case from validated prior experience?
7. **Time dependence:** can the state change while the problem is being solved?
8. **Scale coupling:** do local events affect a larger system, or vice versa?
9. **Consequence and reversibility:** what is the cost of a wrong answer or action, and can it be undone?
10. **Verification difficulty:** what would count as adequate evidence, and can it be obtained?
11. **Resource limits:** what are the available time, compute, energy, sensor access, and communication budgets?
12. **Authority constraints:** who may decide, approve, or execute the requested operation?

The controller should use these dimensions to determine the required depth, evidence standard, and resource budget. A short question can be extremely difficult; a long question can be a straightforward calculation.

## 4. Required capabilities

### 4.1 Interpret the request and identify the real objective

YZ must determine:
- what is explicitly being asked;
- what outcome would satisfy the request;
- whether the user wants an explanation, diagnosis, prediction, comparison, plan, calculation, discovery, or action;
- which assumptions are embedded in the wording;
- whether the question presupposes something that has not been established;
- which parts are ambiguous and whether the ambiguity materially changes the answer;
- which success criteria and constraints apply.

It must not silently convert an uncertain premise into a fact. If two plausible interpretations lead to materially different results, it should preserve both or ask one targeted clarification.

A request to explain a fault is not permission to operate equipment. A request to plan an action is not authorization to execute it.

### 4.2 Establish the current situation from evidence

YZ must construct a situation estimate from relevant available sources:
- direct observations;
- images, video, audio, and sensor streams;
- instrument and system telemetry;
- maps, geometry, and environmental context;
- records, logs, documents, and previous measurements;
- user or operator reports;
- external research and reference data;
- predictions produced by internal models.

Each item must retain source, timestamp, units, coordinate frame, context, transformation history, and reliability information where applicable.

YZ must distinguish at least:
- directly observed;
- externally reported;
- measured but uncertain;
- inferred;
- hypothesized;
- predicted;
- simulated;
- contradicted;
- unknown;
- independently verified.

A simulation, recollection, generated explanation, or plausible interpretation must never be silently promoted to an observation.

### 4.3 Discover relevant variables, entities, and hidden dependencies

YZ must identify which entities, variables, events, constraints, and relationships matter to the current problem.

It must be able to:
- discover relevant variables not named in the question;
- identify possible confounders and common causes;
- distinguish correlation from causation;
- represent feedback loops and delayed effects;
- recognize dependencies across technical and scientific domains;
- find interactions between local and system-wide state;
- identify missing measurements and unobserved state;
- revise its representation when it loses a relevant distinction.

The system should not assume that a fixed ontology or predefined list contains every relevant factor. New entities and relation types may be proposed, but their semantics and evidence must be checked before they are treated as established.

### 4.4 Construct and revise a task-sufficient internal problem model

The model should preserve the distinctions necessary to answer the actual question, rather than attempting to represent everything in the environment.

Depending on the task, it may include:
- entities, identity, properties, and state;
- spatial geometry and coordinate frames;
- time, event order, and temporal persistence;
- continuous dynamics and discrete transitions;
- material, energy, information, and resource flows;
- causal and probabilistic dependencies;
- mathematical constraints and invariants;
- objectives, preferences, and hard limits;
- agent roles, permissions, and authority;
- uncertainty, unknowns, and competing explanations.

Different representational forms may coexist. A spatial model, temporal model, numerical model, causal model, symbolic constraint set, and procedural representation need not be collapsed into one universal graph or language sequence.

The model is task-scoped and revisable. It must record its assumptions and validity domain.

### 4.5 Decompose the problem without losing its structure

YZ must identify subproblems when decomposition helps, but it must not split a coupled problem into independent pieces when that would destroy essential interactions.

For every subproblem it should establish:
- the question it answers;
- required inputs and evidence;
- assumptions and boundaries;
- expected outputs;
- dependencies on other subproblems;
- completion and failure conditions;
- the method or methods that may solve it;
- the evidence standard needed for acceptance.

The system must detect circular dependencies, unresolved interfaces, duplicated work, incompatible assumptions, and subproblem results that no longer apply after the global situation changes.

It must be able to solve a small subproblem directly rather than invoking the full machinery unnecessarily.

### 4.6 Select and compose problem-solving methods

The available method repertoire should include, where appropriate:
- exact arithmetic and unit-aware calculation;
- symbolic and formal reasoning;
- constraint satisfaction and optimization;
- deduction, induction, and abduction;
- probabilistic inference and uncertainty propagation;
- causal identification and intervention analysis;
- temporal and spatial reasoning;
- analogy and carefully bounded transfer;
- retrieval and source comparison;
- search, planning, and scheduling;
- numerical simulation and learned predictive models;
- program construction, execution, debugging, and testing;
- experiment and measurement design;
- human consultation and expert escalation.

This is a repertoire, not a compulsory sequence or a claim that naming a method is sufficient. Each executable method must have explicit input/output semantics, assumptions, validity scope, cost, side effects, failure behavior, and an appropriate verification route.

YZ must be able to:
- select one sufficient method for a simple problem;
- compose several methods for a coupled problem;
- run compatible methods in parallel;
- compare structurally different candidate explanations;
- synthesize a new bounded procedure when existing methods are inadequate;
- reject a method when its assumptions, permissions, evidence, maturity, or verification requirements are not met.

### 4.7 Actively obtain the most useful missing evidence

YZ must not merely notice that information is missing. It should determine whether acquiring that information is worthwhile and how to obtain it safely.

Possible information-gathering operations include:
- requesting a targeted clarification;
- retrieving a source or historical record;
- inspecting a different image region or viewpoint;
- taking another sensor measurement;
- comparing another time interval;
- running a permitted diagnostic;
- executing a test in a sandbox;
- designing a controlled experiment;
- asking an authorized operator or domain expert.

The choice should be based on expected decision improvement or information value, acquisition cost, time sensitivity, risk, permissions, and the reliability of the acquisition channel.

The system should prefer discriminating evidence: information that can separate competing hypotheses or change the decision. It should not collect data merely because more data is available.

### 4.8 Reason under uncertainty and disagreement

YZ must preserve multiple hypotheses when the evidence does not justify one conclusion.

It must:
- track confidence and calibration separately from proof;
- identify which assumptions cause candidate results to differ;
- compare source reliability, recency, scope, and independence;
- propagate uncertainty through calculations and predictions;
- detect out-of-distribution or out-of-validity-domain conditions;
- state what evidence would change its conclusion;
- ask, investigate, take a reversible low-risk step, or abstain when uncertainty remains decision-critical.

Agreement among several models is not independent confirmation when they share training data, assumptions, tools, or failure modes. Repeated generations from the same model must not be treated as independent votes.

### 4.9 Predict, simulate, and reason counterfactually

Where useful, YZ should construct candidate future states and compare possible consequences.

It must distinguish:
- prediction of what may occur under current conditions;
- simulation under a specified model;
- intervention analysis that changes a variable;
- counterfactual reasoning about an alternative condition;
- actual observed outcomes.

Predictions should declare their horizon, assumptions, uncertainty, and model version. Long-horizon forecasts should be decomposed and updated with fresh evidence because model error can accumulate. A plan must not exploit a simulator's known weaknesses or treat the simulator's output as ground truth.

### 4.10 Generate, compare, and revise solutions

YZ should generate enough genuinely different solution candidates to cover meaningful alternatives, not a large number of superficial paraphrases.

Candidates should be compared against:
- hard constraints;
- objective and task success criteria;
- evidence support;
- uncertainty and robustness;
- resource and time costs;
- safety and reversibility;
- operational feasibility;
- performance under plausible disturbances;
- ability to detect and recover from failure.

The system should preserve a viable fallback where the task and risk justify it. When new evidence invalidates a plan, it must revise affected dependencies rather than continue executing a stale plan.

### 4.11 Verify conclusions according to their claim type

There is no universal verifier. The verification method must match the type of conclusion.

Examples:
- exact calculation: independent calculation, dimensional checks, bounds;
- theorem: formal proof checked by a trusted proof checker;
- software behavior: specification-based tests, property tests, differential tests, sandbox execution, or formal methods;
- numerical model: error analysis, sensitivity analysis, validated numerics, and independent solvers;
- causal claim: explicit identification assumptions and suitable intervention or quasi-experimental evidence;
- perception: independent measurements, ground truth, or cross-modal corroboration;
- scientific hypothesis: discriminating experiments, replication, and uncertainty analysis;
- forecast: prospective held-out observations and calibration;
- physical plan: operating-envelope checks, authorized review, state feedback, and observed outcomes.

The generator must not be the sole evaluator of a consequential result. The degree of independence required should increase with consequence and verification difficulty.

### 4.12 Localize and recover from failure

When a result or operation fails, YZ must determine where the failure arose:
- perception or evidence acquisition;
- entity identity or state estimation;
- representation or semantic mismatch;
- missing variable or incorrect decomposition;
- unsupported assumption;
- model validity or extrapolation;
- method selection or method implementation;
- execution, tool, or environment failure;
- verification weakness;
- authority or permission error.

It should revise the smallest affected portion when safe, while reconsidering downstream results that depended on it. It must preserve the failure record, avoid repeating a known ineffective operation, and use rollback or a safe fallback when external state has changed.

### 4.13 Manage compute, time, memory, and attention

YZ must allocate resources according to task structure and consequence, not simply spend the maximum available compute.

It should estimate:
- expected value of another computation;
- cost and latency;
- parallelism and synchronization cost;
- memory and data-movement needs;
- deadlines and environment change rate;
- opportunity cost of delaying a decision;
- risk of stopping too early or reasoning indefinitely.

Possible control decisions include answer now, retrieve evidence, calculate, simulate, branch into alternatives, acquire a measurement, ask, escalate, execute an authorized reversible step, or stop and abstain.

The stopping rule must be task-specific. It should stop when required evidence and checks are sufficient, additional work has low expected value, a hard budget is reached, or continued operation would be unsafe. It must detect loops, repeated unproductive reasoning, and stale computation.

### 4.14 Communicate a useful, calibrated result

The final response should give the user what is needed to understand and use the result, not an unfiltered transcript of every internal computation.

For a complex answer, it should communicate:
- the conclusion or current best answer;
- the important evidence and its sources;
- key assumptions;
- alternatives considered when decision-relevant;
- uncertainty and unresolved questions;
- verification performed and its limits;
- what could change the answer;
- recommended next observation or action, where appropriate.

The detail level should match the question and consequence. The system should not manufacture certainty, hide disagreement, or confuse an explanation with evidence.

### 4.15 Learn from the outcome without corrupting durable knowledge

After a task, YZ should compare predictions and expectations with observed results.

It may update task-local state immediately. Durable memory, model parameters, skills, and reasoning procedures require separate governance:
- identify reusable experience;
- separate the general lesson from incident-specific details;
- propose a candidate concept, model, or procedure;
- search for counterexamples and boundary cases;
- validate on held-out and shifted cases;
- run regression tests to detect loss of prior capabilities;
- promote a versioned candidate only through an authorized update process.

A single success is not sufficient evidence for a general rule. A single failure may expose an important counterexample, but it should not cause uncontrolled global parameter changes.

## 5. The actual operating pattern: adaptive loops, not a fixed pipeline

The following is a conceptual control loop, not a mandatory seven-stage sequence:

1. Maintain the current task, environment, evidence, and goal state.
2. Detect what is unresolved or decision-relevant.
3. Generate candidate next operations.
4. Filter operations by semantics, evidence, permissions, safety, maturity, and resource limits.
5. Select the operation with the best task-specific expected value.
6. Execute it on an appropriate state snapshot.
7. validate the result and update the task state.
8. Reconsider the task formulation, model, dependencies, and plan.
9. Continue, ask, act with authorization, answer, escalate, or abstain.

A new observation may send the system back to state estimation. A counterexample may require a new representation. A failed verifier may cause the solver to change. A simple exact result may terminate the process immediately.

The process is therefore a revisable computation with explicit state and control semantics, not a fixed checklist that every problem must traverse.

## 6. Interaction with the environment

Environment context should enter the task model through:
- physical or digital domain;
- operating mode and current condition;
- sensor and actuator capabilities;
- communication and latency;
- available resources;
- hazards and constraints;
- model validity and uncertainty;
- action permissions and responsible authority;
- platform-specific fallback and emergency policy.

A profile change must trigger reassessment of affected assumptions. For example, a vehicle entering a tunnel changes localization, visibility, radio propagation, and possibly the valid operating domain. The YZ cognitive core remains the same, but the active situation model and admissible operations change.

The YZ must not replace certified low-level control systems or platform safety mechanisms merely because it can reason about them. The authority to answer, recommend, prepare, and execute must remain explicitly separated.

## 7. Cross-environment invariants

Regardless of location or domain, YZ must preserve these invariants:

1. Evidence is not confused with inference, hypothesis, prediction, or simulation.
2. Unknown information remains unknown until supported.
3. The task objective and success condition are explicit.
4. Hard constraints cannot be overridden by a high predicted reward.
5. The selected method must be valid for its inputs and assumptions.
6. New evidence can revise the task model and plan.
7. A generated answer is not its own proof.
8. Shared-model agreement is not assumed to be independent.
9. External actions require authority and an appropriate safety boundary.
10. Durable learning is controlled and evaluated.
11. Resource and stopping decisions are explicit.
12. The system can ask, escalate, or abstain rather than fabricate an answer.

## 8. Observable evidence of competent problem solving

The system must be evaluated on behavior, not on descriptions of its supposed reasoning.

For each test, collect an external audit record containing:
- task interpretation and success condition;
- environment and operating context;
- evidence ledger and source provenance;
- unknowns and competing hypotheses;
- selected representation and method contracts;
- dependency and control graph versions;
- information-gathering decisions and their rationale;
- predictions and subsequent observations;
- verification results;
- plan revisions and failure localization;
- resource use and stopping decision;
- final answer, uncertainty, and authorization outcome.

This record is an audit summary, not a requirement to expose private internal reasoning verbatim.

## 9. Evaluation requirements

Evaluate the same cognitive capability across both familiar and unfamiliar domains. Include questions and tasks that require:
- simple exact calculation;
- multi-step deduction;
- diagnosis with hidden causes;
- conflicting evidence;
- incomplete or misleading problem statements;
- cross-domain dependencies;
- scientific hypothesis formation;
- active sensing and information acquisition;
- temporal forecasting;
- planning with resource constraints;
- simulation/model mismatch;
- software and digital-system diagnosis;
- unexpected environmental transitions;
- failed tools and unavailable evidence;
- adversarial or untrusted input;
- ambiguous goals and authority conflicts;
- recovery after a previous incorrect conclusion.

Use controlled perturbations:
- remove a key sensor;
- make one source stale;
- introduce a plausible but false report;
- shift a physical parameter;
- change the environment mid-task;
- reduce time or energy;
- invalidate an assumption;
- make a tool unavailable;
- insert a counterexample;
- change the goal or revoke action authority.

Measure:
- answer correctness and calibration;
- evidence attribution and provenance accuracy;
- relevant-variable recall;
- hypothesis coverage and discrimination quality;
- efficiency of information gathering;
- method selection quality;
- decomposition and dependency correctness;
- robustness under distribution shift;
- ability to detect unsupported assumptions;
- verification effectiveness and independence;
- failure localization and recovery;
- resource efficiency and latency;
- safe abstention and correct authority handling;
- transfer to unseen tasks and environments.

Compare against at least:
- a simple direct-answer baseline;
- a fixed reasoning pipeline;
- the best individual method;
- an adaptive system without active information gathering;
- an adaptive system without independent verification;
- the full system.

Use ablations to establish which capabilities actually improve outcomes. Success must not be measured only by answer fluency or self-reported confidence. Safety-critical failures should be non-compensatory: high average accuracy cannot offset an unauthorized or hazardous action.

## 10. Design risks that must remain visible

| Risk | Required response |
|---|---|
| Wrong initial problem formulation | Maintain alternatives; test premises; revise when evidence conflicts |
| Missing hidden variable | Seek residual patterns, counterexamples, and targeted observations |
| Over-decomposition | Preserve coupling and shared state; compare against a simpler formulation |
| Under-decomposition | Track unresolved dependencies and intermediate proof obligations |
| False causal explanation | Require identification assumptions and discriminating tests |
| Model extrapolation | Detect domain shift and reduce reliance outside the validated scope |
| Simulation exploitation | Test model validity and compare with observations or independent models |
| Correlated verification | Use diverse evidence and independent oracles |
| Endless analysis | Detect loops, track value of computation, and enforce budgets |
| Premature stopping | Require task-specific evidence and acceptance conditions |
| Unsafe environment action | Keep platform safety and authorization outside speculative reasoning |
| Uncontrolled self-modification | Isolate candidates, regression-test, version, and gate promotion |
| Information overload | Use relevance, provenance, compression, and decision value without discarding critical distinctions |
| Conflicting goals | Apply explicit authority and policy; escalate unresolved conflicts |
| Tool failure | Detect, retry only when safe, choose alternatives, or report the limitation |

## 11. Non-goals and exclusions

This document does not require:
- a separate YZ for every environment;
- one fixed sequence of reasoning steps;
- a large multi-agent debate for every hard question;
- treating natural language as the only internal representation;
- using every reasoning method on every task;
- simulating every possible future;
- automatically executing every proposed solution;
- uncontrolled online modification of the foundational model;
- claiming that the architecture is already general intelligence.

## 12. Open research and engineering questions

Before implementation, the project must answer:

1. What is the smallest learned cognitive substrate capable of supporting task formulation, representation selection, and useful computation?
2. How can the system discover relevant variables and relations that were not named in training or in the prompt?
3. How is the task-computation controller trained without allowing its evaluator to reward plausible but invalid reasoning?
4. How are learned representations connected to exact symbolic, numerical, causal, and procedural operations without losing semantic integrity?
5. How does the system decide when to observe, retrieve, experiment, calculate, simulate, or ask?
6. How can a task be decomposed and recomposed without hiding cross-subproblem dependencies?
7. How can the system estimate correlated failure among models and verifiers?
8. What evidence standard is sufficient for different types of answers and actions?
9. How can it transfer a skill across different environments while detecting broken analogies?
10. How can it create a new reusable method and validate it beyond its own training distribution?
11. How should resource allocation work in a large distributed cluster under latency and synchronization constraints?
12. How can the system improve without catastrophic forgetting, evaluator gaming, or uncontrolled self-modification?

These are central research questions, not details that can be resolved by adding more module names.

## 13. Acceptance hypothesis

The design hypothesis is that one evidence-grounded, adaptive problem-solving system with task-sufficient representations, active information acquisition, composable computational methods, independent verification, and governed learning can solve a broader range of unfamiliar complex questions than a fixed pipeline or a single reasoning method.

This hypothesis is not accepted by architectural plausibility alone. It must be supported by executable prototypes, preregistered evaluation protocols, unseen-domain tests, ablations, independent verification, and demonstrated robustness under controlled perturbations.

A failure to outperform simpler baselines, poor calibration, inability to discover missing evidence, or unsafe behavior under distribution shift must count against the design rather than be explained away.
