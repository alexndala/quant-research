# Risk and Return in an Equilibrium APT: Application of a New Test Methodology

Gregory Connor and Robert A. Korajczyk, *Journal of Financial Economics* 21 (1988), 255–289. Received June 1986; final version March 1988. [Source PDF](<../../Finance/EmpiricalAPT_ConnorKorajczyk_1988.pdf>). Page references below use printed journal pages; PDF page 1 is journal page 255.

## Why this matters

An empirical factor model can reduce pricing errors while becoming easier to reject statistically. Adding informative factors reduces residual noise, increasing the precision with which small remaining intercepts are measured. Consequently, the fraction of significant alpha tests is an unreliable ranking of nonnested asset-pricing models. This paper demonstrates that distinction with large stock panels, an estimated-factor APT, and the size and January effects.

The methodological contribution combines asymptotic principal components (APC), a residual-variance-weighted refinement, and multivariate pricing tests feasible with roughly 1,700 securities but only 60 monthly observations per estimation period. The main empirical result is narrower than “APT prices stocks”: five estimated factors substantially explain the size-related January pattern, but nonseasonal mispricing and individual-stock January mispricing remain. A stronger restriction from an intertemporal equilibrium model is rejected.

## Pricing model and what is identified

For a countably infinite asset universe, write returns as

$
r_t=E(r_t)+Bf_t+\epsilon_t.
$

Here $B$ contains constant factor sensitivities, $f_t$ is a mean-zero vector of $k$ pervasive innovations, and $\epsilon_t$ is idiosyncratic. The assumptions include $E(\epsilon_t\mid f_t)=0$, bounded eigenvalues of the idiosyncratic covariance matrix $V^n$, and a uniformly bounded inverse of $B^{n\prime}B^n/n$. The latter requires sufficiently strong cross-sectional factor variation. The cross-sectional average idiosyncratic variance must converge. Relevant temporal restrictions on idiosyncratic errors are needed for the cross-product argument; arbitrary persistent common residual structure would defeat it.

The equilibrium APT imposes the exact relation

$
E(r_t)=r_{Ft}\mathbf1+B\gamma_t,
$

where $r_{Ft}$ is the riskless return and $\gamma_t$ is the vector of time-varying risk premiums. This is stronger than the approximate pricing relation furnished by arbitrage alone. With $R$ the $n\times T$ matrix of excess returns,

$
R=BF+E,\qquad F_{\cdot t}=\gamma_t+f_t.
$

The statistical procedure identifies realized factors plus premiums, not their separate components. A factor's unconditional sample mean is therefore not a complete description of its conditional price of risk. Allowing $\gamma_t$ to vary does not allow $B$ to vary: constant sensitivities remain a central maintained restriction. Nor does the statistical model identify the economic state variables or marginal-utility process responsible for the premiums.

The first $k$ eigenvectors of the **uncentered** time-by-time matrix

$
Q=R'R/n
$

form a $k\times T$ factor estimate $G$. Theorem 1 states $G=L^nF+\phi^n$, with $L^n$ nonsingular and $\phi^n\to_p0$ as $n\to\infty$ for fixed $T$. Factors are identified only up to nonsingular transformation. This is why comparisons must concern the factor span and fitted returns, not the label or sign of an individual component.

Do not replace this calculation with PCA of a demeaned return covariance matrix. Means and time-varying premiums are part of $F$ here. In the illustrative one-factor, two-date case, cross-sectional averaging makes the matrix converge to a rank-one factor product plus a scalar diagonal matrix; the leading eigenvector recovers the realized factor direction. Bounded residual dependence permits diversification even though residuals need not be independent across securities.

## Residual-weighted APC refinement

Section 3.2 links PCA to factor analysis. Under a strict factor model, scaling each asset by its idiosyncratic standard deviation changes residual covariance to the identity. The same idea extends to an approximate factor structure when the scaled residual covariance has bounded eigenvalues.

A feasible implementation is:

1. Extract $G$ from $R'R/n$.
2. Regress each asset's excess returns on $G$ and a constant; estimate its residual variance $\hat v_i$.
3. Form $R^*=\operatorname{diag}(\hat v_i)^{-1/2}R$.
4. Extract factors again from $R^{*\prime}R^*/n$.

This is an efficiency refinement, not a new pricing restriction. The authors find virtually identical results in their large samples and do not report the full iterative tables. The proof motivating improved efficiency uses true residual variances, whereas feasible variances are estimated with fixed $T$. Ordinary time-series consistency cannot justify treating those estimates as known when only $n$ tends to infinity. Thus the refinement may help smaller panels but is not guaranteed to dominate in finite samples. The paper does not supply a numerical stopping tolerance for repeated reweighting; reproducing the explicitly described initial and reweighted extraction is preferable to inventing one.

## Sample and factor diagnostics

The study uses monthly NYSE and AMEX stock returns from CRSP over four separate five-year periods: 1964–1968, 1969–1973, 1974–1978, and 1979–1983. Each period has $T=60$. Securities must have no missing returns throughout that period. Sample sizes are respectively 1,487, 1,720, 1,734, and 1,745. This excludes approximately 30% of the contemporary CRSP universe; average monthly available populations are 2,151, 2,474, 2,567, and 2,341. Complete-record selection is a material coverage limitation, especially for entry, exit, and distress. The source does not provide a modern delisting-return reconstruction or security-filter code.

The riskless series is the one-month Treasury bill return from Ibbotson Associates. CAPM benchmarks use CRSP equal-weighted and value-weighted NYSE/AMEX portfolios. Five- and ten-factor APT versions are evaluated. The paper does not estimate the number of factors with an information criterion or held-out predictive validation; these are specified alternatives.

Table 1 rescales the factors so that the CRSP equal-weighted portfolio has loading one on every factor. Such rescaling leaves fitted values, intercepts, and $R^2$ unchanged. The first factor explains 98.3%, 99.5%, 99.3%, and 99.4% of equal-weighted index variation. Its corresponding value-weighted $R^2$ values are 68.2%, 81.6%, 65.1%, and 84.8%; five factors raise them to 89.7%, 94.3%, 96.6%, and 94.6%. The strong fit to the equal-weighted index is therefore not interchangeable with strong fit to the value-weighted market.

For low-grade corporate bond excess returns, the first factor explains about 7%–40% of variation and five factors about 35%–59%. For long-government-bond excess returns, the ranges are approximately 0%–11% and 18%–49%. These are span diagnostics. Correlation with market and macro-related portfolios is necessary encouragement for economic interpretations, but does not prove identical cross-sectional prices of risk to an observed-macroeconomic-factor model.

Table 3 tests factor means and January effects. The joint test of five unconditional means has p-values 0.026, approximately 0.08, 0.761, and 0.623. Failure to reject zero premiums in short periods is not evidence that economically relevant factors are unpriced: the equal-weighted stock index itself often fails the same test. Joint tests of January versus unconditional premiums reject strongly across the subperiods, supporting the motivation for seasonal risk premiums.

## Factor-recovery simulation

The simulation in section 3.3 fixes the first five 1979–1983 APC factors as the “true” $5\times60$ matrix $F$. Asset loadings and residual variances come from OLS regressions on those factors. Synthetic returns are $BF+E$ for 1,745 securities. Residuals are temporally independent, but cross-sectionally generated in an asset ordering by

$
\epsilon_{it}=\rho\epsilon_{i-1,t}+\eta_{it},\qquad i\ge2,
$

with normal innovations scaled to match estimated individual residual variances. The parameter grid is $\rho=0,0.1,0.3,0.5,0.7,0.8,0.9$, with ten replications for each value. The source does not provide seeds or a full initialization routine. A reconstruction must document the first residual and innovation-variance implementation, including feasibility of variance matching under heterogeneous variances.

For each draw, re-extract five APC factors and regress **each estimated factor on all five true factors**. Rotation makes one-to-one component correlations inappropriate. Table 4 reports mean, maximum, and minimum regression $R^2$ across the ten replications. At $\rho=0$, mean $R^2$ values are 0.997, 0.986, 0.977, 0.965, and 0.960. At $\rho=0.9$, they deteriorate to 0.957, 0.866, 0.797, 0.573, and 0.662. Small higher-order factors are most vulnerable to extreme residual dependence.

Estimated annualized average intercept bias is tiny in this calibration: approximately −0.21 basis points at $\rho=0$, −0.27 at 0.5, and −1.49 at 0.9. These are basis points per year, not percentage points. In the actual 1979–1983 sample, average within-three-digit-industry residual correlation is 0.115 across 15,364 correlations, much closer to modest-dependence cases. Nevertheless, ten simulations and one calibrated factor span are limited evidence; they do not establish uniformly negligible generated-factor error under every alternative structure.

## Pricing regressions and finite-sample tests

The basic multivariate regression is

$
R=\alpha\mathbf1_T'+BG+E.
$

The exact pricing restriction is $\alpha=0$. Rotation of the factors changes loadings but not the intercept. Estimated-factor error can bias the intercept; the simulation is used to argue that this bias is small for their sample sizes. It does not make the factors literally observed.

The seasonal regression is

$
R=\alpha_{NJ}\mathbf1_T'+\alpha_JD'+BG+E,
$

where $D_t=1$ in January. The paper calls $\alpha_J$ January-specific mispricing. In this parameterization it is the **increment relative to other months**; the full fitted January intercept is $\alpha_{NJ}+\alpha_J$. Keep that distinction when reconstructing tables or plotting seasonal alphas.

To avoid inversion of an approximately $1,700\times1,700$ sample residual covariance matrix with 60 observations, the authors use two designs. First, rank complete-record securities by market capitalization at the end of the year immediately before each five-year block. Form ten equal-weighted size portfolios. The text defines the initial ranking; it does not specify annual re-sorting into new size deciles within the block. Second, retain individual securities but impose residual covariance blocks defined by three-digit SIC industry.

For a one-vector cross-equation restriction, their modified likelihood-ratio statistic is

$
F_{MLR}=\left(\frac{|\hat V_R|}{|\hat V_U|}-1\right)\frac{T-k-p}{p},
$

with $p$ dependent return series and $k$ factors in the basic intercept test. Restricted and unrestricted residual covariance matrices must use consistent maximum-likelihood normalization. Under normal errors and maintained regressors it has the relevant exact $F$ distribution; seasonal specifications consume an additional regressor. For ten portfolios, basic-test denominator degrees of freedom are 49 for CAPM, 45 for five factors, and 40 for ten factors; corresponding seasonal tests use 48, 44, and 39. The usual asymptotic Wald/LR tests can overreject in these short time series, motivating this adjustment.

Industry tests require more than performing separate regressions. Residual independence across blocks is a maintained assumption. Each block's $F$ statistic is mapped to a chi-squared statistic with the same upper-tail probability and degrees of freedom equal to the block's number of return series; transformed statistics are then summed. Summing raw $F$ statistics is incorrect. The electric-utility industry is too large for stable covariance inversion, so pairs of firms are combined: original counts 52, 66, 66, and 65 become 26, 33, 33, and 33 series. Effective cross-sectional totals for aggregated block tests become 1,461, 1,687, 1,701, and 1,713.

## Findings and their uncertainty

Table 5's subperiod-aggregated portfolio tests reject average zero mispricing for the five-factor APT with statistic 71.63, p=0.002, versus p=0.132 for equal-weighted CAPM and p=0.020 for value-weighted CAPM. This does **not** show that APT has larger economic errors. Figures 1–3 show substantially smaller APT alphas than value-weighted CAPM and generally comparable or smaller errors than equal-weighted CAPM. The source contrasts regression $R^2$ around 0.98 versus 0.75: more precise estimates make smaller deviations significant.

The aggregated January-specific test is strikingly different: p-values below 0.001 for both CAPM versions, versus 0.236 for five-factor APT and 0.171 for ten-factor APT. The size gradient visible under CAPM largely disappears under APT. However, non-January restrictions still reject for the APT, and conclusions about size-grouped portfolios do not imply that every individual stock's January alpha is zero.

Table 7 indeed rejects individual-stock January restrictions for five-factor APT in 1964–1968, 1974–1978, and 1979–1983, but not 1969–1973. Ten-factor January p-values are 0.010, 0.096, 0.245, and 0.002. Individual-stock average and non-January tests often have p-values close to one. The authors caution that these tests can lack power and that near-zero/near-one clustering also suggests underestimated standard errors from block-diagonality. Neither extreme is a clean model-selection verdict.

Table 6 directly challenges the covariance assumption. For the five-factor APT, the number of two-digit industries rejecting independence among their component three-digit industries is 24, 21, 23, and 21. Value-weighted CAPM gives 38, 40, 35, and 34 rejections. APT improves the approximation but does not validate it. Fat-tailed returns can also make these normal-theory independence tests reject too frequently.

The final size regressions explain estimated alphas with log initial capitalization, using GLS under the same block covariance. They test intercept and size slope jointly and also report approximate posterior odds. For five-factor January mispricing, Table 8's odds in favor of zero intercept and slope are 867.72, 10.75, 378.65, and below 0.001 across the four periods. Large-sample conventional significance and approximate Bayesian evidence can disagree; these odds assume equal prior odds and a particular asymptotic approximation, not a fully specified contemporary Bayesian model. Non-January size effects persist, including a reversed size relationship in 1969–1973.

## Additional intertemporal restriction

The intertemporal equilibrium version predicts a factor with unit sensitivity for every asset. Because estimated factors are rotated, testing whether an arbitrary estimated loading column equals one is invalid. The invariant restriction is that some $k$-vector $\lambda$ satisfies $B^*\lambda=\mathbf1$.

Partition estimated loadings into a nonsingular first $k\times k$ block $B_1^*$ and remaining rows $B_2^*$. Eliminate $\lambda$ to obtain

$
B_2^*(B_1^*)^{-1}\mathbf1_k-\mathbf1_{p-k}=0.
$

For ten size portfolios and five factors there are five overidentifying restrictions. Table 9's nonlinear Wald statistics are 6.62, 6.27, 2.36, and 323.76, using reported $F_{5,540}$ reference degrees of freedom. P-values are approximately 0.00, 0.00, 0.04, and 0.00. All periods reject at 5%. With ten factors and ten portfolios there are no such overidentifying restrictions. The source suggests that equity's option-like exposure under leverage may violate linear factor structure, but does not identify that mechanism empirically.

## Reproduction priorities and limits

A faithful reconstruction should preserve uncentered extraction, separate five-year estimation, complete-record selection, initial size ranking, excess-return conventions, and the specific covariance restrictions. Record eigenvector normalization and sign choices even though pricing tests should be invariant to nonsingular rotations. Verify determinant calculations with stable log-determinant methods and check residual-block ranks before inversion. Report both economically scaled pricing errors and inferential statistics, with January dummy increments distinguished from full January intercepts.

This is an in-sample pricing study, not an implementable out-of-sample trading backtest. Factor extraction uses the same period's cross section being priced. No turnover model, transaction-cost analysis, or real-time factor forecast is supplied. A tradable extension would require a separate causal estimation design, handling unavailable histories and changing betas. Those modifications may be useful, but their performance cannot be attributed to this paper. Its durable lesson is the combination of factor-span estimation, explicit pricing restrictions, and careful interpretation of model rejection under changing residual precision.
