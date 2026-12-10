# An Empirical Model of Daily Highs and Lows

Yin-Wong Cheung, *International Journal of Finance and Economics* 12 (2007), 1–20, DOI 10.1002/ijfe.303. [Source PDF](<../../Finance/ReturnCointegration_Cheung_2007.pdf>), 20 pages. The basename's reference to return cointegration understates the subject: this paper models daily high and low **log price levels** jointly. All table and equation pointers refer to the supplied article.

## Why this matters

A range retains the separation between a day's extreme prices but loses their common price level and some information about their separate dynamics. Cheung's contribution is to model highs and lows as cointegrated variables rather than reduce them immediately to one range series. Lagged opening/closing information materially improves the joint model's in-sample fit, much more than volume does.

The reported 40–50% explanatory power is not a demonstrated trading return or an out-of-sample volatility forecast. Some specifications include contemporaneous final daily volume, unavailable before the day ends. The distinction between an explanatory model and a usable forecast is therefore essential to reproducing the research faithfully.

## Data and transformations

The sample covers January 2, 1990–December 31, 2004 for the Dow Jones Industrial index, NASDAQ index and S&P 500. Opens, highs, lows, closes and trading volume were downloaded from Yahoo Finance and Bloomberg. The paper does not give an exact vendor-by-series mapping, data snapshot, full calendar or missing-observation procedure.

Write $O_t,H_t,L_t,C_t,V_t$ for **logarithms** of the corresponding observations. The range is $R_t=H_t-L_t=\log(P^{high}_t/P^{low}_t)$, not the raw index-point high-minus-low. Interday changes such as $\Delta H_t$ compare successive days' extremes, not high versus the same day's open or close. The intraday log candle is $CO_t=C_t-O_t$.

ADF-GLS and conventional ADF tests allow a deterministic linear trend. The GLS local alternative uses $1-13.5/T$. BIC selects lag orders, which are increased if residual diagnostics fail. The results do not reject a unit root for the four log price levels and reject it for range and log volume. Failure to reject is not proof of an exact unit root, but it motivates the VECM specification.

Although volume is not modeled as an $I(1)$ process, it has a deterministic trend. The fitted trend is removed; subsequent $V_t$ means detrended log volume. The full-sample trend should not be used unchanged in a claimed historical real-time forecasting exercise without acknowledging its future information. Trend estimation would need to be repeated within each training window for such an extension.

Table 2's contemporaneous correlations show volume more associated with range than with price changes: range–volume correlations are 0.542 for Dow, 0.474 for NASDAQ and 0.498 for S&P. These descriptive correlations are compatible with joint volatility/volume variation, not a causal volume shock experiment.

## Cointegration and the baseline model

For $X_t=(H_t,L_t)'$, start with a level VAR of order $p+1$. Johansen maximum-eigenvalue and trace tests indicate rank one. Table 3 reports no-cointegration maximum-eigenvalue statistics of 75.968, 112.184 and 102.923 for Dow, NASDAQ and S&P respectively, with trace statistics 77.186, 113.836 and 104.145. Rank-one null statistics are approximately 1.2–1.7 and not significant at the reported 5% level.

Normalizing the high coefficient to one gives estimated low coefficients −1.007, −1.010 and −1.005. The subsequent models impose $(1,-1)$, treating the log range as the error-correction variable. The article says unrestricted results are similar but supplies them only on request, not in an appendix table.

The basic model is

$
\Delta X_t=\mu+\sum_{i=1}^{p}\Gamma_i\Delta X_{t-i}+\alpha R_{t-1}+\Xi D_t+\varepsilon_t,
$

where $D_t$ contains Tuesday–Friday indicators, Monday omitted. The level-VAR lags in Table 3 are seven for Dow and eight for NASDAQ/S&P; correspondingly Table 4 has six and seven lagged **differences**. Confusing these conventions changes the regression.

OLS equation estimates give negative own-change and positive cross-change coefficients in many baseline lags. A wider preceding range tends to reduce the next high and raise the next low. The error-correction coefficient pairs, high then low, are Dow −0.011/0.070, NASDAQ −0.053/0.047, and S&P −0.034/0.120. Their t-statistics are respectively −0.605/3.474, −2.514/1.851 and −1.520/4.589. Thus the low's response is consistently more precisely estimated; the NASDAQ-low coefficient is only marginal by a conventional two-sided 5% cutoff despite the narrative's broad wording about significance.

The baseline adjusted $R^2$s are Dow 0.082/0.096, NASDAQ 0.094/0.079 and S&P 0.165/0.176. Residual Ljung–Box tests at five and ten lags are reported insignificant. This supports the selected linear dynamics against those diagnostics, not a complete distributional or structural validation.

Weekday effects are generally weak. Omitting them changes other coefficients little, reduces adjusted fit by less than 0.1 percentage point in most cases, and is preferred by BIC. Later models omit the weekday indicators.

## Why the range alone need not be a sufficient state

Premultiplying the VECM by $(1,-1)$ yields a range-change equation involving separate lagged high and low changes. It collapses to lagged $\Delta R$ alone only if the row differences of each $\Gamma_i$ have the required equal-and-opposite structure. Cointegration does not impose that restriction.

A clear reconstruction is $\Delta R_t=(1,-1)\mu+\sum_i(1,-1)\Gamma_i\Delta X_{t-i}+(\alpha_H-\alpha_L)R_{t-1}+\cdots$. Knowing $R_{t-i}$ does not generally recover the two coordinates of $X_{t-i}$. Hence a univariate range model can discard useful information even though range is stationary. This algebra is the paper's principal modeling insight; it does not prove that every empirically chosen VECM must forecast better than every nonlinear range model.

## Price-information augmentation

Equation (5) adds lagged changes in opens/closes and lagged $CO$:

$
\Delta X_t=\mu+\sum_i\Gamma_i\Delta X_{t-i}+\alpha R_{t-1}
+\sum_{i=1}^{q}\Lambda_i(\Delta O_{t-i},\Delta C_{t-i})'
+\sum_{i=1}^{r}\theta_iCO_{t-i}+\varepsilon_t.
$

The chosen open/close lags are four for Dow and three for NASDAQ/S&P; the candle term has one lag in the reported tables. The article selects these additional orders through coefficient significance, not a fully specified fixed search grid or held-out selection procedure. All inputs in this version are lagged, so an end-of-day forecast for the next session is conceptually possible, subject to re-estimation timing.

Adjusted $R^2$ rises to Dow 0.376/0.404, NASDAQ 0.457/0.477 and S&P 0.481/0.489. The source highlights NASDAQ-low fit increasing from about 7.87% to 47.67%, and S&P-low from about 17.59% to 48.91%. These are in-sample comparisons with more predictors. They are not net economic returns or calibrated OOS forecast improvements.

There is an important sign inconsistency between the prose and tables. The discussion broadly says the added price-variable coefficients are positive, but $CO_{t-1}$ is **negative** in both equations for all three indices. For example, Table 5 gives Dow −0.457/−0.406, NASDAQ −0.594/−0.816 and S&P −0.501/−0.415. These conditional effects coexist with positive coefficients on lagged open/close changes; they should not be collapsed into a claim that every bullish candle predicts a higher future extreme.

## Volume-only and combined specifications

Equation (6) adds detrended volume at $t$ and $t-1$ to the baseline. Current volume is positively associated with the change in highs and negatively with the change in lows; lagged volume generally reverses those effects. A high-volume session therefore tends to have a wider range in this conditional regression. The increment in adjusted fit is modest compared with opening/closing information.

For example, Table 6's S&P current-volume coefficients are +0.002 for highs (t=3.327) and −0.008 for lows (t=−9.947); lagged coefficients are −0.003 and +0.004. Because $V_t$ is the **completed day's** volume, this is an explanatory relationship. Treating it as known at yesterday's close would leak future data. Calling volume exogenous by convention does not establish causal exogeneity against the day's price innovations.

Equation (7) combines price and volume terms. Its adjusted $R^2$s are:

| Index | High equation | Low equation |
|---|---:|---:|
| Dow | 0.390 | 0.412 |
| NASDAQ | 0.476 | 0.479 |
| S&P | 0.485 | 0.507 |

The complete combined coefficient tables are on pp. 13–15. The source reports all residual Q-statistics insignificant. A large fit change from basic to price-augmented models and a much smaller change from price-augmented to combined models supports the conclusion that lagged price information dominates volume's incremental explanatory contribution in these specifications.

To make the numerical design concrete, Table 7's S&P high equation has lagged-high coefficients $(−0.891,−0.686,−0.493,−0.258,−0.133,−0.120,−0.086)$ and lagged-low coefficients $(0.063,0.081,0.121,0.187,0.139,0.096,0.088)$. Its open-change coefficients are $(0.374,0.320,0.222)$, close-change coefficients $(0.384,0.261,0.121)$, $CO$ coefficient −0.477, range coefficient −0.041, current/lagged volume +0.004/−0.004 and rounded intercept 0.001.

The corresponding low equation has lagged-high coefficients $(0.033,0.023,0.147,0.358,0.383,0.344,0.251)$, lagged-low coefficients $(−0.847,−0.711,−0.527,−0.393,−0.382,−0.345,−0.267)$, open-change coefficients $(0.273,0.310,0.231)$, close-change coefficients $(0.570,0.503,0.221)$, $CO$ −0.437, range +0.180, current/lagged volume −0.007/+0.003 and intercept about −0.002. These rounded published values are suitable for a transcription check; raw data and unrounded coefficients are needed for exact fitted-value reproduction.

For S&P, the combined range coefficient is not conventionally significant in the high equation (t=−1.853) but is in the low equation (t=7.006). Thus the common-trend restriction does not require both sides to correct equally or both correction coefficients to be individually significant.

## Generalized impulse responses

The article uses Pesaran–Shin responses, which accommodate correlated reduced-form innovations without a Cholesky ordering. Let the level-VAR moving-average coefficients be $B_h$ and innovation covariance $\Sigma$. For a **unit** innovation in coordinate $j$, source equation (8) is

$
G_j(h)=B_h\Sigma e_j/\Sigma_{jj}.
$

For a one-standard-deviation innovation the denominator becomes $\sqrt{\Sigma_{jj}}$ instead. These normalizations must not be mixed. The figure reports normalized unit shocks. The $B_h$ matrices follow the level VAR recursion with $B_0=I$ and zero negative-horizon coefficients. Responses of **changes** use the difference of adjacent level responses; the plotted high/low-change responses should not be interpreted as permanent price-level responses.

In the baseline, one-day responses are positive and cross effects can exceed own effects; adding opening/closing information turns the one-day responses negative and generally increases their absolute magnitude. Volume alone changes the pattern relatively little. Effects on changes die quickly. The first plotted impact is at horizontal coordinate one, and footnote 9 says coordinate two is the one-day lagged response.

These are model-dependent reduced-form responses. Their invariance to variable ordering is useful, but it does not make them uniquely identified economic demand/supply shocks. The augmented equations condition on extra variables; the article does not construct a full structural system for their joint shocks. No confidence bands or structural identifying restrictions are reported for the displayed responses.

## What remains untested

The study does not supply a walk-forward forecast exercise, trading strategy, transaction costs, a volatility-forecast loss comparison, or an option-pricing validation. A footnote points to a separate companion forecasting study; its results are not reproduced in this file. It would be incorrect to turn that citation into a numerical OOS claim here.

An unconstrained linear forecast can also violate economic support—for example, predict a high below a low or a negative log range. The article does not impose a positive-range parameterization, intraday path model or ordering constraint. Forecasting expected extrema alone does not determine the full path distribution required to price a barrier or lookback option. Likewise, inferring conditional variance from range requires assumptions such as those behind Parkinson-type estimators; the VECM itself is not a complete volatility model.

Exact re-estimation needs the original aligned data, log conventions, volume trend fit, lag-selection diagnostics, cointegration deterministic-term choices, estimation sample and covariance/standard-error conventions. Standard residual serial-correlation checks do not resolve heteroskedasticity, structural breaks or the endogeneity of contemporaneous volume. The paper provides coefficient/t-statistic tables but does not fully document robust-inference settings or data cleaning.

## Practical takeaway

The useful research direction is to retain separate high/low histories and other point-in-time price information when modeling range dynamics, rather than assume range alone is sufficient. Reproduce the lagged-price model separately from the contemporaneous-volume model, keep in-sample explanatory fit distinct from forecast performance, and enforce admissible extrema before using predictions in pricing or execution. The source supports a complementary empirical representation of daily price extremes; it does not establish a ready-to-trade strategy or a complete arbitrage-free intraday price process.
