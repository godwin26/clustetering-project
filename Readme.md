# Customer Segmentation Using K-Means Clustering

This project performs customer segmentation using the **K-Means Clustering** algorithm.  
The goal is to group mall customers based on **Age**, **Annual Income**, and **Spending Score** to help businesses understand different customer types and target them effectively.

---

## 📌 Project Overview

This project demonstrates:

- Exploratory Data Analysis (EDA)
- Feature Selection
- Feature Scaling using StandardScaler
- Finding optimal clusters using the Elbow Method
- Applying K-Means clustering
- Visualizing clusters in 2D and 3D
- Interpreting business insights from generated clusters

---

## 📂 Dataset

Dataset used: **Mall_Customers.csv**

Contains the following columns:

- CustomerID  
- Gender  
- Age  
- Annual Income (k$)  
- Spending Score (1–100)  

This dataset is widely used for clustering and segmentation practice.

---

## ⚙️ Tech Stack / Libraries

- Python 3.x  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

## 🚀 Steps Performed

### 1. Data Loading
Loaded the dataset and inspected structure, data types, and missing values.

### 2. Feature Selection
Selected numerical features:
- Age  
- Annual Income  
- Spending Score  

### 3. Feature Scaling
Standardized features using:

```python
StandardScaler()
