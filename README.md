# Customer Segmentation with RFM and Clustering

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sabburi6/Customer-Segmentation-RFM/blob/main/customer_segmentation.ipynb)

Segmenting 4,320 customers of a UK online gift retailer into actionable groups using
RFM features and three clustering methods (K-Means, Gaussian Mixture Model, DBSCAN).

**Key finding:** the best customers, named **Champions** (bought recently, shop often,
spend the most), are 16% of customers but generate **64% of revenue**.
Champions and **Loyal Regulars** (the next-best regular buyers) together are 43% of
customers and generate 88% of revenue.

## Problem
The retailer treats all customers the same. The goal is to group customers by how they buy,
so marketing can reward the best customers, grow promising ones and win back lapsed ones.

## Data
[UCI Online Retail dataset](https://archive.ics.uci.edu/dataset/352/online+retail)
(also on [Kaggle](https://www.kaggle.com/datasets/carrie1/ecommerce-data)):
541,909 transactions, Dec 2010 – Dec 2011. Each row is one product on one invoice.

The data file is not included in this repo. Download `data.csv` from Kaggle and place it
in the project folder.

## Approach

**1. Data cleaning** (541,909 → 399,656 rows)
- Dropped rows with no CustomerID (~25%), since they can't be linked to a customer
- Kept cancellations so returns are **netted out** of spending (e.g. one customer bought and
  returned 74,215 items the same day; without netting, they'd look like a top spender)
- Removed £0-price rows, non-product codes (postage, bank charges, manual adjustments,
  discounts) and 5,220 exact duplicates

**2. RFM features** (one row per customer)
- **Recency:** days since last purchase
- **Frequency:** number of distinct invoices
- **Monetary:** net spending after returns
- Removed 42 customers with net spending below £0.01 → **4,320 customers**

**3. Preprocessing:** log transform (Frequency and Monetary were heavily skewed) and
standard scaling

**4. Clustering**
- **K-Means:** k chosen with elbow and silhouette analysis → k = 4
- **GMM:** components and covariance type chosen with BIC → 4 components, full covariance
- **DBSCAN:** eps chosen from a k-distance plot → eps = 0.4, min_samples = 6

## Results

| Model | Silhouette ↑ | Davies–Bouldin ↓ | Calinski–Harabasz ↑ |
|---|---|---|---|
| **K-Means (k=4)** | **0.339** | **1.012** | **3,331** |
| GMM (4, full) | 0.176 | 1.697 | 2,176 |
| DBSCAN (excl. noise) | 0.171 | 1.694 | 2,070 |

K-Means scored best on all three metrics, and its Champions and Lost segments were also found
by GMM and DBSCAN. **K-Means was selected as the final model.**

### Segments

| Segment | % customers | % revenue | Typical customer | Recommended action |
|---|---|---|---|---|
| Champions | 15.9% | 64.1% | bought ~1 week ago, ~10 orders, ~£3,600 | Reward and retain: loyalty perks, early access |
| Loyal Regulars | 27.4% | 24.0% | ~2 months ago, ~4 orders, ~£1,300 | Keep engaged, nudge toward Champion |
| Promising / New | 19.2% | 5.3% | ~2–3 weeks ago, ~2 orders, ~£450 | Encourage the next purchase |
| Lost / Inactive | 37.5% | 6.7% | ~6 months ago, 1 order, ~£290 | Low-cost win-back, or low priority |

**Other insights**
- GMM and DBSCAN both found an **At Risk** group (~2 months since last purchase, declining
  activity), a useful early-warning list for re-engagement.
- DBSCAN set aside 122 unusual customers as noise; about half (63) are Champions,
  including some of the biggest spenders, so this list is worth a closer look for
  key-account attention.

## Dashboard (Power BI)

A three-page Power BI report built from the segmented customers
(`dashboard/customer_segmentation_dashboard.pbix`):

- **Summary:** KPIs, customer vs revenue share by segment, segment profiles and recommended actions
- **Explore:** every customer plotted by recency and spend, segment mix by country, and at-risk customers
- **Customer list:** drill-through list of the customers in any segment, with an at-risk filter

![Summary page](dashboard/Summary.png)

![Explore page](dashboard/Explore.png)

![Customer list page](dashboard/Customer_list.png)


**Additional findings from the dashboard**
- 267 Champions and Loyal Regulars haven't purchased in 90+ days; they spent £488K last year
  (6% of revenue), making them the most valuable win-back target.
- Germany and France have a higher share of Champions (~23%) than the UK (16%), but with only
  181 customers this is a signal to test, not a firm conclusion.


## Limitations and next steps
- Anonymous purchases (~25% of rows) were excluded
- One year of data; seasonality may affect Recency
- Fully cancelled orders still count toward Recency/Frequency (no order status field in
  the data); a robustness check showed 98% of customers keep the same segment without them
- Possible extensions: return-rate feature, a deeper country analysis with more data 

## How to run
```bash
pip install -r requirements.txt
# download data.csv from Kaggle into this folder
jupyter notebook customer_segmentation.ipynb
```
To open the dashboard, open `dashboard/customer_segmentation_dashboard.pbix` in Power BI Desktop (free, Windows).

## Tools
Python · pandas · NumPy · scikit-learn · Matplotlib · Power BI · DAX
