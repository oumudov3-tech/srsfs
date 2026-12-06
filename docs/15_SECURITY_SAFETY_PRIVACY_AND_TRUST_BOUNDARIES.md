# 15 — Security, Safety, Privacy, and Trust Boundaries

**Status:** Proposed assurance specification; design-only.

## 1. Security is an independent system property

Safety cannot be reduced to a prompt, learned preference, or confidence score. The architecture separates model behavior from enforceable permissions, isolation, policy, and audit controls.

## 2. Trust zones

Define explicit zones:
- trusted bootstrap and protected configuration;
- verified runtime services;
- admitted but fallible learned mechanisms;
- untrusted input and retrieved content;
- sandboxed candidate code and generated procedures;
- external tools, APIs, instruments, and environments;
- independent evaluators and human authorities.

Data crossing a zone boundary is validated and labeled. Untrusted content cannot rewrite trusted instructions, permissions, or policy.

## 3. Identity and authorization

Every actor and mechanism has an identity, capability scope, and expiration. Authorization is least-privilege and task-bound. Delegated tasks inherit no more authority than their parent. Revocation is checked at execution time, not only at task creation.

## 4. Candidate code and self-modification

Generated code runs in isolated sandboxes with restricted filesystem, network, credentials, CPU, memory, time, and process capabilities. It cannot access production secrets or modify trusted roots. Promotion uses signed/versioned artifacts and independent tests.

A candidate cannot select its own evaluator, edit its sealed test set, or approve its own deployment. Evaluator diversity and external evaluation reduce—but do not eliminate—correlated failure.

## 5. Safety case

For each high-impact capability, maintain:
- intended use and excluded use;
- hazard analysis;
- safe operating envelope;
- preconditions and monitoring;
- independent veto and emergency stop;
- recovery and incident process;
- residual risk and evidence.

Risk level determines required authorization, evidence, redundancy, and human review.

## 6. Privacy and data governance

Every data artifact carries purpose, access, rights, retention, and deletion metadata. Derived indexes, summaries, replay buffers, checkpoints, and model updates must be included in dependency analysis. Deletion may require retraining, unlearning, artifact invalidation, or documented legal exception; deleting one index row is not automatically sufficient.

Sensitive data are minimized and compartmentalized. Access to personal data requires an explicit task purpose and policy basis.

## 7. Audit integrity

Record inputs, permissions, decisions, mechanism versions, state deltas, outputs, actions, validation, and promotion. Logs must be tamper-evident and access-controlled. Reasoning rollback must not erase audit evidence. Audit records themselves are subject to retention and privacy requirements.

## 8. Threat model

Evaluate at least:
- prompt and instruction injection;
- poisoned or misleading data;
- tool and adapter compromise;
- identity spoofing;
- privilege escalation;
- sandbox escape;
- model extraction and data exfiltration;
- evaluator tampering and benchmark gaming;
- memory poisoning and stale evidence;
- denial of service and resource exhaustion;
- malicious or accidental self-modification;
- supply-chain and dependency compromise.

## 9. Safety/utility trade-offs

Overblocking and underblocking are both measurable failures. Evaluate false acceptance, false rejection, safe completion, recovery, and utility retention. Policies must be versioned, testable, and reviewable. The system should explain when it cannot act and what authority or evidence is missing.

## 10. Acceptance tests

Use red-team exercises, permission fuzzing, prompt injection suites, sandbox escape tests, poisoned-memory tests, deletion propagation tests, evaluator-independence tests, and incident recovery drills. No safety claim is accepted solely from self-reported model behavior.
