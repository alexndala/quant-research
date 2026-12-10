# Fixed Income Engineering

Robert L. Kosowski and Salih N. Neftci, *Principles of Financial Engineering*, third edition, 2015, chapter 14, pp. 459–505. Page references use printed numbering. [Local PDF](<../../Finance/FinancialEngineering2/Chapter-14---Fixed-Income-Engineerin_2015_Principles-of-Financial-Engineerin.pdf>)

## Why this matters

A swap curve serves two purposes in the chapter. It summarizes market prices for deterministic cash-flow equivalents, and it initializes a stochastic model for jointly moving forward rates. The first is a calibration problem. The second introduces volatilities, correlations, numeraires and dynamics. An ordinary swap can be priced from individual rate expectations because each coupon is linear in one fixing. A CMS coupon links the same number of cash flows to a rolling swap rate whose numerator and denominator depend on several points on the future curve. That coupon makes the joint dynamics relevant.

This distinction also helps isolate different sources of convexity. Changing the payment date of a coupon without changing its fixing creates a change of probability weighting. Changing the fixing date changes the underlying forward exposure even before accounting for volatility. Historical LIBOR conventions make the chapter a clean single-curve teaching case. Actual contract replication requires contractual start, fixing and payment dates, a collateral discount curve, and the appropriate projection curves and basis quotes.

## Par swaps, weighted forwards and calibration

Let $P(t,U)$ denote the unit zero PV, $F_i(t)$ the simple forward for floating accrual $[T_i,T_{i+1}]$, and $\delta_i$ its year fraction. Assume fixing at $T_i$, payment at $T_{i+1}$, unit notional initially, and first a common fixed/floating schedule. A strip of par FRAs replaces each floating fixing $L_i$ with $F_i$ at no initial cost. The fixed payer PV on notional $N$ and fixed coupon rate $K$ is

$
A(t)=\sum_i\delta_iP(t,T_{i+1}),\qquad
s(t)=\frac{\sum_i\delta_iP(t,T_{i+1})F_i(t)}{A(t)},\qquad
V_{\rm pay}(t)=NA(t)(s(t)-K).
$

A fixed receiver has opposite sign. When fixed dates and accrual factors differ from floating ones, use the actual fixed annuity in the denominator and retain the floating accrual and discount weights in the numerator. A coupon whose fixing is already known uses that contractual fixing when calculating its remaining PV. For spot-starting and forward-starting structures with no broken periods, the single-curve identity $1+\delta_i F_i=P(t,T_i)/P(t,T_{i+1})$ makes the floating leg telescope. Thus the floating leg’s PV is $N[P(t,T_{\rm start})-P(t,T_{\rm end})]$. The fixed-payer synthetic on pp. 469–470 is long a zero at the swap start and short the coupon bond at the end. The equality is a present value relation supported by floating funding and rollover. The future fixing-dependent swap payments are different from the fixed coupon flows on the bonds alone.

The three-period example on pp. 467–468 uses payment dates 12, 18 and 24 months after a six-month forward start. FRA bid rates for consecutive six-month periods from today are 4.05%, 4.15%, 4.32% and 4.50%, with asks 4.07%, 4.17%, 4.34% and 4.54%. Using the book’s 0.5 accrual and its illustrative 12-, 18- and 24-month strip asks 96.02, 93.99, 91.92 gives weights close to $(0.341,0.333,0.326)$. Their combination with the three relevant FRA quotes gives indicative par levels about 4.32% and 4.35%, with the text printing 4.32% and 4.34%. Recomputing the entire curve from the bid-rate strip and from the ask-rate strip separately yields weighted rates 4.32079% and 4.34729%. This checks the numerical scale. It does not establish an executable bid–ask set because the simultaneous availability and financing of all legs matter. The authors emphasize that a Treasury strip quoted for an actual trade is not in general the collateral discount instrument for a swap.

With a spot start, annual fixed payments through $T_n$, $P(t,T_0)=1$ and a quoted par rate $s_n$, solve maturity by maturity. If all earlier coupon dates are known,

$
P(t,T_n)=\frac{1-s_n\sum_{j=1}^{n-1}\delta_jP(t,T_j)}{1+s_n\delta_n}.
$

For the example on p. 503 the one-year forward is 5%, and par rates for 2–7 years are 6.20%, 6.40%, 7.00%, 7.50%, 8.10% and 8.70%. With all year fractions one, the resulting discount ladder from one to seven years is approximately $(0.952381,0.886019,0.829269,0.760059,0.691089,0.616444,0.540968)$. The first forward after the one-year input is 7.48988%, obtained as the ratio of the first two discount factors minus one. The exercise’s alternative bootstraps take forward rates or bond prices as inputs and reverse the identities. The continuous zero yield is $-\log P(t,T)/(T-t)$. The par yield for precisely the same discount curve and coupon schedule equals the vanilla single-curve par swap rate by construction. If intervals between quoted maturities contain coupon dates with no liquid instruments, choose an interpolation family and calibrate all nodes against the actual instrument cash flows. Round-trips should match all input quotes within their tolerances. Strictly positive discount factors are required. The decreasing-discount claim on p. 463 presumes positive relevant forward rates. Negative simple rates can coexist with positive discount factors.

## Price measures and a joint forward-rate model

The finite-state argument on pp. 474–478 begins with discount state prices $q_j$ at a future date $u$. For a strictly positive traded numeraire $N^a$ with no intervening payouts, the probability of state $j$ is $p^a_j=q_jN^a_u(j)/N^a_t$. It sums to one because state prices reprice $N^a_t$. Cash-paying numeraires can be expressed as reinvested wealth processes. Between two numeraires $a,b$ the density on the information available at $u$ is

$
\left.\frac{dQ^a}{dQ^b}\right|_u
=\frac{N^a_u/N^b_u}{N^a_t/N^b_t}.
$

For $N^a=P(\cdot,U)$, a payout $X$ at $U$ prices as $P(t,U)E_t^{Q^U}[X]$. The par FRA for $[T_i,T_{i+1}]$ paid at its accrual end gives $F_i(t)=E_t^{Q^{T_{i+1}}}[L_i]$. Using the savings account as numeraire generally leaves a stochastic discount inside the expectation; using the bond for the coupon payment date moves the discount outside. The word “unbiased” in the chapter refers to the specified pricing measure, so these equalities do not supply a physical forecast.

The LIBOR market model sets proportional diffusion $\boldsymbol{\sigma}_i(t)$ for a positive forward $F_i$ under its own $T_{i+1}$ measure. There it has zero drift by the traded bond-ratio representation. To price a payoff depending on many forwards, use correlated shocks under one common measure. The chapter derives a one-factor correction via successive adjacent bond ratios. For a tenor ending at $T_M$, a multidimensional Brownian expression of the same calculation is

$
\begin{aligned}
dF_i&=F_i\bigg[-\sum_{j=i+1}^{M-1}
\frac{\delta_jF_j}{1+\delta_jF_j}
\,\boldsymbol{\sigma}_i\cdot\boldsymbol{\sigma}_j\,dt
+\boldsymbol{\sigma}_i\cdot d\mathbf W^{T_M}\bigg].
\end{aligned}
$

The final rate has no drift. To verify the sign, use $P(t,T_{i+1})/P(t,T_M)=\prod_{j=i+1}^{M-1}(1+\delta_jF_j)$ as the density’s stochastic part for moving from the terminal measure to the earlier one. Its instantaneous volatility is the weighted sum of later volatilities. Adding the covariance drift under the earlier forward measure cancels the displayed negative term. In a one-factor specification the vector products become scalar products, corresponding to the perfectly correlated innovations in the teaching example. Using separate zero-drift processes with the same simulated random numbers generally fails the numeraire restriction. Each marginal may appear well calibrated and a multi-rate payoff can still be mispriced. See pp. 479–488.

To reproduce the simulation, initialize every tenor rate from the calibrated discount factors. Specify integrated marginal variances and a positive-semidefinite covariance matrix for each time bucket, test it can be factored, and update the drift from the current path state using the later alive forwards. One working approximation is log-Euler with per-step increment $(\mu_i-\|\boldsymbol{\sigma}_i\|^2/2)\Delta t+\boldsymbol{\sigma}_i\cdot\sqrt{\Delta t}Z$, where $\mu_i$ is the proportional drift in the display and the vector $Z$ is standard normal. Refine the time grid or compare predictor–corrector updates. Freeze each rate at fixing, and do not evolve the corresponding fixed coupon thereafter. Check forward and bond ratios as martingales under their respective measures. Use caplet volatility or price inputs for single-rate variances. Swaption prices constrain the joint rate variation, and caps alone leave the correlation structure unidentified. The chapter does not supply a full option surface, fitted correlation matrix or simulation seed. Its MATLAB exercises cover curves and do not constitute a calibration to observed option prices. Unshifted lognormal rates and a single curve are model assumptions; multi-curve markets and rates near or below zero need different specifications.

## CMS with payment-date or annuity reweighting

A CMS coupon fixes a swap rate of a specified maturity while its own coupon accrues on a typically much shorter interval. The chapter’s examples receive two-year swap rates at successive fixings against a constant known rate. If fixing is at $U_k$, payment is at $V_k$, coupon accrual is $\beta_k$ and the underlying par swap rate is $S_k(U_k)$, the fixed coupon rate making the CMS at par is

$
x(t)=\frac{\sum_k\beta_k P(t,V_k)
       E_t^{Q^{V_k}}[S_k(U_k)]}
{\sum_k\beta_kP(t,V_k)}.
$

For a single-curve schedule starting at $U_k$, rebuild the required discount ratios from the forward path and use the telescoped numerator divided by the underlying swap’s fixed annuity. To work under the terminal measure $Q^{T_M}$ for all coupons, require $T_M$ at or beyond the last date needed in any referenced swap or coupon. For each fixing, the coupon’s contribution to the numerator is

$
\beta_k P(t,T_M) E_t^{Q^{T_M}}\!\left[
S_k(U_k)\frac{P(U_k,V_k)}{P(U_k,T_M)}
\right].
$

This uses a pricing weight at the fixing, not a path discount reconstructed from rates sampled under an incompatible measure. Alternatively, let $A_k(u)$ be the underlying swap’s annuity numeraire. Its forward par rate is a martingale under $Q^{A_k}$. Then

$
E_t^{Q^{V_k}}[S_k(U_k)]
=\frac{A_k(t)}{P(t,V_k)}E_t^{Q^{A_k}}\!\left[S_k(U_k)\frac{P(U_k,V_k)}{A_k(U_k)}\right].
$

The adjustment to the forward par rate equals the covariance of that rate with the normalized discount-to-annuity density. A swaption model gives information about the distribution of the rate under the annuity measure. Approximating $P/A$ as a function of that single rate needs a yield-curve assumption. Simulating joint forwards enables direct calculation of both the payoff and that weight. Chapter 14’s p. 494 derives the same par-rate concept using expected path-discounted cash flows. The example from 2013 about insurance company demand for CMS gives historical motivation. It does not supply liquidity data or an implementation backtest.

## Arrears resets and currency basis

Distinguish the dates in the contract. A conventional coupon based on $L_i$ sets at $T_i$ and pays at $T_{i+1}$. A market FRA with cash settlement at $T_i$ typically used the discounted $(L_i-K)/(1+\delta_iL_i)$ multiplied by accrual and notional in this historical single-curve setup. The two payoffs price identically when the discount factor over $[T_i,T_{i+1}]$ at fixing equals that denominator’s inverse. A fixing of $L_i$ paid linearly and immediately at $T_i$ gives instead

$
E_t^{Q^{T_i}}[L_i]
=\frac{F_i+\delta_i E_t^{Q^{T_{i+1}}}[L_i^2]}
{1+\delta_iF_i}.
$

At fixed reset date, subtraction of $F_i$ isolates the positive variance correction $\delta_i\operatorname{Var}(L_i)/(1+\delta_iF_i)$. Lognormal marginal dynamics under $Q^{T_{i+1}}$ give $E[L_i^2]=F_i^2 e^{v_i}$, where $v_i=\int_t^{T_i}\|\boldsymbol{\sigma}_i(u)\|^2du$. In an entire in-arrears swap whose payment dates are unchanged from an ordinary swap but whose reset moves to each payment date, include both the change of the forward index and the per-coupon convexity. In the zero-volatility limit the two swaps can still have different fair rates if the forward curve is sloped. Therefore the adjusted rate exceeds the same-fixing forward comparator, while the sign of the comparison to an ordinary earlier-fixing swap on the same payment dates requires the curve. In a flat single curve with $F_i=5\%$, $\delta_i=0.5$ and $v_i=0.2^2\times 2$, the pure shift for this fixing is about 1.02 bp. The historical p. 497 discussion links this example to Eurodollar futures. A daily-margined future’s valuation additionally depends on the margin account; its convexity adjustment need not equal this particular forward-measure change.

For a cross-currency trade, build the full skeleton of initial and final exchanges and coupon cash flows in each currency. In a domestic collateral setup, let $X$ be the domestic price of one foreign currency unit, and $X^f(t,V)$ be the delivery FX price under those collateral conventions. A known foreign amount $Y$ payable at $V$ has domestic PV $P_d(t,V)X^f(t,V)Y$. Project floating foreign coupons under consistent foreign projection and collateral curves, or explicitly model the domestic joint expectation of their FX-converted payments. If a foreign fixed spread $b$ is paid on a flat foreign notional $N_f$, its domestic PV is $bA_f^d$ with $A_f^d=N_f\sum_k\beta_k P_d(t,V_k)X^f(t,V_k)$. If domestic cash flows are received and foreign paid, solve $b=(PV_d-PV_f^d(0))/A_f^d$ including any principal exchanges. Changing which side quotes the basis reverses the convention and changes the annuity. Optional intermediate notional resets alter the cash flows and are a separate calculation. A differential or quanto swap applies two different currency indices to payments in one currency. It may still require an FX–rate covariance adjustment, even without stochastic spot conversion of the payoff. A same-currency floating–floating basis swap exchanges two indices and retains their relative risk. See pp. 498–501.

The chapter’s cross-currency cases reflect stress and funding in 2008–2011, and existing source conventions refer to historical LIBOR, Eurodollar futures and then-prevailing settlement and accounting. Verify collateral, fixing and exchange structures before using a historical example to interpret a current quote. Bootstraps can be reproduced directly from the exercise tables. Nonlinear swap and basis prices require consistent discount and projection curves, and joint-volatility calibration is an additional input that the standalone chapter does not supply.
