# Customer Segmentation Analysis (K-Means)

End-to-end customer segmentation for an online retail dataset, designed to support targeted marketing, retention strategy, and revenue growth.

## Project Objective
Identify distinct customer groups based on purchasing behavior and translate those groups into actionable business strategy.

## Dataset
- File: `Online Retail.xlsx`
- Grain: Transaction-level order lines
- Entity segmented: `CustomerID`

## Project Files
- `K-Means Clustering.ipynb` - Full analysis pipeline and visualizations
- `Online Retail.xlsx` - Source dataset
- `COMPONENT_4_BHAVESH.pdf` - Presentation/report export

## Methodology
1. Data cleaning
- Removed rows with missing `CustomerID`
- Removed duplicates
- Filtered invalid transactions (`Quantity <= 0` or `UnitPrice <= 0`)
- Created `TotalAmount = Quantity * UnitPrice`

2. Customer-level feature engineering
- Aggregated by `CustomerID`
- Features used for clustering:
  - `Quantity` (total units)
  - `TotalAmount` (total spend)
  - `Frequency` (invoice count)

3. Preprocessing
- Winsorized each feature at 1st/99th percentile to reduce outlier dominance
- Standardized features with `StandardScaler`

4. Cluster selection and modeling
- Computed WCSS for `k = 1..10`
- Used Elbow Method (automated knee detection) to select `optimal_k`
- Computed silhouette scores for validation (`k = 2..10`)
- Trained final K-Means model with `optimal_k`

5. Segment interpretation
- Renamed clusters by average spend rank:
  - `Low`
  - `Medium`
  - `High`
- Assigned labels back to both cleaned and original datasets

## Final Model Results
- Elbow-selected clusters: `k = 3`
- Best silhouette by score: `k = 2`
- Final model silhouette score (`k = 3`): `0.6973`
- Top 20% customers revenue share: `74.7%`

## Segment Summary
| Segment | Customers | % Customers | % Revenue | Avg Spend | Avg Frequency | Avg Quantity |
|---|---:|---:|---:|---:|---:|---:|
| High | 87 | 2.01% | 38.43% | 39,261.12 | 709.64 | 22,540.98 |
| Medium | 574 | 13.23% | 29.05% | 4,498.22 | 279.42 | 2,630.05 |
| Low | 3,677 | 84.76% | 32.51% | 785.84 | 46.39 | 457.25 |

## Business Interpretation
- High segment: small base, disproportionately high revenue contribution; prioritize retention and loyalty.
- Medium segment: strong expansion opportunity; target with cross-sell/upsell campaigns.
- Low segment: large base but low value per customer; automate low-cost re-engagement.

## How to Run
1. Open `K-Means Clustering.ipynb`.
2. Run all cells from top to bottom.
3. Review outputs:
- Elbow + silhouette metrics table
- Scatter/centroid visualization
- Segment statistics and profile tables

## Dependencies
Install with:

```bash
python3 -m pip install --user pandas scikit-learn openpyxl matplotlib seaborn
```

## Notes
- Elbow is used as the primary selection rule to match assignment requirements.
- Silhouette is included as a quality validation metric.
- Cluster IDs are not semantically stable; use `ClusterName` (`Low/Medium/High`) for reporting.
