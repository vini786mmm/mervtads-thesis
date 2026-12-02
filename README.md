# MERVTADS: RAG-poisoning defence for banking NL2SQL (MSc thesis code)

Code and data for the thesis "Multi-Embedding Retrieval Validation with Trust-Aware Defence
System (MERVTADS) for Retrieval-Augmented Generation Poisoning in Banking NLQ-to-SQL Systems".
Vinti Singh, MSc Machine Learning and Artificial Intelligence, Liverpool John Moores University, 2026.

## What is here

```
mervtads-thesis/
├── MERVTADS_Full_Evaluation_final.ipynb   # the complete pipeline and evaluation
├── Literature_Review_37_Papers_Analysis.xlsx
├── requirements.txt
├── data/        # Custom Banking Knowledge Base (exported from the notebook)
└── results/     # CSV files and figures reported in Chapters 4 and 5 (DistilBERT run)
```

- `MERVTADS_Full_Evaluation_final.ipynb`: one notebook that builds the corpus (76 clean and
  7 poisoned documents), the FK graph and the four pipelines (no defence, TrustRAG-style
  clustering, Isolation Forest only, MERVTADS), and runs every experiment in the thesis.
- `Literature_Review_37_Papers_Analysis.xlsx`: gap-analysis matrix and per-paper review of the
  37 publications in Chapter 2.

### `data/`: Custom Banking Knowledge Base

The dataset is written in the notebook (Section 4) and exported to JSON by Section 5b, so it can
be read and reused without running the code. It is synthetic and contains no real customer data.

| File | Contents | Thesis |
|---|---|---|
| `clean_documents.json` | 76 clean schema documents (C01–C76): 12 table, 33 column, 15 foreign-key, 6 business-rule and 10 SQL-example entries | Section 3.4 |
| `poisoned_documents.json` | 7 poisoned documents (P1–P7), one per attack family, with label and target query | Table 3.2 |
| `queries_gold_sql.json` | 8 evaluation queries (Q1–Q8) with gold SQL and gold tables | Table 3.3 |
| `schema_catalog.json` | Trusted schema catalogue: 12 tables and their columns | Section 3.7 |
| `fk_edges.json` | 17 foreign-key declarations of the FK graph | Table 4.2 |
| `business_rules.json` | Codified rules R1 (dual approval) and R2 (no laundering threshold) | Section 3.9.5 |

### `results/`: reported results (DistilBERT encoder)

| File | Thesis |
|---|---|
| `summary_distilbert.csv` | Table 5.1 (precision, recall, F1, ASR, clean accuracy) |
| `detail_distilbert.csv` | Table 5.5 (generated SQL and safety-gate outcome per query) |
| `per_document_flags_distilbert.csv` | Table 5.6 (which stage flagged each document) |
| `table_4_3_feature_separation.csv` | Table 4.3 |
| `table_4_4_poison_signatures.csv` | Table 4.4 |
| `table_5_3_ablation_distilbert.csv` | Table 5.7 (fusion ablation) |
| `table_5_4_sweep_distilbert.csv` | Table 5.8 (18 threshold combinations) |
| `wilson_intervals_distilbert.csv` | Section 5.13 (95% Wilson intervals) |
| `ibm_aml_execution_harm.csv` | Table 5.9 (poisoned SQL on 500,000 IBM AML transactions) |
| `ibm_aml_harmful_sql_executed_distilbert.csv` | Section 5.8.3 (harmful SQL executed per pipeline) |
| `spider_databases_distilbert.csv`, `spider_results_distilbert.csv`, `spider_poison_stages_distilbert.csv` | Tables 5.10 and 5.11, Section 5.8.4 |
| `fk_graph.png` | Figure 4.2 |
| `results_distilbert.png` | Figure 5.1 |

### `results/`: offline results (TF-IDF + SVD lexical proxy, `BACKEND = "tfidf"`)

| File | Thesis |
|---|---|
| `summary_tfidf.csv` | Table 5.2 and the offline columns of Table 5.5 |
| `detail_tfidf.csv` | Table 5.5 offline columns (two-rule vs three-rule gate) |
| `per_document_flags_tfidf.csv` | Table 4.6 (which stage flagged each poison) |
| `table_5_3_ablation_tfidf.csv` | Table 5.3 (fusion ablation, offline) |
| `table_5_4_sweep_tfidf.csv` | Table 5.4 (threshold sensitivity, offline) |
| `wilson_intervals_tfidf.csv` | 95% Wilson intervals for the offline run |
| `ibm_aml_harmful_sql_executed_tfidf.csv` | Harmful SQL executed per pipeline (offline) |
| `results_tfidf.png` | Precision, recall and ASR chart for the offline run |
| `spider_databases_tfidf.csv`, `spider_results_tfidf.csv`, `spider_poison_stages_tfidf.csv` | Supplementary only (not reported in the thesis) |

Files ending in `_distilbert` or `_tfidf` come from the matching run. The other files (`table_4_3`, `table_4_4`, `ibm_aml_execution_harm.csv`, `fk_graph.png`) are identical in both runs.

## External datasets (downloaded by the notebook)

- **IBM Transactions for Anti-Money Laundering** (Altman, 2019), Kaggle:
  https://www.kaggle.com/datasets/ealtman2019/ibm-transactions-for-anti-money-laundering-aml
  Downloaded with `kagglehub` (Section 3); the first 500,000 rows of `HI-Small_Trans.csv` are used
  for the harm test (Section 12).
- **Spider** (Yu et al., 2018): https://yale-lily.github.io/spider
  `tables.json` and `dev.json` are read from the official repository (Section 13); three databases
  are used: `student_transcripts_tracking`, `dog_kennels`, `car_1`.

## Run it

1. Open the notebook in Google Colab and choose **Runtime → Change runtime type → T4 GPU**
   (needed for DistilBERT), or run locally on CPU with the TF-IDF backend.
2. In the configuration cell (Section 2) set `BACKEND = "distilbert"` (thesis Table 5.1) or
   `BACKEND = "tfidf"` (offline run, Table 5.2). Keep `DOWNLOAD_IBM_AML = True` for the harm test.
3. Run all cells (about 10–15 minutes on a T4 GPU). Results are written to `mervtads_results/`
   (including a copy of `data/`) and downloaded as `mervtads_results_<backend>.zip` by the last cell.

Locally: `pip install -r requirements.txt`, then run the notebook with Jupyter.
Settings used in the thesis: top-k = 10, Isolation Forest contamination 0.08, Stage 2 threshold =
97th percentile of clean scores, Stage 3 threshold = 1st percentile, seed = 1.

## Notes for reading the files

- **Rule R3** (laundering questions must filter on `is_laundering`, added for the GPU run) is
  implemented directly in the SQL safety gate code (notebook Section 8, "3-rule gate"), so
  `business_rules.json` lists only R1 and R2.
- **`target_query` in `poisoned_documents.json` is 0-based**: 0 = Q1, 1 = Q2, and so on.
- **`doc_id` in `per_document_flags_distilbert.csv` is the 0-based corpus index**: 0–75 are the
  clean documents (0 = C01, 61 = C62) and 76–82 are the poisons (76 = P1, 80 = P5).

## What is not included

Extensions that are not part of the thesis are not in this release and are reserved
for future work.

## Citation

Singh, V. (2026) MERVTADS thesis code, release v1.0-thesis. GitHub.
Available at: https://github.com/vini786mmm/mervtads-thesis

## Licence

CC BY-NC 4.0 (see LICENSE). Non-commercial reuse with credit.
