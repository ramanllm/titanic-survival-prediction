# Titanic Survival Prediction

A random forest predicts Titanic passenger survival using Kaggle's labeled training data. This project tests whether adding family size improves the model.

## Experiment

The original model uses age, fare, passenger class, sex, embarkation port, and counts of relatives aboard. The second version adds `FamilySize = SibSp + Parch + 1`, which counts siblings and spouses, parents and children, and the passenger.

Both versions use the same five stratified validation folds and random forest settings. Missing values and categorical encoding are handled inside the model pipeline so each fold fits its preprocessing on its training rows.

| Features | Mean validation accuracy in Kaggle | Public Kaggle score |
| --- | ---: | ---: |
| Original | 82.6% | 0.78947 |
| Original plus FamilySize | 82.7% | 0.78229 |

FamilySize slightly improved the mean validation accuracy. The original feature set scored higher on Kaggle's public leaderboard and remains the default in the notebook.

## Reproduce the experiment

1. Download `train.csv` and `test.csv` from the [Kaggle competition data page](https://www.kaggle.com/competitions/titanic/data).
2. Import `Titanic_Survival_Prediction.ipynb` into Kaggle and attach the competition data. For local use, place both CSV files beside the notebook and install Jupyter, pandas, and scikit-learn with `python -m pip install notebook pandas scikit-learn`.
3. Run all cells with `USE_FAMILY_SIZE = False` and record the validation score. Change it to `True` and run all cells again.
4. Each run writes `submission.csv` with 418 predictions. Save a copy under a different name if you want to keep both outputs.

[View the FamilySize run on Kaggle](https://www.kaggle.com/code/rmnspkt/notebook01ecfaad8d?scriptVersionId=381598795)
