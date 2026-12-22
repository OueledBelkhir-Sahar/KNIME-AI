# Task 5: XOR Problem with Neural Networks (KNIME)

## Objective
Solve the XOR logic gate and compare three learning rules.

## Workflow overview
![KNIME workflow](xor-learning-rules-workflow/workflow.svg)

## XOR truth table
| x1 | x2 | Output |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

## Learning rules
- **Hebbian**: a weight grows when input and output are
  active together.
- **Rosenblatt perceptron**: weights are corrected when the
  prediction is wrong.
- **Gradient descent**: weights are updated to minimize a loss
  function (multi-layer network).

## Results
| Method | Accuracy | Comment |
|---|---|---|
| Hebbian | ... | |
| Perceptron | ... | |
| Gradient descent | ... | |

## Requirements
- KNIME Analytics Platform
- KNIME Deep Learning (Keras) extension
- Python environment configured for Keras

## How to use
1. Import `xor-learning-rules-workflow.knwf` in KNIME.
2. Install the missing extensions if KNIME asks.
3. Execute all nodes.
4. Compare the outputs of the three branches.
