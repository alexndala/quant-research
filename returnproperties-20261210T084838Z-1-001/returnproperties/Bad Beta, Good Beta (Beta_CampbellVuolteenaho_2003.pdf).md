# Bad Beta, Good Beta

John Y. Campbell and Tuomo Vuolteenaho. First draft August 2002; source version January 2003. This note follows the supplied working paper, including its provisional results and unresolved issues, rather than importing estimates from a subsequent publication. [Source PDF](<../../Finance/Beta_CampbellVuolteenaho_2003.pdf>). PDF pages are two greater than the paper's printed page numbers after the front matter.

## Why this matters

Two portfolios can have the same market beta and impose different risks on a long-horizon investor. A market decline caused by deteriorating future cash flows reduces wealth without improving the opportunity to reinvest. A decline caused by higher required returns also reduces current wealth, but improves subsequent investment opportunities. The paper turns this distinction into an estimable asset-pricing model. Cash-flow beta receives the higher risk price; exposure to a discount-rate-induced market rise receives a lower price.

The contribution combines a market-return news decomposition, a theoretical restriction on its risk prices, and tests on size, value and risk-sorted portfolios. It supplies an economic interpretation of why post-1963 growth stocks can have high market betas and low average returns. Their market exposure is disproportionately discount-rate exposure. The cash-flow/discount-rate accounting identity and intertemporal hedging theory are prior work; the particular predictive system, two-beta presentation and empirical explanation are the innovation here.

The exercise concerns a marginal tilt away from an investor's all-equity market portfolio. It does not establish that an all-equity allocation is optimal, solve a stock/bond timing strategy, or establish that all value or size returns are compensation for risk. That distinction matters when using its results for portfolio construction.

## Return accounting and the news factors

Let $P_t$ and $D_t$ denote price and dividends, with lowercase letters their logarithms, and let $r_{t+1}=\log(P_{t+1}+D_{t+1})-\log P_t$. A first-order expansion gives

$
r_{t+1}\approx k+\rho p_{t+1}+(1-\rho)d_{t+1}-p_t.
$

Here $\rho$ is close to the average ratio of ex-dividend to cum-dividend price; the expansion is an approximation to an identity, not an equilibrium condition. Forward substitution, a nonexplosive terminal price/dividend ratio and conditional expectations imply equation (1):

$
p_t-d_t=\frac{k}{1-\rho}+E_t\sum_{j=0}^{\infty}\rho^j(\Delta d_{t+1+j}-r_{t+1+j}).
$

Taking the unexpected component of the return yields equation (2):

$
r_{M,t+1}-E_t r_{M,t+1}=N_{CF,t+1}-N_{DR,t+1},
$

$
N_{CF,t+1}=(E_{t+1}-E_t)\sum_{j=0}^{\infty}\rho^j\Delta d_{t+1+j},\qquad N_{DR,t+1}=(E_{t+1}-E_t)\sum_{j=1}^{\infty}\rho^j r_{M,t+1+j}.
$

Positive discount-rate news means an upward revision to future required returns and therefore a current price decline. The pricing beta uses **negative** discount-rate news. Losing this minus sign reverses the intended interpretation. Cash-flow news also includes the current dividend-growth revision, whereas the discount-rate sum begins at the next future return beyond the current surprise.

The empirical procedure estimates expected-return revisions and recovers cash-flow news residually. It does not independently forecast all future dividends. This simplifies implementation but makes omitted expected-return predictors a potential source of contamination in the residual cash-flow factor. Permanent versus transitory wealth-shock language should be understood through this present-value decomposition, rather than as a claim that every realized stock-price shock is literally permanent or reverses on a known date.

## Four-state VAR and data construction

Section 2 estimates a first-order VAR with an intercept:

$
z_{t+1}=a+\Gamma z_t+u_{t+1},\qquad z_t=(r^e_{M,t},TY_t,PE_t,VS_t)'.
$

The states run from December 1928 through December 2001: 877 observations, leaving 876 monthly dependent-variable observations from January 1929. The variables are:

- $r^e_M$: log CRSP value-weighted stock-index return minus the log risk-free return. CRSP constructs the risk-free series from Treasury bills of approximately three-month maturity.
- $TY$: the ten-year constant-maturity taxable-bond yield minus the short-term taxable-note yield, from Global Financial Data, measured in percentage points.
- $PE$: the log of S&P 500 price divided by the trailing ten-year average of aggregate earnings, from Shiller. Earnings are not interpolated with future information.
- $VS$: the difference between log book-to-market ratios of small value and small growth portfolios, built from French's six size/book-to-market portfolios.

The last variable needs careful timing. Portfolios are formed each June using the median NYSE market-equity size breakpoint and NYSE book-to-market 30th/70th percentiles. June year $t$ book-to-market uses fiscal-year-end book equity from $t-1$ over December $t-1$ market equity. The June spread is the difference between small-value and small-growth log book-to-market, with book and market equity measured at the previous December. Between July and May, add the cumulative log small-growth return and subtract the cumulative log small-value return from the June spread. This updates relative prices without interpolating future book values. Replacing it with the ratio of two portfolio returns, or a full-universe value spread, changes the state variable.

With $e_1$ selecting the first VAR state, define

$
\lambda=\rho\Gamma(I-\rho\Gamma)^{-1}.
$

The factor realizations are

$
\widehat N_{DR,t+1}=e_1'\lambda\widehat u_{t+1},\qquad \widehat N_{CF,t+1}=(e_1'+e_1'\lambda)\widehat u_{t+1}.
$

Persistence enters through the matrix inverse. A predictor with modest one-month forecasting power can generate large long-horizon news if persistent. The inversion requires a stable discounted transition operator. No arbitrary finite truncation horizon is used in this implementation.

The text on PDF page 21 states that the monthly discount parameter is $\rho=.95^{1/12}$, corresponding to an annual value .95 and roughly 5.2% annual consumption relative to post-consumption wealth. Table 3's caption abbreviates this as .95. For a monthly reconstruction, use the explicit monthly statement and record this source inconsistency. Using .95 each month would impose much faster discounting. The draft promises sensitivity analysis in future work; such a promised test is not evidence already supplied.

## VAR estimates and identification diagnostics

Table 2, PDF page 18, provides the rounded coefficients below, with rows matching the state order. These values are useful implementation checks, not a substitute for full-precision estimation:

| Dependent state | Intercept | Lagged return | Lagged TY | Lagged PE | Lagged VS | In-sample $R^2$ |
|---|---:|---:|---:|---:|---:|---:|
| Excess market log return | .062 | .094 | .006 | -.014 | -.013 | 2.57% |
| Term spread | .046 | .046 | .879 | -.036 | .082 | 82.41% |
| Log smoothed P/E | .019 | .519 | .002 | .994 | -.003 | 99.06% |
| Small-stock value spread | .014 | -.005 | .002 | .000 | .991 | 98.40% |

Predictors are in their native units, including term spread in percentage points. Do not standardize the states and then compare the resulting matrix directly with this table. Figure 1 standardizes variables solely for plotting. The forecasting equation has an F statistic of 5.34; its lagged-return coefficient is .094 with a reported OLS standard error .033. High persistence in PE and VS makes ordinary small-sample inference unreliable.

The authors simulate 2,500 realizations from the fitted system and reestimate it to assess finite-sample bias. They find that an overstatement of short-term forecastability and an understatement of persistence tend to offset in the long-run news mapping. They do not bias-correct the preferred estimates. The value spread's predictive contribution is, in their experiment, biased downward. This is a model-based diagnostic, not proof that all persistent-predictor bias is immaterial.

Table 3 reports monthly news standard deviations of .0252 for cash-flow news and .0517 for discount-rate news; their correlation is .114. Variances are .00064 and .00267, and their covariance .00015. Thus the identity implies market-surprise variance of approximately $.00064+.00267-2(.00015)=.00301$, consistent with a monthly standard deviation near .055. Correlation uncertainty is large: the bootstrap standard error is .232.

The rounded cash-flow mapping on the four innovations is $(.602,.011,-.883,-.283)$ and the discount-rate mapping is $(-.398,.011,-.883,-.283)$. Their difference is $(1,0,0,0)$, an essential reconstruction check. Discount-rate news is strongly negatively correlated with market-return and PE innovations, at -.890 and -.925. The extra value-spread state helps separate the two news components relative to earlier systems in which they were difficult to distinguish.

The full-sample VAR is used for both early and late pricing tests. Subsample VAR checks show no changes in mapping signs, but the paper favors the longer sample for precision. Therefore the early-period exercise is a historical validation of pricing relations using full-sample factor estimation, not a completely untouched real-time forecast test.

## Test assets, sorting and beta estimation

The first asset set comprises French/Davis-Fama-French 25 value-weighted portfolios, the intersections of five size and five book-to-market groups. Breakpoints are NYSE quintiles. June formation uses the previous fiscal-year book equity and December market equity. Historical accounting data combine COMPUSTAT with Moody's book-equity observations collected by Davis and coauthors; returns and market equity come from CRSP. If a portfolio cell is empty, the authors use the same-size portfolio with closest book-to-market. A replication should log these substitutions rather than silently discard missing cells.

A second set of 20 portfolios is designed to avoid judging the model solely on characteristics already known to predict average returns. For each stock, estimate a regression of an overlapping three-month log return on the three-month market log return and three-month changes in VS and TY. Equation (8), PDF page 23, is

$
\sum_{j=1}^{3}r_{i,t+j}=b_0+b_M\sum_{j=1}^{3}r_{M,t+j}+b_{VS}(VS_{t+3}-VS_t)+b_{TY}(TY_{t+3}-TY_t)+\epsilon_{i,t+3}.
$

Reestimate monthly over a rolling 36-month window of overlapping observations. Three-month returns reduce nonsynchronous-trading problems at individual-stock level; this is not a nonoverlapping quarterly regression. Each month, first split stocks into two groups by estimated VS loading, then split each group into five market-loading groups. Form ten value-weighted portfolios. Repeat the two-by-five sequential sort using TY loading to obtain another ten. Exclude the bottom 5% of market equity in each cross-section, and lag estimated loadings by one month before portfolio formation. Sorting on all variables simultaneously would produce a different set of assets. PE loadings are omitted because PE innovations are highly collinear with market returns.

For both asset sets define the two population betas using the **same market-surprise denominator**:

$
\beta_{i,CF}=\frac{\operatorname{Cov}(r_i,N_{CF})}{\operatorname{Var}(r_M-E_{t-1}r_M)},\qquad \beta_{i,DR}=\frac{\operatorname{Cov}(r_i,-N_{DR})}{\operatorname{Var}(r_M-E_{t-1}r_M)}.
$

Consequently $\beta_{i,M}=\beta_{i,CF}+\beta_{i,DR}$. These are contributions to total market beta, not separate simple-regression slopes normalized by their own factor variances. Using separate denominators destroys both additivity and the theoretical risk-price restriction.

Equations (9)–(10) add a lag to each numerator: sum the covariance of current portfolio return with current news and with previous-month news, dividing by market-surprise variance. The aim is to capture delayed price adjustment. Under the maintained unforecastable-news assumptions, no lead term or additional Scholes-Williams autocorrelation normalization is needed. Estimating these adjusted betas using a generic two-factor regression without reproducing the covariance formula can therefore give different coefficients.

## Preference model and testable pricing restriction

Section 4 assumes an infinitely lived investor with Epstein-Zin recursive preferences, separating relative risk aversion $\gamma$ from elasticity of intertemporal substitution $\psi$. Returns are conditionally lognormal and portfolio-return components homoskedastic. Campbell's solution is approximate in discrete time, accurate near $\psi=1$, and exact in the continuous-time limit for that case. Its risk premium depends on $\gamma$ and the discount parameter rather than directly on $\psi$.

For an optimal wealth portfolio $p$, equations (12)–(14) imply

$
E_t r_{i,t+1}-r_{f,t+1}+\tfrac12\sigma^2_{i,t}=\gamma\operatorname{Cov}_t(r_i,N_{p,CF})+\operatorname{Cov}_t(r_i,-N_{p,DR}).
$

The Jensen adjustment converts the expected log-return formulation toward the simple-return premium. The empirical paper uses average simple excess returns for comparability. At monthly frequencies that is a familiar approximation; one should not treat arithmetic excess returns and a log mean plus half variance as a globally exact identity in arbitrary units.

For the hypothesized all-stock market portfolio, the unconditional test is

$
E(R_i-R_f)=\gamma\sigma_M^2\beta_{i,CF}+\sigma_M^2\beta_{i,DR}.
$

Thus the discount-rate-beta price is fixed at market-return variance, and the cash-flow price is $\gamma$ times greater. At $\gamma=1$ the prices coincide and the conventional CAPM is recovered. If $\gamma>1$, discount-rate exposure is less expensive, while still carrying a positive theoretical risk price. “Good” is relative to cash-flow risk, not a promise of positive returns in a crisis.

The real short rate is treated as approximately constant, allowing excess-market-return news to proxy real-return news. Human capital, other wealth assets, conditional volatility and changing marginal utility from other sources are outside this application. The return innovations driving a stock need not coincide with that stock's own cash-flow news: the relevant covariance is with **aggregate market** news.

## Pricing regressions, uncertainty and results

Estimate the cross-sectional regression of average monthly simple excess returns on an intercept and the two estimated betas. Compare an unrestricted two-factor model, the two-beta ICAPM with discount-rate price fixed to market variance, and the CAPM with equal factor prices. Each is fitted both with a free zero-beta rate and with that rate constrained to Treasury bills. A free intercept is a free zero-beta excess rate, not a freely estimated risk-free rate.

The main specifications exclude the extreme small-growth portfolio, leaving 24 characteristic portfolios, and then add the 20 risk-sorted portfolios. This exclusion is economically material. It is justified as a difficult short-sale/limits-to-arbitrage case, but reduces the breadth of the successful pricing claim.

The reported cross-sectional $R^2$ is one minus squared pricing residuals divided by the sum of squared deviations of average asset returns from their cross-sectional mean. Under restrictions it can be negative. A second loss is the residual vector's quadratic form weighted by the inverse covariance matrix of test-asset returns. Bootstrap standard errors and critical values use 2,500 realizations, jointly resampling test returns and VAR innovations, separately within the pre/post-1963 periods. Each realization reestimates the VAR, news, betas and risk prices. Null critical values additionally adjust test returns to satisfy the model before sampling. This accounts for generated-regressor uncertainty; ordinary second-stage OLS errors would not.

For 1929–2001 and 24 characteristic portfolios, Table 10 gives ICAPM $R^2$ of 70.64% with a free intercept and 68.72% with a zero intercept, versus CAPM 38.04% and 37.92%. Unrestricted two-beta fit reaches 78.52% and 76.01%. ICAPM annualized cash-flow prices are 30.99% and 25.39%, against a fixed annualized discount-rate price 3.62%, implying risk aversion about 8.6 and 7.0. These are prices per unit beta, not realized returns of ordinary stock portfolios.

With all 44 assets and zero intercept, ICAPM $R^2$ is 56.52% versus CAPM 29.25%; annualized cash-flow price is 23.18%. Its monthly estimate .0193 has bootstrap standard error .0407, demonstrating substantial uncertainty. An attractive fitted decomposition should not be mistaken for precise estimation of investor preferences. Full-sample Fama-French comparisons reported in the text obtain stronger free-intercept fit; the authors' appeal is the economic restriction and parsimony, not universal statistical dominance.

The cross-period evidence is more informative than the full-period ranking. In January 1929–June 1963, value stocks have both larger cash-flow and discount-rate exposure. Average extreme-value minus extreme-growth beta differences are approximately .16 and .22. Small-minus-large differences are .18 and .36. Cash-flow risk is approximately proportional to total beta, leaving little empirical leverage to distinguish the two models. On 24 portfolios, early-period CAPM $R^2$ is 49.87%, compared with ICAPM roughly 55%.

In July 1963–December 2001, value's average cash-flow beta exceeds growth's by only .09, with weak individual precision, while growth's discount-rate beta is higher by about .45. In Table 6, large growth has cash-flow/discount-rate betas .03/1.00 versus .11/.68 for large value. The corresponding reported annualized total returns are 11.46% and 13.59%. The point is the decomposition of risk rather than a larger overall value beta.

For the later 24-portfolio sample, Table 12 gives ICAPM $R^2$ 66.24% with free intercept and 62.14% with zero intercept, versus CAPM .05% and -40.98%. With all 44 assets and zero intercept, the comparison is 50.84% versus -49.89%. The constrained ICAPM cash-flow price is 58.59% annualized for all 44 assets, against discount-rate price 2.43%. Post-ranking market-beta sorts produce substantial discount-rate-beta spreads but almost no cash-flow-beta spread, explaining their nearly flat average-return relation in this model.

One source qualification is important: the narrative says the later-period CAPM is rejected for both asset sets, but Table 12's 24-asset constrained specification has loss 33.83 below its stated5% critical value 43.87. The unrestricted-intercept24-asset loss 22.88 barely exceeds 22.85; the 44-asset constrained loss 65.95 exceeds 60.85. Read rejection claims specification by specification rather than repeating the blanket statement.

## Mechanism checks and sensitivity experiments

The preference argument can be reconstructed directly from the portfolio first-order condition rather than memorizing two factor prices. The myopic term is $\gamma\operatorname{Cov}(r_i,r_p-E_t r_p)$. The intertemporal hedge term is $(1-\gamma)\operatorname{Cov}(r_i,-N_{p,DR})$. Substitute the accounting identity into the first term: its discount-rate exposure has coefficient $\gamma$, while the hedge term adds $1-\gamma$. Their sum is exactly one, leaving cash-flow covariance multiplied by $\gamma$. This cancellation explains the low discount-rate price; it is not obtained by assigning an arbitrary low coefficient to a convenient second factor. It also shows where the model would fail if additional state variables affected marginal utility through channels not represented by future portfolio returns.

In the preferred $\psi=1$ case, consumption is a constant fraction of wealth, and the text's monthly parameter implies consumption of approximately .43% of wealth per month. Nevertheless, constant consumption share does not make all risk myopic: the investor still distinguishes temporary wealth revaluation from altered lifetime resources. Setting risk aversion to one removes that distinction in the pricing relation. Changing the consumption/wealth parameter changes the horizon weights applied to expected-return revisions and can rotate both estimated factors even if contemporaneous market returns are unchanged.

Several useful diagnostics follow without adding new economic assumptions. Check that fitted news differences recover every first-equation VAR residual to numerical precision. Check that contemporaneous cash-flow and discount-rate beta sums recover the corresponding market covariance beta; then repeat with both lag adjustments. Verify that the late-period growth portfolio's high total beta is accounted for mainly by the discount-rate component. Finally, compare fitted cross-sectional returns under the same asset set, intercept constraint and annualization. A comparison mixing 44-asset ICAPM results with 24-asset CAPM results would confound model performance with test-portfolio choice.

The paper's time-varying beta plots use 120-month rolling estimation windows, with dates placed at the window midpoint. They are descriptive full-window estimates, not predictors available at that midpoint. Over the displayed history, value-minus-growth discount-rate beta falls from roughly .31 to -.86, while small-minus-big ends near .62 after beginning around .37. Cash-flow-beta patterns diverge sharply in the 1990s. These plots caution against applying one unconditional estimate mechanically to a future stock universe whose listing composition and financing dependence differ.

The risk-sorted results also clarify what a beta-neutral long/short strategy can hide. In the full sample, the low-VS-loading group's cash-flow beta rises from .16 to .34 between low- and high-market-loading portfolios; its discount-rate beta rises from .68 to 1.44. Later, the same group's cash-flow-beta difference is only .04, while discount-rate-beta difference is .82. Thus a strategy neutralized to one aggregate market coefficient can retain offsetting exposures with different theoretical prices. This is a portfolio-risk interpretation of the model, not a tested trading strategy in the paper.

For an extension beyond replication, separate estimation uncertainty from model uncertainty. The supplied bootstrap propagates sampling error through a chosen four-state VAR. It does not average over alternative predictors, nonstationary regimes, different portfolio definitions, or the choice to omit small growth. Those require separately specified robustness exercises. Rolling real-time forecasts, out-of-period factor construction, alternative annual consumption shares, conditional volatility and alternative accounting-data vintages are natural investigations, but their performance is not reported here. Their prospective nature should remain explicit in any implementation report.

## Reconstruction limits and practical interpretation

A replication should first reproduce the four-state data and news identity, then the characteristic and sequential risk sorts, lag-adjusted betas, pricing regressions and whole-pipeline bootstrap. Keep monthly fractional returns distinct from annualized percentage-point displays, which multiply monthly means and risk prices by 1,200. This convention is arithmetic annualization, not geometric compounding.

The supplied draft does not provide executable code, full-precision transition coefficients, random seeds or complete security-level missing-data rules. Historical accounting-vintage and return-database revisions can prevent exact numerical replication. Its Table 1 value-spread mean appears inconsistent with the listed maximum and other statistics; raw data validation should supersede blindly copying that number. Rounded tables are sufficient for sanity checks, not bit-for-bit reconstruction of a persistent VAR inverse.

The most consequential assumptions are that the VAR adequately spans expected-return variation, that its stable long-run mapping can be applied across regimes, and that a constant-volatility all-stock investor is the relevant marginal investor. The proposed economic explanations for changing betas—leverage, growth-option duration, external-finance dependence and investor sentiment—are hypotheses, not separately identified causal tests.

Failure on small growth remains large: its annualized return falls 8.9 percentage points below the model prediction early and 4.6 points late. Momentum is not explained; the authors explicitly doubt their framework will price it. Volatility adjustments, strategic stock/bond allocation and sensitivity to the discount parameter remain future extensions in this version.

For a research implementation, the useful output is a pair of economically interpretable market exposures with a joint uncertainty assessment. It can distinguish losses that worsen long-run resources from losses that improve reinvestment opportunities. It cannot by itself certify a value tilt as optimal, identify behavioral mispricing, or justify treating discount-rate-driven drawdowns as harmless to an investor facing short horizons or binding liquidity needs.
