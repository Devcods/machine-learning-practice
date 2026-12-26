# Machine Learning Practice

Small Python examples I use to learn how models are trained and checked.

| File | Model | Data |
|---|---|---|
| `linear_regression.py` | Linear regression | A small made-up table of study hours, attendance, sleep and exam scores |
| `logistic_regression.py` | Logistic regression, with and without feature scaling | Breast cancer dataset from scikit-learn |
| `xgboost_classifier.py` | XGBoost classifier | Breast cancer dataset from scikit-learn |

## What each example covers

- Splitting data into training and test sets
- Training a model and making predictions
- Checking results with accuracy, a confusion matrix and a classification report, or with error scores and R2 for regression

## How to run

    pip install -r requirements.txt
    python logistic_regression.py

These are learning examples, not medical tools.