# Market Risk

Philippe Jorion, eight-page encyclopedia entry; the supplied file does not show a publication year. [Source PDF](<../../Finance/EncyclopediaQuantFinance/MarketRisk.pdf>). References extend through 2007 and the volatility chart ends in December 2007. This is an overview of institution-wide risk architecture, VaR methods and validation, not a new estimation experiment. The formulas below distinguish source conventions from explanatory reconstructions.

## Why this matters

The most valuable output of a VaR system may be the position aggregation, factor mapping and valuation process needed to produce it. A precise quantile calculated from incomplete positions or an inappropriate factor map is not an accurate risk estimate. The article connects architecture to three computational approaches—delta-normal, historical simulation and Monte Carlo—and explains how to test their forecasts against subsequent losses.

Its central distinction is between **exposures**, which managers choose, and **factor movements**, which the model forecasts. Either can change tomorrow's risk. A portfolio that looks duration-neutral under one factor can retain substantial curve or option risk, and a quiet recent factor history can miss a structural event such as a currency devaluation.

## Loss conventions, VaR and expected shortfall

Use loss $L=-\Delta P$ and define $\operatorname{VaR}_c(L)=\inf\{l:\Pr(L\leq l)\geq c\}$. This is a quantile, not the largest possible loss. A correctly calibrated 99% forecast is exceeded with probability 1% under its stated information and horizon. It does not assert a hard loss cap or guarantee exactly one exception in every 100 days.

The source often uses **mean-relative** VaR, measuring loss below expected P&L rather than below zero. For Gaussian P&L with mean $m$ and standard deviation $s$, absolute-loss VaR is $-m+z_cs$, while mean-relative VaR is $z_cs$. Short-horizon applications often omit $m$, but a reproducing implementation should state which convention it uses. The historical-simulation equation (15) is explicitly average P&L minus a lower P&L quantile. Its label for that quantile must be read as the lower $1-c$ tail, not the upper $c$ percentile of profits.

The source describes conditional VaR as expected loss when VaR is exceeded. For continuous laws this corresponds to expected shortfall. With atoms, a safer definition is

$
ES_c(L)=\frac1{1-c}\int_c^1\operatorname{VaR}_u(L)\,du,
$

which includes the appropriate fraction of probability mass at the threshold. A naive conditional average over $L>\operatorname{VaR}$ can differ. Both measures require a loss model; a small quantile can coexist with catastrophic more-remote losses. The article emphasizes that VaR by itself says little about their severity.

Expected shortfall is coherent under suitable integrability, whereas VaR need not be subadditive. The elliptical linear-portfolio exception requires common distributional structure and conventional upper-tail confidence levels with nonnegative standardized quantile. It does not extend to arbitrary nonlinear portfolios simply because each position was fitted to an elliptical marginal.

## Data architecture and factor mapping

Figure 2 joins trades from a global position repository with market-data feeds and a factor-distribution model. A risk engine values current holdings across possible factor states and produces a loss distribution. Reconciliation, coverage and timestamp consistency are necessary before a numerical method is chosen.

Mapping replaces a potentially huge list of instruments with sensitivities to a manageable factor set. Each instrument is decomposed and the exposures aggregated. For bonds this might be a small collection of curve tenors rather than one variable per daily cash-flow date. The map must span the strategy's economically relevant risks. The article's example of a duration-neutral long/short bond book is instructive: a one-factor model can return zero risk even though slope and curvature trades remain active. Implied volatility is an additional factor for options; underlying spot alone is inadequate.

A map can be linear, quadratic or full revaluation. These valuation choices are distinct from the distributional choice: one may simulate a linearized portfolio or fully reprice historical shocks. Historical data do not automatically make valuation exact, and Monte Carlo does not automatically make the model Gaussian.

## Local valuation and the bond example

With bond price $P(y)$, modified duration $D^*=-P_y/P$ and convexity $C=P_{yy}/P$, source equations (1) and (5) give

$
\Delta P\approx-D^*P\Delta y+\frac12CP(\Delta y)^2.
$

For a \$100 million bond position, duration four years and one-month 99% adverse yield change of 0.9%, first-order loss is $4\times100\text{ million}\times0.009=\$3.6\text{ million}$. The yield change is 90 basis points, not 0.9 basis point. The source supplies no coupon, maturity or convexity for this example, so exact repricing and a numerical convexity correction cannot be recovered from the given inputs.

For a standard long positive-convexity bond, the second-order term offsets some first-order loss from rising yields. Full valuation instead computes $P(y_0+\Delta y)-P(y_0)$. Mapping a yield quantile into a price quantile relies on monotonicity of price in that yield and a suitable tail direction. It does not apply mechanically to callable bonds, multi-factor instruments or nonmonotone portfolios.

For an option, the analogous approximation is $\Delta V\approx\Delta\,\Delta S+\frac12\Gamma(\Delta S)^2$. Positive gamma can reduce the loss predicted by a linear approximation for an adverse underlying move. But a long call's adverse price move uses the underlying's **lower** tail. Substituting an upper-tail magnitude is justified only with an appropriate symmetry convention. Changes in implied volatility, time decay and cross sensitivities are omitted in this one-factor illustration.

The source describes multi-factor second-order calculations as unwieldy. This is a practical warning rather than an impossibility theorem: quadratic forms can be simulated or otherwise treated numerically. A delta–gamma approximation still needs validation against full revaluation, particularly near discontinuities or after large shocks.

## Delta-normal forecasting

Let $x_t$ be current dollar factor exposures and $\Sigma_{t+1}$ the horizon covariance forecast. Equations (9)–(10) give

$
s^2_{P,t+1}=x_t'\Sigma_{t+1}x_t,\qquad
\operatorname{VaR}^{DN}_{c,t}=z_c\sqrt{x_t'\Sigma_{t+1}x_t}
$

under the source's mean-relative convention. For 99% confidence $z_c\approx2.326$, rounded to 2.33. A sign-changing hedge exposure enters the quadratic form with its sign; summing standalone VaRs discards diversification and can misrepresent risk.

The model assumes linear P&L and jointly Gaussian factor innovations. Changing the quantile multiplier can accommodate some other common elliptical families, provided covariance/scatter normalization and the standardized law are consistent. It cannot turn a covariance matrix alone into a fully specified arbitrary non-Gaussian joint distribution.

The RiskMetrics recursion is

$
\Sigma_{t+1}=\lambda\Sigma_t+(1-\lambda)\varepsilon_t\varepsilon_t'.
$

The entry reports $\lambda=0.94$ for daily and 0.97 for monthly data. These are historical RiskMetrics choices, not universally optimal estimates. Innovations are deviations from the chosen mean. A common $\lambda$ preserves positive semidefiniteness because the update is a convex combination of positive-semidefinite matrices; independently tuning each covariance entry can lose this property.

With daily $\lambda=0.94$, the newest squared innovation has weight 6%, and the latest 12 account for $1-0.94^{12}\approx52.4\%$ of the infinite-history weight. An implementation with finite history must specify initialization and the remaining initial-state term. The no-intercept EWMA is a special integrated-GARCH form rather than a stationary mean-reverting GARCH with an estimated long-run variance. Its responsiveness can make risk limits or capital requirements procyclical.

Figure 5 illustrates daily S&P 500 volatility from late 1998 through 2007, with high volatility around 1999–2002, a quieter mid-2000s period and renewed increases in 2007. The figure is an example, not a complete empirical comparison: the entry supplies no raw observations, data vendor, mean specification, initialization or forecast-loss table.

## Historical and filtered historical simulation

Historical simulation applies joint historical factor changes to today's positions. For each historical date $k$, form a complete scenario vector, map it to current factor levels, reprice the portfolio and compute $\Delta P^{(k)}=P^{(k)}-P_t$. Sort these P&Ls and take the required lower-tail order statistic. Drawing each factor from unrelated dates would destroy historical dependence and define a different simulation.

The source suggests a recent window such as 250 days and describes sampling without replacement. Ordinary empirical historical simulation can simply use every date once; resampling is unnecessary to compute that empirical quantile. A 99% estimate in 250 observations depends on only about 2.5 tail observations, so order-statistic and interpolation conventions matter. Calling it distribution-free means avoiding a named parametric law, not avoiding assumptions: the historical sample must remain relevant to the forecast horizon.

A moving window is slow to adapt and changes abruptly when a large event leaves the sample. It cannot contain a structural shock that never occurred in the available history. The entry's pegged-currency example illustrates this: low realized volatility does not prove devaluation is impossible. Credit-default examples likewise require information beyond a current obligor's short history.

Filtered historical simulation first estimates conditional volatility and standardizes returns, $e_t=R_t/\hat\sigma_t$, then rescales historical standardized innovations by the latest forecast $\hat\sigma_{t+1}$. It combines historical non-Gaussian residuals with current volatility. Correct timing matters: $\hat\sigma_t$ should be the forecast for observation $t$, without using future data. Resample residual vectors jointly to retain their dependence. Filtering marginal volatilities alone does not establish that residual dependence is stationary or capture all changes in conditional correlation. The entry gives no exact multivariate filter, estimation window or validation results.

## Monte Carlo and validation

Monte Carlo draws joint shocks from a specified law $g(\theta)$ and revalues current holdings. Its flexibility permits nonlinear instruments and non-Gaussian factors, but requires explicit distributional, temporal and parameter assumptions. It also introduces sampling error. A reproducible run needs the law, fitted parameters, sample size, random-number procedure, valuation tolerances and quantile convention; the source specifies none of these for a new experiment.

Backtesting compares forecasts fixed before the return realization with subsequent P&L. At 99% coverage over 250 trading days, expected exceptions are 2.5. Under independent correct hits the count is binomial with variance $250(0.01)(0.99)=2.475$. Therefore a noninteger expectation is not an acceptance rule, and observing three exceptions is not by itself model failure. Coverage tests should also consider exception clustering and loss magnitude. The entry gives the principle and expected count, not a calibrated hypothesis-test threshold.

Actual trading P&L includes position changes, fees and other cash flows; a static forecast may be more directly comparable with hypothetical frozen-position close-to-close P&L. Both comparisons are useful but answer different questions. Too many exceptions in actual P&L can reflect intraday risk or a P&L-definition mismatch, while failures in hypothetical P&L more directly implicate factor, mapping or valuation assumptions. Good coverage alone cannot prove a model correct, especially in a short sample with few extreme observations.

## Reconstruction boundary

The source provides architecture, formulas and illustrative parameters but no new strategy, predictive-alpha result or independently reproducible empirical contest. A faithful application needs a fully reconciled position set, dated factor history, explicit mapping, consistent horizon and units, and a validation protocol aligned with the P&L being forecast. Its principal lesson is to inspect the process behind the quantile and retain stress scenarios and model limitations alongside the reported number.
