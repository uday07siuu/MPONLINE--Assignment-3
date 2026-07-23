# Salary Prediction using Polynomial Regression

**Name:-** Uday Pratap Singh
**Reg.no.** 23BAI10540
**Application No:-** IN26011163
**Batch:-** 1(A)



## Objective

The objective of this project is to develop a **Polynomial Regression** model to predict employee salaries based on their position level. Since the relationship between position level and salary is non-linear, Polynomial Regression (Degree = 3) is used to improve prediction accuracy over simple Linear Regression.

---

## Dataset

**Dataset Name:** Position Salaries Dataset

**Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/akram24/position-salaries

---

## Libraries Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn

---


## Input Feature

* **Level** (Employee Position Level)

## Target Variable

* **Salary**

---

## Methodology

### Step 1: Data Understanding

* Loaded the dataset using Pandas.
* Displayed the first five records.
* Identified the input feature and target variable.
* Displayed dataset information and summary statistics.

### Step 2: Data Preprocessing

* Checked for missing values.
* Selected **Level** as the input feature and **Salary** as the target variable.
* Split the dataset into **80% training** and **20% testing** data.

### Step 3: Model Development

* Applied **Polynomial Features (Degree = 3)** to transform the input feature.
* Trained a **Polynomial Regression** model using Linear Regression.
* Predicted salaries for the test dataset.

### Step 4: Model Evaluation

The model was evaluated using:

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* R² Score

The following visualizations were created:

* Scatter Plot of the Original Data
* Polynomial Regression Curve

---

## Results

The Polynomial Regression model successfully captured the non-linear relationship between employee position level and salary.

### Evaluation Metrics

| Metric                    | Value                       |
| ------------------------- | --------------------------- |
| Mean Absolute Error (MAE) | 70635.25 |
| Mean Squared Error (MSE)  | 6263853282.86 |
| R² Score                  | 0.8763 |

### Observations

* The Polynomial Regression curve closely follows the original data, showing that it effectively models the non-linear relationship.
* Compared to Linear Regression, Polynomial Regression provides a better fit for salary prediction across different position levels.
* The evaluation metrics (MAE, MSE, and R² Score) help measure the model's prediction accuracy and overall performance.

---

## Conclusion

This project demonstrates the use of **Polynomial Regression** for predicting employee salaries based on position level. Unlike Linear Regression, which assumes a straight-line relationship between variables, Polynomial Regression can model curved relationships and provide more accurate predictions for non-linear datasets. This makes it well suited for salary prediction, where salary growth does not increase linearly with position level. One key advantage of Polynomial Regression is its ability to capture complex patterns while remaining relatively simple to implement.

---

