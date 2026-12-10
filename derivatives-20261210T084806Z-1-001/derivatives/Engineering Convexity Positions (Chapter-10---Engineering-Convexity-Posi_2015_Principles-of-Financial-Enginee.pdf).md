# Engineering Convexity Positions

Robert L. Kosowski and Salih N. Neftci, *Principles of Financial Engineering*, third edition, 2015, chapter 10, pp. 319–349. Page references below use the printed numbering. [Local PDF](<../../Finance/FinancialEngineering2/Chapter-10---Engineering-Convexity-Posi_2015_Principles-of-Financial-Enginee.pdf>)

## Why this matters

The chapter shows how a book with zero initial rate delta can still earn or lose substantial money on a rate move. The simplest example is a long 30-year zero hedged with a short one-year instrument. The hedge subtracts the tangent to the long bond’s price curve. The distance between the curve and its tangent is the local price gain from convexity, before carry, financing, trading costs and moves in rates outside the hedge model.

Two examples matter for derivatives valuation. A contract’s settlement date determines which rate expectation prices it. A floating coupon observed and paid on the same date can have a different fair rate from a coupon observed on that date and paid one tenor later. A domestic-currency payment indexed to foreign equity can also retain sensitivity to equity–FX covariance even though the contractual conversion rate is fixed. These are instances where a delta or a cash-flow label alone gives an incomplete description of the trade.

## Bond convexity and a dynamic hedge

Figure 10.1 depicts a 5.2% ten-year zero yield and a 4.94% thirty-year zero yield. The authors use the downward slope between these maturities to motivate the value of curvature to an investor who can trade and rebalance the long bond. A yield curve alone supplies no test that this mechanism caused the slope. Expected future rates, compensation for rate risk and supply or clientele effects can all matter. The chapter’s model establishes a local P&L mechanism conditional on common rate shocks. A fixed-maturity yield to maturity describes the annualized locked-in return on the zero held to expiry. The hedged strategy trades before that date and has a different P&L definition. See pp. 320–325.

For unit face and annual compounding, write the zero price with remaining maturity $\tau$ as $B(y)=(1+y)^{-\tau}$. At fixed $\tau$,

$
B_y=-\tau(1+y)^{-\tau-1}, \qquad B_{yy}=\tau(\tau+1)(1+y)^{-\tau-2}.
$

The ratio $B_{yy}/B$ gives price-normalized convexity under this convention. A larger duration and convexity per dollar mean a larger local response to a parallel yield change per unit capital. A hedge in bond units requires absolute price derivatives computed at the same rate shock. In the chapter’s one-factor setting the common state is $r$, with prices $B(r,t;T)$ and $S(r,t;T_s)$. The useful hedge ratio is $h=B_r/S_r$ even if the two yields have different loadings on $r$. One owns one long zero and holds $-h$ units of the short zero. Put the residual proceeds or outlay into the money-market account so the portfolio has the intended initial value.

At a fixed time, holding the old hedge through a sufficiently small move $\Delta r$, the mark changes by

$
\Delta B-h\Delta S=\tfrac12(B_{rr}-hS_{rr})(\Delta r)^2+O((\Delta r)^3).
$

Figure 10.4 plots the residual for a nearly linear hedge. With a genuinely curved hedge one has to subtract its gamma too. Rate P&L is calculated before trading to the next hedge. At each rebalance, the cost of changing the position moves cash between securities and the money-market account. Counting that balancing cash flow as a second source of instantaneous marked P&L double counts the economics. Gain attribution should include the evolution of both maturities, actual funding, and the price at which the hedge trades.

The worked example on pp. 326–327 assumes a common yield of 5%, a thirty-year zero, and a short zero approximated by $S=1-r$. The long zero is priced at 0.231377 and its delta is $-6.610784$. Short 6.610784 short zeros per long zero. When the common rate rises to 6%, the long zero is worth 0.174110, and the short hedge gains 0.066108. Fixed-time P&L is 0.008841 per unit face, which rounds to the chapter’s 0.009. Its displayed formula (10.20) has a decimal omission in the short leg: use $1-0.06$. The Taylor approximation, $195.175535(0.01)^2/2$, gives 0.009759. Recompute the hedge at 6% as 4.927645 and cover 1.683139 short bonds. The text’s separate 0.017 calculation measures the gain relative to the original short sale price on the slice just covered. The 0.008841 already includes the marked gains on the entire original short position. If the rate immediately returns to 5% with the new hedge, unchanged maturity and no costs, the second step earns 0.007991 and the round trip 0.016831.

With several rate factors, use a vector of derivatives computed under the same curve shocks, select several liquid hedges and solve a linear system for the first-order exposures. Check the rank of the hedge sensitivities before solving. The relevant residual is the Hessian of the hedged position, which can have both positive and negative eigenvalues even if one scalar convexity measure is positive. A slope or curvature shock can swamp the single-factor gamma gain. Mark-to-market and financing must be on a consistent numeraire and the risk system should retain the exact bump conventions used for the hedge. See pp. 328–334.

## Short-rate PDE and independent replication checks

Let $r_t$ be the continuously compounded short rate and specify its dynamics under the money-market pricing measure $Q$ as $dr_t=\mu_Q(r_t,t)dt+a(r_t,t)dW_t^Q$. In the multiplicative example $a=\sigma r$. A bond is a traded claim and its discounted price is a $Q$ martingale. Applying Itô’s formula gives

$
B_t+\mu_Q B_r+\tfrac12a^2 B_{rr}-rB=0,\qquad B(T,r;T)=1.
$

Here $B_t$ differentiates at fixed state, and $T$ is the maturity. The conditional expectation that solves the PDE under the stated Markov setup is

$
B(t,r;T)=E^Q\!\left[\exp\!\left(-\int_t^T r_u\,du\right)\mid r_t=r\right].
$

This gives a more direct derivation than treating the hedge asset as linear in rates. To recover the same equation from the hedge, compute $g_i=P_{i,t}+\mu_P P_{i,r}+\tfrac12 a^2P_{i,rr}-rP_i$ under physical drift $\mu_P$. No instantaneous arbitrage for the financed delta hedge requires $g_B-hg_S=0$, so each excess drift divided by its sensitivity to the Brownian shock equals $\lambda=g_S/(aS_r)$, where the denominator is nonzero. Then $\mu_Q=\mu_P-a\lambda$. The market price of rate risk is obtained by fitting traded prices or imposing a model for $\lambda$. It is not estimated from the bond’s mechanical price–yield curvature. A stock option has a traded stock as its state variable, so under the usual constant-rate, continuous-dividend model that state’s pricing drift follows directly from the stock carry. See pp. 328–332.

The chapter’s three examples supply useful price benchmarks. For constant $r$, the solution is $e^{-r\tau}$. For Vasicek, take $\mu_Q=\alpha(\kappa-r)$ and $a=\sigma$, and define $C=(1-e^{-\alpha\tau})/\alpha$. Then

$
B=\exp\!\left[-Cr+(\kappa-\sigma^2/(2\alpha^2))(C-\tau)-\frac{\sigma^2 C^2}{4\alpha}\right].
$

In this model the integrated short rate is Gaussian. Its discount expectation equals the discount of the conditional mean times the exponential of half the integrated-rate variance. That describes why volatility can raise the bond price when the pricing drift is held fixed. To test the formula, set $\sigma=0$ and compare with direct integration of the deterministic mean-reverting path. Gaussian rates can be negative. The exercise’s inputs are illustrations.

For CIR take the same mean-reverting drift with $a(r)=\sigma\sqrt{r}$. Let $\gamma=\sqrt{\alpha^2+2\sigma^2}$ and $H=(\alpha+\gamma)(e^{\gamma\tau}-1)+2\gamma$. Then

$
C=\frac{2(e^{\gamma\tau}-1)}{H}, \qquad
B=\left(\frac{2\gamma e^{(\alpha+\gamma)\tau/2}}{H}\right)^{2\alpha\kappa/\sigma^2} e^{-Cr}.
$

Fitting the rate dynamics and fitting the current curve are separate numerical exercises. A finite-difference check should use a rate domain that handles the CIR boundary at zero and test sensitivity to the domain and time grid, especially for exercise parameters that violate $2\alpha\kappa\geq\sigma^2$. A simulation check should preserve nonnegativity in CIR, for example with its exact transition law and a converged integration grid for the path discount. Both analytic models give duration-like rate exposure $B_r=-CB$ and gamma $B_{rr}=C^2B$ at fixed time and model parameters. The exercises on pp. 347–348 compare annualized yields $-\log B/\tau$ over maturity and vary one parameter at a time. This isolates each parameter effect without confusing yield and price units. See pp. 332–333.

## Convexity from pricing, payment dates and embedded options

Daily or continuous settlement makes futures and forward positions economically different in a stochastic-rate setting. In an idealized continuously settled, symmetrically funded setting, write $X_T$ for the terminal settlement quantity and $D_{t,T}$ for the random money-market discount factor. Then the futures quote is $E^Q_t[X_T]$ and the fair forward delivery price is $E_t^Q[D_{t,T}X_T]/E_t^Q[D_{t,T}]$. Thus the forward less futures is

$
\frac{\mathrm{Cov}_t^Q(D_{t,T},X_T)}{E_t^Q[D_{t,T}]}.
$

This formalizes the discussion on pp. 334–335. For a futures **rate** that tends to rise in scenarios where path discounting falls, the futures rate is above the forward rate. With an exchange quote of $100(1-\text{rate})$, the quote difference reverses. The historical example uses Eurodollar futures and USD LIBOR. Application to a different product requires its own fixing or averaging interval, settlement formula and margin remuneration. Contemporaneous correlation with a one-day rate is an intuition. The discount covariance is the quantity to check in simulation.

For the book’s annual single-curve swap, a payer of fixed $s$ receiving floating for $n$ years has unit-notional PV $1-(1+f)^{-n}-s\sum_{i=1}^n(1+f)^{-i}$ when the entire curve is flat at $f$ and shocks parallel. Each discounted fixed cash flow has positive price curvature. Hence the fixed payer’s value is concave in $f$ for nonnegative $s$. Figure 10.5 uses $s=7\%$ and $n=30$. At $f=6\%$ the PV is about $-0.13765$, crossing zero at 7%. The hedge comparison is between entire pricing functions. A product with a linear settlement rule can have the right local delta and a different response to larger moves. The 2001 trade-press report quoted on pp. 337–338 describes a swap-futures redesign intended to improve that match. Its reported market details refer to that episode.

For the FRA examples, let $L$ set at $T_1$ for the accrual ending at $T_2$ with year fraction $\delta$. The standard terminal receipt is $N\delta(L-K)$ at $T_2$. The conventional advance-settled FRA gives $N\delta(L-K)/(1+\delta L)$ at $T_1$, equivalent under the book’s assumptions because the fixing supplies the relevant single-curve discount. The in-arrears version of interest here pays the linear $N\delta(L-K_a)$ at $T_1$, even though the observation refers to the tenor ending at $T_2$. Figure 10.6 plots the reverse signed FRA side near 5%. Payoff and curvature signs should always be specified with the side. In a single-curve world with $P(T_1,T_2)=1/(1+\delta L)$, the fair strikes obey

$
F=E_t^{Q^{T_2}}[L],\qquad
K_a=E_t^{Q^{T_1}}[L]=\frac{E_t^{Q^{T_2}}[(1+\delta L)L]}{1+\delta F},
\qquad K_a-F=\frac{\delta\,\mathrm{Var}_t^{Q^{T_2}}(L)}{1+\delta F}.
$

The density at fixing is the ratio of the $T_1$ and $T_2$ zero numeraires, normalized at $t$. In an unshifted lognormal illustration with annual volatility $\sigma_L$, the variance is $F^2(\exp(\sigma_L^2(T_1-t))-1)$. This isolates the adjustment without fitting a dynamic term-structure model to the chapter’s hypothetical exercise. In a collateralized multi-curve setting the density contains the discount curve and the rate fixing is projected from its own curve. The displayed variance-only formula then requires the single-curve identity or an explicit approximation. Replacing the benchmark name while retaining the old algebra can change the economic payoff. See pp. 338–339, 347–349.

The final trade-press case, dated 1995, reports traders receiving LIBOR in arrears, paying ordinary LIBOR and selling caps against the resulting convexity after rate delta hedging. Reported historical gains were up to 8–10 basis points on certain long or annual-reset trades, generally on at least \$100 million notionals. This is anecdotal evidence of differences in dealer marks, with no independently recorded entry prices, hedge costs or full P&L in the chapter. The adjustment’s size depends on the fixing distribution and hedge prices. Finally, prepayment of fixed-rate mortgages adds an option to the borrower. If rates fall, refinancing can return principal early and truncate the lender’s upside. Effective MBS convexity therefore depends on prepayment behavior, including factors beyond rates. It cannot be computed from a fixed promised cash-flow schedule alone.

## Quanto equity forward and the three-state check

A traditional cross-currency swap exchanges amounts in two currencies, potentially including principals. In the differential swap in pp. 340–342 both interest streams settle in one currency even though one indexes a foreign rate. In the one-year USD/JPY example the first six-month coupon on \$30 million is \$218,250 before the contractual spread, calculated as $30{,}000{,}000(0.0164-0.00185)/2$. The spread paid on the foreign-indexed leg subtracts $15{,}000{,}000c$. Future differentials and the fair spread determine the economic terms. The initial coupon comparison and elimination of contractual spot FX conversion by themselves establish no funding advantage.

For the equity version, let $X_t$ be USD per EUR and $S_t$ the EUR stock price. The USD payoff is $X_t S_T-F_q$, with $X_t$ fixed at trade. In the finite-state example the state FX rates are $(1.05,0.98,0.90)$, the stock levels are $(115,100,90)$, $X_t=0.98$ and $S_t=100$. USD and EUR deposit gross returns are 1.05 and 1.03. Build a three-column USD payoff matrix from one foreign share, one unit of domestic deposit and one unit of foreign deposit, with columns $(X_iS_i,1.05,1.03X_i)$. Solve for the holdings matching the target payoff $0.98S_i$ in every state. The solution is $(0.7777778,60.6666667,-41.5318231)$, using entries in asset units. Their domestic spot costs are $(98,1,0.98)$. The time-$t$ replication cost is \$96.1877, yielding a delivery price of \$100.9971. The chapter quotes \$96.41 and \$101.23. Those values are consistent with using rounded portfolio weights, which lose exact state replication.

There is a more important internal issue with the example. Solve the transpose of the same payoff matrix against spot costs to obtain the discount state-price vector. Multiplying those state prices by 1.05 gives $(0.108738,1.033981,-0.142718)$. The negative third value reveals an arbitrage among the example’s three spanning assets if they can be traded without restrictions at the stated prices. The linear system still identifies the uniquely matched price and the payoff-space method is valid, but the numbers fail the no-arbitrage check. To repair a simulation, choose strictly positive state weights first, compute prices from those weights, and then solve for the hedge. A check for nearly singular payoffs is also useful when scenarios span a narrow range. See pp. 342–345 and equations (10.79)–(10.93).

The covariance sign follows from a clean continuous benchmark. With constant domestic and foreign rates $r_d,r_f$, foreign dividend yield $q$, and lognormal state dynamics, under the domestic pricing measure $X$ has drift $r_d-r_f$. The converted stock $XS$ has domestic ex-dividend drift $r_d-q$. If Brownian shocks to $X$ and $S$ have correlation $\rho$ and annual volatilities $\sigma_X,\sigma_S$, the Itô product term then makes the domestic-measure drift of $S$ equal to $r_f-q-\rho\sigma_X\sigma_S$. The domestic fair delivery price for fixed conversion $X_t$ is

$
F_q=X_t S_t\exp\!\left[(r_f-q-\rho\sigma_X\sigma_S)(T-t)\right].
$

The appropriate zero-correlation comparator uses the same fixed conversion and the foreign forward carry. Positive $\rho$ lowers the quanto delivery price relative to that comparator. Inverting the FX quote changes the correlation sign and the pricing adjustment has to be rederived with the new convention. A payoff converted at the unknown future FX spot is a different claim. Correlation instability, changed collateral and discounting, bid–ask spreads and early unwind are material in practice. This chapter’s controlled examples specify price relationships and hedges. They provide no estimate of expected strategy returns, of realized financing and transaction costs, or of the persistence of a historical dealer-pricing anomaly.
