# Predicting Whether Online Retail Customers Will Buy Again

This repository contains the complete data mining final project.

## Main deliverables

- Results folder: [result](./result)
- Six-part notebook pipeline: [Online_Retail_Project](./Online_Retail_Project)

## Notebook responsibilities

1. `01_Data_Collection_and_Understanding.ipynb`
2. `02_Data_Preprocessing.ipynb`
3. `03_Data_Transformation_and_Exploration.ipynb`
4. `04_Data_mining_Algorithm_Implemantation.ipynb`
5. `05_Model_Evaluation_and_Comparison.ipynb`
6. `06_Results_Visualization_and_knowledge_Discover.ipynb`

Run all notebooks from the `Online_Retail_Project` directory in numeric order. The original `online_retail.csv` dataset is stored alongside the notebooks in `Online_Retail_Project`. Notebooks read generated intermediate/final data from and save generated data and charts to `result/data` and `result/pictures`.

## Main outputs

- `Online_Retail_Project/online_retail.csv`: original dataset
- `result/data/cleaned_transactions.csv`: cleaned transaction data
- `result/data/customer_features.csv`: customer-level engineered features
- `result/data/X_train.csv`, `X_test.csv`, `y_train.csv`, `y_test.csv`: train/test data
- `result/data/model_results.csv`: held-out model metrics
- `result/data/*.joblib`: trained Logistic Regression and Random Forest models
- `result/data/*_predictions.csv`: test predictions and probabilities
- `result/pictures/*.png`: charts used in analysis and presentation