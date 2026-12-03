# Dataset Access Instructions — Task B1 (EMSCAD)

Dataset raw CSV files are not committed to GitHub (`> 50 MB` / raw data policy).

## Source
- **Task:** B1 — Fraudulent Job Posting Prediction (Pool B: Numerical + Text)
- **Dataset:** Real or Fake Job Posting Prediction (EMSCAD)
- **Kaggle URL:** https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction

## How to Download
1. Create a Kaggle account and place your `kaggle.json` API token in `~/.kaggle/kaggle.json` (`C:\Users\<User>\.kaggle\kaggle.json` on Windows).
2. Download and unzip into `data/`:
```bash
kaggle datasets download -d shivamb/real-or-fake-fake-jobposting-prediction --unzip -p data/
```
