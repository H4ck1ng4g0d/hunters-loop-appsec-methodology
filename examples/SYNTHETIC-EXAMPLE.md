# Synthetic Cycle — Ownership Boundary

**Environment:** Locally created fictional API. Both users and all identifiers are invented.

- **Family:** BOLA/IDOR
- **Actor:** Lab user A
- **Resource:** Lab user B's basket `basket-b`
- **Action:** Update quantity on `item-b1`
- **Boundary:** Ownership
- **Hypothesis:** If the backend validates only that an item belongs to a basket but not who owns the basket, A may update B's item.
- **Oracle:** A separate authorized GET as B checks the persisted quantity.
- **Baseline:** B's item has quantity 4.
- **Minimal mutation:** In A's valid operation, substitute only the target resource identifiers belonging to B (basket and item are a single linked resource selection).
- **Example vulnerable outcome:** API responds 200; authorized GET as B shows quantity 9.
- **Example protected outcome:** API rejects unauthorized update; authorized GET as B remains 4.
- **Conclusion:** Only the independent final-state GET establishes impact. These are fictional lab results, not a production finding.

See the [public educational BOLA/IDOR laboratory](https://github.com/H4ck1ng4g0d/bola-idor-lab) for runnable code.
