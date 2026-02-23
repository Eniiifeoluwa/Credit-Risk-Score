# Credit Risk Case Study

## Setup

Make sure you have Python 3.8+ and the following packages:

```bash
pip install pandas numpy scikit-learn
```

## Running the code

Put all `.py` files and the two data files in the same folder:

```
GermanCredit.csv
Credit_bureau_sample_data.json
config.py
data_loader.py
model_trainer.py
evaluator.py
scorer.py
bureau_extractor.py
main.py
```

Then just run:

```bash
python main.py
```

That's it. It will run Part 1 (credit risk model) and Part 2 (bureau feature extraction) back to back and print everything to the console.

## What each file does

| File | Does what |
|---|---|
| `config.py` | Constants — feature list, cost weights, thresholds |
| `data_loader.py` | Loads the CSV, cleans it, engineers features |
| `model_trainer.py` | Trains and compares three models via cross-validation |
| `evaluator.py` | Picks the best threshold, prints metrics and interpretation |
| `scorer.py` | Scores new applicants — use this in production |
| `bureau_extractor.py` | Pulls features out of the bureau JSON |
| `main.py` | Runs everything in order |

## Scoring new applicants

```python
from data_loader import feature_engineering
from scorer import score_new_customers

# df_new = your new applicants dataframe (same columns as GermanCredit.csv)
results = score_new_customers(df_new, model=best_model, threshold=0.32)
```

Returns a dataframe with `default_probability`, `default_prediction`, and `risk_band` (Low / Medium / High) for each applicant.