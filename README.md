# 🧠 Customer Segmentation using DBSCAN

## 📌 Project Overview
This project applies **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)** to perform customer segmentation based on purchasing behavior.

The goal is to identify natural customer groupings and detect outliers without predefining the number of clusters.

---

## 🎯 Objective
- Segment customers based on Annual Income and Spending Score  
- Identify natural clusters using density-based learning  
- Detect outliers (noise points)  
- Compare DBSCAN with K-Means and Hierarchical Clustering  

---

## 📊 Dataset Description
The dataset includes customer attributes:

- Customer ID  
- Gender  
- Age  
- Annual Income  
- Spending Score (1–100)  

For clustering, we used:
- Annual Income  
- Spending Score  

---

## 🧹 Data Preprocessing
- Selected relevant numerical features  
- Handled missing values (if any)  
- Applied StandardScaler for normalization  

Standardization is necessary because DBSCAN relies on distance-based similarity.

---

## 🧠 Model Used

### DBSCAN (Density-Based Clustering)

DBSCAN groups points that are closely packed together and labels points in low-density regions as noise.

### Key Parameters:
- **eps**: Maximum distance between two points to be considered neighbors  
- **min_samples**: Minimum number of points required to form a cluster  

---

## 📈 Results

- DBSCAN grouped most data points into a single dominant cluster  
- A small number of points were identified as noise (outliers)  
- No strong density separation was observed in the dataset  

---

## 🔍 Key Insights

- Customer behavior in this dataset is continuous rather than clearly separated  
- DBSCAN effectively identified outliers but did not find multiple dense clusters  
- The dataset structure is better suited for partition-based clustering methods  

---

## ⚖️ Comparison with Other Algorithms

| Algorithm | Behavior |
|-----------|----------|
| K-Means | Forces data into predefined clusters |
| Hierarchical Clustering | Builds hierarchical relationships between clusters |
| DBSCAN | Detects density-based clusters and outliers |

K-Means and Hierarchical Clustering provided more structured segmentation for this dataset.

---

## 🛠️ Tools & Libraries
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Scikit-learn  

---

## 🚀 Conclusion
DBSCAN revealed that the dataset does not contain strongly separated density-based clusters.

Instead, most customers form a single dense group with a few outliers, indicating that partition-based clustering methods are more appropriate for this dataset.
