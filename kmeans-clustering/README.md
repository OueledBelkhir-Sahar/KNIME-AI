# K-Means Clustering

## Objective
Apply K-Means to 1000 synthetic points in 7 dimensions and
visualize the data using PCA.

## Workflow overview
![KNIME workflow](kmeans-clustering-workflow/workflow.svg)

## Steps
1. **Python Script**: generates 1000 points in 7 dimensions
   around 5 centers (`make_blobs`, `random_state=42`)
2. **k-Means**: groups the points into 5 clusters
3. **Value Counter**: counts the points in each cluster
4. **PCA**: reduces the data to 2 dimensions
5. **Color Manager**: assigns a color to each cluster
6. **Scatter Plot**: displays the two PCA components

## Results
| Cluster | Size |
|---|---|
| cluster_0 | 200 |
| cluster_1 | 400 |
| cluster_2 | 200 |
| cluster_3 | 99 |
| cluster_4 | 101 |


## Requirements
KNIME with the Python Script extension, `pandas` and
`scikit-learn`.

## How to use
1. Download `kmeans-clustering-workflow.knwf`.
2. In KNIME: File > Import KNIME Workflow.
3. Execute all nodes.
4. Open Value Counter and Scatter Plot.

