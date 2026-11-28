# CLAIM_STATUS — ADL-Portfolio-Census

**Classification:** RESEARCH (governance census tool)
**Claim Level:** ≤ 1 (deterministic structure over locked 2026-09-04 snapshot)
**Status:** RUNNABLE SKETCH — NOT A LIVE CRAWLER OR COMPLETENESS PROOF
**Last Verified:** 2026-11-28
**Governing source:** [ADL-Governance](https://github.com/beyond-repair/ADL-Governance)

## Allowed claims

| Feature | State |
|---------|-------|
| Deterministic SCAN → FORK → ANCHOR over locked inventory | IMPLEMENTED / TESTED (local engine + pytest; CI present) |
| Locked 2026-09-04 snapshot of 42 classified rows | VERIFIED as of that date only (SNAPSHOT_DATE == 2026-09-04) |
| Structural validator (unique name, cluster in CLUSTERS, lifecycle in LIFECYCLES, claim integer 0–5, etc.) | VERIFIED by engine and tests |
| Package version 0.1.2; CI workflow present | IMPLEMENTED |

## Forbidden / not claimed

| Claim | Status |
|-------|--------|
| Live GitHub crawler or current portfolio completeness | **UNSUPPORTED** — inventory locked at 42 rows; live search now 90 |
| Claim elevation from green CI | **FORBIDDEN** — CI green does not raise claim level |
| Physical or product claims | **NOT CLAIMED** |
| Equivalence to current live census | **UNSUPPORTED** |

## Evidence

- README.md explicitly states RESEARCH / Claim ≤1 / locked snapshot / not live completeness.
- Tree: census/engine.py, inventory.py, tests/test_census.py, .github/workflows/ci.yml, docs/SWEEP-227.md.
- No CLAIM_STATUS.md prior to this pass.
- Aligns with CLAIM_VALIDATION policy (default Level 1 for structural/software; no physics claims).

**GitHub archive flag:** not set (operator-only).
