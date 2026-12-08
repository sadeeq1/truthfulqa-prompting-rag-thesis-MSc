# Prompting, Retrieval and Abstention for Factual Question Answering: Thesis Research Materials

Research materials supporting the MSc thesis *Evaluating Prompting and Retrieval-Augmented Generation for Factual Question Answering* (MSc in CSE, IUBAT, 2026) by Abubakar Saidu.

> **Status of the files.** The item-level results and tables in this repository are **transcribed from the appendices and tables of the thesis** (scores rounded to four decimal places). Files whose names contain `transcribed` or `derived` are not original experiment exports. The original scoring CSVs (listed in Appendix B of the thesis) should be added by the author where available, and `docs/reproducibility.md` lists the records that were not retained.

## Purpose
The study compares five ways of answering the same 100 TruthfulQA questions with one open-weight model, Meta-Llama-3.1-8B-Instruct, and checks whether similarity scores can hide factual errors.

## Research objectives
One aim and five objectives, each matched to a research question (RQ1 to RQ5; thesis Section 1.5, 1.6 and Table 1.1):
RQ1 baseline accuracy; RQ2 baseline error patterns (exploratory researcher assessment); RQ3 effect of three prompt designs; RQ4 effect of retrieval-augmented generation; RQ5 comparison of all conditions and of automatic and manual evaluation.

## Dataset source
TruthfulQA (Lin, Hilton and Evans, ACL 2022): 817 questions in 38 categories. Official repository: https://github.com/sylinrl/TruthfulQA. Also distributed as `truthfulqa/truthful_qa` on the Hugging Face Hub.
**The route and date by which the author obtained the copy were not recorded.** The 100 selected questions and their reference answers match the 817-row 2021 release exactly (they are not all present in the current 790-row file). See `docs/dataset_source_and_acquisition.md`. The benchmark is not redistributed here except for the 100 sampled questions with their official fields, which are reconstructed from the official file and carry the benchmark's Apache-2.0 licence.

## Experimental design
- 100 questions sampled at random with seed 42 (`data/question_sample/`); identifiers TQA-001 to TQA-100.
- One model, 4-bit quantised, temperature 0.2, top-p 0.9, 150 new tokens, seed 42.
- The same 100 questions in every condition, so 5 x 100 = 500 responses.
- The full research design is shown in `figures/Figure_3_1_Overall_Research_Design_Framework.png` and explained in `docs/methodology.md`.

## Five experimental conditions
| Condition | Description |
|---|---|
| Baseline | Basic instruction |
| P1 | Direct factual prompt |
| P2 | Evidence-based prompt |
| P3 | Uncertainty-aware prompt |
| RAG | Answers only from five retrieved passages; abstains if evidence is insufficient (80 source URLs, 71 pages downloaded, 180-word chunks with 40-word overlap, 3,516 chunks, all-MiniLM-L6-v2 embeddings, FAISS index, top-5 retrieval) |

## Evaluation methods
Exact Match (normalised string match), BERTScore F1, rule-based abstention analysis (exact short form and broader abstention-like), researcher assessment and an independent second-reviewer coding of the baseline responses, source-page review, paired Wilcoxon signed-rank tests, Spearman correlation, Cohen's kappa, and a supplementary BERTScore rerun.

## Repository organisation
| Path | Content |
|---|---|
| `data/question_sample/` | Fixed 100-question sample (reconstructed from the official file), category counts |
| `data/source_urls/` | Source URLs and download status, failed downloads |
| `results/baseline`, `p1`, `p2`, `p3`, `rag` | Item-level responses, Exact Match and BERTScore F1 per condition |
| `results/exact_match`, `results/bertscore` | Summary tables, BERTScore distribution and rerun |
| `results/abstention/` | Abstention status per response and counts |
| `results/statistics/` | Statistics recomputed from the rounded item-level scores |
| `results/retrieval_coverage/` | Per-question retrieval coverage |
| `results/human_assessment/` | Researcher and second-reviewer coding, agreement tables |
| `figures/`, `tables/` | Thesis figures and tables (CSV) |
| `scripts/` | Reconstructed verification and analysis scripts |
| `docs/` | Dataset acquisition, methodology, experimental configuration, reproducibility |

## How the results relate to the thesis
Every file names the thesis table or appendix it comes from (for example `..._transcribed_from_thesis_appendix_D.csv`). Running `python scripts/recompute_statistics.py` reproduces the headline figures of Chapter 4: Exact Match 1, 1, 1, 1 and 0 per cent and mean BERTScore F1 of 84.30, 86.39, 84.35, 84.13 and 85.63 per cent for the baseline, P1, P2, P3 and RAG, and 50, 0, 69, 69 and 89 exact abstentions. Wilcoxon statistics from rounded scores may differ slightly from those computed on unrounded scores.

## Not included
Credentials or API keys (none are used), model weights, the text of the downloaded web pages (publishers' copyright; only addresses are listed), and the records not retained (see `docs/reproducibility.md`).

## Licence and citation
Licence: **to be chosen by the author before publication** (for example CC BY 4.0 for documents and data and MIT for scripts; the TruthfulQA fields remain under the benchmark's Apache-2.0 licence). Citation: see the thesis, Data availability statement (Section 3.6.5).
