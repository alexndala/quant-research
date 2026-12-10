# Is There an Intertemporal Relation between Downside Risk and Expected Returns?

Turan G. Bali, K. Ozgur Demirtas, and Haim Levy. The library PDF is the 37-page SSRN manuscript, with printed manuscript p. 1 on PDF page 2. The article appeared in the *Journal of Financial and Quantitative Analysis* 44(4), August 2009, pp. 883–909. The results and page locators here follow the manuscript. [Library PDF](../../Finance/Is%20there%20an%20Intertemporal%20Relation%20between%20Downside%20Risk.pdf), [published article](https://doi.org/10.1017/S0022109009990159).

## Why this matters

The historical magnitude of a market's worst daily loss can contain information about its next month's return beyond what is in its realized variance. For the value-weighted U.S. stock market from 1962 to 2005, the authors find a positive slope on the magnitude of the worst daily return over each of six trailing windows. The two-month measure has a slope of 0.468 with a Newey–West $t$-statistic of 3.84 after controlling for lagged return, a crash dummy and four macro predictors. Its slope rises to 0.824 and remains significant when a same-window realized-variance measure enters the regression. The experiment compares tail shape with broad dispersion using the same daily data and the same future monthly return. (Tables 2 and 12, manuscript pp. 26 and 36.)

The predictor is a trailing daily order statistic. It can reprice after a very large daily loss and then remain high until that loss ages out. A forecast of the monthly equity premium based on that signal is distinct from a forecast of the probability or size of a monthly crash. Because the comparison is in-sample and tail losses can coincide with changes in the business cycle, liquidity and valuations, the result is evidence about conditional association in the studied markets and dates. Converting it into a market timing rule requires a dated forecast evaluation and a stated economic objective.

## Risk measures, timing, and samples

The primary series is the CRSP value-weighted NYSE/AMEX/Nasdaq index. The core analysis uses July 1962 through December 2005, or 522 monthly return observations before predictor windows and lags. Refit with the CRSP equal-weighted index and the NYSE/AMEX, NYSE, Nasdaq and S&P 500 indexes. The standalone Nasdaq sample starts in January 1973 and has 396 monthly observations. The historical extension begins in January 1926, with a shorter macro specification from July 1927. Construct the monthly excess return as the index return minus the one-month Treasury bill return. The manuscript uses the Kenneth French data library for the bill series and notes similar results using three-month yields in a prior exercise. (Manuscript pp. 11–13 and 19, Table 1.)

For a forecast formed at month-end $t$, choose $k\in\{1,2,3,4,5,6\}$ and end a trailing $21k$ trading-day window at that date. Let $r_{t,d}$ be the daily index return in that window. The economic predictor called nonparametric VaR is
$
V_{k,t}=-\min_{1\leq d\leq 21k}r_{t,d}.
$
The negative sign makes a more severe stock-market loss raise the regressor. The paper relates the order statistic to the empirical probability of one rank in the sample, $1/(21k)$, such as 4.76% at 21 days, 2.38% at 42 days and 0.95% at 105 days. Those are plotting positions. For independent continuous draws from a stable distribution $F$, $F(\min r)$ has the $\operatorname{Beta}(1,21k)$ distribution, so its mean is $1/(21k+1)$. Actual daily returns are dependent and their conditional distribution changes. Extending $k$ therefore changes the duration of memory and the effective quantile level together. Robustness across $k$ does not separately identify the best lookback and the best fixed tail probability. (Manuscript pp. 6 and 12–13.)

The authors' realized-variance proxy uses the same trailing returns,
$
S_{k,t}=\sum_{d=1}^{21k}r_{t,d}^2+
2\sum_{d=2}^{21k}r_{t,d}r_{t,d-1}.
$
The second term adjusts for first-order serial correlation, and the calculation uses uncentered daily returns. The paper uses a sum rather than dividing by the lookback length. At a fixed $k$, multiplying by a constant moves the slope and its standard error proportionally. For cross-window comparisons the level of $S_{k,t}$ is sensitive to that convention. The truncated autocovariance sum need not be nonnegative for every possible daily path. In a reproduction retain the published calculation, check how often it goes below zero and document any alternative variance positivity treatment separately. (Manuscript pp. 6 and 20–21, Eq. 1.)

The third construction estimates a location-scale skewed Student $t$ by likelihood in each daily window. Write $x=(r-\mu)/\sigma$, $\nu>2$, $|\lambda|<1$, and
$
c=\frac{\Gamma((\nu+1)/2)}{\sqrt{\pi(\nu-2)}\Gamma(\nu/2)},
\quad
a=4\lambda c\frac{\nu-2}{\nu-1},
\quad
b=\sqrt{1+3\lambda^2-a^2}.
$
The density in standardized units is
$
f(x)=bc\left[1+\frac{1}{\nu-2}
\left(\frac{bx+a}{1+\lambda\operatorname{sgn}(bx+a)}\right)^2\right]^{-(\nu+1)/2}.
$
Maximize $\sum_d[\log f((r_d-\mu)/\sigma)-\log\sigma]$ in each window, then solve $F(x_\phi)=\phi$ and set the positive-loss input to $-(\widehat\mu+\widehat\sigma x_\phi)$. Inverting the standardized density and then converting to return units is required. Eq. 3's density implies a normalizing term $-\tfrac12\log(\nu-2)$ per observation. The displayed likelihood in footnote 5 appears to print a different term. Implement the likelihood directly from the density. The conditional density allows the left and right tails to scale differently, reduces to a standardized symmetric $t$ at $\lambda=0$, and approaches a Gaussian there as $\nu$ diverges. With only 21 observations in the shortest window, this four-parameter estimation can be weak. Record bounds, starts, convergence, any default values, and the quantile used for each window. The manuscript gives the definition and likelihood but does not provide its optimization or failure-handling code. (Manuscript pp. 7–8 and 14, Eqs. 2–4 and Table 3.)

The alternative expected-shortfall and tail-risk tests use the past 100 trading days. Sort the daily returns from lowest to highest and take the three lowest for 2.5% or five for 5%, following footnote 16. For expected shortfall use their mean in loss units. For the empirical tail-risk proxy use the sum of their squared deviations from the mean of **all** 100 daily returns. This differs from Eq. 18's population conditional tail variance around the tail mean. A conditional variance centered on the tail, or an average over the tail instead of a sum, changes the quantity or scale. The regression coefficients are positive for both variants of expected shortfall, consistent with organizing the input as the magnitude of the average loss. (Manuscript pp. 17–18 and 32, Eqs. 17–18 and Table 8.)

## Economic mechanism

The paper motivates downside aversion by expanding expected utility around expected terminal wealth $\bar W$. For central moments $m_j=E[(W-\bar W)^j]$, the fourth-order approximation is
$
E[U(W)]\simeq U(\bar W)
+\frac{U''(\bar W)}{2}m_2
+\frac{U'''(\bar W)}{6}m_3
+\frac{U^{(4)}(\bar W)}{24}m_4.
$
Under the CARA and CRRA examples the even terms have negative coefficients and the third moment has a positive coefficient. A change that raises variance or the fourth central moment, or decreases the third, can make a payoff less desirable at unchanged mean. For the family of left-tail changes considered in the paper, such shifts also tend to increase the loss quantile. A compensating increase in expected return can support a positive downside-risk association. The expansion is local and depends on moment existence and the validity of truncating it. In particular, four moments do not order all tail quantiles, and two distributions with the same VaR can have very different bad-state payoffs. The utility argument motivates the sign and does not identify a universal equilibrium coefficient on the empirical minimum. (Manuscript pp. 9–11, Eqs. 7–15.)

## Predictive regressions

Use $R^e_{t+1}=\alpha+\beta V_{k,t}+\eta R^e_t+\gamma'X_t+\delta D_{t+1}+u_{t+1}$, with $D$ identifying the October 1987 realized-return observation. The variance comparison replaces $V$ by $S$, then includes both. Run OLS at monthly frequency and use six Newey–West lags. The four macro controls in $X_t$ are the monthly change in BAA-minus-AAA corporate yield spread, the monthly change in the ten-year Treasury yield minus one-month bill spread, the one-month bill yield less its trailing twelve-month moving average, and the aggregate dividend yield. The latter is constructed from CRSP index returns with and without dividends following the cited method. The manuscript reports that using levels of term and default spreads leaves the VaR coefficient broadly similar. It also reports qualitatively similar results after deleting the October 1987 observation. A known historical crash dummy is suitable for describing an in-sample fit. It has no usable value as a predictor of a future crash date. Treat the October rule as an outcome-date adjustment when reconstructing the published fit and check its timing against the tables. (Manuscript pp. 8 and 12–14, Table 2.)

The AR specification in Eq. 16 replaces lagged realized downside risk by its prediction. Fit
$
\widehat E_t[V_{k,t+1}]=\widehat a_k+\sum_{j=0}^{3}\widehat b_{k,j}V_{k,t-j}.
$
The authors found lag orders between three and five by AIC and Schwarz criteria and use four across windows. Results are similar for orders two through five. Table 1's AR(1) slopes increase from 0.286 at 21 days to 0.871 at 126 days. Some of this persistence is mechanically generated by overlapping order-statistic windows. The 126-day signal can retain the same worst date for several months. Its descriptive persistence therefore does not directly validate a separate forward-looking latent risk process. The paper's AR fit is a historical generated predictor. To emulate real-time operation, refit at each forecast date on past completed observations and reestimate the first-stage model in any sampling procedure targeting the joint result. (Manuscript pp. 12 and 15–16, Tables 1 and 6.)

## Magnitudes and robustness

| Window, months | Empirical VaR slope, with macros | Skewed-$t$ VaR slope, with macros | Conditional AR VaR slope, with macros |
|---|---:|---:|---:|
| 1 | 0.451 (2.01) | 0.399 (1.96) | 1.098 (2.53) |
| 2 | 0.468 (3.84) | 0.448 (3.63) | 0.733 (3.27) |
| 3 | 0.373 (3.48) | 0.374 (3.43) | 0.476 (3.44) |
| 4 | 0.351 (3.70) | 0.382 (3.70) | 0.453 (3.89) |
| 5 | 0.238 (2.42) | 0.252 (2.31) | 0.285 (2.51) |
| 6 | 0.200 (2.16) | 0.214 (2.07) | 0.239 (2.28) |

Parentheses show Newey–West $t$-statistics from Tables 2B, 3 and 6. The full macro specifications with nonparametric VaR have $R^2$ between 4.9% and 5.7%. Without macros the one-month coefficient is 0.498. The one-month VaR has mean 1.5% and time-series standard deviation 1.1%, so shifting it from one standard deviation below to one above the mean moves the fitted monthly equity premium by $0.498\times0.022\approx0.011$. That is a 1.10 percentage point change for a two-standard-deviation contrast. The 17.1% peak daily loss is the maximum of every window's VaR series, which explains why a few months can have very high leverage. Table 5 adds evidence that lagged VaR relates negatively to next month's sample skewness, even though lagged skewness itself is weak. This is a link to one property of the return distribution, without uniquely attributing the return slope to skewness. (Manuscript pp. 13–16, 25–29.)

The equal-weighted index has larger slopes and macro-controlled VaR $t$-statistics of 2.83 to 4.77, with $R^2$ from 9.8% to 10.9% in the full specifications. The paper argues that small stocks can contribute to the difference. The result is also present in large-stock benchmarks. For example the two-month coefficient for S&P 500 excess returns is 0.396 with $t=3.69$. The alternative indexes share constituents and many of the same market shocks, so their results are robustness checks rather than independent experiments. With the 1926–2005 headline sample, Table 9 reports VaR $t$-statistics of 2.45–3.43 without the macros and 1.82–2.81 in the controlled sample starting July 1927. The long-sample regression drops the term spread because the ten-year Treasury yield series used in the study begins in 1953. For tail-risk inputs built from three or five observations the full-control $t$-statistics are 1.97 and 1.96, with 2.23 and 2.01 for expected shortfall. (Manuscript pp. 15–19, Tables 4 and 7–9.)

The separate nonoverlapping horizon design matches a $k$-month lookback to a following $k$-month excess return, for $k=1,2,3,4,5,6,12$. The main horizon experiment differs from lengthening the signal window for a fixed one-month target. The one- through four-month VaR $t$-statistics are 2.00, 3.14, 2.82, and 2.04. At five, six, and twelve months they are 1.60, 0.50, and 0.58. The narrative in Section VI.D and the start of Table 10 identify the multi-month target, despite a residual one-month wording in the caption. The phase of disjoint intervals, aggregation convention and exact macro alignment are not completely specified. Report these choices, and any loss of sample size, if reproducing the long-horizon results. (Manuscript p. 19 and Table 10.)

When used by itself with macros, realized variance has $t=2.04$ at both three and four months and weaker results elsewhere. In a joint regression, the empirical VaR term keeps $t=2.10$–$3.49$ for the first five windows and $t=1.91$ at six months. The variance coefficients are negative. The manuscript's narrative describes them as insignificant, but Table 12 prints a one-month variance $t$ of −2.10 using empirical VaR and −2.07 using parametric VaR. Larger-window variance coefficients are weaker. This supports a conditional comparison in the fitted models and does not establish a stable negative price of variance. Holding the worst day's magnitude fixed while changing total squared returns gives a different contrast from replacing a pure-volatility proxy with a pure-tail proxy. (Manuscript pp. 20–22, Tables 11–12.)

## Replication priorities and limits

Start by testing the trading-day calendar, lagged alignment and divisor assumptions against the observation counts and raw VaR moments in Table 1. Keep the same forecast dates when comparing one model with another and retain separate event flags for the realized October loss and for trailing windows still containing it. Reproduce the two-month row of Tables 2 and 12 before implementing all estimators. Check that the same daily index construction is used for the realized variance and the VaR. The manuscript does not package its CRSP vintage, daily market files, monthly dividend construction code, parametric optimizer or exact multi-month aggregation rules.

The largest return shocks determine the predictor by construction. Useful extensions include holding the tail probability fixed while varying lookback, checking sensitivity to influential crash dates and first-stage model choices, and comparing monthly recursive forecast loss with a historical-mean or macro-only benchmark. A bootstrap should preserve overlapping windows or recreate the windows from resampled underlying daily histories. Separating the predictive roles of positive-tail variation, left-tail variation and illiquidity would test the proposed mechanism more directly. The source establishes a robust in-sample positive downside slope across several specifications. It does not supply transaction costs or an out-of-sample trading evaluation.
