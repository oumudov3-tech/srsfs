# 11 — Action Execution and Environment Interaction

**Status:** Proposed action interface; design-only.

## 1. Separation of planning and execution

The intelligence core proposes plans. A separate action gateway validates and executes permitted actions through explicit adapters. A planner, learned policy, or language model cannot directly bypass this gateway.

The gateway may connect to software APIs, filesystems, simulators, robots, laboratory instruments, or other external environments. Each adapter has its own contract and trust level.

## 2. Action contract

Every action request declares:
- target environment and adapter version;
- typed arguments and expected state;
- authority token and scope;
- preconditions and safety constraints;
- expected effects and possible side effects;
- idempotency key or compensation plan;
- timeout, cancellation, and resource budget;
- observation required to confirm completion.

The gateway rejects malformed, unauthorized, stale, or unsafe requests before execution.

## 3. Closed-loop interaction

The system never treats an issued command as proof of success. It waits for an authoritative response or observes the resulting state. The outcome is recorded as succeeded, failed, partial, unknown, or uncertain. Unknown outcomes are not blindly retried when duplicate side effects are possible.

## 4. Simulation and real execution

Simulators are useful for candidate evaluation and training. Simulation records identify the simulator version, initial state, parameters, approximations, and random seed. Simulated success is not real-world validation.

Transfer from simulation to reality requires explicit evaluation of domain gap, sensor mismatch, dynamics error, and failure recovery. Real-world exploration is constrained by the risk and authorization policy.

## 5. Hierarchical skills

A validated skill can contain subskills, control policies, programs, and observation conditions. It must declare:
- supported environment and state domain;
- initiation conditions;
- termination conditions;
- expected effects;
- safety constraints;
- success and failure detectors;
- recovery behavior;
- tests and version lineage.

A skill cannot be generalized beyond its tested scope without further evaluation.

## 6. Recovery and fault handling

Adapters report partial effects and external state when available. The runtime supports checkpoints, compensating actions, safe stop, and operator escalation. Compensation is not assumed possible for irreversible actions. The system records uncertainty rather than claiming rollback when an external effect cannot be reversed.

## 7. Acceptance criteria

Each adapter must pass contract, authorization, fault-injection, timeout, cancellation, duplicate-request, state-drift, and audit tests. Physical adapters additionally require independent safety analysis, emergency stop behavior, and staged deployment. No action capability is enabled merely because a model can generate a valid command.
