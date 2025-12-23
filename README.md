# Social Media Usage Analysis using PCA and Clustering

## Overview
This project presents a **research-grade exploratory data analysis (EDA), dimensionality reduction, and clustering study** on a **social media usage dataset**. The pipeline integrates **statistical analysis, visualization, Principal Component Analysis (PCA), and both K-Means and Hierarchical Clustering** to uncover latent behavioral patterns among users.

The work is structured to meet **graduate-level (MIT/Stanford-grade) research portfolio standards**, emphasizing interpretability, methodological rigor, and reproducibility.

---

## Objectives
- Perform thorough **data auditing and exploratory analysis**
- Identify correlations and distributional properties of features
- Apply **PCA** to reduce dimensionality and study variance structure
- Use **unsupervised clustering** to group similar usage patterns
- Visualize clusters in 2D, 3D, and interactive formats
- Compare **partition-based and hierarchical clustering approaches**

---

## Dataset
- **Source:** Social media usage dataset (CSV)
- **Rows:** Individual users
- **Columns:** Demographic + behavioral indicators
- **Target:** None (fully unsupervised analysis)

---

## Data Cleaning & Preparation
The following preprocessing steps are applied:

- Dropped non-informative identifier column (`User_ID`)
- Checked for:
  - Missing values
  - Duplicate records
  - Unique value counts
- Statistical summaries for:
  - Numerical features
  - Categorical features
- One-hot encoding for categorical variables
- Feature scaling using **StandardScaler**

This ensures all variables contribute fairly to distance-based methods.

---

## Exploratory Data Analysis (EDA)
Key EDA techniques include:

- Correlation heatmap for numerical features
- Boxplots to detect outliers
- Histograms to inspect distributions
- Skewness analysis for distribution asymmetry

These steps establish a strong statistical understanding before modeling.

---

## Dimensionality Reduction: PCA
- **Method:** Principal Component Analysis
- **Components retained:** 4
- **Analysis includes:**
  - Explained variance ratio
  - Cumulative variance
  - Scree plot
  - PCA loadings heatmap

### Visualizations
- 2D PCA scatter plot
- 3D PCA plot with 4th component encoded as color
- Interpretation of feature contributions via loadings

This step reveals latent dimensions driving social media usage behavior.

---

## Clustering Analysis

### K-Means Clustering
- Clustering performed on **PCA-transformed space**
- Optimal number of clusters selected using:
  - Elbow method (inertia)
  - Silhouette score
- Final choice: **k = 2**

**Visualizations:**
- 2D PCA cluster scatter plot
- Interactive 3D Plotly visualization

---

### Hierarchical Clustering
- **Method:** Agglomerative clustering (Ward linkage)
- Cluster assignments compared with K-Means
- Full **dendrogram visualization** for interpretability

This comparison strengthens the robustness of the clustering conclusions.

---

## Cluster Interpretation
- Cluster labels merged back into dataset
- Cluster-wise mean profiles computed
- Indicators grouped by behavioral similarity
- Enables high-level characterization of user segments

---

## Tools & Technologies
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Plotly (interactive visualization)
- Scikit-learn
- SciPy

---

## Research Significance
This project demonstrates:
- End-to-end unsupervised learning workflow
- Strong statistical grounding before modeling
- Proper use of PCA for structure discovery
- Multi-method clustering validation
- Clear, interpretable visual analytics

It is suitable for:
- Behavioral analytics research
- Social data mining
- User segmentation studies
- Graduate admissions and research portfolios

---

## Possible Extensions
- Add DBSCAN or Spectral Clustering
- Incorporate temporal usage patterns
- Perform cluster stability analysis
- Link clusters to downstream prediction tasks

---

## Author Note
This repository is designed as a **research-quality unsupervised learning case study**, prioritizing clarity, rigor, and interpretability over black-box modeling.
