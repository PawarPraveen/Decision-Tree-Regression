# Chocolate Sales Prediction with Decision Tree and Random Forest Regression

This project builds regression models to predict chocolate sales amount using the Kaggle Chocolate Sales dataset.

## Dataset

- Source: [Chocolate Sales dataset on Kaggle](https://www.kaggle.com/datasets/saidaminsaidaxmadov/chocolate-sales)

## Project Overview

This repository contains two notebooks:

- `Decision_Tree_algo.ipynb`: Data cleaning, EDA, categorical encoding, and a Decision Tree Regression model.
- `Random_forest.ipynb`: Similar preprocessing plus Random Forest regression with hyperparameter tuning.

Both notebooks load the chocolate sales dataset, extract date-based features, clean the amount values, and evaluate model performance using regression metrics.

## Random Forest Notebook Overview

The `Random_forest.ipynb` workflow includes:

1. Load the CSV dataset and parse `Date` values into `Day`, `Month`, and `Year`.
2. Normalize column names and clean `amount` by removing `$` and commas, then convert to numeric.
3. Perform exploratory data analysis with visualizations for:
   - average sales per salesperson
   - sales distribution by country
   - monthly and yearly sales trends
   - boxes shipped vs amount correlation
   - numerical correlation heatmap and pairplots
4. Split the data into training and test sets (80/20).
5. Apply categorical encoding:
   - target encoding for `sales_person` using training-set mean amount
   - one-hot encoding for `country` and `product`
6. Train a `DecisionTreeRegressor` with `GridSearchCV` as a baseline.
7. Train a `RandomForestRegressor` with `RandomizedSearchCV` and then refine with `GridSearchCV`.
8. Evaluate performance using RMSE, R², and MAE on the test set.
9. Visualize Random Forest results with actual-vs-predicted scatter plots, residual distributions, and feature importance charts.

## Key Steps

1. Load dataset from CSV
2. Convert `Date` to datetime and extract `Day`, `Month`, `Year`
3. Clean `Amount` values by removing `$` and commas and convert to numeric
4. Perform exploratory data analysis:
   - average sales per salesperson
   - sales distribution by country
   - monthly and yearly sales trends
   - boxes shipped correlation
   - correlation heatmap and pairplots
5. Split data into training and test sets (80/20)
6. Encode categorical variables:
   - target encoding for `sales_person`
   - one-hot encoding for `country` and `product`
7. Train models using cross-validation:
   - Decision Tree Regressor with `GridSearchCV`
   - Random Forest Regressor with `RandomizedSearchCV` and refined `GridSearchCV`
8. Evaluate model performance with RMSE, R², and MAE
9. Visualize feature importances and prediction errors

## Dependencies

- Python 3.8+ (recommended)
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- scipy

## How to Run

1. Place the dataset CSV file in the notebook environment.
2. Open `Random_forest.ipynb` or `Decision_Tree_algo.ipynb`.
3. Run the notebook cells sequentially.

## Notes

- The Random Forest notebook performs additional hyperparameter tuning through `RandomizedSearchCV` followed by a refined `GridSearchCV`.
- `sales_person` is encoded using a target-encoding strategy based on the training set mean.
- `country` and `product` are one-hot encoded with `handle_unknown='ignore'`.
- Model evaluation includes both training cross-validation scores and test-set metrics to assess generalization.

## Short GitHub Description

A regression pipeline that predicts chocolate sales revenue using feature engineering, EDA, Decision Tree and Random Forest models on a Kaggle dataset.
