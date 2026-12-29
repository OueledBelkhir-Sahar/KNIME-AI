## Linear Regression (KNIME)

## Objective
Generate synthetic data, preprocess it and estimate the
coefficients of a linear model.

## Workflow overview
![KNIME workflow](Linear_Regression_workflow/workflow.svg)

## Steps
1. Generate the random variables `x1` and `x2`
2. Plot their histograms
3. Apply the Normalizer nodes to `x1` and `x2`
4. Compute `y = -x1 + 3.5*x2` from the normalized values
5. Fit a linear regression model

## Results
| Term | Coefficient | Std. Error |
|---|---|---|
| x1 | -1 | 4.36e-17 |
| x2 | 3.5 | 1.50e-16 |
| Intercept | -6.88e-15 (≈ 0) | 8.63e-17 |

R² = 1, Adjusted R² = 1



## How to use
1. Download `linear-regression-workflow.knwf`.
2. In KNIME: File > Import KNIME Workflow.
3. Execute all nodes.
