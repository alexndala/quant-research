# Do Arbitrage Pricing Models Explain the Predictability of Stock Returns?

Wayne E. Ferson and Robert A. Korajczyk (1995), *Journal of Business* 68(3), 309–349. Stable publication identifier: JSTOR 2353331. This note follows the published article, including the mimicking-portfolio and simulation appendix. The library PDF has a JSTOR cover, so printed page 309 is PDF page 2; add 307 to a PDF page number to obtain the printed page number.

[Source PDF](<../../Finance/PredictableReturns_FersonKorajczyk_1995.pdf>)

## Why this matters

Predictability of returns is not automatically evidence of mispricing. Expected compensation for common risks can vary with observable economic conditions, generating predictable returns even when prices satisfy a conditional asset-pricing model. The paper asks how much predictability standard factor models explain, rather than merely asking whether a forecast regression has a significant coefficient.

The main methodological contribution is a joint GMM system that estimates predictive regressions, conditional factor loadings, and predictable-variance ratios together. This supplies asymptotic uncertainty estimates for the ratios without treating estimated betas and fitted expected returns as known. The empirical comparison spans one-month, quarterly, annual, and two-year returns, and compares statistical principal components with prespecified economic factors.

The results favor a substantial common-risk interpretation of predictable portfolio returns, but not an exact model. Constant-beta specifications are rejected particularly at monthly and quarterly horizons over the full sample. Long-horizon results are much less precise, and the empirical system does not impose every cross-asset restriction required by a full equilibrium model. Moreover, the proposed variance ratios are not bounded fractions of total return variance. Reproducing their definition is essential before interpreting a figure as “percent explained.”

## Conditional pricing model and the object being explained

Let $Z_{t-1}$ be a $d=L+1$ dimensional vector containing a constant and $L$ predetermined instruments. Let $r_{it}$ be asset $i$'s simple return less the return from investing in, or rolling over, one-month Treasury bills over the same holding interval. Let $F_t$ be a $K$ dimensional vector of factor-mimicking portfolio excess returns.

The general conditional beta-pricing hypothesis in Section II is

$
E[R_{i,t+1}\mid Z_t]=\lambda_0(Z_t)+\sum_{j=1}^Kb_{ijt}\lambda_j(Z_t).
$

Conditional loadings are defined by a factor regression with residual orthogonal to the instruments and to the factors conditional on those instruments. After taking returns relative to the bill, the operational beta is the difference between the asset and bill loadings. The initial empirical specification keeps these excess-return betas constant while allowing factor risk premiums to vary with $Z$.

If factors are genuine excess returns of mimicking portfolios, the conditional premium associated with a factor is the conditional expected return of its mimicking portfolio. A nontraded macroeconomic variable's mean is not itself a risk premium. This motivates converting inflation and real-interest-rate factors into return portfolios before using them in the pricing tests.

The regression test, source equation (3), is

$
r_{it}=\alpha_{i0}+\sum_{p=1}^{L}\alpha_{ip}Z_{p,t-1}+\beta_i'F_t+u_{it}.
$

Exact conditional pricing with the specified constant betas implies both a zero intercept and zero coefficients on all instruments. The paper concentrates on the latter exclusion restriction, $\alpha_{ip}=0$ for $p\ge1$, because the question concerns variation in expected returns rather than the unconditional mean-return level. A model can capture time variation yet retain a constant pricing error.

A rejection is joint evidence against the chosen factor set, the constant-beta restriction, and other maintained specifications. It does not uniquely show missing risk factors: betas that vary with instruments can also create predictable residuals. Conversely, introducing extra factors can mimic the effects of varying loadings. The authors explicitly discuss this identification issue.

The horizons should be interpreted as distinct empirical pricing specifications. Betas and premiums need not be invariant when returns are compounded over longer intervals, and the representative decision interval implicit in the model changes. An annual result is not simply the same monthly model evaluated four times more slowly.

## Data, portfolios, horizons, and timing

Individual-stock data come from CRSP for NYSE and AMEX firms over 1926–1989. All available firm-month returns are used in factor extraction and mimicking-portfolio construction. The test assets are ten CRSP value-weighted size deciles, assigned by beginning-of-year equity market capitalization of the combined exchange universe, and twelve value-weighted industry portfolios formed from two-digit SIC codes following earlier published groupings. Industry weights are updated monthly.

The twelve reported industries are petroleum, finance, consumer durables, basic industries, food/tobacco, construction, capital goods, transportation, utilities, textiles/trade, services, and leisure. The article refers to earlier work for the exact SIC membership map; it does not reproduce a complete code-to-industry lookup or a modern CRSP share-code/delisting treatment. These are missing reconstruction inputs, not grounds to substitute an unrelated industry classification silently.

All analysis uses nonoverlapping returns. For horizon $h$, the asset's total return is

$
R_{i,t}^{(h)}=\prod_{s=1}^{h}(1+R_{i,t,s}^{(1)})-1,
$

and the bill benchmark is the corresponding compounded rollover return. Subtract the two total returns; do not simply compound monthly excess returns. Instruments are observed at the end of the preceding holding period. The longer-horizon regression therefore uses the same economic predictors observed less frequently, not averages of subsequent predictors.

The authors use arithmetic rather than log returns because portfolio returns are linear combinations of constituent arithmetic returns and the discrete-time pricing conditions concern wealth returns. They also find that the arithmetic-minus-log-return difference is itself predictable. Evidence for one return convention cannot automatically be transferred to the other.

Table 1's notes give the full-sample observations as January 1927–January 1988 for monthly returns, $T=733$; first quarter 1927–first quarter 1988 for quarterly returns, $T=245$; 1927–1988 annual returns, $T=62$; and 31 two-year observations over 1927–1988. For 1961 onward, the counts are 325 monthly, 109 quarterly, and 28 annual observations. These precise table definitions matter: the shorthand “1927–88” does not imply 744 monthly observations. Some later narrative refers to 61 annual observations, so model-specific effective samples should be checked against the underlying data rather than forcing that number onto every table.

Nonoverlap avoids mechanically induced serial correlation from shared holding-period returns. It sacrifices observations and does not guarantee independent returns, exogenous persistent predictors, or reliable asymptotic inference. The authors argue that efficiency gains from overlap can be limited for highly persistent instruments and prefer simpler sampling to a large estimated long-run covariance matrix in an already nonlinear system.

## Instruments and factor construction

The predetermined variables in Section IV.B are:

- **TB:** the one-month Treasury-bill yield from CRSP RISKFREE, lagged to the forecast origin.
- **VWYLD:** trailing-year index dividend payments divided by the preceding month-end CRSP value-weighted NYSE index level.
- **PLEV:** the mean level of the CRSP equally weighted stock index including dividends over the preceding twelve months, divided by its preceding month-end level. This is a ratio with this particular orientation, not a generic detrended price residual.
- **TERM:** lagged yield on the composite bond index with maturities above fifteen years less the yield for maturities of five to fifteen years.
- **QUAL:** lagged Baa corporate yield less Aaa corporate yield.
- **January indicator:** included for monthly and quarterly data, omitted for annual and two-year data.

TERM and QUAL are from the Ibbotson Corporate Bond Module. Excess returns use a different bill series, from Ibbotson Associates, representing the shortest-maturity bill with at least one month remaining. Using different bill data for the predictor and excess-return subtraction reduces mechanical shared-price-error correlation. It does not eliminate all measurement error.

The five economic factors are the S&P 500 return; a real short rate, defined as nominal one-month bill rate less CPI inflation; unexpected inflation; low-grade minus high-grade corporate bond returns; and long-government-bond minus one-month-bill returns. Expected inflation is nominal bill yield minus the fitted expected real bill return, with the latter estimated from an AR(12) of real bill returns. Unexpected inflation is realized CPI inflation less that expectation. The chapter does not provide a complete vintage/publication-lag treatment for CPI, or exact estimation-window rules for that auxiliary AR. Hence this is not established as a genuinely real-time forecasting dataset.

The stock market, default, and term factors are already return spreads and are used directly. For the two nontraded factors, the appendix first regresses individual stock returns on economic variables and lagged instruments, using all available data for each firm. The estimated factor loadings form $B$; the diagonal matrix $V$ contains estimated idiosyncratic return variances.

For factor $j$, with $B_{[j]}$ excluding its row, solve

$
\min_{w_j}w_j'Vw_j\quad\text{subject to}\quad
B_{[j]}w_j=0,\qquad\mathbf1'w_j=1.
$

This seeks a low-idiosyncratic-risk portfolio neutral to the other economic factors. It does not impose unit exposure to factor $j$ at this stage. Each month's eligible stock set can change, changing portfolio loadings. Combine that portfolio with the bill so that its own-factor beta is constant at the time-series average beta from the optimizations. In an implementation with nonsingular constraint matrices, the equality-constrained quadratic solution can be obtained from $V^{-1}C(C'V^{-1}C)^{-1}c$; this expression is an algebraic implementation aid, not additional empirical methodology reported in the paper. Singular cases, diagonal variance floors, and exposure-normalization safeguards are not specified by the authors.

For the statistical alternative, extract the first five asymptotic principal components from the $T\times T$ cross-sectional return moment matrix $rr'/N$, where $r$ contains individual-stock excess returns. Factors are ordered by eigenvalue. Missing firm histories are treated by averaging over available observations as described in Connor–Korajczyk; the exact pairwise weighting procedure is referred to that work. Factor signs and scale require a consistent convention, although rescaling does not alter the spanned factor space.

These factors and nontraded-factor loadings use the research sample, rather than being demonstrated prior-only trading signals. Factor portfolios' shorting, turnover, and costs are not evaluated. An investor backtest would require separate rolling estimation and feasibility rules beyond the published tests.

## The joint GMM system

Write the unrestricted expected excess return as $m_{it}=Z_{t-1}'\delta_i$, and the conditional expected factor vector as $E[F_t\mid Z_{t-1}]=\Gamma_i'Z_{t-1}$. The subscript on $\Gamma_i$ is important: the model is estimated asset by asset, so the procedure does not force all estimated factor premiums to be common across test assets.

A dimensionally explicit version of equations (4a)–(4f) is

$
u_{1,it}=r_{it}-Z_{t-1}'\delta_i,\qquad
u_{2,it}=F_t-\Gamma_i'Z_{t-1},
$

$
g_{3,it}=\left[(u_{2,it}u_{2,it}')\beta_i-F_tu_{1,it}\right]\otimes Z_{t-1},
$

$
u_{4,it}=Z_{t-1}'\delta_i-\theta_i,\qquad
u_{5,it}=Z_{t-1}'\Gamma_i\beta_i+\alpha_i-\theta_i,
$

$
u_{6,it}=u_{4,it}^2\,VR1_i-u_{5,it}^2.
$

Here $\theta_i$ centers the unrestricted expected return and $\alpha_i$ allows a constant level difference between unrestricted and factor-implied expected returns. Impose mean-zero moments for $u_1Z$, $u_2\otimes Z$, $g_3$, and $u_4,u_5,u_6$. The $g_3$ restrictions enforce a common constant conditional beta across the instrument-conditioned covariance equations. Because $E[u_1\mid Z]=0$ under its projection moments, using $F_tu_1$ rather than the demeaned factor innovation does not alter the intended covariance restriction in expectation.

Minimize $\bar g(\vartheta)'W\bar g(\vartheta)$ over the return-predictor, factor-predictor, beta, centering, intercept, and variance-ratio parameters. The paper uses iterated GMM and adjusts asymptotic covariance estimates using the Ferson–Foerster finite-sample correction. It does not enumerate optimizer settings, convergence tolerances, parameter starting values, or detailed covariance regularization rules. These are material inputs when the system is nearly singular.

There are $d(2K+1)+3$ moment conditions and $d(K+1)+K+3$ parameters per asset, leaving $KL$ overidentifying restrictions. The goodness-of-fit statistic uses this difference as its chi-squared degrees of freedom under the maintained asymptotic conditions. Asset-by-asset estimation keeps the system tractable but sacrifices cross-asset pricing restrictions and prevents fully pooled inference about the variance ratios.

The target ratio is

$
VR1_i=\frac{\operatorname{Var}(Z'\Gamma_i\beta_i)}
{\operatorname{Var}(Z'\delta_i)}.
$

A separate version replaces the factor-implied expected return with the predictable pricing residual to estimate

$
VR2_i=\frac{\operatorname{Var}(Z'\delta_i-Z'\Gamma_i\beta_i)}
{\operatorname{Var}(Z'\delta_i)}.
$

Thus $VR1$ compares the variance of model-implied predictable returns with the unrestricted predictable variance; $VR2$ measures residual predictability relative to that denominator. Neither denominator is total realized-return variance.

These are not orthogonal explained/residual shares. With $U=M+E$ for unrestricted, model, and residual predictable returns,

$
1=VR1+VR2+\frac{2\operatorname{Cov}(M,E)}{\operatorname{Var}(U)}.
$

Consequently, the ratios need not sum to one, and $VR1$ may exceed one even in population. Large ratios can indicate excess amplitude or offsetting components rather than a model explaining more than 100% of actual predictability. Near-zero unrestricted predictable variance also makes ratio inference unstable. The paper reports large standard errors in many such cases.

The introduction summarizes one-factor and five-factor models as capturing roughly 60% and 80% of predictability on average for industries. Those statements should be read as broad performance summaries, not universal bounded $VR1$ estimates: the published tables contain many values above one. A normalized diagnostic such as $VR1/(VR1+VR2)$ is useful for comparison but is still not an orthogonal regression $R^2$.

## Empirical results and uncertainty

Unrestricted monthly predictive regressions reject no predictability at 5% for ten of twelve industries and nine of ten size portfolios in the full sample; all twelve industries and ten size portfolios reject in the later sample. At quarterly frequency, seven of twelve industries and nine of ten size portfolios reject in the full sample. Joint heteroskedasticity-consistent Wald tests account for cross-portfolio correlation and strongly reject no predictability.

Table 1's bias-adjusted predictive $R^2$ values illustrate the changing scale. For the smallest-stock decile in the full sample they are 0.12 monthly, 0.10 quarterly, 0.18 annually, and 0.268 over two years. In the later sample they are 0.28, 0.34, and 0.28 at monthly, quarterly, and annual horizons. These use Kirby's correction for the coefficient of determination, not merely the usual degrees-of-freedom adjustment. Longer-horizon $R^2$ does not necessarily imply stronger statistical evidence because observations are much fewer.

With five principal components included, Table 2 still rejects exclusion of lagged predictors for many monthly and quarterly portfolios. Dropping the January dummy reduces full-sample monthly F-test rejections at 5% to six industries and the smallest size portfolio; in the later sample, two industries and the smallest size portfolio reject. Seasonal predictability is therefore important, but does not account for every rejection.

Finite-sample differences are pronounced at longer horizons. For full-sample annual basic-industry returns, Table 2 gives theoretical F and Wald $p$ values 0.022 and 0.014, versus bootstrap values 0.017 and 0.117. At the two-year horizon, consumer durables has theoretical Wald $p=0.003$ but empirical $p=0.195$. Treating small-sample chi-squared approximations as exact would materially change conclusions. Zeros printed to three decimals denote rounding, not literally zero probability.

Tables 3–4 report ratio estimates with adjusted asymptotic standard errors in parentheses. Selected full-sample results show both the economic comparison and its limitations:

| Model and asset | Horizon | $VR1$ (SE) | $VR2$ (SE) |
|---|---|---:|---:|
| One principal component, smallest size | Monthly | 0.279 (0.0932) | 0.312 (0.0798) |
| S&P 500, smallest size | Monthly | 0.0610 (0.0435) | 0.819 (0.113) |
| Five principal components, smallest size | Monthly | 0.599 (0.243) | 0.240 (0.131) |
| Five economic factors, smallest size | Monthly | 0.0980 (0.0761) | 0.688 (0.188) |
| One principal component, industry average | Quarterly | 0.799 (0.205) | 0.182 (0.157) |
| Five principal components, industry average | Quarterly | 1.04 (0.432) | 0.478 (0.320) |
| Five economic factors, industry average | Quarterly | 1.14 (0.443) | 0.511 (0.314) |

A standard error printed next to an average in these tables should not be interpreted as a newly constructed cross-asset pooled confidence interval. The underlying systems are estimated separately, and the authors emphasize their inability to conduct a fully cross-sectionally dependent pooled test.

The one-component model generally represents small-stock predictability better than the S&P 500 model. Conversely, for industries at longer horizons, the S&P model can perform better. The relative merits of statistical versus economic factors depend on the asset universe. Similar average performance does not mean identical factor exposures or identical performance in every size decile.

Examples also expose why the ratios require care. Table 3's full-sample monthly capital-goods $VR1$ is 6.76 with SE 6.17 in the one-component model; its $VR2$ is 3.35 with SE 4.18. These estimates do not establish extraordinary pricing success. Their large scale and uncertainty illustrate unstable amplitude decomposition and covariance effects.

For the one-principal-component model, the authors count 84 of 176 full-sample $VR1$ estimates as more than two standard errors from zero, compared with 44 $VR2$ estimates. In the later sample the corresponding counts are 106 and 36. These are descriptive, correlated counts across assets and horizons, not independent repeated trials supporting a binomial significance calculation.

Five-factor results generally improve fit, particularly for industries, but “five factors” has important exceptions. Annual GMM systems use four factors because the five-factor system is too large: the first four principal components, or the economic factors excluding the real-rate factor. The multi-factor ratio panels provide no two-year estimates. In monthly economic-factor GMM, the largest-size-decile system is singular; reported size and overall averages omit it. Do not infer a complete, uniformly estimated five-factor panel over every horizon from the introduction's shorthand.

## Simulations, robustness checks, and changing betas

The regression-test bootstrap uses 1,000 replications. Form the matrix $X=[r,F]$ of test-asset and factor excess returns. For each replication sample rows with replacement, preserving contemporaneous cross-asset/factor relationships. Keep the actual instruments in their original order. Regress simulated returns on the resampled factors and fixed instruments, and calculate F and Wald statistics. The empirical $p$ value is the fraction of simulated statistics exceeding the observed statistic.

This construction imposes no predictive relation with the instruments while retaining their observed persistence. It also removes conditional heteroskedasticity linked to those instruments and does not resample their stochastic histories. The authors acknowledge these limits. It is a bootstrap for the exclusion regression, not a comprehensive joint correction for all estimated-factor, persistent-regressor, and GMM-ratio uncertainty.

A separate 1,000-sample simulation communicated by Hameed generates independent AR(1) returns and predictors with autocorrelations matching the data. Its critical values support monthly and quarterly predictability and later-sample annual predictability, while full-sample annual and two-year evidence is weaker. This design omits heteroskedasticity, and the article does not provide all numerical simulation inputs or random seeds.

To address correlated multiple tests, the authors report Bonferroni bounds, multiplying the smallest marginal $p$ value by a stated test count. They also discuss approximate Bayesian odds favoring restricted models at longer horizons. Neither device transforms a failure to reject into proof that all predictability is rational. Factor-count, instrument-selection, and horizon comparisons remain interdependent.

Alternative multistep methods broadly confirm the GMM findings. One uses rolling beta estimates followed by cross-sectional regressions whose coefficients become factor-premium returns; it imposes common premiums across assets. Another obtains constant-beta fitted returns from time-series regressions, projects both fitted and residual components on instruments, and calculates variance ratios afterward. Alternative mimicking portfolios based on Breeden–Gibbons–Litzenberger methods also give similar impressions. Many detailed tables are described as available on request rather than printed, so the source does not permit independent reconstruction of every reported robustness number.

The mean time-series correlation of factor-implied and unrestricted expected returns is 0.806 for one-factor and 0.819 for five-factor models, ranging from below 0.4 to above 0.99. Across assets, the correlation between these tracking correlations and $VR1/(VR1+VR2)$ is 0.83 monthly, 0.85 quarterly, 0.65 annually, and 0.80 over two years. These corroborate broad rankings while leaving considerable asset-specific variation.

Allowing betas to be linear functions of the instruments makes the modified GMM system exactly identified. It does not clearly improve performance, and standard errors are large. Exact identification also removes the original overidentifying-restriction test; one cannot cite the absence of such a rejection as stronger model validation.

A cross-sectional decomposition attributes less than 1% of later-sample monthly predicted variation to direct beta movements, with interaction effects below one-third for each asset and usually near zero. For the full sample, direct beta effects remain small but beta-premium interaction effects can account for 40% or more. Quarterly calculations use sixty preceding quarters for beta estimation and attribute on average over 90% to premiums and under 10% to direct beta effects, with generally small interactions. These results concern different samples and decompositions; they do not justify a universal claim that varying betas never matter.

## Implications and reconstruction boundaries

The paper establishes substantial common-factor structure in the predictable component of historical portfolio returns. It also rejects an exact constant-beta explanation in important short-horizon samples. The innovation is the decomposition and joint estimation, not proof that all apparent anomalies are risk compensation.

A replication should preserve return arithmetic, bill rollover, horizon-specific samples, predictor timing, industry definitions, and the distinction between nontraded economic factors and return mimics. It should reproduce both $VR1$ and $VR2$, their standard errors, the goodness-of-fit restrictions, singular cases, and effective factor counts. Reporting only a normalized “percent explained” would conceal a central diagnostic of the model's amplitude and residual comovement.

Material unrecovered inputs include the exact historical data vintage, some raw series identifiers and release conventions, complete industry mapping, missing-observation principal-component implementation, GMM numerical settings, and details of unpublished robustness tables. The source supports a mathematically specified reconstruction subject to those gaps; it does not supply a turnkey out-of-sample trading strategy. No portfolio transaction costs, risk-management constraints, turnover limits, or implementable alpha backtest are reported. Those would be separate empirical questions rather than missing numbers to be invented.
