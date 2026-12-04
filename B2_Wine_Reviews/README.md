# B2: Predicting Wine Critic Scores from Tasting Notes and Metadata

AI-101 ML Assignment, Pool B (numerical + text). Regression: predict the critic's `points` (80-100).

## Files
| Path | What it is |
|---|---|
| `B2_notebook.ipynb` | Executed notebook (EDA, de-duplication, models, ablation, error analysis) |
| `figures/` | EDA and residual figures used in the report |
| `report/` | Final 2-page report PDF and `source/` (docx + tex) |
| `data/README.md` | How to get the data (data is not committed) |

## Data (no Kaggle needed)
The notebook downloads the Hugging Face mirror `GroNLP/ik-nlp-22_winemag` automatically (80,458 reviews, a subset of the Kaggle file). Details in `data/README.md`.

## How to run
1. Open `B2_notebook.ipynb` in Google Colab.
2. Runtime > Run all (CPU is enough). Seed = 42.
3. Packages: see the root `requirements.txt`.

## Pipeline in short
- Remove 6,195 exact duplicates before splitting (74,263 reviews left); 80/10/10 split, seed 42.
- Features: log(1+price), length features, one-hot country/province/variety, TF-IDF (1-2 grams, 20k) of the description. All fitted on the training split only.
- Models: mean baseline, Ridge, Linear SVR, SGDRegressor, LightGBM. Hyperparameters chosen on the validation set, test set used once.

## Test results (from the notebook, 7,427 reviews)
| Model | MAE | RMSE | R2 |
|---|---|---|---|
| Mean baseline | 2.6152 | 3.1679 | -0.0008 |
| Ridge | 1.1594 | 1.4693 | 0.7847 |
| Linear SVR | 1.1795 | 1.4962 | 0.7768 |
| SGD | 1.2265 | 1.5587 | 0.7577 |
| LightGBM | 1.1385 | 1.4503 | 0.7902 |

Ablation (LightGBM, MAE): metadata only 1.5189, text only 1.3439, combined 1.1385.

## AI use
See `AI_DISCLOSURE.md` in the repository root.
