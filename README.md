# 📈 Stock Selection using Gaussian & Autoregressive HMMs

This project implements and extends the methodology from **Nguyen & Nguyen (2021)** (*Risks* Journal) for regime-based stock selection.  
The original Gaussian HMM framework in the paper is enhanced using:

✔ Gaussian HMM using the `hmmlearn` library  
✔ Custom Gaussian HMM implemented from scratch  
✔ Autoregressive HMM (AR-HMM) modeling temporal dependencies in returns implemented from scratch

---

## Project Overview

The notebook performs:

- Download of stock + macroeconomic data
- Regime identification using three different HMM models
- Stock selection based on predicted regimes
- Backtest and evaluation of portfolio performance

| Step | Model | Purpose |
|------|-------|---------|
| 1️ | Gaussian HMM (`hmmlearn`) | Baseline benchmark |
| 2️ | Custom Gaussian HMM | Full EM workflow control |
| 3️ | AR-HMM | Stronger predictive structure using autoregression |

---

## Tech Stack

- Python (Jupyter Notebook)
- Libraries:
  - `numpy`, `pandas`, `scipy`, `matplotlib`, `seaborn`
  - `tqdm`
  - `yfinance` (historical stock prices)
  - `fredapi` (macro-economic factors)
  - `hmmlearn`, `statsmodels`

Full list: `requirements.txt`

---

## 🚀 How to Run

### Install Required Libraries

```bash
!pip install yfinance pandas numpy scipy hmmlearn fredapi tqdm matplotlib
```
### Create a Free FRED API Account

Macroeconomic factor data is fetched from Federal Reserve Economic Data (FRED).

Create an account at: https://fred.stlouisfed.org/

Then:

1. Go to My Account

2. Click API Keys

3. Generate and copy your personal API key

### Running each Portfolio cell

When running each of the Portfolio selection cells, the user will be prompted to paste this API key to download the economic data for regime classification.

You must paste your key each time you run the portfolio cells (API key is not stored inside the notebook for security).
