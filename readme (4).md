Customer Churn Prediction using Machine Learning

Project Overview

Customer churn is one of the biggest challenges faced by telecom companies. This project predicts whether a customer is likely to leave the company based on customer information using Machine Learning techniques.

The objective is to help businesses identify customers who are at risk of churning so that appropriate retention strategies can be implemented.

Problem Statement

Customer acquisition is expensive compared to customer retention. By predicting customer churn in advance, companies can take proactive measures to retain valuable customers and reduce revenue loss.

Dataset

Dataset: Telco Customer Churn Dataset

The dataset contains customer information such as:

Gender

Senior Citizen

Partner

Dependents

Tenure

Phone Service

Internet Service

Contract Type

Payment Method

Monthly Charges

Total Charges

Churn (Target Variable)

Technologies Used

Python

Pandas

NumPy

Matplotlib

Scikit-learn

Jupyter Notebook

Project Workflow

Import required libraries

Load the dataset

Data cleaning and preprocessing

Exploratory Data Analysis (EDA)

Feature encoding

Train-test split

Train Machine Learning models

Evaluate model performance

Save the trained model

Machine Learning Models Used

Logistic Regression

Decision Tree Classifier

Random Forest Classifier

The best-performing model was selected based on its evaluation metrics.

Evaluation Metrics

The models were evaluated using:

Accuracy Score

Confusion Matrix

Classification Report

ROC Curve

AUC Score

Project Structure

Customer-Churn-Prediction/
│── customer_churn_prediction.ipynb
│── customer_churn_model.pkl
│── requirements.txt
│── README.md

How to Run

Clone this repository.

Install the required libraries using:

pip installcells in sequence.

View the model evaluation results.

Future Improvements

Deploy the model using Streamlit or Flask