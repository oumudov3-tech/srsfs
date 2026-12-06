# 12 — Training, Development, and Capability Growth

**Status:** Proposed development architecture; design-only.

## 1. Development is not one training run

The system needs distinct processes for initial learning, domain adaptation, online task learning, memory consolidation, skill acquisition, and architecture evolution. They have different objectives, data requirements, and risks. They must not be collapsed into one undifferentiated gradient update.

## 2. Learning stages

### Stage A — Data and evidence preparation
Acquire permitted multimodal data; preserve provenance, rights, quality, and sampling metadata. Deduplicate, detect contamination, document coverage, and separate training, validation, and sealed evaluation data.

### Stage B — Modality competence
Train modality-specific perception and representation systems. Evaluate calibration, robustness, semantic preservation, and cross-modal alignment.

### Stage C — Predictive competence
Train temporal, object/event, dynamical, task, and action-conditioned models using suitable self-supervised, supervised, simulated, or interactive evidence. Evaluate prospective predictions rather than reconstruction alone.

### Stage D — Explicit computation
Develop exact solvers, numerical methods, search, program execution, constraint reasoning, and proof-checking interfaces. These capabilities require semantic tests and independent oracles.

### Stage E — Concept and procedure learning
Extract candidate concepts and skills from examples and task traces. Use contrast sets, counterexamples, held-out transfer, and bounded synthesis. Store scope and failure conditions.

### Stage F — Strategy and metacognition
Train or adapt policies for method choice, compute allocation, retrieval, experimentation, verification, stopping, and abstention. Optimize against outcome quality and cost while preventing evaluator gaming.

### Stage G — Continual adaptation
Update models and skills under drift. Measure retention, interference, forward/backward transfer, and recovery. Isolate candidate updates from trusted versions.

### Stage H — System evolution
Propose changes to runtime procedures, representations, model topology, or learning policies. Require stronger review and evaluation than ordinary task learning.

These stages are a development curriculum, not an inference-time pipeline.

## 3. Data strategy

Use a portfolio of data:
- curated text and structured knowledge;
- mathematics, proofs, and formal specifications;
- source code and execution traces with licenses;
- images, audio, video, spatial and sensor streams;
- scientific observations and experimental records;
- simulator trajectories;
- authorized interaction and feedback;
- adversarial, negative, and counterexample data.

Data quantity is not a substitute for coverage or quality. Each dataset has a data card: provenance, permitted use, collection process, representativeness, known gaps, contamination risk, retention, and evaluation split.

## 4. Objective portfolio

Potential objectives include masked prediction, latent prediction, contrastive alignment, supervised labels, imitation, reinforcement learning, system identification, exact program correctness, proof validity, calibration, constraint satisfaction, causal intervention fit, and task success.

An objective is attached only to the target for which its assumptions make sense. The architecture does not optimize one universal loss across all capabilities.

## 5. Capability promotion

Every proposed capability update passes:
1. artifact and data-rights validation;
2. static/type/interface checks;
3. isolated execution;
4. training and validation evaluation;
5. sealed regression tests;
6. adversarial and distribution-shift tests;
7. resource and latency accounting;
8. independent safety and assurance review;
9. staged deployment with monitoring;
10. rollback readiness.

Promotion is versioned. The previous trusted capability remains available until the new version demonstrates stable benefit.

## 6. Avoiding benchmark overfit

Keep a sealed evaluation suite, rotate challenge tasks, generate new compositions, use external evaluators, inspect failure clusters, and evaluate long-horizon behavior. Do not use the same examples to train a skill, select its parameters, and claim generalization.

## 7. Learning from failure

A failure record includes context, attempted method, assumptions, expected outcome, observed outcome, resource usage, and diagnosis confidence. It can generate counterexamples or candidate updates, but must not automatically become a negative rule. Distinguish a method failure from missing data, environment drift, invalid assumptions, and random variation.

## 8. Research boundary

Automatic architecture evolution is a high-risk research objective, not a baseline capability. The system may propose candidate changes; protected trust roots, evaluation integrity, permission policy, and safety constraints remain outside autonomous modification. Theoretical limits on general program verification mean guarantees must be scoped to bounded domains and explicit properties.

## 9. Acceptance criteria

A learning channel is retained only when it demonstrates measurable transfer, acceptable forgetting, reproducibility, data-rights compliance, and cost effectiveness against a simpler baseline.
