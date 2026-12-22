# Data-Driven Supply Chain Optimization and Inventory Analytics Using the DataCo Dataset

An end-to-end data analytics and machine learning project using the **DataCo Smart Supply Chain dataset (2015–2018)** to analyze delivery performance, identify regional bottlenecks, monitor profit margins, predict late-delivery risk, and present executive KPIs through interactive Power BI dashboards.

---

## Project Overview

Late deliveries and inefficient regional fulfillment directly erode customer satisfaction and operating margins. This project builds a reproducible analytics pipeline covering:

* **Data Preprocessing & Feature Engineering** — Cleaning raw supply chain records and engineering key target and financial metrics (`is_late`, `profit_margin_pct`).
* **SQL KPI Analytics** — Storing cleaned records in SQLite (`supply_chain_kpis.db`) and querying late-delivery risk, market profitability, and city-level bottlenecks.
* **Predictive Modeling (Phase 3)** — Training a **Random Forest** classifier to predict delivery risk, achieving **68.83% baseline accuracy**.
* **Interactive BI Dashboards** — Designing Power BI views to track delivery SLAs, inventory/order performance, and regional revenue/margin exposure.

---

## Tech Stack

* **Languages:** Python (Pandas, NumPy, Scikit-Learn), SQL (SQLite)
* **Visualization:** Power BI Desktop
* **Environment:** Google Colab, Visual Studio Code, Git/GitHub

---

## Repository Structure

```text
├── dashboard/        # Power BI (.pbix) files and dashboard documentation
├── data/
│   └── raw/          # Dataset metadata & download links (DataCoSupplyChainDataset.csv, DescriptionDataCoSupplyChain.csv, tokenized_access_logs.csv)
├── images/           # Dashboard screenshots, EDA plots, and model evaluation visuals
├── notebooks/
│   ├── 01_Data_Cleaning_and_Preparation.ipynb   # Data cleaning & feature engineering
│   ├── 02_SQL_Analytics.ipynb                   # SQLite KPI queries & bottleneck analysis
│   └── ...                                      # Phase 3: Random Forest delivery-risk model
├── reports/          # Project report documentation and presentation slides
├── src/              # Reusable preprocessing, SQLite, and modeling helper scripts
├── .gitignore
├── README.md
└── requirements.txt
