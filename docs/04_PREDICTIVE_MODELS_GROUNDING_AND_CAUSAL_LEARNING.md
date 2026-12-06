# 04 — Predictive Models, Grounding, and Causal Learning

**Status:** Initial research specification; design-only.

## 1. Why prediction belongs in the core

A system that only transforms stored symbols can become internally consistent while remaining disconnected from the world. A system that only predicts sensory patterns may fail at explicit reasoning, exact constraints, and compositional transfer.

The proposed architecture therefore maintains predictive models at several levels and connects them to explicit representations, actions, measurements, and verification.

The role of a world model is to predict how a task-relevant environment or process may evolve. It is not assumed to be one universal model or the sole source of cognition.

## 2. A portfolio of predictive models

The architecture may maintain different predictive models for different state abstractions and time scales:

1. **Perceptual models:** predict masked, future, or transformed sensory features.
2. **Object/event models:** predict object identity, properties, interactions, event transitions, and temporal structure.
3. **Dynamical models:** predict continuous or discrete state evolution under specified conditions.
4. **Causal models:** represent candidate mechanisms and responses to interventions.
5. **Task models:** predict the outcome of a procedure, plan, or problem-solving strategy.
6. **Self-models:** estimate the system's own method reliability, compute cost, latency, and failure likelihood.

Models can be learned, symbolic, numerical, programmatic, or hybrid. Their semantics, validity domains, and dependencies must be explicit. Different models may disagree; the system preserves disagreement rather than averaging incompatible predictions.

## 3. Self-supervised predictive learning

The system should learn from large quantities of unlabelled experience where possible. Candidate methods include:

- masked prediction and reconstruction where reconstructing the input is useful;
- joint-embedding or latent-space prediction where pixel-level reconstruction is unnecessary;
- temporal prediction and event anticipation;
- action-conditioned next-state prediction;
- cross-modal correspondence learning;
- object-centric factorization and interaction prediction;
- contrastive learning with carefully defined positive/negative relations;
- physics-informed or constraint-informed learning where domain laws are justified.

No one objective should be imposed on every modality. A good representation preserves the information needed for the target tasks and remains grounded in external observations.

## 4. Action-conditioned world models

A useful world model estimates consequences of candidate actions:

\[
p(s_{t+1:t+H},o_{t+1:t+H}\mid s_t,a_{t:t+H-1},m,\theta)
\]

where:
- \(s_t\) is the current task-relevant state or belief;
- \(a\) is a candidate action or intervention sequence;
- \(o\) is predicted observation;
- \(m\) is the model family/version;
- \(\theta\) represents model parameters and uncertainty.

The model should support imagined rollouts for planning, but simulated outcomes remain predictions. Real observations and authorized interventions are needed to evaluate whether the model is correct.

The system should model multiple temporal resolutions. Fine-scale dynamics may be needed for control; event-level or skill-level transitions may be more efficient for long-horizon planning.

## 5. Object-centric and relational structure: useful, but conditional

Objects and relations are powerful when the task has stable entities and compositional interactions. They can support systematic recombination, transfer to new object combinations, and interpretable state changes.

However:
- object segmentation and identity tracking can fail under occlusion or noise;
- objects may not be the right abstraction for diffuse fields or some audio/text tasks;
- imposed relations can be wrong;
- graph construction and synchronization add cost.

The system should compare structured object/event models with less structured latent models on each task family. It must not assume that object-centric or relational representations always win.

## 6. Uncertainty and model validity

At least two uncertainty families should be represented:

- **Aleatoric uncertainty:** irreducible variability/noise in observations or transitions.
- **Epistemic uncertainty:** lack of knowledge about model parameters, structure, or validity.

Model disagreement, ensemble spread, Bayesian posterior uncertainty, calibrated residuals, and conformal intervals may be used where their assumptions fit.

The system should detect distribution shift and out-of-domain inputs. A model cannot be trusted simply because its internal confidence is high. Prediction quality must be evaluated prospectively or on genuinely held-out data, with calibration and coverage reported.

## 7. Causal learning must be distinct from prediction

The system maintains separate states for:

1. observed association;
2. predictive relationship;
3. candidate causal hypothesis;
4. causally identified effect under explicit assumptions;
5. experimentally supported causal conclusion within a declared scope.

A model that predicts an outcome well does not automatically identify its cause. Passive observational data can be insufficient to distinguish observationally equivalent causal structures.

Causal claims must specify:
- variables and measurement model;
- temporal ordering;
- causal graph or mechanism assumptions;
- confounders and selection effects;
- intervention definition;
- target estimand;
- identifiability conditions;
- evidence that supports or contradicts the claim.

When intervention data are unavailable, report non-identifiability or preserve competing hypotheses rather than assert a cause.

## 8. Active perception and experiment selection

The system can choose to observe, measure, ask, or experiment when this is more valuable than continuing passive inference.

A candidate information action is evaluated by:
- expected reduction in uncertainty about the task-relevant question;
- expected improvement in decision quality;
- ability to discriminate among competing hypotheses;
- measurement reliability;
- time, compute, financial, physical, and safety cost;
- permissions and reversibility.

Information gain is not automatically the goal. The best experiment is the one that helps resolve the task's decision or scientific question, not necessarily the one that learns the entire model most completely.

For risky real-world actions, a separate safety and authorization layer can veto the experiment.

## 9. Counterfactual and simulation semantics

A simulation executes a model on an isolated hypothetical state. A counterfactual query additionally requires a defined causal model and intervention semantics.

The system must distinguish:
- forward simulation under the model;
- planning under model uncertainty;
- intervention prediction;
- counterfactual inference;
- observed outcome after a real action.

No simulated state can be silently inserted as a real observation.

## 10. Learning from interaction

When interaction is available and permitted, the system learns from:
- action and observation sequences;
- prediction and control errors;
- intervention outcomes;
- task completion and failure;
- human feedback;
- instrumented experiments;
- deviations between simulated and real outcomes.

Safe learning uses bounded exploration, reversible actions where possible, and explicit off-policy or simulation boundaries. The system must not perform hazardous experiments merely to reduce uncertainty.

## 11. Relation to current research

The design adopts ideas as candidate mechanisms, not as proof of a complete architecture:

- V-JEPA 2 shows that self-supervised video learning combined with a smaller amount of robot interaction data can support physical prediction and limited zero-shot robot planning. Its demonstrated scope is physical/visual reasoning and robotic tasks, not general-purpose reasoning.
- DreamerV3 demonstrates broad model-based control across more than 150 tasks by learning a world model and improving behavior through imagined futures. Its evidence concerns reinforcement-learning control tasks, not all forms of cognition.
- Object-centric world-model research motivates structured state abstractions for compositional settings, while also documenting failure risks from unstable segmentation, wrong structural assumptions, and extra training complexity.
- Causal active-learning research motivates choosing interventions for a target causal question rather than treating all uncertainty reduction as equally valuable.

## 12. Acceptance tests

Predictive and causal mechanisms must be evaluated for:

- short- and long-horizon prediction quality;
- calibration and uncertainty coverage;
- robustness to environment and distribution shift;
- object identity and event segmentation stability;
- novel object combinations and unseen interactions;
- action-conditioned prediction accuracy;
- model-predicted versus real action consequences;
- ability to identify when causal effects are not identifiable;
- intervention efficiency and safety;
- simulation-to-real mismatch;
- resource cost at different spatial/temporal resolutions.

A world model should be retained only if its predictive value improves downstream tasks enough to justify its cost.
