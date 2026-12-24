# 📊 Machine Learning Task 1 -- Sales Prediction Using Linear Regression

## 🌟 Project Overview

This project builds a **Linear Regression** model to predict sales using
the Superstore dataset. The model uses two input features ---
**Quantity** and **Discount** --- to estimate **Sales**.

The notebook demonstrates a basic supervised machine learning workflow,
from loading the dataset to evaluating predictions.

------------------------------------------------------------------------

## 🎯 Objectives

-   Load and explore the Superstore dataset.
-   Select relevant features for sales prediction.
-   Split the data into training and testing sets.
-   Train a Linear Regression model.
-   Predict sales values.
-   Evaluate the model using MAE and R² score.
-   Compare actual sales with predicted sales.

------------------------------------------------------------------------

## 📁 Dataset

**File:** `Superstore - Superstore.csv`

-   **Rows:** 9,994
-   **Columns:** 21
-   **Target variable:** `Sales`
-   **Input features:** `Quantity`, `Discount`

The dataset contains order, customer, product, sales, quantity,
discount, and profit information.

------------------------------------------------------------------------

## 🛠️ Tools & Libraries

-   **Python** -- Programming language
-   **Pandas** -- Data loading and data analysis
-   **Scikit-learn** -- Model training, prediction, and evaluation
-   **Jupyter Notebook / Google Colab** -- Development environment

------------------------------------------------------------------------

## 🔄 Project Workflow

### 1. Import Libraries

Imported Pandas and the required Scikit-learn tools for splitting data,
building the model, and evaluating predictions.

### 2. Load the Dataset

Loaded the CSV file into a Pandas DataFrame.

### 3. Explore the Data

Used the following commands to inspect the dataset:

-   `head()` -- View the first five rows.
-   `tail()` -- View the last rows.
-   `shape` -- Check the number of rows and columns.
-   `info()` -- Inspect column names and data types.
-   `isnull().sum()` -- Check missing values.
-   `duplicated()` -- Identify duplicate rows.

### 4. Select Features and Target

-   **X (independent variables):** `Quantity`, `Discount`
-   **y (dependent variable):** `Sales`

### 5. Split the Dataset

Used `train_test_split()` with a 75:25 training/testing split and
`random_state=42`.

### 6. Build and Train the Model

Created a `LinearRegression` model and trained it using
`model.fit(X_train, y_train)`.

### 7. Make Predictions

Used `model.predict(X_test)` to generate predicted sales values for the
test data.

### 8. Evaluate the Model

Evaluated predictions using:

-   **Mean Absolute Error (MAE):** Measures the average absolute
    difference between actual and predicted sales.
-   **R² Score:** Measures how much variation in the target is explained
    by the model.

### 9. Compare Results

Created a results table containing the actual sales and predicted sales
values.

------------------------------------------------------------------------

## 📈 Model Results

The notebook produces the following evaluation results when run with the
supplied dataset and settings:

  Metric                          Result
  --------------------------- ----------
  Mean Absolute Error (MAE)     274.0092
  R² Score                        0.0349

**Interpretation:** The R² score indicates that this model explains
approximately **3.49%** of the variation in Sales. Quantity and Discount
alone have limited predictive power in this Linear Regression setup.
This is a useful baseline and an opportunity for further feature
engineering.

------------------------------------------------------------------------

## 📂 Project Structure

``` text
Machine-Learning-Task-1/
│
├── ML_task1.ipynb
├── Superstore - Superstore.csv
└── README.md
```

------------------------------------------------------------------------

## 💡 Key Learnings

-   Exploring datasets with Pandas.
-   Selecting independent and dependent variables.
-   Splitting data into training and testing sets.
-   Training a Linear Regression model.
-   Generating predictions with Scikit-learn.
-   Evaluating regression models using MAE and R².
-   Understanding why feature selection affects model performance.

------------------------------------------------------------------------

## 🚀 Conclusion

This task provided hands-on practice with a basic supervised machine
learning workflow. A Linear Regression model was trained to predict
Sales using Quantity and Discount, and its performance was evaluated
using MAE and R² score.

The results show that these two features alone are not sufficient for
highly accurate sales prediction. Future improvements could investigate
additional relevant features and compare different regression models.

------------------------------------------------------------------------

### 🧠 Project Category

**Machine Learning · Supervised Learning · Regression**

*Learning, experimenting, and growing with Machine Learning! 🚀*
