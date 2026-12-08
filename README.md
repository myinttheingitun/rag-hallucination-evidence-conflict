# Evidence Quality and Evidence Conflict in Retrieval-Augmented LLMs

Materials for the article "Evaluating Evidence Quality and Evidence Conflict in Retrieval-Augmented Language Models" (submitted to the International Journal of
Intelligent Information Technologies, IGI Global).

Author: Myint Theingi Tun, INTI International University

## Contents
| Folder / file | What it contains |
| `RAG_journal_2_1.ipynb` | Original experiments (C1–C3, conflict, labelling, statistics) |
| `RAG_journal_revision.ipynb` | Revision experiments: length control (C4), full-pool RAG (C5), both-order and conflict-aware conflict runs, BF16 re-run, human validation, statistics |
| `original/` | Original prompts, model responses and final labels |
| `revision/` | Revision prompts, responses, labels, result tables (`Revision_Results_Tables.xlsx`) and judge rubrics |

## Models
- Qwen3-4B (BF16; original run in 4-bit NF4)
- Gemma-3-4B-it (BF16)
Greedy decoding, max 50 new tokens, seed 42.

## Datasets
- **MIRAGE** (500-question stratified sample, seed 42)
  Park, C., Moon, H., Park, C., & Lim, H. (2025). MIRAGE: A metric-intensive benchmark for
  retrieval-augmented generation evaluation. *Findings of ACL: NAACL 2025*, 2883–2900.
  https://doi.org/10.18653/v1/2025.findings-naacl.157
- **Ragability** (52 conflict cases)
  Gross, S., Petrak, J., & Krenn, B. (2026). Ragability benchmark: A dataset and library to test
  LLMs on inter-context conflicts. *Proceedings of LREC 2026*, 2323–2333.
  https://doi.org/10.63317/2ty3hnn3bgb9
  Corpus: https://huggingface.co/datasets/ofai/RagabilityCorpus

Dataset text is redistributed for reproducibility only; please cite the original datasets
and follow their licences.

## Labels
Original labels: ChatGPT-assisted, using the rubrics in `revision/Judge_Prompts_and_Rubrics.md`.
Revision labels: Claude (Anthropic), same rubrics.
Human validation: 150 responses, results in `revision/Table_Kappa.csv`.

## How to reproduce
Open the notebooks in Google Colab (T4 GPU), set `BASE_DIR` to the folder containing these
files, and run the cells in order.

## Citation


## License
Code: MIT. Data: see the original dataset licences.
