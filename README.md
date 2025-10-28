# Mall Customer Segmentation Using K-Means Clustering

## Project Overview
This project performs **customer segmentation** using the **Mall Customers dataset** from Kaggle.  
The goal is to group customers based on their **annual income** and **spending score** to help businesses understand different customer behaviors and target marketing strategies effectively.

---

## Dataset
**Source:** [Mall Customers Dataset – Kaggle](https://www.kaggle.com/datasets/shwetabh123/mall-customers)  
The dataset contains the following columns:
- `CustomerID` – Unique identifier for each customer  
- `Genre` – Gender of the customer  
- `Age` – Age of the customer  
- `Annual Income (k$)` – Annual income in thousand dollars  
- `Spending Score (1-100)` – Score assigned based on customer behavior and spending nature  

**Shape:** 200 rows × 5 columns  

---

## Steps in the Analysis

1. **Importing Libraries** – NumPy, Pandas, Matplotlib, Seaborn, and scikit-learn.  
2. **Data Loading & Exploration** – Checked structure, missing values, and data types.  
3. **Feature Selection** – Used `Annual Income` and `Spending Score` for clustering.  
4. **Finding Optimal Clusters** – Applied the **Elbow Method** to determine the best number of clusters (found **5 clusters**).  
5. **Model Building** – Used the **K-Means algorithm** to group customers.  
6. **Visualization** – Plotted customer segments with cluster centroids for better understanding.

---

## Results & Interpretation

The Elbow Method indicated **5 optimal clusters** representing different customer groups:

| Cluster | Description | Characteristics |
|----------|--------------|----------------|
| 1 | Low Income, Low Spending | Budget-conscious customers |
| 2 | High Income, High Spending | Premium customers with high purchasing power |
| 3 | Medium Income, Medium Spending | Average customers |
| 4 | High Income, Low Spending | Wealthy but conservative spenders |
| 5 | Low Income, High Spending | Impulsive or young spenders |

---

## Conclusion

This analysis successfully segments mall customers into five groups using K-Means clustering.  
It provides valuable insights for **targeted marketing, customer retention**, and **business decision-making** by identifying unique spending behaviors and income levels.

---

## Technologies Used
- Python  
- NumPy  
- Pandas  
- Matplotlib  
- Seaborn  
- scikit-learn  

---

## How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/mall-customer-segmentation.git
