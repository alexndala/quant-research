# Intertemporal CAPM and the Cross-Section of Stock Returns

Joseph Chen, University of Southern California. Working paper, May 2002 version; first version March 2000. [Source PDF](<../../Finance/ICAPM_Chen_2002.pdf>). This is a note on the supplied working-paper version, including Appendices A–D and all nine tables and two figures. PDF pages 3–56 correspond to printed pages 1–54.

## Why this matters

Calling an anomaly an intertemporal risk premium requires more than finding a macroeconomic variable correlated with its returns. Chen imposes two restrictions: the candidate factor must convey information about future investment opportunities, directly or through covariance with informative variables, and its price of risk must be consistent with the same risk-aversion parameter that prices the market. A factor cannot receive an arbitrary positive price simply because that choice fits average returns.

The distinctive extension to Campbell's consumption-substitution approach is time-varying conditional covariance and non-Gaussian shocks. The model allows compensation for exposure to news about future market returns and future market uncertainty, alongside current market exposure. In the reported 1953–1999 estimates, those additional channels explain little of the book-to-market and momentum spreads. Book-to-market is especially problematic: it appears to hedge adverse investment-opportunity news, yet earns a positive premium.

The empirical conclusion is conditional on this pricing kernel, information set, stock-market proxy for total wealth, approximate Euler equation, and covariance specification. It is not a rejection of every possible ICAPM or proof of market inefficiency. There are also important internal mathematical and numerical inconsistencies in this particular working-paper PDF. They are identified below rather than silently propagated into a purportedly reproducible implementation.

## Pricing restriction and derivation

Assume rational investors, perfect capital markets, no transaction costs or short-sale constraints, and a tradable aggregate wealth portfolio. Let $M_{t+1}$ be the pricing kernel, $C_t$ aggregate consumption, and $R_{W,t+1}$ the gross real return on wealth. Equation (3) specifies

$
M_{t+1}=\beta^{\theta_1}(C_{t+1}/C_t)^{-\theta_2/\sigma}R_{W,t+1}^{\theta_3-1}.
$

Here $\sigma$ is the intertemporal elasticity of substitution in the recursive-utility special case. Setting the three $\theta$ parameters equal delivers the Epstein–Zin specification; power utility is a further restriction. The general specification retains consumption growth and the wealth return as kernel components without estimating consumption directly.

Write $r_i^e$ for log return relative to the risk-free asset and $V_{ii,t}$ for its conditional variance. A second-order log-Euler approximation gives expected log excess return plus the Jensen adjustment as minus covariance with the log kernel. It is exact under joint conditional lognormality; with non-Gaussian shocks it omits higher cumulants. The paper nevertheless retains a second-order pricing approximation while allowing nonzero third moments in the volatility-news channel. Those are separate modeling decisions and should not be confused with an exact non-Gaussian Euler identity.

The aggregate budget constraint is $W_{t+1}=R_{W,t+1}(W_t-C_t)$. Log-linearize around the steady-state consumption/wealth ratio and define $\rho=1-\exp E(c_t-w_t)$, the fraction of wealth left invested. Iteration of that constraint expresses unexpected consumption growth through current wealth-return news, revisions to future returns, and revisions to precautionary saving. The two news terms are

$
r_{h,t+1}=(E_{t+1}-E_t)\sum_{s=1}^{\infty}\rho^s r_{w,t+s+1},
$

$
r_{v,t+1}=(E_{t+1}-E_t)\sum_{s=1}^{\infty}\rho^s\operatorname{Var}_{t+s}(r_{w,t+s+1}+r_{h,t+s+1}).
$

Neither is literally the return on a traded security. The second concerns the variance of current-plus-future wealth-return news, not just next month's standalone equity variance. Define $\gamma=\theta_2/\sigma-\theta_3+1$. The principal restriction, equation (6), PDF page 10, is

$
E_t r_{i,t+1}^e+\tfrac12V_{ii,t}=\gamma V_{iw,t}+(\gamma-1)V_{ih,t}-\tfrac12(\gamma-1)^2V_{iv,t},
$

where each $V_{ij,t}$ is conditional covariance of the asset's log excess return with the indicated contemporaneous return/news innovation. In the recursive-utility special case $\gamma$ is relative risk aversion. Market covariance has price $\gamma$; expected-return news has price $\gamma-1$; volatility news has nonpositive price $-\tfrac12(\gamma-1)^2$. At $\gamma=1$ the hedging terms vanish. Covariance is the primitive exposure; calling $V_{iw,t}$ a beta requires dividing by market variance and changing the corresponding risk price.

For $\gamma>1$, an asset that performs poorly when forecasts of future returns fall has positive covariance with return news and requires compensation. An asset that performs poorly when uncertainty rises has negative covariance with volatility news and also requires compensation. An asset that pays off in those states hedges rather than increases risk. Appendix A derives these restrictions with additional assumptions about constancy of certain covariances involving variance news. A second-order expansion of the budget constraint would introduce another consumption/wealth-ratio variance term, as its footnote 25 notes.

## Data and portfolio definitions

The sample consists of 561 monthly observations, April 1953–December 1999. Data come from CRSP, DRI/Citibase, FRED, and Kenneth French's portfolio files. Three six-dimensional systems are fitted separately. Their common ordered variables are excess market return, real risk-free return, one anomaly portfolio, dividend yield, term spread, and default spread.

The market is the CRSP value-weighted stock index in excess of a one-month Treasury bill. The real risk-free return subtracts seasonally adjusted all-items CPI inflation for urban consumers. The sum of these two log returns proxies the real return on total wealth. Human capital, private businesses, housing, and other wealth are not included. A footnote says an earlier labor-income extension did not materially change results, but this PDF does not supply that estimation in detail.

Size buys the smallest market-capitalization quintile and shorts the largest. Book-to-market buys the highest book-to-market quintile and shorts the lowest. Both use equal-weighted legs, U.S.-incorporated common stocks on NYSE, AMEX, and NASDAQ, and NYSE-based quintile breakpoints. Their formation conventions are referred to Fama–French rather than fully restated. These are quintile spreads, not the standard multifactor-library SMB and HML series.

Momentum uses a 6–6 strategy with a one-month lag and overlapping cohorts. Form equal-weighted winner and loser quintiles from six-month cumulative returns ending one month ago, then the analogous cohorts ending two through six months ago. Average the six winner-cohort returns and subtract the average loser-cohort return. Replication needs the underlying security filters, missing-return handling, delisting convention, and exact calendar interpretation of the lag; these are not all specified in the PDF.

The state variables are the S&P 500 dividend yield, the ten-year minus one-year Treasury yield spread, and Baa minus Aaa corporate yield spread, expressed in continuously compounded annualized units. The prose calls the latter two the “logarithm of the yield spread.” Figure 1 includes negative term spreads, so a literal logarithm of a negative difference cannot be the transformation. The implementer must resolve whether the intended construction is a difference of continuously compounded yields or another convention. The same care is needed for converting a zero-cost long–short portfolio into log-return units: the exact wealth/financing normalization is not explicitly documented.

Table 1 reports annualized Jensen-adjusted means and standard deviations: market 7.93% and 14.71%; size 3.18% and 14.12%; book-to-market 9.44% and 10.55%; momentum 8.58% and 12.75%. The real bill mean is 1.32%, with 0.90% annualized standard deviation. Market correlation is −0.37 for book-to-market and −0.05 for momentum in the raw data. The size premium weakens after the mid-1980s in Figure 1. None of these returns is reported net of trading costs, financing spreads, or stock-borrow costs.

## VAR and covariance model

For each system let $f_t$ be the ordered six-vector. The conditional mean is

$
f_{t+1}-\mu=A(f_t-\mu)+\varepsilon_{t+1},\qquad E_t\varepsilon_{t+1}=0.
$

Let $e_i$ select coordinate $i$ and $a=e_1+e_2$, so $r_{w,t}=a'f_t$. Conditional covariance is $V_t=E_t(\varepsilon_{t+1}\varepsilon_{t+1}')$. The unrestricted VAR has six means and 36 slope parameters. Return-news loadings follow from a geometric matrix series:

$
\lambda_h'=a'\rho A(I-\rho A)^{-1},\qquad r_{h,t+1}=\lambda_h'\varepsilon_{t+1}.
$

Consequently, $V_{iw,t}=a'V_te_i$ and $V_{ih,t}=\lambda_h'V_te_i$. This incorporates an asset's covariance with other predictive variables as well as its own direct forecasting coefficient. A one-month predictability coefficient alone is insufficient to measure the cumulative intertemporal exposure.

The stated BEKK covariance recursion is

$
V_t=PP'+\Delta V_{t-1}\Delta'+\Psi\varepsilon_t\varepsilon_t'\Psi'.
$

The indexing above makes $V_t$ the covariance of the next innovation, consistent with its definition; the paper's displayed recursion shifts some innovation indices. $P$ is unrestricted lower triangular. Each dynamic matrix has only five permitted nonzero entries: $(1,1),(2,1),(2,2),(3,1),(3,3)$. All other entries vanish. Thus the market variance is autonomous; real-bill and anomaly variances can depend on their own and market histories; the last three state-variable variances have no own GARCH persistence. There are 21 free elements in $P$, five in each dynamic matrix, and 73 parameters altogether.

Non-Gaussianity enters through third innovation moments. Define $T_i=E(\varepsilon_i\varepsilon\varepsilon')$, estimated from fitted VAR residual products. Conditional versions govern covariance of asset $i$ with variance news. Under conditionally Gaussian shocks these third moments vanish, so the specified volatility-news channel cannot price assets, even though conditional variance itself moves over time. Nonzero co-skewness is necessary here, but its existence does not establish that its price contribution is large.

## Internal consistency issues that affect reproduction

The PDF's covariance forecast algebra does not follow from its own BEKK equation. Equations (20), (23), (24), and Appendix B propagate covariance with $(\Delta+\Psi)\otimes(\Delta+\Psi)$. For the displayed recursion, the linear covariance expectation operator is instead

$
\mathcal L(X)=\Delta X\Delta'+\Psi X\Psi',\qquad L=\Delta\otimes\Delta+\Psi\otimes\Psi.
$

This follows immediately by taking conditional expectations of the innovation outer product. Using $(\Delta+\Psi)X(\Delta+\Psi)'$ adds two cross terms absent from BEKK. It is generally a different model, even in the scalar case: persistence is $\delta^2+\psi^2$, not $(\delta+\psi)^2$.

There is a second problem in equation (24), PDF page 17: the displayed unconditional covariance includes the discount factor $\rho$. For the stated stationary BEKK process, my algebraic reconstruction gives

$
\operatorname{vec}\bar V=(I-L)^{-1}\operatorname{vec}(PP'),
$

with no $\rho$. Discounting belongs in a present value of variance news, not in the unconditional covariance itself. With $T_{i,t}=E_t(\varepsilon_{i,t+1}\varepsilon_{t+1}\varepsilon_{t+1}')$ and the source's variance-news sum beginning at $s=1$, the corresponding reconstructed news matrix is

$
\operatorname{vec}S_{iv,t}=\rho(I-\rho L)^{-1}\operatorname{vec}(\Psi T_{i,t}\Psi'),\qquad V_{iv,t}=(a+\lambda_h)'S_{iv,t}(a+\lambda_h).
$

The initial $\rho$ arises from the first term of that sum; Appendix B appears to lose it when changing the index. These expressions are corrections derived from the displayed model, not formulas claimed to have generated the paper's tables. The paper also says sample-average fitted covariance estimates gave negligible differences, but does not provide those separate outputs. Without estimation code it is impossible to determine whether the computations used corrected formulas or the printed ones.

Reported tables also fail a simple reconciliation. Table 8 gives book-to-market's annualized market-covariance contribution per unit $\gamma$ as −1.331 percentage points. Multiplying by reported $\gamma=9.54$ gives approximately −12.70 points. Table 9's CAPM adjustment instead moves the unexplained return from 8.88% to 12.68%, a 3.80-point increase. Those printed values do not match the stated formula under the table's declared units. This discrepancy is much larger than rounding. Accordingly, the results below are identified as reported results; they have not been independently reproduced from mutually consistent equations and parameters.

## Estimation, inference, and a reconstructible workflow

Chen estimates the VAR–GARCH jointly by Gaussian quasi-maximum likelihood. Conditional normality is used for an objective function, not imposed as the true innovation distribution. Ignoring constants, maximize

$
\sum_t\ell_t=-\tfrac12\sum_t\{\log|V_t|+\varepsilon_{t+1}'V_t^{-1}\varepsilon_{t+1}\}.
$

Appendix C supplies analytical score recursions. Equivalently, for a parameter perturbation, the differential is $d\ell_t=\tfrac12\operatorname{tr}[(V_t^{-1}\varepsilon\varepsilon'V_t^{-1}-V_t^{-1})dV_t]-\varepsilon'V_t^{-1}d\varepsilon$. Differentiate the covariance recursion forward and the mean residual directly. Initial covariance is treated as exogenous and its parameter derivative as zero. The numeric initial covariance, optimization algorithm, parameter starting values, stopping criteria, and safeguards against alternative optima are not published.

The log-linearization constant is fixed at $\rho=0.9949$, corresponding to roughly 6% of wealth consumed annually. The source reports negligible changes for values in $[0.99,1]$. Once covariance dynamics and residual co-skewness are estimated, determine $\gamma$ from the unconditional moment that prices the market. This produces an exactly identified GMM system when combined with the QMLE scores. Because the pricing equation is quadratic in $\gamma$, a replication must document root selection and check identification rather than assume uniqueness.

Standard errors use a heteroskedasticity- and autocorrelation-consistent GMM covariance with Newey–West lags. Andrews' selection procedure chooses three lags in all systems. Use the delta method for nonlinear news loadings, pricing errors, and omitted-factor bounds, propagating estimation uncertainty in the VAR, covariance parameters, co-skewness, and $\gamma$. Gaussian inverse-Hessian standard errors alone are not the paper's inference method.

The empirical sequence is therefore: reconstruct monthly inputs and units; fit the three unrestricted VAR means with restricted BEKK dynamics; estimate third residual moments; construct cumulative return and variance news; fit market risk aversion; evaluate anomaly pricing errors; and carry joint uncertainty into Wald tests. A faithful-table exercise and a corrected-equation exercise should be distinguished explicitly because the supplied PDF does not fully reconcile them. There is no rolling estimation, out-of-sample validation, hyperparameter search over trading strategies, or transaction-cost model in this design.

## Forecastability and specification diagnostics

Schwarz criteria favor one VAR lag among orders one through three. However, residual tests reject the absence of serial correlation for the real bill return: the 11-lag statistic is 54.3 with reported p-value 0.00. At 12 lags, size and momentum also reject, with statistics 39.3 and 25.9, suggesting seasonality not captured by VAR(1). Estimated VAR eigenvalues lie within the unit circle. These facts support a stationary reduced form while warning that its innovation specification is imperfect.

In the book-to-market system, the next-month market forecasting coefficient on book-to-market is −0.118, standard error 0.058. The term-spread coefficient is 0.488, standard error 0.206. Market-return adjusted $R^2$ is only 2.0%; corresponding size and momentum systems give 1.4% and 0.8%. Dividend yield is highly persistent but does not significantly forecast next-month excess market return after controls.

Table 7's cumulative return-news loadings on the anomaly are 0.001 (standard error 0.068) for size, −0.061 (0.078) for book-to-market, and 0.047 (0.047) for momentum. None is significant. The book-to-market sign is a hedge sign rather than the sign needed for a positive premium when risk aversion exceeds one. Cumulative market-return loadings are about −0.2, consistent with partial mean reversion. Dividend-yield loadings are approximately 14–15 and significant, illustrating why cumulative effects cannot be inferred from one-step significance alone.

Table 6 estimates market residual skewness around −0.76 to −0.88 across systems. Size residual skewness is 0.714 (0.129); momentum is −1.807 (0.159). Standardized co-skewness of the anomaly innovation with squared market innovations is −0.256 (0.053) for size, 0.280 (0.104) for book-to-market, and −0.291 (0.051) for momentum. Book-to-market again performs well in market-uncertainty states. These are innovation moments, not raw portfolio-return skewness estimates. The model's final variance-news pricing contributions are reported as economically and statistically small.

## Reported pricing errors and their limits

Market-implied risk-aversion estimates are 9.69 (standard error 3.12) for size, 9.54 (3.12) for book-to-market, and 10.17 (3.22) for momentum. Table 9 reports the following annualized percentage pricing errors:

| Portfolio | No model | Conditional CAPM | Full intertemporal model | Full-model standard error | Full-model Wald / p-value |
|---|---:|---:|---:|---:|---:|
| Size | 2.89% | 2.27% | 2.94% | 2.20% | 1.79 / 0.18 |
| Book-to-market | 8.88% | 12.68% | 12.71% | 1.48% | 73.55 / rounded 0.00 |
| Momentum | 8.39% | 7.61% | 7.43% | 1.69% | 19.22 / rounded 0.00 |

These are fitted unconditional implications, so their first column differs from Table 1's sample means. The value pricing error increases after market adjustment because the portfolio has negative estimated market exposure. The full model makes little additional improvement. A normal 95% interval for the reported value error is approximately 9.81%–15.61%. Size is not rejected, but its original premium is already weak: nonrejection is not strong positive evidence that the model explains a reliable size effect. P-values printed as 0.00 are rounded, not literally zero.

Appendix D asks how strong an omitted factor would need to be. Under restrictive orthogonality assumptions—new information independent of the included forecasting system, covariance only with the anomaly among included variables, and no co-skewness with existing factors—a Cauchy–Schwarz-type argument bounds the omitted mimicking portfolio's Sharpe ratio using the unexplained return divided by anomaly volatility, with a covariance correction. Reported annualized lower bounds are 1.27 (0.14) for book-to-market, 0.63 (0.16) for momentum, and 0.22 (0.16) for size, versus a market Sharpe ratio around 0.54. These are conditional bounds, not universal impossibility results for omitted risks.

The transferable insight is to connect claimed state-variable premiums to forecastable investment-opportunity news and common preference restrictions. The reported rejection is narrower: the selected return/volatility-news system does not account for these historical value and momentum spreads. The stock-market wealth proxy, limited information set, Euler and budget approximations, residual seasonality, finite-sample Wald behavior, and the supplied version's unresolved algebra/table discrepancies all constrain stronger conclusions. A quantitative researcher should reconstruct and reconcile those pieces before treating the printed risk-aversion estimate or pricing errors as independently verified numerical targets.
