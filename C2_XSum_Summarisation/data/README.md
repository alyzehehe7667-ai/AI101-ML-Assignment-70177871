# C2: Abstractive Summarisation of BBC News Articles (XSum)

AI-101 ML Assignment, Pool C (sequence-to-sequence). Lead-1 baseline, GRU encoder-decoder with Bahdanau attention (Model 1) and fine-tuned t5-small (Model 2); ROUGE on 1,000 test articles.

## Files
| Path | What it is |
|---|---|
| `C2_notebook.ipynb` | Executed notebook (statistics, Lead-1, Model 1, Model 2, analysis) |
| `figures/` | Length histograms and loss curves used in the report |
| `report/` | Final 2-page report PDF and `source/` (.tex and figures) |
| `data/README.md` | How to get the data (not committed) |

## How to run
1. Open `C2_notebook.ipynb` in Google Colab, Runtime > Change runtime type > T4 GPU.
2. Runtime > Run all. Seed = 42. Checkpoints go to Google Drive.
3. Packages: see the root `requirements.txt`.

## Test results (from the notebook, 1,000 articles, Tesla T4)
| Model | ROUGE-1 | ROUGE-2 | ROUGE-L | Avg. words |
|---|---|---|---|---|
| Lead-1 | 16.87 | 1.67 | 12.43 | 21.13 |
| Model 1 (GRU+attention) | 20.48 | 4.07 | 16.63 | 22.98 |
| Model 2 (t5-small) | 32.07 | 10.50 | 24.99 | 17.76 |

Training time: Model 1 26.6 min, Model 2 44.3 min. Hallucination check (manual, 20 summaries): 14 of 20.

## AI use
See `AI_DISCLOSURE.md` in the repository root.
