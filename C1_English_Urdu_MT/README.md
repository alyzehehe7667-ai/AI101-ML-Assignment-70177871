# C1: English to Urdu Neural Machine Translation

AI-101 ML Assignment, Pool C (sequence-to-sequence). GRU encoder-decoder with Bahdanau attention (Model 1) vs pretrained MarianMT (Model 2); sacreBLEU and chrF on the 2,000 OPUS-100 test pairs.

## Files
| Path | What it is |
|---|---|
| `C1_notebook.ipynb` | Executed notebook (cleaning, statistics, BPE, Model 1, Marian, analysis) |
| `figures/` | Length histograms, loss curves, BLEU by length, attention heat-maps |
| `results/` | Cleaning counts, test scores, BLEU by length, examples, training log |
| `report/` | Final 2-page report PDF and `source/` (.tex and figures) |
| `data/README.md` | How to get the data (not committed) |

## How to run
1. Open `C1_notebook.ipynb` in Google Colab, Runtime > Change runtime type > T4 GPU.
2. Runtime > Run all. Seed = 42. Checkpoints go to Google Drive.
3. Packages: see the root `requirements.txt`.

## Test results (from the notebook, 2,000 pairs, Tesla T4)
| Model | BLEU | chrF |
|---|---|---|
| Model 1 GRU+attention, greedy | 5.54 | 22.07 |
| Model 1 GRU+attention, beam 4 | 6.27 | 22.89 |
| Model 2 MarianMT (pretrained, beam 4) | 25.54 | 46.24 |

Model 1 training time: 20.2 min. Training data: 80,000 cleaned pairs (from 753,913 raw).

## AI use
See `AI_DISCLOSURE.md` in the repository root.
