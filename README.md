# Data-Driven Supply Chain Optimization and Inventory Analytics Using the DataCo Dataset

An end-to-end data analytics and machine learning project using the **DataCo Smart Supply Chain dataset** (`180,519` order records) to diagnose delivery delays, evaluate global market profitability, predict late-delivery risk, and support operational decision-making through SQL analytics and Power BI dashboards.

---

## Key Results & Business Insights

### 1. Shipping Mode SLA Bottlenecks (SQLite Analysis)
| Shipping Mode | Total Orders | Late Deliveries | Late Rate |
| :--- | :---: | :---: | :---: |
| **First Class** | 27,814 | 26,513 | **95.32%** |
| **Second Class** | 35,216 | 26,987 | **76.63%** |
| **Same Day** | 9,737 | 4,454 | **45.74%** |
| **Standard Class** | 107,752 | 41,023 | **38.07%** |

* **Highest delay volume by city:** **Caguas** (`36,550` delayed out of `66,770` orders), followed by Chicago, Los Angeles, Brooklyn, and New York.
* **Top-performing markets by profit:** **Europe** (`$1,169,442.96` profit on `$10,872,396.80` sales) and **LATAM** (`$1,123,321.61`), while **Africa** recorded the highest average profit margin (`12.48%`).

### 2. Late-Delivery Risk Prediction (Phase 3 — Random Forest)
Trained a **Random Forest classifier** (`n_estimators=200`, `min_samples_leaf=5`, stratified 80/20 split) using pre-shipment order features (`shipping_mode`, `market`, `order_item_quantity`, `product_price`) to avoid post-order target leakage:

* **Accuracy:** `69.40%` (improved from `68.83%` baseline)
* **ROC-AUC:** `0.7261` across `36,104` test orders
* **Late-delivery class (`1`) performance:** Precision `0.83` | Recall `0.56` | F1 `0.67`
* **Confusion Matrix:** `[[13,972, 2,336], [8,713, 11,083]]`
* **Top Predictive Features:** `shipping_mode_Standard Class` (`0.7257`), `shipping_mode_Second Class` (`0.1157`), `shipping_mode_Same Day` (`0.0914`), and `product_price` (`0.0524`)

---

## Tech Stack

* **Languages & Libraries:** Python (`pandas`, `numpy`, `scikit-learn`), SQL (`sqlite3`)
* **Business Intelligence:** Power BI Desktop
* **Tools:** Google Colab, Visual Studio Code, Git/GitHub

---

## Repository Structure

```text
├── dashboard/        # Power BI (.pbix) deliverables and DAX documentation
├── data/
│   └── raw/          # Dataset metadata & download instructions (DescriptionDataCoSupplyChain.csv)
├── images/           # Dashboard screenshots, EDA visuals, and model evaluation plots
├── notebooks/
│   ├── 01_Data_Cleaning_and_Preparation.ipynb   # Cleaning, NaN handling & feature engineering
│   ├── 02_SQL_Analytics.ipynb                   # SQLite database creation & KPI queries
│   ├── 03_Predictive_Modeling.ipynb             # Random Forest delivery-risk model
│   └── README.md
├── reports/          # Project report and presentation slides
├── src/              # Reusable Python helper modules
├── .gitignore
├── README.md
└── requirements.txt
