# Why so Glum? The Meese-Rogoff Methodology Meets the Stock Market

Robert P. Flood and Andrew K. Rose, February 12, 2008 manuscript. [Source PDF](<../../Finance/RandomWalk_FloodRose_2008.pdf>). The supplied 34-page document includes data definitions, extensive robustness tables, endnotes, and reproductions of the original Meese-Rogoff exchange-rate results. Page references below use printed manuscript pagination; PDF page numbers are one higher.

## Why this matters

Failure to beat a no-change exchange-rate forecast is often interpreted as unusually bad news for exchange-rate economics. Flood and Rose ask whether the same demanding test also defeats familiar stock-market valuation models. They transport the Meese-Rogoff experiment to four aggregate equity indices and find that a random walk usually beats estimated dividend- and earnings-based price equations, even when those equations receive realized future fundamentals.

The contribution is an empirical counterexample to a particular interpretation of forecasting failure. It does not establish that fundamentals are irrelevant, that exchange rates and equities share a structural model, or that all stock forecasts are useless. It shows that this methodology can make economically familiar equity valuation relationships look poor too. The distinction between a valid present-value relationship and a reliable estimated forecasting equation is central.

The experiment is deliberately infeasible as a trading strategy: future dividends, earnings, and sometimes several subsequent years of their growth are supplied to the forecasting model. Consequently, its results are neither real-time forecasts nor implementable portfolio returns. The relevant object is the accuracy of estimated log price levels relative to a no-change forecast.

## Valuation argument and estimated models

Let $P_t$ be the stock index, $D_t$ dividends, $N_t$ earnings, and $\rho$ a constant discount factor. The starting present-value expression is

$
P_t=\sum_{j=1}^{\infty}\rho^j E_t[D_{t+j}].
$

If expected dividends grow at a constant proportional rate $g_t$, the geometric sum is

$
P_t=\frac{\rho D_t(1+g_t)}{1-\rho(1+g_t)},\qquad \rho(1+g_t)<1.
$

The convergence condition matters: plugging arbitrary realized growth into a perpetuity need not produce a finite positive valuation. The paper also motivates an earnings present value and a weighted combination of dividend- and earnings-based valuations. Interpreting the present value of raw accounting earnings as equal to the present value of dividends requires additional treatment of retained earnings and reinvestment. It should be understood as the paper's simplifying valuation motivation rather than a general accounting identity.

The empirical equations relax the theoretical restrictions. Using lower-case letters for logs, their composite specification has the form

$
p_t=\beta_0+\beta_D d_t+\beta_{gD}\log(1+g^D_t)+\beta_N n_t+\beta_{gN}\log(1+g^N_t)+\beta_i\log(1+i_t/100)+u_t.
$

The dividend-only Gordon specification drops the earnings variables and interest-rate term. The earnings-only version drops dividends and the interest-rate term. The composite includes both sets and the interest-rate term, with coefficients estimated freely. The default estimator is OLS.

These equations are reduced-form valuation regressions, not exact algebraic transformations of the perpetuity formula. Endnote 4 explicitly acknowledges that equation (8) is not a strict log-linearization of equation (7). The interest-rate augmentation further generalizes the original motivation. A replication should therefore estimate the specified regressions rather than impose coefficients that seem to follow from a separate log-linear present-value derivation.

Default expected-growth proxies use realized three-year forward growth. The data appendix describes annualized logarithmic changes, such as $[\log D_{t+36}-\log D_t]/3$. Elsewhere these quantities are called $g_t$ and enter $\log(1+g_t)$. This leaves an implementation ambiguity between a log-growth measure and a simple proportional growth measure transformed again. The source provides no code resolving that distinction. A faithful replication should retain both versions as an explicit sensitivity check, rather than silently select one and call it exact reproduction.

Alternative proxies are one-year backward, three-year backward, and one-year forward growth. Backward growth removes one particular source of future information, but does not make the complete experiment real time: the fitted price equation is still evaluated using realized explanatory variables at the forecast target.

## Data and timing

The principal monthly sample runs from March 1973 through June 1981, matching the original exchange-rate experiment's historical setting. The four stock indices are Germany's CDAX, Japan's Nikkei 225, the UK's FTSE All Share, and the US S&P 500. Prices are nominal and expressed in each country's own currency; this is not a common-currency international allocation experiment.

Index prices come from Datastream and Global Financial Data, with the US series from Shiller. Dividends and earnings are reconstructed from price-dividend and price-earnings information:

$
D_t=P_t(D_t/P_t),\qquad N_t=P_t/(P_t/N_t).
$

The ratios are based on trailing accounting flows, with lower-frequency reporting and updating. This creates a potentially consequential alignment problem: a monthly price combined with an infrequently updated ratio need not represent a contemporaneously observed monthly cash flow. The German ratio and price series do not match indices exactly; the other countries' definitions are better aligned. These are measurement limitations, not economically exogenous predictors independent of prices.

The short rate is a one-month Euro rate from BIS/JDBA for Germany, the UK, and the US; Japan uses the IFS call-money rate, series 60b. The empirical interest regressor uses the reported percentage rate divided by 100 inside the logarithm. The series are not inflation-adjusted or seasonally adjusted in the baseline. Prices are not dividend-reinvested total-return indices.

Initial estimation uses observations through November 1976. At each subsequent monthly origin, the sample expands by one observation and parameters are reestimated. Forecasts are retained only where the target falls within the evaluation endpoint, June 1981. The paper discusses horizons of one, three, six, and twelve months across the text and appendices, while the principal tables display one, six, and twelve months. Appendix II also reports twenty-four-month results and further horizons in a parameter-grid exercise.

For horizon $h$, the random-walk forecast is $\widehat p_{t+h|t}=p_t$. The structural alternative inserts actual future explanatory variables into the regression estimated at origin $t$:

$
\widehat p_{t+h|t}^{\mathrm{oracle}}=\widehat\beta_{0,t}+\widehat\beta_t'x_{t+h}.
$

If $x_{t+h}$ contains three-year forward growth, that input can require dividends or earnings through $t+h+36$. The underlying data needed for replication therefore extend beyond the last stock-price evaluation date. A dataset ending in June 1981 is insufficient even though the reported target-price sample ends then.

The comparison also includes a long univariate autoregression and a VAR in log prices, log dividends, and log earnings. The univariate maximum lag is based on $T/\log T$; integer rounding is not specified. VAR lags are two for Germany and Japan, three for the UK, and four for the US. Endnote 8 states that these lag choices use the full March 1973–June 1981 sample. Recursive coefficient estimation thus does not remove all future information from model selection. The VAR should be implemented as its own multivariate dynamic forecast, not presumed identical to the oracle-regression exercise without further specification.

## Loss functions and interpretation

The reported losses are mean error, mean absolute error, and root mean squared error, expressed in percentage terms. With log-price error $e_{t,h}=\widehat p_{t+h|t}-p_{t+h}$, the corresponding calculations are

$
\operatorname{MAE}_h=100\frac{1}{T_h}\sum_t|e_{t,h}|,\qquad
\operatorname{RMSE}_h=100\sqrt{\frac{1}{T_h}\sum_t e_{t,h}^2}.
$

These are scaled log errors, approximately percentage price errors, not percentage-point portfolio returns. Mean error permits cancellation between positive and negative misses, so a small mean error need not imply useful forecasts. Absolute and squared losses answer different questions and occasionally select different winners.

Multi-month targets overlap. Forecast-error sequences are therefore dependent even if monthly innovations are independent. The authors explicitly do not conduct a formal Diebold-Mariano comparison. The tables provide descriptive point estimates, not confidence intervals or a statistically established equality of predictive accuracy. An independent replication adding inference would need to specify overlap-appropriate covariance estimates or resampling; such an addition would be the replicator's extension.

## Principal results

Table 1 provides the cleanest baseline comparison. Entries below are RMSEs in percentage terms; all structural models use three-year forward growth.

| Country | Horizon, months | Random walk | Long AR | VAR | Earnings | Dividends | Composite |
|---|---:|---:|---:|---:|---:|---:|---:|
| Germany | 1 | 2.68 | 2.86 | 3.09 | 8.05 | 6.59 | 5.30 |
| Germany | 6 | 6.13 | 8.41 | 10.86 | 10.45 | 13.65 | 8.36 |
| Germany | 12 | 8.65 | 9.11 | 19.31 | 12.97 | 24.24 | 12.41 |
| Japan | 1 | 2.70 | 2.75 | 3.53 | 16.93 | 11.27 | 9.99 |
| Japan | 6 | 6.03 | 6.09 | 13.18 | 21.84 | 14.98 | 14.23 |
| Japan | 12 | 10.93 | 8.19 | 24.44 | 27.85 | 20.03 | 19.03 |
| UK | 1 | 5.51 | 5.85 | 5.59 | 27.44 | 15.16 | 13.49 |
| UK | 6 | 12.95 | 22.20 | 12.96 | 41.60 | 20.05 | 19.13 |
| UK | 12 | 18.09 | 37.02 | 19.31 | 58.12 | 21.94 | 24.68 |
| US | 1 | 4.14 | 4.06 | 4.64 | 12.53 | 10.43 | 13.26 |
| US | 6 | 8.68 | 10.40 | 10.25 | 17.18 | 14.01 | 25.11 |
| US | 12 | 12.59 | 15.32 | 14.80 | 24.32 | 18.71 | 40.73 |

Every displayed earnings, dividend, and composite specification loses to the random walk. Some differences are large: the US composite twelve-month RMSE is 40.73 against 12.59; the UK's earnings model is 58.12 against 18.09. The advantage is not literally universal across models: Japan's long AR wins at twelve months, and the US AR wins narrowly at one month.

A percentage-comparison sentence in the discussion should be handled carefully. Germany's twelve-month random-walk error, 8.65, is about one-third below the earnings model's 12.97. Equivalently, the earnings model is about 50% above the random walk. These are different denominators; saying the random walk is 50% lower would overstate the improvement.

Table 2 broadly agrees under absolute loss, but adds exceptions among the time-series alternatives. Germany's twelve-month MAE is 7.61 for the random walk and 7.22 for the AR. Japan's six-month values are 5.22 and 4.84; twelve-month values are 10.19 and 6.05. At one month in the UK, the VAR's 4.22 beats the random walk's 4.51. Thus the evidence supports broad random-walk competitiveness, not a theorem that no other forecast ever wins.

The twenty-four-month appendix makes the horizon qualification more substantial. Random-walk versus AR RMSEs are 10.19 versus 5.28 in Germany, 21.74 versus 11.59 in Japan, 26.82 versus 25.91 in the UK, and 19.73 versus 16.22 in the US. A claim that the no-change forecast dominates all time-series alternatives at every horizon would contradict these results.

## What the robustness exercises establish

Changing the expected-growth proxy generally leaves the central conclusion intact but produces identifiable successes. With one-year backward growth, Germany's earnings RMSE at twelve months is 8.36 against 8.65 for the random walk, and 9.52 against 10.19 at twenty-four months. The UK's dividend model using that proxy gives 17.96 against 18.09 at twelve months and 24.55 against 26.82 at twenty-four months. The US dividend model using three-year backward growth gives 13.79 against 19.73 at twenty-four months. These are actual qualifications, not reasons to erase the much larger set of failures.

Adding drift to the random walk can help or hurt. At twelve months, drift changes Germany's RMSE from 8.65 to 8.35 and Japan's from 10.93 to 8.08, but worsens the UK's from 18.09 to 18.24 and the US's from 12.59 to 12.94. Estimating an additional parameter is not uniformly beneficial.

Starting the forecast exercise in November 1978 materially changes some outcomes (Appendix II, Table 5a). At twelve months in Germany, the random walk, earnings, dividends, and composite RMSEs are respectively 6.70, 6.31, 5.00, and 7.81. At twenty-four months they are 6.92, 5.94, 3.90, and 6.76. In the UK, the twelve-month dividend and composite errors, 16.13 and 11.88, beat 17.52; at twenty-four months the corresponding values are 9.26 and 11.19 against 24.11. But the longest-horizon later-start evaluation contains only eight forecasts, as the endnotes emphasize. These overlapping observations cannot support strong claims of stable long-horizon superiority.

Ending the exercise earlier, in November 1980, broadly preserves the random walk's advantage. Extending forecast targets to March 1989–December 2001 also leaves the structural models behind at the main horizons. For example, with estimation beginning in March 1973, the US twelve-month errors are 17.28 for the random walk, 39.93 for earnings, 47.42 for dividends, and 31.72 for the composite. Beginning estimation in January 1980 changes the three structural errors to 41.17, 32.34, and 31.25, still worse than 17.28. An exception is Germany's twenty-four-month dividend forecast under the shorter estimation history: 26.20 against 29.96.

Estimator changes do not uniformly rescue the models. Prais-Winsten GLS with AR(1) disturbances does, however, produce German twelve-month dividend and composite RMSEs of 7.59 and 7.71 against the random walk's 8.65. The UK's dividend GLS error is 17.65 against 18.09 at twelve months, and 19.97 against 26.82 at twenty-four months. The IV exercise uses twelve-month lagged levels as instruments and a one-year forward growth measure; some resulting forecasts are extremely unstable. The source does not provide instrument-strength diagnostics sufficient to establish why. Least absolute deviations and seasonal-dummy variants are also tabulated, with no broad reversal of the headline comparison.

Finally, Table 7 searches a 49-point parameter grid: two coefficients each range from 0.7 to 1.3 in steps of 0.1. Horizons are 1, 3, 6, 12, 18, 24, 30, and 36 months. The table reports the earliest horizon where specified fractions of grid points beat the random walk. For UK dividends, at least 25% of grid points improve RMSE by six months and at least 50% by twelve months. German dividends never achieve the listed improvements. US dividends first show some improvement at eighteen months; Japanese dividends improve MAE only at thirty-six months for the smallest threshold, without a corresponding RMSE success.

This search asks whether favorable fixed coefficients exist in a region. It does not supply an ex ante rule for choosing them. Intercept treatment and normalization are not documented fully enough to reproduce the grid from the table alone. Selecting the best coefficients after seeing the forecast losses would be an additional look-ahead step.

## Reimplementation and limits

A reproducible implementation should preserve country-specific nominal levels, rebuild earnings and dividends with the same accounting-ratio timing, and maintain an explicit table of origin, estimation endpoint, target, growth-proxy endpoint, and available observations. That table is essential for distinguishing recursive parameter estimation from the intentional future-information inputs. It should run the default oracle exercise separately from a genuinely feasible forecasting experiment.

The source reports model families, broad sample definitions, country lag choices, loss functions, and many numerical checks. It does not provide a complete machine-readable vintage dataset, a forecast-by-forecast output file, exact handling of every ratio update, all intercept conventions, the AR lag-rounding rule, or code resolving the growth transformation. Those are remaining replication inputs. Any implementation that makes choices for them should label the choices and report their sensitivity.

The paper's graphs show the historical index, dividend, and earnings paths. They provide context for the severe mid-1970s movements and subsequent recoveries, not an independent estimate of structural causation. Appendix III reproduces Meese-Rogoff currency tables for comparison; those are background evidence rather than additional original equity forecasts.

The practical implication is methodological. A sound valuation motivation, access to realized future fundamentals, and statistically estimated coefficients do not automatically yield smaller out-of-sample price errors than persistence. Conversely, losing this contest does not by itself identify which theoretical ingredient is wrong. Estimation error, measurement alignment, changing discount rates, and restrictive reduced forms remain different explanations. This study does not quantify their separate contributions, test trading profitability, or establish a universal impossibility of return prediction.
