# Earnings and Expected Returns

Owen Lamont, *Journal of Finance* 53(5), October 1998, 1563–1587. [Source PDF](<../../Finance/StockReturn_Lamont_2002.pdf>), 25 pages including data and VAR appendices. The filename's 2002 suffix is not the paper's publication year. This note covers the supplied 1998 article and its historical forecasts, not a current market forecast. Printed-page/table pointers are used below.

## Why this matters

Using earnings to scale price silently constrains two variables that can carry different information. Lamont finds that high prices and high current earnings both forecast lower short-horizon aggregate excess returns in his postwar sample. Subtracting log price from log earnings can therefore cancel useful signals rather than simply remove noise. Dividends have the opposite sign, making dividend yield more effective in the univariate comparison.

The innovative component is to separate price, dividends and current earnings in predictive regressions and then distinguish short-horizon earnings/payout information from persistent price-related long-horizon forecasts. The article also reports a conspicuous forecasting miss in 1995. Its in-sample results should not be presented as a demonstrated profitable timing strategy.

## Data, units and availability

The core quarterly sample is 1947Q1–1994Q4, 192 observations before any specification-specific losses. Stock, corporate-bond and Treasury-bill return indices are from Ibbotson Associates. The stock benchmark is the S&P Composite, chosen because historical quarterly index earnings are available. Small-stock and AAA, BAA and low-grade corporate-bond portfolios provide additional dependent variables.

Quarterly excess return is the difference between log total stock return, including reinvested dividends, and log T-bill total return. Summing it over quarters gives a **cumulative log relative return**, not a simple stock-minus-bill percentage return. The article describes forecasts in percentage language, so an implementation must preserve that convention before exponentiating or comparing with simple-return data.

S&P's *Security Price Index Record* supplies price level, earnings and dividends. Define $p_t$ as log price, $d_t$ as log trailing-four-quarter dividends per share, and $e_t$ as log **one-quarter** earnings per share. Thus $d_t-e_t$ compares annualized dividend flow with one quarter's earnings; it is not literally the usual same-horizon annual accounting payout fraction. A constant factor of four only changes an intercept, but substituting trailing-four-quarter earnings changes dynamics and the research question.

The normalizer is $n_t=e5_t=\log[(\sum_{j=0}^{19}EPS_{t-j})/5]$, the log of five-year average **annual** nominal earnings. Average earnings in levels first, then take the log; an average of log earnings is different. Predictors are $d-p$, $e-p$, $d-e$, or the separate scaled levels $p-n,d-n,e-n$.

The relative bill rate RREL subtracts a backward 12-month mean from the end-month annualized bill return/rate observation, sampled at quarter end. Appendix A constructs the monthly annualized quantity from the T-bill total-return index and uses preceding months $t-12$ through $t-1$ for the mean. The exact index timestamp convention and whether the period's earnings were publicly available at the stated quarter end need to be established before treating the historical regressions as implementable real-time signals. The paper does not provide an earnings-release lag/vintage protocol.

For cointegration Tables II–III, earnings/dividends are rescaled with the ratio of the total-return index to the price-only index so all three levels share compatible units. Ratios cancel this adjustment, but level tests do not. The appendix explicitly documents it; omitting it would change the tested common-trend relation.

## Economic framework and testable restrictions

The Campbell–Shiller loglinear accounting identity decomposes price into discounted expected dividends and expected future returns. Lamont uses it to distinguish a permanent cash-flow component from stationary discount-rate variation. It is an interpretation framework, not a fully estimated structural equilibrium model, and coefficients on noisy proxies need not equal their accounting-identity values.

Scaling both price and a proxy for permanent value by a common variable can make the terms stationary without forcing dividends or earnings to be harmless denominators. The relevant empirical question is whether they add information conditional on scaled price. Expected-return variation can be rational risk-premium variation or another source of predictability; a regression alone does not uniquely identify its economic cause.

Table II finds mixed bivariate unit-root evidence for price/dividend/earnings ratios. Known-vector Horvath–Watson tests give stronger support, especially jointly. Table III's first-order error-correction system includes lagged changes and $(d-p,d-e)$. The reported joint statistic is 55.64, above the cited 1% critical value 25.35. The paper uses this evidence to treat the ratios as stationary, while their persistence remains high: Table I reports autocorrelations about 0.95 for dividend yield, 0.96 for scaled price, 0.98 for scaled dividends and 0.68 for scaled current earnings/payout.

Failure of a low-power univariate test and rejection in a more structured multivariate test are not contradictory. Still, persistence and a relatively short quarterly sample make predictive inference sensitive to specification and finite-sample bias. The article does not provide a modern rolling-vintage bootstrap contest against all candidate predictors.

## Quarterly forecasting experiment

Table IV first estimates OLS regressions for next-quarter log excess stock returns. Dividend yield alone has coefficient 0.064 (standard error 0.020) and $R^2=0.05$. Earnings yield alone has coefficient 0.012 (0.015) and approximately zero explanatory power. The difference partly reflects using unsmoothed quarterly earnings deliberately rather than the more conventional annual total.

Putting both yields into one regression changes the interpretation: the dividend-yield coefficient becomes 0.194 (0.038), and earnings-yield coefficient −0.112 (0.028), with $R^2=0.13$. This is exactly re-expressible as dividend yield coefficient 0.083 and payout coefficient 0.112, up to rounding, because

$
a(d-p)+b(e-p)=(a+b)(d-p)-b(d-e).
$

This identity is a useful transcription check and shows why the payout result is not an unrelated third discovery. Payout alone has coefficient 0.083 (0.028) and $R^2=0.04$.

The benchmark augmented regression is

$
rx_{t+1}=0.209+0.066rx_t-0.892RREL_t+0.078(d_t-p_t)+0.086(d_t-e_t)+u_{t+1},
$

with OLS standard errors 0.062, 0.069, 0.465, 0.020 and 0.030 respectively. Its $R^2$ is 0.15. The current-quarter predictors forecast the next quarter; the lagged dependent variable is not next-quarter realized return. Coefficients use log/decimal units, so a 0.1 log-point payout change corresponds to about 0.86 percentage point in predicted quarterly log excess return holding other terms fixed.

Table V relaxes the implicit coefficient restriction by entering $p-n,d-n,e-n$ separately, retaining lagged return and RREL. The five-year-normalized coefficients are −0.078 (0.020), +0.166 (0.056) and −0.085 (0.032), with the same $R^2=0.15$. The dividend coefficient is close to the negative sum of price and earnings coefficients. Thus the parsimonious yield/payout form loses little relative to the unconstrained version in this sample.

The negative earnings coefficient is conditional. It does not say that an individual firm's earnings announcement lowers its stock price, nor that high earnings imply negative contemporaneous returns. Lamont interprets current aggregate earnings as a business-cycle proxy: high earnings accompany good conditions and low required premia, whereas recessions have depressed earnings and high expected returns. Dividends are interpreted as smoother information about permanent cash-flow value. Those mechanisms are plausible interpretations, not separately identified causal experiments.

## Robustness and other assets

The article adds lagged payout variables to test the use of annual instead of current-quarter earnings; those extra terms are insignificant and do not materially change the current-payout coefficient. Seasonal indicators are also insignificant, and starting in 1952 rather than 1947 changes little except the relative-rate significance. One lag is favored for the main predictive regression.

Alternative normalizers are ten-year inflation-adjusted earnings, book value per share and four-quarter sales. The latter two use S&P Industrials predictors because of data availability, while the dependent return remains the S&P Composite. The sales specification begins in 1964Q1. Across these versions price and earnings remain negative and dividends positive, with $R^2$ about 0.13–0.15. These are meaningful specification checks but do not make all accounting normalizers equivalent in all periods.

Table VI adds a Treasury term spread and BAA-minus-AAA yield spread. They leave stock dividend/payout coefficients broadly intact. For small stocks the payout coefficients are positive but less precisely estimated. For corporate bonds, the added interest-rate spreads improve fit and strengthen payout information. In the low-grade-bond regression with both spreads, payout coefficient is 0.071 (0.018), dividend yield 0.043 (0.012), term spread 1.085 (0.284), default spread 2.172 (0.732), with $R^2=0.19$. AAA and BAA versions also have positive payout coefficients around 0.040 (0.016).

This cross-asset evidence is consistent with a common discount-rate/business-cycle component, but it does not exclude omitted common variables or establish a structural pricing kernel. The paper reports OLS uncertainty for these quarterly tables, not a transaction-cost-adjusted asset-allocation backtest.

## VAR construction and long-horizon reproduction

Table VII estimates a first-order system in demeaned $Z_t=(rx_t,RREL_t,d_t-p_t,d_t-e_t)'$:

$
Z_{t+1}=AZ_t+u_{t+1},\qquad E_t[Z_{t+j}]=A^jZ_t.
$

The reported coefficient rows, excluding constants, are

$
A=\begin{pmatrix}
0.066&-0.892&0.078&0.086\\
0.011&0.191&-0.007&-0.015\\
-0.021&0.921&0.941&-0.119\\
-0.051&-1.900&-0.018&0.639
\end{pmatrix}.
$

These are rounded published estimates. The intercept version has constants 0.209, −0.010, −0.112 and 0.197. Use either explicit intercept recursion or demeaned recursion plus the unconditional means; mixing the two double-counts the intercept. The residual covariance matrix is required for prediction-error variances and is not printed in full, preventing exact reproduction of all table statistics from coefficients alone.

For $k$-quarter cumulative log excess return, the forecast is $k\bar{rx}+e_1'\sum_{j=1}^{k}A^jZ_t$. Let $V=\operatorname{Cov}(u)$ and $C(j)=\operatorname{Cov}(Z_t,Z_{t-j})$. Appendix B gives unconditional cumulative-state variance

$
V_k=kC(0)+\sum_{j=1}^{k-1}(k-j)[C(j)+C(j)'].
$

Defining $B_j=\sum_{h=0}^{j-1}A^h$, innovation variance is $W_k=\sum_{j=1}^{k}B_jVB_j'$, and model-implied predictive fit is

$
R^2(k)=1-\frac{e_1'W_ke_1}{e_1'V_ke_1}.
$

Finite sums avoid numerical problems when $I-A$ is nearly singular; the source writes the equivalent $(I-A)^{-1}(I-A^j)$ form. These are **VAR-implied** long-horizon statistics, not direct independent nonoverlapping-sample regressions. Estimation of highly persistent dynamics affects their uncertainty.

The VAR uses GMM-based heteroskedasticity-consistent inference following Hodrick, with numerical derivatives. The weighting construction assumes residuals uncorrelated but allows variance-shock correlation over two quarterly lags. These standard errors differ from the OLS ones in earlier tables. Appendix C compares a second-order system; its implied $R^2$ pattern is similar, motivating the first-order presentation despite individual information criteria sometimes selecting more lags.

## Numerical long-horizon results and attribution

For the yield/payout VAR, implied $R^2$ at 1, 2, 3, 5 and 10 years is 0.30, 0.41, 0.51, 0.63 and 0.66. The separate scaled-level VAR gives 0.27, 0.38, 0.47, 0.55 and 0.50, with standard errors ranging roughly 0.07–0.14. The difference across specifications is itself relevant uncertainty, not a contradiction to hide.

Removing current dividends or earnings lowers one-year fit in the scaled-level system from 0.27 to about 0.21 but leaves five-year fit near 0.54 versus 0.55. Removing scaled price lowers it to about 0.08 at one year and 0.04 at five years. This is the basis for the conclusion that earnings and dividends add chiefly short-horizon information, while persistent scaled price dominates long-horizon forecasts **within these systems**.

The source does not claim that future earnings/dividend changes are economically irrelevant to realized prices. Nor does it show that any arbitrary normalization is harmless. The result concerns the incremental forecasting contribution of current variables given the model's state and scaling choices. Replacing net payouts, accounting conventions or the asset universe would require a new test.

## The 1994 forecasts and observed failure

Using end-1994 inputs, the dividend-yield-only quarterly regression predicts −0.4% next-quarter log excess return, earnings-yield-only +1.5%, and both-yield regression −3.7%. The benchmark augmented version predicts −4.0%, with estimation standard error 1.1 percentage points and total forecast standard error 7.1 points. Parameter uncertainty and realized-return uncertainty are separate objects.

At longer horizons, Table VII predicts cumulative log excess returns −0.10, −0.10, −0.08, −0.01 and +0.22 over 1, 2, 3, 5 and 10 years beginning in 1995. Table VIII gives −0.09, −0.08, −0.04, +0.06 and +0.34. Five-year sample-average excess return is reported about 0.33. These are horizon totals, not annualized forecasts; the difference between −0.01 and +0.06 shows nontrivial model sensitivity even though both are low relative to the sample mean.

The actual one-year 1995 excess return was about +26%, against the scaled-level system's −9% prediction. The article reports a total-forecast interval of roughly −37% to +19%, so the realized value was outside it. That acknowledged miss is an important qualification: statistically significant low expected returns can coexist with a large positive realization, and this example does not demonstrate reliable market timing.

The article's title is about expected returns, not a guarantee about realized outcomes. It provides no rolling investment strategy, turnover, financing, taxes, leverage constraints or net performance metrics. One published end-sample forecast and its miss are not a comprehensive out-of-sample model tournament.

## Reproduction limits and takeaways

Reproduction requires historical index series and accounting definitions, adjusted total-return units for level tests, publication/vintage timing for EPS, exact T-bill timestamps, the trailing-average construction and the residual covariance/GMM implementation. The source is unusually explicit about transformations and VAR formulas but does not release a complete point-in-time panel or all unrounded matrices. Persistent predictors, finite-sample uncertainty, overlapping long-horizon returns and payout-policy shifts remain risks.

The main lesson is methodological: unpack a ratio before interpreting it as one economic signal. Earnings yield can perform poorly because its numerator and denominator contain offsetting conditional information, while payout can proxy short-run risk-premium conditions. Long-horizon price-based fit and short-horizon earnings information are different findings, and neither should be promoted into a current trading recommendation without new data and genuinely held-out validation.
