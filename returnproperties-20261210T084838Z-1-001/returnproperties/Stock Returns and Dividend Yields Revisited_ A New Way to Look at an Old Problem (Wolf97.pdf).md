# Stock Returns and Dividend Yields Revisited: A New Way to Look at an Old Problem

Michael Wolf, UCLA Division of Statistics, July 1997 manuscript. [Source PDF](<../../Finance/Wolf97.pdf>). The source has 38 PDF pages; printed page numbers are one less than PDF numbers after the title. All regression tables, simulation parameters, and the calibration figure were inspected. The manuscript supplies no DOI in its bibliographic heading.

## Why this matters

A persistent predictor and overlapping long-horizon returns can make a forecasting regression look more informative than the underlying sample warrants. Dividend yields are especially exposed: they share a price denominator with returns, are highly persistent, and are typically tested at several horizons. Ordinary regression significance can therefore combine finite-sample coefficient bias, underestimated dependence, and multiple testing.

Wolf's contribution is an application and calibration of subsampling inference to this problem, together with a reorganized long-horizon regression and a joint test across horizons. Subsampling evaluates an estimator on genuine contiguous pieces of the observed sequence rather than simulating from an assumed structural return model. Its asymptotic justification accommodates weak dependence and specified forms of heteroskedasticity. A nested moving-block bootstrap calibrates its finite-sample confidence level.

The substantive result is more qualified than saying dividend yields never predict returns. At one, twelve, and twenty-four months, the reported intervals consistently include zero. Some conventional long-horizon estimates, especially at forty-eight months, exclude zero. But the simulations show remaining undercoverage at those horizons, the reorganized regression does not reject at any horizon, and a joint subsampling test does not reject predictability's joint null for any of three indices. The paper is an inference study, not a trading strategy or an out-of-sample economic-value experiment.

## Return and dividend-yield definitions

Let $P_t$ be the real end-of-month stock-index price and $d_t$ the real dividend paid in month $t$. The monthly gross total return is $R_{t+1}=(P_{t+1}+d_{t+1})/P_t$, with log return $q_{t+1}=\log R_{t+1}$. This $R$ is a gross return level, not a simple net percentage return. The annualized dividend series compounds the preceding twelve monthly dividend payments forward at one-month Treasury-bill rates:

$
D_t=\sum_{j=0}^{11}d_{t-j}\prod_{h=0}^{j-1}(1+r_{t-h}),\qquad Y_t=D_t/P_t,
$

with an empty product equal to one. This removes mechanical dividend seasonality. Reproduction must retain this compounded trailing-flow definition rather than substituting current-month dividends times twelve or a different vendor's yield series.

For horizon $k$, estimate by OLS with an intercept:

$
q_{t+1}+\cdots+q_{t+k}=\alpha_k+\beta_kY_t+\epsilon_{t+k,k}.
$

The null at one horizon is $\beta_k=0$. The main horizon set is $\{1,12,24,36,48\}$ months. Even with independent one-month returns under a strong random-walk null, adjacent $k$-month targets share $k-1$ returns. Their errors behave as an MA($k-1$) process in that special case. More general return dynamics or an alternative hypothesis need not produce that exact finite-order error structure.

The regressor is predetermined but not strictly exogenous: it can correlate with past return shocks. Finite-sample slope estimates can be upward biased. The common price denominator creates another relationship resembling a lagged-dependent-variable problem. A conventional symmetric normal interval centered at the estimate can misrepresent the distribution's location and right tail even after a standard-error correction.

Predictability alone would not establish market inefficiency without a model of equilibrium expected returns. The manuscript's motivating discussion sometimes equates efficiency with unpredictability; the implemented tests concern these particular linear slopes, not every economically relevant definition of efficiency.

## Why the competing inference methods differ

The GMM/HAC approach estimates a long-run covariance for the regression score, then uses asymptotic normality. Restricting autocovariances to lags through $k-1$ with unit weights is motivated by uncorrelated one-month returns under the null. It is not a generic solution for confidence intervals under arbitrary dependence. Wolf uses the quadratic-spectral kernel and Andrews's automatic bandwidth selection for the simulation comparator, permitting a broader dependence model than the simple overlap correction.

A structural VAR approach instead fits a model for log returns and dividend yield, imposes zero return predictability, simulates artificial histories, and obtains critical values from their regression slopes. It can represent persistence and coefficient bias, but its inference depends on the fitted structure and innovation law. A VAR with conditionally normal GARCH errors can generate incorrect tails. Simulation evidence based only on precisely that fitted model also does not establish robustness to model misspecification.

The reviewed Goetzmann–Jorion bootstrap resamples total-return/income-return observations, constructs artificial capital returns and price paths, and combines them with the actual dividend-flow history. Wolf objects that fixing dividends as nonstochastic and making resampled returns independent can misrepresent the data-generating process. His assessment is specific to that construction, not a claim that all time-series bootstraps are invalid.

Subsampling avoids prescribing a VAR for the primary inferential distribution. It still requires assumptions and a block-length choice. Moreover, the calibrated version uses a moving-block bootstrap as an outer approximation. Calling it model-free means no parametric structural return model is fitted for inference; it does not mean assumption-free, tuning-free, or exact in finite samples.

## Subsampling algorithm and confidence intervals

For an observed sequence $X_1,\ldots,X_n$, let $\widehat\theta_n$ estimate a scalar parameter $\theta$. For a regression, the observations are paired predictor and forward-return targets. For every start $a=1,\ldots,n-b+1$, compute the same estimator $\widehat\theta_{b,a}$ on the contiguous block $X_a,\ldots,X_{a+b-1}$. No independently shuffled observations or concatenated blocks enter this inner subsampling operation.

With normalization $\tau_n$, the estimated sampling distribution is

$
\widehat L_{n,b}(z)=\frac1{n-b+1}\sum_{a=1}^{n-b+1}\mathbf1\{\tau_b(\widehat\theta_{b,a}-\widehat\theta_n)\le z\}.
$

Here $\tau_n=\sqrt n$ and $\tau_b=\sqrt b$ for the slope estimators. Centering block estimates at the full-sample estimate makes the unknown parameter unnecessary. It is asymptotically justified when the block is small relative to the full sample, while still growing: $b\to\infty$ and $b/n\to0$.

If $c_{1-\alpha}$ is a quantile of the empirical distribution of $\sqrt b|\widehat\theta_{b,a}-\widehat\theta_n|$, the symmetric interval is

$
\left[\widehat\theta_n-\frac{c_{1-\alpha}}{\sqrt n},\ \widehat\theta_n+\frac{c_{1-\alpha}}{\sqrt n}\right].
$

This uses an absolute-error quantile rather than two separate signed quantiles. The paper chooses symmetric intervals throughout the empirical analysis. For equal-tailed intervals, lower and upper tails should be calibrated separately because finite-sample asymmetry can affect them differently.

The main theoretical requirements cited are an appropriate strong-mixing/weak-dependence condition, existence of a nondegenerate limiting distribution under the chosen normalization, moment bounds, a bound on global heteroskedasticity, and block-length conditions. The manuscript references companion results for the precise conditions rather than proving a universal theorem for every nonstationary process. In particular, a highly persistent finite sample is not automatically a valid stationary asymptotic approximation, and arbitrary structural breaks are not covered merely by the word heteroskedasticity.

## Bootstrap calibration: reconstructing the nested procedure

For fixed subsampling block length $b$, a nominal confidence level need not equal actual coverage. Define a calibration curve $h(1-\lambda)$ mapping nominal to actual coverage. Estimate it by moving-block bootstrap:

1. Form all overlapping blocks of length $b_{MB}$ from the original paired sequence. Draw blocks independently with replacement, concatenate to at least length $n$, and truncate the last excess observations.
2. For each of $K$ bootstrap histories, compute symmetric subsampling intervals over a grid of nominal levels near the desired level, using the selected inner block length $b$.
3. At each nominal level, estimate coverage by the fraction of these intervals containing the **original full-sample estimate** $\widehat\theta_n$, which acts as the bootstrap-world parameter.
4. Interpolate the estimated coverage curve and choose a nominal level whose estimated coverage equals the target, then apply that nominal level to the original-sample interval.

The empirical exercise uses $K=1000$ bootstrap histories and $b_{MB}=100$. Inner block lengths are selected by a related coverage-versus-block-length calibration, range from 40 to 160, and mostly lie between 60 and 120. Full historical samples tend to require larger blocks than postwar samples. The exact block selected for every table cell, complete candidate grid, random seeds, and interpolation behavior when the estimated curve has no exact crossing are not all reported.

Figure 1 illustrates the postwar S&P 500 twelve-month slope: the coverage curve is evaluated at nominal levels 0.90, 0.91, through 0.99, and a nominal 0.96 interval is selected for target 0.95 coverage. Its inner block is 60 and outer bootstrap block 100. Calibration improves an approximation; it does not make the resulting interval exactly 95%. The source explicitly says second-order improvement for dependent data is not established there, even though analogous independent-data theory and simulations motivate it.

The outer bootstrap and inner subsampling blocks serve different purposes. Substituting one length for the other changes the method. For long-horizon targets, preserve the paired observation construction and its overlap when generating the bootstrap histories; resampling yields independently would destroy the relationship the method is intended to retain.

## Simulation design and numerical parameters

The finite-sample comparison fits a bivariate VAR to each postwar dataset, with state $Z_t=(q_t-Eq_t,Y_t-EY_t)^\top$ and $Z_{t+1}=AZ_t+u_{t+1}$. The visually checked Table 1 matrices are

$
A_{EW}=\begin{pmatrix}.154&-.004\\.325&.985\end{pmatrix},\quad A_{VW}=\begin{pmatrix}.062&-.002\\.423&.984\end{pmatrix},\quad A_{SP}=\begin{pmatrix}.004&.001\\.422&.984\end{pmatrix}.
$

Set the entire first row to zero to impose no predictability. Means are set to zero for the simulation. Retain the second row so yields remain persistent and can respond to return shocks. This VAR is the controlled simulation environment, not the model assumed by subsampling inference itself.

Innovation covariance uses a constant-correlation bivariate GARCH construction. The printed timing convention is $h_{ii,t}=\omega_i+\beta_i h_{ii,t-1}+\alpha_i u_{i,t}^2$, forecasting the next innovation covariance, with $h_{12,t}=\rho_{12}\sqrt{h_{11,t}h_{22,t}}$. Parameters are estimated jointly by Gaussian maximum likelihood on percentage-scaled data. Table 2 gives:

| Dataset | Return $(\omega,\alpha,\beta)$ | Yield $(\omega,\alpha,\beta)$ | Innovation correlation |
|---|---|---|---:|
| NYSE equal weighted | (0.1624, 0.042, 0.856) | (0.0001, 0.062, 0.791) | −0.072 |
| NYSE value weighted | (0.1006, 0.008, 0.923) | (0.000057, 0.014, 0.913) | −0.046 |
| S&P 500 | (2.0188, 0.129, 0.857) | (0.0001, 0.028, 0.879) | 0.128 |

Generate Gaussian innovations using a Cholesky factor consistent with this covariance; the source writes $C^\top C=H$ and uses $C^\top e$. Discard the first 100 generated innovation observations and also the first 100 VAR observations to reduce initialization effects. The initialization values themselves are not supplied. Construct overlapping $k$-month log-return sums from the generated monthly sequence, matching the original sample lengths. There are 1000 simulated histories per scenario, with a calibrated 95% subsampling interval and a quadratic-spectral HAC/GMM interval for each.

A standardized four-degree-of-freedom Student-$t$ innovation variation reportedly gives similar coverage, but its detailed results are not tabulated. This robustness claim does not establish performance under every heavy-tail process. The simulations also compare calibrated subsampling with uncalibrated GMM; they do not isolate how much improvement comes from calibration rather than from the underlying inferential method.

Table 3 makes the size distortion clear:

| Dataset and horizon | GMM coverage | Calibrated subsampling coverage | Target |
|---|---:|---:|---:|
| Equal weighted, 12 months | 0.86 | 0.95 | 0.95 |
| Equal weighted, 48 months | 0.78 | 0.90 | 0.95 |
| Value weighted, 24 months | 0.82 | 0.96 | 0.95 |
| Value weighted, 48 months | 0.76 | 0.88 | 0.95 |
| S&P 500, 12 months | 0.89 | 0.96 | 0.95 |
| S&P 500, 48 months | 0.79 | 0.91 | 0.95 |

Subsampling materially improves coverage but remains liberal at four-year horizons. For 1000 repetitions, binomial Monte Carlo uncertainty around coverage 0.95 is approximately 0.7 percentage points, calculated as $\sqrt{.95(.05)/1000}$; the observed 4–7 point deficits are therefore not negligible simulation noise. This uncertainty calculation is an interpretation of the reported design, not a confidence interval supplied by Wolf.

Remark 5.1 compares fitted innovation 95th quantiles with distributions from the fitted Gaussian GARCH models. Most observed quantiles are far too large; the S&P return quantile is instead too small. Reported zero simulation $p$ values mean no qualifying extreme outcome among 1000 simulations, not a mathematically zero probability. This supports concern about innovation-law misspecification, though the direction of error is not identical for every series.

## Historical samples and ordinary long-horizon findings

The data are monthly real returns and dividend yields for NYSE equal- and value-weighted CRSP portfolios and the S&P 500. Full NYSE samples run December 1926–December 1986 with 721 basic observations. S&P runs December 1926–January 1995 with 818. Postwar series start December 1947, leaving 480 observations for each NYSE index and 577 for S&P. Forming a $k$-month target reduces usable regression observations by the horizon. Data-vintage details and a complete inflation-deflator reconstruction are not supplied in this manuscript.

All one-, twelve-, and twenty-four-month calibrated intervals include zero. Full-sample four-year estimates in Table 5 are 16.16 for NYSE equal weighted with interval [2.51,29.81], 15.18 for value weighted with [9.43,20.94], and 11.13 for S&P with [6.65,15.61]. These are regression slope units under the paper's return/yield scaling, not percentages of portfolio alpha. The equal-weighted twelve-month point estimate is 4.08, which visual inspection corrects from an erroneous text extraction.

Postwar Table 6 gives value-weighted slopes 13.81 at 36 months, interval [0.08,27.53], and 17.37 at 48 months, [7.50,27.24]. S&P estimates are 11.82, [3.43,20.21], and 14.82, [6.69,22.94]. Equal-weighted postwar intervals include zero even at forty-eight months: estimate 13.24 with [−10.55,37.02]. These apparently stronger long-horizon results must be read alongside the demonstrated undercoverage and horizon selection problem.

## Reorganized regression: move the sum to the predictor

Under stationarity,

$
\operatorname{Cov}\left(\sum_{j=1}^{k}q_{t+j},Y_t\right)=\operatorname{Cov}\left(q_{t+1},\sum_{j=0}^{k-1}Y_{t-j}\right).
$

The two regression slopes share this population covariance numerator but have different predictor-variance denominators. Thus testing zero slope can be recast as

$
q_{t+1}=\widetilde\alpha_k+\widetilde\beta_k\sum_{j=0}^{k-1}Y_{t-j}+u_{t+1}.
$

One-period outcomes remove the mechanically overlapping-return error sum under the relevant null. The long predictor sum remains persistent; the method does not create independent observations. The equivalence relies on stationarity and concerns the population zero-covariance test, not equal finite-sample slopes or identical power.

Table 7's postwar reorganized intervals all include zero. At forty-eight months, equal weighted has slope 0.007 with [−0.07,0.08], value weighted 0.009 with [−0.04,0.05], and S&P 0.007 with [−0.01,0.03]. Full-sample outcomes are described as analogous but are not reported in detail. The marked change relative to the original regression is a warning about finite-sample inference, not proof that one of two population covariance identities has failed.

## Joint inference across horizons

Stack the five slope estimates into $\widehat\beta$. Recompute the full vector on each contiguous block so the empirical distribution retains cross-horizon dependence. Rather than estimating and inverting a potentially unstable five-dimensional long-run covariance, the test uses the modified norm

$
\|\beta\|_{mod}=\sqrt{\beta_1^2+(\beta_{12}/12)^2+(\beta_{24}/24)^2+(\beta_{36}/36)^2+(\beta_{48}/48)^2}.
$

Dividing by the horizon brings long-horizon slopes closer to comparable per-month units. The confidence region consists of vectors $\beta_0$ satisfying $\sqrt n\|\widehat\beta-\beta_0\|_{mod}\le c_{1-\alpha}$, with the quantile estimated from $\sqrt b\|\widehat\beta_{b,a}-\widehat\beta\|_{mod}$ and calibrated through the same outer procedure. The norm choice affects sensitivity; it is not a power-optimal universal weighting.

Using inner block length 80, Table 8 reports postwar observed norm 0.727, empirical tail probability 0.518, and calibrated 5%-test cutoff 0.027 for equal weighted; 0.927, 0.385, and 0.060 for value weighted; and 0.850, 0.268, and 0.081 for S&P. Compare each tail probability with its calibrated cutoff, not automatically with 0.05. None rejects. The full-sample joint tests likewise do not reject, but their numeric details are omitted.

## Reproduction limits and practical takeaway

The source gives enough to reconstruct the estimator, block distributions, calibration logic, simulation models, and principal numeric targets. Exact replication still needs original monthly series, pointwise inner block choices, random seeds, initialization conventions, numerical quantile definitions, and explicit sample alignment for the multi-horizon block vector. Document these as choices rather than inventing author settings. The accompanying numerical tables have several OCR confusions between 48 and 18; the horizon is forty-eight months throughout.

A faithful extension would first reproduce coverage under the stated null, then separately assess power, structural-break sensitivity, and alternative block choices. The paper does not report a comprehensive power comparison, so failure to reject is not evidence that economically meaningful predictability is absent. Nor does it evaluate a real-time allocation or transaction-cost-adjusted utility. Its durable lesson is methodological: overlapping horizons, persistent regressors, and many related tests can create compelling-looking evidence whose confidence is overstated, and inferential procedures must be checked at realistic sample lengths before turning a forecasting coefficient into an investment conclusion.
