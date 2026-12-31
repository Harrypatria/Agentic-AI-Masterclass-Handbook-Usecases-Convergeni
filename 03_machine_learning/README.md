# 🤖 Pillar 3 — Machine Learning

Two notebooks covering SQL-based feature engineering, tabular ML models, evaluation metrics, and prediction logging — all anchored on SQLite.

## Quick Start

```bash
pip install -r requirements.txt
jupyter notebook
```

## Notebooks

| # | Notebook | Level | Colab |
|---|----------|-------|-------|
| 01 | [SQL Feature Engineering & Tabular ML](01_sql_feature_engineering_and_tabular_ml.ipynb) | Beginner | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/03_machine_learning/01_sql_feature_engineering_and_tabular_ml.ipynb) |
| 02 | [Model Evaluation & Prediction Logging](02_model_evaluation_and_prediction_logging.ipynb) | Intermediate | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harrypatria/Agentic-AI-Masterclass-Handbook-Usecases-Convergeni/blob/main/03_machine_learning/02_model_evaluation_and_prediction_logging.ipynb) |

<details>
<summary>📖 TL;DR — Click to expand detailed descriptions</summary>

### What You'll Learn

- **Notebook 01** — Use SQL window functions (LAG, LEAD, rolling aggregates) to build features directly from SQLite. Train Linear Regression, Decision Tree, Random Forest, and Gradient Boosting models. Evaluate with MAE, RMSE, and R². Write predictions back to a SQLite `ml_predictions` table.
- **Notebook 02** — Binary classification on a healthcare readmission dataset. Compare Logistic Regression, Random Forest, and Gradient Boosting. Tune hyperparameters with GridSearchCV. Evaluate with accuracy, precision, recall, F1, AUC-ROC, confusion matrix, and calibration curves. Log all experiments and predictions to SQLite tables (`ml_experiments`, `ml_predictions`).

### How to Evaluate Results

- Notebook 01: Check the model comparison bar chart — the best model should have the lowest RMSE. Verify the actual-vs-predicted scatter falls near the diagonal. Inspect the residual plot for random spread around zero.
- Notebook 02: The ROC curve should show AUC > 0.5 for all models. The confusion matrix heatmap shows true/false positives and negatives. Query the `ml_experiments` SQLite table at the end to see all logged runs.

</details>
