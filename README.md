# AnalystLab Africa — Week 2: E-commerce Business Performance Analysis
**Track 2 — Data Science**

## Project Overview
Analysis of Maven Fuzzy Factory e-commerce data (472,871 sessions, 32,313 orders) covering revenue, customer behaviour, marketing channels, and refunds.

## Folder Structure
- `data/`: Raw CSV files and data dictionary
- `notebooks/`: `01_inspection.ipynb` (cleaning) and `02_eda_analysis.ipynb` (EDA + statistics)
- `outputs/`: 8 visualisations, data quality summary, cleaned CSVs

## Key Assumptions
- Prices are USD (no currency conversion needed)
- Missing UTM fields labeled "direct" traffic
- `website_pageviews.csv` is truncated at 1,048,575 rows (Excel cap) — documented as limitation
- Product category dimension unavailable (only 4 products; used `product_name`)

## How to Reproduce
1. Activate virtual environment
2. Run `01_inspection.ipynb` top to bottom
3. Run `02_eda_analysis.ipynb` top to bottom