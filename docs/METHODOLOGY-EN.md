# Hunter's Loop 11.0 — Boundary First

## Goal

Perform authorized API security research using **falsifiable hypotheses**, a single variable per test, an **independent Oracle**, and evidence-based decisions. Impact priority: **Money → Accounts → Data**.

## Security boundaries

- **Identity:** Who is authenticated and what is the trusted source of identity?
- **Ownership:** Who owns the resource?
- **Permissions:** Is this action allowed for this actor?
- **State:** Is this business workflow transition valid?
- **Value:** Does the backend derive economic values from trusted sources?
- **Time:** Does the invariant survive concurrency?

## Operational loop

1. Select operation and family: BOLA/IDOR, Business Logic or Race Condition.
2. Define actor, resource, action, and expected transition.
3. Identify security boundary and invariant.
4. Prepare the HTTP request and an independent Oracle.
5. Establish ownership using controlled accounts, when relevant.
6. State an exact falsifiable hypothesis.
7. Run the legitimate baseline and verify its resulting state.
8. Modify one variable only, minimizing authorized traffic.
9. Compare the HTTP response with independently observed persisted state.
10. Classify: CONFIRMED, PASSED, INCONCLUSIVE, EVIDENCE_EXHAUSTED.
11. Decide: REPORT, REVIEW ANOMALY, or ROTATE.

## The Oracle is the rule

**HTTP 200 ≠ confirmed security impact.** Confirmation requires an independently verified violation of the invariant. A successful response without unauthorized state change is not CONFIRMED.

## Pivot strategy

- Repeated BOLA/IDOR PASSED: pivot toward **value, state or permission boundaries**.
- Sequential business logic exhausted: consider **time and concurrency** within the approved test budget.
- No useful boundary or Oracle: rotate operations, endpoints or authorized programs.
- Non-reproducible anomaly: keep it INCONCLUSIVE, do not inflate impact.

## Evidence discipline

Record scope, baseline, ownership proof, modified variable, request/response, before-and-after state, Oracle, outcome, and possible mitigation. Keep real identifiers and tokens **out of GitHub**.
