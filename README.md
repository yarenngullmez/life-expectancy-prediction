# Life Expectancy Prediction

Predicting life expectancy from health, economic and social indicators using the WHO Life Expectancy dataset (2938 rows).

## Workflow

1. Exploratory data analysis: distributions, correlations, trends over years
2. Preprocessing: KNN imputation, winsorization, log transforms, encoding
3. Modelling: seven regression models, with hyperparameter tuning
4. Comparison on a 20% test set

## Results

| Model | RMSE | R² |
|---|---|---|
| **Gradient Boosting** | **1.63** | **0.97** |
| Random Forest | 1.87 | 0.96 |
| SVR | 2.33 | 0.94 |
| Decision Tree | 2.45 | 0.93 |
| KNN | 3.05 | 0.89 |
| Linear Regression | 3.61 | 0.85 |
| Lasso | 5.33 | 0.67 |

## Limitations

- The split is random by row, so the same country can appear in both train and test (different years). Performance on unseen countries is likely lower.
- Imputation and outlier capping were applied before the train/test split, which leaks some information into the test set.

## Run

```bash
pip install -r requirements.txt
jupyter notebook life_expectancy_prediction.ipynb
```

Notebook comments are in Turkish.
