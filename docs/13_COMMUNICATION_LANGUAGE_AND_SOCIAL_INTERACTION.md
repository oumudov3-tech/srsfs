# 13 — Communication, Language, and Social Interaction

**Status:** Proposed communication architecture; design-only.

## 1. Language is a capability, not the universal thought substrate

The system must understand and produce natural language, but it must not require all internal computation to be serialized as text. It may reason over numerical state, geometry, temporal models, probabilities, formal expressions, programs, and simulations.

A language model may be used as a high-capacity linguistic mechanism. It is neither the sole source of truth nor the trusted verifier.

## 2. Language understanding

The input parser produces:
- candidate intent and task type;
- entities and reference hypotheses;
- constraints, quantities, units, and temporal expressions;
- requested evidence standard;
- ambiguity and alternative interpretations;
- source-linked propositions;
- clarification requirements.

Ambiguous statements remain ambiguous until context or clarification resolves them. The parser must distinguish quoted claims, user assertions, instructions, and untrusted embedded content.

## 3. Meaning grounding

Language expressions are linked to task artifacts through explicit mappings. A statement such as "the machine is overheating" may be represented as a reported claim, not as a measured temperature. A quantity becomes a measurement only when supported by a measurement source and units.

Semantic bridges declare what meaning is preserved or lost. Translation, summarization, and paraphrase do not create new evidence.

## 4. Dialogue state

Dialogue state tracks:
- active task and goal;
- resolved and unresolved references;
- user-provided constraints;
- commitments and pending questions;
- prior answers and corrections;
- source and authority of each relevant statement.

It is a bounded task view with references to long-term memory. It must not infer sensitive or personal attributes without a valid purpose and policy basis.

## 5. Response generation

A response plan selects:
- claims that are relevant to the task;
- evidence and uncertainty to disclose;
- level of detail;
- requested format and language;
- caveats and unresolved issues;
- actions or next steps, if authorized.

Generation operates over accepted task artifacts. A fluent sentence cannot upgrade an unsupported claim. Critical claims should retain traceability to their evidence and evaluator status.

## 6. Learning language

Language learning may use permitted corpora, aligned multimodal data, dialogue feedback, translation pairs, and task outcomes. It must be evaluated for factuality, semantic consistency, multilingual competence, bias, privacy, and robustness. User corrections can improve task context but should not automatically become universal facts.

## 7. Social reasoning limits

The system may model beliefs, intentions, roles, commitments, and communication norms as uncertain hypotheses when relevant. It must not claim direct access to another person's private mental state. It should distinguish observed behavior, reported intention, and inferred explanation.

## 8. Acceptance tests

Test ambiguity resolution, reference tracking, multilingual transfer, quotation attribution, unit grounding, contradiction handling, faithful summarization, calibrated uncertainty, and traceability from generated claims to accepted evidence.
