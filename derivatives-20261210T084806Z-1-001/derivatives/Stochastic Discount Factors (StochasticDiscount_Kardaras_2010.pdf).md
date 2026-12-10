# Stochastic Discount Factors

Constantinos Kardaras, manuscript dated January 8, 2010, arXiv:1001.1184v1. Source: [StochasticDiscount_Kardaras_2010.pdf](../../Finance/StochasticDiscount_Kardaras_2010.pdf). The twelve-page text is an exposition of finite-state pricing and Itô-process discount factors, not an empirical estimation study.

## Why this matters

A separate discount rate for every risky payoff obscures the common economics of valuation. A stochastic discount factor, SDF, assigns more weight to payoffs delivered in states where wealth is especially valuable. One state-dependent mechanism can then price many assets. The text develops this idea from expected-utility first-order conditions and connects it to risk-neutral probabilities, logarithmic growth, incomplete markets and trading admissibility.

Its most consequential distinction is between a positive local-martingale deflator and a density that defines an equivalent probability measure. The former can exist even when the latter does not. In continuous time, replacing “local martingale” by “martingale” without an integrability argument can invalidate a pricing equality. Several printed formulas and broad assertions in the manuscript require qualifications, identified below.

## Finite-state market and marginal-utility pricing

There are two dates, zero and $T$, a finite state space with probability $P$, a strictly positive baseline asset $S^0$, and $d$ risky assets. The baseline need not be riskless. Set $\beta_t=S_0^0/S_t^0$. For initial capital $x$ and risky units $\theta$, self-financing terminal wealth is

$
X_T^{x,\theta}=x\frac{S_T^0}{S_0^0}+\sum_i\theta_i\left(S_T^i-\frac{S_T^0}{S_0^0}S_0^i\right).
$

An agent maximizes $E_P[U(X_T)]$ for increasing, strictly concave, continuously differentiable utility. If a finite interior optimum exists and the required differentiation is valid, its first-order conditions give

$
E_P\!\left[U'(X_T^*)\left(S_T^i-\frac{S_T^0}{S_0^0}S_0^i\right)\right]=0.
$

Normalize marginal utility by its baseline-weighted expectation:

$
Y_T=\frac{U'(X_T^*)}{E_P[(S_T^0/S_0^0)U'(X_T^*)]},\qquad S_0^i=E_P[Y_TS_T^i].
$

The baseline also satisfies this identity, and $E_P[Y_TX_T^{x,\theta}]=x$ for any traded self-financing payoff. High marginal utility in an unfavorable wealth state translates into a large SDF there. Probability beliefs, preferences and starting wealth can all affect the agent's selected SDF.

The manuscript states too broadly that no arbitrage by itself guarantees attainment of expected utility under the utility assumptions printed. Additional conditions preventing an unbounded objective or an unattained optimum are needed. Strict concavity and monotonicity alone do not supply every needed tail or existence condition. The first-order construction should therefore be read conditionally on existence. Also, an arbitrage must be a zero-initial-cost strategy, or a nonpositive-cost strategy appropriately normalized; positive terminal wealth from an ordinary positive initial endowment is not an arbitrage. The printed definition near equation 1.2 omits that crucial initial-cost qualification.

## Risk-neutral probabilities and unspanned claims

Define a probability density relative to $P$ by

$
\frac{dQ}{dP}=\frac{Y_T}{\beta_T}=\frac{S_T^0}{S_0^0}Y_T.
$

The baseline-pricing identity makes its expectation one, and strict positivity gives equivalence on the supported states. Then $S_0^i=E_Q[\beta_TS_T^i]$. In the finite-state unconstrained market, no arbitrage, existence of a strictly positive SDF and existence of an equivalent martingale measure are equivalent. This fundamental-theorem statement does not require selecting a particular utility-optimal agent.

A replicable claim has the unique price equal to its replication cost. For a nonreplicable payoff $H_T$, the set of arbitrage-free prices is obtained by varying over positive SDFs: $E_P[Y_TH_T]$. Different SDFs agree on the existing traded span but can disagree outside it. Thus choosing a probability model and a preference-based SDF selects a valuation, rather than proving that every unspanned claim has a unique market price.

The utility-indifference discussion is specifically **marginal** pricing. At a price $H_0$, add an infinitesimal position $\varepsilon$ with terminal increment $\varepsilon[H_T-(S_T^0/S_0^0)H_0]$. The derivative at zero vanishes at $H_0=E_P[Y_TH_T]$. A finite purchase changes wealth and potentially the optimal trading strategy and SDF. The same formula cannot be applied unchanged to a large position and called a finite-quantity indifference price.

Arrow-state prices are $q(\omega)=P(\omega)Y_T(\omega)$. A high SDF means a unit payoff is valuable relative to that state's probability; the raw state price also depends on probability. With a deterministic riskless baseline paying $1+rT$,

$
H_0=\frac{E_P[H_T]}{1+rT}+\operatorname{Cov}_P(Y_T,H_T).
$

Insurance paying in high-SDF states has a positive covariance adjustment. A payoff concentrated in already favorable states has a negative adjustment. This is a price correction, not a direct statement that every risky payoff has positive expected excess return.

## Logarithmic wealth as a numeraire

For log utility and unit starting wealth, $U'(X)=1/X$. Under the finite-state optimality and positivity assumptions, baseline normalization implies $Y_T^*=1/X_T^*$. The reciprocal log-optimal wealth is therefore an SDF. The log utility case lives on positive wealth, unlike the real-line utility domain used earlier, so feasibility must respect that domain.

This relationship motivates the continuous-time construction, where the reciprocal of a growth-optimal wealth process is a natural local deflator. Expected-log optimality still needs integrability if claimed as an ordinary expectation statement. Maximizing the local log-growth drift pathwise and proving a deflator identity are related but not identical to establishing every expected-utility existence theorem.

## Itô market and market prices of risk

The baseline savings account satisfies $dS_t^0/S_t^0=r_tdt$. Risky assets have

$
\frac{dS_t^i}{S_t^i}=b_t^idt+(\sigma_t^{\cdot i})'dW_t,
$

where $W$ is $m$-dimensional Brownian motion, $\sigma$ is $m\times d$, and $c=\sigma'\sigma$ is positive definite. Thus $d\le m$. When $d<m$, some Brownian directions are not spanned by traded risky returns.

A market-price-of-risk process $\lambda$ satisfies $\sigma'\lambda=b-r\mathbf1$. All solutions are

$
\lambda=\lambda^*+\kappa,\qquad \lambda^*=\sigma c^{-1}(b-r\mathbf1),\qquad \sigma'\kappa=0.
$

The components are orthogonal, so $\|\lambda\|^2=\|\lambda^*\|^2+\|\kappa\|^2$. The null-space component prices unspanned shocks without changing the drift restrictions for traded assets. In a square full-rank model, that freedom disappears.

Portfolio fractions $\pi_t$ generate positive wealth according to

$
\frac{dX_t^\pi}{X_t^\pi}=\left[r_t+\pi_t'(b_t-r_t\mathbf1)\right]dt+(\sigma_t\pi_t)'dW_t.
$

Admissibility requires finite integrals of absolute excess-return drift and quadratic variation, as in equation 2.2. The lower wealth bound rules out doubling strategies. Positivity is an economic credit/admissibility restriction; it is not a conclusion that shorting and leverage are unrestrictedly safe.

## Growth portfolio and no-unbounded-profit condition

Itô's formula gives the log drift $r+\pi'(b-r\mathbf1)-\tfrac12\pi'c\pi$. Its pointwise maximizer is $\pi^*=c^{-1}(b-r\mathbf1)$. It is admissible when

$
\int_0^T\|\lambda_t^*\|^2dt<\infty\quad P\text{-almost surely}.
$

The associated deflator is

$
Y_t^*=\frac1{X_t^*}=\beta_t\exp\!\left[-\int_0^t(\lambda_u^*)'dW_u-\tfrac12\int_0^t\|\lambda_u^*\|^2du\right].
$

Integration by parts cancels the drift in $Y^*S^i$, making it a local martingale. Theorem 2.6 connects existence of such deflators, finite integrated squared market price of risk, and terminal unit-capital wealths bounded in probability. The last condition is No Unbounded Profit with Bounded Risk: for every $\varepsilon>0$, some finite $L$ bounds $P(X_T^\pi>L)$ by $\varepsilon$ uniformly over admissible portfolios. The printed second statement omits the “less than infinity” part; the finite-integral condition above restores the intended assertion.

This is weaker than the no-free-lunch condition yielding an equivalent local martingale measure. A positive local deflator makes positive deflated wealth a supermartingale, but its expectation can fall. It need not normalize to an equivalent probability density at the horizon.

## General deflators and a printed exponential error

In the Brownian filtration, the intended family is

$
Y_t=Y_t^*\mathcal E\!\left(-\int_0^t\kappa_u'dW_u\right),\qquad \sigma_t'\kappa_t=0,
$

with local square integrability. In ordinary exponential notation the second factor is

$
\exp\!\left[-\int_0^t\kappa_u'dW_u-\tfrac12\int_0^t\|\kappa_u\|^2du\right].
$

Theorem 2.7's printed expression lacks the factor one-half on the quadratic-variation term. That is not cosmetic: without it, the exponential has an extra drift and generally is not the required stochastic exponential. The corrected formula follows directly from Itô's formula and the stated local-martingale property. If the filtration contains additional randomness, further orthogonal local-martingale components require an appropriate representation and integrability treatment; the simple Brownian parametrization is no longer exhaustive by itself.

To define $Q$, the process $Y S^0/S_0^0$ must be a **true** martingale with initial value one. A stochastic exponential's positivity and local-martingale property alone are insufficient. Likewise, equality $S_0^i=E_P[Y_TS_T^i]$ needs true-martingale behavior for that deflated asset, not merely localization.

## Bessel examples and admissibility

Example 2.4 takes a constant savings account and a three-dimensional Bessel asset. Its inverse is a strict local martingale. A local deflator exists but cannot be used as a unit-expectation density in the naive way. This explicitly separates deflator existence from equivalent-measure existence.

Example 2.8 reverses the construction: the risky asset is the reciprocal of a three-dimensional Bessel process. The physical measure is the unique equivalent local martingale measure, yet $E_P[S_T^1]<S_0^1=1$. An expectation-based replication can cost less than buying the traded asset. Shorting the expensive asset and holding the cheaper terminal replication seems attractive, but the combined path can have unbounded downside before maturity, violating the imposed credit limit. Terminal payoff equivalence alone does not make that trade admissible.

The lesson is that law-of-one-price arguments require both the relevant strategy class and the right martingale/integrability conditions. The manuscript's strongest pricing equalities should not be carried from finite-state models into continuous time without checking those requirements.

## Nontraded risks and scope

With deterministic rates and Markov volatility $\sigma=\Sigma(S)$, traded-asset dynamics under an admissible pricing measure have riskless drift and the same volatility specification. Subject to the needed uniqueness-in-law conditions, claims depending only on the traded state have the same valuation across the null-space choices. That conclusion is conditional on the model and existence of the required pricing measures.

For a nontraded process $dZ_t=a_tdt+f_t'dW_t$, the pricing-measure drift is $a_t-f_t'\lambda_t^*-f_t'\kappa_t$. It is independent of $\kappa$ only if the volatility vector lies in the traded Brownian-risk span, $f_t\in\operatorname{range}(\sigma_t)$. The text calls this the range of $\sigma'$; with its stated $m\times d$ dimensions, the dimensionally consistent span is the range of $\sigma$. Otherwise agent-specific prices of unspanned risk matter.

There are no empirical datasets, estimated coefficients, costs or validation windows in this work. Reproduction means reconstructing the finite-state first-order calculations, the linear-algebra decomposition of risk premia and the Itô drift cancellations, while enforcing the stated admissibility and integrability conditions. Its practical value is to show exactly where common SDF pricing identities hold, where incomplete-market preferences enter, and where local-martingale shortcuts can give incorrect valuation equalities.
