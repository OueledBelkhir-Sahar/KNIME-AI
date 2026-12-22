# Task 1: STEG Electricity Bill Calculation (KNIME)

## Objective
Compute the electricity bill of a standard low-voltage customer
in Tunisia, based on STEG's tariff structure, using a KNIME workflow.

## Workflow overview
![KNIME workflow](steg-electricity-bill-workflow/workflow.svg)

## Folder content
| Item | Description |
|---|---|
| `steg-electricity-bill-workflow/` | Workflow source folder |
| `steg-electricity-bill-workflow.knwf` | Exported workflow, ready to import |
| `README.md` | Documentation |

## Requirements
- KNIME Analytics Platform

## How to use
1. Download `steg-electricity-bill-workflow.knwf`.
2. In KNIME, choose **File > Import KNIME Workflow**.
3. Select the file and click **Finish**.
4. Open the workflow and enter the consumption (kWh)
   in the **Table Creator** node.
5. Execute all nodes.
6. Open the output of the last node to read the bill.



## Author
Sahar Oueled Belkhir