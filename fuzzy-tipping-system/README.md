# Task 2: Fuzzy Tipping System (KNIME)

## Objective
Compute a tip from food and service ratings (0 to 10)
using fuzzy logic.

## Workflow overview
![KNIME workflow](fuzzy-tipping-workflow/workflow.svg)

## Membership functions (trapezoidal)
| Variable | Set | Parameters |
|---|---|---|
| Food | Rancid | 0, 0, 2, 4 |
| Food | Delicious | 6, 8, 10, 10 |
| Service | Poor | 0, 0, 2, 4 |
| Service | Good | 3, 4, 6, 7 |
| Service | Excellent | 6, 8, 10, 10 |
| Tip | Cheap | 0, 0, 1, 3 |
| Tip | Average | 2, 4, 6, 8 |
| Tip | Generous | 7, 9, 10, 10 |

## Rules
1. IF food is Rancid OR service is Poor THEN tip is Cheap
2. IF service is Good THEN tip is Average
3. IF food is Delicious OR service is Excellent THEN tip is Generous

## How to use
1. Import `fuzzy-tipping-workflow.knwf` in KNIME
   (File > Import KNIME Workflow).
2. Enter the food and service ratings in **Table Creator**.
3. Execute all nodes.
4. Read the tip in **Table View**.
