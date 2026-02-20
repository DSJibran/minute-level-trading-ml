# Minute-Level Trading ML Pipeline

## Overview
Two-stage machine learning architecture for detecting high-confidence trade opportunities from minute-level OHLCV stock data.

## Dataset
- ~8 million rows
- Minute-level OHLCV data (2015–2026)
- 8 large-cap Indian stocks

## Architecture
Stage 1: Trade vs No Trade (Logistic Regression + Random Forest)
Stage 2: Direction Prediction (XGBoost)

## Key Techniques
- Time-based train/validation/test split
- Feature engineering (returns, SMA, volatility z-score)
- Class imbalance handling
- Probability threshold tuning
- Hybrid Spark + XGBoost pipeline

## Results
Stage 1 successfully filters high-confidence trades.
Stage 2 shows limited directional separability (~0.53 AUC), aligning with market efficiency constraints.

## Tech Stack
- PySpark
- Pandas
- NumPy
- Scikit-learn
- XGBoost