# 27 — Independent External AI Review Brief

**Purpose:** Give an independent AI reviewer a precise task: critically examine the proposed YZ design for solving complex questions in arbitrary environments and recommend a better design where justified.  
**Primary document:** [26 — Universal Complex-Problem Understanding and Solving Across Environments](26_UNIVERSAL_COMPLEX_PROBLEM_SOLVING_ACROSS_ENVIRONMENTS.md)  
**Repository branch:** research/independent-cognitive-architecture  
**Review status:** Requested; no external review has been performed or accepted.

---

## 1. Review objective

Do not merely summarize or praise the design. Determine whether it could plausibly lead to a YZ that can solve difficult, unfamiliar, multi-factor questions in any environment.

The central question is:

**What capabilities, internal mechanisms, learning methods, control rules, and validation methods are actually necessary for one AI to understand a new environment and independently investigate and solve its hardest relevant questions?**

The aim is to improve the architecture, not preserve its current wording or defend earlier design decisions.

## 2. Read the project context before judging

Read the README and relevant documents on this branch, especially:

- 01–07: foundational thesis, representation, adaptive computation, predictive models, learning, metacognition, and research evidence;
- 08–20: system architecture, perception, agency, action, training, language, distributed runtime, security, integration, cognitive engine, and execution semantics;
- 21: critical technical audit and known blockers;
- 22–25: cross-environment stress tests, environment adaptation, test protocol, and question bank;
- 26: universal complex-problem requirements.

Do not merge this project conceptually with YZYE, ARDH/HS-DRA, DFFFSF, SFR, ORTNE, or other prior architectures. Treat this branch as an independent design effort.

## 3. Required critical questions

Evaluate at least the following:

1. Does the design explain how an AI understands a problem it has never seen before, rather than merely selecting from predefined problem categories?
2. Can it discover important variables, entities, relations, constraints, and hidden dependencies not specified in the prompt?
3. Is its internal situation model sufficient for perception, time, space, dynamics, causality, uncertainty, and goals?
4. Can it represent a problem without forcing every domain into one graph, language sequence, or fixed ontology?
5. Can it decompose a coupled problem without losing the interactions that make it difficult?
6. How does it choose the next useful thought, computation, observation, experiment, or question?
7. How does it decide when more reasoning is useful and when to stop?
8. Can it create a genuinely new method when known methods are inadequate, and how would that method be represented and executed?
9. How are learned neural representations connected to exact mathematics, formal logic, programs, physical models, and causal inference?
10. How does it distinguish correlation, causal explanation, prediction, simulation, and observed fact?
11. How does it detect that its own world model or method is outside its valid domain?
12. How can different solution paths provide genuinely independent evidence instead of correlated opinions?
13. How is a result independently checked when no complete ground-truth answer is available?
14. How does it handle missing, contradictory, stale, adversarial, or misleading evidence?
15. How does it retain useful experience and transfer it to a different environment without carrying over invalid assumptions?
16. How does it learn to think better without evaluator gaming, catastrophic forgetting, or uncontrolled self-modification?
17. Does the architecture require a large number of separately named modules, or can a smaller set of general computational principles do the job better?
18. Which capabilities should be learned, which should be exact or formally specified, and which should be enforced outside the cognitive system?
19. What remains impossible, unproven, or impractical with current methods?
20. What is the smallest credible experiment that could falsify the central architectural hypothesis?

## 4. Research requirements

Where useful, investigate current peer-reviewed research, preprints, benchmark reports, and engineering systems. Compare alternatives rather than collecting citations that merely agree with the proposal.

For every important research claim:
- provide a verifiable source and publication date;
- distinguish peer-reviewed results from preprints and product announcements;
- state the actual task and evaluation conditions;
- report limitations and what the result does not establish;
- do not describe narrow benchmark success as proof of general intelligence.

Give special attention to:
- world models and grounded multimodal learning;
- causal discovery and intervention-based reasoning;
- active perception and value of information;
- adaptive test-time computation and search;
- program synthesis and counterexample-guided refinement;
- meta-learning and continual learning;
- scientific hypothesis generation and experimental design;
- planning under partial observability and model uncertainty;
- independent verification and correlated model failures;
- cognitive architectures that combine learned and exact computation.

## 5. Required review deliverables

Return a structured report with:

### A. Independent verdict
Classify the current design as one of:
- fundamentally promising;
- promising but missing essential mechanisms;
- conceptually inconsistent;
- not a credible route to the target.

Support the verdict with specific evidence.

### B. Missing capabilities
Identify capabilities absent, underspecified, redundant, or incorrectly separated. Explain why each matters.

### C. Fundamental weaknesses
Find circular dependencies, undefined bootstrapping, hidden assumptions, untestable claims, incompatible interfaces, unbounded search, verification gaps, and failure modes.

### D. Better design
Propose the strongest coherent alternative. It may retain, replace, merge, or remove components from the current design. Describe how the AI actually handles a difficult unseen question from initial observation to verified answer.

### E. Internal computation and learning
Specify:
- the initial learned and exact cognitive substrate;
- how it creates and revises task formulations;
- how new methods are proposed, executed, and validated;
- how method selection is learned;
- how persistent capabilities are promoted safely.

### F. Cross-environment demonstration
Work through at least five materially different environments. Include at least one scientific question, one diagnosis, one multi-step resource-constrained plan, one contradictory-evidence problem, and one unfamiliar problem. Keep the cognitive foundation common while identifying genuine domain-specific requirements.

### G. Falsifiable evaluation plan
Define baselines, held-out environments, perturbations, ablations, metrics, safety gates, stopping conditions, and failure criteria. Specify what result would disprove your proposal.

### H. Prioritized changes
Separate:
- essential architecture changes before implementation;
- changes needed for a bounded prototype;
- longer-term research directions;
- ideas that should be rejected or postponed.

## 6. Review standards

- Challenge the current design; do not agree by default.
- Do not only add more module names. Explain the actual computation and semantics.
- Do not turn every hard problem into multi-agent debate.
- Do not assume language is the necessary substrate of thought.
- Do not assume more compute automatically produces better reasoning.
- Do not treat a fluent rationale, model consensus, or self-reported confidence as verification.
- Do not treat simulation as real-world evidence.
- Do not assume one environment profile is enough to explain an unfamiliar domain.
- Do not claim that AGI has been achieved or that a proposed architecture guarantees it.
- Separate established research findings, engineering proposals, and speculation.
- Prefer the simplest design that can meet the requirements, but do not constrain the proposal to the user's present desktop hardware. Assume access to powerful server and cluster-scale compute.
- Avoid implementation code unless needed to specify an operational contract. This is an architecture research review.

## 7. Final reviewer question

After completing the review, answer this directly:

**If you had to design the strongest plausible YZ today, from first principles, so it could investigate and solve the most complex unfamiliar questions in any environment, what exactly would you build, how would it think during a real problem, how would it learn to become better, and how would you prove that it works?**

The review should be willing to replace the existing design if a stronger approach is justified.
