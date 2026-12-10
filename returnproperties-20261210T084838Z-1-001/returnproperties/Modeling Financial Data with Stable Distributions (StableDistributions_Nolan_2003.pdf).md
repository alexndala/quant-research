# Modeling Financial Data with Stable Distributions

John P. Nolan (2003), Chapter 3 in *Handbook of Heavy Tailed Distributions in Finance*, edited by S. T. Rachev, Elsevier, pp. 105–130. [Source PDF](<../../Finance/StableDistributions_Nolan_2003.pdf>). This is a standalone 26-page methodological chapter, not the complete handbook. All pages, equations and eleven figures were inspected. Printed pagination is used below.

## Why this matters

Heavy tails and skewness can make Gaussian risk estimates unreliable, while replacing a distribution with a vague “fat-tail adjustment” leaves the model unclear. Stable laws provide a mathematically defined family with explicit tail index, skewness, scale and location. Nolan's main contribution here is a practical route from definitions to estimation and diagnostics, then to multivariate dependence through projection functions and spectral measures.

The chapter is especially useful for avoiding implementation mistakes. Stable scale is not generally a standard deviation, two common parameterizations use different locations, and matching univariate marginals does not identify multivariate dependence. Several printed formulas also need correction or qualification. The examples support descriptive fits for selected financial series; they do not establish that all returns are stable or validate extreme-tail forecasts out of sample.

## Definition, parameters and moments

An iid sum-stable law satisfies $X_1+\cdots+X_n\overset d=c_nX+d_n$, with $c_n=n^{1/\alpha}$, $0<\alpha\leq2$. The shift term distinguishes stability from strict stability. Four univariate parameters are used: stability index $\alpha$, skewness parameter $\beta\in[-1,1]$, scale $\gamma>0$, and location $\delta$.

The Gaussian is the $\alpha=2$ case, where $\beta$ is irrelevant and variance is $2\gamma^2$. Cauchy is $\alpha=1,\beta=0$. Lévy is $\alpha=1/2,\beta=1$ with a one-sided support under the appropriate location convention. Except for special cases, density and CDF evaluation require numerical methods rather than elementary formulas.

For non-Gaussian stable laws, positive absolute moments exist only below the tail index: $E|X|^p<\infty$ for $0<p<\alpha$, and not for $p\geq\alpha$. In particular variance does not exist for $\alpha<2$, and a finite mean requires $\alpha>1$. A computed sample variance is finite but does not thereby estimate a finite population variance. Sample Pearson correlations likewise lack their ordinary population meaning when second moments are absent.

For a standardized non-Gaussian law, the right-tail probability behaves as $c_\alpha(1+\beta)x^{-\alpha}$ when its right-tail coefficient is nonzero, with $c_\alpha=\Gamma(\alpha)\sin(\pi\alpha/2)/\pi$. The corresponding density has exponent $-(1+\alpha)$. A general scale contributes $\gamma^\alpha$ asymptotically; location does not change the leading tail exponent. A fully one-sided skewness endpoint requires the special tail qualification described in the chapter.

The skewness parameter is not the standardized third moment, which usually does not exist. Likewise the location parameter is not automatically a mean or median. These distinctions are important when comparing a fitted stable model with Gaussian summary statistics.

## S0 versus S1: an explicit implementation contract

The chapter recommends the continuous S0 parameterization for fitting. Its log characteristic function, for $u\neq0$, is

$
\log\phi_0(u)=-\gamma^\alpha|u|^\alpha
\left[1+i\beta\tan(\pi\alpha/2)\operatorname{sign}(u)
\left(|\gamma u|^{1-\alpha}-1\right)\right]+i\delta_0u,
\quad\alpha\neq1,
$

$
\log\phi_0(u)=-\gamma|u|\left[1+i\beta(2/\pi)
\operatorname{sign}(u)\log(\gamma|u|)\right]+i\delta_0u,
\quad\alpha=1.
$

Set $\phi(0)=1$ by continuity. For S1 and $\alpha\neq1$,

$
\log\phi_1(u)=-\gamma^\alpha|u|^\alpha
[1-i\beta\tan(\pi\alpha/2)\operatorname{sign}(u)]+i\delta_1u.
$

At $\alpha=1$, the S1 logarithm inside the skewness term is $\log|u|$ rather than $\log(\gamma|u|)$. The location conversion is

$
\delta_0=\delta_1+\beta\gamma\tan(\pi\alpha/2)\quad(\alpha\neq1),
\qquad
\delta_0=\delta_1+(2/\pi)\beta\gamma\log\gamma\quad(\alpha=1).
$

S0 is jointly continuous in the parameters; S1 is algebraically convenient but its location behavior near one can make fitting and interpretation awkward. Software output must record the convention, units and any standardization. Passing the same numerical location from one convention to the other generally changes the distribution.

Check limiting cases before fitting data: $N(\mu,\sigma^2)$ corresponds to $\alpha=2$, $\gamma=\sigma/\sqrt2$ and location $\mu$; symmetric Cauchy has the same S0/S1 location. A Lévy distribution with S1 location $\delta$ has S0 location $\delta+\gamma$. These checks expose common factor-of-two and location mistakes.

## Linear portfolios and a printed summation problem

For independent $X_j$ with common $\alpha$, a linear combination $Y=\sum_ja_jX_j$ is stable, with

$
\gamma_Y^\alpha=\sum_j|a_j\gamma_j|^\alpha,\qquad
\beta_Y=\frac{\sum_j\beta_j\operatorname{sign}(a_j)|a_j\gamma_j|^\alpha}
{\sum_j|a_j\gamma_j|^\alpha}.
$

For S1 and $\alpha\neq1$, $\delta_{1,Y}=\sum_ja_j\delta_{1,j}$. At $\alpha=1$ scaling introduces an additional logarithmic shift:

$
\delta_{1,Y}=\sum_ja_j\delta_{1,j}
-\frac2\pi\sum_ja_j\beta_j\gamma_j\log|a_j|,
$

with zero-coefficient contributions defined by their limit. Convert the result to S0 using the previous formulas if needed. These expressions follow by multiplying the characteristic functions; they specify the independent linear-portfolio calculation completely.

Printed Equation (5), p. 111, gives unweighted sums of locations despite displaying arbitrary coefficients and omits required parameterization shifts. It should not be copied as a general summation algorithm. For example, scaling a nonzero location by two must scale its contribution by two. Different $\alpha_j$ also do not generally sum to one ordinary stable law; the common-index condition is material.

Stability under addition does not guarantee risk reduction. For iid symmetric terms, the scale of an equally weighted average is $\gamma n^{1/\alpha-1}$. It shrinks when $\alpha>1$, stays constant at one and increases when $\alpha<1$. That calculation concerns independent symmetric components and a scale functional, not the variance of a model with no variance.

## Statistical motivation and estimation

The generalized central limit theorem says that any nondegenerate limit of appropriately centered and normalized iid sums is stable. It does not say that every heavy-tailed sample is exactly stable, that every heavy-tailed law has the same tail index, or that serially dependent financial returns satisfy iid assumptions. The chapter recommends a pragmatic decision based on purpose and goodness of fit rather than adopting stable laws as a universal truth.

Univariate estimation methods reviewed are quantile matching, fractional moments, sample-characteristic-function methods and maximum likelihood. The cited simulation comparison generally favors ML, followed by characteristic-function, quantile and moment methods. This ranking is evidence from another study, not a proof of uniform dominance for every sample size and parameter region.

An ML implementation maximizes $\sum_t\log f(x_t;\alpha,\beta,\gamma,\delta_0)$ subject to the parameter constraints, using a reliable stable-density evaluator. The chapter refers to STABLE and numerical density methods but does not give optimizer tolerances, starting values or an executable quadrature implementation. These settings, software version and density parameterization must be documented separately. Near boundaries such as $\alpha=2$, standard regular asymptotic approximations need particular care.

Reported confidence intervals use large-sample information-matrix calculations under the fitted iid model. Serial dependence, time-varying volatility and model misspecification can invalidate their nominal coverage. Stable marginals alone do not specify a stable time-series innovation process or a conditional risk forecast.

For diagnostics, compare fitted density with a smoothed empirical density, examine P–P plots and use variance-stabilized probability plots. Extreme points can dominate Q–Q plots, and extreme order statistics are intrinsically variable. A Kolmogorov–Smirnov statistic can be calculated, but its usual known-distribution critical values do not apply unchanged after fitting parameters. The chapter explicitly warns against assigning a naive significance level.

## Univariate financial examples

Section 4 gives three ML fits in S0 convention. The numbers after ± are reported 95% interval half-widths, not standard errors:

| Series and sample | $\alpha$ | $\beta$ | $\gamma$ | $\delta_0$ |
|---|---:|---:|---:|---:|
| Daily pound/mark log changes, Jan. 2, 1980–May 21, 1996, 4,274 observations | 1.495 ± 0.047 | −0.182 ± 0.085 | 0.00244 ± 0.00008 | 0.00019 ± 0.00013 |
| Monthly dollar/Tanzanian-shilling log changes, stated Jan. 1975–Sept. 1997, 213 observations | 1.088 ± 0.185 | 0.112 ± 0.251 | 0.0300 ± 0.0055 | 0.00501 ± 0.00621 |
| CRSP value-weighted real total-return example, 480 monthly observations | 1.855 ± 0.110 | −0.558 ± 0.615 | 2.711 ± 0.213 | 0.871 ± 0.424 |

FX changes are defined as $y_t=\log(x_{t+1}/x_t)$. Reversing the exchange-rate quote reverses the sign, skewness and location but not the scale or index. The chapter does not fully identify the quote orientation, data vendor, missing-date treatment or cleaning for every series. For Tanzania, the stated span contains more calendar months than the reported observation count; the missing observations or different effective dates are not explained. Do not fabricate a complete 213-return calendar from that description.

The CRSP series includes dividends and inflation adjustment and spans 40 years, but the exact start/end dates, inflation source and return transformation are not specified here. Its fitted scale is on a different numerical unit than the daily FX decimal returns; a reproducer must establish those units before comparing scales. The skewness interval extends beyond the parameter boundary on the negative side, illustrating that a symmetric asymptotic interval is not automatically a valid bounded-parameter confidence set.

Figures 2–4 show closer stable than Gaussian fits in the examples, while Figure 5 compares empirical and model quantiles for exchange rates. These are same-sample diagnostics. They do not give a held-out VaR coverage test, forecast-loss metric or tail-probability error bound. A normal fit can match one quantile accidentally while missing the rest of the shape; conversely a good central stable fit need not validate extremely remote quantiles.

## Joint stability and spectral dependence

For a jointly stable vector $X$, every linear projection $u'X$ is univariate stable with a common $\alpha$. Stable-looking coordinates alone are insufficient. The chapter discusses the converse through all projections and the additional location consistency needed in the $\alpha<1$ setting. In practice only finitely many directions are checked, so diagnostics provide evidence rather than a proof over every possible portfolio.

A finite spectral measure $\Lambda$ on the unit sphere describes directional tail mass. Projection scale and skewness are

$
\gamma(u)^\alpha=\int|u's|^\alpha\Lambda(ds),\qquad
\beta(u)=\frac{\int|u's|^\alpha\operatorname{sign}(u's)\Lambda(ds)}
{\int|u's|^\alpha\Lambda(ds)}.
$

For S1 and $\alpha\neq1$, projection location is $u'\delta$. The $\alpha=1$ location requires a logarithmic correction with $\log|u's|$, not a logarithm of a possibly negative scalar. One printed S0 line on p. 118 omits the absolute-value marks. The characteristic function is the safest implementation definition near these special cases.

A nonsingular joint law requires the spectral support to span the full space, equivalently positive projection scale in every nonzero direction. For $\alpha<1$ the support can be a translated cone when directional mass is one-sided. For large radii, angular tail probabilities are governed by normalized spectral mass on angular sets whose boundaries carry no mass. The source's use of its positive-hull notation for arbitrary angular events should not replace the direct event $X/\|X\|\in A$; taking the convex cone can merge distinct directions.

The examples demonstrate nonelliptical shapes. Three unit masses at angles $\pi/3,\pi,-\pi/3$ with $\alpha=1.2$ create triangular contours. Independent stable components can generate axis-oriented tails rather than elliptical level sets. For independent heavy-tailed coordinates, joint density along an axis and along a diagonal decays at different powers. A single scalar correlation cannot describe this geometry.

## Discrete spectral models and projection fitting

Approximate $\Lambda$ by $\sum_j\lambda_j\delta_{s_j}$ with nonnegative weights. Then projection integrals become finite sums. For $\alpha\neq1$, a consistent S1 simulation is

$
X=\sum_j\lambda_j^{1/\alpha}Z_js_j+\delta,
\qquad Z_j\ \text{independent }S(\alpha,1,1,0;1).
$

At $\alpha=1$, scaling and projection locations require the logarithmic correction; S0 and S1 versions cannot share a naive unadjusted shift. The source gives a broad simulation statement for either parameterization, so checking the generated characteristic function against the chosen convention is necessary. The scalar random generator itself is referred to Chambers–Mallows–Stuck; the algorithm is not reproduced in this chapter.

Projection-based fitting first estimates univariate parameters in multiple directions, checks whether tail indices are compatible with a common value, and estimates spectral weights so that implied scale and skewness functions match those projections. The chapter also mentions empirical-characteristic-function and tail-direction approaches. Nonnegative constraints, direction grid and approximation accuracy matter. A spiky fitted discrete measure can approximate a smooth distribution well; individual spikes should not automatically be interpreted as economic factors.

## Bivariate currency application

The German-mark/Japanese-yen application uses the earlier FX dataset and fits projections, a common-index model and a spectral measure with 100 evenly spaced circle points. The estimated scale and skewness functions from that joint fit closely match separately fitted projection functions. Figure 11 then shows approximately elliptical contours, motivating a simpler model.

The directional grid is inconsistent between prose and the plotted labels: the text lists $\pi/3$ and $\pi/6$, while Figure 9 labels corresponding positive directions 67.5° and 22.5°, with matching negative-angle labels. An exact replication must decide which grid produced the figures. The chapter supplies neither the 100 fitted weights nor a complete optimization specification, and does not print an exact common-index estimate for this bivariate fit. One should not infer precise values from a small plot.

The displayed evidence is descriptive: most projections fit reasonably except in extreme tails. Simultaneous confidence bands, projection-wise test adjustments, sample splitting and out-of-sample dependence validation are not supplied. The conclusion is approximate joint stability and an apparently useful elliptical simplification for this dataset, not a universal law of currency returns.

## Sub-Gaussian stable model: corrected executable form

For a centered symmetric elliptical stable vector, use

$
\phi_X(u)=\exp[-(u'Ru)^{\alpha/2}],\qquad R\succ0.
$

Thus the univariate projection scale is $\gamma(u)=\sqrt{u'Ru}$, not $(u'Ru)^{\alpha/2}$. The latter is $\gamma(u)^\alpha$ and is mislabeled as scale in the opening paragraph of Section 8. For $\alpha<2$, $R$ is a scatter matrix, not a finite covariance matrix.

An unambiguous simulation convention is $X=\sqrt A\,G$, with independent $G\sim N(0,2R)$ and positive $A$ satisfying $E[e^{-sA}]=e^{-s^{\alpha/2}}$. Conditional Gaussian integration then gives exactly the displayed characteristic function. The mixing index is **$\alpha/2$**, correcting the bullet on p. 126 that calls it $\alpha$; the following page states the half-index correctly. At $\alpha=2$, take $A=1$ and recover covariance $2R$.

The corresponding density mixture includes its scale normalization:

$
f_X(x)=\int_0^\infty
\frac{\exp[-x'R^{-1}x/(4a)]}{(4\pi a)^{d/2}|R|^{1/2}}f_A(a)\,da.
$

The printed one-dimensional mixture integral on p. 127 omits the Gaussian $a^{-d/2}$ factor. Using the corrected conditional-density expression avoids a nonnormalizing density. This equation is a reconstruction from the specified mixture, not an additional empirical result.

Estimate scatter from marginal and sum scales: $R_{ii}=\gamma_i^2$ and $R_{ij}=[\gamma^2(X_i+X_j)-R_{ii}-R_{jj}]/2$. Alternatively regress estimated directional squared scales on $u_i^2$ and $2u_iu_j$. Both require positive-definiteness checks because separate estimates can produce an invalid matrix. The fitted FX scatter is

$
\widehat R=10^{-6}\begin{pmatrix}5.9552&4.0783\\4.0783&13.9861\end{pmatrix}.
$

Its implied coordinate scales are approximately 0.0024403 and 0.0037398, and normalized scatter off-diagonal about 0.4469. That last number is not a Pearson correlation when variance is infinite. The close match of the directional scale curve supports the elliptical approximation in sample; it does not validate every joint-tail probability.

## Operator stability and reproduction limits

Ordinary multivariate stability imposes a common index. Operator-stable laws replace scalar sum normalization with a matrix and can accommodate independent blocks with different stable indices, followed by an invertible linear transformation. The chapter offers this as a broader modeling class but supplies no financial calibration or general estimation algorithm for it.

A faithful reproduction should first verify characteristic-function conventions and the Gaussian/Cauchy/Lévy limits, then fit the univariate examples with declared transformations and missing-data rules. Check projection consistency before fitting a spectral model, and validate the simpler elliptical model before replacing the general measure with scatter. Record density evaluator, initialization, tolerances, numerical quadrature, random generator and uncertainty method; many are absent from the chapter.

For a linear portfolio under a fitted joint model, VaR follows its projected univariate distribution. Expected shortfall may be infinite when the relevant adverse tail has index at or below one. Fitting unconditional heavy tails also does not explain volatility clustering or guarantee option-pricing integrability of exponentiated log returns. Those tasks require additional dynamics and measure assumptions.

Nolan's concluding position is pragmatic: stable laws are useful when their shape and diagnostics fit the intended task, and inappropriate when they do not. An approximate descriptive fit can be informative without supporting extreme-tail claims. The chapter supplies a rich modeling toolkit and concrete examples, but its missing data details and printed parameterization errors must be addressed before claiming an exact numerical reproduction.
