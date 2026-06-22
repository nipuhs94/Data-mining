# Data-mining
This includes tasks such as data cleaning, finding and dealing with missing data and performing feature compatibilities. The filtered data is loaded into tables and choosing an appropriate data mining model plays a vital role in predicting a given feature.

End-to-End Data Mining and Classification Project

Project Overview

This project demonstrates a complete data mining and machine learning workflow, from data extraction and preprocessing through to model development, evaluation, and prediction. The objective was to predict a target class variable using multiple classification algorithms while following industry-standard data preparation and model validation practices.

The project combines exploratory data analysis, feature engineering, feature selection, class balancing, model comparison, cross-validation, and performance evaluation to identify the most effective predictive model.

Business Problem

The primary objective of this project was to build a reliable classification model capable of predicting the target variable “class” from a large dataset stored within an SQLite database.

The project focused on identifying the most informative features, improving data quality, addressing class imbalance, and comparing multiple machine learning algorithms to maximise predictive performance.

Data Sources

Data was extracted from:

* SQLite Database
* Training Dataset (5,000 records)
* Testing Dataset (500 records)

The database was accessed using Python and loaded into Pandas DataFrames for analysis and modelling.

Methodology

The project followed a structured data mining framework consisting of:

Data Exploration

Initial analysis included:

* Dataset structure review
* Feature inspection
* Data type analysis
* Target variable identification
* Distribution analysis

Data Preprocessing

Several preprocessing techniques were applied to improve data quality:

* Missing value detection
* Missing value treatment
* Feature correlation analysis
* Removal of low-value attributes
* Duplicate record detection
* Duplicate removal
* Data type conversion

Categorical variables were converted into numerical values using:

* Label Encoding

Feature Selection

Two independent feature selection techniques were applied:

LASSO Regression

Used to identify important predictors with strong linear relationships.

Random Forest Feature Importance

Used to identify predictors contributing to nonlinear relationships.

Only features selected by both methods were retained, reducing noise and improving model focus.

Class Balancing

The target variable exhibited class imbalance.

To address this issue:

* Oversampling techniques were applied
* Minority classes were increased to achieve a balanced class distribution

This helped reduce classification bias and improve model performance.

Machine Learning Models

Four classification algorithms were developed and compared:

K-Nearest Neighbour (KNN)

Distance-based classification using nearest observations in feature space.

Naive Bayes

Probabilistic classifier based on Bayes’ Theorem.

Decision Tree

Rule-based classification model that creates hierarchical decision structures.

Random Forest

Ensemble learning model combining multiple decision trees to improve prediction accuracy and reduce overfitting.

Model Evaluation

Models were evaluated using:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrices
* Cross-Validation

Cross-validation was used to estimate performance on unseen data and improve model reliability.

Key Findings

Feature Engineering Success

Feature selection reduced the dataset to the most informative predictors while removing noise and redundant information.

Improved Data Quality

Missing values, duplicates, and categorical variables were successfully addressed, creating a cleaner and more reliable dataset.

Classification Performance

Among the models evaluated:

* Random Forest achieved the strongest overall performance
* Decision Tree also performed strongly
* KNN and Naive Bayes provided useful benchmark comparisons

Prediction Accuracy

The final selected models achieved:

* Approximately 80%+ classification accuracy during model evaluation
* Approximately 85%+ accuracy on validation data

These results indicate strong predictive capability after data preparation and feature optimisation.

Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* SQLite
* Matplotlib
* Seaborn

Skills Demonstrated

* Data Mining
* Machine Learning
* Data Cleaning
* Feature Engineering
* Feature Selection
* Exploratory Data Analysis
* Data Visualisation
* Class Balancing
* Model Evaluation
* Cross Validation
* Classification Algorithms
* SQLite Database Integration
* Predictive Analytics

Project Outcome

This project demonstrates an end-to-end machine learning pipeline, highlighting the importance of data preparation, feature selection, model evaluation, and validation. The results show how structured preprocessing and model comparison can significantly improve classification accuracy and create reliable predictive systems for real-world applications.

The project provides practical experience in applying machine learning techniques to structured datasets and evaluating model performance using industry-standard metrics.
