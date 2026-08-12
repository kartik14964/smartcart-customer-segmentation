# SmartCart Customer Segmentation & Behavioral Analysis 🛒📊

## 📌 Project Overview
The goal of this project is to analyze customer data for a retail/e-commerce company ("SmartCart") to discover distinct customer groups using Unsupervised Machine Learning. By understanding different purchasing behaviors and demographics, the business can run targeted marketing campaigns, optimize inventory, and improve customer retention without needing explicit labels for each customer.

## 🛠️ Data & Feature Engineering
*   **Dataset:** `smartcart_customers.csv` containing demographic and purchasing behavior data for over 2,200 customers.
*   **Data Cleaning:** Handled missing values (e.g., imputing missing `Income` with the median). 
*   **Feature Engineering:** Engineered several high-value composite features to make the clustering more effective:
    *   **Age:** Calculated from `Year_Birth`.
    *   **Customer Tenure:** Calculated from `Dt_Customer` to understand loyalty (in days).
    *   **Total Spending:** Aggregated spending across Wines, Fruits, Meat, Fish, Sweets, and Gold.
    *   **Total Children:** Combined kids and teens.
    *   Categorized `Education` (Undergraduate, Graduate, Postgraduate) and `Living_With` status.

## 🧠 Technical Approach (The "How")
1.  **Data Preprocessing:** Used `OneHotEncoder` for categorical variables and `StandardScaler` to normalize the numerical features (crucial for distance-based clustering algorithms).
2.  **Algorithms Used:** 
    *   **K-Means Clustering:** Tested multiple values of `k` (using the Elbow Method) and ultimately segmented the customer base into **4 distinct clusters**.
    *   **Agglomerative (Hierarchical) Clustering:** Explored as an alternative clustering technique.
    *   **PCA (Principal Component Analysis):** Utilized to reduce dimensionality and visualize the high-dimensional clusters.
3.  **Evaluation:** Used the `silhouette_score` metric to validate the density and separation of the formed clusters.

## 🚀 Business Impact
By identifying these 4 distinct clusters, the business can move away from generic marketing and run highly targeted, personalized campaigns based on actual spending habits, demographics, and loyalty metrics.

## 💻 Tech Stack
*   **Python** (Pandas, NumPy)
*   **Scikit-Learn** (KMeans, AgglomerativeClustering, PCA, StandardScaler, OneHotEncoder, silhouette_score)
*   **Matplotlib / Seaborn** (Data Visualization)
