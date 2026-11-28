# Bank Transaction Customer Segmentation

## Overview

This project uses unsupervised machine learning to segment bank
customers based on their transaction activity and account behavior. The
goal is to identify meaningful customer groups and uncover opportunities
for more targeted engagement, retention, and banking services.

The analysis uses a Kaggle bank transaction dataset containing 50,000
simulated transaction records, including transaction details, customer
demographics, account balances, and device/channel information.

## Project Workflow

1.  **Exploratory Data Analysis:** Examined transaction amounts, account
    balances, transaction types, channels, locations, occupations, and
    temporal patterns.
2.  **Feature Engineering:** Aggregated transaction-level records by
    account to create customer-level features, including:
    -   Spending: total, average, maximum, minimum, and standard
        deviation of transaction amounts.
    -   Activity and diversity: transaction frequency, unique devices,
        merchants, IP addresses, locations, and channels.
    -   Behavior: high-value transaction ratio, night transaction ratio,
        and weekend transaction ratio.
    -   Customer/account profile: average account balance,
        amount-to-balance ratio, and age.
3.  **Preprocessing:** Imputed missing numerical values, standardized
    features, and applied PCA while retaining 95% of the variance.
4.  **Clustering:** Built and compared K-Means, Gaussian Mixture Models
    (GMM), DBSCAN, and Agglomerative (Hierarchical) Clustering.
5.  **Evaluation and Profiling:** Compared models using Silhouette
    Score, Calinski-Harabasz Score, and Davies-Bouldin Score, then
    examined cluster profiles and differentiating features.

## Key Findings

The analysis identified three broad customer profiles:

-   **High-value customers:** Highest total spending, despite moderate
    transaction activity.
-   **Highly engaged customers:** Highest transaction frequency and
    merchant diversity; potential candidates for loyalty and retention
    initiatives.
-   **Low-activity customers:** Relatively high account balances but
    limited spending activity; potential targets for engagement and
    product-adoption campaigns.

The clusters show moderate overlap, so the segments should be treated as
useful behavioral groupings rather than perfectly separated customer
types.

## Model Selection

Although DBSCAN achieved stronger evaluation scores in the model
comparison, its resulting groups were less interpretable for the
business objective. K-Means was therefore selected as the preferred
final approach because it produced more meaningful and actionable
customer segments.

## Tools & Libraries

-   Python, Pandas, NumPy
-   Matplotlib, Seaborn, Plotly
-   Scikit-learn: preprocessing, PCA, K-Means, GMM, DBSCAN,
    Agglomerative Clustering, and clustering metrics
-   Jupyter Notebook

## How to Run

1.  Clone or download this repository.

2.  Place the dataset ZIP file in the notebook's working directory. The
    notebook expects the CSV file
    `bank_transactions_data_2_augmented_clean_2.csv` after extraction.

3.  Install the required packages:

    ``` bash
    pip install pandas numpy matplotlib seaborn plotly scikit-learn jupyter
    ```

4.  Open and run `Banck Transactions Analysis.ipynb` in Jupyter
    Notebook.

## Dataset

Source: Kaggle -- **Bank Transactions Dataset for Fraud Detection**. The
notebook uses the augmented, cleaned transaction dataset with 50,000
records.

------------------------------------------------------------------------

This is an exploratory customer segmentation project. The resulting
segments are intended to support analytical understanding and business
hypothesis generation, not to make automated credit or risk decisions.
