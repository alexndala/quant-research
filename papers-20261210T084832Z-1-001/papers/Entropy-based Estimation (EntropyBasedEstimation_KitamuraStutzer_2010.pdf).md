# Entropy-based Estimation

Yuichi Kitamura and Michael Stutzer, encyclopedia entry, five-page supplied version; the local basename labels it 2010. Source: [EntropyBasedEstimation_KitamuraStutzer_2010.pdf](../../Finance/EncyclopediaQuantFinance/EntropyBasedEstimation_KitamuraStutzer_2010.pdf). This is a synthesis of entropy-based calibration and moment estimation, distinct from the authors' 1997 and 2002 research articles. All pages and endnotes were read.

## Why this matters

Moment restrictions typically leave many probability distributions admissible. Relative entropy supplies a disciplined way to select one near a declared reference distribution. The same optimization links nonparametric option calibration, exponential tilting, empirical likelihood, and a large-deviations justification for estimating parameters. The reference measure, direction of divergence, and dependence assumptions are substantive choices, not interchangeable notation.

## Primal problem and exponential dual

For probability measures $P\ll\mu$ and a vector of moment functions $f(x,\beta)$, define

$
D(P\Vert\mu)=\int\log(dP/d\mu)\,dP,\qquad
\mathcal P(\beta)=\{P:E_P[f(x,\beta)]=0\}.
$

Choose $P$ minimizing divergence over $\mathcal P(\beta)$. In a finite scenario set with positive reference weights $\mu_h$, this means minimizing $\sum_hp_h\log(p_h/\mu_h)$ subject to $p_h\geq0$, $\sum_hp_h=1$, and $\sum_hp_hf_h=0$.

When a finite interior solution exists, the Lagrange first-order conditions give

$
p_h(\gamma)=\frac{\mu_h\exp(\gamma^\top f_h)}{\sum_j\mu_j\exp(\gamma^\top f_j)},\qquad
\gamma_*\in\arg\max_\gamma\{-\log E_\mu[e^{\gamma^\top f}]\}.
$

The dual gradient is $-E_{P_\gamma}[f]$ and its Hessian is $-\operatorname{Cov}_{P_\gamma}(f)$. Thus moment matching characterizes the optimum; redundant moments can make multipliers nonunique even when probabilities are unique. A stable implementation evaluates log-sum-exp after subtracting the largest exponent and uses covariance-based Newton steps with line search.

Feasibility requires zero in the convex hull of scenario moments. A boundary-only feasible solution can require diverging multipliers; if every terminal stock scenario is above its required forward price, no exponential reweighting can enforce the martingale condition. Entropy cannot repair inadequate support. Strictly positive densities in the displayed Gibbs formula require stronger interior conditions than absolute continuity alone.

The first page incorrectly identifies divergence from a uniform reference with Shannon entropy. In fact $D(P\Vert U)=\log H-H(P)$ for $H$ scenarios, where $H(P)=-\sum_hp_h\log p_h$. Minimizing the former is equivalent to maximizing the latter, as the next paragraph correctly says; they are not equal quantities.

## Derivative calibration

For terminal stock scenarios $S_h$, current price $S_0$, and gross discount denominator $R_T$, include $f_h=S_h/(S_0R_T)-1$. After solving the tilt, a European call is $\sum_hp_h(S_h-K)^+/R_T$. The source calls its rate continuously compounded but writes $r^T$; use either a gross per-period rate raised to $T$ or $R_T=e^{rT}$ for a continuous rate, consistently.

Additional moments can enforce observed option prices: $f_{j,h}=(S_h-K_j)^+/R_T-C_j$. These restrictions select probabilities matching a traded subset and price other claims under the selected measure. The original physical forecast or histogram is a reference, not automatically risk-neutral. In an incomplete scenario market, entropy selects one admissible pricing measure; it does not prove uniqueness from no-arbitrage alone or identify a unique physical distribution.

The entry reviews extensions to dividends, stochastic rates, dynamic hedging, and American options. Their algorithms and comparative results are in cited papers, not established by this static terminal calibration. A one-maturity tilt does not on its own provide an arbitrage-free multi-date tree or exercise policy.

## Parameter estimation and dependence

Let $f_T(\beta)=T^{-1}\sum_tf(x_t,\beta)$ and suppose the population moment condition uniquely identifies $\beta_*$. Define the limiting log moment-generating function

$
\phi(\gamma;\beta)=\lim_{T\to\infty}\frac1T\log E\exp\left(\gamma^\top\sum_{t=1}^Tf(x_t,\beta)\right),
\qquad I(c;\beta)=\sup_\gamma[\gamma^\top c-\phi(\gamma;\beta)].
$

Under the relevant large-deviations regularity, probabilities that sample moments lie away from their population means decay exponentially at rates determined by $I$. Estimating $\beta$ by minimizing $I(0;\beta)$ favors parameter values for which zero moments are least surprising. Finite moment-generating functions and the cited dependence/limit conditions are needed; a law of large numbers alone is insufficient.

For iid observations, replace the expectation by the empirical average and minimize over $\beta$ the profiled exponential-tilting criterion $\sup_\gamma[-\log(T^{-1}\sum_te^{\gamma^\top f(x_t,\beta)})]$. For Gaussian stationary moments with long-run covariance $S=\sum_{\ell=-\infty}^{\infty}\Gamma_\ell$, the rate at zero is $\tfrac12m(\beta)^\top S^{-1}m(\beta)$, where $m=E[f]$. This gives the optimally weighted GMM population criterion, not an equality between an argmin and a scalar objective as the printed equation's notation suggests.

For dependent non-Gaussian observations, iid tilting of individual dates is not justified by that argument. The entry cites smoothing-based estimators asymptotically equivalent to efficient feasible GMM under specified conditions. It does not give the complete smoothing kernel, bandwidth sequence, variance estimator, or inference algorithm here.

## Reversing divergence and reproduction limits

Replacing $D(P\Vert\mu)$ with $D(\mu\Vert P)$ yields empirical likelihood. With a uniform empirical reference it maximizes $\sum_t\log p_t$ under the moment constraints; implied weights have a rational rather than exponential form, with denominators constrained positive. These alternatives share some first-order asymptotics but can differ materially in finite samples and large-deviations properties. A local quadratic expansion gives the chi-square/Euclidean approximation; the first nonzero term is second order because the normalized probability constraint cancels the linear term.

The entry contains no new dataset, Monte Carlo design, pricing-error table, or parameter estimates. A reproduction must specify scenarios/reference weights, moment functions and identification, admissible parameters, dependence treatment, and numerical tolerances. Its strongest transferable result is the primal-dual relationship and the explicit distinction between calibration and estimation. The large-deviations and asymptotic-efficiency claims require the cited primary proofs rather than an assumption that entropy is automatically robust to every sampling process.
