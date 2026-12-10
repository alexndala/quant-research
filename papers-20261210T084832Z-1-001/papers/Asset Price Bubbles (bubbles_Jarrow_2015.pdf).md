# Asset Price Bubbles

Robert A. Jarrow (2015), *Annual Review of Financial Economics* 7, 201–218; DOI 10.1146/annurev-financial-030215-035912. [Source PDF](<../../Finance/bubbles_Jarrow_2015.pdf>). The article occupies the first 18 of the supplied 20 PDF pages; the remaining pages are the volume contents. Printed pagination is used below. This is a theoretical literature review, not a completed empirical bubble-detection experiment.

## Why this matters

A price exceeding an expected discounted payoff need not imply an exploitable arbitrage when the discounted price is only a local martingale and admissible trading strategies are constrained by a lower wealth bound. That mathematical distinction changes derivative valuation and the interpretation of apparent mispricing. The paper organizes bubble theory by increasingly restrictive economic assumptions: no free lunch with vanishing risk, no dominance and equilibrium.

Its useful contribution is to connect classical infinite-horizon bubble models with continuous-time strict-local-martingale models and to organize possible empirical tests. A bubble in this framework is model-relative, depending on the pricing measure, cash flows and liquidation rule. It is not synonymous with a rapid price rise, a crash forecast or a disagreement with one analyst's valuation.

Several source statements require care before implementation. In particular, a proof equates bounded terminal payoff with a bounded price process without supplying the needed condition, and the put–call proof contains a sign typo. The discussion below separates the framework's valid identities from conclusions requiring additional assumptions.

## Economy, traded gains and fundamental value

The base economy is competitive and frictionless, with a money-market account $B_t=\exp(\int_0^tr_u\,du)$ and a nonnegative risky ex-dividend price $S_t$. The stated short rate is nonnegative. A stopping time $\tau$ is the risky asset's liquidation date, $X=S_\tau$ its terminal payoff and $D_t$ cumulative nonnegative cash distributions. After liquidation, terminal proceeds are invested in the money-market account.

Cash distributions must be included when testing martingale properties. Discounted accumulated gains are

$
\widetilde G_t=\frac{S_t}{B_t}+\int_0^t\frac1{B_u}\,dD_u.
$

Predictable self-financing trading strategies are restricted to be admissible, with wealth bounded below. This excludes doubling strategies. The economic model is not the one in which traders can maintain unlimited negative wealth while waiting for a sure eventual gain.

Under the relevant fundamental-theorem conditions, no free lunch with vanishing risk, NFLVR, gives an equivalent local martingale measure $Q$ for discounted gains. Because markets can be incomplete, that measure need not be unique. The review assumes a particular market-selected $Q$, motivating it by embedding the model in a larger complete economy. This is a substantive selection assumption. Observing a few option prices generally does not identify a unique full path law without further restrictions.

For $t<\tau$, fundamental value is

$
FV_t=B_tE_Q\left[\frac{X\mathbf1_{\{\tau<\infty\}}}{B_\tau}
+\int_t^\tau\frac1{B_u}\,dD_u\;\middle|\;\mathcal F_t\right],
\qquad \beta_t=S_t-FV_t.
$

The indicator excludes a literal terminal cash payment at infinite time. The bubble is the excess of the resale price over the specified discounted holding-to-liquidation cash flows under the selected measure. The formula does not use a physical expected return without a risk adjustment.

A nonnegative local martingale is a supermartingale. Applying conditional expectation and the necessary limiting argument to accumulated gains gives $S_t\geq FV_t$, hence $\beta_t\geq0$. This nonnegativity result relies on the stated asset/cash-flow setup. It should not be transferred indiscriminately to exchange-rate bubble definitions or a different numeraire, which the paper treats separately.

## Three lifetime categories

Theorem 4, pp. 206–207, distinguishes bubbles by liquidation time and integrability:

| Type | Lifetime setting | Mathematical feature |
|---|---|---|
| 1 | Positive probability of no finite liquidation | A component at infinity is excluded from the cash-flow fundamental value |
| 2 | Liquidation finite almost surely but not bounded by a fixed date | Failure of uniform integrability can matter even when the relevant process is a martingale at finite times |
| 3 | Liquidation bounded by a fixed date | A nonzero bubble requires a strict local martingale rather than a true martingale over the relevant horizon |

These are not rankings of crash severity. A strict local martingale is locally fair after suitable stopping, but does not preserve the unconditional expectation property of a true martingale. Uniform integrability is a stronger condition governing limits and stopping arguments; replacing it with finite expectation at individual dates can invalidate a proof.

The review connects discrete-time models to types 1 and 2, while finite-horizon continuous trading permits type 3 under the weaker NFLVR setting. Its remarks about local versus true martingales should be read with the integrability conditions of the underlying discrete-time framework, rather than as permission to ignore integrability for arbitrary processes.

When $\tau<\infty$ almost surely, the source gives $\beta_\tau=0$ and an absorbing-zero property under a fixed pricing measure: once the nonnegative bubble reaches zero, it does not restart. For a nonnegative supermartingale, zero conditional expectation leaves no positive future mass. The paper regards this as a limitation of the model's description of bubble births. Changing the selected measure or economic structure can change the fundamental value and relax that conclusion, but then one has changed the model rather than violated the fixed-model identity.

## A reproducible diffusion criterion

Example 8 considers a nonnegative one-dimensional diffusion with state-dependent volatility. To apply the stated integral criterion cleanly, work directly in a zero-rate model or specify the discounted state process $Y$ as

$
dY_t=\sigma(Y_t)\,dW_t^Q.
$

Subject to the requisite existence and boundary conditions for the nonnegative diffusion, the criterion is

$
\int_\varepsilon^\infty\frac{x}{\sigma(x)^2}\,dx<\infty.
$

Finiteness corresponds to a strict local martingale in the setting cited by the review. The behavior at large prices is crucial. For $\sigma(x)=c x^p$, $c>0$, the integrand is $c^{-2}x^{1-2p}$, whose integral at infinity converges exactly when $p>1$. This power-law illustration is derived here from the criterion; it is not a calibration in the source.

An implementation must check boundary behavior at zero, nonexplosion and the model class to which the criterion applies. The source moves from an undiscounted SDE to a discounted equation retaining the same volatility notation. With nonzero or stochastic rates, dividing the asset by $B_t$ changes its diffusion coefficient and possibly its state dependence. One should not apply the zero-drift state-only criterion to the undiscounted coefficient without that transformation.

The criterion is global in the state space. Historical prices cover a finite interval, so estimating volatility well on observed prices does not identify its behavior arbitrarily far into the upper tail. Two extrapolations that agree over the observed range can imply different martingale classifications. This is a central limitation of interpreting a fitted superlinear volatility coefficient as a model-free bubble finding.

## Stochastic-volatility illustration and reconstruction limits

Example 9 writes, under a selected $Q$,

$
\frac{dS_t}{S_t}=r_tdt+v_t^\alpha(\sigma_1dW_{1t}+\sigma_2dW_{2t}),
$

$
\frac{dv_t}{v_t}=\rho(b-v_t)dt+a_1dW_{1t}+a_2dW_{2t},
$

with independent Brownian motions, $v_0=1$, $\alpha>0$, $\rho\geq0$ and $b>0$. It reports a bubble condition involving $a_1\sigma_1+a_2\sigma_2>0$, referring to Sin's work. The review supplies no proof covering every displayed parameter combination. A reproducer should check the original theorem's parameter and boundary conditions before treating this sign alone as a universal decision rule; mean reversion and the power of $v$ can affect the relevant explosion test.

The example illustrates incompleteness because two Brownian sources drive a system with fewer independent traded risky exposures. It is not a fitted stochastic-volatility experiment: coefficients, observations, estimation method and a liquidation rule are not supplied. Any simulation with chosen numbers would be an additional example rather than a reproduction of a reported empirical result.

## Bounded payoffs: an important gap in the printed proof

Theorem 7 says bounded discounted terminal payoff and bounded accumulated distributions exclude type 3 bubbles. Its proof asserts that the whole discounted gains process must then be bounded. That implication does not follow from a terminal bound alone: a process can make arbitrarily large intermediate excursions and still end at a bounded value. A bounded local martingale is indeed a true martingale; the missing step is establishing boundedness or another sufficient uniform-integrability condition for the price process itself.

A direct mathematical diagnostic makes the distinction explicit. For fixed $T$, let $a(t)=t/(T-t)$ for $t<T$ and $M_t=\exp[W_{a(t)}-a(t)/2]$, with $M_T=0$. The exponential tends to zero almost surely as its clock tends to infinity, while $E[M_t]=1$ at every $t<T$. Localizing at upper hitting levels gives bounded stopped martingales, but the full process loses expectation at $T$. Its terminal payoff is bounded, yet the price path is not bounded by a common deterministic constant. This is an explanatory counterexample constructed here, not a model or result reported by Jarrow.

Consequently the source's put and bond bubble exclusions should not be used solely on the argument that their terminal payoff is bounded. A reliable implementation needs an appropriate bound, no-dominance restriction, superreplication comparison or integrability condition that makes their traded prices equal to their discounted payoff expectations. This qualification affects the proposed option-based empirical test as well as a proof detail.

## No dominance adds economic structure

The review's no-dominance condition, ND, excludes holding an asset when a cheaper admissible strategy delivers at least its cash flows and terminal payoff, with a strict improvement in the relevant comparison. Dominance and NFLVR differ because shorting the allegedly overpriced unbounded asset can produce an inadmissible wealth process. A comparison of two holdings need not produce an allowed zero-cost arbitrage after shorting one of them.

The economic intuition is that an investor seeking an asset's cash flows would prefer a cheaper dominating synthetic claim. If everyone can and does make that substitution, a positive supply cannot clear at the dominated price. This is additional collective economic structure, not the same as checking a few static quote inequalities.

Theorem 14 states that a complete market satisfying NFLVR and ND has no type 2 or type 3 bubbles. Replicability of the fundamental cash flows is crucial to the proof. Incomplete markets can lack the admissible replicating strategy, so completeness cannot simply be dropped. The paper discusses equilibrium as a further restriction and separates frictionless competitive results from models with constraints or strategic price impact.

The literature review includes rational infinite-horizon settings, heterogeneous beliefs, short-sale limits and large traders who influence prices. These mechanisms are different from a strict-local-martingale residual in one fixed frictionless model. Calling all of them bubbles does not establish that the same statistical test identifies each mechanism.

## Derivative pricing identities

For a nondividend-paying underlying, strike $K$ and maturity $U$, the exact terminal identity is

$
(S_U-K)^+-(K-S_U)^+=S_U-K.
$

The printed proof of Theorem 16 has a plus between the call and put payoffs, which is incorrect. A plus produces $|S_U-K|$. The call-minus-put identity is the one consistent with parity and the displayed valuation formula.

Under the stated ND setting, put–call parity is $C_t=P_t+S_t-Kp(t,U)$, where $p$ is the traded zero-coupon bond price. If the put and bond are valued by their discounted expectations under the additional conditions discussed above, then algebra yields

$
C_t=B_tE_Q\left[\frac{(S_U-K)^+}{B_U}\middle|\mathcal F_t\right]
+\delta_t(U),
$

$
\delta_t(U)=S_t-B_tE_Q\left[\frac{S_U}{B_U}\middle|\mathcal F_t\right]
=\beta_t-B_tE_Q\left[\frac{\beta_U}{B_U}\middle|\mathcal F_t\right].
$

The final equality uses the source's no-cash-flow decomposition under its fixed measure. This martingale defect is not automatically the entire lifetime bubble $\beta_t$ when $U$ precedes liquidation; the remaining expected bubble at option expiry must be subtracted. At liquidation $\beta_U=0$.

Thus a European call can differ from the naive discounted-payoff expectation in a bubble model while parity still holds. A parity test alone is not a complete bubble test. Conversely, a parity discrepancy in real quotes can reflect spread, asynchronous timestamps, dividends, exercise style, borrowing constraints or fees rather than the theoretical effect studied here.

The review also discusses early exercise of American calls without dividends, forward-price inheritance of the underlying bubble, and futures bubbles arising independently through settlement mechanics. These are cited theoretical results, not estimates or executable pricing algorithms supplied in the article. American options require an optimal-stopping problem, and futures require their own gains process; treating either as an ordinary European terminal expectation would lose the mechanism.

## Empirical proposals and what is actually reported

Section 6 gives three approaches. First, specify rates, distributions, liquidation and $Q$, then compare observed price with the resulting fundamental value. A rejection jointly rejects the no-bubble condition and that entire valuation model. Cash flows at infinity, liquidation rules and the pricing measure are not directly observed.

Second, specify and estimate the asset-price process itself, then classify parameters by a martingale criterion such as the diffusion integral. This can be tested against observed price dynamics, but remains conditional on the chosen process, tail extrapolation and statistical estimation. The review cites applications to dot-com stocks in 1998–2000 and LinkedIn in 2011, reporting qualitative findings. It does not give the data sample, estimated coefficients, sampling intervals, bandwidths, test thresholds, confidence intervals or numerical bubble sizes needed to replicate those applications.

Third, validate a model on put prices and use calls to assess the residual valuation defect. The paper presents this as an unexplored proposal at publication, not a completed experiment. It requires correctly synchronized European options, an appropriate treatment of dividends and rates, and defensible put and bond valuation assumptions. Good put fit does not uniquely identify an entire pricing law or validate every upper-tail extrapolation. Errors shared by the pricing model and option observations can contaminate the inferred residual.

No train/test split, predictive crash exercise or portfolio rule appears here. An independent extension should specify the detection target, identify the required measure, estimate on information available at each date, report sensitivity to unobserved-tail behavior, and distinguish a model rejection from a proven bubble. These are research requirements suggested by the framework, not numerical results in the source.

## Practical interpretation

The review's strongest insight is that local martingale, martingale and uniformly integrable martingale are economically consequential distinctions. The source organizes when the excess of price over a specified cash-flow value can persist and how that excess enters derivative relations. It also shows why admissibility, completeness, constraints and measure selection cannot be omitted from an argument based on arbitrage.

For implementation, preserve those assumptions, correct the payoff identity, and repair the bounded-payoff inference before using its derivative exclusions as a foundation. The article provides a conceptual and mathematical map; it does not supply a validated market-wide bubble detector or a reliable rule for timing a crash from a fitted price process alone.
