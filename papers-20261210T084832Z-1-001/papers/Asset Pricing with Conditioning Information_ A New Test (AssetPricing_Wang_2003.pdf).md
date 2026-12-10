# Asset Pricing with Conditioning Information: A New Test

Kevin Q. Wang, *The Journal of Finance* 58(1), February 2003, 161–196. [Source PDF](<../../Finance/AssetPricing_Wang_2003.pdf>). The 48-page supplied file contains a JSTOR cover, the complete article with Appendices A–E, and linked-reference pages. References below use journal pages.

## Why this matters

A rejection of a conditional asset-pricing model can reflect either incorrect economic restrictions or an incorrect specification of how its betas and risk premia change. Wang develops a test that estimates the relevant conditional moments nonparametrically, avoiding an imposed linear relationship between those moments and a small set of lagged state variables. The innovation is not merely replacing linear beta regressions with flexible beta regressions: the test translates conditional efficiency into stochastic-discount-factor restrictions and tests a finite-dimensional projection of their pricing errors.

The empirical distinction is consequential. A flexible conditional CAPM is still rejected, although it improves on its static counterpart. Adding a labor-income factor helps average pricing errors more than their time variation. A fully flexible conditional three-factor model is not rejected and explains much of the winner–loser return spread in the paper's portfolio-level momentum exercises. Failure to reject is evidence about these moments, assets, instruments, and sample—not proof of a true model or a causal risk explanation of all momentum profits.

The note distinguishes the paper's full-sample pricing tests from its separate expanding-history forecast comparison. The former are not live trading backtests. Its momentum portfolios rank existing industry or size–value portfolios on the previous month's return; they are not the conventional individual-stock strategy formed over a longer past-return window with a skipped month.

## Conditional efficiency without specifying betas

Let $r_{p,t+1}$ be a benchmark excess return, $r_{i,t+1}$ a test asset's excess return, and $I_t$ investors' information. The conditional CAPM states

$
E_t[r_i]=E_t[r_p]\frac{\operatorname{Cov}_t(r_i,r_p)}{\operatorname{Var}_t(r_p)}.
$

Suppressing time subscripts inside expectations, rearrangement cancels the product of conditional means and gives the equivalent cross-moment relation

$
E_t[r_i]=\frac{E_t[r_p]}{E_t[r_p^2]}E_t[r_ir_p].
$

This avoids separately estimating a conditional covariance and conditional variance for every beta. Let $x_t$ be a $k$-vector of states that captures the benchmark's first two moments: $E[r_p\mid I_t]=E[r_p\mid x_t]$ and similarly for $r_p^2$. This is weaker than requiring $x_t$ to summarize every aspect of investors' information, but it remains a maintained, empirically consequential assumption.

Write $g_p(x)=E[r_p\mid x]$, $g_{pp}(x)=E[r_p^2\mid x]$, and $b(x)=g_p(x)/g_{pp}(x)$. A normalized SDF representation is

$
m_{t+1}=1-b(x_t)r_{p,t+1},\qquad
E[m_{t+1}r_{i,t+1}\mid I_t]=0.
$

The constant normalization is suitable for pricing excess returns. It is not a complete pricing specification for an independently included risk-free payoff. Nor must this linear SDF realization be positive in every state; the paper does not impose positivity. That statistical construction should not be mistaken for a demonstrated positive, arbitrage-free pricing kernel for every contingent claim.

The conditional cross-moment error is $E_t[mr_i]$. It has the same zero restriction as the usual CAPM alpha but a different scale off the null. Direct algebra yields $E_t[mr_i]=\alpha_{i,t}\operatorname{Var}_t(r_p)/E_t[r_p^2]$. The paper calls these objects conditional pricing errors or Jensen's alphas; preserving the actual normalization matters when comparing economic magnitudes with conventional regression alphas.

## Kernel estimation and density-weighted test

Given $N$ observations, estimate the state density and benchmark moments by

$
\widehat f(x)=\frac{1}{Nh^k}\sum_sK\!\left(\frac{x-x_s}{h}\right),\qquad
\widehat g_v(x)=\frac{\sum_sK((x-x_s)/h)v_{s+1}}{\sum_sK((x-x_s)/h)},
$

using $v=r_p$ and $v=r_p^2$. Construct $\widehat m=1-(\widehat g_p/\widehat g_{pp})r_p$ and observed residual products $\widehat e_i=\widehat m r_i$. A small estimated second moment or near-singular subsequent matrix is an implementation warning, not permission to silently add an undocumented ridge.

For a $q$-vector of instruments $z_t\in I_t$, the null implies that $e_i$ cannot be linearly predicted by $z_t$. The empirical application takes $z_t=(1,x_t^T)^T$. Wang estimates

$
\widehat\delta_i=
\left(\frac1N\sum_t\widehat w_tz_tz_t^T\right)^{-1}
\left(\frac1N\sum_t\widehat w_tz_t\widehat e_{i,t+1}\right),
\qquad\widehat w_t=\widehat f(x_t)\widehat g_{pp}(x_t).
$

Stack coefficients by test asset into a $qn$-vector $\widehat\delta$. Density and second-moment weighting are part of the proposed estimator; replacing weights by one does not reproduce it. The weights make the statistic expressible through generalized second-order U-statistics and suppress poorly supported states. Consequently, the test is less informative about rare states with little density.

The single-benchmark statistic is

$
T_N=N\widehat\delta^T\widehat\Omega^{-1}\widehat\delta,
$

with an asymptotic $\chi^2_{qn}$ null law under the stated stationarity, dependence, smoothness, nonsingularity, and bandwidth conditions. The printed bandwidth restrictions include $h\to0$, $Nh^{2k}\to\infty$, and $Nh^{2k+2}\to0$. Under the relevant conditions, the integrated coefficient estimator has a root-$N$ limit even though the underlying conditional functions converge more slowly.

This does not mean high-dimensional conditional functions are estimated at a parametric rate, nor that dimensionality has no finite-sample cost. The paper itself reports wide uncertainty bands on beta functions. Moreover, zero coefficients in a finite instrument projection are necessary restrictions, not an exhaustive test against every nonlinear conditional alternative. An error orthogonal to all chosen instruments can escape detection.

## First-stage uncertainty and covariance construction

Appendix A gives the influence correction needed because $m$ is estimated. Define $R_{t+1}=(r_{1,t+1},\ldots,r_{n,t+1})^T\otimes z_t$, $g_R(x)=E[R\mid x]$, $g_{pR}(x)=E[r_pR\mid x]$, and $g_{zz}(x)=E[zz^T\mid x]$. Let $A=I_n\otimes E[wzz^T]$. The relevant influence building blocks are

$
\eta_{t+1}=f(x_t)\{g_{pp}(x_t)R_{t+1}
-g_p(x_t)r_{p,t+1}R_{t+1}
+g_R(x_t)r_{p,t+1}^2-g_{pR}(x_t)r_{p,t+1}\},
$

and

$
a_{t+1}=f(x_t)\{g_{pp}(x_t)z_tz_t^T
+r_{p,t+1}^2g_{zz}(x_t)\},\qquad
\gamma_{t+1}=\eta_{t+1}-(I_n\otimes a_{t+1})\delta.
$

Estimate all functions by the same kernel construction and replace $\delta$ by $\widehat\delta$. When $z$ is a fixed function of $x$, use $g_{zz}(x_t)=z_tz_t^T$ directly. The general asymptotic covariance uses the long-run covariance of $\gamma$, premultiplied and postmultiplied by $A^{-1}$. The source's implemented covariance uses the zero-lag product estimate $\widehat\Gamma_0$, giving $\widehat\Omega=\widehat A^{-1}\widehat\Gamma_0\widehat A^{-1}$, while also supplying lagged products for more general covariance estimators.

Ordinary WLS standard errors on the generated residual products omit these terms and are not equivalent. A reproduction should first match the paper's covariance convention, then separately report sensitivity to a dependence-robust alternative. Changing the covariance estimator changes the test even if point estimates remain identical.

For testing one instrument's coefficients across assets, apply a selection matrix $H$ and use $N(H\widehat\delta)^T(H\widehat\Omega H^T)^{-1}H\widehat\delta$. Its null degrees of freedom are the number of independent restrictions, five in the primary five-asset comparisons. Centering state instruments leaves slope and joint tests unchanged but changes the intercept interpretation. The source ignores sampling noise in the estimated means when reporting centered intercept inference.

## Multifactor extensions

The first extension constructs a parametric benchmark. For Fama–French FF1,

$
r_p(\theta)=MKT+\theta_1SMB+\theta_2HML.
$

For the labor-income model, use $r_p(\theta)=(1-\theta)MKT+\theta LBR$. For each candidate parameter vector, re-estimate the conditional benchmark moments, SDF, coefficient moments, and covariance. Minimize $\widehat\delta(\theta)^TW\widehat\delta(\theta)$, holding the weighting matrix fixed during each stage. Start with the covariance evaluated at zero, estimate parameters, update the matrix, and report the second-stage result. With $\ell$ estimated benchmark parameters, the overidentification statistic has $qn-\ell$ degrees of freedom under the appropriate conditions.

This allows nonlinear conditional moments while restricting factor proportions to constants. FF1 is therefore more flexible than a linear conditional-beta model, but less flexible than the second extension, FF2.

For FF2, let $F=(MKT,SMB,HML)^T$, and express the SDF as $m=1-c(x)^TF$. This is a sign-reparameterization of the paper's equation (15), which writes positive signs on the last two coefficient terms. Correct pricing of the factors implies

$
E[FF^T\mid x]c(x)=E[F\mid x],\qquad
\widehat c(x)=\widehat E[FF^T\mid x]^{-1}\widehat E[F\mid x].
$

Estimate all three conditional means and six distinct second moments, solve at every state, and construct $\widehat m$. The moments are second moments, not centered covariances. Substituting covariances changes the normalized SDF. Invertibility of the conditional factor moment matrix is essential, and regularization near weakly supported states would be an additional choice.

The source repeats the density-weighted coefficient-test construction and obtains inference from a stationary bootstrap rather than treating the one-factor analytic covariance theory as automatically sufficient for three generated coefficients. It does not give an equally explicit standalone multifactor influence expansion. Details such as the exact benchmark-based weighting convention in a general reimplementation should be checked against the original code rather than inferred from a generic GMM package.

Resample complete time-aligned rows of states, factors, assets, and instruments. The stationary bootstrap starts at a uniform random row, continues to the next row with probability $1-q$, and restarts at a new uniform row with probability $q$, wrapping at the end. The main choice is $q=0.1$, or mean block length ten. Values from 0.01 to 0.5 reportedly leave conclusions qualitatively unchanged.

For each bootstrap series, recompute conditional estimates, coefficient moments, and studentization. Compare the observed quadratic statistic with bootstrap statistics centered at the original estimate, $N(\widehat\delta^*-\widehat\delta)^T(\widehat\Omega^*)^{-1}(\widehat\delta^*-\widehat\delta)$. Resampling fixed fitted SDF residuals would omit first-stage uncertainty. The paper defines the number of bootstrap replications symbolically but does not report its numerical value or a random seed.

## Kernel, bandwidth, data, and portfolio experiment

The main kernel is a product Gaussian whose coordinate scales equal the sample standard deviations of the conditioning variables. Bandwidth is $h=cN^{-1/(2k+1)}$. The constant is one for NYSE-size and momentum exercises. Simulations motivate $c=0.93$ for size–book-to-market tests after a search over 0.9–1.1. The simulation designs and rejection tables supporting this calibration are omitted and offered on request; their exact power and size evidence cannot be independently reconstructed from this PDF.

A higher-order bias-corrected kernel and small bandwidth changes are robustness checks. The source reports more variable estimates without effective finite-sample bias improvement from the higher-order kernel and emphasizes Gaussian-kernel results. Ordinary prediction cross-validation is not asserted to optimize this testing problem. The separate kernel pricing-error estimator uses bandwidth $N^{-1/(k+4)}$.

The NYSE test assets are value-weighted size deciles 1, 3, 5, 7, and 9, with the NYSE value-weighted excess market return as benchmark. Table I's descriptive period is January 1947–December 1995; the lagged-information tests begin February 1947. The Fama–French tests run July 1963–December 1995 and use five selected size–book-to-market portfolios: small-growth, small-value, middle-size/middle-value, big-growth, and big-value. All 25 portfolios enter descriptive pricing-error comparisons, but the joint five-instrument test uses only five assets because inversion of a 125-by-125 covariance matrix was numerically problematic in simulations.

Return units are monthly percentage points, not decimal returns, and returns are arithmetic excess returns over the one-month bill. Conditioning yields are annualized percentages. The four states, all lagged one month, are the trailing 12-month dividend yield of the NYSE value-weighted index, Baa-minus-Aaa default spread, one-month bill rate, and NYSE equal-weighted excess return. They are selected from ten candidates using first- and second-moment forecasting evidence. Thus the information set is empirically selected; the reported tests do not provide a comprehensive adjustment for that selection search.

For the labor factor, Table I defines smoothed per-capita labor-income growth by $1+LBR_t=(L_{t-1}+L_{t-2})/(L_{t-2}+L_{t-3})$, with the lag notation as specified there. Modern data downloads may contain revisions unavailable historically. The paper does not establish a complete vintage-data protocol; lagging the final revised series is not the same as proving real-time availability.

The separate forecast comparison splits each sample in half. For every observation in the second half, estimate moments using only data through the previous observation, construct a linear-moment SDF and a kernel-moment SDF, and compare their cross-sectional pricing errors. The reported error measure normalizes an average SDF–return product by the average SDF. It is not a standard squared-error forecast score or a traded portfolio return.

The main pricing tests and conditional beta plots use sample-based nonparametric estimates; they are not all expanding-window exercises. The beta plots hold three states at their means while varying one over a mean-plus-or-minus-two-standard-deviation interval. Rescaling that interval to 0–200 is a display device, not a signal normalization. Such slices illustrate nonlinearity but do not summarize every economically visited joint state.

## Empirical findings and numerical magnitudes

The expanding-history comparison in Table II gives NYSE-size pricing errors of 0.75, 0.51, 0.53, 0.48, and 0.46 percentage points for the linear-moment SDF, versus 0.44, 0.25, 0.32, 0.20, and 0.23 for the nonparametric SDF. The source reports broad improvement across the 25 size–value portfolios as well. This supports flexible conditional moments within this comparison, without establishing a net trading gain.

Table III rejects conditional CAPM efficiency for NYSE-size portfolios with statistic 45.0 and p-value 0.008. For selected size–value portfolios, the statistic is 62.1 with a p-value rounded to 0.000, not literally zero. Each is a 25-restriction test. The lagged equal-weighted return is a major source of rejection: its five-asset restriction statistics are 29.6 and 22.7 respectively.

NYSE-size average errors are small, roughly −0.02% to 0.08% monthly, yet their dynamics are substantial. Slopes on lagged equal-weighted return decline from 0.21 for the smallest tested size decile to −0.01 for the largest. The first three slope components have monthly standard deviations of approximately 1.02%, 0.53%, and 0.44%. An average-alpha test alone would miss much of this conditional failure.

Across the 25 portfolios, average CAPM errors increase with book-to-market, from approximately −0.16% in the lowest quintile to 0.33% in the highest when averaged over size. Error volatility instead falls with size. These are different dimensions: value chiefly appears in average bias, size chiefly in time variation. The paper's suggested trading interpretation would require lagged, executable signals and costs; it does not test a complete investment implementation of that interpretation.

The labor-income extension remains rejected. Table IV gives NYSE statistic 45.0, p-value 0.006, and $\widehat\theta=0.04$ with standard error 0.27; size–value gives statistic 61.5, p-value rounded to zero, and $\widehat\theta=0.35$ with standard error 0.24. Those estimates do not establish a significant dynamic contribution. Yet choosing the labor proportion to minimize average absolute bias reduces the 25-portfolio measure from 0.19% to 0.13%, at a proportion about 0.94. Reducing average bias is therefore different from minimizing the full conditional-error statistic.

Define each asset's time-series mean error $B_i$, standard deviation $SD_i$, and root mean squared error $RMSE_i$. Appendix E uses $AAB=n^{-1}\sum|B_i|$, $ASD=n^{-1}\sum SD_i$, and $ARMSE=n^{-1}\sum RMSE_i$. ARMSE averages asset-specific root errors; it is not the root of a pooled mean-square error, nor generally $\sqrt{AAB^2+ASD^2}$.

Table V reports:

| Model | Statistic | p-value | AAB | ASD | ARMSE |
|---|---:|---:|---:|---:|---:|
| Conditional CAPM | 62.1 | 0.000 | 0.19% | 0.80% | 0.84% |
| FF1: constant proportions | 48.8 | 0.001 | 0.17% | 0.74% | 0.77% |
| FF2: flexible proportions | 38.4 | 0.210 | 0.13% | 0.28% | 0.32% |

The FF2 p-value is bootstrap-based, despite the table's generic statistic label. Treating 38.4 as an ordinary chi-square statistic with unadjusted degrees of freedom would not reproduce its inference. FF1 estimates are 2.67 for SMB and 1.03 for HML, with standard errors 0.72 and 0.38. The flexible model's large improvement is primarily in error dynamics; it is not achieved merely by adding two constant exposures.

## Momentum construction and interpretation

Every month, rank the 20 Moskowitz–Grinblatt industries by the previous month's return. Test 1 uses the top and bottom industries; Test 2 uses ranks 1, 5, 10, 15, and 20. Returns span July 1963–July 1995. Repeat the procedure with the 25 size–value portfolios, using ranks 1, 5, 13, 20, and 25 for the five-portfolio test. Holding is the following month; no conventional multi-month formation period or skipped month is imposed.

For industries, the realized winner-minus-loser spread is 1.16% monthly, with winner and loser means 0.81% and −0.36%. Rounding explains the small difference between the displayed individual means and spread. Winners outperform losers in 57% of months. Conditional CAPM implies a 0.54% mean spread, while FF2 implies 0.95%. The FF2 expected winner exceeds its expected loser in 70% of months.

CAPM's two-industry test rejects with statistic 21.2 and p-value 0.020, but its five-industry test does not, with 31.6 and 0.170. The broader test is therefore not uniformly stronger in finite samples. FF2 statistics and bootstrap p-values are 14.7 and 0.236 for two portfolios, and 25.4 and 0.560 for five. Nonrejection should be reported with the actual test, not described as unanimous confirmation.

For size–value momentum, the realized spread is 1.45% monthly, from winner 1.03% and loser −0.41%, and winners beat losers 66% of months. CAPM implies 0.48%, FF2 implies 1.01%. CAPM test statistics are 34.7 and 63.3 with p-values rounded to zero. FF2 gives 15.6 with p-value 0.120 and 33.9 with 0.268. The flexible model accounts for a large fraction of the average spread, but not the entire realized spread.

Both models predict loser means that are too high. For industries, FF2's implied loser mean is 0.09% versus realized −0.36%; for size–value portfolios it is 0.19% versus −0.41%. Model-implied expected returns are estimated from conditional projections of $(1-\widehat m)r_i$, not directly observed true expected returns. Their interpretation as systematic compensation depends on the maintained factor model.

## Reconstructing the test and its limits

Build aligned rows with excess-return units, lagged states, factors, and rank-selected asset returns. Match the sample start after lags. Reproduce Gaussian scaling and the dataset-specific bandwidth constants; retain density weights and first-stage covariance corrections. For parametric benchmarks, re-estimate conditional moments within each parameter evaluation and use the staged weighting procedure. For FF2, recompute the complete kernel system inside every bootstrap draw and center the bootstrap statistic at the original estimate.

Compute the three error summaries from separate asset error series. Distinguish WLS-projected pricing errors from the direct kernel robustness estimates. Report matrix condition numbers, sparse-state sensitivity, bootstrap Monte Carlo uncertainty, and sensitivity to instruments. Adding regularization, leave-one-out estimation, extra instruments, or causal rolling windows is a useful extension but must be identified as a departure from the reported design.

The source omits numerical bootstrap replication counts, random seeds, full simulation calibration designs, and some detailed multifactor implementation conventions. It also does not supply trading costs, borrowing constraints, or stock-level holdings for an investment strategy. Its principal achievement is to show how strongly conditional-model conclusions can depend on functional-form restrictions while providing a concrete finite-dimensional test that accounts for estimated conditional moments. Its favorable FF2 evidence is a qualified model-comparison result, not a final resolution of momentum's economic origin.
