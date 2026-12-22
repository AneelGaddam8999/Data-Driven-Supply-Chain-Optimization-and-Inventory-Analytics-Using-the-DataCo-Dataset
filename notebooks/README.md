# Notebooks

Run the notebooks in numerical order to reproduce the end-to-end DataCo supply chain pipeline:

1. **`01_Data_Cleaning_and_Preparation.ipynb`** — *Phase 1: Data Cleaning and Feature Engineering*
   Handles missing values, standardizes data types across the DataCo dataset, and engineers target and financial features (`is_late`, `profit_margin_pct`).
2. **`02_SQL_Analytics.ipynb`** — *Phase 2: SQL KPI Extraction and Delivery Risk Analysis*
   Loads the cleaned dataset into SQLite (`supply_chain_kpis.db`) and runs SQL queries covering delivery risk, market profitability, and city-level bottlenecks.
3. **`03_Predictive_Modeling.ipynb`** — *Phase 3: Delivery Risk Prediction*
   Trains and evaluates a Random Forest classifier to predict late-delivery risk (baseline accuracy: `68.83%`).
