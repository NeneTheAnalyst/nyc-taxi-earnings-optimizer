This project addresses a practical problem in NYC's taxi industry: drivers have
limited tools to estimate trip profitability before accepting a ride. A trip's
value depends on both its fare and how long it takes, but neither is known
in advance.

### Solution
A dual-model machine learning system trained on NYC Yellow Taxi trips
(January-June 2023) that predicts:

- **Fare amount**: Linear Regression, R² = 0.913, MAE = $2.49
- **Trip duration**: Random Forest, R² = 0.852, MAE = 2.72 min
  (baseline Linear Regression: R² = 0.684, MAE = 4.49 min)

Combining the two predictions gives an estimated earnings rate
(predicted fare ÷ predicted duration in hours) that a driver could use
to compare ride requests.

### Scope and limitations
- Models were trained on the first 500,000 rows of the dataset (479,971 after
  cleaning), which likely over-represents early January; the full dataset has
  about 19.5 million records.
- No real-time traffic, weather, or geospatial features are included.
- The earnings-per-hour estimate has not been validated against real driver
  outcomes, so any financial impact is a hypothesis, not a result.
