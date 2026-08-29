# 🌍 Country Clustering Analysis

A comprehensive unsupervised machine learning project that segments countries based on economic, health, and demographic indicators.

The project compares multiple clustering algorithms and evaluates them using both quantitative metrics and cluster interpretability.

## 📌 Project Objective

The objective of this project is to identify meaningful groups of countries without using predefined target labels.

Countries are clustered based on indicators such as:

- Child mortality
- Exports
- Health expenditure
- Imports
- Income
- Inflation
- Life expectancy
- Fertility rate
- GDP per capita

## 📊 Dataset

The dataset contains **167 countries** and **9 numerical socioeconomic indicators**.

No target variable is available, making this an **unsupervised learning problem**.

## 🔎 Exploratory Data Analysis

The exploratory analysis included:

- Missing value analysis
- Duplicate detection
- Distribution analysis
- Outlier analysis
- Correlation analysis

Strong relationships were observed between several variables, including income and GDP per capita, as well as child mortality and life expectancy.

## ⚙️ Data Preprocessing

`RobustScaler` was used to scale the numerical features.

This approach was selected because the dataset contains several genuine extreme country profiles, and RobustScaler reduces their influence without removing them from the analysis.

## 📉 Principal Component Analysis

PCA was applied to reduce dimensionality before clustering.

The original **9 features were reduced to 4 principal components**, preserving approximately **89.7% of the total variance**.

## 🤖 Clustering Algorithms

Four clustering approaches were evaluated:

- K-Means
- Hierarchical Clustering
- DBSCAN
- HDBSCAN

K-Means and Hierarchical Clustering were evaluated across different numbers of clusters.

DBSCAN and HDBSCAN were additionally evaluated based on their ability to identify noise observations.

## 📈 Model Comparison

| Algorithm | Clusters | Noise Ratio | Silhouette | Davies-Bouldin | Calinski-Harabasz |
|---|---:|---:|---:|---:|---:|
| K-Means | 2 | 0.0% | 0.441 | 0.990 | 96.209 |
| Hierarchical | 2 | 0.0% | 0.448 | 0.970 | 95.753 |
| DBSCAN | 2 | 20.4% | 0.477 | 0.665 | 83.341 |
| HDBSCAN | 2 | 16.2% | 0.455 | 0.698 | 81.499 |

> DBSCAN and HDBSCAN metrics were calculated after excluding noise observations, so their scores should be interpreted together with their noise ratios rather than compared directly with partition-based methods.

## 🏆 Final Model

**Hierarchical Clustering** was selected as the final model.

Although DBSCAN achieved stronger Silhouette and Davies-Bouldin scores on non-noise observations, it excluded approximately 20.4% of the dataset as noise.

Hierarchical Clustering provided a strong balance between:

- Cluster quality
- Full data coverage
- Interpretability
- Dendrogram structure

The final model identified two major country segments:

### Lower Socioeconomic Indicators

Countries in this segment generally show:

- Higher child mortality
- Lower income
- Lower GDP per capita
- Lower life expectancy
- Higher fertility rates

### Higher Socioeconomic Indicators

Countries in this segment generally show:

- Lower child mortality
- Higher income
- Higher GDP per capita
- Higher life expectancy
- Lower fertility rates

## 🌎 Visualizations

The project includes:

- Feature distributions
- Outlier analysis
- Correlation heatmap
- PCA cumulative explained variance
- K-Means Elbow analysis
- Silhouette analysis
- Hierarchical dendrogram
- PCA cluster visualization
- Interactive global country segmentation map

## 🧠 Key Takeaways

This project demonstrates that clustering models should not be selected using a single evaluation metric.

Cluster quality, data coverage, noise behavior, stability, interpretability, and domain-level profiles should be considered together.

Multiple clustering algorithms consistently identified a two-group socioeconomic structure within the dataset.

## 🛠️ Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Plotly
- Jupyter Notebook

## 📁 Project Structure

```text
country-clustering-analysis/
│
├── Country_Clustering_Analysis.ipynb
├── country_data.csv
├── README.md
└── requirements.txt
