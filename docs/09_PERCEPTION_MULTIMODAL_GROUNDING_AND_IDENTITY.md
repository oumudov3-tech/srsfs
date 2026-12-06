# 09 — Perception, Multimodal Grounding, and Identity

**Status:** Proposed subsystem specification; design-only.

## 1. Responsibility

Perception transforms incoming signals into task-relevant candidate structures while preserving the original evidence. It does not turn sensory predictions into facts. Its outputs are hypotheses with source references, uncertainty, validity scope, and transformation lineage.

The system supports text, tables, source code, images, audio, video, spatial data, sensor streams, and future modalities through modality-specific front ends and shared semantic interfaces. A universal encoder is not assumed.

## 2. Ingestion protocol

For every input:
1. identify source, acquisition path, timestamp, modality, format, and rights;
2. preserve original bytes or a durable content-addressed reference;
3. validate integrity and basic format constraints;
4. attach sampling, units, coordinate frame, language, and recording conditions when known;
5. create derived views without overwriting the original;
6. record parser/encoder versions and information loss;
7. mark missing metadata as unknown rather than inventing it.

Streaming input is segmented into bounded chunks with overlap and temporal links. Chunk boundaries must not be treated as semantic event boundaries.

## 3. Modality-native encoders

Each modality has specialized learned and/or deterministic transformations:
- vision: geometry, appearance, motion, segmentation proposals, spatial relations;
- audio: acoustic events, speech hypotheses, speaker-change hypotheses, timing, prosody;
- video: temporal events, tracked entities, actions, scene transitions;
- language: syntax, discourse, reference, intent and meaning hypotheses;
- tables: schema, units, missingness, statistical structure;
- code: syntax tree, types, dependencies, control/data flow, executable behavior where sandboxed;
- sensors: calibrated measurements, sampling, noise models, coordinate frames.

Outputs remain linked to the original signal. Encoder confidence is not source truth.

## 4. Cross-modal alignment

Alignment hypotheses may connect a spoken phrase, visible entity, sensor event, and symbolic label. Each alignment records:
- candidate identity and alternatives;
- temporal/spatial correspondence;
- evidence sources;
- alignment method and version;
- uncertainty and ambiguity;
- whether identity is persistent or local to the task.

A shared embedding or co-occurrence is not sufficient to establish identity. High-impact identity resolution requires corroborating evidence or explicit uncertainty.

## 5. Object, event, and scene construction

The system may construct entities, parts, properties, relations, events, actions, scenes, and trajectories when useful. Entity identity is tracked across time with explicit uncertainty. Occlusion, viewpoint change, duplicate objects, and ambiguous references must be handled as unresolved hypotheses rather than forced merges.

Events include temporal extent, participants, preconditions, effects, and evidence. Event boundaries are task-dependent and may be revised. Relations carry semantic types and directionality; spatial, temporal, causal, ownership, and linguistic relations must not be conflated.

## 6. Grounding and calibration

A representation is grounded to the degree that it maintains reliable correspondence with source observations, measurements, actions, or externally validated references within a stated domain. Grounding is not binary and should be evaluated per task family.

Calibration tests include:
- object/identity precision and recall;
- temporal localization;
- cross-modal correspondence;
- quantity and unit extraction;
- robustness to noise, occlusion, adversarial inputs, and distribution shift;
- confidence calibration and selective abstention;
- information retained by each transformation.

## 7. Perceptual disagreement and revision

Independent encoders may disagree. The system preserves alternative interpretations, compares their source support, and selects further observation when decision-relevant. It must not average incompatible symbolic identities or event semantics.

A new observation can revise an interpretation while preserving the original record and prior interpretation version. Downstream artifacts are marked stale when their dependencies change.

## 8. Active perception

The controller can request a different view, zoom, replay, sample rate, sensor reading, or clarification if permitted. It evaluates expected task benefit, measurement reliability, cost, privacy, safety, and reversibility. It does not gather data merely because uncertainty exists.

## 9. Acceptance criteria

A modality front end is admitted only with declared data domain, supported formats, output semantics, failure modes, benchmark coverage, rights policy, compute profile, and calibration results. Cross-modal bridges require independent alignment tests. No modality is considered generally solved because it performs well on one dataset.
