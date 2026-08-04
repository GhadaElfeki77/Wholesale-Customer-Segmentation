# Wholesale-Customer-Segmentation

# 🏪 Wholesale Customer Segmentation using Unsupervised Machine Learning

## 📌 Overview

This project applies **Unsupervised Machine Learning** techniques to segment wholesale customers based on their annual spending across different product categories. The goal is to identify meaningful customer groups that can support targeted marketing strategies and business decision-making.

---

## 🎯 Objectives

* Explore and understand customer purchasing behavior.
* Perform data cleaning and preprocessing.
* Apply feature scaling using StandardScaler.
* Identify the optimal number of customer clusters.
* Compare multiple clustering algorithms.
* Visualize customer segments using PCA.
* Generate business insights from cluster profiles.

---

## 📂 Dataset

**Dataset:** Wholesale Customers Dataset

Dataset The dataset used in this project was obtained from Kaggle. Original Dataset:
https://archive.ics.uci.edu/dataset/292/wholesale+customers?utm_source=chatgpt.com
 Thanks to the dataset author for making this data publicly available.

The dataset contains annual spending information for wholesale customers across different product categories.

### Features

| Feature          | Description                              |
| ---------------- | ---------------------------------------- |
| Channel          | Customer type                            |
| Region           | Geographic region                        |
| Fresh            | Annual spending on fresh products        |
| Milk             | Annual spending on milk products         |
| Grocery          | Annual spending on grocery products      |
| Frozen           | Annual spending on frozen products       |
| Detergents_Paper | Annual spending on detergents and paper  |
| Delicassen       | Annual spending on delicatessen products |

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* SciPy
* Joblib
* Jupyter Notebook

---

## 📊 Exploratory Data Analysis

The project includes:

* Dataset overview
* Missing value analysis
* Duplicate detection
* Descriptive statistics
* Histograms
* Boxplots
* Correlation heatmap
* Pairplot
* Outlier detection

---

## 🤖 Machine Learning Techniques

### Data Preprocessing

* Data Cleaning
* Feature Selection
* StandardScaler

### Clustering Algorithms

* K-Means Clustering
* Hierarchical Clustering
* DBSCAN

### Cluster Evaluation

* Elbow Method
* Silhouette Score
* PCA Visualization
* Cluster Profiling

---

## 📈 Results

The analysis successfully identified customer segments with different purchasing behaviors.

Key outcomes include:

* Optimal number of customer clusters using the Elbow Method and Silhouette Score.
* Clear visualization of customer groups using PCA.
* Comparison of K-Means, Hierarchical Clustering, and DBSCAN.
* Cluster profiles highlighting differences in spending patterns.
* Business insights to support customer segmentation and marketing strategies.

---

## 📁 Project Structure

```text
Wholesale-Customer-Segmentation/
│
├── data/
│   └── Wholesale customers data.csv
│
├── notebooks/
│   └── Wholesale_Customer_Segmentation.ipynb
│
├── images/
│   ├── correlation_heatmap.png
│   ├── pairplot.png
│   ├── elbow_curve.png
│   ├── pca_clusters.png
│   ├── hierarchical_dendrogram.png
│   └── cluster_profile_heatmap.png
│
├── models/
│   └── kmeans_model.pkl
│
├── results/
│   ├── clustered_dataset.csv
│   ├── cluster_profile.csv
│   └── silhouette_scores.csv
│
├── README.md
├── requirements.txt
└── LICENSE
```

---

## 🚀 How to Run

1. Clone the repository:

```bash
git clone https://github.com/GhadaElfeki77/Wholesale-Customer-Segmentation.git
```

2. Install the required packages:

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook and run all cells.

---

## 💼 Business Value

Customer segmentation enables businesses to:

* Improve customer targeting.
* Personalize marketing campaigns.
* Optimize inventory planning.
* Enhance customer relationship management.
* Support data-driven business decisions.

---

## 🔮 Future Improvements

* Gaussian Mixture Models (GMM)
* OPTICS Clustering
* Interactive dashboards with Plotly or Streamlit
* Automated cluster recommendation
* Deployment as a web application

---

## 👨‍💻 Author

**Your Name** Dr Ghada Elfeki

Data Analyst | Machine Learning | Python | Data Science

* LinkedIn: https://www.linkedin.com/in/ghada-elfeki-b5b6692a6
* GitHub: https://github.com/yourusername
* Kaggle: [https://www.kaggle.com/code/ghadaelfeki/notebookwholesale-customers-ml-project-gh]

---

⭐ If you found this project helpful, consider giving it a **Star** on GitHub!
