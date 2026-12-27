# Cycle — [NUMBER]

- **Family:** BOLA/IDOR | BUSINESS LOGIC | RACE CONDITION
- **Endpoint:** `[METHOD] /fictional-path`
- **Actor / Resource / Operation:**
- **Boundary:** Identity | Ownership | Permissions | State | Value | Time
- **Hypothesis / Oracle:** falsifiable invariant and independent final-state check
- **Baseline:** legitimate behavior and initial state
- **Minimal mutation:** one variable only
- **Evidence:** sanitized requests/responses; before/after Oracle
- **Outcome:** CONFIRMED | PASSED | INCONCLUSIVE | EVIDENCE_EXHAUSTED
- **Technical conclusion:** strictly evidence-based
- **Trigger / Deep Dive:** reproducible anomaly or reason to pivot
- **Next action:** ROTATE | REPORT | REVIEW ANOMALY

> Internal-use template: never publish production identifiers, credentials, or third-party data.
