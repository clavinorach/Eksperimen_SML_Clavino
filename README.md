# Heart Failure Prediction: Data Preprocessing

A machine-learning learning project focused on preparing a heart-disease classification dataset for reproducible model training. It covers exploratory analysis, data preprocessing, train/test splitting and automation of preprocessing.

## Stack

Python · Pandas · NumPy · scikit-learn · Matplotlib · Seaborn · GitHub Actions

## Project files

- `heart_failure_raw.csv` — the public Kaggle Heart Failure Prediction dataset identified in the preprocessing script
- `preprocessing/Eksperimen_clavino.ipynb` — exploratory notebook
- `preprocessing/automate_clavino.py` — repeatable preprocessing script
- `preprocessing/preprocess_dataset/` — generated CSV splits
- `.github/workflows/preprocessing.yml` — workflow automation

## Run locally

From the repository root:

```bash
python -m venv .venv
# Activate the environment for your OS, then:
pip install -r requirements.txt
python preprocessing/automate_clavino.py
```

Dataset source: [Heart Failure Prediction Dataset](https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction). If a download is required, use your own authorized Kaggle credentials outside Git.

This project is for educational data analysis, not medical diagnosis. The documentation update does not constitute a new model evaluation.
