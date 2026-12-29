# Predicting Student Dropout and Academic Success

**Authors:** Mafalda de Freitas Monteiro, Inês Anjos Rosário and Luís Afonso Nogueira e Silva

Classification of higher education students into three ordered classes: **Dropout < Enrolled < Graduate**.

## Data

The file `data.csv` is the [Predict Students' Dropout and Academic Success](https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success) dataset (UCI), with 4424 students and 36 features.

| Class | Students | % |
|---|---|---|
| Dropout | 1421 | 32.1% |
| Enrolled | 794 | 17.9% |
| Graduate | 2209 | 49.9% |

## Methodology

- **Data split:** 60% training, 20% calibration, 20% test, stratified.
- **Preprocessing:** scaling and SMOTE, fitted only on the training part of each fold.
- **Models:** Logistic Regression, Random Forest, XGBoost, Frank & Hall ordinal classifier and a neural network (MLP).
- **Hyperparameters:** 5-fold `GridSearchCV`, optimising macro F1.
- **Calibration:** each model is evaluated uncalibrated and with the `sigmoid` and `isotonic` methods.
- **Metrics:** precision, recall, F1, Brier score, ECE and confusion matrix.

The results are in the notebook [`project_DACO.ipynb`](project_DACO.ipynb).

## How to run

```
python -m venv .venv
```

Activate the environment with `.venv\Scripts\Activate.ps1` (Windows) or `source .venv/bin/activate` (Mac/Linux) and install the packages:

```
python -m pip install -r requirements.txt
```

Then open `project_DACO.ipynb` in VS Code or Jupyter and run all cells.

## Reference

Realinho, V., Machado, J., Baptista, L., & Martins, M. V. (2022). *Predicting Student Dropout and Academic Success*. Data, 7(11), 146. https://doi.org/10.3390/data7110146

Dataset available under the [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) licence.