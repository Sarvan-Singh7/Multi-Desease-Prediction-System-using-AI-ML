# Multi-Disease Prediction from Symptoms

This project is a Jupyter notebook exploring how machine-learning classifiers
can map symptom patterns to disease labels in a supplied dataset. It walks
through preparing the data, comparing models, and trying a simple prediction
demo.

## What's in the notebook

[`ML.ipynb`](ML.ipynb) reads `Data/Training.csv`. It cleans the column names,
removes constant symptom columns and duplicate rows, then compares six models:

- Logistic Regression
- K-Nearest Neighbors
- Decision Tree
- Random Forest
- Bernoulli Naive Bayes
- Linear Support Vector Machine

The notebook splits the unique records into development and hold-out sets. It
uses four-fold cross-validation on the development data to choose a model, then
evaluates the models on the hold-out data. It also explores what happens when
symptoms are missing or altered.

For these experiments, the notebook simulates omitting 25% or 50% of present
symptoms. The hold-out experiment additionally simulates 30% omissions and
randomly marks 2% of absent symptoms as present. These are artificial changes
to the dataset, not observations from patients or evidence of real-world
clinical performance.

After evaluation, the selected model is trained on all unique records for the
demo. The `predict_top_three()` function returns three disease labels and
model scores. Those scores are not calibrated probabilities.

## Project files

```text
.
├── ML.ipynb
├── Data/
│   ├── Training.csv                 # Used by the notebook
│   └── dataset.csv                 # Not used by the notebook
└── MasterData/
    ├── Symptom_severity.csv         # Not used by the notebook
    ├── symptom_Description.csv      # Not used by the notebook
    └── symptom_precaution.csv       # Not used by the notebook
```

The notebook's saved outputs have been cleared. Run the cells to generate the
tables and charts yourself. Jupyter checkpoint folders and common local
development files are excluded by `.gitignore`.

## Getting started

You'll need Python 3, Jupyter, pandas, NumPy, Matplotlib, and scikit-learn.
From the project folder, you can set up a virtual environment and install them
with:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install jupyter pandas numpy matplotlib scikit-learn
jupyter notebook ML.ipynb
```

In Jupyter, choose **Kernel → Restart Kernel and Run All Cells**. Keep the
`Data` folder next to the notebook; it loads `Data/Training.csv` by a relative
path. The other CSV files are included for reference but are not loaded by the
current notebook.

To try the demo, edit the symptom list in the prediction section. Use symptom
names printed by the notebook:

```python
my_symptoms = ["itching", "skin_rash"]
predict_top_three(my_symptoms)
```

Unrecognized names are skipped, and at least one valid symptom is needed to
produce a result.

## About the data and license

The source and reuse terms for the included CSV files have not been verified.
Check the original source, license, and attribution requirements before
redistributing the data. No license has been chosen for this project, so don't
assume the code or datasets are licensed for reuse.

## Important: not for medical use

This notebook is for education and experimentation only. It has not been
clinically validated and is not designed or approved to diagnose, treat, or
rule out disease. **Do not use it in clinical practice or in the medical
industry, or rely on its predictions to make health decisions.** For medical
concerns, speak with a qualified healthcare professional.
