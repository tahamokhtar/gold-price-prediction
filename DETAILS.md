# DETAILS: gold price prediction

## What it is

A beginner-oriented notebook that runs a regression project end to end on daily
gold prices: import, clean, explore, engineer features, train two models,
evaluate, plot, save artefacts, and generate a Streamlit app. Every code cell is
followed by a short "Explanation" cell written for someone learning the steps.

It came with a Power BI file, `powerbi-sales-dashboard.pbix`, which is a sales
dashboard rather than a gold one; see the last section.

## Repo layout

| Path | What it holds |
|---|---|
| `gold_price_prediction.ipynb` | 45 cells, outputs included |
| `powerbi-sales-dashboard.pbix` | Power BI report, one page, six visuals |
| `requirements.txt` | pandas, numpy, matplotlib, scikit-learn, joblib, statsmodels, streamlit |

The notebook also writes three files when it runs: `gold_price_predictions.csv`,
`ridge_gold_model.joblib`, `lasso_gold_model.joblib`, and
`gold_price_streamlit_app.py`. All four are git-ignored, because they are
outputs, not sources.

## How it works inside

**Setup and import.** pandas, numpy, matplotlib, `Ridge` and `Lasso` from
scikit-learn, `mean_absolute_error`, `root_mean_squared_error` and `r2_score`,
`train_test_split`, `os` and `datetime`.

**Load.** `csv_path = 'daily_gold_rate.csv'`, with an `os.path.exists` guard that
raises `FileNotFoundError` with a readable message. The saved run loaded 10,114
rows and 7 columns: `Date` plus `USD`, `EUR`, `GBP`, `INR`, `AED`, `CNY`.

**Column selection.** It looks for a column whose name contains "date", then sets
`price_col = 'USD'` explicitly, falling back to any column containing "USD" and
only then to name-based guessing among currencies.

**Cleaning.** The date column goes through `pd.to_datetime(..., errors='coerce')`,
the frame is filtered to `>= 2015-01-01`, the price column is cast to string,
stripped of `$` and commas, converted with `pd.to_numeric(..., errors='coerce')`,
and rows with a bad date or price are dropped. The price column is then renamed
to `Price` and the date column to `Date`, and the frame is sorted by date. The
saved run reported 0 bad dates and 0 non-numeric prices, 2,287 rows left, running
2015-01-01 to 2023-10-06.

**EDA.** A line plot of price over time and `describe()` on the price column:
mean 1,502.91, standard deviation 292.81, minimum 1,049.40, median 1,349.65,
maximum 2,067.15.

**Features.** `Year`, `Month`, `Day`, `DayOfWeek`, `Lag1` (yesterday's price) and
`Rolling7` (7-day mean, `min_periods=1`, shifted by one day). Rows created by the
shifts are dropped, then the index is reset.

**Split.** 80/20 by position in the date-sorted frame: 1,828 rows to train, 458
to test. This is the right choice for a time series, since a random split would
put future days in the training set.

**Models.** `Ridge(alpha=1.0)` and `Lasso(alpha=1.0)`, fitted on the same six
features, then evaluated with a small `evaluate()` helper that returns MAE, RMSE
and R².

**Plots and artefacts.** Actual against predicted for Ridge and for Lasso,
filtered to 2015 onwards, then a results table of `Date`, `Price`,
`Pred_Ridge`, `Pred_Lasso` written to CSV, and both models dumped with `joblib`.

**Streamlit app.** A `%%writefile` cell writes a separate
`gold_price_streamlit_app.py` that loads the CSV and the two `.joblib` models and
offers four views in a sidebar: About, Historical Data, Make Predictions, Model
Performance. It is not part of the notebook's own run; you start it with
`streamlit run` after running the notebook.

**Extras.** A function that runs an augmented Dickey-Fuller test and seasonal
decomposition at 30, 90 and 365-day periods, adds `Month`, `Quarter`,
`DayOfYear` and `IsYearEnd` features, and prints the strongest positive and
negative seasonal days. A second function refits Ridge and Lasso on daily
returns and prints the coefficients, which is the more honest test of whether
seasonality carries any signal.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook gold_price_prediction.ipynb
```

Put `daily_gold_rate.csv` in the working directory first. Cells 41 to 43 need
statsmodels; cell 41 tries to `pip install` it if the import fails.

## Data and hardware

- `daily_gold_rate.csv`, not in the repo: `Date` plus currency price columns.
  Any dataset with that shape works; the saved run used the seven columns above
  from 1985 to 2023 and then cut to 2015 onwards
- no GPU, no network at run time, no credentials
- runs in a couple of minutes on a laptop

## Results from the saved run

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Ridge | 11.5384 | 15.8802 | 0.9748 |
| Lasso | 11.4677 | 15.8721 | 0.9748 |

Seasonal analysis: the ADF statistic is -0.9548 with a p-value of 0.7694, so the
series is non-stationary. Decomposition gives a seasonal amplitude of about
±$3.93 at a 30-day period, ±$11.67 at 90 days and ±$78.65 at 365 days, against a
residual standard deviation of $21.95, $35.04 and $56.59 respectively. The
strongest positive seasonal day is day 104 (multiplier 1.0524) and the strongest
negative is day 4 (0.9483). On daily returns, Ridge gives small coefficients to
month, quarter, day-of-year and year-end, and Lasso zeroes month and quarter
out.

## The figure in `figures/`

`actual-vs-predicted.jpg` shows the gold price series from 2016 to 2023 with the
model's prediction laid over it. Its title is "Actual vs Predicted (Linear
Regression)" and the legend entry is "Predicted - Linear". The notebook's current
cells train Ridge and Lasso and label their plots that way, so this image comes
from an earlier run with a different model label. The data range it shows
(roughly 1,050 to 2,100) matches the notebook's price series.

## What is specific to this project and what is standard

Specific:

- the explicit `USD` selection with a documented fallback chain
- the 2015 cut-off, and renaming the chosen currency column to `Price` so the
  rest of the notebook is currency-agnostic
- the lag and rolling-mean features, with the shift applied so neither sees the
  current day
- the date-ordered split rather than `train_test_split` with shuffling
- the generated Streamlit app and the extras section on seasonality

Standard:

- the import, clean, EDA, feature, fit, evaluate, plot sequence
- `describe()`, `plot()`, MAE/RMSE/R², `joblib.dump`
- Ridge and Lasso at the default-ish `alpha=1.0` with no scaling and no
  hyperparameter search

## Known limitations

- **the model choice is inconsistent in the file.** The markdown says Linear
  Regression and Random Forest, the code trains Ridge and Lasso with a comment
  saying it was "CHANGED: Switched to Ridge and Lasso", and the saving section
  still refers to a Random Forest. Only Ridge and Lasso are trained
- **R² of 0.97 measures persistence, not skill.** With yesterday's price in the
  features, a high score mostly says that gold does not move much day to day. A
  naive "tomorrow = today" baseline would score close to this and is not
  reported
- **the quick seasonal cell's saved output does not match the rest of the
  notebook.** It reports monthly averages around $787 to $817, while the price
  series in the same notebook runs from $1,049 to $2,067. That cell was run
  against different data or a different column, so its numbers should not be
  reused
- no scaling before Ridge and Lasso, no cross-validation, no hyperparameter
  search, and the same `alpha=1.0` for both
- the train/test split is a single cut, so the reported metrics come from one
  period (2022 onwards) and no walk-forward evaluation is done
- the features are calendar fields plus one lag; no macro drivers, no returns, no
  volatility
- `root_mean_squared_error` requires scikit-learn 1.4 or newer
- the notebook needs Jupyter magics and will not run as a plain Python script
- the notebook's own outputs are kept in the file, so a reader can see the
  results without running it, but nothing re-checks them

## The Power BI file

`powerbi-sales-dashboard.pbix` is not a gold dashboard. It has one page and six
visuals over a table called `Table2`: a funnel of profit by product, a pie of
sales, two KPI cards (profit and units sold; discounts and gross sales), a gauge,
and a line chart of sale price and units sold by date. None of its fields relate
to gold prices, so it does not chart the notebook's output. It is included
because it came with the project; if it belongs somewhere else, it can be moved
without touching the notebook.
