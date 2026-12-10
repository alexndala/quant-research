# The intertemporal capital asset pricing model with dynamic conditional correlations

Turan G. Bali and Robert F. Engle, *Journal of Monetary Economics* 57 (2010), 377–390. DOI: 10.1016/j.jmoneco.2010.03.002. Source: [ICAPM_EngleBali_2010.pdf](../../Finance/ICAPM_EngleBali_2010.pdf). Page pointers below refer to the 14-page PDF; printed pages are 377–390. The separate online supplement is referenced by the paper but was not available among the inspected source files.

## Why this matters

The empirical difficulty in the intertemporal CAPM is that the relevant explanatory variable is an asset's *conditional covariance* with the market and with changes in investment opportunities. A regression of realized returns on realized market returns answers a different question. Bali and Engle estimate the covariances with dynamic conditional correlation models and pool assets in a system whose risk prices are common across equations. Their contribution is evidence for a positive daily risk–return relation alongside compensation for exposure to changing investment opportunities.

This is an asset-pricing estimation design, not a demonstrated trading strategy. Its practical value is a specification for conditional expected returns and a framework for testing whether covariance risk commands a common price. The zero-intercept restrictions fail for some portfolio sorts even when the market-covariance coefficient is strongly positive. That distinction prevents a statistically significant slope from being mistaken for full validation of the model.

## Economic restriction and estimable equations

Let $R_{i,t+1}$ be the excess return on asset $i$ and $R_{m,t+1}$ the market excess return. With information available at $t$, define $h_{im,t+1}=\operatorname{Cov}_t(R_{i,t+1},R_{m,t+1})$. The empirical system is

$
R_{i,t+1}=C_i+A h_{im,t+1}+\sum_{j=1}^J B_j h_{iX_j,t+1}+e_{i,t+1},
$

where $h_{iX_j,t+1}=\operatorname{Cov}_t(R_{i,t+1},\Delta X_{j,t+1})$. Each asset has its own intercept; $A$ and the state-risk prices $B_j$ are common across assets. A common positive $A$ is consistent with positive aggregate relative risk aversion under the maintained ICAPM interpretation. Constant risk prices are an empirical restriction: the general intertemporal theory does not require them to be constant.

The pricing restriction is stronger than $A>0$: test $H_0:C_1=\cdots=C_N=0$ with the system Wald test. Nonzero intercepts may reflect omitted risks, incorrect covariance dynamics, or a failure of the pricing restriction; significance alone does not identify which.

Two kinds of state-variable control must remain separate. Tables 2–3 insert *lagged realized changes* in macro variables or implied volatility into the return equations. Tables 4–6 instead price *conditional covariances with next-period state changes*. A positive coefficient on yesterday's change in VXO can coexist with a negative price of covariance with tomorrow's volatility innovation. They represent different hypotheses, not conflicting estimates of the same parameter.

## Samples and factor construction

The individual-stock panel uses the then-current 30 Dow constituents, July 10, 1986–June 30, 2009, with 5,795 daily observations. Applying a later index membership list backward is a selection limitation: this is not a point-in-time reconstruction of Dow membership. The portfolio tests use ten value-weighted portfolios for each of size, book-to-market, momentum, industry, investment-to-assets, and return-on-assets. Their common sample is January 3, 1972–June 30, 2009, with 9,462 daily observations. These are different test panels, not one pooled panel of all stock and portfolio returns.

The market proxy in the reported main tables is the CRSP value-weighted NYSE/AMEX/NASDAQ return. Alternatives include NYSE, S&P 500, S&P 100, and Dow indexes. Additional stock-universe checks use S&P 500 and S&P 100 constituents. Return and covariance scaling must be consistent: the interpretation of a coefficient near two assumes decimal returns. Converting returns to percentage points multiplies returns by 100 and covariances by 10,000, changing the numerical risk-price coefficient.

Macroeconomic state variables are changes in the federal funds rate, the term spread between ten-year and three-month Treasury yields, and the default spread between BAA and AAA yields, using Federal Reserve H.15 data. These are observed yield changes; the design does not identify structural monetary-policy or credit shocks.

Financial factors include SMB, HML, and momentum, with momentum based on cumulative returns over months 2–12 before formation. Investment-to-assets and return-on-assets factors follow Chen and Zhang: low-minus-high investment and high-minus-low profitability constructions averaged across the corresponding component portfolios. Exact constituent screens, historical revisions, and daily factor reconstruction require the underlying data definitions and cited factor sources; the PDF alone is not a complete data release.

VXO is the principal volatility state variable because its history covers the stock sample beginning in 1986. It is the old S&P 100 option-implied volatility measure. The newer S&P 500-based VIX history begins in January 1990 and shortens the sample. Alternative volatility measures include GARCH volatility and the daily log high–low range, $\log P_t^{\max}-\log P_t^{\min}$. Detailed alternative-volatility results are assigned to the unavailable online supplement.

## Covariance estimation and system fitting

The procedure in Section 3.2, PDF pp. 5–6, first removes autoregressive components and fits univariate GARCH models to returns and state variables. A conventional residual-based representation is

$
h_{j,t+1}=\omega_j+\alpha_j\epsilon_{j,t}^{2}+\beta_j h_{j,t},\qquad u_{j,t}=\epsilon_{j,t}/\sqrt{h_{j,t}}.
$

This notation makes the mean adjustment explicit; implementations should reconcile the paper's notation for squared observations with the fitted mean equation. The article does not enumerate a universal autoregressive order for every series in the main PDF.

For each relevant asset–market or asset–state pair, estimate DCC dynamics. In the scalar-parameter form,

$
Q_{t+1}=(1-a-b)\bar Q+a u_tu_t'+bQ_t,\qquad
\mathcal R_{t+1}=\operatorname{diag}(Q_{t+1})^{-1/2}Q_{t+1}\operatorname{diag}(Q_{t+1})^{-1/2}.
$

Here $\bar Q$ is the sample covariance of standardized innovations. The conditional covariance supplied to the pricing equation is $h_{ij,t+1}=\sqrt{h_{i,t+1}h_{j,t+1}}\,\rho_{ij,t+1}$. Gaussian likelihood is used; the quasi-likelihood rationale requires correct conditional first and second moments, not necessarily exactly normal returns. The general exposition also discusses matrix/Hadamard coefficients; the operational estimation uses separate bivariate fits.

Reported first DCC coefficients are about 0.01–0.06 and persistence coefficients about 0.93–0.99, with stationarity enforced pair by pair. Those endpoint ranges are not a license to combine their maxima. Separate valid bivariate correlations do not guarantee that a matrix assembled from all pairs is positive definite. Consequently this estimator can support the paper's pairwise covariance regressors without automatically providing a valid large-dimensional covariance matrix for optimization.

Next fit seemingly unrelated regressions with the estimated conditional covariances, asset-specific intercepts, and common risk prices. The weighted specification scales each equation by its estimated conditional standard deviation. The authors describe corrections for heteroskedasticity, autocorrelation, and cross-equation dependence. Exact lag/kernel settings and a complete treatment of uncertainty in generated covariance regressors are not supplied in the main text; an attempted reproduction should record these choices and assess sensitivity.

A joint Gaussian GARCH-in-mean likelihood check estimates the Dow system in one step. Correlations are targeted, with starting values based on median estimates from the bivariate procedures. This checks sensitivity to the two-stage approach, but does not supply an out-of-sample validation period. Full-sample covariance targeting and coefficient estimation must not be presented as an investable historical forecast exercise.

## Principal results and what the restrictions reveal

Table 1, PDF p. 7, reports the baseline market-covariance coefficient and its $t$ statistic:

| Test assets | $A$ | $t$ | Joint zero-intercept $p$ value |
|---|---:|---:|---:|
| Size portfolios | 1.8558 | 5.07 | 0.21 |
| Book-to-market | 2.0546 | 5.29 | 0.11 |
| Momentum | 3.3187 | 8.68 | 0.00 |
| Industry | 1.8532 | 4.86 | 0.48 |
| Investment-to-assets | 1.5904 | 3.82 | 0.00 |
| Return-on-assets | 2.2464 | 6.09 | 0.00 |
| Dow stocks | 2.2139 | 7.53 | 0.96 |

Values printed as 0.00 are rounded small probabilities, not literal zero. The positive slope appears in every panel, but the baseline cannot jointly explain the momentum, investment, and profitability portfolios with zero intercepts. The Dow result is substantially more favorable to that restriction.

For economic scale, the authors use a long-sample daily market variance of approximately 0.0001. Multiplying by $A$ and 252 gives annual expected market premia of roughly 4.01%–8.37%. The shorter Dow sample uses approximately 0.00013 and yields about 7.24%. These calculations use rounded variances and arithmetic annualization, not estimated compound growth rates.

Additional S&P 500 and S&P 100 stock panels give $A=2.67$ ($t=6.21$) and $A=4.58$ ($t=7.50$), with zero-intercept $p$ values 0.95 and 0.91. Thus the headline “two to four” description is approximate. Joint one-step estimation for the Dow gives $A=2.86$ ($t=5.67$), zero-intercept $p=0.71$, against approximately 2.21 in the baseline two-stage fit.

Adding lagged macro changes leaves the Dow coefficient at 2.1424 ($t=7.27$). The lagged default-spread change coefficient is 2.1514 ($t=3.67$), while term-spread and fed-funds coefficients are not individually significant at conventional two-sided 5% levels. Adding lagged VXO changes gives $A\approx2.18$ ($t=7.40$) and a positive lagged-change coefficient 0.0181 ($t=3.53$). These are conditional-return controls, not state-covariance risk prices.

With macro *covariances*, Table 4 reports Dow $A=2.5524$ ($t=5.87$), default-spread covariance price 11.884 ($t=3.58$), term-spread covariance price −2.5583 ($t=-3.67$), and insignificant fed-funds covariance price −0.1403 ($t=-0.32$). The market price remains positive for momentum and ROA panels, but their joint intercept tests still reject. The signs imply higher required returns for default-spread exposure and lower required returns for term-spread exposure under the maintained model; they do not establish causal effects of changing the spreads.

Table 5, PDF p. 12, finds uneven support for financial-state risks. For the Dow SMB/HML/MOM specification, $A=2.7215$ ($t=5.75$), the HML covariance price is 8.5071 ($t=2.72$), and the momentum covariance price is 3.9670 ($t=2.01$); SMB is insignificant. In the IA/ROA specification, $A=3.5959$ ($t=8.67$), IA is 17.886 ($t=2.49$), but ROA is insignificant ($t=0.68$). HML, IA, and ROA receive support across parts of the table, not in every cell. For momentum portfolios the SMB/HML/MOM specification gives $A=2.3999$, below the range stated in the surrounding prose. The table should govern replication.

Finally Table 6, PDF p. 13, prices covariance with next-day changes in implied volatility. The Dow estimate is $A=1.5712$ ($t=4.02$) and volatility-covariance price −0.3073 ($t=-2.60$), with intercept $p=0.98$. Momentum gives −0.7550 ($t=-4.30$), while ROA gives −0.5183 ($t=-2.79$). The economic mechanism is hedging demand: an asset paying off when volatility rises can insure an adverse shift in opportunities, reducing its required expected return. ROA's zero-intercept test still rejects; momentum's printed $p=0.07$ is borderline rather than definitive acceptance.

## Reproduction priorities and limits

A faithful implementation needs synchronized daily returns, state changes, historical factor definitions, consistent units, and explicit alignment of $t$-dated conditional covariance forecasts with $t+1$ returns. It should retain separate results for direct lagged-state controls and state-covariance pricing, reproduce all intercept tests, and compare weighted SUR with joint estimation. It should report DCC persistence, initialization, likelihood convergence, and sensitivity to conditional mean specifications and covariance targeting.

A stronger extension would reconstruct point-in-time constituents, estimate recursively, evaluate held-out return forecasts, propagate first-stage estimation error, and examine structural changes across crises. Those are proposed improvements, not results demonstrated here. The PDF does not provide code, complete optimization settings, or the separate supplement. There are no transaction-cost-adjusted strategy returns or portfolio-allocation gains to reproduce. The central supported finding is a robust positive common market-covariance price within these historical systems, combined with more qualified and specification-dependent evidence about additional state risks.
