# 19 — Cognitive Engine: Internal Thought, Attention, and Abstraction

**Status:** Proposed core cognition specification; design-only.

## 1. What performs the thinking

The system does not have one hidden universal "reasoning module". Thinking is the controlled interaction of:
- a task state containing goals, evidence, hypotheses, constraints, and unresolved questions;
- a set of candidate representations suited to the task;
- learned and exact computational mechanisms;
- predictive models that estimate consequences;
- a controller that selects the next useful computation;
- evaluators that test claims and progress.

The cognitive engine is the process that assembles and revises these elements. Its central object is the task computation graph, not a text transcript.

## 2. Cognitive workspace

Each active task has a bounded workspace containing:
- current goal and success condition;
- relevant evidence references;
- active entities/events and state estimates;
- competing hypotheses;
- assumptions and constraints;
- selected representation views;
- pending predictions and experiments;
- candidate mechanisms and their status;
- unresolved conflicts;
- resource budget and deadline;
- accepted and rejected claims.

The workspace is a versioned view, not the whole lifetime memory. It can be reconstructed from its event log and referenced artifacts.

## 3. Attention and relevance

Attention allocates limited compute to task-relevant information. It is not simply a learned salience score.

Candidate information is prioritized by:
- relation to the goal and success predicate;
- expected impact on a decision;
- uncertainty that can be resolved;
- reliability and freshness of evidence;
- dependency importance;
- cost to inspect;
- risk of overlooking a safety-critical detail.

Hard constraints and safety-critical evidence receive priority independent of predicted reward. The controller records why an item or subproblem was prioritized.

## 4. Candidate construction

When a task arrives, the system does not immediately commit to one interpretation. It constructs a small, budgeted set of candidate task formulations:
- what outcome is being requested;
- which entities and variables matter;
- which facts are observations versus reports;
- which assumptions are required;
- what is unknown;
- what would count as success;
- what evidence would distinguish plausible interpretations.

Candidates are pruned only by explicit contradiction, invalid semantics, unsupported assumptions, or budget policy. If ambiguity materially changes the answer or action, the system asks.

## 5. Representation selection and revision

For each candidate task formulation, the engine chooses the least complex representation that preserves the distinctions needed by the task. It may use several representations simultaneously when they contribute complementary semantics.

Examples:
- geometry and motion: spatial plus temporal/dynamical;
- theorem proving: symbolic/formal plus exact computation;
- diagnosis: events, temporal state, probabilistic hypotheses, and causal models;
- code repair: syntax tree, dependency graph, execution trace, and specification;
- ambiguous conversation: linguistic/discourse state plus provenance-aware claims.

A representation is expanded when it loses a task-relevant distinction. It is simplified only when equivalence or task-sufficient information preservation is demonstrated.

## 6. Thought operations

The engine can execute the following thought patterns, individually or in combination:

### Decompose
Split a goal into subgoals with explicit dependencies and completion conditions.

### Retrieve
Find relevant evidence, concepts, models, or skills and check their source, freshness, scope, and permissions.

### Compare
Compare candidate hypotheses, representations, methods, and predicted consequences.

### Deduce
Derive what follows from explicit premises under a declared formal system.

### Induce
Propose a general pattern from examples and test it on held-out cases and counterexamples.

### Abduce
Generate competing explanations for observed evidence and derive discriminating predictions.

### Analogize
Map a known structure to a new task while tracking preserved and broken relations.

### Simulate
Run a predictive model on an isolated hypothetical state and record model assumptions.

### Plan
Search for action sequences that satisfy the goal under constraints and model uncertainty.

### Experiment
Select an observation or intervention that is expected to resolve a decision-relevant uncertainty, if permitted.

### Synthesize
Construct a candidate program or reusable procedure within a bounded grammar and verify it.

### Reflect on method
Inspect progress, errors, costs, model validity, and whether another method is more appropriate. This is an operational control decision, not introspective narrative.

### Verify
Submit claims to a suitable evaluator independent of their generator where the stakes require it.

These operations are not fixed stages. The controller may move between them, repeat them, execute several in parallel, or stop.

## 7. How the next thought is selected

At each decision point, the controller builds an admissible action set. Each candidate computation declares:
- expected task-relevant information or outcome;
- assumptions and validity domain;
- predicted probability of useful progress;
- expected cost and latency;
- risk and reversibility;
- verification route;
- dependency and failure correlation.

The controller first removes inadmissible actions. It then chooses a method using the task's evidence standard and multi-objective constraints. If the expected benefit of further computation is low, it may answer, ask, or abstain.

A confidence estimate alone is not enough: the controller must estimate whether a particular next computation is likely to improve the result.

## 8. Imagination and counterfactual thought

Imagination is a model operation that constructs possible states, trajectories, or outcomes. It can support planning, hypothesis testing, and creative recombination.

Every imagined artifact records:
- initial state and assumptions;
- model and version;
- actions or interventions simulated;
- uncertainty and horizon;
- divergence from known evidence.

Imagination never writes directly into the observation store. A predicted outcome is not a remembered event.

## 9. Abstraction and concept creation

A candidate abstraction is proposed when multiple experiences share a structure that appears useful for prediction, explanation, or action. The engine:
1. identifies candidate common structure;
2. separates essential from incidental features;
3. proposes a typed concept or procedure;
4. identifies positive, negative, and boundary cases;
5. predicts where the abstraction should apply;
6. searches for counterexamples;
7. tests novel compositions;
8. stores the result as candidate, validated, or rejected.

Compression can suggest an abstraction but cannot validate it. A concept becomes reusable only within a declared tested scope.

## 10. Error-driven revision

When a prediction, proof, action, or procedure fails, the engine localizes the failure:
- input evidence or perception;
- identity or representation;
- semantic bridge;
- assumptions;
- model validity;
- selected algorithm;
- execution or numerical error;
- verifier defect;
- environment change.

It then revises the smallest responsible component where possible. It must not indiscriminately rewrite every representation or model after one failure.

## 11. Cognitive stopping

The engine stops when the task success predicate and evidence standard are met, when remaining methods have insufficient expected value, when the budget expires, or when no safe admissible computation remains. It may return partial progress, request evidence, or abstain.

An internally coherent explanation is not a stopping criterion. Neither is a fixed number of reasoning steps.

## 12. Evaluation

Evaluate the cognitive engine by:
- correct selection of reasoning method;
- representation choice and revision quality;
- subgoal decomposition;
- hypothesis diversity and discrimination;
- value of information;
- error localization;
- abstraction precision and transfer;
- calibration of progress estimates;
- stopping quality and cost;
- performance against fixed and single-method baselines.

The core hypothesis is falsified if this adaptive cognition does not outperform simpler fixed compositions after overhead is included.
