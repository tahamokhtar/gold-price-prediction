# Gold price prediction

A teaching-style notebook that walks through a small regression project on daily
gold prices, plus a Power BI dashboard file that came with the project.

Full write-up of every step, the numbers it produced and the open questions:
[DETAILS.md](DETAILS.md).

| Path | What it is |
|---|---|
| [`gold_price_prediction.ipynb`](gold_price_prediction.ipynb) | 45 cells: setup, cleaning, EDA, features, models, evaluation, a generated Streamlit app, and an extras section |
| [`powerbi-sales-dashboard.pbix`](powerbi-sales-dashboard.pbix) | Power BI report: one page, six visuals on a sales table (Product, Units Sold, Gross Sales, Discounts, Profit). It holds no gold price data |

## What the notebook does

1. Loads `daily_gold_rate.csv` from the working directory and stops with a
   clear error if it is missing.
2. Picks the date column and the `USD` price column, cleans them (dates to
   datetime, `$` and commas stripped, values to numeric, bad rows dropped), keeps
   only data from 2015 onwards and renames the columns to `Date` and `Price`.
3. Plots the price over time and prints summary statistics.
4. Builds features: year, month, day, day of week, yesterday's price (`Lag1`) and
   a 7-day rolling mean shifted by one day so it never includes today.
5. Splits 80/20 in date order, not at random, so the test set is strictly later
   data.
6. Trains Ridge and Lasso regression (`alpha=1.0`) and reports MAE, RMSE and R²
   for both.
7. Plots actual against predicted for both models, saves the predictions to CSV
   and both models to `.joblib` files.
8. Writes a Streamlit app to `gold_price_streamlit_app.py` with `%%writefile`,
   which is then run separately with `streamlit run`.
9. An extras section adds seasonal decomposition and an ADF stationarity test
   with statsmodels, plus a Ridge/Lasso comparison on daily returns.

## The data it needs

`daily_gold_rate.csv` is **not** in this repo, and the notebook raises a
`FileNotFoundError` without it. The columns it expects are `Date` and one or more
currency price columns; the saved run used `Date, USD, EUR, GBP, INR, AED, CNY`.
Any CSV with that shape works: put it next to the notebook and run.

## Figure

![Actual vs Predicted](figures/actual-vs-predicted.jpg)

`figures/actual-vs-predicted.jpg` plots actual gold price against the model's
prediction from 2016 to 2023. Two things to know about it: it is titled "Linear
Regression" and its legend says "Predicted - Linear", while the notebook's
current code trains Ridge and Lasso (both linear models, so the label is loose
rather than wrong), and the plots the notebook itself produces are labelled
Ridge and Lasso. The figure therefore came from an earlier version of the model
code, not from the cells as they stand.

## Results from the saved run

From the outputs already stored in the notebook (not re-run here):

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Ridge | 11.54 | 15.88 | 0.9748 |
| Lasso | 11.47 | 15.87 | 0.9748 |

2,287 daily rows from 2015-01-01 to 2023-10-06, split 1,828 train and 458 test.
The price over that window ran from 1,049.40 to 2,067.15 with a mean of 1,502.91.

Those errors are small mostly because `Lag1` is in the feature set: tomorrow's
price is close to today's, so a high R² here measures persistence, not skill at
forecasting a move.

## Which model is it?

The notebook disagrees with itself, and the file is left as it was:

- the markdown for the modelling section says "We train Linear Regression ...
  and Random Forest"
- the code cell below it trains **Ridge and Lasso**, and carries a comment
  saying it was "CHANGED: Switched to Ridge and Lasso Regression"
- the saving section still talks about saving "the Random Forest model"

So the code that runs is Ridge and Lasso. Nothing in the notebook trains a
Random Forest, and nothing records why the switch was made.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook gold_price_prediction.ipynb     # or open in Colab
```

`scikit-learn` needs to be 1.4 or newer for `root_mean_squared_error`. The
notebook uses Jupyter magics (`%matplotlib inline`, `%%writefile`), so it has to
run in Jupyter or Colab, not as a plain script.

To run the generated app afterwards:

```bash
streamlit run gold_price_streamlit_app.py
```

## The Power BI file

`powerbi-sales-dashboard.pbix` is a single-page sales dashboard: a funnel of
profit by product, a pie of sales, two KPI cards (profit and units sold,
discounts and gross sales), a gauge, and a line chart of sale price and units
sold over time. Its table is `Table2` with `Product`, `Units Sold`,
`Gross Sales`, `Discounts`, `Profit`, `Sale Price` and `Date`, and it contains
no gold price data at all, so it is a separate dashboard that arrived with this
project rather than a chart of the notebook's results.
