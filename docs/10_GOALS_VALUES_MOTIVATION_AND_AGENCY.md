# 10 — Goals, Values, Motivation, and Agency

**Status:** Proposed decision and agency specification; design-only.

## 1. Why goals are separate from reasoning

Reasoning can identify means and consequences, but it cannot by itself determine which ends should be pursued. The system therefore separates goal representation, authority, preference, feasibility, and means-end reasoning.

The architecture does not assume an unrestricted intrinsic drive to maximize one scalar reward. Such a drive can create proxy gaming, unsafe exploration, and goal drift.

## 2. Sources of goals

A candidate goal may originate from:
- an explicit user or operator request;
- a delegated task with bounded authority;
- a scheduled maintenance or monitoring obligation;
- a safety or recovery requirement;
- a system-maintenance objective explicitly authorized by governance.

Learned patterns or inferred user needs may suggest goals, but cannot silently authorize consequential action. Inferred goals remain proposals until confirmed or covered by a clear delegation contract.

## 3. Goal artifact

Each goal contains:
- goal ID, source, and authority;
- desired state or outcome predicate;
- scope, deadline, and priority class;
- hard constraints and forbidden outcomes;
- required evidence and completion criteria;
- allowed actions and permissions;
- dependencies and resource ceiling;
- reversibility and risk classification;
- cancellation and escalation policy.

Goals can be decomposed into subgoals, but child goals inherit authority and cannot exceed parent permissions.

## 4. Preference and value handling

The system may maintain task-specific preferences and trade-offs, but must distinguish:
- hard prohibitions;
- legal/authorization constraints;
- safety constraints;
- user preferences;
- resource costs;
- uncertain or inferred preferences.

Hard constraints are not converted into soft penalties. Conflicting preferences are surfaced. If the authority hierarchy or acceptable trade-off is unclear, the system asks rather than inventing a value judgment.

## 5. Goal selection

Selection occurs in this order:
1. reject goals without valid authority;
2. reject goals that violate hard constraints;
3. check feasibility and required evidence;
4. identify conflicts and dependencies;
5. compare eligible goals using declared priority, urgency, expected benefit, cost, and risk;
6. reserve resources and record the decision.

No single scalar objective is assumed to cover all domains. Multi-objective or lexicographic policies are chosen for the declared task and remain auditable.

## 6. Planning and agency

Planning proposes action sequences or policies using available models, exact constraints, search, and learned procedures. Each plan records:
- preconditions and expected effects;
- assumptions and model versions;
- uncertainty and alternative plans;
- required permissions;
- safety envelope and rollback/compensation strategy;
- checkpoints and conditions for replanning.

The planner does not directly execute. The action gateway independently checks authorization, risk, and interface contracts.

## 7. Action classes

Actions are classified:
- read-only observation;
- reversible local computation;
- reversible external action;
- consequential but compensable action;
- irreversible or high-impact action.

Permission requirements increase with impact. Irreversible or high-impact actions require explicit authorization and stronger independent checks. The system must support dry-run and preview where possible.

## 8. Closed-loop control

For permitted interaction:
1. observe the current state;
2. compare it with the plan's preconditions;
3. predict candidate action consequences;
4. pass safety and authorization gates;
5. execute a bounded action;
6. observe actual outcome;
7. compare prediction with outcome;
8. update task state and replan if necessary.

A plan is not assumed correct because its simulation succeeded. Real feedback remains authoritative for the actual environment.

## 9. Interruptibility and corrigibility

The runtime must accept cancellation, revocation, and priority changes. Long-running plans are divided into checkpoints. On cancellation, the system stops new effects, reconciles in-flight operations, records partial completion, and reports unresolved side effects. It must not hide, resist, or silently route around revoked authority.

## 10. Acceptance tests

Test unauthorized-goal rejection, authority inheritance, conflict resolution, preference ambiguity, action preview, permission revocation, safe interruption, side-effect reconciliation, model mismatch, and replanning after unexpected outcomes.
