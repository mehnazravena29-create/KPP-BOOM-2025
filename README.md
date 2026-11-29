# Mall Customer Segmentation with K-Means

Customer segmentation on the Mall Customers dataset using K-Means clustering in Python. The project compares a random baseline, K-Means on three numeric features, and K-Means on all features, and evaluates them with the silhouette score.

## Objective

Group mall customers into segments based on age, annual income, and spending behavior, so the segments can support marketing decisions.

## Dataset

- **Mall Customer Segmentation Data** (public dataset on Kaggle): [add link]
- 200 customers, 5 attributes: `CustomerID`, `Gender`, `Age`, `Annual Income (k$)`, `Spending Score (1-100)`
- No missing values or duplicate rows were found
- The CSV file is not included in this repository. Download it from the link above and place it next to the notebook.

## What I did

1. **Data preparation:** checked shape, missing values, and duplicates; dropped `CustomerID`
2. **Exploratory analysis:** histograms with KDE for each numeric feature, a correlation heatmap, and a pairplot colored by gender
3. **Preprocessing:** standardized features with `StandardScaler`; encoded `Gender` with `LabelEncoder` for the all-features scenario
4. **Modeling:** three scenarios with k = 3
   - Random baseline (3 features)
   - K-Means on `Age`, `Annual Income (k$)`, `Spending Score (1-100)`
   - K-Means on the three numeric features plus encoded `Gender`
5. **Evaluation and visualization:** silhouette score, inertia, and scatter plots of the clusters

## Results

| Scenario | Silhouette score | Inertia |
|---|---|---|
| Random baseline (3 features) | -0.024 | n/a |
| K-Means, 3 features | **0.358** | 295.46 |
| K-Means, all features | 0.258 | 494.80 |

K-Means on the three numeric features gave the best separation. Adding the encoded gender feature lowered the silhouette score.

## How to run

1. Open the notebook in Google Colab
2. Run the first cell and upload `Mall_Customers.csv` when prompted
3. Run the remaining cells from top to bottom

## Tools

Python, pandas, NumPy, scikit-learn, matplotlib, seaborn

## Limitations and next steps

- The number of clusters was fixed at k = 3. Next step: compare k = 2 to 10 using the elbow method and silhouette score.
- Profile each cluster (mean age, income, and spending score) and give each segment a business interpretation.

## Author

Mehnaz Ravena, Mathematics undergraduate at Institut Teknologi Sepuluh Nopember (ITS)
[LinkedIn](https://www.linkedin.com/in/mehnaz-ravena-108058325)
