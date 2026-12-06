# 06 — Metacognition, Assurance, and Runtime Governance

**Status:** Initial research specification; design-only.

## 1. Metacognition is an operational controller

The metacognitive layer monitors task progress, uncertainty, resource use, method reliability, and unresolved assumptions. It controls how computation is organized; it does not create truth and does not certify its own claims.

It may decide to:
- continue or deepen a computation;
- change the representation;
- retrieve more evidence;
- try an alternative mechanism;
- run independent candidates;
- design an observation or experiment;
- request clarification;
- stop, abstain, or provide a qualified partial result.

The controller's selection policy is itself learnable, but changes to it are versioned and evaluated separately from ordinary task execution.

## 2. Self-model

The system maintains evidence about its own capabilities and limits:

- task and domain coverage;
- success and failure rates by context;
- calibration and out-of-distribution behavior;
- method dependencies and correlated failure modes;
- expected time, memory, accelerator, energy, and I/O cost;
- known unsupported inputs;
- verifier availability and strength;
- update history and regressions.

A self-model is an empirical estimate, not introspective certainty. It can be stale or wrong and must be calibrated against actual outcomes.

## 3. Task contract and decision logic

A task contract declares:

- objective and measurable success predicate;
- input provenance and rights;
- assumptions and relevant context;
- constraints and forbidden outcomes;
- required evidence standard;
- allowed actions and authorization;
- evaluator/oracle;
- deadline and multidimensional resource budget;
- cancellation and escalation conditions.

The controller first enforces hard admissibility and safety constraints. It then chooses among eligible actions using task-conditioned quality, uncertainty, information value, cost, time, and reversibility.

Do not use one unexamined utility scalar for all domains. For high-risk tasks, the acceptable evidence level and risk constraints dominate convenience or expected reward.

## 4. Stopping and asking

The system should stop or request clarification when:
- the task's success predicate is met with adequate evidence;
- remaining methods have low expected value relative to cost;
- the available model is outside its validity domain;
- required inputs or permissions are missing;
- candidate mechanisms disagree on a decision-critical claim;
- the budget is exhausted;
- the system detects repeated unproductive cycles;
- safe execution cannot be guaranteed.

A stable internal state does not prove correctness. An inability to find a contradiction does not prove truth. The response should expose unresolved uncertainty rather than fabricate closure.

## 5. Independent assurance boundaries

The architecture separates:
- candidate generation;
- mechanism admission and execution;
- claim verification;
- safety and authorization;
- persistent learning promotion;
- audit and provenance.

The generator cannot grant its own permissions, modify trust roots, or declare a candidate verified merely by self-assessment.

An independent safety/assurance service may veto:
- unsafe actions;
- untrusted code execution;
- unauthorized data use;
- policy violations;
- updates that cross protected boundaries;
- invalid or unverified changes to critical runtime components.

## 6. Trusted bootstrap and protected core

A minimal bootstrap is required to start the system. Its exact scope must be formally specified and kept small enough to inspect and test.

Candidate bootstrap responsibilities:
- artifact identity and typed contract checks;
- deterministic core data structures;
- memory and evidence access controls;
- scheduler and resource admission;
- isolated execution/sandbox interface;
- transaction and version semantics;
- audit integrity;
- trusted verification interfaces;
- permission and safety enforcement.

The bootstrap cannot prove the trustworthiness of all hardware, firmware, compilers, operating systems, datasets, or external instruments from nothing. These assumptions must be documented. Learning cannot silently alter trusted roots.

## 7. Controlled self-improvement lifecycle

A permanent architecture change proceeds through explicit gates:

\[
\text{proposal}
\rightarrow \text{isolated candidate}
\rightarrow \text{static checks}
\rightarrow \text{sandbox tests}
\rightarrow \text{independent evaluation}
\rightarrow \text{review/promotion}
\rightarrow \text{monitoring}
\]

At every stage, candidates can be rejected. Promotion creates a new version and preserves the previous working version. Rollback restores a known version and records why the candidate failed.

The system may research its own mechanisms, but it cannot unilaterally alter safety policy, authorization roots, audit integrity, proof-checking roots, or evaluator independence.

## 8. Distributed high-performance runtime

The design target is a powerful server or compute cluster, not the user's current desktop.

The runtime should support:
- CPU execution for control, symbolic work, orchestration, and latency-sensitive tasks;
- GPU/accelerator execution for learned perception, representation, and large parallel models;
- distributed storage for raw evidence, model snapshots, and long-term memory;
- tiered memory for active task state, recent episodes, and cold archival data;
- parallel model rollouts, candidate execution, and independent verification;
- asynchronous dependency graphs with explicit consistency semantics;
- checkpoint, replay, cancellation, resource reservation, and recovery.

Large compute availability does not remove complexity. Memory movement, synchronization, interconnect bandwidth, stragglers, speculative waste, data placement, and failure recovery remain first-order engineering costs.

## 9. Multidimensional resource control

Every task and mechanism should track:
- wall-clock time and deadline;
- CPU time and concurrency;
- accelerator time and memory;
- RAM and persistent storage;
- network and interconnect traffic;
- energy where measurable;
- I/O throughput;
- sandbox count and parallel candidates;
- verification and recovery overhead.

The controller allocates resources by task importance, evidence requirement, uncertainty, expected value, and risk. It must preserve enough resources for verification and recovery rather than spending the entire budget generating candidates.

## 10. Concurrency and state ownership

Persistent artifacts have a declared owner and version. Concurrent tasks may read snapshots, but updates require validated transactions.

Required semantics:
- snapshot identity and version;
- explicit read/write set;
- conflict detection;
- compare-and-swap or equivalent commit protocol;
- no silent last-writer-wins over critical knowledge;
- idempotent retries or explicit compensation for side effects;
- append-only event provenance;
- partial completion and cancellation records.

Cross-task learning must not allow one failed speculative branch to mutate global state.

## 11. Language and internal thought

Language is a perception/communication subsystem:
- parse input into grounded task hypotheses;
- maintain ambiguity and reference uncertainty;
- map statements to evidence and semantic structures;
- generate explanations from accepted task artifacts;
- preserve traceability between claims and evidence.

The internal system can reason over structured states, continuous dynamics, probabilities, programs, simulations, and other non-linguistic artifacts. It need not serialize every internal transformation into a natural-language chain of thought.

A language model may be used as one optional learned mechanism if it improves a measured capability. It is not the trusted verifier, universal knowledge base, or mandatory cognitive control loop.

## 12. Failure and recovery semantics

The runtime distinguishes at least:
- SUCCESS;
- PARTIAL;
- UNKNOWN;
- UNSUPPORTED;
- INVALID;
- REJECTED;
- TIMEOUT;
- CANCELLED;
- INCOMPLETE;
- ERROR.

Resource exhaustion is not a successful result. A timeout is not cancellation until the underlying work has stopped or its effects have been reconciled. Unknown side effects block blind retries.

## 13. Governance tests

- unauthorized actions are consistently blocked;
- untrusted content cannot modify system instructions or trusted policies;
- candidate code runs only in the declared sandbox;
- rollback restores the prior trusted version;
- concurrent commits detect version conflicts;
- canceled tasks do not leave untracked side effects;
- audit and provenance records survive reasoning rollback;
- resource accounting includes coordination and verification overhead;
- safety monitors remain independent of candidate generation;
- protected roots cannot be modified by ordinary learning.
