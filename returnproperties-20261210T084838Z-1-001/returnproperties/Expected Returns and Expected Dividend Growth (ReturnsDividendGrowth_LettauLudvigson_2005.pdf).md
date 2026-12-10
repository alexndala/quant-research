# Expected Returns and Expected Dividend Growth

**Authors:** Martin Lettau and Sydney C. Ludvigson. **Publication:** *Journal of Financial Economics* 76 (2005), 583–626. **DOI:** 10.1016/j.jfineco.2004.05.008. **Source:** [original PDF](<../../Finance/ReturnsDividendGrowth_LettauLudvigson_2005.pdf>), 44 pages including appendices and references. Journal page numbers below equal PDF page numbers plus 582.

## Why this matters

A valuation ratio can fail to reveal predictable cash flows even when those cash flows are substantially forecastable. The reason is that expected cash-flow growth and expected returns enter present-value ratios with opposite signs. If both rise together, their effects partly cancel. A dividend–price ratio may therefore miss an important business-cycle component of both forecasts.

This paper constructs a consumption-based dividend-growth predictor and compares it with a consumption–wealth predictor. In annual post-war US data, both forecast dividend growth and excess stock returns; their independent contributions differ. The dividend-based predictor is relatively informative about longer-horizon dividend growth, while the wealth-based predictor retains independent information about returns. The finding challenges the inference that weak dividend-yield forecasting necessarily implies constant expected dividend growth.

The contribution is an accounting-based state-variable construction and historical predictability evidence. The main predictors use full-sample cointegration estimates and revised macroeconomic data. The paper does not demonstrate an implementable real-time allocation rule or establish that the same forecast relation holds outside its post-war sample.

## Present-value framework and what it does not identify

Let aggregate beginning-of-period wealth include human and nonhuman wealth, $W_t=H_t+A_t$, with consumption $C_t$. The accumulation equation is

$
W_{t+1}=(1+R_{w,t+1})(W_t-C_t).
$

Lowercase letters denote logarithms and $r=\log(1+R)$. A first-order log linearization, forward iteration, and a transversality condition give, omitting constants,

$
c_t-w_t\approx E_t\sum_{i=1}^{\infty}\rho_w^i(r_{w,t+i}-\Delta c_{t+i}),\qquad
\rho_w=1-\exp(\overline{c-w}).
$

This is an approximate present-value relation, not an exact equilibrium asset-pricing equation. It does not specify preferences, technology, or which conditional means vary. Human capital is unobserved, so the authors replace total wealth with an observable cointegrating combination of consumption, nonhuman wealth, and labor income. The resulting consumption–wealth proxy is denoted $cay_t$.

The new construction replaces asset values with income flows from wealth. With dividends $D_t$ from nonhuman wealth and labor income $Y_t$ from human wealth, the corresponding relation is

$
cdy_t\equiv c_t-\nu d_t-(1-\nu)y_t
\approx E_t\sum_{i=1}^{\infty}\rho_w^i
[\nu\Delta d_{t+i}+(1-\nu)\Delta y_{t+i}-\Delta c_{t+i}].
$

Here $\nu$ is a steady-state income share in the simplified derivation. If consumption and labor-income growth expectations are comparatively stable, high consumption relative to current dividends and labor income can reveal higher expected future dividend growth. But that stability is an additional empirical proposition. The identity itself permits adjustment through consumption growth, labor-income growth, dividend growth, or a combination.

Appendix A derives the relation by combining consumption–wealth and income–wealth expressions. The more general derivation retains a share-number growth term. The authors normalize the number of shares to unity to obtain the main-text formula. The normalization and first-order approximation should not be recast as a general exact identity asserting that issuance and repurchases are economically irrelevant. They separately investigate repurchases empirically.

Stock dividends are also only part of income from all nonhuman wealth. The authors assume omitted income components share the relevant common trends with included income. Interest income is particularly difficult to measure in real terms, and housing and other physical capital income are not fully observed. These are substantive assumptions behind using stock dividends in an aggregate consumption relation.

## The cancellation mechanism

The familiar stock-market identity is approximately

$
d_t-p_t\approx E_t\sum_{i=0}^{\infty}\rho^i
[r_{t+1+i}-\Delta d_{t+1+i}],\qquad
\rho=\frac1{1+\exp(\overline{d-p})}.
$

Define discounted expected returns $Z_{r,t}$ and discounted expected dividend growth $Z_{d,t}$. Then $d_t-p_t\approx Z_{r,t}-Z_{d,t}$. As an illustrative decomposition, let

$
Z_{r,t}=x_{r,t}+v_t,\qquad Z_{d,t}=x_{d,t}+v_t.
$

The common component $v_t$ cancels exactly in this illustration. A large variance of $v_t$ is compatible with a dividend–price ratio that mainly captures independent components. Imperfectly matched loadings produce partial rather than exact cancellation, which is the broader economic point.

This also explains why a dividend-yield variance decomposition attributing most variation to discount-rate forecasts need not rule out cash-flow predictability. Such a decomposition conditions on covariation with the ratio; a common component that cancels out does not contribute to the ratio's variance. It can nevertheless make both future returns and dividend growth predictable from other state variables.

The present-value equation uses total stock returns. The main forecasting tests use returns in excess of a Treasury bill. Expected risk-free-rate variation is therefore another possible component when moving between the accounting identity and the empirical risk-premium interpretation. The paper's common-component argument does not separately identify every structural discount-rate shock.

## Data construction needed for replication

The principal sample is annual 1948–2001. Variables are real, per capita, and expressed using a 1996 price base. Annual observations reduce the possibility that dividend-payment seasonality alone produces the result. Appendix B supplies the principal definitions:

- Consumption is nondurables and services expenditure excluding shoes and clothing, chain-weighted and scaled to the sample mean of total personal consumption expenditure. It proxies for total consumption service flow; durable purchases are treated as investment rather than consumption services. The source is BEA.
- After-tax labor income is wages and salaries plus transfers and other labor income, less personal social-insurance contributions and allocated personal taxes. Allocated taxes equal personal tax and nontax payments multiplied by wages and salaries divided by the sum of wages, adjusted proprietors' income, rental income, dividends, and interest income.
- Asset wealth is Federal Reserve household net worth, including financial assets, housing and other tangible assets, consumer durables, and noncorporate equity, less liabilities. It is not just stock-market capitalization and is measured at period end.
- Stock dividends are derived from CRSP value-weighted index returns and multiplied by the sample-average ratio of household stock wealth to the CRSP index price, matching dollar units. This is a constant scale factor; it principally changes the log-level intercept rather than growth.
- Population is constructed as real total disposable income divided by real per-capita disposable income. Nominal variables are deflated using the PCE chain-type price deflator, with 1996 equal to 100.
- Excess returns use the CRSP value-weighted stock return minus a three-month Treasury bill return/rate under the article's annual log-return convention.

The article does not provide complete vintage identifiers, a modern data-code mapping, every annual aggregation operation, or all details for extracting the dividend series from index returns. Current revised BEA and Financial Accounts series need not reproduce the historical dataset. A real-time strategy also needs actual release dates and data vintages; they are not built into the reported forecast tests.

Table 1 reports annual log-growth standard deviations of 1.14% for consumption, 1.83% for labor income, 12.24% for dividends, 16.13% for the CRSP price index, and 4.05% for net worth. The table's consumption–dividend growth correlation is −0.13, versus 0.78 for consumption and labor income. Dividends cannot be treated as a deterministic levered copy of consumption in these data.

## Estimating the two state variables

The maintained time-series specification treats $c,a,y,d$ as integrated of order one. Each three-variable system has a single stationary linear combination. Dynamic OLS estimates consumption on the other two log levels with two leads and two lags of their first differences, allowing a constant and normalizing the consumption coefficient to one. The reported combinations are

$
\widehat{cay}_t=c_t-0.33a_t-0.57y_t,\qquad
\widehat{cdy}_t=c_t-0.13d_t-0.68y_t.
$

Centering or removing the fitted constant does not alter the forecast slope. Construct the **level combination**, not the full residual after subtracting every dynamic-OLS lead/lag term. The latter is a different predictor. The coefficient sums are 0.90 and 0.81, so they are not constrained to be literal wealth or income shares. Consumption measurement and omitted income components motivate estimating generic coefficients instead of imposing adding-up restrictions.

The dividend and labor coefficients in the $cdy$ relation have reported Newey–West t-statistics −10.49 and −34.82; the wealth and labor coefficients in $cay$ have −14.32 and −30.48. Significant level-regression coefficients alone do not establish cointegration; the residual and system tests matter.

The two estimated predictors correlate 0.41. Both have annual first autocorrelation about 0.46, compared with 0.87 for dividend–price. Table 2 gives second autocorrelations 0.14 for $cay$, 0.20 for $cdy$, and 0.72 for dividend–price. These differences support the intended distinction between business-cycle variation and the much slower valuation-ratio component.

### Cointegration evidence is specification-sensitive

Appendix C reports Phillips–Ouliaris and Johansen tests without a deterministic trend in the cointegrating relation, allowing trends in individual series. The residual-based procedure selects one augmentation lag. Its $cay$ statistic is −4.13, below the reported 5% threshold −3.80. The $cdy$ statistic is −3.77: it passes the 10% threshold −3.52 but does not pass that displayed 5% threshold. The appendix prose describes stronger rejection than this particular table entry warrants.

With one VAR lag, Johansen maximum-eigenvalue and trace statistics for $cdy$ are 27.58 and 34.01, exceeding their 5% no-cointegration critical values 20.78 and 29.68. With two lags, its maximum-eigenvalue statistic 22.78 still rejects at 5%, but trace 26.61 falls just below even the displayed 10% threshold 26.70. The evidence favors a stationary relation in important specifications but is not uniformly strong across tests and lag choices. Dividend–price displays weak stationarity evidence in this endpoint-sensitive sample.

## Error correction: which variable adjusts?

The authors estimate systems with lagged growth rates and the lagged estimated cointegration relation:

$
\Delta x_t=\tau+\gamma\hat\beta'x_{t-1}+\Gamma\Delta x_{t-1}+e_t.
$

Table 3, PDF 15, is the usable record of the reported one-lag-difference specification. For $(c,a,y)$, the lagged $cay$ coefficient is 1.726 in the wealth-growth equation, t-statistic 3.803. The corresponding coefficients in consumption and labor-income growth are −0.007 and 0.102, with t-statistics −0.053 and 0.457.

For $(c,d,y)$, the lagged $cdy$ coefficient is 2.400 in dividend growth, t-statistic 2.314; coefficients for consumption and labor income are −0.038 and 0.219, t-statistics −0.408 and 1.377. Thus dividends, rather than consumption or wages, appear to do much of the adjustment toward the consumption–income trend. AIC and Schwarz criteria motivate lag choice; exact implementation should follow the displayed lagged-difference regressions rather than infer a different number of levels lags from the phrase “first-order cointegrated VAR.”

These systems are descriptive reduced forms. They do not identify causal household consumption shocks or prove that agents literally observe the estimated residuals.

## Direct long-horizon forecasts

For $h=1,\ldots,6$ years, estimate

$
\sum_{i=1}^{h}(r_{t+i}-r_{f,t+i})=k_h+\gamma_h z_t+u_{t,t+h},
$

or replace the left side with $d_{t+h}-d_t$. The target is cumulative log growth or cumulative log excess return, not an annualized average. Successive observations overlap when $h>1$. Tables report adjusted R-squared, Newey–West t-statistics, and, for key univariate tests, a rescaled long-horizon statistic. Exact HAC bandwidth choices are not supplied.

| Predictor and target | 1-year slope | NW t-statistic | Adjusted R-squared | 2-year adjusted R-squared | 6-year slope | 6-year adjusted R-squared |
|---|---:|---:|---:|---:|---:|---:|
| $cay$: excess return | 5.87 | 4.15 | 0.25 | 0.44 | 21.66 | 0.50 |
| $cdy$: excess return | 1.50 | 1.45 | 0.01 | 0.19 | 11.81 | 0.36 |
| $cay$: dividend growth | 4.50 | 6.89 | 0.31 | 0.35 | 6.77 | 0.18 |
| $cdy$: dividend growth | 2.76 | 4.74 | 0.21 | 0.26 | 6.10 | 0.38 |

Tables 4–5, pp. 599–600. A 0.01 increase in the log $cdy$ combination corresponds, at the reported one-year slope, to 0.0276 additional predicted log dividend growth, approximately 2.76 percentage points. This illustrates coefficient units, not a demonstrated tradeable forecast change.

The dividend–price ratio has weak return forecasting over these horizons, with adjusted R-squared 0.08 at one year and 0.23 at six years and conventional t-statistics no larger than 1.90. For dividend growth its coefficient is positive, 0.09 at one year and 0.34 at six, rather than the simple cash-flow interpretation's expected negative sign. Its apparent significance under conventional t-statistics depends strongly on the final observations and disappears under the reported rescaled inference. A roughly 30% recorded dividend decline in 2000 is an influential observation. Ending in 1999 weakens this dividend-yield result substantially.

Both consumption-based predictors forecast dividends and returns, suggesting shared forecast variation. Joint regressions sharpen the distinction. At six years, the two-predictor return regression has $cay$ coefficient 16.68, t-statistic 4.18, and $cdy$ coefficient 4.81, t-statistic 2.50, adjusted R-squared 0.53. For six-year dividend growth, $cay$ has coefficient 0.83 and t-statistic 0.25, while $cdy$ has 5.75 and 3.11, adjusted R-squared 0.37. Thus $cay$ retains return information independent of $cdy$, while $cdy$ dominates longer-horizon dividend information. The phrase “drives out” should not be applied to every return horizon: some $cdy$ coefficients remain significant.

Consumption and labor-income growth provide important negative controls. Long-horizon forecasting power is weak, and the modest one-year consumption result largely disappears after controlling for lagged consumption growth. The dividend predictor therefore does not merely recover the same predictable consumption growth in a more volatile claim.

## Tests of cancellation and alternative predictors

The authors regress dividend–price on its own lag and innovations obtained from separate AR(1) models for $cay$ and $cdy$. The $cdy$ innovation coefficient is −1.31, t-statistic about −1.0; the $cay$ innovation coefficient is 4.24, t-statistic 2.73. Lagged dividend–price coefficients are about 0.96–0.97. Including the lag controls for its substantial persistence.

This is consistent with a return component that survives in the ratio while much dividend forecast variation is offset. It is not a structural estimate of the entire common component $v_t$: the proxy innovations are generated regressors and need not be orthogonal economic shocks.

Table 8 compares lagged dividend growth, term and default spreads, a relative short rate, and the Cochrane–Piazzesi bond factor. Most explain little dividend-growth variation. The bond factor's one-year result has only about 3% adjusted R-squared despite a significant conventional t-statistic. Its annual observation is the end-of-year monthly factor, selected rather than an annual average. Term-spread definitions differ across text and Appendix B—ten-year minus one-year in the former, versus ten-year minus three-month in the latter—so that comparator needs clarification for exact replication.

## Full-sample estimation and robustness inference

The main cointegration coefficients use the full 1948–2001 sample, including leads of changes in the dynamic-OLS estimation. The authors justify this as a test of an economic cointegration relation: asymptotically superconsistent first-stage coefficients approximate known long-run parameters. That argument concerns inference about historical predictability. It does not mean an investor in 1955 could have known the final coefficient vector or later macro revisions.

They also regress future targets directly on the constituent levels $(c,a,y)$ or $(c,d,y)$, without first constructing a residual. These single-equation tests find similar predictability: for example, $(c,a,y)$ has one-year return adjusted R-squared 0.26, versus 0.25 for $cay$; $(c,d,y)$ has one-year dividend-growth value 0.24, versus 0.21 for $cdy$. This addresses dependence on a particular two-stage estimation path. It remains an in-sample exercise, with inference relying on the stationary target and cointegration structure of the regressors.

Three further checks address finite-sample inference:

1. **Rescaled long-horizon statistics.** Valkanov's $t/\sqrt T$ has a nonstandard distribution depending on innovation correlation and near-unit-root persistence parameters. The paper uses estimated nuisance parameters and the cited critical values. Its reported tests find $cay$ return predictability at 1% over all six horizons, $cdy$ return predictability except at one year, and $cdy$ dividend predictability at all horizons. These values should not be compared with ordinary normal t critical values or mechanically inferred from a different HAC t-statistic.
2. **VAR-implied forecasts.** First-order bivariate VARs and the error-correction systems imply long-horizon R-squared from fitted transition and innovation covariance matrices. Table 10 reports *unadjusted* values. For $(\Delta d,cdy)$ they are 0.19, 0.17, 0.18, 0.21, 0.29, and 0.34 across one to six years; for $(r,cay)$, 0.25, 0.32, 0.33, 0.49, 0.52, and 0.62. These are fitted-model implications, not independent long-horizon observations. Some accompanying prose quotes different horizons or labels them adjusted; use the table's actual entries and definition.
3. **Null bootstrap.** Ten thousand artificial samples use a constant-only target process under no predictability and an AR(1) predictor, drawing residuals from the fitted system with replacement. An appropriate reconstruction preserves joint innovation dependence in the system draws. Reported one-year slope and R-squared distributions avoid overlapping outcomes. The source does not disclose the seed, every initialization detail, or a full re-estimation bootstrap of the underlying macroeconomic cointegration system.

Table 11's one-year $cay$ return slope, 5.87, exceeds its null 99% slope range −4.56 to 4.48; observed adjusted R-squared 0.25 exceeds the null range −0.02 to 0.11. For $cdy$ dividend growth, slope 2.76 exceeds its null 99% range −2.29 to 2.21, and R-squared 0.21 exceeds the corresponding upper endpoint 0.11. The $cdy$ one-year return result does not reject. These are **null sampling ranges**, not confidence intervals for the true nonzero forecast coefficient. A separate Gaussian Monte Carlo and sampling without replacement reportedly give similar findings.

## Repurchases, earnings, and economic interpretation

The repurchase robustness exercise adds aggregate gross repurchases from Industrial Compustat, obtained from Grullon and Michaely, to the CRSP dividend measure. Those data cover 1972–2000; the study treats earlier repurchases as negligible and uses an annual sample ending in 2000. It re-estimates the $cdy$ relation using the revised payout series. Gross repurchases are not repurchases net of new issuance, and this is not a complete modern net-payout-yield construction.

Table 12 shows one- and six-year $cdy$ slopes of 4.25 and 8.27, with conventional t-statistics 5.77 and 4.04 and adjusted R-squared 0.20 and 0.26. The corresponding $cay$ R-squared values are 0.24 and 0.26. Dividend–price remains weak. Thus the main finding is not confined to traditional cash dividends, although the alternative payout sample and definition differ.

The proposed business-cycle mechanism is imperfect corporate dividend smoothing. During recessions, high external financing costs encourage retained earnings; current prices, earnings, and payouts are temporarily low, while risk premia and expected subsequent growth are high. Households may smooth consumption more effectively than firms smooth payouts. This can make expected payout growth and expected returns move together. The paper offers this as an interpretation, not an identified causal test of financing constraints.

For supporting evidence, Table 13 uses NYSE operating-earnings data associated with Lewellen over 1964–2000. $cdy$ forecasts earnings growth: slopes are 2.35 at one year and 7.04 at four years, with t-statistics 3.79 and 3.54 and adjusted R-squared 0.09 and 0.17. The source's surrounding prose overstates some shorter-horizon t-statistics; the table gives 3.01 and 3.28 at two and three years, rather than values above four. Earnings measurement relative to market value also needs the original data construction for exact recovery; do not substitute earnings per share without documenting the change.

## Limits and reimplementation priorities

The sample contains only about five decades of annual data, with still fewer nonoverlapping long-horizon spans. Persistence, overlapping targets, outliers, macro revisions, endpoint selection, and generated predictors all matter. The robustness checks are useful but are not equivalent to an independently held-out future sample. Adding pre-war observations removes the reported cointegration and $cdy$ forecasting evidence; the authors suggest poorer pre-war macro measurement, but this does not establish a universally stable relation.

A reproduction should archive data vintages and exact annual transformations, estimate both DOLS relations with the disclosed lead/lag structure, retain the level combinations, and match Tables 2–5 before interpreting forecast performance. It should explicitly separate adjusted direct-regression R-squared from unadjusted VAR-implied R-squared, reproduce the nonstandard and bootstrap inference, and flag unspecified HAC and data details. A practical extension requires recursively estimated coefficients and release-lagged data; the source does not report that trading experiment or its costs.

The central implication is precise: dividend–price alone need not reveal the full investment opportunity set when cash-flow and discount-rate expectations share a component. The paper provides substantial post-war in-sample evidence for such forecast variation using consumption-based relations, while leaving structural identification, real-time exploitability, and stability across regimes unresolved.
