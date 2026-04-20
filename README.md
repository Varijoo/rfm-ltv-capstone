# RFM Segmentation + Customer Lifetime Value — Capstone Project

Capstone project applying RFM (Recency, Frequency, Monetary) analysis combined with Customer Lifetime Value (LTV) modelling to a large supply chain e-commerce dataset. The project segments customers and ranks them by long-term value to drive targeted marketing and retention spend.

## Problem Statement
Not all customers are equal. This project answers: *which customers are worth the most over their lifetime, and how do we find them?* Using RFM scoring and LTV modelling on 180,000+ orders, we surface high-value customer segments and flag at-risk churners.

## Dataset
- **Source:** DataCo Supply Chain Dataset
- **Size:** 180,519 orders, 53 columns
- **Domain:** Global e-commerce / supply chain

## Approach
1. Data cleaning — drop PII columns, handle nulls, type casting
2. RFM feature engineering — compute Recency, Frequency, Monetary per customer
3. RFM scoring — quintile-based scoring (1–5) for each dimension
4. Customer segmentation — Champions, Loyal, At Risk, Lost, New
5. LTV modelling — projected revenue contribution per segment
6. Visualisation — segment distribution, correlation heatmap, scatter plots

## Key Findings
- High correlation (0.99) between total sales and sales per customer — redundancy identified and resolved
- Champions segment (~12% of customers) drive a disproportionate share of revenue
- At-Risk customers identified for win-back campaigns

## Tech Stack
`Python` · `pandas` · `numpy` · `matplotlib` · `seaborn`

## Files
| File | Description |
|------|-------------|
| `RFM with LTV - Cspstone.ipynb` | Full capstone notebook |
| `DataCoSupplyChainDataset.csv` | Source dataset (180K orders) |

## How to Run
```bash
pip install pandas numpy matplotlib seaborn
jupyter notebook "RFM with LTV - Cspstone.ipynb"
```

> **Dataset Note:** `DataCoSupplyChainDataset.csv` (92MB) exceeds GitHub's file size limit and is excluded from this repo.
> Download it from Kaggle: [DataCo Smart Supply Chain](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis)
> Place the CSV in the root of this folder before running the notebook.
