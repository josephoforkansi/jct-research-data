# JCT Research Data Repository

## 🚀 JCT: Intent-Based Semantic Code Search for Python

> Search code by meaning, not just keywords.

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Status](https://img.shields.io/badge/Status-Active-success)
![Research](https://img.shields.io/badge/Project-Semantic%20Search-purple)
![License](https://img.shields.io/badge/License-MIT-green)

This repository contains the datasets, experimental outputs, evaluation
results, and supporting artifacts used for the JCT research prototype.

JCT (Joseph Code Tool) is an intent-based semantic code search system
for Python that combines Abstract Syntax Tree (AST) analysis with
dense semantic vector embeddings to retrieve code based on meaning and
behavioral intent rather than exact keyword matching.

The purpose of this repository is to separate experimental data and
generated results from the primary prototype repository in order to
improve reproducibility, organization, and research transparency.

---

## Repository Structure

```text
jct-research-data/
│
├── datasets/
│   └── file_handling/
│       ├── generated/
│       └── README.md
│
├── results/
│   ├── eval_runs/
│   └── README.md
│
├── figures/
│   ├── performance_chart.png
│   └── tool_heatmap.png
│
├── .gitignore
├── LICENSE
└── README.md
```

---

## Datasets

The `datasets/` directory contains benchmark datasets used to evaluate
semantic retrieval performance in JCT.

Current datasets focus on behavioral programming concepts such as:

- file handling
- exception handling
- safe file reading
- validation logic

The datasets include implementations with varying levels of correctness,
including correct, partially correct, and incorrect solutions. These
labels provide ground-truth references for retrieval evaluation.

---

## Experimental Results

The `results/` directory stores outputs generated during evaluation runs.

These outputs include:

- retrieval rankings
- evaluation metrics
- experiment configurations
- generated summaries
- CSV result files
- JSON outputs

Each evaluation run is stored in a timestamped directory to support
reproducibility and experiment tracking.

---

## Figures

The `figures/` directory contains visualizations generated during
analysis and evaluation.

Examples include:

- performance charts
- ranking comparisons
- retrieval heatmaps
- evaluation visualizations

These figures support the experimental analysis discussed in the
research report.

---

## Reproducing Experimental Results

Evaluation experiments can be reproduced using the JCT prototype
repository.

Clone the prototype repository:

```bash
git clone https://github.com/josephoforkansi/jct-semantic-code-search.git
cd jct-semantic-code-search
```

Install dependencies:

```bash
uv sync
```

Run evaluation:

```bash
uv run python -m jct.evaluate
```

Generated outputs can then be copied or exported into this repository.

---

## Viewing Example Evaluation Outputs

Example evaluation results are stored inside the `results/` directory.

You can inspect generated evaluation files using commands such as:

```bash
cat results/eval_runs/2026-04-15_run_01/summary.csv
```

or on Windows PowerShell:

```bash
Get-Content results/eval_runs/2026-04-15_run_01/summary.csv
```

These files contain retrieval metrics such as Precision@5, NDCG@5, and
Success@1.

---

## Example Evaluation Output

```text
Query: safe file reading with error handling

Precision@5: 1.000
NDCG@5: 1.000
Success@1: 100%

Top Result:
file_handling_100_3.py
```

This output demonstrates that JCT successfully retrieves semantically
relevant implementations and ranks correct solutions near the top of the
results list.

---

## Relationship to the Prototype Repository

This repository is intended to complement the primary JCT prototype
repository:

[JCT Prototype](https://github.com/josephoforkansi/jct-semantic-code-search)

The prototype repository contains:

- source code
- implementation details
- evaluation scripts
- automated tests
- GitHub Actions workflows

This repository focuses specifically on experimental datasets and
generated research artifacts.

---

## Research Context

This repository supports the experimental methodology described in the
Junior Seminar research report for:

`JCT: A Semantic Search Engine for Python Codebases Using Vector Representations of Behavioral Concepts`

The repository exists to improve reproducibility, transparency, and
separation between implementation code and empirical research data.

---

## Contents of an Evaluation Run

An evaluation directory may contain files such as:

- `summary.csv`
- `full_results.json`
- `config.txt`
- `example_output.txt`

These files record evaluation metrics, ranked retrieval outputs, and
experiment configurations.

---

## License

This repository is distributed under the MIT License.
