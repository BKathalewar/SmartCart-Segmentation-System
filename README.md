## Project Overview

This project focuses on customer segmentation for an e-commerce platform called **SmartCart**. The objective is to group customers with similar purchasing behavior using unsupervised machine learning techniques. Customer segmentation helps businesses understand their customers better, improve marketing strategies, increase customer retention, and deliver personalized recommendations.

## Problem Statement

SmartCart has customer data containing demographics, purchase history, website activity, and customer engagement. Instead of using the same marketing strategy for every customer, this project applies clustering algorithms to identify meaningful customer segments based on their behavior and purchasing patterns.

## Dataset

- **2240 customer records**
- **22 features**

The dataset includes:
- Customer demographics
- Income
- Education
- Marital status
- Product spending
- Purchase frequency
- Website visits
- Customer recency
- Complaint history

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Machine Learning Techniques

The following clustering algorithms were implemented and compared:

- **K-Means Clustering**
- **Agglomerative Clustering**

The clustering performance was evaluated using:

- **Elbow Method** (to determine the optimal number of clusters for K-Means)
- **Silhouette Score** (to evaluate the quality of the generated clusters)

## Project Workflow

1. Load the dataset
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature scaling
5. Determine the optimal number of clusters using the Elbow Method
6. Apply K-Means Clustering
7. Apply Agglomerative Clustering
8. Evaluate the clusters using the Silhouette Score
9. Visualize and analyze the customer segments

## Project Outcome

The project successfully segments customers into different groups based on their purchasing behavior and engagement. These customer segments can help businesses:

- Identify high-value customers
- Design targeted marketing campaigns
- Improve customer retention
- Understand customer behavior
- Support data-driven business decisions
