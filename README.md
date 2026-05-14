# Zomato Dataset Analysis & Machine Learning Prediction

## Project Overview

This project focuses on performing **Exploratory Data Analysis (EDA)** and applying **Machine Learning models** on the **Zomato Dataset** to analyze restaurant-related data and predict target outcomes based on available features.

The main objective was to explore the dataset, preprocess it, visualize important trends, and evaluate multiple machine learning models to determine how effectively they can predict the selected target variable.

---

## Dataset Description

The Zomato dataset contains restaurant-related information such as:

* Restaurant names
* Locations
* Online ordering availability
* Table booking options
* Ratings
* Votes
* Approximate cost for two people
* Restaurant types
* Cuisines

This dataset provides useful insights into customer preferences and restaurant performance.

---

## Project Workflow

### 1. Data Cleaning & Preprocessing

* Removed missing or inconsistent values
* Converted categorical variables into numerical form using encoding techniques
* Handled duplicate records
* Processed text-based columns for model compatibility
* Split data into training and testing sets

---

### 2. Exploratory Data Analysis (EDA)

Key analyses included:

* Distribution of restaurant ratings
* Popular restaurant types
* Cost analysis
* Online order vs rating relationships
* Location-based restaurant trends
* Correlation analysis between features

Visualization tools used:

* Matplotlib
* Seaborn

---

### 3. Machine Learning Models Applied

Several models were tested to evaluate prediction performance, including:

* Linear Regression
* Support Vector Regression (SVR)
* Cross-Validation techniques

---

## Model Performance Summary

The models produced relatively low predictive accuracy, with R² scores around **0.38**, indicating limited ability to accurately capture patterns in the dataset.

### Key Findings:

* The dataset contains complex non-linear relationships
* Similar train/test scores suggest **underfitting**

---

## Challenges Faced

* High variability in restaurant-related features
* Complex categorical data
* Non-linear relationships
* Feature limitations
* Potential need for better feature engineering

---

## Conclusion

This project demonstrates that while traditional machine learning models can provide baseline insights, the Zomato dataset requires more advanced approaches for stronger predictive performance.

### Recommended Future Improvements:

* Random Forest Regressor
* XGBoost / Gradient Boosting
* Hyperparameter tuning
* Better feature engineering
* Outlier treatment
* Advanced categorical encoding

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---


## Project Goal

To understand restaurant market patterns using Zomato data and evaluate the effectiveness of machine learning techniques for predictive analysis.

---

## Final Note

Although the achieved accuracy was not high, this project provided valuable practical experience in:

* Data preprocessing
* EDA
* Model evaluation
* Understanding real-world dataset complexity

This makes it an important step toward building more optimized predictive systems in future data science projects.
