# Task 3: Fuzzy Candidate Selection (KNIME)

## Objective
Decide whether a master's program applicant is accepted,
using fuzzy logic.

## Workflow overview
![KNIME workflow](candidate-selection-workflow/workflow.svg)

## Inputs (0 to 10)
- **Application**: Weak, Moderate, Good, Strong
- **Interview**: A (lowest), B, C, D (highest)

## Output
- **Decision**: Rejected or Accepted

## Rules
| Application \ Interview | A | B | C | D |
|---|---|---|---|---|
| Weak | Rejected | Rejected | Rejected | Accepted |
| Moderate | Rejected | Rejected | Accepted | Accepted |
| Good | Rejected | Accepted | Accepted | Accepted |
| Strong | Accepted | Accepted | Accepted | Accepted |

## How to use
1. Import `candidate-selection-workflow.knwf` in KNIME.
2. Enter the candidates' scores in **Table Creator**.
3. Execute all nodes.
4. Read the results in **Table View**.

