# Task 6: Customer Churn Prediction with ANN (KNIME)

## Objective
Predict the probability that a bank customer will leave (churn).

## Workflow overview
![KNIME workflow](churn-prediction-workflow/workflow.svg)

## Dataset
`Churn_Modelling.csv`, target column: `Exited` (1 = churn).

## Pipeline
1. Load the data (CSV Reader)
2. Remove unused columns (Column Filter)
3. Encode categorical variables (One to Many)
4. Normalize numeric features (Normalizer)
5. Split into train and test sets (Table Partitioner)
6. Build and train the network (Keras layers and Learner)
7. Predict on the test set (Keras Network Executor)
8. Convert probabilities to classes (Rule Engine)
9. Evaluate (Scorer)


## Requirements
KNIME with the Deep Learning (Keras) extension and a
configured Python environment.

## How to use
1. Import `churn-prediction-workflow.knwf` in KNIME.
2. Execute all nodes.
3. Open **Scorer** to see the results.
