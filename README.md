# Predicting Student Dropout and Academic Success

**Authors:** Mafalda de Freitas Monteiro, Inês Anjos Rosário and Luís Afonso Nogueira e Silva 

Classification of higher education students into three ordered classes: **Dropout < Enrolled < Graduate**.

*Coursework project originally developed between October and December 2025 (uploaded later to the repository).*

## About the project

Identifying students at risk of dropping out early allows institutions to support them in time. This project uses demographic, socioeconomic and academic data to predict whether a student will drop out, remain enrolled or graduate.

We compare several machine learning models and look at three questions:

- **Which model best predicts the three outcomes?** The classes are imbalanced, so we use macro F1, which gives each class the same weight.
- **Does using the order of the classes help?** We compare standard classifiers with an ordinal one (Frank & Hall).
- **Can the predicted probabilities be trusted?** We measure calibration before and after applying two calibration methods.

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

## Results

Results on the test set (885 students). Higher is better for accuracy, macro F1 and recall; lower is better for Brier score and ECE. The best macro F1, Brier score and ECE are in bold.

| Model | Calibration | Accuracy | Macro F1 | Enrolled recall | Brier | ECE |
|---|---|---|---|---|---|---|
| Logistic Regression | None | 0.73 | 0.70 | 0.62 | 0.1224 | **0.0115** |
| Logistic Regression | sigmoid | 0.77 | 0.69 | 0.32 | 0.1106 | 0.0284 |
| Logistic Regression | isotonic | 0.77 | 0.69 | 0.38 | 0.1112 | 0.0261 |
| Random Forest | None | 0.75 | 0.70 | 0.57 | 0.1137 | 0.0592 |
| Random Forest | sigmoid | 0.76 | 0.70 | 0.45 | 0.1087 | 0.0354 |
| Random Forest | isotonic | 0.77 | **0.71** | 0.43 | 0.1094 | 0.0232 |
| XGBoost | None | 0.75 | 0.69 | 0.47 | 0.1125 | 0.0694 |
| XGBoost | sigmoid | 0.76 | 0.69 | 0.42 | 0.1090 | 0.0329 |
| XGBoost | isotonic | 0.76 | 0.67 | 0.31 | **0.1086** | 0.0189 |
| Ordinal (Frank & Hall) | None | 0.73 | 0.70 | 0.64 | 0.1223 | 0.0382 |
| Ordinal (Frank & Hall) | sigmoid | 0.77 | 0.68 | 0.31 | 0.1098 | 0.0298 |
| Ordinal (Frank & Hall) | isotonic | 0.77 | 0.68 | 0.32 | 0.1108 | 0.0283 |
| MLP | None | 0.70 | 0.66 | 0.52 | 0.1400 | 0.1154 |
| MLP | sigmoid | 0.74 | 0.65 | 0.30 | 0.1211 | 0.0180 |
| MLP | isotonic | 0.74 | 0.62 | 0.19 | 0.1232 | 0.0270 |

**Main findings**

- **Best model:** Random Forest with isotonic calibration has the highest macro F1 (0.71), but the margin is small: Logistic Regression and the ordinal model reach 0.70 without calibration. The MLP has the lowest macro F1.
- **Ordinal approach:** using the order of the classes did not improve on standard Logistic Regression.
- **Calibration:** both methods lowered the Brier score of every model. ECE also improved for every model except Logistic Regression, which was already well calibrated.
- **Hardest class:** Enrolled is the most difficult class to predict. Calibration raised accuracy but lowered Enrolled recall in every model, so the best choice depends on whether reliable probabilities or detecting this class matters more.

These results come from a single train/calibration/test split, so small differences between models should be interpreted with caution.

The full classification reports and confusion matrices are in the notebook [`project_DACO.ipynb`](project_DACO.ipynb).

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
