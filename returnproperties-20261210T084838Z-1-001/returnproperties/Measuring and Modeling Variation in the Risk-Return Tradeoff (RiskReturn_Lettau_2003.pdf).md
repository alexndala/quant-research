# Measuring and Modeling Variation in the Risk-Return Tradeoff

Martin Lettau and Sydney C. Ludvigson. Preliminary handbook chapter, December 3, 2003 draft; first draft July 24, 2001. [Source PDF](<../../Finance/RiskReturn_Lettau_2003.pdf>). This note covers the supplied 64-page version, including its data appendix, six tables, and four figures. Page references use PDF pagination, which matches the chapter's printed numbering through its main text.

## Why this matters

The chapter's central question is whether changing expected market returns are explained by changing market risk. It estimates the two components separately, using a consumption/wealth/income cointegrating residual as a common predictor. High values of this residual forecast higher excess returns but lower realized volatility. Their fitted mean/volatility correlation is therefore negative, and the ratio varies much more than in the consumption-based benchmark models examined.

This is a survey with an original empirical component. The innovation is not simply another predictor regression: it connects a macroeconomic equilibrium variable to both expected returns and risk over comparable horizons, and frames the resulting variability as a “Sharpe ratio volatility puzzle,” distinct from the problem of matching the average equity premium. The chapter also carefully distinguishes inference about population predictability from the ability of an investor to estimate and exploit it in real time.

An important implementation qualification is that its empirical denominator is a forecast of the **level of realized volatility constructed from daily returns**, rather than an exact conditional standard deviation of the quarterly holding-period return. That choice materially affects levels and comparisons. The reported ratio is useful as a conditional risk/reward proxy, but its identity with the textbook Sharpe ratio requires additional assumptions.

## Economic basis for the predictor

A log-linear return identity relates the price/dividend ratio to discounted expected dividend growth minus discounted expected returns. Thus, under a stationary valuation-ratio framework, valuation variation must anticipate some combination of cash-flow growth and returns. Cointegration supplies a related error-correction argument: a stationary gap among otherwise trending variables must predict adjustment in at least one component. This logic does not by itself say that the adjustment must be a stock return rather than consumption, income, or other wealth growth.

For consumption $C$, asset wealth $A$, and human wealth $H$, total wealth is $W=A+H$. The aggregate budget constraint is $W_{t+1}=(1+R_{w,t+1})(W_t-C_t)$. Approximate log total wealth by a weighted average of log asset and human wealth, and model log human wealth as log labor income plus a stationary component. Then a consumption/asset-wealth/labor-income combination satisfies the approximate relation

$
cay_t\equiv c_t-\alpha_a a_t-\alpha_y y_t\approx k+E_t\sum_{j=1}^{\infty}\rho_w^j(r_{w,t+j}-\Delta c_{t+j})+\alpha_y z_t.
$

Lowercase variables are logs, $z_t$ is the stationary human-wealth/income gap, and $\rho_w$ is the steady-state invested-wealth fraction. Stationary returns and growth rates motivate a stationary left-hand side. In the theory, the coefficients relate to steady-state asset and human wealth shares; in measurement they need not sum to one because observed consumption excludes some service flows.

The estimated predictor is

$
\widehat{cay}_t=c_t-0.61-0.30a_t-0.60y_t.
$

The reported cointegrating estimation span is 1952Q4–2001Q1. The chapter refers to Johansen or dynamic-OLS procedures for estimation and to earlier work for implementation details. It argues against including a deterministic trend because theory requires covariance stationarity of the gap. Exact dynamic-OLS leads/lags, estimator settings, and vintage series are not fully specified here. The displayed coefficients can reproduce this draft's predictor from matched data, but they are not parameters to reestimate using arbitrary revised modern data and still expect identical historical results.

The economic interpretation of a high residual is consumption high relative to measured wealth and labor income. Equilibrium restoration can occur through higher future wealth returns. The authors report that their earlier decompositions locate the predictive adjustment mainly in stock wealth rather than consumption growth, labor-income growth, or nonstock wealth growth. That conclusion is empirical, additional to the budget identity; it should not be treated as a theorem that any consumption residual automatically forecasts equity returns.

## Data construction and timing

The principal return and volatility regressions use quarterly observations from 1952Q4 through 2000Q4. Specifications requiring commercial-paper and other controls begin in 1953Q2. Consumption-GARCH estimation runs 1953Q1–2001Q1. The common span for the ratio comparison in Table 6 is 1953Q4–2000Q4. These are historical in-sample exercises, with fully revised macroeconomic data and full-sample cointegration coefficients.

The appendix defines the macroeconomic inputs as follows. Consumption is real expenditure on nondurables and services excluding shoes and clothing, chain-weighted in 1996 dollars, seasonally adjusted at annual rates. It is scaled so its mean matches total personal consumption expenditure. Durable purchases are treated as investment in assets, not as contemporaneous consumption services. The missing service flow from durables motivates using the observed consumption measure as a cointegrated proxy rather than a complete literal flow measure.

After-tax labor income equals wages and salaries plus transfers and other labor income, minus social-insurance contributions and allocated taxes. Tax allocation uses the wage/salary share of wages, proprietors' income with valuation/capital-consumption adjustments, rental income, dividends, and interest. Wealth is end-of-period household net worth from the Federal Reserve: financial and nonfinancial assets, including housing, durables, pension and mutual-fund holdings, private businesses, less liabilities. Income and wealth are deflated by the PCE chain-type price index, 1996=100. Per-capita scaling uses population inferred from total divided by per-capita disposable income. Consumption and labor data come from BEA.

The equity return is the CRSP value-weighted index less the three-month Treasury bill return/yield converted to the relevant period. Return forecasting generally uses continuously compounded excess returns; the realized-volatility construction is written in terms of daily simple excess returns. The precise Treasury discount-yield conversion and daily accrual convention are not supplied. A replication must align wealth measured at quarter end with quarterly consumption/income flows and document publication lags separately if evaluating real-time use.

Controls include the log dividend/price ratio using trailing four-quarter dividends; the relative bill rate, a three-month Treasury yield minus its four-quarter moving average; the Baa–Aaa default spread; a term spread; a six-month commercial-paper minus three-month Treasury spread; and the one-year Treasury yield. The introductory review mentions a ten-year minus one-year term spread, whereas the data appendix and table notes specify ten-year minus three-month. Use the latter for the chapter's reported regressions and disclose the discrepancy.

The original macro data vintage, exact CRSP identifiers/extraction settings, predictor files, missing-value rules, Treasury-yield conversions, and all normalization details would be needed for exact reproduction. The paper provides definitions and sources rather than an executable dataset. There are no security-level universe screens, portfolio turnover rules, transaction-cost deductions, or strategy position limits because this is an aggregate-index forecasting study.

## Return forecasting design and results

For horizon $H$, regress cumulative future log excess returns $Y_{t,H}=\sum_{j=1}^{H}(r_{s,t+j}-r_{f,t+j})$ on an intercept and date-$t$ predictors. Horizons are 1, 2, 4, 6, 8, 12, 16, and 24 quarters. These are overlapping outcome observations. Report OLS slopes, Newey–West corrected t-statistics, and adjusted $R^2$. The chapter does not publish every bandwidth/lag setting for HAC estimation, so a reconstruction should state and vary that choice, especially at long horizons.

At one quarter, Table 1 gives a $\widehat{cay}$ slope of 1.80, t=3.42, and adjusted $R^2=0.07$ for excess returns. For real returns the slope is 1.78, t=2.95, and adjusted $R^2=0.06$. Adding lagged returns does not improve fit materially. With the expanded control set, the excess-return slope on $\widehat{cay}$ is 1.89, t=3.54; relative bill rate has slope −2.50, t=−2.98; adjusted $R^2$ is 0.09. The dividend yield, term spread, and default spread are not significant marginal predictors in that quarterly specification.

Table 2 provides the main horizon comparison:

| Horizon, quarters | $\widehat{cay}$ slope alone | HAC t-statistic | Adjusted $R^2$, alone | Adjusted $R^2$, combined with yield and relative bill rate |
|---|---:|---:|---:|---:|
| 1 | 1.80 | 3.42 | 0.07 | 0.10 |
| 2 | 3.06 | 4.47 | 0.10 | 0.13 |
| 4 | 5.08 | 2.98 | 0.14 | 0.20 |
| 6 | 7.02 | 3.19 | 0.18 | 0.20 |
| 8 | 7.63 | 3.51 | 0.17 | 0.16 |
| 12 | 9.94 | 3.88 | 0.23 | 0.22 |
| 16 | 10.47 | 3.87 | 0.22 | 0.21 |
| 24 | 15.44 | 3.87 | 0.26 | 0.32 |

Coefficients are in log-return units per unit log residual. A 0.01 increase in the residual therefore corresponds to a fitted one-quarter excess log-return increase of 0.018, not 1.80 percentage points per one-percentage-point change in the underlying consumption level holding every long-run relation fixed.

The printed table is more precise than some narrative summaries. The text calls the direct-regression profile hump-shaped around three years, yet Table 2's largest reported single-predictor adjusted $R^2$ is at 24 quarters. It also says t-statistics exceed three at all horizons, although the four-quarter entry is 2.98. The dividend/price ratio alone is insignificant throughout the reported horizon grid, including the post-1995 valuation surge; its 24-quarter adjusted $R^2$ is 0.10 but t=1.37. Relative bill-rate forecastability is concentrated at shorter horizons, with adjusted $R^2=0.10$ at four quarters and little at longer horizons. These historical comparisons do not establish that one predictor dominates in future samples.

To avoid constructing overlapping dependent variables, the authors also fit a bivariate VAR(1) for excess returns and $\widehat{cay}$. They use its transition and residual covariance estimates to compute model-implied long-horizon predictability. Table 3 gives $R^2$ values 0.08, 0.14, 0.21, 0.24, 0.25, 0.24, 0.22, and 0.16 across the same horizons. This profile genuinely peaks around two years. It is a robustness check conditional on VAR(1) dynamics, not an assumption-free cure for small-sample uncertainty.

## Inference, cointegration, and real-time usefulness

The review distinguishes overlapping-horizon distortions from persistent-regressor bias. When the horizon is a nontrivial fraction of the sample, conventional long-horizon t and $R^2$ behavior can be misleading. VAR-implied forecasts replace that problem with parametric dynamics. The chapter also discusses a horizon-appropriate rescaled t-statistic and bootstrap evidence from earlier papers; it does not rerun every cited procedure with a fully specified simulation design here.

Predictors such as dividend yield are predetermined rather than strictly exogenous: their innovations covary with contemporaneous return shocks, creating finite-sample slope distortions. The magnitude and sign depend on persistence and innovation covariance. The chapter emphasizes that $\widehat{cay}$ is less persistent, with quarterly autocorrelation about 0.84 versus 0.96 for dividend yield, and cites residual-pair bootstrap rejection of no predictability. It does not supply all replication counts, initialization choices, and innovation distributions for those earlier exercises.

A substantial portion of the chapter defends full-sample cointegrating estimates for testing equilibrium population restrictions. Under a stable correctly specified cointegrating system, coefficients converge faster than ordinary regression coefficients, and longer spans can identify the gap more accurately. This is the authors' argument for historical structural inference. It is not permission to use final data and future-estimated parameters in a claimed live trading record. Finite-sample uncertainty, possible structural change, and measurement revisions remain relevant even when asymptotic superconsistency holds.

For an implementable forecast evaluation, use only data released by the forecast date, estimate the cointegrating relation recursively or from a prior calibration, and include parameter uncertainty. The authors cite earlier recursive evidence with weaker but significant prediction and discuss why out-of-sample tests may have low power. Their position is that failure of a particular low-power test does not prove constant expected returns. Equally, significant full-sample predictability does not prove that a practitioner could have detected it or earned net profits in real time.

## Realized volatility and its forecasting equations

Daily excess returns within quarter $t$ generate

$
V_t=\left[\sum_{k\in t}(R_{s,k}-\bar R_s)^2\right]^{1/2},
$

where $\bar R_s$ is the full-sample daily mean. There is no division by the number of daily observations: this is a quarterly integrated-volatility proxy. For long horizons, Table 4's note specifies the square root of summed squared daily returns **over the future interval $t+1$ through $t+H$**. The main prose sometimes describes $V_{t+H}$ as if it were only the last quarter's volatility. A replication should follow the table's cumulative-interval definition, while recording this ambiguity. Point-ahead and cumulative-horizon targets cannot be interchanged.

The baseline volatility regression includes $V_t$ and $V_{t-1}$ to forecast the future target. The central specification adds $\widehat{cay}_t$. Other rows add dividend yield, default spread, commercial-paper spread, and the one-year Treasury yield. A final specification models log volatility with two own lags and $\widehat{cay}$. Estimation is OLS with HAC t-statistics. Level forecasts are not explicitly constrained to be positive; a live ratio construction would need to address that without silently altering the source's results.

At one quarter, the autoregressive model has coefficients 0.36 and 0.21, t=5.07 and 3.04, adjusted $R^2=0.22$. Adding the macro residual gives coefficients 0.28, 0.21, and **−0.54** on $\widehat{cay}$, with t=3.76, 3.59, and −3.55; adjusted $R^2=0.26$. The opposite sign from the return equation is the chapter's central observation. As an illustrative calculation, a 0.01 increase in the predictor raises the fitted quarterly excess log return by about 1.8 percentage points while reducing fitted quarterly volatility by about 0.54 percentage points, holding its lags fixed. This is a conditional regression comparison, not a causal intervention.

With $\widehat{cay}$ alone, volatility slopes at 1, 2, 4, 6, 8, and 12 quarters are −0.78, −1.13, −1.59, −1.84, −1.79, and −1.12. Corresponding adjusted $R^2$ values are 0.12, 0.15, 0.18, 0.19, 0.15, and 0.04; the 12-quarter t-statistic is −2.05. It is insignificant at 16 and 24 quarters. With two volatility lags, adjusted $R^2$ is 0.20 at six quarters versus 0.04 for the autoregression alone. The log-volatility variant gives a one-quarter residual slope −6.13, t=−3.75, adjusted $R^2=0.37$, supporting robustness to downweighting extreme volatility episodes.

The expanded specification reaches adjusted $R^2=0.38$ at 24 quarters, but at that horizon $\widehat{cay}$ itself is insignificant. Other instruments supply the long-horizon fit. The abstract's broad horizon claim should therefore not be read as significant residual-only predictability at every horizon through six years.

## Conditional risk/reward proxy and the puzzle

The small information set forecasts returns with $\widehat{cay}$ alone and volatility with that residual and two volatility lags. The expanded set uses $\widehat{cay}$, dividend yield, and relative bill rate for returns, and the broader controls for volatility. Correlation across the fitted conditional-mean and fitted-volatility time series is −0.67 for the small set and −0.59 for the expanded set. This is a time-series correlation of estimated conditional moments; it is not the conditional covariance of realized returns with volatility innovations. The raw return/volatility correlation reported separately is −0.356.

The estimated ratio divides fitted excess return by fitted $E_tV_{t+1}$. In general,

$
E_t\sqrt{RV_{t+1}}\ne\sqrt{E_tRV_{t+1}},
$

and neither automatically equals the standard deviation of the quarterly cumulative return when daily autocovariances matter. Thus a ratio of these fitted quantities is an estimated risk/reward proxy, not an exact conditional Sharpe ratio by algebra alone. The authors explicitly note that daily returns' positive serial correlation makes their daily-based quarterly volatility smaller than volatility measured from quarterly or monthly returns, raising the estimated ratio's level. The Jensen distinction between expected realized volatility and square-root expected variance is a further methodological qualification identified here.

The reported quarterly ratio ranges from about −0.45 to 1.76. Negative values arise from unconstrained linear expected-return forecasts. They are fitted historical estimates rather than directly observed investor opportunities. Figure 3 shows pronounced swings around recessions and expansions, interpreted as strong countercyclicality. Neither the fitted ratio's extreme values nor its annualization should be mistaken for an achieved strategy Sharpe ratio.

For comparison, external-habit utility is $u(C,X)=(C-X)^{1-\gamma}/(1-\gamma)$, with surplus ratio $S=(C-X)/C$ and $s=\log S$. The benchmark evolves as

$
s_{t+1}=(1-\phi)\bar s+\phi s_t+\lambda(s_t)(\Delta c_{t+1}-g),
$

and the chapter uses

$
SR_t^{CC}=\left\{\exp[\gamma^2\sigma^2(1+\lambda(s_t))^2]-1\right\}^{1/2}\approx\gamma\sigma[1+\lambda(s_t)].
$

This is the consumption-kernel risk-price benchmark used in the comparison; associating its bound with the actual stock-market ratio requires the relevant return/kernel correlation. The chapter refers to Campbell–Cochrane for the sensitivity function and calibrated parameters, but does not reproduce the complete calibration or initialization. Those are missing inputs for a self-contained numerical replication from this chapter alone. Combining their calibration with observed consumption gives a range roughly zero to 0.4, much narrower than the empirical ratio.

## Consumption-volatility alternative

Under a power-utility consumption kernel, a first-order relation is $SR_t\approx\gamma\sigma_t(\Delta c_{t+1})\operatorname{Corr}_t(\Delta c_{t+1},R_{t+1})$. A positively priced risky asset has negative covariance with the discount factor and positive covariance with consumption growth; the signs of these two correlations should not be conflated. The source occasionally uses gross/net return and kernel/consumption notation inconsistently. The approximation requires appropriate scaling and is not an exact identity for arbitrary distributions.

To isolate consumption-risk variation, set the consumption/return correlation to one and estimate quarterly consumption growth with an AR(3) mean and GARCH(1,1) variance, augmented by lagged $\widehat{cay}$ and lagged excess stock return. Table 5's equations correct several indexing slips in the surrounding prose. Its chosen fourth specification is

$
\Delta c_t=0.0027+0.2761\Delta c_{t-1}+0.0420\Delta c_{t-2}+0.1885\Delta c_{t-3}+e_t,
$

$
\sigma_t^2=5.28\times10^{-5}+0.0618e_{t-1}^2+0.7938\sigma_{t-1}^2-8.19\times10^{-5}\widehat{cay}_{t-1}-4.36\times10^{-5}r^e_{t-1}.
$

Reported robust standard errors are 0.0006, 0.0685, 0.0753, and 0.0683 for the mean terms; 2.08×10⁻⁷, 0.0369, 0.0517, 2.13×10⁻⁷, and 9.95×10⁻⁶ for the variance terms in order. These are transcribed values, not independently validated estimates. The source's prose calls some effects marginal despite very small printed standard errors, another reason to reconcile the table against original estimation output before relying on precise inference.

Some alternative columns have negative ARCH coefficients or GARCH coefficients exceeding one. Exogenous variance terms are negative in the selected model. The chapter does not publish its positivity constraints, initialization, likelihood optimizer, or off-sample admissibility checks. Fitted in-sample variances therefore should be verified directly; the printed equation does not guarantee global nonnegativity for arbitrary future covariates.

Set $SR_t^{CV}=\gamma\widehat\sigma_t(\Delta c_{t+1})$ and choose $\gamma=92$ to match the empirical proxy's mean. This very high coefficient is an illustration of the equity-premium problem, not an independently estimated preference parameter. The chapter notes that using volatility from monthly or quarterly returns instead of daily-based realized volatility would lower the required coefficient toward 50.

Table 6, common sample 1953Q4–2000Q4, reports:

| Statistic | Empirical market proxy | Habit benchmark | Consumption-volatility benchmark |
|---|---:|---:|---:|
| Mean quarterly ratio | 0.390 | 0.229 | 0.390 |
| Time-series standard deviation | 0.448 | 0.086 | 0.091 |
| First autocorrelation | 0.831 | 0.968 | 0.849 |
| Correlation with empirical proxy | 1 | 0.382 | −0.312 |

The empirical ratio is about 5.2 times as volatile as the habit benchmark and 4.9 times as volatile as the consumption-volatility benchmark. Habit gets some comovement but is too persistent and smooth. Consumption volatility matches the mean by construction yet moves in the wrong direction. The mean 0.390 quarterly corresponds to 0.78 under mechanical square-root annualization; it is the average of fitted conditional ratios, not necessarily the unconditional mean excess return divided by unconditional standard deviation.

The authors' conclusion is that the tested market- and consumption-risk measures cannot explain the size and timing of variation in their estimated reward/risk proxy. For replication, the most informative first targets are the predictor construction, one-quarter opposite-sign regressions, and fitted-series correlations. The subsequent model comparison additionally needs consistent volatility definitions, parameter-estimation uncertainty, and the external habit calibration. For investment use, data-vintage reconstruction and genuine forecast-date restrictions are indispensable. The chapter motivates a joint mean/risk forecasting problem; it does not supply a validated real-time allocation rule.
