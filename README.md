# Predicting Microsoft Stock Prices

Coursework 2 for 6BUIS017W CRM & CM with Business Intelligence, University of Westminster.

The notebook predicts Microsoft's (MSFT) next trading day price with linear regression and a random forest, and compares both with a simple baseline.

## Files

| File | Contents |
|---|---|
| `20230796_Ranuli_Alahakoon_CRM_cw2_msft_prediction.ipynb` | All code and results for Task A (A1 to A7) |
| `msft_prices.csv` | Daily price data used by the notebook |
| `outputs/` | Saved charts and the dataset with calculated features |

## Data

- **Source:** Yahoo Finance, downloaded with the `yfinance` library
- **Extraction date:** 29 December 2026
- **Date range:** 29 December 2021 to 28 December 2026 (1,254 trading days)
- **Price field:** `Close`, adjusted for dividends and stock splits
- **Target:** the next trading day's adjusted closing price
- **Features:** MA20, EMA20, MA50 and 14-day RSI

After removing rows without enough history or without a next-day price, 1,204 rows remain.

| Set | Rows | Dates |
|---|---|---|
| Training | 963 | 10 March 2022 to 9 January 2026 |
| Test | 241 | 12 January 2026 to 24 December 2026 |

## How to run

**Google Colab**

1. Open the notebook with the "Open in Colab" button at the top of the file.
2. Upload `msft_prices.csv` using the folder icon on the left.
3. Choose **Runtime > Run all**.

**On your own computer**

1. Download the repository and keep `msft_prices.csv` in the same folder as the notebook.
2. Install the packages:

   ```
   pip install notebook yfinance==0.2.66 pandas==2.2.3 numpy==2.4.6 matplotlib==3.10.0 scikit-learn==1.6.1
   ```

3. Open the notebook in Jupyter and run all cells from top to bottom.

If `msft_prices.csv` is missing, the notebook downloads the data again. Yahoo Finance recalculates adjusted prices over time, so the results may then differ slightly.

## Versions and random seed

| Item | Version |
|---|---|
| Python | 3.13.18 |
| yfinance | 0.2.66 |
| pandas | 2.2.3 |
| numpy | 2.4.6 |
| matplotlib | 3.10.0 |
| scikit-learn | 1.6.1 |

The random seed is 42.

## Results on the test set

| Model | Features | MAE (USD) | RMSE (USD) | R² |
|---|---|---|---|---|
| Baseline (next price = current price) | Current price | 7.009 | 9.830 | 0.967 |
| Linear regression | MA20, MA50 | 20.086 | 26.504 | 0.761 |
| Random forest | MA20, EMA20, MA50, RSI | 13.572 | 20.287 | 0.860 |

Neither model performed better than the baseline.
