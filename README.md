# MERVTADS: RAG-poisoning defence for banking NL2SQL (MSc thesis code)

Code for the thesis "Multi-Embedding Retrieval Validation with Trust-Aware Defence
System (MERVTADS) for Retrieval-Augmented Generation Poisoning in Banking NLQ-to-SQL Systems".
Vinti Singh, Liverpool John Moores University, 2026.

## What is here
- `MERVTADS_Full_Evaluation_final.ipynb`: one notebook that builds the corpus (76 clean and
  7 poisoned documents), the FK graph and the four pipelines, and runs the evaluation.
- `results/`: the CSV files and figures reported in Chapters 4 and 5.

## Run it
1. Open the notebook in Google Colab (GPU for DistilBERT) or locally (CPU for TF-IDF).
2. Set `BACKEND = "distilbert"` or `BACKEND = "tfidf"` in the settings cell.
3. Run all cells. Files are saved to `results/`.

## What is not included
Extensions that are not part of the thesis are not in this release and are reserved
for future work.

## Citation
Singh, V. (2026) MERVTADS thesis code, release v1.0-thesis. GitHub.
Available at: https://github.com/vini786mmm/mervtads-thesis

## Licence
CC BY-NC 4.0 (see LICENSE). Non-commercial reuse with credit.
