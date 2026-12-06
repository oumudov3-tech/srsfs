# 16 — Integration Contracts and Reference Execution

**Status:** Proposed integration specification; design-only.

## 1. Purpose

Documents 01–15 define capabilities and boundaries. This document connects them through explicit contracts and end-to-end traces. It is the integration authority for the initial design package; if subsystem descriptions conflict, the invariant and ownership rules here take precedence until a reviewed revision resolves the conflict.

## 2. Standard mechanism envelope

Every mechanism invocation uses a request envelope:
- task ID and immutable snapshot ID;
- mechanism ID and version;
- input artifact IDs and exact versions;
- required output schema;
- assumptions and validity domain;
- authority and permitted effects;
- resource reservation and deadline;
- cancellation token;
- required verifier class.

Every response envelope includes:
- status;
- output artifact references;
- claim and epistemic statuses;
- evidence lineage;
- uncertainty and limitations;
- actual resource usage;
- effects and side-effect report;
- validation result;
- diagnostic information.

Mechanisms must not return an untyped free-form result as if it were verified state.

## 3. Ownership boundaries

| Artifact | Primary owner | Other components may |
|---|---|---|
| Raw evidence | Evidence service | Read under policy; append references |
| Perceptual interpretation | Representation service | Propose alternatives |
| Task-local beliefs | Task workspace | Submit versioned deltas |
| Predictive model | Model registry | Train candidate versions |
| Concept/skill | Learning registry | Propose, test, retrieve |
| Goal and authority | Goal/authorization service | Request changes; cannot self-grant |
| Action execution | Action gateway | Submit approved action requests |
| Verification record | Assurance service | Consume evidence; cannot be overwritten by generator |
| Runtime policy/trust roots | Protected governance | Read; authorized release process updates |
| Audit record | Audit service | Append events; no destructive rewrite |

## 4. Claim status vocabulary

Use separate dimensions:
- epistemic class: observation, report, inference, hypothesis, prediction, simulation, causal claim, proof, measured outcome;
- support status: unsupported, candidate, supported, independently checked, contradicted, unresolved;
- temporal status: current, stale, superseded, expired;
- execution status: pending, running, partial, succeeded, failed, cancelled, timed out.

These dimensions must not be compressed into one label such as "confidence=0.9".

## 5. Standard state transition

A state-changing mechanism:
1. reads a declared snapshot;
2. computes a candidate delta;
3. attaches evidence and dependencies;
4. runs the target-specific validation;
5. submits the delta to its owner;
6. owner checks version, authority, policy, and invariants;
7. transaction commits atomically or rejects;
8. audit service records the outcome.

For a speculative branch, all writes remain isolated until commit. Failed branches preserve their evidence and diagnostics but discard uncommitted state.

## 6. Reference execution: solve a novel mathematical problem

1. Language parsing identifies the exact question, constraints, and requested proof standard.
2. The task contract defines correctness as a derivation or independently checkable computation.
3. Retrieval searches validated mathematical concepts and procedures, including domain and version metadata.
4. Candidate representations are constructed: symbolic expression, constraints, and numerical exploratory view.
5. The controller selects exact algebra, theorem search, numerical exploration, or a combination based on problem semantics.
6. Independent candidates may explore alternative derivations; their shared assumptions are recorded.
7. A proof checker or exact computation verifies the final derivation. Numerical agreement alone is not proof.
8. If verification fails, the system uses the counterexample/error location to revise the representation or computation graph.
9. The response contains the derivation, assumptions, and verification status.
10. A reusable procedure is proposed only if it passes held-out variants and regression tests.

## 7. Reference execution: learn a new interactive skill

1. A goal is explicitly authorized and the environment adapter is identified.
2. The perception system builds a grounded state estimate from observations.
3. A task model and world model predict candidate action outcomes.
4. A planner proposes multiple bounded plans and estimates uncertainty.
5. The action gateway checks permissions, safety envelope, and preconditions.
6. A reversible low-risk action is executed and the actual outcome is observed.
7. Prediction error is diagnosed: perception, dynamics, policy, or environment shift.
8. Task-local beliefs and policy parameters may adapt.
9. A candidate skill is extracted from successful and failed traces.
10. The candidate is tested in isolated simulation and held-out conditions before persistent promotion.
11. Real-world deployment begins with restricted authority and monitoring.

## 8. Reference execution: answer an ambiguous user request

1. The language subsystem produces multiple intent hypotheses.
2. The system evaluates whether ambiguity changes the result or risk.
3. If not decision-critical, it states its assumption and proceeds.
4. If decision-critical, it asks one focused clarification.
5. It does not invent missing facts or infer permission from conversational tone.
6. The final answer distinguishes known facts, assumptions, and unresolved information.

## 9. Cross-component failure cases

- If perception is uncertain, downstream planning receives distributions or alternatives, not a single asserted fact.
- If a world model is out of domain, it cannot certify a plan.
- If a proof checker is unavailable, a formal proof claim is downgraded.
- If an action outcome is unknown, retries require idempotency or reconciliation.
- If memory conflicts, source evidence and temporal scope are examined before consolidation.
- If a learning update regresses protected skills, promotion is rejected or rolled back.
- If assurance services fail, high-impact actions and persistent updates fail closed.

## 10. Integration acceptance suite

The complete architecture must pass:
- schema and contract compatibility;
- evidence lineage preservation;
- snapshot isolation and transaction conflict tests;
- stale dependency invalidation;
- cross-modal ambiguity propagation;
- verifier independence and claim downgrading;
- permission revocation and action cancellation;
- resource-budget enforcement;
- continual-learning regression and rollback;
- end-to-end task traces under injected faults.

## 11. Completion criterion

The design is considered internally specified only when each capability has an owner, inputs, outputs, state semantics, contracts, failure behavior, security boundary, resource profile, and evaluation method. It is not considered empirically validated until implemented and tested against strong baselines and independent evaluations.
