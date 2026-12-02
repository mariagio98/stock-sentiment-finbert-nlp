# Sentiment Analysis for Stock Market Prediction (FinBERT)

NLP and financial time-series project investigating whether news and social media sentiment extracted with **FinBERT** improves direction and volatility prediction for **S&P 500** and **GameStop (GME)**.

## Repository Structure
- `notebooks/thesis_sentiment_volatility.ipynb` — End-to-end data preparation, FinBERT sentiment extraction, and direction/volatility experiments.
- `results/` — Summary metrics and evaluation outputs.
- `requirements.txt` — Core Python dependencies.

## Data Sources
- Market price data via `yfinance`
- S&P 500 financial news headlines dataset (Kaggle)
- Reddit `r/wallstreetbets` posts dataset (Kaggle)
