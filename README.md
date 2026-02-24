# Task_1_Email_Spam_Classification_Gull
Task-01-Arch-tech
📧 Email Spam Classification using Machine Learning

A Machine Learning project that classifies emails as Spam or Not Spam (Ham) using Natural Language Processing (NLP) techniques and multiple classification models.

 Project Overview
This project builds and compares multiple machine learning models to detect spam emails.
The workflow includes:

Exploratory Data Analysis (EDA)
 Text Preprocessing
 TF-IDF Feature Extraction
 Model Training (NB, Logistic Regression, SVM)
 Model Evaluation
 Streamlit Web Application
 Dataset
Dataset used: Emails for Spam or Ham Classification (TREC 2005)
Source: Kaggle
 Kaggle Link:
https://www.kaggle.com/datasets/bayes2003/emails-for-spam-or-ham-classification-trec-2005
The dataset contains:
Email text content
Spam/Ham labels
Cleaned email text file for direct ML usage

 Technologies Used
Python
Pandas
NumPy
Scikit-learn
Matplotlib
Seaborn
Streamlit
TF-IDF Vectorization

 Machine Learning Models Compared
Model	Description
Multinomial Naive Bayes	Probabilistic model ideal for text classification
Logistic Regression	Linear model for binary classification
Support Vector Machine (SVM)	Margin-based classifier with strong performance in NLP
 Model Performance
Model	Accuracy (Approx.)
Naive Bayes	95–97%
Logistic Regression	97–98%
SVM	98–99%

Best Performing Model: Support Vector Machine (SVM)

 Features Implemented
Lowercasing
Punctuation removal
URL removal
Number removal
Stopword removal
TF-IDF with bi-grams
Model comparison visualization

Confusion Matrix

Custom prediction function
