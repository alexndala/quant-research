# Performance Measures

Jean-François Bacmann and Stefan Scholz. Three-page encyclopedia entry; the supplied file does not establish its publication year. [Source PDF](<../../Finance/EncyclopediaQuantFinance/SharpeRatio.pdf>). The filename understates the scope: this entry covers distribution-based ratios, factor alpha, and attribution using holdings. It is a methodological overview, without a new empirical experiment. Equation numbers below refer to the source unless stated otherwise.

## Why this matters

Performance measures answer different questions. Sharpe measures mean excess return per unit of volatility; Sortino substitutes shortfall variability; Stutzer measures an asymptotic failure probability; Omega compares expected gains and losses around a specified threshold. Factor alpha asks whether returns exceed a model-based benchmark. Holdings attribution asks whether portfolio decisions outperform characteristic-matched alternatives. These quantities cannot be interpreted interchangeably as evidence of managerial skill.

The useful contribution is a compact bridge between these approaches. Reimplementation requires careful attention to return frequency, threshold units, timing of holdings, and the economic meaning of the benchmark. Some broad claims in the entry need qualification; those qualifications are identified explicitly below.

## Distribution-based measures

Let $R_t$ be a periodic simple return, $r_t=R_t-R_{f,t}$ its excess return, and $T$ the observation count. Source equation (1) defines the ex-post Sharpe ratio as $\bar r/\hat\sigma_r$. The paper associates its interpretation with normal returns or quadratic preferences and with independent, identically distributed observations. The numerical definition itself does not require those assumptions. They concern its sufficiency as a preference ranking and the distribution or annualization of its estimator. Serial dependence invalidates mechanical square-root-of-time scaling; asymmetric payoffs can give equally ranked Sharpe ratios very different downside risks. The entry supplies no serial-correlation correction or confidence interval implementation.

For a minimum acceptable periodic return $m$, equations (2)–(3) give

$
D_m=\sqrt{\frac1T\sum_{t=1}^{T}\mathbf1_{\{R_t<m\}}(R_t-m)^2},\qquad \operatorname{Sortino}(m)=\frac{\bar R-m}{D_m}.
$

The denominator averages over **all** $T$ observations, including zero contributions from returns above the threshold. Dividing by the number of shortfall observations gives a different statistic. The threshold must have the same periodic units as returns. A zero denominator produces an undefined or infinite ratio, which needs an explicit reporting convention; it is not evidence that the strategy is riskless.

The Stutzer index in equation (4) is

$
I=-\lim_{T\to\infty}\frac1T\log\Pr(\bar r_T\leq0).
$

The source uses the decay rate itself, not its signed square-root transformation. For independent normal excess returns with positive mean $\mu$ and variance $\sigma^2$, $I=\mu^2/(2\sigma^2)$, half the squared population Sharpe ratio. This equality follows from the normal lower-tail exponent and applies on the positive-mean branch. If the mean is negative, failure is not a rare event and its rate is zero; squaring a negative Sharpe ratio would give a misleading positive answer.

A useful reconstruction, beyond the entry's displayed formulas, is to estimate the positive-mean rate through

$
\hat I=\sup_{\theta\leq0}\left[-\log\left(\frac1T\sum_t e^{\theta r_t}\right)\right].
$

Use stable log-sum-exp evaluation and check whether the optimum is on the boundary. This is an empirical large-deviation construction, not a finite-sample guarantee. Positive expected excess return alone does not ensure exponential decay: suitable moment-generating-function and dependence conditions are needed. Heavy lower tails can invalidate the asserted exponential behavior. The entry does not supply these regularity conditions, a sampling correction, or a recommended optimizer.

Equation (5) defines Omega at return threshold $\tau$:

$
\Omega(\tau)=\frac{E[(R-\tau)_+]}{E[(\tau-R)_+]},\qquad
\hat\Omega(\tau)=\frac{\sum_t\max(R_t-\tau,0)}{\sum_t\max(\tau-R_t,0)}.
$

Both expectations require finite first moments; higher moments need not exist. The **whole threshold curve** can encode distributional information, but a scalar Omega at one threshold cannot. The source's statement that all moments are embodied should therefore be read with existence qualifications. Plot the threshold curve rather than silently choosing a threshold after seeing favorable results.

## An important qualification to the Omega ranking claim

Page 2 claims that pointwise dominance of one Omega curve implies second-order stochastic dominance. That implication is too strong. The following counterexample is an analytical check constructed for this note, not a finding reported by the authors.

Let $A$ return $0$ with probability $0.9$ and $100$ with probability $0.1$; let $B$ return $-1$ with probability $0.1$ and $1$ with probability $0.9$. For $0<\tau<1$,

$
\Omega_A(\tau)=\frac{0.1(100-\tau)}{0.9\tau},\qquad
\Omega_B(\tau)=\frac{0.9(1-\tau)}{0.1(1+\tau)}.
$

Cross-multiplication reduces $\Omega_A\geq\Omega_B$ to $1+0.18\tau+0.8\tau^2>0$. Between $-1$ and $0$, $A$ has no shortfall and $B$ does; between $1$ and $100$, $B$ has no upside and $A$ does. With the usual limiting conventions at zero denominators, $A$ dominates in Omega. Nevertheless,

$
E[(0.5-A)_+]=0.45>0.15=E[(0.5-B)_+].
$

This violates the lower-partial-moment condition necessary for $A$ to dominate $B$ in increasing-concave order. Indeed, the increasing concave utility $u(x)=\min(x,0.5)+0.001x$ has expectations $0.06$ for $A$ and $0.3508$ for $B$. Omega dominance does not replace a general utility or stochastic-dominance analysis. This qualification matters when measures are used to rank strongly right-skewed payoff distributions.

## Factor alpha and its estimation problem

Equation (6) writes the fund's excess return as

$
r_t=\alpha+\sum_j\beta_jF_{jt}+\varepsilon_t.
$

The factors and dependent variable must use consistent excess-return conventions. Alpha is the intercept conditional on that factor specification, not an invariant property of a fund. The entry describes the progression from a market benchmark to size, value, momentum, and hedge-fund-specific factors. Linear stock factors can leave option-like or dynamic hedge-fund exposures in the intercept.

The authors emphasize track-record length. They cite the use of longer histories of additional benchmark-priced assets to improve estimation, and bootstrap approaches for distinguishing unusual realized alpha from luck. These are literature pointers, not fully specified procedures in this entry: there is no dataset, estimation window, prior specification, bootstrap block length, multiple-testing correction, or numerical alpha estimate to reproduce. A serious implementation must specify these inputs independently and cannot label a positive point estimate as skill without inference and benchmark diagnostics.

## Holdings information and the characteristic decomposition

Equations (7)–(8) relate beginning-of-period weights to subsequent returns:

$
P_H=\sum_i\operatorname{Cov}(w_{i,t-1},R_{it}),\qquad
\hat P_H=\sum_i\frac1T\sum_t(w_{i,t-1}-\bar w_i)R_{it}.
$

Here $\bar w_i$ is a benchmark or long-run average weight. Timing is essential: using end-of-period weights would mix decisions with realized returns. A full-sample average can be a retrospective evaluation benchmark, but it must not be presented as a real-time trading input. Holdings frequency also misses intraperiod transactions; gross holdings returns omit fees and execution costs.

To make equations (9)–(11) explicit, let $B^{n}_{it}$ be period-$t$ return on the characteristic benchmark assigned to stock $i$ at $t-1$, and $B^{o}_{it}$ the current return on the benchmark assigned at $t-k-1$. Define

$
CS_t=\sum_iw_{i,t-1}(R_{it}-B^n_{it}),
$

$
CT_t=\sum_i\left(w_{i,t-1}B^n_{it}-w_{i,t-k-1}B^o_{it}\right),\qquad
AS_t=\sum_iw_{i,t-k-1}B^o_{it}.
$

Characteristic selectivity compares current holdings with matched stocks; characteristic timing compares their current benchmark return with the older portfolio's benchmark return; average style is that older benchmark portfolio's return. Adding the three expressions cancels both benchmark terms and recovers $\sum_iw_{i,t-1}R_{it}$ exactly. This telescoping identity checks implementation, but does not establish that selectivity or timing is causal skill.

The entry identifies characteristic matching but does not specify the stock universe, breakpoints, characteristic observation lags, update frequency, or the horizon $k$. Replication must also handle securities entering or leaving the portfolio and avoid survivorship-biased benchmarks. Without those choices, the formulas define a family of attribution methods rather than one uniquely reproducible backtest.

## Practical conclusion

A defensible evaluation should retain the measure's question: distributional reward versus risk, returns unexplained by a specified model, or decisions relative to matched holdings. Report threshold and frequency choices, denominator conventions, gross versus net returns, missing-data treatment, and uncertainty alongside any ranking. This entry provides the mathematical map and references; it provides neither a new performance dataset nor evidence that a single scalar measure identifies manager skill across all payoff distributions.
