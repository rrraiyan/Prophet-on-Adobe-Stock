# Prophet on Adobe (ADBE) stock

A Jupyter notebook that forecasts Adobe's daily adjusted close price with Prophet and checks each model against a persistence baseline (tomorrow's price = today's price).

[![CI](https://github.com/rrraiyan/Prophet-on-Adobe-Stock/actions/workflows/ci.yml/badge.svg)](https://github.com/rrraiyan/Prophet-on-Adobe-Stock/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## What it does

- Data: ADBE daily prices from the Kaggle dataset [paultimothymooney/stock-market-data](https://www.kaggle.com/datasets/paultimothymooney/stock-market-data). The notebook downloads only `ADBE.csv` (about 0.9 MB) from a pinned dataset version (74); no Kaggle account is needed.
- Training and validation use 2014 to 2018 (first 80% to start, then 60-day forecast windows). The test set is 2019.
- Model 1: Prophet on log prices with US holidays and an added quarterly seasonality.
- Model 2: Model 1 plus regressors (1- and 7-day lags, 30-day moving average, 30-day volatility, trend strength), forecasting one day ahead with the actual previous-day values.
- Model 3: the same regressors, but fed with the model's own predictions over the 60-day window (fully recursive).
- Persistence baseline for comparison.

## Results

Numbers are the committed outputs of `Prophet_on_Adobe_Stock_Dataset.ipynb`.

Validation, 2014 to 2018, 60-day horizon:

| Model | MAE ($) | RMSE ($) | MAPE | R² |
|---|---|---|---|---|
| Model 1 (no regressors) | 10.95 | 13.52 | 6.30% | 0.935 |
| Model 2 (regressors, one day ahead) | 3.53 | 4.74 | 1.50% | 0.829 |
| Model 3 (regressors, recursive) | 19.63 | 22.65 | 8.57% | -2.514 |
| Persistence | 3.49 | 4.71 | 1.48% | 0.832 |

Model 1 and Model 2 are scored over all validation predictions together; Model 3 and persistence are averages over the validation folds.

Test year 2019, RMSE ($):

| Horizon | Model 1 | Static persistence |
|---|---|---|
| 7 days | 5.64 | 8.12 |
| 30 days | 11.35 | 21.65 |
| 91 days | 8.99 | 38.18 |
| 252 days | 24.08 | 58.90 |

Over the full 2019 test year, Model 2 and a rolling persistence forecast are almost identical (RMSE 4.140 vs 4.143), and Model 2's 95% prediction interval covers only 17.5% of actual prices.

What the numbers say:

- Model 2 looks accurate because it uses yesterday's actual price. It adds almost nothing over persistence, and its intervals are far too narrow.
- When the regressors come from the model's own forecasts (Model 3), R² turns negative: worse than predicting the average.
- Model 1, forecasting from training data alone, has 30% to 76% lower RMSE than a static persistence forecast at every test horizon from 7 to 252 days.

Two full re-runs on Python 3.12 with the pinned versions (Windows and Linux, CPU) reproduced these results closely: persistence numbers were identical, Model 1's validation RMSE was 13.95 and 14.17 (committed 13.52), its 2019 test RMSEs were within 7% of the committed ones (four horizons are shown above), and Model 2's RMSE over 2019 was 4.139 and 4.147 (committed 4.140). Interval coverage moved more: Model 2's 2019 coverage was 8.4% on Windows and 12.7% to 13.5% across Linux runs, against 17.5% committed.

## Quickstart

You need Python 3.12 and Git. The committed outputs come from an earlier setup; `requirements.txt` pins the versions used for the re-run described above.

Windows (PowerShell):

```powershell
git clone https://github.com/rrraiyan/Prophet-on-Adobe-Stock.git
cd Prophet-on-Adobe-Stock
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter notebook Prophet_on_Adobe_Stock_Dataset.ipynb
```

`py` is the Python launcher that comes with the [python.org installer](https://www.python.org/downloads/windows/). If PowerShell says `py` is not recognized, install Python 3.12 from there, or replace `py -3.12` with the full path to your Python 3.12 `python.exe`.

If PowerShell blocks `Activate.ps1`, run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` first.

macOS / Linux:

```bash
git clone https://github.com/rrraiyan/Prophet-on-Adobe-Stock.git
cd Prophet-on-Adobe-Stock
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook Prophet_on_Adobe_Stock_Dataset.ipynb
```

No API keys are needed. To run the whole notebook from the command line instead (any OS, with the environment active):

```bash
jupyter nbconvert --to notebook --execute Prophet_on_Adobe_Stock_Dataset.ipynb --output-dir run_output
```

The main notebook ran end to end in a few minutes on a 16-core Windows PC, about 10 minutes on a 12-thread Windows PC and about 1.5 to 2 minutes on a 4-core Linux machine.

## Files

- `Prophet_on_Adobe_Stock_Dataset.ipynb`: the main notebook, with outputs. Start here.
- `Prophet_on_ADBE_Stock_Data(Executed).ipynb`: an earlier version of the same analysis, kept for reference. It trains on the full 1986 to 2018 history and took about an hour to run end to end.
- `requirements.txt`: pinned dependencies.
- `.github/workflows/ci.yml`: installs the dependencies and runs the main notebook on Linux, Windows and macOS.

The earlier notebook writes `predictions_*.csv` and `metrics_with_reg.pkl` to the repository folder when run; `.gitignore` excludes them.

## Notes

- Prophet's uncertainty intervals come from random sampling and are not seeded, so a re-run gives slightly different coverage and interval widths, and small changes in the other metrics.
- The earlier notebook's Prophet cross-validation starts one worker process per CPU core. If it fails with `BrokenProcessPool`, the workers ran out of memory; setting `OPENBLAS_NUM_THREADS=1` before starting Jupyter fixed it on the 16-core test machine.
- The dataset's Kaggle licence field reads "Other (specified in description)" and the description gives no terms, so the data is downloaded at run time and not stored in this repository.
- This is a modelling exercise on one stock, not investment advice.

## License

MIT. See [LICENSE](LICENSE).

Author: Raiyan Razi Rahman ([@rrraiyan](https://github.com/rrraiyan))
