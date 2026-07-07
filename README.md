# Breast Cancer Classification Using Logistic Regression

## Project Overview

This project uses Logistic Regression to classify breast cancer tumors as **Benign** or **Malignant** based on various diagnostic features. The objective is to build a machine learning model that can accurately predict the class of a tumor using patient data.

## Dataset

The dataset is the Breast Cancer Wiscons in Dataset available in Scikit-Learn.

* Total Samples: 569
* Features: 30
* Target Classes:

  * 0 → Malignant
  * 1 → Benign

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* Matplotlib
* Seaborn

## Project Workflow

### 1. Data Loading

* Loaded the Breast Cancer Wisconsin dataset using Scikit-Learn.
* Converted the dataset into a Pandas DataFrame.

### 2. Data Exploration

* Checked dataset shape and feature information.
* Verified missing values.
* Analyzed target class distribution.

### 3. Data Preprocessing

* Separated features and target variable.
* Performed train-test split.
* Applied StandardScaler to standardize feature values.

### 4. Model Building

* Implemented Logistic Regression for binary classification.
* Trained the model using the training dataset.

### 5. Model Evaluation

* Generated predictions on the test dataset.
* Evaluated model performance using:

  * Accuracy Score
  * Confusion Matrix
  * Precision
  * Recall
  * F1 Score

## Key Concepts Practiced

* Binary Classification
* Logistic Regression
* Train-Test Split
* Feature Scaling
* Standardization
* Confusion Matrix
* Precision
* Recall
* F1 Score
* Hyperparameter Tuning (Concept)

## Results

The Logistic Regression model achieved strong classification performance on the Breast Cancer Wisconsin dataset after applying feature scaling and proper train-test splitting.

## Future Improvements

* Hyperparameter Tuning using GridSearchCV
* ROC-AUC Analysis
* Cross Validation
* Model Comparison with:

  * Decision Tree
  * Random Forest
  * Support Vector Machine (SVM)
  * XGBoost

## Author

Gowtham Gorrepati

Integrated M.Tech in Software Engineering | Aspiring Data Scientist & Machine Learning Engineer
