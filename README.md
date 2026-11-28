# Multi-Disease Prediction from Symptoms

An educational machine-learning notebook that compares classifiers for mapping
binary symptom patterns to disease labels. The project is intended for learning
and experimentation only.

> **Medical safety:** This is not a medical device or diagnostic tool. Do not
> use its predictions to diagnose, treat, or rule out a condition. The model has
> not been clinically validated. For medical concerns, consult a qualified
> healthcare professional.

## What the notebook does

[`ML.ipynb`](ML.ipynb) loads `Data/Training.csv`, cleans its feature names,
removes constant symptom columns and exact duplicate records, and compares:

- Logistic Regression
- K-Nearest Neighbors
- Decision Tree
- Random Forest
- Bernoulli Naive Bayes
- Linear Support Vector Machine

The notebook uses a stratified 80/20 split of the unique records. Four-fold
cross-validation on the development portion selects a model using the mean of
three accuracy conditions: complete symptoms, and simulated omission of 25% or
50% of present symptoms. It then evaluates each model on the hold-out portion.
For that hold-out experiment, the notebook first simulates 30% omission of
present symptoms and 2% random additions among absent symptoms, then measures
performance on that set and on additional 25%/50% symptom-omission versions.

These are controlled perturbations of a dataset, **not real-world clinical
noise or independent clinical testing**. Scores from this structured dataset
do not establish real patient accuracy or generalization.

Finally, the selected model is retrained on all unique records for a notebook
demo. `predict_top_three()` returns three labels and model scores. These scores
are not calibrated probabilities and must not be interpreted as a person's
chance of having a disease.

## Project contents

```text
.
├── ML.ipynb
├── Data/
│   ├── Training.csv                 # Used by ML.ipynb
│   └── dataset.csv                 # Not loaded by ML.ipynb
└── MasterData/
    ├── Symptom_severity.csv         # Not loaded by ML.ipynb
    ├── symptom_Description.csv      # Not loaded by ML.ipynb
    └── symptom_precaution.csv       # Not loaded by ML.ipynb
```

Jupyter checkpoint folders and saved notebook outputs are excluded/cleared to
avoid publishing redundant notebooks, stale results, or local runtime details.
Run the notebook to regenerate its outputs.

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- pandas
- NumPy
- Matplotlib
- scikit-learn

## Run locally

From the project directory, create and activate a virtual environment, then
install the packages:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install jupyter pandas numpy matplotlib scikit-learn
jupyter notebook ML.ipynb
```

In Jupyter, use **Kernel → Restart Kernel and Run All Cells**. Keep the `Data`
folder beside the notebook; the notebook reads `Data/Training.csv` using a
relative path. The other CSV files are not used in the current notebook.

## Try a prediction

After running all notebook cells, edit the example symptom list in the
prediction section using symptom names shown by the notebook:

```python
my_symptoms = ["itching", "skin_rash"]
predict_top_three(my_symptoms)
```

The function ignores unrecognized symptom names and requires at least one valid
symptom. Its output is for demonstrating the model API only, not for making
health decisions.

## Data, attribution, and license

The notebook's data files are included in this repository, but their upstream
source, redistribution rights, and license have not been verified here. Confirm
the source and terms for **each** dataset before publishing or redistributing
it, and add any required attribution. Do not assume that a license for the
notebook or code also covers the data.

No project license is currently declared. Add a `LICENSE` only after deciding
which license is appropriate and confirming that you have the right to license
the code and distribute the data.

## Before publishing

- Verify data provenance, redistribution permission, and attribution.
- Add the intended code license if appropriate; verify data terms separately.
- Check that no secrets, private data, or local-only files are staged.
- Review notebook outputs before committing; the checked-in notebook currently
  has outputs cleared.

The repository's `.gitignore` excludes Jupyter checkpoints, Python caches,
virtual environments, local environment files, and common operating-system
artifacts.
