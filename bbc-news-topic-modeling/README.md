# Topic Modeling with LDA on BBC News

## Objective
Discover 5 topics in BBC news articles with Latent Dirichlet
Allocation and compare them with the original categories.

## Workflow overview
![KNIME workflow](lda-topic-modeling-workflow/workflow.svg)

## Dataset
BBC News: https://www.kaggle.com/c/learn-ai-bbc/
Columns used: `Text`, `Category`. Split: 80% train, 20% test.

## Steps
1. Load, filter columns and split the data
2. Preprocess: lowercase, tokenization, punctuation removal,
   stop word filtering, stemming
3. Extract 5 topics (Topic Extractor, Parallel LDA)
4. Name the topics (Rule Engine), evaluate (Scorer) and
   visualize (Pie Chart, Color Manager)
5. Repeat the extraction and evaluation on the test set


## Limitations
- The test branch fits a second LDA model instead of applying
  the trained one.
- There is no dedicated step to remove numbers.

## How to use
1. Download `lda-topic-modeling-workflow.knwf`.
2. In KNIME: File > Import KNIME Workflow.
3. Execute all nodes.

