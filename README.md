# Titanic – Machine Learning from Disaster

A learning-oriented walkthrough of the classic Kaggle tabular dataset.

## Overview

This project explores the Titanic dataset to build predictive models for passenger survival.
The goal was not leaderboard maximization, but to practice a complete, reproducible ML workflow including:

- Exploratory data analysis
- Baseline modeling
- Feature engineering
- Model comparison
- Hyperparameter tuning
- Clean model evaluation
- Kaggle submission workflow

The project is divided across three notebooks to keep the process clean and modular.

## Project Structure
```
' kaggle-titanic-ml/
│
├── data/
│   ├── train.csv
│   └── test.csv
│   └── gender_submission.csv
│
├── notebooks/
│   ├── 01_eda_and_baseline.ipynb
│   ├── 02_feature_engineering_and_models.ipynb
│   └── 03_advanced_features_and_boosting.ipynb
│
├── submissions/
│   ├── decision_tree.csv
│   ├── logreg_baseline.csv
│   ├── logreg_fe.csv
│   ├── logreg_with_title.csv
│   ├── random_forest_title_family.csv
│   ├── random_forest_tuned.csv
│   ├── random_forest_with_bins.csv
│   ├── xgboost_simplified_tuned.csv
│   └── xgboost_tuned.csv
│
└── README.md
```
## Feature Engineering

The following engineered features were evaluated:

- Title extracted from names
- FamilySize and IsAlone
- Various categorical encodings (Title, Sex, Embarked)
- Standard median/mode imputation for missing values
- More complex features (ticket prefixes, cabin decks, binning) were also explored, but removed in the final models because their sparsity or noisiness caused validation instability.

## Models Evaluated

Several models were trained and tested:

- Logistic Regression
- Random Forest (with hyperparameter tuning)
- XGBoost (with tuning)

### Best validation accuracy

- 0.83799 using a tuned Random Forest (max_depth=7, min_samples_leaf=3).

### Best Kaggle public leaderboard score

- 0.77511, achieved with Logistic Regression + Title feature.

This discrepancy is typical for the Titanic competition:
the dataset is small, the leaderboard slice is noisy, and more complex models do not always score higher on the public LB.

## Key Takeaways

- Feature engineering is the primary driver of performance on Titanic.
- Title extraction consistently improves performance across models.
- Small, simple models (like Logistic Regression) often perform best on the Kaggle LB due to noise and small evaluation size.
- The public leaderboard should not be treated as ground truth, validation accuracy is a more stable signal.
- This project demonstrates a full end-to-end ML workflow suitable for more complex tabular projects.
