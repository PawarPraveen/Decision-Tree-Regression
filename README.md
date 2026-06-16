# Chocolate Sales Prediction with Decision Tree Regression

This project builds a regression model to predict chocolate sales amount using the Kaggle Chocolate Sales dataset.

## Dataset

- Source: [Chocolate Sales dataset on Kaggle](https://www.kaggle.com/datasets/saidaminsaidaxmadov/chocolate-sales)

## Project Overview

The notebook loads a chocolate sales dataset, performs data cleaning and exploratory analysis, then trains a Decision Tree Regression model to estimate sales amount. The workflow includes date feature extraction, amount cleaning, visualization of sales trends, categorical encoding, model tuning, and evaluation.

## Key Steps

1. Load dataset from CSV
2. Convert `Date` to datetime and extract `Day`, `Month`, `Year`
3. Clean `Amount` values by removing `$` and commas and convert to numeric
4. Perform exploratory data analysis:
   - average sales per salesperson
   - sales distribution by country
   - monthly and yearly sales trends
   - correlation analysis and pairplots
5. Split data into training and test sets (80/20)
6. Encode categorical variables:
   - target encoding for `sales_person`
   - one-hot encoding for `country` and `product`
7. Train a `DecisionTreeRegressor` using `GridSearchCV`
8. Evaluate model performance with RMSE and R²
9. Visualize feature importances and decision tree structure

## Dependencies

- Python 3.8+ (recommended)
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## How to Run

1. Place the dataset CSV file in the notebook environment.
2. Open `Decision_Tree_algo.ipynb`.
3. Run the notebook cells sequentially.

## Notes

- The notebook uses target encoding for `sales_person` based on mean sale amount in the training set.
- One-hot encoding is applied to `country` and `product`.
- The selected model is a decision tree regressor optimized with cross-validation.

## Short GitHub Description

A regression pipeline that predicts chocolate sales revenue using feature engineering, EDA, and a tuned Decision Tree model on a Kaggle chocolate sales dataset.
