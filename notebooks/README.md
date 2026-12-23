# Notebooks Guide

This directory contains the end-to-end analytics pipeline for the **DataCo Smart Supply Chain Dataset** (`180,519` order records). Run the notebooks sequentially, either locally or via the **Open in Colab** badge at the top of each file.

---

## Execution Order

| Step | Notebook | Input | Output | Purpose |
| :---: | :--- | :--- | :--- | :--- |
| **1** | [`01_Data_Cleaning_and_Preparation.ipynb`](./01_Data_Cleaning_and_Preparation.ipynb) | Raw CSVs (`DataCoSupplyChainDataset.csv`, metadata, access logs) | `Cleaned_DataCo.csv` (`180,519 × 51`) | Standardize columns, handle missing values, parse dates with validation checks, engineer `is_late` and `profit_margin_pct` (`NaN` for zero-sales rows) |
| **2** | [`02_SQL_Analytics.ipynb`](./02_SQL_Analytics.ipynb) | `Cleaned_DataCo.csv` | `supply_chain_kpis.db` (`orders` table) | Load cleaned data into SQLite and query shipping-mode delay risk, market profitability, and city-level delay volume |
| **3** | [`03_Predictive_Modeling.ipynb`](./03_Predictive_Modeling.ipynb) | `Cleaned_DataCo.csv` | Console evaluation metrics | Train and evaluate a leak-free Random Forest classifier for late-delivery prediction |

---

## Key Outputs by Notebook

### 1. Data Cleaning & Preparation (`01`)
* Drops unused/empty columns (`product_description`, `product_image`) and fills missing zipcodes (`0`) and `customer_lname` (`"Unknown"`).
* Engineers binary target `is_late` (`1` = Late delivery) and `profit_margin_pct` (setting `np.nan` when `sales_per_customer == 0` to prevent distorted averages).
* Supports both local (`data/processed/Cleaned_DataCo.csv`) and Google Drive (`/content/drive/MyDrive/SupplyChainProject/Cleaned_DataCo.csv`) export paths.

### 2. SQL Analytics (`02`)
* **Shipping SLA Risk:** First Class (`95.32%`), Second Class (`76.63%`), Same Day (`45.74%`), Standard Class (`38.07%`).
* **Market Profitability:** Europe leads total profit (`$1,169,442.96`), followed by LATAM (`$1,123,321.61`); Africa posts the highest average margin (`12.48%`).
* **Top Delay-Volume City:** Caguas (`36,550` delayed out of `66,770` orders).

### 3. Predictive Modeling (`03`)
* **Model:** `RandomForestClassifier(n_estimators=200, min_samples_leaf=5, random_state=42)` with stratified 80/20 split (`36,104` test orders).
* **Metrics:** **69.40% accuracy** | **0.7261 ROC-AUC** | Confusion Matrix: `[[13,972, 2,336], [8,713, 11,083]]`.
* **Class `1` (Late Delivery):** Precision `0.83` | Recall `0.56` | F1 `0.67`.
* **Top Features:** `shipping_mode_Standard Class` (`0.7257`), `shipping_mode_Second Class` (`0.1157`), `shipping_mode_Same Day` (`0.0914`), `product_price` (`0.0524`).
* Includes automatic local vs. Google Drive path fallback so it runs in both VS Code/Jupyter and Google Colab.

---

## Requirements

Install project dependencies before running locally:

```bash
pip install -r ../requirements.txt
