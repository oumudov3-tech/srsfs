# 07 — Research Evidence, Alternatives, and Validation Plan

**Status:** Initial research synthesis; design-only.  
**Evidence cutoff for this research pass:** 5 December 2026.  
**Important:** Papers and systems cited below support particular mechanisms or bounded results. None proves that the proposed integrated architecture will achieve general intelligence.

## 1. What the research suggests

### 1.1 World models are useful but domain-scoped

**V-JEPA 2 (Meta, 11 June 2025)** uses self-supervised video pretraining followed by action-conditioned training with robot data. Meta reports visual understanding, prediction, and zero-shot planning on selected robot manipulation tasks. The work supports self-supervised predictive representations and action-conditioned models. It does not establish general symbolic, scientific, mathematical, or linguistic reasoning.

- Research summary: https://ai.meta.com/research/vjepa
- Paper: https://ai.meta.com/research/publications/v-jepa-2-self-supervised-video-models-enable-understanding-prediction-and-planning/

**DreamerV3 (Nature, published 2 April 2025)** learns environment models and improves policies by imagining future trajectories; it reports a single general configuration across more than 150 control tasks. This supports model-based learning and imagination for sequential control. It is not evidence that one world model solves all cognitive tasks.

- Paper: https://www.nature.com/articles/s41586-025-08744-2

**Design consequence:** use predictive models as central capabilities, but maintain multiple models at different semantic levels and test each against its target domain.

### 1.2 Object-centric and relational structures help under some compositional conditions

Object-centric representations can expose reusable entities, properties, and relations. A 2026 survey of world models for physical AI highlights compositional advantages while also documenting instability in object segmentation, mismatched structural priors, and added training complexity.

- Survey: https://link.springer.com/article/10.1007/s44163-026-02122-1

A 2025 ICLR World Models Workshop paper explicitly tests compositional generalization of object-centric representations and emphasizes that the relationship between object-centricity and compositionality needs systematic evaluation.

- Paper: https://openreview.net/pdf?id=c8349ac50b48e25c22cfa0cc8e101e77a65f3f77

**Design consequence:** preserve relational and object-centric computation as an important representation family, not as a universal internal ontology.

### 1.3 Causal representation learning needs assumptions and interventions

Causal representation learning is underconstrained from passive observations alone. Identifiability results often depend on intervention coverage and assumptions about the generative process.

- Bing et al. (2024), multi-node intervention identifiability: https://proceedings.mlr.press/v236/bing24a
- Varici et al. (2024), general identifiability under uncoupled interventions: https://proceedings.mlr.press/v238/varici24a.html
- Zhang et al. (2023), active learning for optimal intervention design: https://www.nature.com/articles/s42256-023-00719-0

**Design consequence:** represent non-identifiability honestly, design experiments for a specified causal question, and never turn correlation or prediction into a causal claim without suitable evidence.

### 1.4 Program synthesis can construct procedures, but search needs structure

Counterexample-guided inductive synthesis (CEGIS) iterates between candidate construction and a verifier that supplies counterexamples. Research on CEGIS modulo theories shows how solver knowledge can reduce search and remove some restrictive user hints.

- Abate et al., *Counterexample Guided Inductive Synthesis Modulo Theories*: https://doi.org/10.17863/CAM.35060
- Syntax-guided synthesis overview: https://escholarship.org/uc/item/1g67m7hp

**Design consequence:** use typed search, bounded grammars, execution feedback, counterexamples, and formal/empirical oracles. Do not claim open-ended algorithm invention from simple operator composition.

### 1.5 Continual learning remains a major open problem

A systematic literature review covering 189 continual-learning papers from 2010–2025 discusses catastrophic forgetting, its structural and functional causes, and unresolved theoretical questions.

- Yang et al., *Continual learning: A systematic literature review* (2026): https://www.sciencedirect.com/science/article/pii/S0893608025011074

**Design consequence:** separate update classes, measure forgetting and transfer, preserve versions and provenance, and use replay, isolation, regularization, or modular adaptation only where experiments justify them.

### 1.6 Metacognition and coordination are underdeveloped in many neuro-symbolic systems

A 2026 systematic survey analyzes 178 neuro-symbolic agentic AI papers and reports that metacognition receives comparatively little attention in the literature it reviewed.

- Hakim et al., *Neuro-symbolic agentic AI: Architectures, integration patterns, applications, open challenges and future research directions* (Computer Science Review, May 2026): https://www.sciencedirect.com/science/article/pii/S1574013726000110

**Design consequence:** treat method selection, uncertainty monitoring, compute allocation, verifier independence, and stopping behavior as explicit research targets—not as an assumed property of a coordinator.

### 1.7 Adaptive latent computation is another useful direction

A NeurIPS 2025 paper studies recurrent-depth latent reasoning that allocates more test-time computation without requiring all intermediate reasoning to be expressed as tokens.

- Geiping et al., *Scaling up Test-Time Compute with Latent Reasoning: A Recurrent Depth Approach*: https://proceedings.neurips.cc/paper_files/paper/2025/hash/3b01972cf31e6fa0fe29e4b8b5c2a0a1-Abstract-Conference.html

**Design consequence:** include iterative latent refinement as one candidate mechanism for appropriate learned representations. Do not equate latent recurrence with general reasoning or assume it replaces symbolic, causal, or programmatic methods.

## 2. Alternative architecture families considered

| Family | Useful contribution | Limitation if used alone | Project position |
|---|---|---|---|
| LLM / autoregressive sequence model | Broad learned language and sequence priors | Language-token objective is not a universal truth or computation model | Optional mechanism, not mandatory core |
| Static symbolic/rule system | Exact semantics and inspectable deduction | Brittle vocabulary and hand-authored coverage | Use for exact domains; not sufficient alone |
| Knowledge graph / hypergraph | Explicit entities and relationships | Stored structure alone does not provide learning or executable reasoning | One representation family |
| Graph rewriting | Operational transformation of typed structures | Search, termination, and rule learning can be difficult | Candidate primitive layer |
| Neural predictive model | Perception, approximation, generalization | May lack exactness and reliable systematic composition | Essential candidate capability |
| World model / model-based RL | Future simulation and action-conditioned planning | Strongest evidence is in bounded environment/control settings | Core capability family, not universal theory |
| Active inference | Unified probabilistic treatment of state, parameter, and structure inference and action | Assumptions/objectives may be difficult to scale or validate for every task | Optional decision/inference framework |
| Cognitive architectures (e.g. Soar) | Explicit decision cycles, working memory, procedural learning | May impose a particular symbolic organization and require engineering knowledge | Reference baseline, not copied |
| Program synthesis | Acquisition of executable procedures | Combinatorial search and spec/oracle quality | Required research direction |
| HS-DRA | Operator computation, dynamic state, relational learning, evidence gates | Relation-centric ontology, fixed mechanism catalogue, rigid lifecycle, limited raw grounding | Inspiration and baseline; not the final design |

Soar's current manual, for example, documents input, proposal, decision, application, and output phases, and aims to represent multiple forms of knowledge and learn across tasks. It is useful as a cognitive-architecture reference, not a reason to adopt its production-system cycle unchanged.

- Soar architecture manual: https://soar.eecs.umich.edu/soar_manual/02_TheSoarArchitecture/
- Soar introduction: https://soar.eecs.umich.edu/soar_manual/01_Introduction/

Active inference is also worth comparing because it separates inference about latent states, parameters, and model structure and links action selection to beliefs over future states. This is a useful formal alternative, but it should be compared empirically with model-based RL, Bayesian planning, and task-specific optimization rather than adopted as a universal theory.

- *Active inference and artificial reasoning* (Nature Communications, 2026): https://www.nature.com/articles/s41467-026-77209-5

## 3. Primary design choice after comparison

The preferred direction is a **task-scoped adaptive computational fabric over plural grounded representations and a portfolio of predictive models**.

It keeps HS-DRA's explicit operations, controlled structural learning, and evidence discipline. It changes the center of gravity:

- from one globally relational state to task-local views over multiple native representation stores;
- from a fixed operator catalogue to a governed continuum of trusted primitives, learned procedures, and bounded synthesized candidates;
- from a fixed phase sequence to an adaptive dependency/control graph;
- from one prediction-error learning loop to separate target-specific learning systems;
- from text/structured-data-first assumptions to modality-native evidence and staged multimodal grounding;
- from a generic self-evaluation step to independent claim-specific verification and metacognitive control.

No architecture name is finalized.

## 4. Research programme

### Stage R0 — Formal semantics and scope

Settle artifact types, task contracts, representation semantics, mechanism contracts, evidence statuses, update ownership, trust boundaries, and resource accounting.

Exit condition: no ambiguous distinction between evidence, inference, prediction, simulation, causality, proof, and verified outcome.

### Stage R1 — Small adaptive-computation demonstrator

Construct a bounded test environment with entities, events, rules, dynamics, goals, and hidden mechanisms. The demonstrator should select among a small set of exact, learned, predictive, search, and verification methods. It must support alternative branches, resource bounds, evidence records, and rollback.

Exit condition: adaptive selection and composition outperform or match strong fixed-composition baselines under matched budgets on predeclared tasks.

### Stage R2 — Representation construction

Add multiple task-appropriate representations and typed bridges. Test cross-representation consistency and information loss.

Exit condition: measurable transfer or robustness benefit that exceeds bridge/synchronization costs.

### Stage R3 — Predictive and causal learning

Add world-model learning, action-conditioned prediction, calibration, model disagreement, and controlled experiment selection.

Exit condition: prospective prediction and intervention performance beat simpler baselines on held-out conditions; non-identifiable cases are correctly flagged.

### Stage R4 — Concepts and procedure acquisition

Add contrastive concept formation, compositional transfer, procedure abstraction, bounded program synthesis, and counterexample-guided refinement.

Exit condition: reusable procedures and concepts improve unseen-task performance without excessive false abstractions or uncontrolled complexity.

### Stage R5 — Continual and metacognitive learning

Add long-term memory consolidation, forgetting controls, method reliability models, compute allocation, and safe meta-policy learning.

Exit condition: improved adaptation and resource quality frontier while protecting previous skills and preserving rollback.

### Stage R6 — Multimodal and distributed integration

Scale modality-native learning, long-horizon model portfolios, distributed speculative execution, and broad cross-domain transfer.

Exit condition: reproducible benefit across task families under independent evaluations and full resource accounting.

## 5. Evaluation families

Use independent, sealed test sets and realistic distribution shifts. Proposed families:

1. **Relational and compositional reasoning:** novel combinations of known entities, roles, and rules.
2. **Temporal and dynamical prediction:** hidden processes, changing parameters, delayed observations, and model mismatch.
3. **Causal discrimination:** distinguish observationally equivalent hypotheses using targeted interventions where available.
4. **Mathematics and exact reasoning:** symbolic derivation, exact arithmetic, constrained numerical computation, and proof checking.
5. **Program and procedure acquisition:** synthesize, test, debug, and transfer bounded algorithms.
6. **Multimodal grounding:** connect image/audio/video observations to persistent identities, events, quantities, and actions.
7. **Continual learning:** acquire new capabilities while measuring forgetting, interference, and transfer.
8. **Metacognitive allocation:** choose whether to compute, retrieve, branch, verify, gather evidence, ask, or stop.

Benchmarks must not be selected only because the architecture has been designed around them. Include adversarial cases, negative controls, and tasks where simpler baselines should win.

## 6. Baselines and ablations

Compare against:
- strongest single learned model for the task family;
- strongest symbolic/exact baseline where applicable;
- best world-model or model-based planning baseline;
- fixed operator/procedure composition;
- adaptive composition without learned representations;
- plural representations without adaptive composition;
- full architecture with each major learning channel ablated;
- full architecture with no mechanism synthesis;
- full architecture with restricted metacognition;
- matched-compute and matched-data combinations of component baselines.

Ablations identify which mechanism contributes value. A full-system result alone does not explain why the system works.

## 7. Metrics

Measure at least:
- task success and claim-specific correctness;
- compositional and out-of-distribution generalization;
- calibration, uncertainty coverage, and abstention quality;
- predictive and intervention accuracy;
- concept precision/recall and false generalization;
- procedure correctness and transfer;
- retention, forgetting, forward/backward transfer;
- safety violations and recovery success;
- latency, CPU/GPU time, peak memory, storage, network traffic, energy;
- verification overhead and independent failure correlation;
- cost per accepted capability and cost per successful task.

No aggregate score may conceal a serious regression in correctness, safety, or retention.

## 8. Falsification conditions

The preferred architecture should be simplified or redesigned if:
- adaptive orchestration does not outperform fixed schedules after accounting for overhead;
- plural representations provide no reproducible benefit over a simpler representation;
- predictive models fail to improve decisions under held-out shifts;
- procedure synthesis produces no transferable skill beyond hand-designed primitives;
- metacognitive allocation adds cost without improving quality or resource use;
- continual learning cannot preserve previously validated capabilities;
- verification is too correlated with candidate generation to detect systematic errors;
- distributed execution costs exceed its parallel benefit.

## 9. Claims and maturity policy

- M0: idea only;
- M1: specified mechanism or architecture;
- M2: mathematical/algorithmic justification with explicit assumptions;
- M3: implemented and reproducibly tested;
- M4: independently benchmarked with baselines and ablations;
- M5: externally replicated or validated longitudinally.

Maturity is assigned to each mechanism and claim, not automatically to the whole system. The repository remains design-only until implementation and experiments produce evidence.

## 10. Open research questions

- What minimal bootstrap can support broad self-development without making the bootstrap itself a hidden hand-coded intelligence?
- How can the system learn useful latent abstractions while preserving explicit semantics and evidence lineage?
- How should different representations negotiate identity, uncertainty, and information loss?
- Which parts of model-based planning transfer across physical, mathematical, social, and software environments?
- How can the system learn new algorithms rather than only compose known primitives?
- How can evaluators remain independent as the system becomes more capable?
- What is the right balance between task-local computation and persistent capability learning?
- Can a scalable metacognitive controller learn to allocate compute without gaming its own metrics?
- Which capability families require interaction, and which can be learned from passive data?
- How can privacy, rights, provenance, and deletion be preserved across large-scale continual learning?

## 11. Reference status

This document is a research synthesis, not a systematic review or exhaustive bibliography. References are starting points for further verification. Future design changes must record which evidence supports a decision, what evidence contradicts it, and which claims remain speculative.
