# Mean–Variance Hedging

Martin Schweizer, Encyclopedia of Quantitative Finance entry, supplied five-page version. Source: [MeanVarianceHedging.pdf](../../Finance/EncyclopediaQuantFinance/MeanVarianceHedging.pdf). All pages including references were read. The entry surveys the literature available around 2008–2010; its statements about open problems are historical. It contains no new empirical experiment.

## Why this matters

Quadratic hedging approximates a contingent payoff using attainable trading gains when exact replication is impossible. Its apparent simplicity hides the main issue: under the physical measure, discounted prices generally have drift. Ordinary martingale projection is then insufficient, and the optimal hedge depends on the admissible strategy class and the variance-optimal martingale measure.

The entry also distinguishes hedging a fixed terminal target from optimizing conditional mean minus conditional variance. The former admits ordinary dynamic programming; the latter is generally time-inconsistent. Confusing them can produce a mathematically valid controller for the wrong objective.

## Market, strategies, and projection

Let $S$ be a discounted $d$-asset semimartingale on a filtered probability space under physical probability $P$. A predictable integrable strategy $\vartheta$ with initial capital $x$ has self-financing wealth

$
V_t=x+G_t(\vartheta),\qquad G_t(\vartheta)=\int_0^t\vartheta_u\,dS_u.
$

For square-integrable terminal payoff $H$, fixed-capital hedging minimizes $E[(x+G_T(\vartheta)-H)^2]$ over the admissible class $\Theta$. If attainable terminal gains $\mathcal G=\{G_T(\vartheta):\vartheta\in\Theta\}$ form a closed linear subspace of $L^2(P)$, the optimal gain is the orthogonal projection of $H-x$ onto $\mathcal G$. Thus payoff-to-gain mapping is linear. Existence is not automatic from calling a process a semimartingale; closedness depends on integrability and admissibility conditions.

The projection characterizes terminal gain. It does not necessarily identify a unique strategy when assets are redundant. With portfolio constraints, attainable gains need not be a linear subspace, and payoff linearity may fail. Costs, transaction frictions, and short-sale restrictions cannot be added while retaining every unconstrained projection identity unchanged.

If $S$ is a square-integrable $P$-martingale, decompose $E[H\mid\mathcal F_t]$ into an integral against $S$ and an orthogonal martingale. The Galtchouk–Kunita–Watanabe integrand supplies the hedge, and the orthogonal terminal component is the unhedgeable error. This also coincides with the relevant risk-minimization construction in this special case. Zero physical excess-return drift is restrictive for investment applications.

## Free initial capital and the dual density

When both $x$ and strategy are optimized, the variance-optimal martingale measure minimizes $E[Z^2]$ over appropriate signed martingale densities $Z=d\widetilde P/dP$. Under the required existence and integrability assumptions, the optimal initial capital is $\widetilde x=E_{\widetilde P}[H]$.

The distinction between signed and positive measures matters. In continuous-price settings satisfying the cited theory, the variance-optimal measure is equivalent and its density process positive. With jumps it can be signed, so it cannot automatically be treated as a probability distribution for simulation or a universally arbitrage-free positive pricing kernel. The article refers general discontinuous cases to opportunity-neutral measures and more elaborate decomposition results.

The principal computational bottleneck is finding the density process, not merely writing its name. With deterministic mean–variance tradeoff, the variance-optimal measure coincides with the minimal martingale measure, which can be expressed from the semimartingale decomposition. This explains tractability in independent-return and suitable Lévy examples. Independent returns are a special assumption, not a general property of observed asset prices.

## Dynamic hedging versus dynamic portfolio selection

For a fixed target $H$, minimizing conditional expected squared terminal error over strategies agreeing with past holdings is a linear-quadratic stochastic-control problem. Conditional expectations obey the tower property, so the original optimal policy can be continued consistently. Diffusion settings lead to backward stochastic Riccati equations; discrete-time settings admit conditional regressions/dynamic programming. The entry surveys those approaches but does not provide a complete numerical BSDE solver.

Portfolio selection instead maximizes $E[V_T]-\gamma\operatorname{Var}(V_T)$ with $\gamma>0$. Introducing a target mean links it to a family of constant-target quadratic problems, but a mean constraint must be respected when doing that embedding. Simply minimizing squared distance from every constant and declaring it the same preference is insufficient without the appropriate outer optimization.

At a later date, remaximizing $E[V_T\mid\mathcal F_t]-\gamma\operatorname{Var}(V_T\mid\mathcal F_t)$ generally changes the original plan. The squared conditional mean inside variance prevents the ordinary Bellman recursion. Precommitment, conditional reoptimization, and a time-consistent equilibrium criterion are different economic problems.

## Terminal-gain formula and its limits

For the unconstrained precommitment selection problem in the cited geometric setting, let $Z=d\widetilde P/dP$ and $a=E[Z^2]$. The entry gives

$
G_T^*=\frac{a-Z}{2\gamma}.
$

Since $E[Z]=1$, this implies $E[G_T^*]=(a-1)/(2\gamma)$ and $\operatorname{Var}(G_T^*)=(a-1)/(4\gamma^2)$. These consequences make the normalization transparent; they presume the stated gain is attainable in the chosen closed space. The formula describes discounted gain, not total wealth $x+G_T^*$, and does not supply the integrand without the density's dynamics.

The result is not a constrained investment recipe or a proof of Gaussian returns. Its applicability is limited by admissibility, square integrability, attainable-gain closedness, and the ability to construct the dual density. The entry points to applications in stochastic volatility, insurance, weather and power, default risk, and incomplete information, each requiring its own market specification.

A reproduction should therefore begin by declaring the asset dynamics and information filtration, admissible integrands, fixed versus optimized capital, physical probability, and whether the objective is hedging or precommitment selection. Check the residual's orthogonality and self-financing gains in the model actually solved. The text provides a conceptual and mathematical map, not the missing data, calibration, constraints, or numerical implementation for any one application.
