# 20 — Formal Task Execution Semantics

**Status:** Proposed operational contract; design-only.

## 1. Scope

This document defines a common execution model for task graphs, mechanisms, evidence, and state updates. It is intended to remove ambiguity between "a mechanism was selected", "a computation ran", "a claim was produced", and "a result was accepted".

It is not tied to a programming language or implementation framework.

## 2. Task object

A task is represented as:

`Q = (id, goal, contract, snapshot, workspace, graph, budget, authority, status)`

- `goal`: desired outcome predicate and priority;
- `contract`: constraints, evidence standard, evaluator, assumptions;
- `snapshot`: immutable versions of relevant source artifacts;
- `workspace`: task-local state projection;
- `graph`: current dependency/control graph;
- `budget`: resource and deadline limits;
- `authority`: allowed operations and scope;
- `status`: lifecycle state.

A task can spawn subtasks, but every subtask inherits bounded authority, resource ceilings, and evidence obligations.

## 3. Computation graph

A task graph is:

`G_Q = (N, D, C)`

where:
- `N`: mechanism invocation nodes and artifact nodes;
- `D`: typed data dependencies;
- `C`: control conditions and execution guards.

An edge is not merely a sequence relation. It specifies which artifact version is required, whether it is mandatory or optional, and what happens if it is unavailable or stale.

A node becomes runnable only when:
- all required inputs exist at the required versions;
- its mechanism contract is admitted;
- required permissions are valid;
- its budget reservation succeeds;
- its preconditions hold.

## 4. Mechanism state machine

Each invocation follows:

`PROPOSED → ADMISSION_CHECK → READY → RUNNING → RESULT_PENDING → VALIDATING → COMMITTED`

Alternative terminal or branch states:
- `REJECTED`: failed admission;
- `BLOCKED`: required dependency or permission unavailable;
- `PARTIAL`: valid partial output, not full completion;
- `FAILED`: execution error;
- `TIMED_OUT`: deadline reached;
- `CANCELLED`: cancellation completed and effects reconciled;
- `QUARANTINED`: output or executable is under investigation.

A timeout does not imply that an external side effect did not occur. Such effects require reconciliation before retry.

## 5. Artifact and claim semantics

A result is a set of typed artifacts, not one unstructured answer. Each claim records:
- proposition or computed value;
- epistemic class;
- source and derivation lineage;
- assumptions;
- validity domain;
- uncertainty or error bounds;
- verification obligation;
- temporal validity;
- support status.

The system must be able to represent contradiction and unresolved claims simultaneously. New evidence may supersede an old interpretation but does not rewrite the old evidence record.

## 6. State transition and commit

A mechanism computes a proposed state delta against a specific snapshot. It cannot directly mutate authoritative state.

Commit protocol:
1. verify the delta's schema and semantic contract;
2. confirm the source snapshot is still valid;
3. check the artifact owner and authority;
4. run required claim-specific validation;
5. check policy, rights, and safety;
6. detect concurrent version conflicts;
7. atomically commit or reject;
8. append the audit event.

If a conflict occurs, the mechanism must recompute or explicitly reconcile. Silent last-writer-wins is prohibited for critical artifacts.

## 7. Evidence dependencies and invalidation

Derived artifacts maintain a dependency DAG. If a parent artifact is corrected, deleted, revoked, or superseded:
- dependent artifacts are identified;
- their validity is reevaluated;
- caches and indexes are invalidated or rebuilt;
- claims whose support disappeared are downgraded;
- persistent models are flagged for impact analysis where feasible.

Invalidation does not automatically imply every descendant is false. It means the system must re-establish support or mark it unresolved.

## 8. Scheduler and budgets

A budget is a vector, not a token count alone:

`B_Q = (time, CPU, accelerator, RAM, storage, network, energy, actions, risk)`

The scheduler reserves resources before execution, monitors actual use, and preserves reserve for verification, cancellation, and recovery. Candidate expansion is capped by task policy.

When a budget dimension is exhausted, the task transitions to partial, unresolved, or stopped status. It cannot silently borrow unbounded resources.

## 9. Concurrency

Parallel nodes may run when:
- dependencies are satisfied;
- read snapshots are immutable;
- write sets do not conflict or are isolated;
- external effects are independently authorized;
- resource admission permits the work.

Speculative candidates write to isolated branches. A branch can merge only through the normal commit protocol. Consensus is not a substitute for independent verification when candidate errors are correlated.

## 10. Cancellation and recovery

Cancellation has two phases:
1. stop scheduling new work and signal active jobs;
2. reconcile in-flight work, external effects, locks, and partial outputs.

The task is marked cancelled only when active work has stopped or has been explicitly quarantined and its side effects accounted for. Recovery uses exact checkpoint and artifact versions.

## 11. Verification state machine

A claim's verifier returns:
- `PASS_WITHIN_SCOPE`;
- `FAIL`;
- `INCONCLUSIVE`;
- `NOT_APPLICABLE`;
- `UNAVAILABLE`.

The verifier also records assumptions, checker version, test coverage, and known blind spots. PASS means the claim passed that verifier within its declared scope, not universal truth.

## 12. Task completion

The task completion evaluator checks:
- requested goal predicate;
- required claim support statuses;
- unresolved contradictions;
- required action outcomes;
- policy and authority compliance;
- resource and deadline status.

A task may be complete with a qualified or partial answer if that is explicitly permitted by the task contract. Completion status and user-facing wording are separately recorded.

## 13. Invariants

- No unadmitted mechanism executes.
- No mechanism exceeds its authority.
- No speculative branch writes directly to trusted global state.
- No simulation becomes an observation.
- No unsupported claim is upgraded by language generation.
- No failed verification is hidden.
- No external action is considered complete without outcome evidence.
- No persistent update bypasses its target-specific gate.
- No budget overrun is silently accepted.
- No cancellation is declared before effect reconciliation.

## 14. Required tests

Test invalid input types, stale snapshots, concurrent commits, partial output, timeout with side effect, cancellation races, permission revocation, verifier unavailability, corrupted lineage, budget exhaustion, task graph cycles, dependency invalidation, and replay recovery.
