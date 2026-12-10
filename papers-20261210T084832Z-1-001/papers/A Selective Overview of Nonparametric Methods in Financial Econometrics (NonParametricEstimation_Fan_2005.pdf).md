# A Selective Overview of Nonparametric Methods in Financial Econometrics

Jianqing Fan, *Statistical Science* 20(4), 2005, 317–337, DOI 10.1214/088342305000000412. [Source PDF](<../../Finance/NonParametricEstimation_Fan_2005.pdf>). The 41-page supplied file also includes comments by Peter C. B. Phillips and Jun Yu (338–343), Michael Sørensen (344–346), and Per A. Mykland and Lan Zhang (347–350), plus Fan's rejoinder (351–357). All are covered here. Page references below are printed journal pages.

## Why this matters

A diffusion model can be mathematically convenient and statistically wrong. Fan organizes nonparametric methods around the objects an investor needs to estimate: instantaneous drift, instantaneous variance, transition laws, and option-implied risk-neutral densities. The central contribution is methodological synthesis, connecting these financial objects to familiar regression, density estimation, local likelihood, and specification-testing problems. It is not a newly proposed trading strategy with a single backtest.

The included discussion is essential to interpreting the survey. Phillips and Yu show that finite-sample parameter bias can dominate discretization error. Sørensen explains why a small fitted Euler coefficient does not establish that Euler approximation is valid. Mykland and Zhang show why increasingly frequent transaction observations can make naive realized variance worse rather than better. Together these contributions make the source a guide to choosing an estimand and sampling experiment before choosing an estimator.

A reproducer should distinguish three losses: error in the estimated stochastic dynamics, error in pricing or hedging induced by those estimates, and error from approximating or observing the process. Reducing one component does not guarantee a reduction in total decision loss. Several printed formulas also need correction; the corrected identities below are explicitly identified rather than silently transcribed.

## Model, probability measure, and identification

The basic time-homogeneous scalar model is

$
dX_t=\mu(X_t)dt+\sigma(X_t)dW_t.
$

Its coefficients are conditional infinitesimal moments. Drift has units of state per unit time and variance coefficient has units of squared state per unit time. The CIR example uses $\mu(x)=\kappa(\alpha-x)$ and $\sigma(x)=\sigma\sqrt{x}$; Vasicek replaces the state-dependent diffusion by a constant. CKLS generalizes the diffusion to $\sigma x^\gamma$. The assumptions governing boundaries, existence, stationarity, and positivity must accompany these functional forms; not every parameterization or numerical approximation respects them.

The time-dependent extension is $dX_t=\mu(X_t,t)dt+\sigma(X_t,t)dW_t$. One observed path does not fill a two-dimensional neighborhood around every $(x,t)$, so unconstrained estimation of arbitrary bivariate functions is not automatically identified. The proposed varying-coefficient form is

$
dX_t=\{\alpha_0(t)+\alpha_1(t)X_t\}dt
+\beta_0(t)X_t^{\beta_1(t)}dW_t.
$

Even here, localizing in time makes $X_t$ nearly constant, creating collinearity between intercept and slope and between volatility scale and elasticity. The semiparametric restriction fixes $\alpha_1$ and the elasticity while allowing intercept and scale to change smoothly over time. This is an identification and precision restriction, not merely a computational shortcut.

For a stationary scalar diffusion with appropriate zero-current boundary behavior, the density and coefficients satisfy

$
(\sigma^2 f)'=2\mu f,\qquad
f(x)=C\sigma^{-2}(x)\exp\!\left(\int^x\frac{2\mu(u)}{\sigma^2(u)}du\right).
$

The exponent has a positive sign. Printed equation (11) has a negative sign, inconsistent with the later identity (29). For an Ornstein–Uhlenbeck process, the corrected sign yields the required Gaussian decay; the printed sign would produce growth in the tails. The formula requires an integrable density and the relevant boundary condition, not just smooth coefficients.

The survey reviews contraction of the conditional-expectation semigroup and geometric mixing as foundations for treating localized observations as weakly dependent. These conditions are substantive. Sampling densely over a short interval does not create a long stationary history, and a latent multifactor process observed through one coordinate need not be scalar Markovian.

Pricing introduces a separate probability measure. Under deterministic discounting and a risk-neutral law $Q$, an option price is the discounted conditional expected payoff. Historical observations estimate physical transitions under $P$; options identify risk-neutral objects. Replacing a historical drift by the risk-free growth rate is justified for a tradable, nondividend asset in the stated complete-market setting, not for every interest-rate state variable. If discount rates are stochastic, the discount factor belongs inside the expectation unless further conditioning or a suitable numeraire is used.

For geometric Brownian motion, the correct log solution under constant $r$ is

$
\log X_T=\log X_0+(r-\sigma^2/2)T+\sigma W_T^Q.
$

Printed equation (17) uses $\sigma^2W_t$ instead of $\sigma W_t$, and the later verbal lognormal parameters are also inconsistent. A reconstruction must use variance $\sigma^2T$ and log mean $\log X_0+(r-\sigma^2/2)T$.

## Simulation and discretization

Euler simulation with step $\Delta$ is

$
X_{t+\Delta}=X_t+\mu(X_t,t)\Delta
+\sigma(X_t,t)\sqrt{\Delta}\,\epsilon_t,
\qquad\epsilon_t\sim N(0,1).
$

For a differentiable scalar diffusion coefficient, Milstein adds $\tfrac12\sigma\sigma_x\Delta(\epsilon_t^2-1)$. Under their respective regularity conditions, the strong orders are one half and one. Simulating at a finer step $\Delta/M$ and retaining every $M$th observation reduces discretization error at roughly $M$ times the work. Strong-path accuracy and weak accuracy of a derivative price are different criteria.

The CIR illustration uses $\kappa=0.21459$, $\alpha=0.08571$, $\sigma=0.07830$, monthly $\Delta=1/12$, and 1,000 observations with common shocks for the two schemes. Figure 3 shows close trajectories. This is one calibrated example, not a proof that monthly Euler estimation is generally unbiased.

Exact transitions are available for benchmark processes. Vasicek has conditional mean $\alpha+(x-\alpha)e^{-\kappa\Delta}$ and variance $\sigma^2(1-e^{-2\kappa\Delta})/(2\kappa)$. For CIR, define

$
c=\frac{2\kappa}{\sigma^2(1-e^{-\kappa\Delta})},\qquad
q=\frac{2\kappa\alpha}{\sigma^2}-1.
$

Then $2cX_{t+\Delta}$ is noncentral chi-square with degrees of freedom $2q+2$ and noncentrality $2cx e^{-\kappa\Delta}$. The negative exponent is important; a printed expression in the simulation discussion has the opposite sign. The stationary law is gamma with shape $2\kappa\alpha/\sigma^2$ and scale $\sigma^2/(2\kappa)$. Boundary attainability and nonnegativity should be handled consistently; naive Euler steps can become negative even when the continuous model is nonnegative.

For unknown parameters, approximate Gaussian likelihood based on Euler is easy but biased when the observation interval is not small relative to mean-reversion time. Indirect inference calibrates an auxiliary estimator: simulate at candidate structural parameters, compute the same approximate estimator on simulated data, estimate its binding function, and invert it at the observed estimate. The inversion is computationally demanding and may be difficult or unidentified in several dimensions. The survey does not provide a universal simulation size or optimizer specification.

Stationary generator moments provide another route:

$
E[\mu(X)g'(X)+\tfrac12\sigma^2(X)g''(X)]=0.
$

Many choices of $g$ yield GMM restrictions. Marginal moments can discard dynamic identification: for CKLS, scale and mean-reversion speed enter stationary information through a ratio. More moment equations do not necessarily recover the information contained in conditional transitions.

## State-domain drift and variance estimation

With observations $X_{i\Delta}$, form responses

$
Y_i=\frac{X_{(i+1)\Delta}-X_{i\Delta}}{\Delta},\qquad
Z_i=\frac{(X_{(i+1)\Delta}-X_{i\Delta})^2}{\Delta}.
$

Their conditional expectations approximate $\mu(x)$ and $\sigma^2(x)$ with order-$\Delta$ error. A Nadaraya–Watson estimator averages each response with weights proportional to $K_h(X_{i\Delta}-x)$. A local-linear estimator instead minimizes weighted squared errors against an intercept and local slope, taking the fitted intercept as the function estimate.

Let $S_j=\sum_iK_h(X_i-x)(X_i-x)^j$. The local-linear weight is

$
\ell_i(x)=\frac{K_h(X_i-x)\{S_2-(X_i-x)S_1\}}{S_0S_2-S_1^2}.
$

The weights sum to one and their weighted first displacement sums to zero. These reproduction identities reduce local design and boundary bias. They do not ensure positivity: negative local-linear weights can produce negative variance or density estimates. A practical implementation must diagnose this and declare any shape-constrained correction instead of silently clipping estimates.

Variance can be estimated from squared residual increments after removing the estimated drift, rather than directly using raw squared increments. Under the cited regularity conditions, estimating the conditional mean need not worsen the leading asymptotic precision of the variance estimator. That result is not a guarantee that a poor finite-sample drift fit never matters.

Higher-order differences remove leading discretization terms but magnify noise. For order $k$, the source uses coefficients $a_{k,j}=(-1)^{j+1}\binom{k}{j}/j$ on $j$-step changes, with corresponding squared changes for variance. The approximation bias becomes order $\Delta^k$. Table 1 reports:

| Difference order | Drift variance multiplier | Variance-estimator multiplier |
|---|---:|---:|
| 1 | 1.00 | 1.00 |
| 2 | 2.50 | 3.00 |
| 3 | 4.83 | 8.00 |
| 4 | 9.25 | 21.66 |
| 5 | 18.95 | 61.50 |

For the second-order drift approximation, the combination of consecutive increments has coefficients 1.5 and −0.5, giving multiplier $1.5^2+0.5^2=2.5$. Better deterministic approximation therefore need not mean better statistical estimation.

Figure 5 uses weekly two-year Treasury yields, an Epanechnikov kernel, and bandwidth 0.35 in the displayed yield units. Second-order differences increase variance, consistent with a standard-deviation multiplier $\sqrt3$ for the variance estimator. The dataset spans June 4, 1976 to March 7, 2003. A replication must retain percentage-versus-decimal yield units when using the bandwidth; a 100-fold scale change without a bandwidth adjustment changes the estimator completely.

## Fixed intervals, time smoothing, and combining estimates

For fixed $\Delta$, an invariant density can be estimated by a kernel average over observed states, provided the observation horizon grows and the requisite recurrence/mixing conditions hold. This does not by itself identify drift and diffusion separately. Under a specified drift, the stationary identity can be integrated to recover variance, with an appropriate boundary constant. Such a procedure uses marginal information and is generally less efficient than one using transitions.

Spectral identification exploits $H_\Delta=\exp(\Delta L)$, where $Lg=\mu g'+\sigma^2g''/2$. An eigenfunction of $L$ with eigenvalue $\lambda$ is an eigenfunction of $H_\Delta$ with eigenvalue $e^{\Delta\lambda}$. Estimate the transition operator and stationary density, recover a nonconstant eigenpair, and combine the eigen-equation with $(\sigma^2f)'=2\mu f$. Under the assumed boundary convention,

$
\sigma^2(x)=\frac{2\lambda\int^x\xi(u)f(u)du}{f(x)\xi'(x)}.
$

The denominator must not vanish on the reconstruction region. The method is an inverse problem, requiring basis and regularization choices. The source quotes slower fixed-interval convergence for drift than diffusion, but those rates depend on smoothness definitions and loss conventions and should not be transplanted without the cited theorem's full assumptions.

Time-domain smoothing replaces repeated visits to similar states by recent observations. At time $t_0$, fit $Y_i\approx a+bX_i$ using weights $K_h(i\Delta-t_0)$. A one-sided kernel, such as $(1-u^2)I(-1<u<0)$, uses only historical data and permits forecast-based bandwidth choice. A two-sided fit can be useful retrospectively but is not a causal forecast.

The volatility coefficients are estimated by local Gaussian likelihood from normalized residuals. If $e_i=\{\Delta X_i-\widehat\mu_i\Delta\}/\sqrt\Delta$ and $v_i=\beta_0(t)^2X_i^{2\beta_1(t)}$, the local criterion is proportional to $\sum_iK_h(i\Delta-t)\{\log v_i+e_i^2/v_i\}$. Profiling fixes a candidate global elasticity, estimates local scale, and then optimizes the profiled criterion. The paper refers to underlying work for exact bandwidth and optimization details.

State and time smoothing use different structural assumptions. The three-month Treasury illustration spans January 8, 1954 to July 16, 2004; at December 28, 1990, the state is about 6.48%. State smoothing selects yields within roughly 0.25 percentage points of that level, whereas time smoothing selects recent history. Excluding overlapping recent observations can make the two estimates approximately independent.

For unbiased independent estimates with variances $v_s$ and $v_t$, minimum-variance combination places weight $v_t/(v_s+v_t)$ on the state estimate and $v_s/(v_s+v_t)$ on the time estimate: equivalently inverse-own-variance weighting. The survey's statement that weights are proportional to variances is ambiguous without specifying the opposite estimator's variance. With covariance or different biases, these weights no longer minimize total mean-square error. Historical state visits are also unusable for live forecasting if they occur after the forecast date.

## Transition densities and model tests

The double-kernel estimator treats $W_{h_2}(X_{i\Delta}-y)$ as a response regressed locally on $X_{(i-1)\Delta}=x$:

$
\widehat p_\Delta(y\mid x)=\sum_i\ell_i(x)W_{h_2}(X_{i\Delta}-y).
$

There are two bandwidths: smoothing in the conditioning state and smoothing in the response state. They control different errors. Integrating over $y$ estimates the conditional distribution; taking the response bandwidth to zero gives regression of $I(X_i\leq y)$ on the lagged state. Local logistic or adjusted kernel methods can enforce distributional properties that ordinary local-linear estimates may violate.

To test a parametric diffusion, estimate its transition parameters by likelihood and compare that transition law with the nonparametric one. The generalized likelihood ratio replaces a nonexistent unrestricted nonparametric likelihood maximum with likelihood evaluated at a regularized nonparametric estimate. Sparse boundary states must be excluded or separately handled for both models. Smoothing, trimming, and null calibration affect the test; the survey does not give one numerical bandwidth or universal chi-square cutoff for every application.

An alternative transforms observations through the fitted conditional CDF. Correct conditional specification implies independent uniforms, not merely a uniform histogram. Comparing the bivariate density of consecutive transformed values with the uniform unit square checks marginal calibration and serial structure together.

For a Markov process, the Chapman–Kolmogorov identity requires

$
p_{2\Delta}(y\mid x)=\int p_\Delta(y\mid z)p_\Delta(z\mid x)dz.
$

A discrepancy between direct and composed estimates offers a test. Passing a test at two lags is not proof of all Markov properties. Measurement error, omitted volatility states, and insufficient test power complicate interpretation.

## Option-implied distributions

With deterministic integrated rate $R$ and a European call price surface $C(K)$ at fixed current state and maturity,

$
C(K)=e^{-R}\int_K^\infty(x-K)f_Q(x)dx,\qquad
f_Q(K)=e^R\frac{\partial^2C}{\partial K^2}.
$

The source calls the normalized risk-neutral density a state price density; some conventions reserve that name for its discounted version. State the convention explicitly. Convexity in strike is necessary for nonnegative density. A smooth unconstrained regression of prices may violate this, and differentiation twice amplifies noise.

A general option-price regression on spot, strike, maturity, rate, and dividend yield is five-dimensional. The reviewed reductions use forward price $F=S e^{(r-\delta)T}$, homogeneity in $F$ and $K$, or an implied-volatility surface depending on forward moneyness and maturity. Each is an additional restriction. Calling the resulting estimator nonparametric does not remove these assumptions.

The rejoinder proposes a first-difference construction for the risk-neutral survival function. For adjacent strikes, set

$
x_i=\frac{K_i+K_{i+1}}{2S},\qquad
y_i=e^{rT}\frac{C_i-C_{i+1}}{K_{i+1}-K_i}.
$

Then $y_i$ approximates the survival probability of normalized terminal price at $x_i$, with a midpoint discretization error of order the squared strike spacing under smoothness. This reduces differentiation order. Adjacent responses share option prices, so their errors are correlated; tiny strike gaps amplify quote noise.

The illustration uses S&P 500 closing call midquotes during July 7–11, 2003, with 75 days remaining on the first date and one fewer each day. The plotted survival shape is steep near the money, and implied volatility is not constant. A parametric baseline plus nonparametric residual correction can capture the steep main shape while allowing departures. Pooling dates requires maturity adjustment. No complete quote-filtering rules, arbitrage-cleaning procedure, bandwidth, or held-out pricing results are supplied for an exact numerical replication of that figure.

## What the discussion changes

Phillips and Yu simulate 1,000 CIR samples of 600 monthly observations with $(\kappa,\mu,\sigma)=(0.1,0.08,0.02)$. They price a three-year discount bond with face value \$1 and initial rate 5%, and a one-year call on a three-year discount bond with face value \$100 and strike \$87. True values are 0.8503 for the bond and 2.3920 for the option. Exact CIR ML estimates have mean $\widehat\kappa=0.1845$, an 84.5% upward bias; Euler ML gives 0.1905. Exact ML alone therefore leaves a much larger finite-sample problem than the incremental discretization error in this calibration.

The consecutive-subsample jackknife is

$
\widehat\theta_J=\frac{m}{m-1}\widehat\theta_n
-\frac{1}{m(m-1)}\sum_{j=1}^m\widehat\theta_{n/m,j}.
$

For correctly specified CIR with $m=3$, mean speed falls to 0.0911 and mean option price rises from 1.8085 to 2.1473; option RMSE falls from 0.9052 to 0.8704. The source's broader claim about RMSE needs qualification: its misspecified Vasicek jackknife with $m=2$ raises option RMSE from 0.7637 to 1.0289, and speed RMSE from 0.1175 to 0.1628, while reducing bias. Bias reduction is not uniformly mean-square improvement. Fan also points out that this CIR calibration has a transition distribution close to Gaussian, making Vasicek misspecification relatively mild; it does not establish that specification is generally unimportant.

Sørensen shows that for linear mean reversion, an Euler estimate converges to $(1-e^{-\kappa\Delta})/\Delta$. Its fitted product with $\Delta$ stays below one even if the true product is large. Using exact conditional mean and variance in Gaussian quasi-likelihood yields consistent estimating equations for fixed intervals under the stated conditions, even when the conditional law is not Gaussian. More general martingale estimating functions use $f(X_i)-E_\theta[f(X_i)\mid X_{i-1}]$ with suitable weights. Their efficiency depends on the functions, weights, and sampling regime; a few marginal moments are not the same construction.

Mykland and Zhang shift attention to integrated variance $\int\sigma_t^2dt$, which does not require a scalar Markov model. Without observation noise, realized variance $\sum(\Delta X)^2$ converges as the mesh shrinks. With independent additive price noise of variance $\eta^2$, its expected noise contribution is approximately $2n\eta^2$. More frequent sampling can therefore cause divergence. Their Alcoa example has 2,011 transactions on January 4, 2001, averaging 13.365 seconds apart, and a volatility signature plot rising sharply at the finest frequencies. Jumps alone do not explain divergence: semimartingale quadratic variation still exists with jumps, although it then includes squared jumps.

The comments discuss noise-robust multiscale estimation, with attainable rate $n^{-1/4}$ under the stated noise setting rather than the noise-free $n^{-1/2}$. They do not provide a complete implementation of every cited correction. Applying the drift/variance regression directly to noisy transaction prices would estimate the wrong short-scale object.

## Reconstruction priorities and limits

Choose physical drift, spot variance, integrated variance, transition law, or risk-neutral density before coding. Preserve sampling units and distinguish long-span information from dense intraday observations. Match state or time smoothing to the assumed invariance, use causal windows for forecasts, and specify bandwidths, boundary trimming, shape constraints, and uncertainty estimation. Use exact benchmark transitions to separate simulation error from estimator error and measure the downstream price or risk error as well as coefficient bias.

This source provides algorithms and a map of assumptions, not a single fully specified empirical pipeline. Several bandwidths, basis choices, optimizers, quote filters, simulation initialization details, and primary-study code remain external. Its strongest practical guidance is to compare total error under the intended sampling design. Flexible modeling, finer observations, higher-order approximation, and bias correction each help only when their additional variance, observation noise, or numerical instability is controlled.
