# Anomaly Detection: 17 Techniques in Python

A hands-on guide to anomaly (outlier) detection, comparing **17 methods** from five families: statistical tests, density-based, distance-based, machine learning and time-series approaches. Every method is implemented in a single notebook on simulated data, with a plot of the anomalies it flags.

**Notebook:** [`anomaly-detection-techniques 1.ipynb`](anomaly-detection-techniques%201.ipynb)

## Methods covered

| # | Method | Family | Idea |
|---|---|---|---|
| 1 | Z-score | Statistical | Flag points far from the mean in standard deviations |
| 2 | Modified Z-score | Statistical | Median and MAD instead of mean and SD; robust to outliers |
| 3 | Interquartile range (IQR) | Statistical | Flag points outside Q1 − 1.5·IQR and Q3 + 1.5·IQR |
| 4 | Percentiles | Statistical | Flag points below / above chosen percentiles |
| 5 | Grubbs' test | Statistical | Formal test for a single outlier in univariate data |
| 6 | Local Outlier Factor (LOF) | Density-based | Compare each point's local density with its neighbours' |
| 7 | Isolation Forest | Machine learning | Anomalies are isolated with fewer random splits |
| 8 | DBSCAN | Density-based | Points not assigned to any cluster are noise |
| 9 | k-Nearest Neighbours | Distance-based | Large distance to the k nearest neighbours |
| 10 | Mahalanobis distance | Distance-based | Distance that accounts for covariance between features |
| 11 | One-Class SVM | Machine learning | Learn the boundary of normal data |
| 12 | Autoencoder | Deep learning | High reconstruction error signals an anomaly |
| 13 | Moving averages | Time series | Deviation from a rolling mean |
| 14 | Seasonal decomposition | Time series | Large residual after removing trend and seasonality |
| 15 | Exponential smoothing | Time series | Deviation from the smoothed forecast |
| 16 | Histogram-Based Outlier Score (HBOS) | Statistical / density | Low-frequency histogram bins score as outliers |
| 17 | PCA | Dimensionality reduction | High reconstruction error in the principal-component space |

## Selected results

**Isolation Forest:** anomalies (red) are the points isolated after few random splits.

![Isolation Forest](figures/isolation_forest.png)

**One-Class SVM:** the learned boundary of normal data; points outside it are flagged.

![One-Class SVM](figures/one_class_svm.png)

**Seasonal decomposition:** anomalies appear as large residuals once trend and seasonality are removed.

![Seasonal decomposition](figures/seasonal_decomposition.png)

## Choosing a method

| Situation | Good starting points |
|---|---|
| One variable, roughly normal | Z-score, Grubbs' test |
| Skewed data or existing outliers | Modified Z-score, IQR |
| Several correlated features | Mahalanobis distance, PCA |
| Clusters of different density | LOF, DBSCAN |
| High-dimensional data | Isolation Forest, One-Class SVM, autoencoder |
| Time series with trend or seasonality | Seasonal decomposition, moving averages, exponential smoothing |

## Tools

Python · NumPy · pandas · scikit-learn · SciPy · statsmodels · Keras · PyOD · Matplotlib

## Run it

```bash
pip install numpy pandas scikit-learn scipy statsmodels tensorflow pyod matplotlib
jupyter notebook "anomaly-detection-techniques 1.ipynb"
```

---
Reza Zamani · [Website](https://rezazamani2329.github.io/) · [GitHub](https://github.com/rezazamani2329)
