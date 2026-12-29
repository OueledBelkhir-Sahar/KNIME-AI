# Neuro-Fuzzy Control of Smart Home Electrical Appliances

Lab project AI-P1 (KNIME).

## Objective
Predict energy consumption and solar generation with neural
networks, then use fuzzy logic to make energy management
decisions.

## Workflow overview
![KNIME workflow](Smart-Home-energy/workflow.svg)


**[Download the KNIME workflow](smart-home-workflow.knwf)**


1. Energy consumption prediction (Keras)
2. Solar generation prediction (Keras)
3. Data merging, normalization, battery and grid price values
4. Fuzzification: energy demand, solar generation, battery
   level, grid price, time of day
5. Fuzzy rules and defuzzification
6. Export of the results (CSV Writer)

## Folder content
| Item | Description |
|---|---|
| `smart-home-workflow.knwf` | KNIME workflow |
| `data/load_power_unit_1.csv` | Energy consumption data |
| `data/pv_power_unit_1.csv` | Solar generation data |
| `data/smart_home.csv` | Output results |

## Requirements
- KNIME Analytics Platform
- KNIME Deep Learning (Keras) extension
- Python environment configured for Keras

## How to use
1. Download this folder, including `data`.
2. In KNIME: File > Import KNIME Workflow, then select the
   `.knwf` file.
3. Open each CSV Reader and select the matching file in `data`.
4. Set the output path in the CSV Writer.
5. Execute all nodes (training may take some time).

## Results
| Model | R² | MAE | RMSE |
|---|---|---|---|
| Consumption | 0.928 | 0.023 | 0.038 |
| Solar | 0.944 | 0.023 | 0.053 |

