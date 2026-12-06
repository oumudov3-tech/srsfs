# 05 — Learning, Memory, Concepts, and Skills

**Status:** Initial research specification; design-only.

## 1. Learning is a family of processes

The architecture must not treat learning as one universal update rule or one prediction-error minimization loop. Different targets require different evidence, objectives, and validation.

Initial learning classes:

| Learning target | What changes | Suitable evidence/objective candidates |
|---|---|---|
| Perceptual parameters | Encoders and modality transformations | Self-supervised prediction, labels, correspondence, calibration |
| Representation | Latent factors, object/event abstractions, alignments | Predictive sufficiency, invariance, compositional transfer, information retention |
| Concept and relation | Categories, attributes, relations, constraints | Positive/negative examples, counterexamples, explanation and transfer tests |
| Predictive model | State transition, observation, or task model | Prospective prediction, likelihood, calibration, system-identification error |
| Causal model | Candidate mechanisms and intervention effects | Identification assumptions, intervention evidence, falsification |
| Procedure and skill | Algorithms, reusable operations, action policies | Executed outcomes, specifications, regression and transfer tests |
| Strategy/metacognition | Method selection, stopping, compute allocation | Context-conditioned task outcomes, cost, robustness, regret |
| Memory organization | Consolidated artifacts, indexes, summaries, dependencies | Retrieval utility, freshness, provenance, retention and deletion tests |

No update is accepted solely because one aggregate loss decreases.

## 2. Separate fast adaptation from durable learning

### Task-local adaptation

Within a task, the system can update temporary beliefs, candidate explanations, task-specific estimates, and search state. These changes are scoped to the task and need not alter durable capability.

### Persistent capability update

Long-term changes are proposals. They are created in an isolated candidate version, evaluated on training/validation/regression evidence, and either promoted or rejected. The final test set remains untouched by routine selection.

A durable update must declare:
- target artifact and owner;
- source evidence and rights;
- objective and update operator;
- valid task/domain distribution;
- expected effects and possible side effects;
- regression suite;
- independent evaluator where needed;
- rollback point and version lineage.

## 3. Concept learning

A concept is a reusable abstraction that identifies a task-relevant regularity. It is not merely a cluster, frequent subgraph, embedding neighborhood, or short description.

A candidate concept should record:

- definition/signature and variable roles;
- positive instances and contrastive/negative cases;
- properties judged essential versus incidental;
- conditions and scope of validity;
- examples and counterexamples;
- uncertainty and evidence lineage;
- predicted consequences and applicable operations;
- compositional relationships with other concepts.

A candidate formation process may use:

1. extract candidate structures from evidence and experience;
2. identify repeated or contrastive patterns;
3. propose a compact signature;
4. test identity, essentiality, and discriminative properties;
5. compare explanatory compression against complexity;
6. test on held-out examples and novel compositions;
7. record counterexamples and revise or reject;
8. promote only with evidence appropriate to the claim.

MDL is a useful complexity criterion, not a truth criterion. A compressed concept may be wrong, too broad, or not grounded.

## 4. Skill and procedure learning

A skill is a reusable procedure or policy with a defined scope, not simply a remembered sequence.

A skill artifact includes:
- task family and goal;
- typed inputs and expected outputs;
- preconditions and state assumptions;
- procedure, program, or policy;
- expected postconditions;
- dependencies and required capabilities;
- termination and resource behavior;
- uncertainty and failure states;
- tests, transfer scope, version and provenance.

The system should learn skills by extracting common structure from successful and unsuccessful traces, proposing abstractions, and testing whether the procedure transfers beyond the original examples.

Repeated success on nearly identical examples is not sufficient evidence of transfer.

## 5. Mechanism learning and synthesis

The system can improve its methods along an evidence ladder:

1. parameter adjustment of a known method;
2. adaptation of a known method to new input structure;
3. composition of known methods into a new procedure;
4. abstraction of a repeated procedure into a reusable skill;
5. synthesis of a new candidate program within a bounded grammar;
6. extension of primitive computational semantics (advanced research).

Each level has a stronger proof burden. A macro is not a new primitive. A generated program is not a reliable skill until tested. A novel algorithm claim requires comparison with known algorithms and independent validation.

Use counterexamples, held-out cases, adversarial inputs, resource tests, differential tests, and formal checking where possible.

## 6. Memory organization

The architecture needs different memory functions with shared provenance and lifecycle rules. These are storage/retention roles, not fixed cognitive modules.

### Working/task memory

Temporary task-local state, active hypotheses, pending operations, and current evidence references. Bounded by task budget and cleared or archived according to policy.

### Episodic memory

Time-ordered experience: observations, actions, outcomes, errors, context, and provenance. Episodes are not generalized facts.

### Semantic/concept memory

Versioned concepts, definitions, facts, relations, constraints, and evidence for validity. Contradictions remain visible.

### Procedural/skill memory

Validated programs, operation compositions, skills, policies, and their preconditions and test history.

### Model memory

Predictive, causal, dynamical, perceptual, and task models with validity scope, calibration and version.

### Meta-memory

History of retrieval success/failure, reliability, freshness, access controls, and known gaps.

Memory retrieval returns content together with provenance, status, validity interval, uncertainty, dependencies, and permissions. Relevance is not truth; similarity is not authority.

## 7. Retrieval and consolidation

Retrieval combines multiple indexes where appropriate:
- exact symbolic and key lookup;
- semantic/vector search;
- graph and relational pattern match;
- temporal/episodic query;
- program/skill signature match;
- model-scope and provenance filtering.

Candidate retrieval is followed by semantic, freshness, and authorization checks. The system must distinguish "not found" from "does not exist".

Consolidation may propose:
- episode summaries;
- reusable concept candidates;
- skill extraction;
- duplicate resolution;
- model updates;
- retention/pruning candidates.

A summary must preserve evidence links and critical exceptions. It must not silently replace original evidence or erase contradictions.

## 8. Continual learning and forgetting control

Continual learning creates a stability–plasticity problem. No single technique eliminates forgetting for all model families.

Candidate controls include:
- replay of representative permitted examples;
- regularization or parameter protection where effective;
- modular or adapter-based isolation;
- sparse or conditional updates;
- versioned model snapshots;
- task/domain regression suites;
- change-impact analysis for dependent artifacts;
- explicit retirement rather than silent overwrite;
- consolidation of well-supported knowledge;
- rollback after regressions.

The system measures backward transfer, forward transfer, retention, adaptation speed, interference, compute cost, and data retention obligations.

Privacy, deletion, data-rights, and retention policies propagate through derived memories, indexes, caches, replay stores, and model artifacts according to the applicable policy. A deletion request cannot be treated as merely removing one visible memory record.

## 9. Candidate update acceptance

A generic update gate is:

\[
\operatorname{Admit}(\Delta) =
\operatorname{EvidenceAdequate}
\land \operatorname{TargetSpecificValidation}
\land \operatorname{RegressionSafe}
\land \operatorname{ComplexityAcceptable}
\land \operatorname{RightsAndPolicyValid}
\]

This is a governance pattern, not one universal numerical loss. Each learning class defines the concrete predicates, thresholds, and evaluator.

## 10. Learning acceptance tests

Evaluate:
- few-shot acquisition of new concepts;
- held-out and compositional generalization;
- skill transfer across related tasks;
- algorithm/procedure synthesis quality;
- retention of previous tasks after updates;
- adaptation speed on shifted distributions;
- detection of unlearnable or non-identifiable targets;
- correction after counterexamples;
- quality of provenance and retrieval;
- memory growth, compute and storage cost;
- deletion and dependency invalidation correctness.

A capability must not be promoted because it improves one benchmark while silently degrading another protected class.
