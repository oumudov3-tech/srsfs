# 02 — Cognitive State and Representation

**Status:** Initial research specification; design-only.

## 1. Fundamental representation decision

The system must not force every kind of information into a single relational graph, vector space, symbolic language, or text sequence.

Different domains have different semantics. Pixel appearance, object identity, physical state, temporal event, probability distribution, mathematical expression, causal model, program, and natural-language utterance are not interchangeable data types.

The architecture therefore uses **representation pluralism with explicit semantic bridges**.

## 2. Evidence is preserved separately from interpretation

Every input first receives an immutable or append-only evidence record containing, where applicable:

- source identity and acquisition method;
- original bytes or a durable reference to them;
- time, location, coordinate frame, units, and sampling conditions;
- modality and data-rights metadata;
- integrity/hash information;
- transformation lineage;
- access and retention policy.

Interpretations are separate versioned artifacts. A perception model may change its interpretation without rewriting the original observation.

The system distinguishes:
- observed evidence;
- reported statements;
- inferred claims;
- hypotheses;
- predictions;
- simulation outputs;
- causal hypotheses and intervention results;
- formal proofs or checked computation results.

Similarity, plausibility, fluent language, and internal consistency never silently promote a claim to observed or verified.

## 3. Representation families

The following are candidate representation families, not mandatory independent modules.

### 3.1 Perceptual representations

Native feature maps and latent structures for images, audio, video, touch, sensor streams, and other modalities. They may encode geometry, texture, motion, sound structure, and temporal regularities.

A latent representation is an approximation, not a complete copy of the source. Its information-loss profile and validity domain must be declared.

### 3.2 Object and event representations

Entities, object parts, attributes, identities, roles, events, actions, and their relations. A representation may use typed graphs or hypergraphs where entities and relations are meaningful.

Object-centric decomposition is useful when a task depends on reusable objects and their changing configurations. It is not forced when the data do not contain stable object-like units.

### 3.3 Temporal and dynamical representations

Time-indexed states, trajectories, processes, rates, physical units, coordinate frames, state-transition models, and control variables.

Continuous-time and discrete-time semantics must remain distinguishable. A numerical integrator is an implementation, not the definition of a physical law. Solver error and stability assumptions must be recorded.

### 3.4 Probabilistic and belief representations

Distributions, intervals, posterior beliefs, confidence/calibration metadata, aleatoric uncertainty, epistemic uncertainty, and model disagreement.

The architecture must distinguish at least:
- event probability;
- uncertainty about a state or parameter;
- confidence/calibration of a predictor;
- salience or task relevance;
- evidence strength and source reliability.

These quantities must not be collapsed into one generic confidence number.

### 3.5 Symbolic and formal representations

Typed symbols, variables, predicates, quantified statements, constraints, mathematical expressions, units, theorem statements, proof terms, and formal assumptions.

These are appropriate for exact deduction, algebra, type checking, constraint solving, and proof verification. A formal derivation proves a conclusion only relative to its axioms, definitions, and accepted checker.

### 3.6 Causal and mechanistic representations

Candidate causal variables, structural equations, directed mechanisms, intervention semantics, confounders, counterfactual queries, and identification assumptions.

Causal graphs are not ordinary association graphs. Every causal claim declares what evidence and assumptions make its estimand identifiable.

### 3.7 Programmatic and procedural representations

Executable programs, algorithm sketches, typed abstract syntax trees, operator compositions, reusable skills, plans, and validated procedures.

A procedure includes preconditions, expected postconditions, effects, resource behavior, termination conditions, tests, and version lineage. A successful example does not establish correctness over the entire input domain.

### 3.8 Linguistic representations

Text, discourse structure, reference, meaning hypotheses, dialogue state, and output plans.

Language is a high-value interface and can be one source of learned regularities. It is not required to be the universal internal reasoning medium. The architecture must be able to perform non-linguistic computation and maintain task state without serializing every intermediate operation into words.

## 4. Task-local semantic state

The system should not copy the entire lifetime memory into each problem. A task creates a bounded semantic workspace containing references to relevant artifacts, temporary hypotheses, active goals, and the computation currently underway.

A candidate task state can be written:

\[
\Sigma_q = (G_q, X_q, H_q, K_q, U_q, P_q, A_q, L_q)
\]

where:

- \(G_q\): goals and success predicates;
- \(X_q\): task-local entities, events, and state estimates;
- \(H_q\): candidate hypotheses and models;
- \(K_q\): active constraints and assumptions;
- \(U_q\): uncertainty and unresolved ambiguity;
- \(P_q\): predictions and pending tests;
- \(A_q\): admitted mechanisms and their execution state;
- \(L_q\): provenance, lineage, and task event record.

This is a task view, not a replacement for modality-native or long-term memory stores.

## 5. Semantic bridges between representations

A bridge is a versioned transformation between representation types:

\[
b: (R_i, context, assumptions) \rightarrow (R_j, result, loss, uncertainty)
\]

Every bridge declares:

- source and target types;
- intended semantic preservation;
- information discarded or approximated;
- uncertainty introduced;
- domain of validity;
- reversible or irreversible status;
- grounding evidence;
- tests and known failure modes.

For example, a video encoder may propose an object trajectory; an object tracker may assign persistent identities; a symbolic interpreter may name a detected event; a dynamics estimator may derive velocity. These are separate transformations with lineage, not one magical conversion from pixels to truth.

Cross-modal alignment must be learned or evidenced. The same embedding neighborhood does not prove that two records refer to the same object or that their meanings are equivalent.

## 6. Dynamic representation construction

Representations can be revised when they fail to preserve task-relevant distinctions.

The system may:
- split one variable into several latent factors;
- merge redundant concepts when evidence supports identity;
- refine object or event boundaries;
- add temporal or causal structure;
- replace an inadequate abstraction with a more detailed one;
- construct a task-specific representation for a new domain.

Each revision is a candidate model update. It is checked for predictive gain, semantic consistency, transfer, complexity, and regressions before long-term promotion.

## 7. Identity, absence, and uncertainty semantics

The representation layer must keep distinct:

- **not observed:** no supporting observation has been recorded;
- **unknown:** the system explicitly lacks a value or cannot resolve it;
- **false:** evidence or formal semantics establish that a proposition does not hold;
- **missing due to loss:** a transformation discarded the relevant information;
- **not applicable:** the property is outside the object's or task's schema.

This prevents a missing field from being treated as a negative fact.

## 8. Memory links are references, not copied truths

Task workspaces reference source evidence, derived artifacts, and versioned models. If a source or interpretation is later corrected, dependency tracking identifies affected derived claims, caches, and learned candidates.

A derived artifact records its parent versions. Stale dependencies can be invalidated and recomputed; the original evidence and historical record remain available subject to retention and deletion policies.

## 9. Representation acceptance tests

A representation family or bridge is not accepted because its schema looks elegant. It must be tested for:

- semantic preservation on its declared domain;
- robustness to noise, ambiguity, missing data, and distribution shift;
- identity and temporal consistency where relevant;
- uncertainty calibration;
- compatibility with downstream operations;
- compositional generalization to unseen combinations;
- storage, synchronization, and compute overhead;
- ability to preserve provenance and expose information loss.

The design allows multiple representations to coexist only when their complementary value exceeds the cost of maintaining them.
