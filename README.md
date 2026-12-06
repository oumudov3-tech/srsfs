# Independent Adaptive Intelligence Architecture

**Project:** New independent general-purpose AI architecture research  
**Status:** Integrated design proposal; documentation maturity only  
**Architecture name:** intentionally undecided  
**Primary design branch:** `research/independent-cognitive-architecture`

## Mission

Develop a general-purpose AI architecture by taking the strongest research objective behind HS-DRA as an input and independently reconsidering the computational foundation. This project is not an ARDH V2/V3/V4 continuation and does not inherit YZYE, DFFFSF, SFR, ORTNE, or other previous project architectures.

The objective is an AI that can perceive and ground multimodal evidence, construct task-appropriate representations, build and revise its own task-specific computational processes, learn predictive and causal models, acquire concepts and reusable procedures, plan and act under explicit authority, verify claims, remember experience, and improve its capabilities under controlled evaluation.

This is a design target, not a claim that the system already has these abilities.

## Central architectural principle

> Intelligence is the evidence-governed construction and adaptive execution of task-specific computational processes over plural, grounded representations and predictive models, with learning that improves the representations, models, procedures, and strategies used in future tasks.

The core is neither an LLM wrapper nor a fixed set of agents. For each task, the system constructs a typed computation graph from admitted mechanisms and revises it as evidence changes. Language is a capability and interface, not the mandatory substrate of internal thought.

## Main design commitments

1. **Representation pluralism:** no single graph, latent vector, language sequence, or symbolic formalism represents every kind of knowledge.
2. **Adaptive computation:** the system constructs a task-specific dependency/control graph rather than following one fixed cognitive pipeline.
3. **Predictive grounding:** internal models are tested against observations and consequences; simulations remain distinct from real evidence.
4. **Learnable procedures:** concepts, skills, algorithms, and method-selection strategies can be acquired, but candidates are tested before promotion.
5. **Explicit agency:** goals, authority, permissions, and action execution are separated from reasoning and planning.
6. **Independent assurance:** verification, safety, authorization, audit, and persistent-update gates are not controlled by the mechanism that generated a claim.
7. **Continual but governed learning:** task-local adaptation is distinct from durable capability updates.
8. **Cluster-scale design:** target powerful servers and distributed compute; measure actual resource and synchronization costs.

## What this project is not

- Not a mandatory autoregressive language model.
- Not a fixed agent/tool collection.
- Not a knowledge graph plus hand-written rules presented as intelligence.
- Not a mandatory R/N/D/W/P pipeline.
- Not a copy or continuation of HS-DRA or ARDH.
- Not a claim of AGI or experimentally demonstrated general intelligence.

## Reading order

### Foundations and cognition
1. [01 — Foundational Thesis and Design Decisions](docs/01_FOUNDATIONAL_THESIS_AND_DESIGN_DECISIONS.md)
2. [02 — Cognitive State and Representation](docs/02_COGNITIVE_STATE_AND_REPRESENTATION.md)
3. [03 — Adaptive Computation and Reasoning](docs/03_ADAPTIVE_COMPUTATION_AND_REASONING.md)
4. [04 — Predictive Models, Grounding, and Causal Learning](docs/04_PREDICTIVE_MODELS_GROUNDING_AND_CAUSAL_LEARNING.md)
5. [05 — Learning, Memory, Concepts, and Skills](docs/05_LEARNING_MEMORY_CONCEPTS_AND_SKILLS.md)
6. [06 — Metacognition, Assurance, and Runtime Governance](docs/06_METACOGNITION_ASSURANCE_AND_RUNTIME_GOVERNANCE.md)
7. [07 — Research Evidence, Alternatives, and Validation Plan](docs/07_RESEARCH_EVIDENCE_ALTERNATIVES_AND_VALIDATION.md)

### Full system specification
8. [08 — Complete System Architecture and Runtime](docs/08_COMPLETE_SYSTEM_ARCHITECTURE_AND_RUNTIME.md)
9. [09 — Perception, Multimodal Grounding, and Identity](docs/09_PERCEPTION_MULTIMODAL_GROUNDING_AND_IDENTITY.md)
10. [10 — Goals, Values, Motivation, and Agency](docs/10_GOALS_VALUES_MOTIVATION_AND_AGENCY.md)
11. [11 — Action Execution and Environment Interaction](docs/11_ACTION_EXECUTION_AND_ENVIRONMENT_INTERACTION.md)
12. [12 — Training, Development, and Capability Growth](docs/12_TRAINING_DEVELOPMENT_AND_CAPABILITY_GROWTH.md)
13. [13 — Communication, Language, and Social Interaction](docs/13_COMMUNICATION_LANGUAGE_AND_SOCIAL_INTERACTION.md)
14. [14 — Distributed Runtime, Data, and Compute Architecture](docs/14_DISTRIBUTED_RUNTIME_DATA_AND_COMPUTE_ARCHITECTURE.md)
15. [15 — Security, Safety, Privacy, and Trust Boundaries](docs/15_SECURITY_SAFETY_PRIVACY_AND_TRUST_BOUNDARIES.md)
16. [16 — Integration Contracts and Reference Execution](docs/16_INTEGRATION_CONTRACTS_AND_REFERENCE_EXECUTION.md)
17. [17 — Research Update and Evidence-to-Design Decisions](docs/17_RESEARCH_UPDATE_AND_EVIDENCE_TO_DESIGN.md)
18. [18 — Design Closure and Implementation Roadmap](docs/18_DESIGN_CLOSURE_AND_IMPLEMENTATION_ROADMAP.md)
19. [19 — Cognitive Engine: Internal Thought, Attention, and Abstraction](docs/19_COGNITIVE_ENGINE_INTERNAL_THOUGHT_AND_ABSTRACTION.md)
20. [20 — Formal Task Execution Semantics](docs/20_FORMAL_TASK_EXECUTION_SEMANTICS.md)
21. [21 — Critical Technical Audit Report](docs/21_CRITICAL_TECHNICAL_AUDIT_REPORT.md)
22. [22 — Cross-Environment Randomized Cognitive Stress Tests](docs/22_CROSS_ENVIRONMENT_RANDOMIZED_STRESS_TESTS.md)
23. [23 — Environment-Adaptive Cognition Architecture](docs/23_ENVIRONMENT_ADAPTIVE_COGNITION_ARCHITECTURE.md)
24. [24 — Cross-Environment Test Protocol and Scorecard](docs/24_CROSS_ENVIRONMENT_TEST_PROTOCOL_AND_SCORECARD.md)
25. [25 — Randomized Domain Question Bank and Expected YZ Behavior](docs/25_RANDOMIZED_DOMAIN_QUESTION_BANK_AND_BEHAVIOR_TESTS.md)
26. [26 — Universal Complex-Problem Understanding and Solving Across Environments](docs/26_UNIVERSAL_COMPLEX_PROBLEM_SOLVING_ACROSS_ENVIRONMENTS.md)
27. [27 — Independent External AI Review Brief](docs/27_INDEPENDENT_EXTERNAL_AI_REVIEW_BRIEF.md)

## Current status and limitations

The branch contains a design proposal, research synthesis, critical audit, ten environment stress scenarios, an environment-adaptive cognition extension, a cross-environment test protocol, a 30-question domain question bank, universal complex-problem requirements, and an independent external-AI review brief. These question cases are hand-designed paper/tabletop reviews, not outputs of a running YZ or runtime test results. The environment review finds that the architecture's shared cognitive core needs environment-profile inference, specialized world models, explicit authority, and platform-specific safe fallbacks. The adaptive cognitive bootstrap, learned cognitive substrate, formal execution semantics, and unified status model remain blockers. No source code, executable runtime, trained model, training run, benchmark result, or demonstrated AI capability is claimed. Read the [Critical Technical Audit](docs/21_CRITICAL_TECHNICAL_AUDIT_REPORT.md), [Cross-Environment Tests](docs/22_CROSS_ENVIRONMENT_RANDOMIZED_STRESS_TESTS.md), [Environment-Adaptive Architecture](docs/23_ENVIRONMENT_ADAPTIVE_COGNITION_ARCHITECTURE.md), and [Test Protocol](docs/24_CROSS_ENVIRONMENT_TEST_PROTOCOL_AND_SCORECARD.md) before implementation.

A design description is not an implementation. A plausible mechanism is not a demonstrated capability. Every major claim needs a falsifiable hypothesis, baseline, ablation, resource budget, and independent evaluation before it can be promoted.
