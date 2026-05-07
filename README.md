# Outlier Detection on Mall Customer Data

## Overview

This project focuses on detecting anomalies and unusual customer behavior in the Mall Customer dataset using statistical methods and machine learning based outlier detection techniques.

Outlier detection helps identify data points that significantly differ from normal observations. These anomalies may represent rare customer behavior, unusual spending patterns, or valuable business insights.

The project implements multiple approaches to detect and visualize different types of outliers including:

Global Outliers
Contextual Outliers
Collective Outliers

The following techniques were used:

Isolation Forest
Z Score Method
k Nearest Neighbors
DBSCAN Clustering
Principal Component Analysis

---

# Dataset

The project uses the Mall Customer dataset containing customer demographic and spending information.

## Dataset Features

Customer ID
Gender
Age
Annual Income
Spending Score

---

# Project Workflow

## Data Preprocessing

The following preprocessing steps were performed:

Removed Customer ID column
Converted Gender into numerical format
Cleaned column names for easier processing

---

# Types of Outliers

## Global Outliers

Detected using statistical analysis on Annual Income distribution.

## Contextual Outliers

Detected by analyzing spending behavior within specific age groups.

## Collective Outliers

Detected by identifying clusters of customers with unusually high spending scores.

---

# Techniques Implemented

## 1. Isolation Forest

An unsupervised machine learning algorithm used for anomaly detection through random partitioning.

## 2. Z Score Method

A statistical method that detects points far from the mean using standard deviation.

## 3. k Nearest Neighbors

A distance based method used to identify points far from neighboring observations.

## 4. DBSCAN Clustering

A density based clustering algorithm that identifies sparse points as noise.

## 5. Principal Component Analysis

Used for dimensionality reduction and visualization of outliers.

---

# Results

The project successfully identified multiple forms of anomalies in customer behavior data.

Key observations include:

Customers with extremely high income were detected as global outliers
Abnormal spending patterns within age groups were identified as contextual outliers
Groups of high spending customers formed collective outliers
Isolation Forest effectively separated anomalies from normal observations
DBSCAN identified sparse noise points as outliers
PCA provided clear visualization of anomaly separation

---

# Libraries Used

Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit learn

---

# Applications

Customer segmentation
Retail analytics
Behavior analysis
Fraud detection
Data preprocessing and cleaning

---

# Conclusion

This project demonstrates how different statistical and machine learning techniques can be used to detect anomalies in customer datasets. Each method identifies outliers from a different perspective, making combined analysis more effective.

The study also highlights the importance of visualization techniques in understanding customer behavior and anomaly distribution.

---

# Author

Isha Aditi

