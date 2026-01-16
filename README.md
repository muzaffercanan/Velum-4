# CS440/540 Machine Learning in Finance - HW4

This project contains a single Jupyter notebook solution for Homework 4. It covers:
- Problem 1: BERT embeddings + a small MLP to predict DJIA direction from daily news.
- Problem 2: Univariate time-series forecasting for multiple cryptocurrencies using Autoformer and Informer.
- Problem 3: Multivariate time-series forecasting for the same crypto set using Autoformer and Informer.

## Repository layout
- `canan_muzaffer_cs440_hw4.ipynb`: Main notebook with code, results, and discussion.
- `Combined_News_DJIA.csv`: Daily news headlines dataset.
- `DJIA_table.csv`: DJIA historical data used for labels.
- `cryptoprices/`: Yahoo Finance close prices for BTC, ETH, LTC, SOL, AVAX, BNB.
- `lob/`: Additional limit order book CSV files (not used in the notebook).

## Requirements
Python 3.9+ recommended. Main packages used in the notebook:
- `numpy`, `pandas`, `scikit-learn`
- `torch`
- `transformers`

Example install:
```bash
pip install numpy pandas scikit-learn torch transformers
```

## How to run
1. Start Jupyter in this directory.
2. Open `canan_muzaffer_cs440_hw4.ipynb`.
3. Run cells top-to-bottom. GPU is optional but speeds up the transformer models.

Notes:
- The notebook expects data files to be present in the same structure as this repository.
- Random seeds are set in the notebook for reproducibility.
