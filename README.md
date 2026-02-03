# Mall-Customer-Segmentation

#Customer Segmentation using KMeans

##Objective

To group customers into meaningful segments using the KMeans clustering algorithm based on their annual income and spending behavior.

##Problem Description

Customer segmentation helps businesses understand different types of customers and design better marketing strategies. In this task, unsupervised learning is used to automatically group customers without using any target label.

##Dataset Information

•	Dataset: Mall Customer Dataset

•	Features Used:

o	Annual Income (k$)

o	Spending Score (1–100)

Note: There is no target variable because this is a clustering problem.

##Tools & Libraries Used

•	Python

•	Pandas

•	NumPy

•	Scikit-learn

•	Matplotlib

•	Jupyter Notebook

##Step-by-Step Approach

1. Load the Dataset

The customer dataset is loaded and basic inspection is done to understand its structure.

2. Data Cleaning

Removed the CustomerID column because it does not affect clustering.

3. Feature Selection

Selected Annual Income and Spending Score for clustering.

4. Feature Scaling

Applied StandardScaler to normalize the data since KMeans is distance-based.

5. Elbow Method

Used the elbow method to determine the optimal number of clusters (K).

6. KMeans Clustering

Trained the KMeans model using the optimal K value and assigned cluster labels.

7. Visualization

Plotted clusters to visualize different customer segments.

##Results

•	Customers were grouped into distinct clusters

•	Each cluster represents a different customer spending behavior

•	Helps identify high-value and low-value customers

##Files Included

•	code.ipynb

•	README.md

##Conclusion

KMeans clustering successfully segmented customers based on income and spending score. This approach is useful for business decision-making and targeted marketing strategies.

