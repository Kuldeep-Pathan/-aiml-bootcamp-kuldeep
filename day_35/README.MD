# Customer Segmentation and Anomaly Detection

## 1. Project Overview

This project analyzes customer purchasing behavior using RFM (Recency, Frequency, Monetary) data.

The main goal is to identify meaningful customer segments and detect unusual customer behavior.

## 2. Research Question

Can customer RFM data be used to identify meaningful customer groups and unusual customers?

## 3. Dataset

The dataset contains 1,500 customers and the following columns:

- `customer_id`: Unique customer identifier.
- `recency_days`: Days since the customer's last purchase.
- `frequency`: Number of purchases.
- `monetary`: Total customer spending.

No missing values or duplicate customer IDs were found during initial inspection.

## 4. Methods Used

### K-Means Clustering
Used to group customers with similar purchasing behavior.

### Isolation Forest
Used to identify customers with unusual RFM patterns.

### PCA
Used to visualize customer patterns in two dimensions.

## 5. Data Preparation

- Checked missing values and duplicate records.
- Checked invalid feature values.
- Scaled numerical features.
- Fitted preprocessing steps on training data to avoid data leakage.

## 6. Validation

The analysis checks:

- Stability across five random seeds.
- Comparison with randomized data.
- Sensitivity to the number of clusters.
- Sensitivity to the scaling method.
- Consistency of customer patterns across groups.

## 7. Headline Findings

- Number of customer clusters: **[Add actual result]**
- Number of unusual customers: **[Add actual result]**
- Best silhouette score: **[Add actual result]**
- Stability result: **[Add actual result]**
- Null-case comparison: **[Add actual result]**

## 8. Limitations

- No ground-truth customer labels are available.
- Clustering does not prove that groups represent true business categories.
- Isolation Forest may miss unusual customers who do not differ sufficiently from the overall data.
- Results may change as customer behavior changes.

## 9. How to Run the Project

### Requirements

- Python 3.11
- Jupyter Notebook
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

### Installation

Open the VS Code terminal and run:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### Run the Notebook

1. Open `customer_segmentation.ipynb`.
2. Select your Python environment.
3. Run all cells from beginning to end.

Make sure the dataset path in the notebook is correct.

## 10. Recommendation

Use the identified customer segments as a starting point for small-scale targeted marketing experiments. Validate customer responses before using the segmentation for large-scale business decisions.