# Market Analysis and Stock Segmentation Using RFM
**6BUIS017W CRM & CM with Business Intelligence – Coursework 1**

Segmentation of S&P 500 shares using weekly return/beta and adapted RFM trading-activity
features, with Ward agglomerative and K-Means clustering and a Monetary-removal sensitivity test.

## Run it
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Yxiru/6BUIS017W-CW1-SP500-RFM-Segmentation/blob/main/CRM_CW.ipynb)

Open the notebook in Colab → **Runtime → Run all**. The setup cell clones this repository
and loads the saved snapshot (`USE_CACHE = True`), so all results reproduce exactly.
Setting `USE_CACHE = False` re-downloads live data, and results will then differ.

## Data
- **Constituents:** Wikipedia "List of S&P 500 companies", retrieved 29 Nov 2026
- **Prices:** Yahoo Finance via yfinance (`auto_adjust=False`), 1 Jan 2021 – 31 Dec 2024; benchmark ^GSPC
- **Snapshot:** `data/sp500_data.pkl.gz`; retrieval times and package versions in `data/metadata.json`
- **Observation date:** 31 Dec 2024

## Repository structure
| Path | Contents |
|---|---|
| `CRM_CW.ipynb` | Full analysis with outputs |
| `data/` | Price snapshot, constituents, acquisition log, metadata |
| `outputs/` | Feature table, cluster assignments, diagnostics (CSV) |
| `figures/` | Report figures (PNG) |
| `requirements.txt` | Package versions used |
