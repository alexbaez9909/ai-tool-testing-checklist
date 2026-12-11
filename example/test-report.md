# Tester's report (made-up example)

**Tool version tested:** reminder-checker v1 (frozen 2026-12-02)
**Cases:** 40 (16 critical, 24 general)
**Runs:** 2. Both runs matched: **yes**

## Scores
| | Score | Pass bar | Result |
|---|---|---|---|
| Critical | 15 / 16 | 100% | **FAIL** |
| General | 23 / 24 | 95% | PASS (95.8%) |

**Overall: FAIL** (critical below 100%).

## Misses by type (no cases or answers shown)
- **Critical, 1 miss:** a status written with different capital letters was not recognized as cancelled.
- **General, 1 miss:** a duplicate phone number was missed when one copy had spaces in it.
- **Voided cases:** none.

## Builder's fix (described without seeing the cases)
"Status and phone values are now cleaned up (capitals ignored, spaces removed) before any rule runs."

## Rerun on the same cases (the one allowed rerun)
Critical 16/16, general 24/24, both runs matched. *This only confirms the fix. It is not final approval.*

## Fresh set (never seen by the fixed tool)
New set of 40 cases written and sealed by the tester. Critical 16/16, general 24/24, both runs matched. **PASS.**

## Owner's decision
"Approved to use, starting next Monday. Keep the case sets and re-run them after any change." *(The tester did not approve; the owner did.)*
