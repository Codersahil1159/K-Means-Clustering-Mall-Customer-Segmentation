# K-Means Clustering – Mall Customer Segmentation

## 📌 Project Overview

This project uses **K-Means Clustering**, an unsupervised Machine Learning algorithm, to segment mall customers into different groups based on their annual income and spending score.

The objective is to identify meaningful customer segments that can help a mall's marketing team understand customer behaviour and develop targeted marketing strategies.

## 🎯 Problem Statement

A shopping mall collects customer information such as age, gender, annual income and spending score.

The marketing team wants to perform targeted marketing but does not have predefined customer categories or labels.

The objective is to build a K-Means Clustering model that groups customers into meaningful clusters based on their annual income and spending score.

## 📊 Dataset Description

**Dataset:** Mall Customers

The dataset contains customer information with the following attributes:

| Column | Description |
|---|---|
| CustomerID | Unique customer identification number |
| Gender | Customer gender |
| Age | Customer age |
| Annual Income (k$) | Annual income in thousands of dollars |
| Spending Score (1-100) | Spending score assigned to the customer |

**Features selected for clustering:**
- Annual Income (k$)
- Spending Score (1-100)

CustomerID was removed because it is an identification column and is not useful for clustering.

## 🛠️ Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## ⚙️ Project Workflow

### 1. Import Libraries
Import the required libraries for data manipulation, visualization and machine learning.

### 2. Load Dataset
Load the Mall Customers dataset using Pandas.

### 3. Data Understanding
- Explore the first few records.
- Check dataset information using `info()`.
- Analyse statistical summaries using `describe()`.

### 4. Data Cleaning
- Remove the unnecessary CustomerID column.
- Check missing values.
- Check duplicate records.

### 5. Exploratory Data Analysis (EDA)
- Analyse gender distribution.
- Create pair plots to understand relationships between customer attributes.
- Explore customer income and spending behaviour.

### 6. Feature Selection
Select two features for clustering:

- Annual Income (k$)
- Spending Score (1-100)

### 7. Build K-Means Model
Import KMeans from Scikit-learn and fit the clustering model on the selected features.

### 8. Elbow Method
Use the Elbow Method to identify the optimal number of clusters.

Calculate Sum of Squared Errors (SSE), also known as inertia, for different values of K.

Plot the Elbow Curve to identify a suitable number of clusters.

### 9. Final Model
Select **K = 5** as the optimal number of clusters and train the final K-Means model.

### 10. Cluster Visualization
Visualize the customer clusters using a scatter plot.

- Different colours represent different customer clusters.
- Red points represent cluster centroids.

## 🧠 Key Concepts Learned

- Unsupervised Machine Learning
- K-Means Clustering
- Customer Segmentation
- Centroids
- Sum of Squared Errors (SSE)
- Inertia
- Elbow Method
- Cluster Visualization

## 📈 Results

The K-Means algorithm segments mall customers into five clusters based on annual income and spending score.

These clusters help identify different customer spending patterns and income groups.

## 🚀 Conclusion

This project demonstrates how K-Means Clustering can be used to solve a real-world customer segmentation problem.

By grouping customers according to their income and spending behaviour, businesses can better understand their customers and develop more effective targeted marketing strategies.

## 👨‍💻 Author

Created as part of my Data Science and Machine Learning learning journey.
