# Higher-Order Terms in Bivariate Returns to International Stock Market Indices

Kirt C. Butler and Katsushi Okada, *Multinational Finance Journal* 12(1/2), 2008, pp. 127–155. [Source PDF](<../../Finance/InternationalStockMarkets_ButlerOkada_2008.pdf>). All 30 PDF pages were read, including all parameter and diagnostic tables; the final page contains a reproduction notice. References below use printed journal pages.

## Why this matters

A domestic investor's international diversification problem is naturally bivariate: domestic equity and the rest of the world. Modeling two national markets in isolation does not give the same opportunity set. Butler and Okada investigate how many daily lags are needed in conditional means and variances for domestic/world-ex-domestic index pairs.

Their contribution is an empirical lag-specification study within a constant-conditional-correlation VARMA-EGARCH family. First-order VAR or VMA mean models appear adequate, while second-order volatility dynamics improve the Emu and Japan pairs. UK and US pairs can be represented more parsimoniously with first-order volatility dynamics. The paper does not establish that the richer models improve realized portfolio utility, net returns, VaR forecasts, or out-of-sample covariance predictions. It explicitly leaves economic significance for later work.

The implementation needs care because the article contains inconsistent coefficient descriptions and several diagnostic-formula errors. The model structure is reconstructible, and the large tables provide useful targets, but reproducing printed significance marks mechanically would not be a reliable validation standard. This note distinguishes the intended model, reported numerical outcomes, and corrections required for a coherent implementation.

## Data, clocks, and aggregation

The four domestic markets are the Emu, Japan, the UK, and the US. Each is paired with the corresponding MSCI value-weighted world-ex-domestic official price index. The stated common coverage is February 1, 1996–December 31, 2002, and returns are continuously compounded daily local-currency returns. These markets account for about 90% of the MSCI capitalization represented in the study.

Local-currency index returns are used to approximate the perspective of a domestic investor hedged against currency risk. This does not provide the actual return of a financed currency-hedging strategy: forward points, hedge timing, rebalancing, and hedge costs are not modeled. Price indices also should not be silently replaced by dividend-reinvested total-return indices.

Domestic holidays can create a zero or missing local-index return while other markets trade. The authors aggregate the domestic nontrading interval into its next trading day and aggregate the corresponding world-ex-domestic log returns over the same interval. This retains one paired observation for that domestic trading interval. It does not synchronize all constituent exchanges to a common instant. The four country pairs can therefore have different calendars and numbers of observations.

Table 1 reports 1,304 paired observations for Emu, 1,702 for Japan, 1,745 for the UK, and 1,740 for the US. The considerably shorter Emu count is not fully reconciled with the broad date statement. The underlying index identifiers, exact first usable dates for each pair, and a machine-readable holiday calendar are not supplied. A replication should construct an explicit paired-date ledger and reconcile these counts before fitting models.

Daily domestic/world-ex-domestic standard deviations are respectively 1.54%/1.28% for Emu, 1.34%/1.36% for Japan, 1.21%/1.16% for the UK, and 1.28%/1.01% for the US. Contemporaneous correlations are 0.6693, 0.1743, 0.6319, and 0.4229. All eight return series have significant excess kurtosis, ranging from 1.1178 to 2.4434; seven sample skewness values are negative.

Closing-time differences matter. Domestic Japan returns correlate 0.3103 with the previous observation's world-ex-Japan return, exceeding the contemporaneous 0.1743. Corresponding lagged-world correlations are 0.2062 for Emu and 0.1821 for the UK. In the opposite direction, world-ex-US returns correlate 0.4006 with the previous US return. These are evidence of return-clock effects and delayed incorporation, not by themselves causal estimates of economic contagion.

The study examines partial autocorrelations and cross-correlations through three lags. The world-ex-domestic return series have first-order autocorrelations around 0.11–0.14, whereas domestic autocorrelations are generally smaller. This motivates modeling the conditional mean before interpreting covariance dynamics. Ignoring those lags can make asynchronous mean effects look like contemporaneous risk relationships.

## Model specification

Let $R_t=(r_{x,t},r_{y,t})'$ denote the paired domestic and world-ex-domestic log returns. Let $h_t=(h_{x,t},h_{y,t})'$ contain conditional **variances**, and define $D_t=\operatorname{diag}(\sqrt{h_{x,t}},\sqrt{h_{y,t}})$. The innovation vector is $e_t=R_t-\mu_t$ with conditional covariance

$
S_t=D_tCD_t,\qquad C=\begin{pmatrix}1&\rho\\\rho&1\end{pmatrix},\qquad |\rho|<1.
$

Thus $S_{xy,t}=\rho\sqrt{h_{x,t}h_{y,t}}$. Variances and covariances vary even though conditional correlation is constant. An unconditional correlation of raw returns is not the fitted parameter $\rho$.

The conditional mean is

$
\mu_t=a_0+\sum_{j=1}^u A_jR_{t-j}+\sum_{j=1}^vM_je_{t-j}+\Theta h_t.
$

Each $A_j$ and $M_j$ is a $2\times2$ matrix. The source writes a general variance-in-mean matrix, but the final table reports one own-variance loading for each return equation. The practical final specification therefore has two such coefficients unless a fuller cross-variance-in-mean extension is deliberately added. Because $h_t$ is recursively measurable from past information, this term is a conditional predictor rather than a contemporaneous realized-volatility input.

Define componentwise standardized innovations $z_{i,t}=e_{i,t}/\sqrt{h_{i,t}}$ and asymmetric news transformations

$
g_{i,t}=\gamma_i z_{i,t}+|z_{i,t}|-E|z_{i,t}|.
$

Under the fitted standard Gaussian innovation convention, $E|z|=\sqrt{2/\pi}$. Let $g_t=(g_{x,t},g_{y,t})'$. The log-variance recursion is

$
\log h_t=\omega_0+\sum_{j=1}^p\Omega_j\log h_{t-j}+\sum_{j=1}^q\Lambda_jg_{t-j}.
$

Here $p$ counts lagged log-variance terms and $q$ lagged news terms, matching this paper's notation. This ordering must be translated if software uses the reverse convention. Each coefficient matrix allows both own-market and cross-market effects. Log variances avoid nonnegativity restrictions on individual coefficients, but do not automatically guarantee stable dynamics, finite moments, or an invertible filter.

A negative $\gamma_i$ means a negative standardized shock produces a larger transformed news value than a positive shock of the same magnitude. Whether that raises a particular destination variance also depends on the relevant $\Lambda_j$ coefficient. A negative cross-news coefficient can reverse the response. Consequently, signs of $\gamma$ alone are not a complete statement about every cross-market volatility spillover.

A first-order mean model can be either VAR(1), with $v=0$, or VMA(1), with $u=0$. The final models use VMA(1), so recursively evaluate $e_t=R_t-a_0-M_1e_{t-1}-\Theta h_t$. Retaining both VAR and VMA terms in a search model can introduce identification and near-cancellation problems. A general implementation needs stability/invertibility checks and a consistent parameterization; the article does not supply all such constraints.

## Estimation and the robust covariance matrix

The paper jointly estimates parameters by maximizing a Gaussian log likelihood using BFGS. With the notation above, the per-observation criterion, up to a constant, is

$
\ell_t(\vartheta)=-\frac12\left[\log|S_t|+e_t'S_t^{-1}e_t\right].
$

At each objective evaluation, recursively compute the mean, residual, variance, and standardized news terms. A legal correlation parameterization such as $\rho=\tanh\eta$ is an implementation option, not one reported by the authors. Initial residuals, initial log variances, burn-in, likelihood conditioning, parameter starts, optimizer tolerances, and treatment of failed optimizations are not specified completely in the source.

The authors interpret Gaussian estimation under nonnormality as quasi-maximum likelihood. This is justified under suitable correct conditional-moment specification and regularity conditions; arbitrary misspecification is not cured merely by naming an estimator QML. The final residual normality rejections make robust inference appropriate, but do not establish that every required moment or stability assumption holds.

Let $s_t=\partial\ell_t/\partial\vartheta$, $A=-T^{-1}\sum_t\partial^2\ell_t/\partial\vartheta\partial\vartheta'$, and $B=T^{-1}\sum_ts_ts_t'$. The standard sandwich covariance is

$
\widehat{\operatorname{Var}}(\widehat\vartheta)=T^{-1}A^{-1}BA^{-1}.
$

The printed definition below equation (2) puts a minus sign on the score outer-product matrix as well as on the Hessian average. That would produce the wrong covariance sign. The score outer-product matrix must be positive semidefinite, as in the expression above. If score dependence remains, a suitable long-run covariance estimator would be an additional modeling choice; the article does not fully specify such an extension.

For joint restrictions $R\vartheta=r$, the robust Wald statistic is

$
W=(R\widehat\vartheta-r)'[R\widehat{\operatorname{Var}}(\widehat\vartheta)R']^{-1}(R\widehat\vartheta-r).
$

Its reference degrees of freedom equal the number of independent restrictions. Equation (8)'s scalar squared-difference-over-variance form is insufficient for a vector of higher-order coefficients without this matrix generalization. Extremely large reported Wald statistics should prompt Hessian, identification, and numerical-conditioning checks rather than be taken as self-validating evidence of economic importance.

## Model search and diagnostics

The maximum lag is three in each of the four orders. A full grid with each order from zero through three has $4^4=256$ tuples. The authors reduce the search by considering mean orders with EGARCH(1,1) fixed and volatility orders with VARMA(1,1) fixed, nominally two grids of sixteen specifications. This is a computational shortcut, not a proof that mean and variance specifications are statistically independent. The grids share one tuple, and some constant-news variance cases are not estimated as distinct useful models.

The selection rule favors the most parsimonious model whose residual diagnostics do not reject. Mean specifications are compared through Ljung-Box and multivariate portmanteau behavior; variance specifications through ARCH and sign/size-bias diagnostics, supplemented by robust Wald tests for higher-order terms. It is not an AIC/BIC search, a cross-validation exercise, or a held-out forecast competition.

The intended diagnostic set comprises:

- Residual autocorrelation and cross-correlation through lag twenty, with Ljung-Box-type statistics.
- A multivariate portmanteau test using residual covariance matrices through lag twenty.
- ARCH LM tests, principally through lag four because candidate models have at most third-order terms.
- Engle-Ng sign and size bias tests of whether lagged shock signs and magnitudes predict squared standardized residuals.
- Ljung-Box diagnostics on squared standardized residuals.
- Marginal Kolmogorov normality checks and Mardia multivariate skewness and kurtosis checks.

For a scalar residual series, the Ljung-Box statistic is $Q_L=T(T+2)\sum_{k=1}^L\widehat\rho_k^2/(T-k)$. The multivariate statistic uses lag covariance matrices and a joint normalization. Scalar marginal and multivariate statistics should not automatically share identical reference degrees of freedom. The article inconsistently states $4[L-(u+v)]$ for individual $Q$ statistics and also prints a different sign convention in some table notes. The reported scalar $Q$ values and significance marks do not reconcile simply with the blanket four-times rule. Exact printed p-values are therefore not a safe target without the original code.

In the Engle-Ng auxiliary regression, the intercept is a nuisance parameter; the meaningful no-bias restriction sets the three sign/size slopes to zero. The paper includes the intercept in its written null while giving three degrees of freedom, which is inconsistent. Similarly, a conventional ARCH LM uses sample size times the ordinary auxiliary-regression $R^2$, not an adjusted $R^2$; the source's wording switches that distinction. A replication should implement coherent tests and label departures from the printed formulas.

Selecting a model because all these tests are insignificant does not establish correctness. Repeated tests over many lag specifications affect size, finite-sample power varies, and remaining tail misspecification can coexist with weak residual autocorrelation. The paper supplies descriptive diagnostics but no correction for the entire specification-search process.

## Reported lag-selection evidence

The univariate MA(1)-EGARCH(1,1) baselines have own log-variance persistence estimates from 0.956 to 0.983 and positive news coefficients from 0.057 to 0.175. Every asymmetry coefficient is negative and significant in that baseline. Adding a second variance lag gives significant higher-order terms for four of eight series, but does not repair all residual problems.

For the bivariate volatility search, the UK and US first-order specifications are reasonably well behaved under the main diagnostics. For Japan, the first-order domestic ARCH LM statistic is 31.6, with reported p-value rounded to 0.000. An EGARCH(2,2) lowers it to 4.2, p=0.376, while the world-ex-Japan counterpart is 4.9, p=0.296. EGARCH(1,3) also works; the authors choose (2,2) as their parsimonious representation. The second-order joint Wald statistic is 643.1 in the search table and 684.55 in the final refit, so those numbers should not be conflated.

For Emu, first-order domestic ARCH LM is 11.0, p=0.026. EGARCH(2,1) lowers it to 7.1, p=0.129, while the world-ex counterpart is 5.0, p=0.288. The domestic joint-bias test remains significant: 14.2, p=0.003. Adding further lags does not consistently eliminate that asymmetry misspecification. “Second-order terms help” is therefore more accurate than “the Emu model passes all diagnostics.”

The mean search finds VAR(1) and VMA(1) broadly comparable. The authors select VMA(1), following prior work. For the VMA(1) search fit, multivariate portmanteau p-values are 0.512 for Emu, 0.268 for Japan, 0.370 for the UK, and 0.323 for the US. Some individual marginal tests remain less favorable, particularly Emu. Higher-order mean coefficients can be jointly significant even where residual-whiteness diagnostics do not justify a larger model. The authors prioritize parsimony and diagnostic adequacy over retaining every statistically nonzero coefficient.

The chosen specifications are:

| Domestic/world-ex pair | Conditional mean | Log-variance dynamics |
|---|---|---|
| Emu | VMA(1) | EGARCH(2,1) |
| Japan | VMA(1) | EGARCH(2,2) |
| UK | VMA(1) | EGARCH(1,1) |
| US | VMA(1) | EGARCH(1,1) |

## Final estimates and remaining misspecification

Table 6 reports positive lagged-world shock coefficients in the Emu, Japan, and UK domestic mean equations: approximately 0.321, 0.301, and 0.226. The US-to-next-world-ex-US mean coefficient is 0.319. These directions fit closing-time differences. Some narrative values differ slightly from the table—for example the Emu cross coefficient is described as 0.319 elsewhere—so the displayed table should be retained as the numerical target, not silently averaged with prose.

For UK and US, own first-order log-variance persistence is high. In the UK variance equations the own coefficients are 0.931 and 0.884; in the US pair they are 0.917 and 0.970. Cross terms and news terms also enter, so a scalar coefficient near one is not a complete multivariate stationarity assessment. For higher-order pairs, check the eigenvalues of the full log-variance companion recursion rather than summing selected own coefficients alone.

The Japan table includes a large negative first-lag cross-variance coefficient of −1.892 and an offsetting second-lag coefficient of +1.839. The discussion prints the latter with a negative sign while describing cancellation. The table's positive sign is consistent with that cancellation claim. Such opposite-signed distributed lags can arise in a fitted filter, but their separate economic interpretation requires caution.

The variance-in-mean terms are generally insignificant. The Japan domestic coefficient, 7.444, is marked significant at 5% in Table 6, even though the general discussion characterizes these effects as absent. That isolated coefficient is not an established general risk-return relationship. The article does not supply confidence intervals or economic utility calculations for it.

Final multivariate portmanteau statistics are 74.230, 78.336, 75.543, and 76.972 for the four pairs and are reported as insignificant. The domestic Emu joint-bias statistic remains 14.163 and significant. Table 6 also prints ARCH LM rejections for domestic Emu and Japan, whereas the prose characterizes the remaining ARCH problem more narrowly as a Japan lag-three issue. The table does not clearly identify one common lag for every displayed `LML` entry. These discrepancies limit exact reconstruction of the diagnostic claims.

Normality is clearly not achieved. Final Mardia kurtosis statistics are 10.078 for Emu, 9.477 for Japan, 10.622 for the UK, and 9.535 for the US; the Gaussian bivariate population kurtosis is eight. All four multivariate skewness and kurtosis tests reject at the stated 1% level. World-ex-domestic marginal residuals also reject normality. Improving variance dynamics has not transformed the innovations into a validated joint Gaussian distribution.

The constant conditional correlation estimates themselves are not reported in the final coefficient table. That is a material missing input for reconstructing conditional covariance forecasts, even though the source specifies the CCC structure. A researcher must reestimate them from the data rather than substitute raw-return correlations or assume a value from another study.

## Reimplementation and interpretation limits

To rebuild the experiment, obtain the exact domestic and world-ex-domestic price indices, construct log returns on matching domestic trading intervals, and reconcile sample counts. Fit the univariate benchmarks, then the two reduced candidate grids, using the same residual recursion and Gaussian conditional covariance convention. Use positive-semidefinite sandwich covariance estimates and coherent joint Wald and residual diagnostics. Retain objective values, convergence status, parameter transformations, Hessian conditioning, and stability/invertibility checks for each candidate.

The source permits reconstruction of the model family and broad search logic, but not the original executable fit. It lacks a complete data vintage, final conditional correlations, exact initialization and optimizer controls, consistent diagnostic degrees of freedom, and a fully reproducible tie-break among similarly adequate specifications. Reestimating under corrected test definitions may select a different lag order; that would not automatically mean the implementation is wrong.

The economic lesson is limited but useful: first-order conditional means can absorb much of the asynchronous lead-lag structure, while conditional variance may still need more than one lag in selected international pairs. A first-order model should therefore be treated as an empirical simplification to test, not a universal property. The authors' cited 50–200 basis-point welfare gains from volatility timing belong to other studies comparing conditional with unconditional models. They are not gains demonstrated for these higher-order models. This article supplies no portfolio holdings, transaction-cost assumptions, rebalancing policy, out-of-sample loss comparison, or realized diversification improvement attributable to its extra lags.
