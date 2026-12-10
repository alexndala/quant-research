# Model Calibration

Rama Cont, ten-page encyclopedia entry; publication year is not displayed in the supplied file. [Source PDF](<../../Finance/EncyclopediaQuantFinance/ModelCalibration.pdf>). References include 2009 working papers. This note covers its inverse-problem formulation, regularization, weighted Monte Carlo, stochastic-control and population-calibration approaches. This is a methodological synthesis with illustrative option data, not a new fully specified empirical experiment.

## Why this matters

Matching liquid option prices does not uniquely identify a pricing model's dynamics. Two models can fit the same vanilla instruments and assign different exotic values or hedge ratios. Calibration is necessary for consistency with traded hedge costs, but is not validation of unobserved payoffs or future dynamics. The entry's main contribution is to frame calibration as an ill-posed inverse problem rather than ordinary curve fitting and to make parameter uncertainty part of pricing.

The relevant output is therefore more than one parameter vector and a low residual. It includes the fitting criterion, admissible model class, numerical tolerances, regularization and sensitivity of the quantities ultimately used for trading or hedging.

## The constrained inverse problem

Choose a numeraire $N_t$ and a pricing measure $Q$ under which discounted traded prices are martingales. A payoff $H_T$ has value $N_tE_Q[H_T/N_T\mid\mathcal F_t]$. With discounting absorbed, the calibration conditions are

$
E_Q[H_i]=C_i\quad(i=1,\ldots,m),\qquad
E_Q[S_t\mid\mathcal F_u]=S_u\quad(u\leq t).
$

The measure lives on price paths, whereas finitely many option quotes provide only finitely many moment restrictions. The source mentions roughly 100–200 index options as a potentially large yet finite input set. Numerous path laws can agree on those moments. Conversely, a restrictive model class may contain no compatible law, or market quotes may be mutually inconsistent after stale prices and spreads are ignored.

Calibration probabilities are risk-neutral pricing objects. They are not automatically physical probabilities suitable for expected-return forecasts or VaR. Matching terminal vanilla distributions also does not identify all intermediate dependence needed by forward-starting or path-dependent claims.

The examples illustrate different parameter spaces: a local-volatility function, a diffusion coefficient plus a Lévy measure, and a positive-semidefinite covariance matrix in a LIBOR market model. These require different numerical constraints. The entry does not prescribe one universal solver for all three.

## Local-volatility inversion and its instability

For a no-dividend, constant-rate diffusion and a sufficiently smooth arbitrage-consistent call surface $C(T,K)$, the source's Dupire equation yields

$
\sigma_{loc}^2(T,K)=\frac{\partial_TC+rK\partial_KC}{\tfrac12K^2\partial_{KK}C}.
$

The displayed formula for $\sigma$ takes the square root. Dividends, time-dependent rates and discounted/forward conventions change the numerator, so this version should not be copied into another convention unchanged. Positive convexity in strike and appropriate calendar behavior matter. A zero or noisy second derivative can make the inversion unstable or undefined.

Figure 1 compares call surfaces differing by iid uniform noise on $[0,0.001]$ and shows large differences in inferred local volatility. Differentiation amplifies small quote errors, especially second derivatives in strike. Interpolation is therefore part of the inverse problem; a smooth-looking fit to prices is not sufficient to control derivative noise.

A reproducible implementation needs quote filtering, forward/dividend inputs, bid/ask handling, strike/maturity grids, arbitrage-preserving interpolation, derivative approximations and boundaries. The entry gives the continuous formula and instability illustration, not all those numerical settings. It also notes that no analogous direct formula is available for general American-option calibration because early exercise changes the inverse problem.

For exponential Lévy models, Fourier pricing maps the diffusion coefficient and Lévy measure into option prices. The inverse is nonlinear in a measure-valued parameter. An admissible Lévy measure needs its integrability restrictions and a risk-neutral drift condition. The review points to primary methods rather than supplying a fully discretized measure grid and Fourier truncation scheme.

## Least squares and identification

Equation (12) minimizes

$
J_0(\theta)=\sum_iw_i\left(C_i(\theta)-C_i\right)^2,\qquad \theta\in E.
$

Prices are usually midquotes and weights may be inversely proportional to squared bid/ask widths. This downweights noisy or illiquid quotes but requires a convention for zero or very small spreads. Price-error fitting and implied-volatility-error fitting are different objectives. Locally, price errors are approximately vega times volatility errors, so weights must change if the same economic fit is intended.

The article states that finite bounded parameter sets and continuity yield existence. More precisely, a continuous objective attains its minimum on a nonempty **compact** feasible set; boundedness alone without closedness does not guarantee attainment. More observations than parameters do not establish identifiability, good conditioning or a unique minimum.

The Heston example shows an elongated valley relating vol-of-vol to mean reversion; the variance-gamma example has separate minima. The text/caption describes DAX option prices, including May 11, 2001, while the embedded Heston plot heading says SP500 options data, 2000. That inconsistency prevents confident assignment of the Heston picture to one exact dataset from this file alone. The illustrations establish the shape issue, not a reproducible parameter estimate with complete quote data.

An explanatory local diagnostic is the Jacobian $A_{ij}=\partial C_i/\partial\theta_j$. Small singular values indicate directions that barely change fitted prices. The entry does not publish this Jacobian, but its valley examples express the same economic problem: large parameter changes can leave the observable price vector nearly unchanged.

## Regularization selects among weakly identified solutions

Equations (14)–(16) add a penalty,

$
J_\alpha(\theta)=J_0(\theta)+\alpha R(\theta),\qquad \alpha>0.
$

For a function-valued local volatility, a Sobolev or related smoothness norm discourages unstable oscillation. For probability models, relative entropy penalizes departure from a reference law. The regularization parameter trades fit against prior structure; different penalties select different solutions. A regularized fit should not be presented as information recovered uniquely from the option prices.

A convex penalty does not make a nonlinear price-fitting objective globally convex. Gradient-based optimization can still converge to different minima. Parameter bounds, initialization, gradient computation and tolerance are important reproduction inputs. The source discusses the role of gradients and alternative spectral or semidefinite approaches, but gives no common tuning rule for $\alpha$ or complete solver benchmark.

Relative entropy also requires absolute continuity. Changing diffusion volatility on continuous path space can make laws singular because quadratic variation changes. Drift or suitable jump-intensity changes may preserve equivalence under additional conditions. Thus entropy regularization is not an arbitrary plug-in penalty between any two continuous-time model laws. The source emphasizes incomplete models where changing measure has meaningful freedom.

## Entropy-constrained weighted Monte Carlo

A separate approach minimizes entropy subject to exact quote moments. On simulated paths $\omega_j$ with positive prior weights $q_j$, solve

$
\min_{p_j\geq0}\sum_jp_j\log(p_j/q_j),\quad
\sum_jp_j=1,\quad \sum_jp_jH_i(\omega_j)=C_i.
$

Strict convexity yields at most one optimal probability vector on a convex feasible set. It does not guarantee feasibility: the target quote vector must lie in the convex hull of the sampled payoff vectors, and an equivalent strictly positive solution needs suitable interior/support conditions. A finite path set cannot manufacture outcomes absent from its support.

An explicit dual reconstruction uses

$
p_j(\lambda)=\frac{q_j\exp(\lambda'H(\omega_j))}{\sum_kq_k\exp(\lambda'H(\omega_k))},\qquad
F(\lambda)=\log\sum_jq_j e^{\lambda'H(\omega_j)}-\lambda'C.
$

Minimize $F$. Its gradient is $E_p[H]-C$ and Hessian is $\operatorname{Cov}_p(H)$. Redundant payoffs can make the multiplier solution nonunique even when $p$ is unique. Evaluate log-sum-exp stably and check moment residuals and weight concentration. These details reconstruct the Gibbs form described in the entry; the paper does not specify a path count, seed, convergence tolerance or effective-sample-size threshold.

A new payoff is priced as $\sum_jp_jX(\omega_j)$. Calibration instruments can serve as controls through

$
E_p[X]=E_p[X-a'H]+a'C.
$

Selecting a variance-minimizing $a$ supplies a static benchmark hedge when the relevant covariance matrix is invertible. Singular cases require a reduced basis or generalized solution. This is a variance-reduction identity, not proof that the residual claim is dynamically riskless.

The critical weakness is that reweighting paths to finitely many payoff moments need not preserve their conditional martingale property. A calibrated weighted path sample can violate intertemporal arbitrage relations, especially for forward-starting claims. Finite constraints on terminal vanilla prices do not replace every conditional martingale restriction. The entry discusses mixtures of martingale laws as a way to preserve the property while selecting mixture weights. The precise construction and admissibility conditions are in the cited primary work.

## Stochastic control formulation

The review also introduces a parameterized diffusion/jump state process and a running-cost criterion $J(\theta)=E_\theta[\int_0^T\phi(X_t)dt]$, with option-price constraints. Using multipliers,

$
\mathcal L(\theta,\lambda)=J(\theta)-\sum_i\lambda_i(E_\theta[H_i]-C_i).
$

For fixed multipliers the inner problem is a stochastic-control problem with the specified running cost and terminal payoff contribution. A complete dual program additionally optimizes over multipliers; the entry's displayed inner infimum is the dual function, not by itself the entire outer maximization. Strong duality is not automatic when volatility is the control and the Lagrangian is nonconvex.

This route can be useful when a change of default intensity or jump law preserves absolute continuity. The entry points to CDO-tranche calibration and volatility-surface examples, but does not supply HJB boundary conditions, a numerical state grid, control bounds or a fully solved new application. Reproduction of a particular control-based calibration requires those primary-source details.

## Calibrated populations and uncertainty in the final quantity

The evolutionary-algorithm section replaces one optimum by a population of approximately calibrated parameters. It uses a weighted absolute-price error and an aggregate bid/ask tolerance $\delta=\sum_iw_i|C_i^{bid}-C_i^{ask}|$, considering the level set $J_0(\theta)\leq\delta$. This tolerance differs from the earlier squared-error objective; its units must not be mixed.

An important qualification: an aggregate error bound does **not** ensure every model quote lies within its own bid/ask interval. Large errors on one option can be offset by small errors elsewhere under the sum constraint. Literal quote-by-quote compatibility requires separate interval inequalities. The article later speaks of models pricing all benchmarks inside spreads; that stronger statement needs those constraints or an additional verification.

The population example shows short-term local volatilities ranging roughly 15%–30% while fitting option prices similarly. Figure 4's title says “confidence intervals,” but the plotted model ensemble is not, without a sampling law, a frequentist confidence interval or Bayesian posterior credible set. The algorithm's spread reflects its model class, initial population, selection rules and numerical search.

For exotic payoff $X$, equation (29) evaluates the range

$
\left[\inf_{Q\in\mathcal Q}E_Q[X],\;\sup_{Q\in\mathcal Q}E_Q[X]\right]
$

over the calibrated population. A finite ensemble provides a sampled range, not guaranteed sharp bounds over every compatible model. Nevertheless it directly addresses the practical question: how much can the quantity of interest vary while liquid calibration instruments remain well priced? Exotic prices, deltas and other hedge parameters can be examined separately rather than assuming a stable vanilla fit ensures stable hedges.

## What calibration does establish

If $H=a_0+\sum_i a_iH_i$ is exactly statically replicated by benchmark instruments and $E_Q[H_i]=C_i$, linearity gives $E_Q[H]=a_0+\sum_i a_iC_i$. Calibration therefore aligns model value with the cost of that traded static hedge. Incomplete calibration can break even this basic consistency.

It does not establish realistic future smile dynamics, the correct physical risk law, unique parameters or correct exotic hedges. The source supplies mathematical frameworks, qualitative error surfaces and references, but no complete released quote set or end-to-end numerical replication protocol. A defensible implementation reports in-spread residuals, support and martingale checks, prior/regularization sensitivity, optimizer stability and the range of the actual price or hedge being used. A small calibration error is evidence of fit to chosen instruments, not a general certificate of model correctness.
