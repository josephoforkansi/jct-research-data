# JCT Experimental Results

This directory contains experimental outputs generated during evaluation
of the JCT semantic code search system.

JCT (Joseph Code Tool) is an intent-based semantic code search system
for Python that combines Abstract Syntax Tree (AST) analysis with
dense semantic vector embeddings to retrieve code based on meaning and
behavioral intent rather than exact keyword matching.

The purpose of this directory is to preserve evaluation artifacts,
support reproducibility, and document retrieval performance across
multiple benchmark runs.

---

## Directory Structure

```text
results/
├── eval_runs/
│   ├── 2026-02-24_23-...
│   ├── 2026-04-15_run_01/
│   ├── 2026-04-15_run_02/
│   └── ...
│
└── README.md
```

Each timestamped directory represents a separate evaluation run.

---

## Evaluation Metrics

JCT uses multiple retrieval metrics to evaluate semantic search quality.

### Precision@5

Precision@5 measures the proportion of relevant results among the top
five retrieved code snippets.

A higher Precision@5 score indicates that the system consistently returns
relevant implementations near the top of the ranking.

---

### Success@1

Success@1 measures whether the first returned result is correct or
relevant.

This metric is important because users typically focus on the top-ranked
result during interactive search.

---

### NDCG@5

NDCG@5 (Normalized Discounted Cumulative Gain) measures ranking quality
while accounting for the position of relevant results.

Relevant results appearing earlier in the ranking contribute more
strongly to the score.

---

## Running New Evaluations

To generate new evaluation outputs, use the JCT prototype repository.

```bash
uv run python -m jct.evaluate
```

This command generates retrieval rankings and evaluation metrics for the
benchmark datasets.

---

## Example Output

```text
🔍 Query: safe file reading with error handling

Precision@5: 1.000
NDCG@5: 1.000
Success@1: 100%

1. [0.742] file_handling_100_3.py:1 safe_read_file
2. [0.742] file_handling_100_4.py:1 safe_read_file
3. [0.715] file_handling_100_0.py:1 safe_read_file
```

This output demonstrates that JCT successfully retrieves correct
implementations and ranks them highly for semantic queries.

---

## Research Importance

The experimental outputs stored in this directory support the empirical
evaluation described in the research report.

These results help measure:

- retrieval accuracy
- ranking effectiveness
- semantic similarity quality
- robustness of the search pipeline

Together, these artifacts provide evidence that JCT performs semantic
retrieval based on behavioral intent rather than exact keyword matching.

---

## License

This repository is distributed under the MIT License.
