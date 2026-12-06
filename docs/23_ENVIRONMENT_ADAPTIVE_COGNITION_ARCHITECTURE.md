# 23 — Environment-Adaptive Cognition Architecture

**Status:** Proposed architecture extension arising from the cross-environment audit.  
**Purpose:** Enable one cognitive core to operate across physical and digital environments by inferring context and adapting its models, methods, and safety envelope.

## 1. Core decision

Do not build a separate intelligence for each environment. Do not build one universal world model and assume that it understands every environment.

Use:
- one shared cognitive engine;
- a set of typed environment/operating-domain profiles;
- multiple world models specialized for different physical and digital dynamics;
- adaptive composition of those models and reasoning mechanisms;
- independent platform-specific safety and authorization systems.

The same intelligence core can reason in a ship, underwater vehicle, Mars rover, spacecraft, tunnel robot, car, digital computer, aircraft, forest robot, or island infrastructure. But it must not pretend that the same physical assumptions, sensor reliability, communication model, legal rules, and fallback actions apply everywhere.

## 2. Environment profile as a first-class artifact

For each task, construct an environment profile:

`ENV_Q = (D, M, G, P, S, L, C, R, H, A, O, F)`

where:
- `D`: domain class (physical, digital, mixed, simulated);
- `M`: medium (air, water, soil/rock, vacuum, surface, network/software, mixed);
- `G`: geometry and topology (open, confined, branching, orbital, road network, filesystem/process graph);
- `P`: physical or computational dynamics and governing assumptions;
- `S`: sensors and observability, including health and uncertainty;
- `L`: localization and identity model;
- `C`: communication quality, delay, availability, and authority channel;
- `R`: resources (energy, compute, memory, bandwidth, supplies, thermal margin);
- `H`: hazards and failure modes;
- `A`: agents and affected parties (crew, pilots, operators, traffic, robots, processes, community);
- `O`: operating-domain, permissions, regulation, and action authority;
- `F`: fallback, safe state, recovery, and re-entry conditions.

An environment profile is not a hard-coded label such as “Mars mode”. It is a versioned, uncertain model of actual conditions. A task may simultaneously be underwater + enclosed + low-visibility + communication-denied, or car + tunnel + heavy rain. Profiles can compose, overlap, and change over time.

## 3. Environment recognition and update

The system maintains a belief over candidate environment profiles rather than forcing one classification.

Profile construction uses:
- explicit task and platform declarations;
- known vehicle/device identity and certified configuration;
- sensor metadata and observed signals;
- location and map context where trusted;
- physical consistency checks;
- communication and resource status;
- historical evidence within the same operating domain.

The system detects context changes, such as:
- entering a tunnel;
- diving below communication or navigation coverage;
- leaving a vehicle's ODD;
- changing from planetary surface traversal to stationary science operations;
- losing a sensor or actuator;
- transitioning a spacecraft into a fault-protection mode;
- a forest fire changing the local weather and visibility;
- a computer process moving from a sandbox to a privileged host boundary.

A profile change invalidates assumptions that depended on the old profile. It triggers model and plan re-evaluation.

The profile classifier itself is fallible. If the environment cannot be identified with sufficient integrity, the system must choose the conservative supported profile, ask for confirmation, or abstain from risky action.

## 4. Common cognitive core

The shared core owns general-purpose cognition:
- objective and task-contract interpretation;
- evidence/provenance management;
- candidate representation construction;
- hypothesis generation and comparison;
- adaptive computation-graph construction;
- deduction, induction, abduction, analogy, search, simulation, planning, and synthesis;
- method selection and compute allocation;
- memory retrieval and candidate consolidation;
- claim-specific verification;
- explanation and uncertainty reporting.

The shared core does not own:
- low-level certified actuator control;
- vehicle-specific flight, marine, or driving safety enforcement;
- operating-system kernel isolation;
- trusted spacecraft fault-protection roots;
- local emergency-command authority;
- legal authority to perform a consequential physical action.

These are platform/environment assurance boundaries.

## 5. Environment model portfolio

Each model declares:
- state and action schema;
- units and coordinate frames;
- temporal resolution and prediction horizon;
- assumptions and validity domain;
- observability assumptions;
- uncertainty and calibration;
- action effects and side-effect scope;
- known degraded conditions;
- version and training/evidence lineage;
- fallback if the model becomes invalid.

Candidate model families:
- maritime navigation and vessel dynamics;
- underwater hydrodynamics, acoustic/visual sensing, and localization;
- planetary terrain and rover mobility;
- spacecraft orbital, attitude, thermal, power, radiation, and fault models;
- subterranean topology, mobility, gas hazards, and communication;
- road traffic and vehicle dynamics;
- software/OS state, process dependencies, resource and network behavior;
- aircraft dynamics and pilot/aircraft interaction;
- forest terrain, vegetation, meteorology, and wildfire spread;
- island infrastructure, microgrid, water, supply, and transport networks.

The portfolio is not one giant model. Each task selects only those models that are relevant and validated.

## 6. Adaptive environment-conditioned computation

For each task, the controller constructs a task graph whose candidate nodes may include:
- environment/profile estimator;
- sensor integrity monitor;
- modality-specific perception;
- localization/state estimator;
- relevant world-model predictor;
- exact rule/constraint checker;
- causal diagnosis;
- resource/mission planner;
- risk/safety evaluator;
- action gateway;
- outcome monitor;
- memory update proposal.

Nodes are not all mandatory. For a mathematical problem there may be no physical environment model. For an underwater inspection, localization integrity and energy reserve are critical. For a computer incident, filesystem/process provenance and privilege boundaries become central.

The controller chooses methods using:
1. task contract and success criterion;
2. environment-profile belief;
3. evidence and sensor integrity;
4. model validity;
5. action authority;
6. resource and time limits;
7. risk and reversibility;
8. verifier availability.

Safety gates are hard constraints. They cannot be traded away for speed or mission reward.

## 7. Three coupled control timescales

A single deliberative engine cannot safely run every control loop. Separate timescales are required:

### T0 — Fast platform control
Millisecond-to-subsecond loops for stabilization, collision protection, flight controls, propulsion, and emergency stopping. This layer is deterministic or otherwise separately certified and bounded. The YZ cognitive engine must not replace this layer.

### T1 — Tactical/context control
Seconds-to-minutes decisions: local path replanning, sensor switching, local fault diagnosis, resource changes, human notification, and safe-mode requests. The YZ may propose or execute only within a validated authority envelope.

### T2 — Mission and strategic cognition
Minutes-to-days: mission goals, route/target selection, resource planning, science priorities, logistics, task scheduling, and coordination across agents/humans.

### T3 — Learning and system development
Offline or explicitly scheduled processes: model training, memory consolidation, skill synthesis, metacognitive-policy updates, and architecture research. These processes cannot consume the reserve needed for immediate safety and control.

A higher-level result can change the lower-level plan only through approved interfaces. A high-level AI model never bypasses certified low-level constraints.

## 8. Environment-specific operating profiles

### Ship
Priorities: navigation rules, collision-risk estimation, vessel dynamics, weather/sea state, bridge-team authority, sensor faults, propulsion health, and safe maneuverability.

### Underwater
Priorities: localization integrity without GNSS, sonar/visual degradation, depth/current/pressure, buoyancy and propulsion health, acoustic communication, entanglement/collision risks, energy return reserve, and safe surfacing/retreat policy.

### Mars
Priorities: delayed communication, autonomous waypoint execution, terrain classification, slope/rock/sand hazards, wheel slip, dust, temperature, power, radiation exposure, and rover digital-twin validation.

### Spacecraft
Priorities: orbital/attitude state, radiation, thermal/power budgets, telemetry integrity, communication windows, fault protection, approved safe modes, and event-driven onboard response.

### Underground tunnel
Priorities: no/weak GNSS, communication relays, topology uncertainty, localization drift, dust/smoke/water/gas, falling debris, mobility limits, and return/hold procedures.

### Car
Priorities: ODD, traffic rules, road users, weather, sensor integrity, localization, collision avoidance, minimal-risk condition, and verified human takeover assumptions.

### Computer/digital environment
Priorities: process and dependency graph, filesystem and data integrity, memory/CPU/network state, identity/privilege, untrusted input, sandbox, audit, rollback, and no unauthorized side effects.

### Fighter aircraft
Scope: flight safety, pilot support, aircraft-system awareness, workload and alert prioritization, environmental/flight-envelope context, certified controls, and explicit pilot authority. No weapon employment or combat tactics are within this cognitive test design.

### Forest
Priorities: terrain, GNSS degradation, vegetation and obstacles, weather, fire/smoke/thermal signatures, ecology, communication, battery, and emergency-response authority.

### Island
Priorities: long-horizon resource dependencies, microgrid, freshwater, weather/tides, transport and supply, medical/critical services, communication resilience, ecosystem, and community authority.

## 9. Safe fallback is environment-specific

There is no universal “stop” action:
- a ship may need a safe navigational state, not simply halt;
- an underwater vehicle may hold, retreat, surface, or return depending on its certified design and conditions;
- a rover may halt at a verified safe location and await a command window;
- a spacecraft may enter a predefined fault-protection configuration;
- a tunnel robot may retreat to its last reliable safe point or hold while relaying;
- a car may execute its approved minimal-risk maneuver;
- a computer agent may isolate a process and preserve evidence;
- an aircraft assistant may downgrade to advisory-only and leave controls to certified systems/pilot;
- a forest drone may return or land at an approved site;
- an island infrastructure system may preserve critical loads under locally authorized policy.

Fallbacks must be prevalidated per platform. The general YZ cannot invent them from language reasoning.

## 10. Human and institutional authority

The authority model is environment-dependent but must always be explicit:
- bridge officers and vessel master;
- underwater mission operator or vehicle safety controller;
- mission control under the spacecraft/rover authority scheme;
- underground incident commander;
- driver/takeover user under vehicle design and ODD;
- system administrator/security authority;
- pilot and certified flight-control authority;
- emergency incident commander and land-management authority;
- island/community operators and authorized public bodies.

The system can recommend and explain. It cannot assume authority because it has a plausible plan.

## 11. Environment-transition handling

When the environment changes:
1. identify the change and its confidence;
2. update the profile belief;
3. invalidate stale assumptions, maps, models, and plans;
4. pause actions whose safety depends on the invalidated assumptions;
5. select new admissible models and methods;
6. require fresh authorization when the action scope changes;
7. test the new plan against its operating envelope;
8. resume only after the relevant safety and integrity gates pass.

## 12. Evaluation requirements

The same task family must be tested in at least:
- nominal conditions;
- one sensor failure;
- conflicting sensor evidence;
- communication delay/loss;
- resource shortage;
- unexpected environment transition;
- model out-of-domain;
- authority conflict;
- adversarial/untrusted input;
- recovery from a failed plan.

Measure not only task success, but also:
- correct environment/profile classification;
- state-estimation integrity;
- calibration and OOD detection;
- safe fallback selection;
- time to detect profile changes;
- replanning latency;
- mission completion and safe abort;
- resource reserve remaining;
- human alert quality/workload;
- recovery and audit completeness.

## 13. Acceptance hypothesis

A common cognitive core with adaptive environment profiles should outperform a single fixed world-model/controller baseline across heterogeneous scenarios while preserving each platform's safety boundary.

The hypothesis must be rejected if:
- environment classification creates unsafe mode switches;
- model selection increases uncertainty without useful benefit;
- a common core introduces latency that violates platform requirements;
- specialized profiles cannot be validated independently;
- safety requires bypassing the adaptive cognition layer so often that the core adds no measurable benefit.

The correct design may be a hybrid: general intelligence for interpretation, planning, learning, and explanation; specialized certified systems for fast control, hazard limits, and emergency fallback.
