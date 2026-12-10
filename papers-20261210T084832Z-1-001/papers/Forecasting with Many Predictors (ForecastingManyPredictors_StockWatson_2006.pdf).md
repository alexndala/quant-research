# Forecasting with Many Predictors

James H. Stock and Mark W. Watson. Chapter 10, *Handbook of Economic Forecasting*, volume 1, edited by Graham Elliott, Clive W. J. Granger, and Allan Timmermann, 2006, pp. 515–554. DOI: 10.1016/S1574-0706(05)01010-4. Source: [original PDF](<../../Finance/ForecastingManyPredictors_StockWatson_2006.pdf>). Printed page numbers equal PDF page plus 514. This note covers the supplied historical chapter, including its theoretical qualifications and industrial-production illustration; statements about the literature describe its state at publication.

## Why this matters

Using many potentially informative variables is attractive, but putting them all into an unrestricted regression can make forecasts worse. The challenge is to extract common information while controlling the variance introduced by estimating many coefficients. This chapter explains four responses: combine forecasts from small models, estimate a few common factors, average over alternative regression models, or estimate a shrinkage distribution from the cross-section of coefficients.

Its distinctive value is the comparison of these ideas within one forecasting problem. Dimensionality can help estimate pervasive common factors even while it harms unrestricted regression. A sophisticated Bayesian label does not remove assumptions about predictor exogeneity, error dependence, or prior calibration. The empirical illustration shows substantial gains from a few factors and large losses from unrestricted OLS; it also shows that more flexible shrinkage is not automatically better. These are findings for one historical target and sample, not a general ranking of every modern forecasting method.

## Forecast target, loss, and the dimensionality problem

Let $X_t$ contain $n$ predictors and let $Y^h_{t+h}$ denote the target over horizon $h$. The industrial-production application uses

$
Y^h_{t+h}=\frac{1200}{h}\log\left(\frac{IP_{t+h}}{IP_t}\right),
$

so the outcome is an annualized percentage log-growth rate over the next $h$ months. This is distinct from forecasting only month $t+h$'s one-month growth. The main evaluation criterion is mean squared forecast error, MSFE. A ratio of 0.66 relative to a benchmark is a 34% reduction in squared error, not a 34% reduction in root-MSFE.

Predictors are transformed toward stationarity and standardized to mean zero and unit variance. The transformation is substantive: PCA of standardized series weights original variables differently from PCA in their original units. In a forecasting experiment, means, variances, transformations estimated from data, and model selection must use only available observations at each origin.

Section 2 gives a deliberately simple calculation. Suppose $T^{-1}X'X=I_n$, innovations have variance $\sigma_\epsilon^2$, and an independent future regressor vector $x$ has $x'x=cn$. Then

$
\operatorname{var}(x'\widehat\beta-x'\beta\mid x)=\frac{\sigma_\epsilon^2}{T}x'x=c\sigma_\epsilon^2\frac nT.
$

Individual coefficients can each be estimated with variance shrinking at rate $1/T$, yet the accumulated forecast-estimation error stays nonnegligible when $n/T$ approaches a positive constant. This example isolates estimation error; it does not include the future irreducible innovation variance. Correlated predictors and time-series dependence complicate the calculation but do not remove the basic problem.

Selecting regressors by AIC or BIC does not magically solve it. Searching all subsets means $2^n$ candidate models, and familiar fixed-model-count asymptotics may be inappropriate when the number of candidates grows rapidly. The chapter does not claim these criteria are useless; it argues that additional structure can exploit information more effectively in high dimension. The competing methods impose different structures and therefore fail in different circumstances.

## Combining small-model forecasts

Given individual forecasts $\widehat Y^h_{i,t+h|t}$, a linear combination is

$
\widehat Y^h_{t+h|t}=w_{0t}+\sum_{i=1}^{n}w_{it}\widehat Y^h_{i,t+h|t}.
$

With no intercept, weights summing to one preserve unbiasedness when all members are unbiased. Optimal population regression weights are generally unavailable because the joint forecast/target covariance is unknown. Estimating a full regression on many highly correlated forecasts recreates the original dimensionality problem.

The chapter describes several restrictions. Equal weighting fixes $w_i=1/n$ and requires no historical error panel. Median and trimmed-mean forecasts reduce sensitivity to extreme members, although they are not globally linear functions of the panel. Discounted-error weights use

$
m_{it}=\sum_{s=T_0}^{t-h}\rho^{t-h-s}\left(Y^h_{s+h}-\widehat Y^h_{i,s+h|s}\right)^2,\qquad w_{it}=\frac{m_{it}^{-1}}{\sum_jm_{jt}^{-1}}.
$

Only outcomes realized by origin $t$ enter the historical loss. Using $s=t$ for an $h$-step forecast would leak future information. These weights favor historically accurate members and can discount older performance, but ignore cross-forecast error covariance. They are not the unrestricted minimum-variance solution.

Shrinkage combines estimated regression weights with equal weights, $w_i=\lambda\widehat w_i+(1-\lambda)/n$. A smaller $\lambda$ sacrifices fitted adaptation to reduce estimation variance. Time-varying weights can instead follow a random walk and be estimated with a Kalman filter; choosing their innovation variance is itself difficult. The source does not offer a universal optimal tuning value for either approach.

Data requirements differ. Simple means can accept a changing forecast panel. Individual MSFE weights can accommodate unequal history lengths with appropriate normalization and care. Joint regression-shrinkage and the described Kalman implementations require a complete historical forecast panel. Retrospectively fitting all members to the full sample and calling those outputs historical forecasts would not reproduce the out-of-sample combination problem.

The empirical literature reviewed commonly finds simple combinations competitive with estimated optimal weights, the forecast-combination puzzle. The chapter treats this as evidence to be explained, not a theorem that equal weights always win. Correlated errors, weak differences in forecast quality, and uncertainty in covariances make simple weights a serious baseline.

## Dynamic factor models: what a large panel can identify

The dynamic factor model is

$
X_{it}=\lambda_i(L)'f_t+u_{it},\qquad \Gamma(L)f_t=\eta_t,
$

where $f_t$ has only $q$ common dynamic factors, $\lambda_i(L)$ distributes their effects across lags, and $u_{it}$ is idiosyncratic. Factors and idiosyncratic components are uncorrelated at all leads and lags. A common shock's dynamic effect on many series is the information being pooled; each series can also have its own serially correlated noise.

The exact model makes idiosyncratic components mutually uncorrelated across series. Approximate factor models permit limited cross-sectional correlation. One stated restriction bounds $n^{-1}\sum_i\sum_j|E[u_{it}u_{jt}]|$ as $n$ grows. More generally, idiosyncratic covariance cannot itself contain an unaccounted pervasive factor comparable to the retained common components. Adding many nearly duplicated noisy variables can violate the economic spirit of this restriction even if the raw series count rises.

Factor identification is up to rotation, and dynamic representations allow further lag-filter ambiguity. Economic labels such as supply or demand require additional restrictions. For linear prediction, a correctly estimated factor span is usually sufficient: forecast coefficients can absorb an invertible change of coordinates. Interpreting a first principal component as a uniquely identified structural shock would exceed the source's claims.

Finite distributed lags permit a static representation,

$
X_t=\Lambda F_t+u_t,\qquad Y_{t+1}=\beta'F_t+\gamma(L)'Z_t+\epsilon_{t+1}.
$

$F_t$ stacks current and lagged dynamic factors, possibly dropping redundant directions. The number $r$ of static factors is therefore not generally the number $q$ of dynamic shocks. A few dynamic shocks can need several static components to represent heterogeneous lag responses. $Z_t$ contains trusted observable predictors, especially lagged target values.

A static-factor forecasting equation can be derived by filtering the target's own idiosyncratic AR component and projecting future common components on current and lagged factors. Thus adding lags of the target has a model-based justification; the factor panel need not capture every target-specific dynamic.

## PCA estimation and its proof mechanism

For standardized $X_t$, estimate a rank-$r$ approximation by minimizing

$
\frac1T\sum_t\|X_t-\Lambda F_t\|^2,\qquad \Lambda'\Lambda=I_r.
$

Conditional on loadings, $\widehat F_t=(\Lambda'\Lambda)^{-1}\Lambda'X_t$. Substitution reduces the problem to maximizing explained sample covariance. The solution takes the leading $r$ eigenvectors of $\widehat\Sigma_{XX}$ as loadings and their projections as scores. Rescaling factors to unit variance or changing signs leaves an unrestricted linear forecast unchanged if the forecast coefficients are transformed consistently.

The asymptotic intuition comes from eigenvalue separation. Pervasive loadings make the leading common-component eigenvalues order $n$, while the largest idiosyncratic eigenvalues remain bounded. If loadings were known, the error in $(\Lambda'\Lambda)^{-1}\Lambda'X_t$ would have covariance of order $1/n$. A wide panel can therefore average away idiosyncratic noise rather than merely add regression parameters.

The cited theory establishes consistency of the factor space as both dimensions increase under the approximate-model conditions, and first-order efficiency of forecasts based on estimated factors under additional assumptions. Bai's common-component results have rate related to $\min(\sqrt n,\sqrt T)$. These are not unconditional promises for weak factors, arbitrary correlated noise, unstable loadings, or a fixed small time sample.

The distinction between estimating the number of factors in the panel and selecting the number useful for one target is important. Bai–Ng criteria target the full common-factor dimension. A separate forecast-equation criterion can select a subset or their lags for $Y$. A low-variance panel direction can still predict the target; conversely, a dominant panel factor can be irrelevant for it. The illustration fixes three factors rather than demonstrating that three is universally optimal.

Weighted PCA minimizes a quadratic form using $\Sigma_{uu}^{-1}$ in place of identity. With the covariance known, this has a GLS motivation. In practice it is estimated, often from preliminary factor residuals. A diagonal estimate downweights noisy series; a full estimate can also reflect correlated residual noise, but adds its own estimation risk. The source describes dynamic-PCA estimates of common covariance as an input to this weighting. The spectral estimator, bandwidth, regularization, and positive-definiteness handling are required for exact implementation and are not all fixed in the chapter.

A further filtered-PCA proposal assumes a low-order AR structure for idiosyncratic terms and alternates filtering and factor extraction. Series-specific filters must be applied consistently to each series' loading dynamics; the chapter's compact notation should not be treated as permission to commute an arbitrary diagonal lag filter through a rectangular loading matrix. Forecast applications need the actual documented algorithm rather than only that shorthand objective.

## Parametric factor estimation, dynamic PCA, and endpoint information

An exact Gaussian DFM can be cast in state-space form. Finite-order idiosyncratic AR models, a finite factor transition model, finite loading lags, Gaussian independent primitive innovations, and loading normalizations permit likelihood evaluation with the Kalman filter. ML estimates the parameters; filtering/smoothing estimates latent states. The hard large-panel step is optimization over many parameters, not simply evaluating one Kalman-filter likelihood.

For an actual forecast at time $T$, propagate the estimated factor and idiosyncratic states through their transition equations and apply observation loadings at $T+1$. A fitted current common component plus current residual is not generally a one-step forecast. The chapter's abbreviated displayed one-step expression suppresses these transitions; implementation should use the full state-space prediction equations. Smoothed historical states may use future observations relative to the historical date, so recursive evaluation must refit/filter using only the data then available.

Direct multi-step forecasting regresses $Y^h_{t+h}$ on estimated factors and permitted observables, using training rows whose outcomes are realized by the forecast origin. Iterated forecasting instead needs a model of factor dynamics, such as a factor-augmented VAR, and propagates the system forward. Direct estimation targets the desired horizon but can be less statistically efficient under a correctly specified full dynamic system; iteration can propagate misspecification. Neither dominates by definition.

Dynamic PCA estimates the spectrum, takes leading frequency-specific eigenvectors, then transforms back to time-domain filters. It can represent richer distributed-lag structures than a finite static stack. However, the basic estimator reviewed uses two-sided filters and has endpoint problems. An interior historical common component is not automatically available at the latest date. The chapter therefore distinguishes basic dynamic PCA from one-sided forecasting procedures and its use to estimate weights for a later static-PCA step. Using future observations to complete an endpoint would invalidate a forecasting exercise.

Some factor-consistency results allow sufficiently heterogeneous loading instability that averages out across series. They do not establish robustness to a common structural break affecting the entire panel. The chapter explicitly leaves general instability as an unresolved issue. Its historically dated discussion of computational methods should not be interpreted as a statement about all subsequently developed algorithms.

## Bayesian model averaging and the meaning of its weights

For models $M_k$ differing in their predictor subsets, Bayesian prediction averages model-specific predictive distributions:

$
p(Y_{T+1}\mid D_T)=\sum_k p(Y_{T+1}\mid D_T,M_k)P(M_k\mid D_T),
$

with posterior model probability proportional to integrated likelihood times prior model probability. Under squared-error loss, average the model-specific posterior means. This is different from selecting the highest-posterior model; averaging retains model uncertainty.

The linear setup separates common regressors $Z$ from model-specific regressors $X_k$, residualizing $X_k$ against $Z$ for the calculations. Conditional on a model, errors are assumed iid Gaussian and regressors strictly exogenous. The chapter's g-prior convention is

$
\beta_k\mid\sigma,M_k\sim N\!\left(0,\sigma^2[gX_k'X_k]^{-1}\right),\qquad \pi(\gamma,\sigma)\propto1/\sigma.
$

Here larger $g$ means a tighter prior, unlike the reciprocal convention often used elsewhere. Let $a=g/(1+g)$, $d_k$ count model-specific coefficients, $SSR_R$ be the common-regressor residual sum of squares, and $SSR_{U,k}$ the unrestricted value. Equation (26) gives model evidence, up to a model-common constant,

$
p(D_T\mid M_k)\propto a^{d_k/2}\left[a\,SSR_R+(1-a)SSR_{U,k}\right]^{-df_R/2}.
$

The first term penalizes adding coefficients; the second rewards fit. Prior inclusion probabilities supply an additional sparsity preference. Independent inclusion with common probability $p$ gives model prior proportional to $p^{d_k}(1-p)^{n-d_k}$. Equal priors over all subsets require $p=1/2$, not merely that all variables have the same unspecified inclusion probability.

With $2^n$ subsets, exhaustive enumeration quickly becomes impractical. The reviewed MC3 scheme proposes adding or removing a uniformly selected predictor and accepts according to the posterior-probability ratio for the symmetric proposal. Approximation must respect the sampler's stationary distribution. Posterior-weighting every repeated visit again would generally double-count posterior mass; one must distinguish sample-frequency averaging from normalizing posterior probabilities over a set of unique visited models. The chapter provides the search concept, but not every implementation, convergence, or chain-length choice used in its illustration.

Orthogonal predictors simplify inclusion calculations and can eliminate model-space search conditional on the error variance. Conditional coefficient means shrink OLS estimates and multiply by inclusion probability. There is a convention error to watch: Eq. (28) uses $a(g)=g/(1+g)$ as the within-model coefficient multiplier, but the prior in Eq. (25) implies $1/(1+g)$. This note's latter multiplier follows directly from adding likelihood precision $X'X/\sigma^2$ to prior precision $gX'X/\sigma^2$. A replication should document this algebraic repair rather than copy both inconsistent formulas.

There are two larger qualifications. Macroeconomic predictors are usually predetermined, not strictly exogenous: future interest rates and activity are jointly determined with future output. Also, direct overlapping $h$-month outcomes have serially dependent errors. The iid likelihood underlying the simple g-prior weights is then misspecified. The authors explicitly acknowledge that using these formulas can still be a useful forecast-combination recipe while losing the exact optimal-Bayes interpretation. A favorable MSFE is empirical evidence, not a retroactive proof that the assumed likelihood was correct.

## Empirical Bayes shrinkage

Empirical Bayes estimates a prior distribution from many coefficient estimates rather than fixing it entirely from subjective beliefs. For orthogonal factor regressors normalized by $T^{-1}F'F=I$, the Gaussian sequence model has $\widehat\beta_i\mid\beta_i\sim N(\beta_i,v)$ with $v=\sigma_\epsilon^2/T$. If $G_i$ is the prior and $m_i$ the corresponding marginal density of the OLS estimate, then

$
E[\beta_i\mid\widehat\beta_i]=\widehat\beta_i+v\,\frac{d}{dx}\log m_i(x)\bigg|_{x=\widehat\beta_i}.
$

This score identity follows by differentiating the normal convolution for $m_i$. It shows how the observed cross-sectional distribution can pull noisy estimates toward more plausible values. The source's Eqs. (30–31) print $\sigma_\epsilon^2$ rather than $\sigma_\epsilon^2/T$ despite specifying coefficient variance $\sigma_\epsilon^2/T$; preserving the variance definition requires the factor $1/T$. This is another scaling issue to resolve explicitly in code.

A parametric version estimates hyperparameters of a common normal or spike-and-normal prior, using coefficient estimates and residuals. A nonparametric version estimates the marginal-density score without directly recovering the prior distribution. Both need care when the coefficient population is heterogeneous, for example if later PCs should have weaker prior predictive coefficients than earlier PCs. A common prior is a modeling restriction, not something guaranteed by orthogonality.

The cited asymptotic optimality results concern a compound-decision structure, with $n/T\to c\in(0,1)$ and many small coefficients near zero. They do not establish optimality for arbitrary nonstationary macro series. Strict exogeneity and overlapping-horizon dependence remain qualifications similar to those for BMA. The illustration permits heteroskedastic/autocorrelated regression errors in its empirical-Bayes hyperparameter estimation, but complete implementation details are deferred to the underlying study.

## Reconstructing the industrial-production experiment

The data consist of 131 monthly US series, IP plus 130 predictors, January 1959–December 2003. Predictor groups span output/income, employment/hours, retail/manufacturing/trade sales, consumption, housing, inventories, orders, equities, exchange rates, rates/spreads, money/credit, prices, earnings, and miscellaneous indicators. Series receive logs, first/second differences, or differences of logs. The exact series list and transformation codes are in Stock and Watson (2004a), not reproduced in this chapter. Their absence prevents an exact standalone data reconstruction from the supplied file.

Regressions start January 1961; earlier observations supply initial conditions. Forecast origins run July 1974 through December 2003 minus horizon $h$. Horizons are 1, 3, 6, and 12 months. Every forecast is direct, every model includes an intercept, and the expanding estimation procedure recursively recomputes demeaning, standardization, model selection, parameter estimates, and hyperparameters. It is pseudo-out-of-sample, not a documented complete real-time-vintage experiment with historical revisions and ragged publication edges.

The AR benchmark selects lags by AIC up to twelve; AR(4) is also reported. Full OLS uses all current transformed predictors and four target lags. Combination members are 130 ADL models, each using four lags of one predictor and four target lags. The chapter lists an equal mean and an SSR/BMA-style weighted combination with $g=1$. Its prose says three combination forecasts are reported, but Table 1 actually displays two; the table is the operative comparison.

Each factor method forecasts with the first three factors and four target lags. Ordinary PCA, diagonal-weighted PCA, and full-covariance-weighted PCA differ in factor extraction. The latter two estimate idiosyncratic covariance using sample covariance minus a dynamic-PCA common-component estimate, retaining either its diagonal or its full structure. BMA is applied to original correlated predictors at $g=1/T$, and to orthogonal principal components at $g=1$ or $1/T$. Empirical Bayes uses all orthogonal components with either a common normal g-prior or a mixture placing a point mass at zero plus a zero-mean normal slab; hyperparameters are re-estimated recursively.

To reproduce comparable information timing, training at origin $t$ must exclude any row with target ending after $t$. Lag construction, estimation row count, standardization, and available outcomes therefore depend on horizon. Any use of final-sample PCA directions or full-sample tuning in recursive forecasts would create leakage. The chapter specifies that these operations are recursive but does not provide code, exact numerical tolerances, prior-search grids, or spectral-estimation tuning.

## Numerical results and what they support

Table 1 reports MSFE ratios to AR(AIC):

| Method | 1 month | 3 months | 6 months | 12 months |
|---|---:|---:|---:|---:|
| AR(4) | 0.99 | 1.00 | 0.99 | 0.99 |
| Full OLS | 1.78 | 1.45 | 2.27 | 2.39 |
| Mean combination | 0.95 | 0.93 | 0.87 | 0.87 |
| SSR-weighted combination | 0.85 | 0.95 | 0.96 | 1.16 |
| PCA, 3 factors/4 target lags | 0.83 | 0.70 | 0.74 | 0.87 |
| Diagonal-weighted PCA | 0.83 | 0.73 | 0.83 | 0.96 |
| Full-weighted PCA | 0.82 | 0.70 | 0.66 | 0.76 |
| BMA, original X, g=1/T | 0.83 | 0.79 | 1.18 | 1.50 |
| BMA, PCs, g=1 | 0.85 | 0.75 | 0.83 | 0.92 |
| BMA, PCs, g=1/T | 0.85 | 0.78 | 1.04 | 1.50 |
| Empirical Bayes, normal | 1.00 | 1.04 | 1.56 | 1.92 |
| Empirical Bayes, mixture | 0.93 | 0.75 | 0.81 | 0.89 |

The unrestricted model is dramatically worse than the univariate benchmark at every horizon. Three ordinary PCs improve MSFE by 17%, 30%, 26%, and 13%. Full weighting is best or tied among these reported methods, including a 34% six-month MSFE reduction. Its root-MSFE reduction at six months is about $1-\sqrt{0.66}\approx18.8\%$, an interpretation calculated from the table rather than a separately reported statistic.

The weighted combination improves one-month forecasts substantially but is worse than AR at twelve months. BMA's results depend strongly on prior scaling and horizon. Estimating a common normal prior does not prevent poor long-horizon performance; the point-mass mixture is more successful. The comparison illustrates how the form of regularization matters, rather than proving that one family dominates all settings.

No confidence intervals or forecast-comparison test p-values are supplied in this table. A single target and sample cannot establish a statistically universal winner. Overlapping targets also make naive independent-error significance tests inappropriate. The authors expressly caution against reading the illustration as a decisive horse race.

Table 2 examines partial correlations of **full-sample in-sample fitted values**, removing four target lags. It is not a second out-of-sample performance table. Ordinary three-PC and original-X BMA forecasts both achieve one-month relative MSFE 0.83, yet their fitted incremental-information correlation is only 0.67. Mean combination and ordinary PCA correlate 0.71; normal empirical Bayes and BMA on PCs with $g=1$ correlate 0.97. Similar forecast accuracy can arise from different predictor weights, which motivates further research but does not establish that combining those particular methods would improve future accuracy.

## Limits and practical replication priorities

The chapter's strongest general conclusion is that useful information can be extracted from a wide panel if its representation is constrained. Factor models exploit pervasive covariance; simple combinations diversify small-model errors; BMA distributes weight over model uncertainty; empirical Bayes learns coefficient shrinkage. They answer related but nonidentical questions and rely on different asymptotic regimes.

An independent implementation should first reproduce the direct IP target and recursive AR benchmark, then ordinary PCA with three factors and four lags, before adding complex weighting or model averaging. Preserve the origin-specific training window, predictor scaling, target realization cutoff, and hyperparameter estimates. Retain forecasts and errors by date, not just aggregate MSFEs, to examine recessions, breaks, and dependence-aware uncertainty. Report whether the data are final revisions or historical releases.

Exact replication still requires the underlying series/transformation appendix, source data vintage, dynamic-PCA covariance procedure, BMA search details, and empirical-Bayes optimization choices. The algebraic convention issues above must be resolved consistently. These are material reproducibility inputs, not reasons to fabricate missing parameters. The historical evidence provides strong benchmarks for evaluating a new high-dimensional method: it should improve on a carefully timed low-dimensional factor forecast, not merely on a deliberately overfit unrestricted regression.
