# AI-Powered Sales Analysis & Forecasting

## Overview
Compact capstone project that uses machine learning to analyze sales data and forecast revenue for Olist (Brazilian e‑commerce). Primary goals: improve revenue forecasting, support inventory and marketing decisions, and provide a simple forecasting interface.

## Data
Olist e‑commerce dataset (multiple CSV files) with order records from 2016–2018.

## Technologies
- Python (pandas, numpy)
- TensorFlow / LSTM
- XGBoost
- SARIMAX
- Streamlit (simple UI)

## Key Features
- Time series forecasting (LSTM preferred) for near-term revenue.
- Data preparation and exploratory analysis for sales insight.
- Streamlined interface to view actual vs predicted revenue.

## Forecasting summary
LSTM model selected as best performer. Short-term (3-month) revenue forecasts were generated; model indicates a downward trend in the forecast horizon, which informs next-step strategy planning.

## Recommendations (high level)
1. Run seasonal promotions (e.g., Black Friday) to boost short-term demand.  
2. Maintain product quality and competitive pricing to reduce cancellations.  
3. Introduce loyalty incentives for repeat customers.  
4. Explore product/service expansion and targeted marketing in high-volume regions.

## Challenges & Limitations
- Missing customer/seller registration timestamps limits some analyses.  
- Limited historical horizon — longer datasets would improve sensitivity.  
- No comparative datasets from peers for benchmarking.

## Future work
- Add external features (economic indicators, seasonality signals).  
- Build category-level forecasting models.  
- Experiment with ensembles (Prophet, hybrid models) to improve robustness.







