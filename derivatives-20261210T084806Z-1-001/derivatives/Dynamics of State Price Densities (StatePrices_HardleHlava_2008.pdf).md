# Dynamics of State Price Densities

Wolfgang Härdle and Zdeněk Hlávka, Journal of Econometrics 150 (2009), pp. 1-15, DOI 10.1016/j.jeconom.2009.01.005. Source: [StatePrices_HardleHlava_2008.pdf](../../Finance/StatePrices_HardleHlava_2008.pdf). The stored filename says 2008; the supplied publication is 2009. All fifteen pages were read. Main references: Sections 2-3 for the shape-constrained fit, Section 4 for intraday covariance, Section 5 for estimation diagnostics, and Section 6 for 45-day density comparisons.

## Why this matters

Taking two numerical strike derivatives amplifies small errors in fitted option prices. An apparently good pricing fit can imply a negative or unstable risk-neutral density. The authors fit prices under monotonicity, convexity, and slope constraints, then model the dependence of asynchronous intraday option observations rather than treat all prices as independent measurements of one unchanging curve.

The novelty combines a finite-strike constrained estimator without a smoothing bandwidth, joint calls and puts, and a covariance decomposition separating movement in the underlying density from individual pricing noise. Absence of a smoothing parameter does not mean absence of assumptions: finite support conventions, shape restrictions, an intraday random-walk approximation, and Gaussian inference all matter.

## Estimand and strike constraints

For European calls,

$
C_t(K,T)=e^{-r(T-t)}\int_K^\infty(s-K)f_{t,T}(s)\,ds,
\qquad
f_{t,T}(K)=e^{r(T-t)}\partial_{KK}C_t(K,T).
$

The paper calls $f$ an SPD but normalizes it as a risk-neutral probability distribution after removing discounting. A discounted state-price density is a different normalization. This is not the physical distribution of future index returns.

Work at fixed maturity, and divide observed prices by the discount factor. At distinct strikes $k_1<\cdots<k_p$, fitted prices must be nonnegative and decreasing. Adjacent slopes

$
d_j=\frac{\mu_{j+1}-\mu_j}{k_{j+1}-k_j}
$

must satisfy $-1\le d_1\le\cdots\le d_{p-1}\le0$. Convexity makes slope increments nonnegative; their total is constrained by unit probability mass. These are single-maturity strike restrictions. They do not alone guarantee an arbitrage-free surface across maturities or uniqueness of a risk-neutral measure in an incomplete market.

The least-squares feasible set in fitted-price coordinates is closed and convex. With observations at every distinct strike and a positive-definite fitting metric, the squared-error criterion is strictly convex in those fitted values, yielding a unique fitted price vector. That is the uniqueness established by the projection theorem; it is not uniqueness of every possible continuous density or tail extension consistent with finite option observations.

## Hinge design and constrained parameters

The design matrix consists of a constant and reverse-ordered call-payoff hinges. A convenient explicit version is

$
\mu(k)=\beta_0+\beta_1(k_p-k)^+
+\sum_{j=2}^{p-1}\beta_j(k_{p-j+1}-k)^+.
$

Repeat the appropriate row for every observation at that strike. The interior coefficients are slope jumps, hence probability masses in a piecewise-linear price representation. They are not ordinary smooth density heights unless divided by a declared strike-bin width. The use of actual strike distances is essential; the simpler integer design in equation (5) applies only to unit-spaced strikes.

A directly implementable closed feasible problem is constrained least squares with $\beta_0\ge0$, $\beta_j\ge0$, and $\sum_{j=1}^{p-1}\beta_j\le1$. Including $\beta_1$ in the sum is required for the leftmost slope to remain above -1. Some early text prints a sum beginning at two, but the later softmax parameterization and slope argument enforce the stronger total including one.

The source implements positivity through exponentials and the slope-mass bound through a softmax with an additional slack term:

$
\beta_0=e^{\xi_0},\qquad
\beta_j=\frac{e^{\xi_j}}{\sum_{l=1}^{p}e^{\xi_l}},
\quad j=1,\ldots,p-1.
$

The remaining probability is the softmax term indexed by $p$. Adding a constant to all $\xi_1,\ldots,\xi_p$ leaves the coefficients unchanged; fix a gauge such as $\xi_p=0$ for numerical identification. Softmax only reaches strictly positive coefficients, so boundary solutions correspond to limiting parameter values. The convex fitted-price problem and an unconstrained nonlinear optimizer in redundant softmax coordinates should not be confused.

Initialize from unconstrained slope estimates adjusted with a pool-adjacent-violators procedure, map positive coefficients to log parameters, and minimize price residual sums of squares. The chapter gives a generalized-inverse construction for that mapping. Numerically, $\xi_j=\log\beta_j$ including the positive slack is a simple representative of the same softmax equivalence class. Exact zero masses require a boundary strategy; the article does not supply a universal numerical floor or stopping tolerance.

## Calls, puts, and tails

Put-call parity can convert puts to calls, but the DAX performance-index dividend/tax convention requires a correction discussed in a separate cited paper. The authors instead also formulate joint call and put fits with shared interior slope increments, separate terminal/intercept terms, and the appropriate endpoint mass relation. This allows the shared distribution to use both observation types.

On the observed strike interval, density shape is identified only to the resolution and noise of the price data. The fit estimates aggregate mass outside the interval, not the shape of unobserved tails. For approximate moments, the source initially assigns left and right tail masses to endpoints, then moves the necessary endpoint to enforce the forward mean.

For example, a day-16 mean estimate of 2018.7 exceeds the target 2012.1 by 6.6 DAX points. Moving a left-tail mass of 0.25 from 1925 to $1925-6.6/0.25=1898.6$ reconciles that mean. This is one tail-completion convention, not a tail-density estimate from data. Endpoint shifts do not supply a uniquely identified continuous distribution or all higher moments. Any exotic payoff sensitive to unobserved tails needs an explicitly defended extension.

## Intraday covariance model

Treating all trades as iid observations of one curve fails if the curve changes intraday. The authors approximate coefficient dynamics by a random walk with innovations scaled by square roots of elapsed time. For call design rows $d_j,d_l$, the covariance of two historical observations relative to a current target time is proportional to

$
\sigma^2(d_jd_l^{\top})\min(u,v),
$

where $u,v$ are their lookback durations in a common time unit. The source writes the irregular-time equivalent as a sum of intervals common to both observations. Put-put covariance uses put design rows; call-put covariance includes only their shared coefficient innovations.

Add independent observation noise with variance $\nu^2$. The full observation covariance becomes

$
\operatorname{Var}(Y)=\sigma^2\Sigma_i+\nu^2I
=\sigma^2V,\qquad V=\Sigma_i+\psi^2I,\quad\psi^2=\nu^2/\sigma^2.
$

Here $\Sigma_i$ is determined by strikes, observation types, and timestamps. The state innovation scale describes intraday curve movement; the second scale describes individual price noise. Recent observations receive relatively greater information about the current curve. Similar strikes at nearby times can be strongly dependent, so simply weighting observations by recency is not the full procedure.

For fixed $\psi^2$, fit the mean parameters with the inverse covariance metric and profile the overall variance. Optimize the remaining one-dimensional variance ratio. The displayed score for that ratio is

$
-\tfrac12\operatorname{tr}(V^{-1})+
\frac1{2\sigma^2}(Y-X\gamma)^{\top}V^{-2}(Y-X\gamma).
$

The coefficient random walk is a local covariance approximation. Unconstrained Gaussian innovations need not preserve probability masses path by path; no-arbitrage restrictions are imposed on the estimated current curve. No complete arbitrage-free dynamic model of every future density is proved.

## Inference and diagnostics

For positive coefficients, the paper constructs log-parameter confidence intervals and exponentiates endpoints. With $\theta=\log\beta$, the Jacobian is $J=X_\Delta\operatorname{diag}(\beta)$. In the iid case a local covariance approximation is $\widehat\sigma^2(J^{\top}J)^{-1}$, or the weighted analogue for GLS. A confidence interval uses the square root of a covariance diagonal, not the variance itself. The source contains a reversed transformation notation and an imprecise description of its diagonal standard-error term; the convention here fixes both.

These are pointwise local asymptotic intervals. Positivity of separate endpoints does not make them a simultaneous shape-constrained confidence set. Boundary masses near zero can yield enormous log-scale intervals, especially at sparse strikes, and standard interior normal approximations may become unreliable.

The illustration uses DAX EUREX trades on January 16-17, 1995. Around 500 trades per day are described for 1995. The shortest maturity on January 16 is four days. On that day unconstrained and constrained fits happen to agree; on January 17, a small difference in fitted call prices creates a large difference in second derivatives. Sparse low-strike observations are especially unstable.

After including calls, puts, and covariance structure, reported January 17 variance estimates are $\widehat\psi^2=17.77$, $\widehat\sigma^2=0.0041$, and $\widehat\nu^2=0.0722$, with $\widehat\nu=0.2687$ DEM. The last implies an approximate Gaussian 95% pricing-error range around half a DEM. Rounded reported variance numbers need not multiply exactly. Standardized residuals look more homogeneous, but formal normality tests still reject because kurtosis is too high. That qualification matters for the confidence intervals.

Future density uncertainty is approximated by adding the forecast horizon to the shared state-evolution time in the covariance, holding variance parameters fixed. The figure shows half-hour steps over five hours. This predicts uncertainty in the risk-neutral curve, not a five-hour directional price signal.

## Fixed-horizon comparison and actual coverage

The empirical study spans 1995-2003. For comparison at forty-five days, the authors linearly mix centered densities at neighboring maturities. If $\tau_1<\tau<\tau_2$,

$
f_\tau=\frac{(\tau_2-\tau)f_{\tau_1}+(\tau-\tau_1)f_{\tau_2}}{\tau_2-\tau_1}.
$

For equally centered distributions this linearly interpolates variance. It is a chosen maturity interpolation, not a proof of a fully dynamically consistent term structure.

Compare 2.5% and 97.5% implied quantiles with future DAX and with historical forty-five-day absolute-return distributions estimated from the last 100 trading days. Table 2 reports the following coverage of the nominal 95% corridors:

| Year | Option-implied | Historical |
|---|---:|---:|
| 1996 | 84.40% | 82.00% |
| 1997 | 66.13% | 79.44% |
| 1998 | 75.30% | 76.89% |
| 1999 | 74.60% | 77.38% |
| 2000 | 97.22% | 93.25% |
| 2001 | 85.66% | 86.06% |
| 2002 | 94.84% | 80.56% |

The implied corridor often covers less than 95%, especially in rising markets. The historical lower and upper quantiles exceed their implied counterparts on 69.44% and 81.75% of observations, respectively. Those differences reflect different measures and risk pricing as well as possible estimation error; a risk-neutral distribution is not required to equal the physical forecast distribution.

The authors also examine probability-integral transforms and their empirical distribution, adjusting variance estimates for overlapping horizons using autocovariances through lag $h$. The transforms differ substantially from uniformity in several years. They do not reject the comparison in 2000-2001 under their procedure, but find clear discrepancies during strong rises and the 2002 decline. Only two months of 2003 are available, so that year is omitted from annual forecast-evaluation plots.

## Reproduction limits

Recreating the estimator requires timestamped call/put trades, strikes, maturities, risk-free rates, index levels, and the DAX-specific parity correction. The finite-strike optimization and covariance formulas are sufficiently explicit for a prototype. The original trade database, all cleaning rules, solver tolerances, precise smoothing/centering choices, and variance-parameter time units must still be recovered to match the figures exactly.

The strongest result is an interpretable shape-constrained price fit with explicit intraday dependence. Its limits are sparse tails, boundary inference, rejected Gaussian residual assumptions, and the gap between risk-neutral pricing distributions and physical probabilities. Those limits remain relevant even when the fitted option curve satisfies its strike no-arbitrage constraints exactly.
