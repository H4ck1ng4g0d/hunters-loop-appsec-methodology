# Hunter's Loop 11.0 — Boundary-First API Security Research

A bilingual, evidence-driven methodology for **authorized** API security assessment. Built to make hypotheses falsifiable, keep test traffic minimal, and distinguish an HTTP response from a verified security impact.

> **Scope:** Educational methodology and synthetic examples only. No private bug bounty details, production identifiers, unpublished findings, or reusable exploit payloads.

## Core principle

**An HTTP 200 is not proof of impact. The independent Oracle decides.**

The Oracle is a trustworthy check of the final resource or business state, performed independently from the response to the tested operation.

## Priority

**Money → Accounts → Data** (impact prioritization, not a severity scoring system).

## Security boundaries

| Boundary | Key question | Example invariant |
| --- | --- | --- |
| Identity | Who is authenticated? | The subject comes from a verified server-side session. |
| Ownership | Who controls the object? | Basket B cannot be modified by account A. |
| Permissions | Is the action allowed? | Only authorized roles can perform an administrative transition. |
| State | Is the workflow transition valid? | A simulated order cannot be placed without prerequisites. |
| Value | Who controls economic values? | The backend derives the price from a trusted catalog. |
| Time | Is the invariant safe under concurrency? | Parallel increments cannot exceed a quota. |

## Research loop

1. Select one operation and family (**BOLA/IDOR**, **Business Logic**, or **Race Condition**).
2. Define actor, resource, action, and expected state transition.
3. Identify the security boundary and the invariant to protect.
4. Capture a real baseline and define the independent Oracle.
5. Establish ownership with controlled test accounts when relevant.
6. State a single falsifiable hypothesis.
7. Record the legitimate baseline response **and resulting state**.
8. Change one variable at a time; use minimal authorized requests.
9. Re-query the state independently; distinguish response from effect.
10. Assign an evidence-supported outcome.
11. Decide: report, revisit a reproducible anomaly, or rotate.

## Outcome taxonomy

| Outcome | Meaning |
| --- | --- |
| `CONFIRMED` | Independent Oracle proves a security invariant was violated. |
| `PASSED` | Oracle proves the invariant held for the executed test. |
| `INCONCLUSIVE` | Evidence cannot determine whether the invariant held. |
| `EVIDENCE_EXHAUSTED` | Further useful validation is unavailable within the authorized evidence or safe testing budget. |

A successful HTTP response with **no prohibited state change** is not a confirmed vulnerability.

## Pivot strategy

- Repeated BOLA/IDOR `PASSED` outcomes → examine different **business-value or state boundaries**, not endlessly mutate identifiers.
- Exhausted sequential logic checks → evaluate **concurrency invariants** in a controlled environment and within program limits.
- No meaningful boundary or Oracle → **rotate** to a different operation, endpoint, or authorized target.
- A novel response without persisted impact → record the anomaly, do not claim a finding.

## Evidence quality

For each test, preserve: authorized scope, baseline, identity and ownership proof (when applicable), one-variable mutation, request/response, independent Oracle, state before/after, outcome, and mitigation hypothesis. Keep sensitive IDs and tokens in private records, never in the public repository.

## Practical materials

- [Spanish methodology](docs/METHODOLOGY-ES.md)
- [English methodology](docs/METHODOLOGY-EN.md)
- [Cycle template (Spanish)](templates/CYCLE-ES.md)
- [Cycle template (English)](templates/CYCLE-EN.md)
- [Synthetic example](examples/SYNTHETIC-EXAMPLE.md)
- [Disclosure checklist](docs/DISCLOSURE-CHECKLIST.md)

## Related public educational laboratories

- [Race Condition / TOCTOU Lab](https://github.com/H4ck1ng4g0d/ecommerce-race-condition-lab)
- [BOLA/IDOR Lab](https://github.com/H4ck1ng4g0d/bola-idor-lab)
- [E-commerce Business Logic Lab](https://github.com/H4ck1ng4g0d/ecommerce-business-logic-lab)

## Ethical boundaries

Use this method only against systems for which testing is explicitly authorized. Observe scope, rate limits, test-account restrictions, and disclosure rules. This public repository contains no real target request bodies or unreleased report details.

## Attribution

Research framework documented by the repository maintainer, informed by hands-on authorized API security research and the development of the linked educational laboratories.
