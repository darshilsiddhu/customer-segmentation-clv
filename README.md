# Customer Segmentation & CLV Prediction
### End-to-End Data Science Project | Python | Sklearn | K-Means | Regression

---

## 📌 Project Overview
Built a complete customer analytics pipeline on 1M+ real e-commerce 
transactions to segment customers and predict future revenue using 
RFM Analysis, K-Means Clustering, and Machine Learning.

---

## 🎯 Business Problem
An e-commerce retailer was spending equal marketing budget across all 
customers. This project identifies which customers are most valuable, 
which are at risk, and predicts how much each will spend in the next 
period — enabling data-driven, tiered marketing strategy.

---

## 📁 Dataset
- **Source:** UCI Online Retail II Dataset
- **Size:** 1,067,371 rows → 805,549 after cleaning
- **Period:** December 2009 – December 2011
- **Customers:** 5,878 unique customers

---

## 🔧 Tech Stack
- **Language:** Python 3
- **Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
- **Environment:** Jupyter Notebook

---

## 📂 Project Structure
customer-segmentation-clv/
│
├── data/
│   └── online_retail_II.xlsx
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_rfm_analysis.ipynb
│   ├── 03_kmeans_clustering.ipynb
│   └── 04_clv_prediction.ipynb
├── outputs/
│   ├── rfm_segments.csv
│   ├── rfm_clustered.csv
│   ├── final_clv_output.csv
│   ├── segment_distribution.png
│   ├── elbow_silhouette.png
│   ├── cluster_3d.png
│   ├── feature_importance.png
│   └── actual_vs_predicted.png
├── README.md
└── requirements.txt

---

## 🚀 Project Workflow

### Step 1 — Data Cleaning
- Removed nulls, cancelled orders, negative quantities
- Engineered TotalPrice = Quantity × UnitPrice
- Reduced dataset from 1,067,371 → 805,549 clean rows

### Step 2 — RFM Analysis
- Scored 5,878 customers on Recency, Frequency, Monetary (1–5 scale)
- Assigned rule-based segments: Champions, Loyal, Promising, At Risk, Lost

### Step 3 — K-Means Clustering
- Normalised RFM features using StandardScaler
- Determined optimal K=4 via Elbow Method + Silhouette Score
- Discovered 4 natural customer groups from data

### Step 4 — CLV Prediction
- Engineered 7 features from past transaction history
- Trained Linear Regression and Random Forest models
- Random Forest achieved R² = 0.65 on holdout test set
- Predicted forward CLV per customer mapped back to segments

---

## 📈 Key Results

| Segment | Customers | Avg Predicted CLV | Total Predicted CLV |
|---|---|---|---|
| VIP Whales | 4 | £1,78,637 | £7,14,547 |
| Champions | 33 | £48,497 | £16,00,410 |
| Loyal Customers | 2,443 | £2,048 | £50,03,494 |
| Lost | 230 | £789 | £1,81,453 |

### 💡 Key Insight
Just 37 customers (0.6% of base) — VIP Whales + Champions — 
account for 26.2% of total historical revenue. Loyal Customers 
(2,443 customers) form the core revenue engine at 65.1%.

---

## 🏢 Business Recommendations
- **VIP Whales & Champions** → Dedicated account managers, 
  exclusive loyalty rewards, early access to new products
- **Loyal Customers** → Retention campaigns, upsell opportunities, 
  referral programmes
- **Lost Customers** → Win-back email campaign with discount offers, 
  survey to understand churn reason

---

## ⚙️ How to Run
1. Clone this repository
2. Install dependencies: pip install -r requirements.txt
3. Place online_retail_II.xlsx in the data/ folder
4. Run notebooks in order: 01 → 02 → 03 → 04

---

## 📦 Requirements
pandas
numpy
scikit-learn
matplotlib
seaborn
openpyxl
jupyter
