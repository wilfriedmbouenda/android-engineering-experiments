# Two worked examples

The app (Pantry) and both modules are fictional. The scores are illustrative.

## Shopping list merge rules: 12 out of 14, Pilot (capped by gate 2)

| # | Criterion | Score | Why |
|---|---|---|---|
| 1 | Platform API coupling | 2 | Pure rules on lists and quantities. No platform calls. |
| 2 | Logic vs UI weight | 2 | Almost all rules, almost no UI. |
| 3 | Same behavior on both platforms | 2 | Both apps must merge lists the same way. |
| 4 | Change frequency | 2 | Rules change often and both apps need every change. |
| 5 | Ownership and review | 0 | Android wrote it. Nobody on the iOS side can review it yet. |
| 6 | iOS consumption surface | 2 | Two entry points with simple types. |
| 7 | Exit cost | 2 | Sits behind an interface. The old native code is still in the history. |

The total is 12, which is in the Share band. Criterion 5 scores 0, so gate 2 caps the result at Pilot. The first pilot task is to name an iOS reviewer.

## Barcode scanning screen: 4 out of 14, Keep native

| # | Criterion | Score | Why |
|---|---|---|---|
| 1 | Platform API coupling | 0 | Built on the camera and OS permissions. |
| 2 | Logic vs UI weight | 0 | Mostly screen and camera preview. |
| 3 | Same behavior on both platforms | 0 | Each platform has its own scanning conventions, on purpose. |
| 4 | Change frequency | 1 | Changes sometimes, often differently per platform. |
| 5 | Ownership and review | 1 | Android owns it. iOS can review it with help. |
| 6 | iOS consumption surface | 1 | A wrapper layer would be needed. |
| 7 | Exit cost | 1 | Moderate rework to go back. |

The total is 4, in the Keep native band. Gate 1 applies, and gate 2 applies too (criterion 1 scores 0).
