# Research Protocol: Indian Large-Cap Volatility and Risk Predictor

**Revision:** 14 December 2026  
**Status:** Model development and locked-test stock-level evaluation completed; portfolio-risk analysis pending.

## 1. Research Question

Can statistical and machine-learning models improve forecasts of short-term volatility for Indian large-cap equities compared with established volatility forecasting baselines?

The project forecasts 5-trading-day and 21-trading-day forward volatility. It evaluates forecast accuracy and the usefulness of forecasts for portfolio risk measurement.

This is an independent research and engineering project, not an investment advice or automated trading system.

## 2. Universe and Data

### 2.1 Equity Universe

- **Equity universe:** NIFTY 50 constituents, fixed using one documented start-date constituent list.

- **Stock data:** Daily OHLCV prices from Yahoo Finance using `.NS` tickers.

- **Market and macro data:** NIFTY index, India VIX, USD/INR, Brent crude and US Treasury yields.

- **Data limitation:** Yahoo Finance is an unofficial data source. The fixed constituent universe introduces survivorship bias; this limitation will be disclosed.

### 2.2 Data Management

- Preserve downloaded raw data unchanged.

- Record all cleaning decisions and corrections.

- Maintain reproducible processing from raw data to cleaned datasets.

- Align global market variables to information actually available at the Indian market close.

- Apply appropriate lags to prevent look-ahead bias.

- Maintain source-date metadata for lagged macroeconomic observations.

- Do not use future observations to fill historical missing values.

### 2.3 Data Quality and Corporate Actions

Data processing must address:

- Missing trading days and duplicate dates.

- Zero, negative or invalid prices.

- Missing or zero trading volume.

- Suspicious price movements and potential corporate actions.

- Splits, dividends, demergers and ticker changes.

- Stale prices and unusual observations.

All corrections and exclusions must be documented. Raw source data must remain unchanged.

**Documented TMPV handling:** The 14 October 2025 demerger-related price discontinuity is not corrected by the adjusted-close series. The affected daily return is marked unavailable, and forward target windows containing that return are also unavailable. No unsupported adjustment factor is applied.

Other unresolved anomalies are retained in the corporate-action review documentation and must be treated transparently.

## 3. Forecast Targets

### 3.1 Daily Returns

Use daily close-to-close log returns:

\[

r_t = \ln(P_t/P_{t-1})

\]

where \(P_t\) is the adjusted closing price.

### 3.2 Forward Volatility

Define forward realized-volatility proxies for horizon \(h\):

\[

RV_{t,h} =

\sqrt{\frac{252}{h}\sum_{j=1}^{h}r_{t+j}^{2}}

\]

where:

\[

h \in \{5,21\}

\]

The target windows use returns from \(t+1\) through \(t+h\), excluding the prediction-date return.

These are annualized close-to-close volatility proxies, not true intraday realized volatility.

### 3.3 Target Dataset

For each stock, retain:

- `Daily_Return`

- `RV_5D`

- `RV_21D`

Target datasets are stored separately from model features.

Observations without sufficient future returns are unavailable:

- The final 5 observations have unavailable 5-day targets.

- The final 21 observations have unavailable 21-day targets.

The documented TMPV corporate-action exclusion also makes affected forward target windows unavailable.

Target values are stored as decimal volatility, not percentages.

## 4. Features and Leakage Prevention

### 4.1 Stock-Level Features

The stock-level feature dataset contains 12 features.

**Lagged daily returns:**

- `Return_Lag_1`

- `Return_Lag_2`

- `Return_Lag_5`

- `Return_Lag_10`

- `Return_Lag_21`

**Historical volatility:**

- `Hist_Vol_5D`

- `Hist_Vol_21D`

- `Hist_Vol_63D`

Historical volatility is calculated using rolling standard deviation of previous daily returns, annualized by \(\sqrt{252}\). The rolling calculations exclude the current day's return.

**Volume-based features:**

- `Volume_Change_1D`

- `Volume_MA_Ratio_5D`

- `Volume_MA_Ratio_21D`

Volume moving-average benchmarks use previous trading sessions. Current-session volume is available at the forecast origin, which is the Indian market close.

**Price-range feature:**

- `Daily_Range`

Calculated as:

\[

Daily\_Range_t =

\frac{High_t-Low_t}{Close_{t-1}}

\]

Current-session high and low are available at the forecast origin.

### 4.2 Market and Macroeconomic Features

The shared market/macro feature dataset contains seven features:

| Feature | Source | Calculation or purpose |
|---|---|---|
| `NIFTY_Return` | NIFTY 50 | Daily log return |
| `NIFTY_Hist_Vol_21D` | NIFTY 50 | 21-session annualized historical volatility |
| `INDIA_VIX_Level` | India VIX | Current implied-volatility level |
| `INDIA_VIX_Change` | India VIX | Daily percentage change |
| `USD_INR_Return` | USD/INR | Daily log return |
| `BRENT_CRUDE_Return` | Brent crude | Daily log return |
| `US_10Y_YIELD_Change` | US 10Y yield | Daily absolute change in yield |

The market/macro features are stored separately and joined to individual stock features by date.

Macroeconomic source-date metadata is retained for auditing and is not used as a model predictor.

Global market variables are already aligned according to the Stage 1 information-availability policy. They must not be shifted a second time.

### 4.3 Forecast Origin and Information Availability

The forecast origin is the close of the Indian trading session on date \(t\).

Features may use information available by that close:

- Historical stock returns and volatility.

- Current-session volume and price range.

- Current-session NIFTY return and India VIX.

- Lag-aligned global market and macroeconomic observations.

The target begins on the next trading session.

### 4.4 Leakage Prevention

- No future prices, returns or macroeconomic observations may enter features.

- Target windows must begin after the prediction date.

- Rolling features must use only information available at the forecast origin.

- Target columns must never be included among model predictors.

- Feature and target dates must be aligned.

- All dates must remain chronological.

- Learned preprocessing transformations must be fitted using training data only.

- Missing values must not be filled using future observations or statistics calculated from validation or locked-test data.

Structural feature and target alignment checks must pass before model training.

## 5. Models

### 5.1 Statistical Baselines

The following established volatility forecasting approaches will be implemented:

1. **Naive / Last-observation baseline:** Uses the most recently available volatility estimate as the forecast.

2. **EWMA:** Exponentially weighted moving-average volatility forecast.

3. **HAR:** Heterogeneous Autoregressive model using daily, weekly and monthly volatility components.

4. **GARCH(1,1):** Generalized Autoregressive Conditional Heteroskedasticity model with one ARCH and one GARCH term.

Each baseline must be evaluated for both forecast horizons.

The exact implementation, estimation windows, parameter choices and forecast conversion methods must be documented.

### 5.2 Machine-Learning Models

- Ridge Regression.

- LightGBM.

Machine-learning models will use the engineered stock-level and market/macro features.

Tune models using training folds only. Compare ML models with the statistical baselines on the validation period.

Freeze the selected model and all associated decisions before evaluating the locked test period.

No machine-learning model should be introduced before baseline results have been established.

## 6. Validation Strategy

### 6.1 Chronological Data Coverage

The final usable target coverage across the 50 stocks is:

| Target | First valid date | Last valid date | Observations per stock |
|---|---|---|---:|
| 5-day volatility | 2010-01-04 | 2026-10-30 | 4,154 |
| 21-day volatility | 2010-01-04 | 2026-10-07 | 4,138 |

For comparable evaluation across horizons, the common final date is fixed at **2026-10-07**.

The common reference date index contains 4,117 observations.

### 6.2 Chronological Train, Validation and Locked-Test Splits

The following boundaries are fixed before model training.

| Period | 5-Day Forecast | 21-Day Forecast |
|---|---|---|
| Training | 2010-01-04 to 2021-09-28 | 2010-01-04 to 2021-09-03 |
| Train-validation gap | 2021-09-29 to 2021-10-05 | 2021-09-06 to 2021-10-05 |
| Validation | 2021-10-06 to 2024-03-28 | 2021-10-06 to 2024-03-04 |
| Validation-test gap | 2024-04-01 to 2024-04-05 | 2024-03-05 to 2024-04-05 |
| Locked test | 2024-04-08 to 2026-10-07 | 2024-04-08 to 2026-10-07 |

The gaps contain exactly the relevant forecast horizon in trading observations.

The locked-test period is identical for both forecast horizons.

### 6.3 Walk-Forward Validation

Use five expanding-window walk-forward folds for each forecast horizon.

Each fold:

- Trains on all eligible historical observations available before its validation period.

- Uses an expanding training window.

- Excludes observations immediately before validation whose forward target windows would overlap the validation period.

- Maintains a gap equal to the forecast horizon.

- Predicts the next chronological validation block.

The five validation blocks are consecutive, non-overlapping and cover the entire validation period.

#### 5-Day Walk-Forward Folds

| Fold | Train Start | Train End | Gap Start | Gap End | Validation Start | Validation End | Train Obs. | Gap Obs. | Validation Obs. |
|---:|---|---|---|---|---|---|---:|---:|---:|
| 1 | 2010-01-04 | 2021-09-28 | 2021-09-29 | 2021-10-05 | 2021-10-06 | 2022-04-04 | 2,876 | 5 | 123 |
| 2 | 2010-01-04 | 2022-03-28 | 2022-03-29 | 2022-04-04 | 2022-04-05 | 2022-09-30 | 2,999 | 5 | 123 |
| 3 | 2010-01-04 | 2022-09-23 | 2022-09-26 | 2022-09-30 | 2022-10-03 | 2023-03-29 | 3,122 | 5 | 123 |
| 4 | 2010-01-04 | 2023-03-22 | 2023-03-23 | 2023-03-29 | 2023-03-31 | 2023-09-27 | 3,245 | 5 | 122 |
| 5 | 2010-01-04 | 2023-09-20 | 2023-09-21 | 2023-09-27 | 2023-09-28 | 2024-03-28 | 3,367 | 5 | 122 |

Total validation observations: 613.

#### 21-Day Walk-Forward Folds

| Fold | Train Start | Train End | Gap Start | Gap End | Validation Start | Validation End | Train Obs. | Gap Obs. | Validation Obs. |
|---:|---|---|---|---|---|---|---:|---:|---:|
| 1 | 2010-01-04 | 2021-09-03 | 2021-09-06 | 2021-10-05 | 2021-10-06 | 2022-03-30 | 2,860 | 21 | 120 |
| 2 | 2010-01-04 | 2022-02-25 | 2022-02-28 | 2022-03-30 | 2022-03-31 | 2022-09-22 | 2,980 | 21 | 120 |
| 3 | 2010-01-04 | 2022-08-23 | 2022-08-24 | 2022-09-22 | 2022-09-23 | 2023-03-15 | 3,100 | 21 | 119 |
| 4 | 2010-01-04 | 2023-02-13 | 2023-02-14 | 2023-03-15 | 2023-03-16 | 2023-09-07 | 3,219 | 21 | 119 |
| 5 | 2010-01-04 | 2023-08-08 | 2023-08-09 | 2023-09-07 | 2023-09-08 | 2024-03-04 | 3,338 | 21 | 119 |

Total validation observations: 597.

### 6.4 Validation Rules

- Preserve chronological ordering throughout model development.

- Do not use random train-test splitting.

- Maintain horizon-specific gaps to prevent overlapping target windows across partition boundaries.

- Use validation results for baseline comparison and model selection.

- Fit preprocessing transformations using training data only.

- Do not use locked-test results for feature selection, parameter tuning or model selection.

### 6.5 Locked-Test Policy

The locked-test period is reserved for final out-of-sample evaluation. It must not be used for feature selection, parameter tuning, model selection, recalibration, or changes to the forecasting methodology.

After all development decisions are frozen:

1. Fit each prespecified final candidate using all eligible development observations available before the locked-test period.
2. Exclude the horizon-specific embargo immediately before the locked-test start.
3. Generate and save locked-test forecasts once.
4. Run the prespecified final evaluation package: stock-level forecast metrics and the downstream portfolio-risk analyses defined in Section 8.
5. Report all prespecified results, including unsuccessful results and coverage limitations.

The portfolio-risk evaluation in Section 8 is a planned downstream endpoint, not permission to use locked-test outcomes to select or modify models. The locked-test predictions must be treated as immutable inputs. No model, threshold, covariance lookback, portfolio rule, distributional assumption, or stress scenario may be changed because of locked-test performance. If a material implementation error is discovered, document it as a protocol deviation before correcting and rerunning anything; do not silently replace results.

The model-level locked-test leaderboard has already been calculated and saved. The remaining portfolio-risk analysis must use the frozen predictions and prespecified rules below. Its results are for final reporting, not further model development.

## 7. Evaluation

### 7.1 Primary Metrics

Evaluate both forecast horizons using:

- RMSE on log-volatility.

- QLIKE loss.

For log-volatility RMSE, compare:

\[

\ln(\widehat{RV}_{t,h})

\quad \text{against} \quad

\ln(RV_{t,h})

\]

For positive actual volatility `y` and positive forecast volatility `f`, use the same QLIKE implementation for every model and horizon:

\[
QLIKE(y,f)=\frac{y}{f}-\ln\left(\frac{y}{f}\right)-1
\]

Report the mean observation-level loss. Calculate both metrics on the same matched observations for all models in a comparison.

### 7.2 Model Comparison

Report:

- Five-fold expanding walk-forward validation performance.
- Locked-test performance on the common matched observation set for each horizon.
- Statistical-baseline and machine-learning leaderboards.
- Separate results for 5-day and 21-day forecasts.
- Calm-versus-stressed validation performance, using the fold-specific VIX thresholds estimated from training data only.
- Observation counts, ticker coverage, date coverage, and any model-specific exclusions.

All model comparisons must use identical target observations within each comparison. If a model cannot produce a forecast for an observation, exclude that observation from every model in that comparison and report the resulting matched sample size. Do not compare scores calculated on different samples as if they were directly comparable.

Do not claim machine-learning superiority unless the measured results support the claim. The locked-test leaderboard is descriptive final evidence only; it must not be used to revise the selected model or the methodology.

### 7.3 Statistical Comparison

Conduct one Diebold-Mariano (DM) comparison per forecast horizon, comparing the machine-learning candidate selected using validation results only against the strongest statistical baseline selected using validation results only. Based on the recorded validation Log-RMSE results, the prespecified pairs are LightGBM versus HAR for 5D and Ensemble V1 versus HAR for 21D. Do not use locked-test rankings to choose either model.

- Use squared log forecast error as the observation-level loss: `ell_t = (log(y_t) - log(f_t))^2`.
- Define the loss differential as `d_t = ell_ML,t - ell_baseline,t`; a negative mean differential favors the ML candidate.
- Use a heteroskedasticity-and-autocorrelation-consistent long-run variance estimator. Because the forward targets overlap for `h` sessions, use a prespecified Newey-West truncation lag of at least `h - 1` trading observations.
- State the sample, horizon, lag choice, test statistic, p-value, and direction of the estimated loss difference.
- Treat the test as a comparison of predictive loss, not proof of economic or investment value.
### 7.4 Recorded Locked-Test Results

The final stock-level forecasts cover 8 April 2024 to 7 October 2026 and include all 50 tickers. Model comparisons use matched observations across HAR, Ridge, LightGBM, and the equal-weight Ensemble V1:

- 5-day horizon: 30,882 matched ticker-date observations.
- 21-day horizon: 30,866 matched ticker-date observations.

| Horizon | Model | Observations | Log-RMSE | QLIKE | Log Bias |
|---|---|---:|---:|---:|---:|
| 5D | LightGBM | 30,882 | **0.484568** | 0.123685 | 0.008061 |
| 5D | Ensemble V1 | 30,882 | 0.486458 | **0.120641** | 0.039764 |
| 5D | Ridge | 30,882 | 0.488438 | 0.123507 | 0.024537 |
| 5D | HAR | 30,882 | 0.502655 | 0.124182 | 0.077908 |
| 21D | Ensemble V1 | 30,866 | **0.319665** | **0.052117** | 0.057090 |
| 21D | LightGBM | 30,866 | 0.321817 | 0.054256 | 0.033021 |
| 21D | Ridge | 30,866 | 0.325308 | 0.054914 | 0.041311 |
| 21D | HAR | 30,866 | 0.335879 | 0.055268 | 0.088311 |

Log Bias is the mean of `log(forecast) - log(actual)`. Positive values indicate average overprediction on the log scale. It is a supplementary diagnostic, not a primary selection metric.

The 5D results have a metric-dependent leader: LightGBM has the lowest Log-RMSE, while Ensemble V1 has the lowest QLIKE. Ensemble V1 has the lowest values for both primary metrics at 21D. These rankings are reported as final test outcomes only and do not authorize model selection or post-test tuning.

HAR and Ensemble V1 have 63 fewer available observations per horizon than Ridge and LightGBM because the HAR component is unavailable for those ticker-date rows. The reported leaderboard uses the common matched sample for all four models. Predictions are positive and finite on the matched sample.

The test QLIKE values are substantially lower than the validation QLIKE values. Since QLIKE levels depend on the evaluation sample and the distribution of actual and forecast volatility, absolute values across validation and test periods should not be interpreted as a direct improvement or deterioration. Model comparisons within each period are the relevant comparisons.

## 8. Portfolio Risk Analysis

### 8.1 Purpose and Scope

This stage tests whether the stock-level volatility forecasts provide useful information for measuring the risk of a diversified Indian large-cap equity portfolio. It is a downstream risk application of the forecasts already produced; it is not a trading strategy, an allocation optimizer, or investment advice.

The analysis must be reproducible and use a fixed portfolio rule. It must distinguish:

- Stock-level volatility forecasts from portfolio-level volatility.
- Parametric VaR/ES estimates from historical-simulation estimates.
- Forecast evaluation from model selection.
- Market-risk estimates from realized portfolio losses.

The primary portfolio-risk evaluation uses the frozen locked-test forecasts and the same locked-test date range. Validation-period analysis may be used for implementation checks and scenario description, but locked-test outcomes must not be used to change the methodology.

### 8.2 Portfolio Definition and Return Construction

Construct a long-only, equal-weight portfolio of the 50 constituents in the frozen project universe.

- Target weight at each Indian market close: `w_i = 1/N`, where `N = 50`.
- Rebalance to equal weights at each daily close. This defines a daily rebalanced reference portfolio and avoids discretionary or performance-driven weight changes.
- Do not optimize weights, exclude poorly performing stocks, or change the constituent list based on observed returns.
- Require valid returns for all 50 constituents for a portfolio observation. Do not silently renormalize weights when a constituent return is missing. Record excluded dates and the reason.
- Because JIOFIN has a later listing history, the complete 50-stock portfolio can only begin once all constituents have sufficient valid history. Do not backfill JIOFIN or substitute another stock. Report the actual first eligible portfolio date.

Let `r_i,t` be the adjusted-close daily log return for stock `i`. Convert each stock return to a simple return before aggregating the equal-weight portfolio:

\[
R_{p,t}=\sum_{i=1}^{50}w_i\left(e^{r_{i,t}}-1\right)
\]

The portfolio log return is:

\[
r_{p,t}=\ln(1+R_{p,t})
\]

For a forecast made after the close on date `t`, the realized forward portfolio log return over horizon `h` is:

\[
r_{p,t,t+h}=\sum_{j=1}^{h}r_{p,t+j}
\]

Define the corresponding loss, expressed as a return fraction, as:

\[
L_{t,h}=-r_{p,t,t+h}
\]

A positive value of `L` represents a portfolio loss. The portfolio is rebalanced daily under the stated equal-weight rule. Use the same return convention and portfolio rule for all forecast models and benchmarks.

### 8.3 Forecasting Portfolio Volatility from Stock Forecasts

The stock-level forecasts are annualized forward volatility proxies. They are not portfolio volatility forecasts by themselves. Portfolio risk requires a cross-stock dependence estimate.

At each forecast origin `t`:

1. Obtain the positive annualized stock-volatility forecasts for all 50 constituents from the model being evaluated. Evaluate HAR, Ridge, LightGBM, and Ensemble V1 as separate forecast sources; do not select among them using locked-test performance.
2. Estimate cross-stock dependence using the previous 252 valid common trading-session return observations, ending at and including date `t`. All 50 stocks must be present in the estimation window.
3. Estimate two correlation structures:
   - **Sample covariance:** calculate the ordinary sample covariance matrix from the trailing daily stock returns, then convert it to a correlation matrix.
   - **Ledoit-Wolf shrinkage:** fit the Ledoit-Wolf covariance estimator to the same trailing return matrix, then convert the estimated covariance matrix to a correlation matrix.
4. Convert the forecast annualized stock volatilities into a diagonal matrix `D_t` and combine them with the estimated correlation matrix `R_t`:

\[
\Sigma_{ann,t}=D_tR_tD_t
\]

5. Scale the annualized covariance to the forecast horizon:

\[
\Sigma_{h,t}=\frac{h}{252}\Sigma_{ann,t}
\]

6. With equal-weight vector `w`, calculate forecast portfolio volatility over horizon `h`:

\[
\sigma_{p,h,t}=\sqrt{w^T\Sigma_{h,t}w}
\]

The sample-correlation and Ledoit-Wolf-correlation versions must be retained as separate methods. Do not use future returns to estimate the correlation matrix. The 252-session window, annualization convention, and daily rebalancing rule must remain fixed throughout the locked-test evaluation.

This covariance construction combines forecast marginal volatilities with historical dependence. It assumes the estimated correlation structure is a reasonable approximation over the forecast horizon and that horizon variance can be scaled by `h/252`. These are modeling assumptions, not guaranteed properties. Disclose them and discuss the effect of changing correlations during market stress.

If any stock forecast is missing or non-positive, or if the required 252-session complete covariance window is unavailable, do not create a portfolio forecast for that date. Record the reason and use common dates when comparing methods.

### 8.4 Parametric Value at Risk and Expected Shortfall

Calculate one-sided loss VaR and ES at confidence levels of 95% and 99%. The primary parametric specification assumes a zero-mean normal distribution for the forward portfolio loss. This is a transparent benchmark assumption; it does not imply that equity returns are normally distributed.

For confidence level `alpha`, let `z_alpha` be the standard normal quantile and `phi` the standard normal density. For portfolio value `V_t` and forecast horizon volatility `sigma_p,h,t`:

\[
VaR_{\alpha,t,h}=V_tz_\alpha\sigma_{p,h,t}
\]

\[
ES_{\alpha,t,h}=V_t\sigma_{p,h,t}\frac{\phi(z_\alpha)}{1-\alpha}
\]

For percentage-return reporting, set `V_t = 1`. For currency reporting, use a clearly stated fixed notional (for example, INR 1,000,000) and keep it constant across methods. Do not mix percentage and currency units in the same comparison.

The zero-mean assumption is used to isolate volatility-driven risk. Do not insert an estimated mean return unless it is prespecified and estimated using information available at `t`; if a mean-adjusted sensitivity is later added, label it separately and do not replace the primary specification.

Expected Shortfall is the expected loss conditional on exceeding the VaR threshold under the assumed distribution. Report VaR and ES together; a VaR estimate alone does not describe the average severity of tail losses.

### 8.5 Risk Benchmarks

Compare the forecast-based parametric risk estimates with the following benchmarks:

**A. GARCH-based parametric benchmark**

- Generate GARCH(1,1) stock-level forecasts for the corresponding locked-test forecast origins by applying the exact GARCH estimation, refitting, and forecast-conversion procedure already used for validation. Do not introduce new parameter tuning or change the estimation procedure after seeing locked-test results.
- If the original GARCH procedure cannot be reproduced for the locked-test origins, report the GARCH portfolio benchmark as unavailable rather than constructing an ad hoc substitute.
- Aggregate the GARCH marginal forecasts using the same trailing 252-session sample or Ledoit-Wolf correlation methodology used for the ML and HAR forecasts.
- Apply the same confidence levels, horizon scaling, portfolio weights, and notional.
- This isolates differences in marginal volatility forecasts while holding the portfolio construction and dependence-estimation procedure constant.

**B. Historical-simulation benchmark**

- Use the realized daily rebalanced equal-weight portfolio returns defined in Section 8.2.
- At each forecast origin, use only the preceding 252 valid portfolio daily returns.
- Construct historical `h`-session losses from windows ending no later than the forecast origin. Do not include any return after `t`.
- Estimate historical-simulation VaR as the empirical `alpha` quantile of those past `h`-session losses.
- Estimate historical-simulation ES as the mean of historical losses at or above the estimated VaR threshold.
- Use the same 95% and 99% confidence levels and the same horizon definitions.

Historical simulation is a non-parametric benchmark and does not use the ML volatility forecast. Its rolling estimation window and the number of usable overlapping historical horizon observations must be reported. Because historical horizon losses overlap, the observations used to estimate the empirical tail are dependent; this limitation must be disclosed.

### 8.6 VaR and ES Evaluation

Evaluate the risk forecasts separately for 5D and 21D horizons, at 95% and 99% confidence levels. Use only dates for which all compared methods have valid forecasts and realized forward portfolio losses.

For each method, report:

- Number of forecasts and realized losses.
- VaR exception count and exception rate, where an exception occurs when `L_t,h > VaR_alpha,t,h`.
- Nominal exception rate (`1 - alpha`) alongside the observed exception rate.
- Kupiec unconditional-coverage test statistic and p-value.
- Mean forecast VaR and mean forecast ES.
- Mean realized loss conditional on a VaR exception, where enough exceptions exist to make the statistic interpretable.
- Maximum realized loss and the largest VaR exceedance.
- Results by horizon and covariance method.

The Kupiec test evaluates whether the unconditional exception frequency is consistent with the nominal rate. It does not test whether exceptions are independent or correctly distributed through time. Because 5D and 21D forward loss windows overlap, exception indicators will be serially dependent. Therefore:

- Report the Kupiec result as a descriptive unconditional-coverage diagnostic, not as a complete validation of VaR.
- Also report an inference check using non-overlapping horizon observations, with the starting offset fixed before inspecting results.
- Do not interpret a non-rejection as proof that the risk model is correct, particularly when the number of 99% exceptions is small.
- Report the actual number of exceptions; do not rely on p-values alone.

For ES, compare forecast ES with the realized average loss in the corresponding VaR tail and report the number of tail observations. Treat this as a finite-sample diagnostic; a small number of breaches makes the estimate noisy. Do not claim ES calibration from a handful of observations.

### 8.7 Individual Stock Risk Contributions

Calculate Euler component contributions for the parametric portfolio VaR and ES using the same forecast covariance matrix. For a long-only weight vector `w`, forecast covariance matrix `Sigma_h,t`, and portfolio volatility `sigma_p,h,t`, the volatility contribution of stock `i` is:

\[
RC^{(\sigma)}_{i,t}=\frac{w_i(\Sigma_{h,t}w)_i}{\sigma_{p,h,t}}
\]

The corresponding VaR contribution under the zero-mean normal specification is:

\[
RC^{(VaR)}_{i,t}=V_tz_\alpha RC^{(\sigma)}_{i,t}
\]

The ES contribution is:

\[
RC^{(ES)}_{i,t}=V_t\frac{\phi(z_\alpha)}{1-\alpha}RC^{(\sigma)}_{i,t}
\]

Verify numerically that the sum of stock contributions equals the total portfolio VaR or ES, subject only to floating-point tolerance. Contributions can be negative when a position provides a diversification benefit; do not force them to be positive or renormalize them. Report average contributions and the largest contributors over the evaluation period, separately by horizon, confidence level, and covariance estimator.

These Euler contributions apply to the parametric covariance-based VaR/ES methods. Do not apply the same formula to historical-simulation VaR/ES without a separately defined and justified historical-simulation allocation method.

### 8.8 Historical Stress Analysis

Replay two or three documented Indian equity-market stress episodes. Scenario selection must be based on independently documented market events and/or a prespecified India VIX rule, not on which periods make a particular model look best.

The complete 50-stock portfolio can only be analyzed from the first date on which all 50 constituents have sufficient valid return history. For covariance-based risk forecasts, a further 252-session complete-history warm-up is required. Stress scenarios used to compare portfolio-risk forecasts must fall within the resulting eligible coverage period unless a separate, explicitly labeled variable-universe analysis is designed. Do not present a changing-constituent portfolio as the same fixed 50-stock portfolio.

For each selected episode, define before examining model risk outcomes:

- Event name and independent source or objective selection rule.
- Start and end dates for the stress window.
- Pre-stress and post-stress comparison windows of equal, stated length.
- Whether the episode is included in validation or locked-test dates.
- The forecast origins and realized forward horizons included in the analysis.

Evaluate:

- Portfolio volatility, VaR, and ES before, during, and after the episode.
- The timing and magnitude of forecast increases relative to realized losses.
- Whether risk estimates under-react, over-react, or lag the market.
- Changes in the largest stock-level risk contributions.
- Differences between sample-correlation and Ledoit-Wolf-correlation estimates.
- Differences between forecast-based risk estimates, GARCH, and historical simulation.

Do not use stress-period results to alter the frozen model or risk methodology. If a stress window overlaps the end of the dataset, exclude forward outcomes that extend beyond the available data and report the resulting coverage limitation.

### 8.9 Portfolio-Risk Limitations

The portfolio-risk estimates are conditional on the fixed equal-weight rule, daily rebalancing, historical correlation estimation, annualization, horizon scaling, and distributional assumptions. They do not account for transaction costs, market impact, liquidity constraints, taxes, financing, short-selling, or dynamic portfolio optimization. The fixed constituent list also introduces survivorship bias, and the later JIOFIN listing limits the common 50-stock historical portfolio period.

The analysis is a research exercise and must not be represented as a production risk system or investment recommendation.
## 9. Reproducibility and Reporting

- Raw data must remain unchanged.

- Data cleaning must be reproducible through one command.

- Automated data and model tests must pass.

- Feature and target generation must be reproducible.

- Record random seeds and model configurations where applicable.

- Preserve experiment results and model artifacts.

- Provide a simple command or API returning a forecast for a ticker.

- Document methodology, results, unsuccessful approaches and limitations.

- Report actual measured results; do not claim ML superiority if baselines perform better.

## 10. Research Safeguards

The following rules are mandatory:

1. Preserve the original protocol and record every subsequent amendment with its date, reason, and impact.
2. Keep the constituent universe, target definitions, feature definitions, and chronological splits fixed unless a documented protocol deviation is approved.
3. Preserve raw data and document all cleaning decisions.
4. Do not introduce future information into features, preprocessing, covariance estimation, or risk forecasts.
5. Fit learned preprocessing and model parameters using eligible training data only.
6. Use validation results, not locked-test results, for model selection and tuning.
7. Keep the locked-test stock-level predictions immutable. Do not use their results to tune models, choose features, recalibrate forecasts, or change portfolio-risk assumptions.
8. Complete the prespecified portfolio-risk evaluation using the frozen predictions and fixed rules in Section 8. Report all coverage limitations and unsuccessful results.
9. Do not change portfolio weights, covariance lookback, distributional assumptions, confidence levels, or stress scenarios in response to locked-test outcomes.
10. Report actual measured results and limitations transparently; do not claim machine-learning superiority unless the evidence supports it.

**Research principle:** The objective is to determine whether the models provide measurable forecasting and risk-management value, not to demonstrate that machine learning must outperform statistical baselines.
## 11. Project Status and Protocol Amendments

### 11.1 Completed Work at the Current Protocol Revision

The following work has been completed:

- NIFTY 50 constituent and macroeconomic datasets collected and processed, with raw data preserved and cleaning decisions logged.
- Stock-level volatility targets and the 19-feature predictor dataset generated for 5D and 21D horizons.
- Naive, EWMA, HAR, and GARCH statistical baselines evaluated using the prespecified chronological walk-forward validation.
- Ridge Regression and LightGBM evaluated using the same chronological validation framework.
- Equal-weight Ensemble V1 evaluated as the arithmetic mean of HAR, Ridge, and LightGBM volatility forecasts.
- Stress-regime bias-correction experiment completed using training-only out-of-fold residuals. No universal correction was adopted; original forecasts remain primary.
- Forecast alignment, horizon embargoes, and fold-specific India VIX thresholds checked. The five-session and 21-session embargo checks passed for all folds, and the ten stored VIX thresholds matched the training-period 75th-percentile recalculations.
- Locked-test predictions generated for HAR, Ridge, LightGBM, and Ensemble V1 for 8 April 2024 to 7 October 2026.
- The matched-sample locked-test leaderboard in Section 7.4 calculated and saved.

The locked-test model-level evaluation is complete. Section 8 is the remaining prespecified downstream portfolio-risk stage. No new stock-level model tuning is authorized by this revision.

### 11.2 Experiment Decisions Relevant to the Final Specification

- Retain the original 19-feature predictor set. The proposed Parkinson range-based feature extension was not adopted.
- Retain Ensemble V1 as a candidate forecast, not as a universally superior model.
- Do not apply stress-regime bias correction universally. The validation evidence was mixed across horizons and regimes; any 5D stressed-regime result remains exploratory and is not applied to the locked-test forecasts.
- Keep the locked-test forecasts unchanged for the portfolio-risk analysis.

### 11.3 Protocol Amendment Record

| Revision date | Amendment | Reason and impact |
|---|---|---|
| 14 December 2026 | Added completed model-development and locked-test status; recorded the final locked-test leaderboard; expanded Section 8 into an implementable portfolio-risk methodology; clarified that portfolio risk is a prespecified downstream endpoint using frozen forecasts. | Reflects work completed after the original protocol was drafted. Does not change the frozen universe, features, target definitions, chronological splits, or fitted locked-test forecasts. The new portfolio-risk implementation choices are fixed before calculating portfolio-risk outcomes. |

## 12. Notes - Data Limitations

### JIOFIN — Listing History and Feature Warm-up Limitation

**Observation**

JIOFIN entered the dataset on 21 August 2023, substantially later than the other NIFTY 50 constituents. Consequently, it has no observations in validation folds 1–3, which precede its available listing history.

During validation, additional unavailable naive-baseline predictions were identified:

| Horizon | Fold | Unavailable observations | Cause |
|---|---:|---:|---|
| 5D | 4 | 6 | `Hist_Vol_5D` warm-up |
| 21D | 4 | 14 | `Hist_Vol_21D` warm-up |
| 21D | 5 | 8 | `Hist_Vol_21D` warm-up |

Inspection confirmed that:

- Feature and target dates matched (`_merge = both`).

- Forward volatility targets were available for all affected observations.

- Missing values were confined to historical-volatility features because insufficient prior return observations were available.

**Decision**

- Retain JIOFIN in the frozen 50-stock universe.

- Do not impute unavailable historical-volatility features.

- Do not remove the ticker or modify validation boundaries.

- Exclude observations where the baseline prediction or target is unavailable.

- Evaluate each ticker using its available valid observations and report observation counts alongside performance metrics.

**Validation implication**

The evaluation panel is unbalanced across stocks because constituent listing histories differ. Baseline comparisons must use valid prediction-target pairs, and coverage should be reported by ticker and forecast horizon.

**Calendar diagnostic note**

Do not use `pd.bdate_range()` as the expected NSE trading calendar. It includes weekdays on which the NSE is closed, so apparent missing dates from this comparison may simply be exchange holidays rather than missing market data.
