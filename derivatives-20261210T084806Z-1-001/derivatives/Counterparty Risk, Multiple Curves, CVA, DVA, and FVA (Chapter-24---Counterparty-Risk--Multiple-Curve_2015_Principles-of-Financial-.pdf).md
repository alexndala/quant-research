# Counterparty Risk, Multiple Curves, CVA, DVA, and FVA

Robert Kosowski and Salih N. Neftci, *Principles of Financial Engineering*, third edition, chapter 24, pp. 827–850, 2015. [Source PDF](<../../Finance/FinancialEngineering2/Chapter-24---Counterparty-Risk--Multiple-Curve_2015_Principles-of-Financial-.pdf>). [Publisher's record for the book](https://www.educate.elsevier.com/book/details/9780123869685). Page references use printed pagination.

## Why this matters

An interest rate swap can be close to par at inception and still have meaningful credit exposure. A counterparty default forces settlement of the current replacement value, whose sign depends on the realized path of rates and which cash flows remain. The buyer's loss combines an option on positive replacement value and the probability that the counterparty defaults while that option is in the money. The option must be evaluated across the contracts that legally net together. This makes marginal credit cost a portfolio quantity, even for individual trades with simple clean prices.

The chapter links that payoff to a reproducible CVA calculation for 30 swaps with five counterparties. It also explains why collateral discounting and floating-rate projection may require different curves, why own-default benefit uses the other side of the exposure distribution, and how market risk and credit spread risk enter the same hedge. These choices affect the meaning of both the price and its sensitivities.

## Close-out and the unilateral pricing equation

Work from bank $B$'s perspective. Let $V_u$ be the replacement mark of remaining contractual cash flows at $u$ assuming both parties perform. Define $V_u^+=\max(V_u,0)$ and $V_u^-=\max(-V_u,0)$. Let counterparty $C$ be the sole defaultable party, with default time $\tau_C$, recovery $R_C$, no collateral and clean replacement close-out. If it defaults before the contract ends, $B$ receives $R_C V_{\tau_C}^+$ and owes $V_{\tau_C}^-$. Coupons already paid remain paid. Comparing with the clean residual mark $V_\tau^+-V_\tau^-$ shows that the value lost upon default is $(1-R_C)V_\tau^+$. The prose on p. 835 labels both replacement scenarios as positive exposure. The first scenario, in which the bank owes the liquidator and loses nothing upon replacing its contract, must have negative exposure. Figure 24.1 and Eqs. (24.3)–(24.6) use the coherent sign (pp. 831–836).

For a discount factor $D(t,u)$ consistent with the pricing measure $Q$, unilateral value equals $V_t-\mathrm{CVA}_t$, where the CVA charge is nonnegative under these assumptions:

$
\mathrm{CVA}_t=E_t^Q\left[
D(t,\tau_C)(1-R_C)V_{\tau_C}^+
\mathbf1_{\{t<\tau_C\le T\}}
\right].
$

The equation uses the stochastic exposure and discount factor at default. Its derivation first conditions on information at $\tau_C$ for remaining clean cash flows and then takes the time-$t$ expectation over the stopped payoff. It assumes the same clean replacement rule inside and outside the default calculation. For collateral, at its simplest use $\max(V_{\tau_C}-C_{\tau_C^-},0)$ with $C$ positive when the bank holds eligible collateral and signed consistently when it posts. The applicable close-out may instead require value over a margin period, settled collateral after haircuts, liquidation cost, unpaid cash flows or initial margin that legally offsets exposure. Specify the legal convention before implementing a formula (pp. 831–836).

If the discounted exposure process and $\tau_C$ are independent under $Q$ and recovery is fixed, average the discounted positive replacement value at deterministic dates. Let $G_C(u)=Q_t(\tau_C>u)$ conditional on current survival and $\overline E(u)=E_t^Q[D(t,u)V_u^+]$. The adjustment is
$
\mathrm{CVA}_t=(1-R_C)\int_t^T\overline E(u)\,[-dG_C(u)].
$
On a grid $u_0=t<u_1<\cdots<u_m$, the right-endpoint rule uses $G_C(u_{j-1})-G_C(u_j)$, the probability of default in that interval. Applying cumulative default probability at every date double-counts defaults. Taking the average exposure first and multiplying by the separately averaged discount factor also generally changes the result. Within each path, discount before averaging. A par clean swap has $V_t=0$, but convexity can give strictly positive expected future exposure whenever there is a chance of a positive future mark (pp. 835–838).

For a fixed payer with common dates and accruals for illustration, $V_u=N A_u(F_u-K)$ where $A_u$ is the discounted fixed-leg annuity, $F_u$ the residual par rate, and $K$ the contractual fixed rate. At a reset-aligned $u$ the positive part is the payoff of a payer swaption on the remaining swap. This gives an option strip across default dates under independence. For dates between resets, carry the already observed floating fixing, accrued amounts and any cash due at $u$. The option then reflects this extra state. For forward-start swaps, exposure to default can arise before the swap begins if the contract already has economic value. The strip on p. 836 integrates over the example's stated start and maturity dates. Match the integration interval to the legal effectiveness and payoff for the intended contract (pp. 835–837).

## From CDS quotes to discounted exposure

To reproduce the example, fit a survival curve to each counterparty's CDS spreads. With deterministic piecewise-constant hazard $\lambda_C(u)\ge0$, use $G_C(u)=\exp[-\int_t^u\lambda_C(s)\,ds]$. For each quoted maturity solve the next hazard segment so the discounted protection leg $(1-R_C)\int D[-dG_C]$ equals the quoted running premium times risky premium annuity, including accrual on default under the applicable convention. Quotes with upfront payments also need their upfront term. Use the same assumed recovery on both legs and distinguish quoted basis points from decimal spreads. Preserve the maturity interpolation, discounting and extrapolation used to get $G_C$ on the valuation grid. Later swap dates lie beyond the final assumed CDS maturity in Table 24.1. The tail of $G_C$ can then matter. Physical forecasts and bond-implied hazards need separate interpretation, especially for names without liquid CDS or with a material CDS–bond basis (pp. 836–842).

Wrong-way risk invalidates the independence step. It can arise from a joint broad-market factor or directly from exposure linked to the counterparty's own performance. In one compatible extension, use a Cox time with stochastic intensity $\lambda_C(u)$ conditional on simulated market factors. Average $D(t,u)V_u^+\lambda_C(u)\exp[-\int_t^u\lambda_C(s)ds]$ path by path and integrate in $u$, under the chosen filtration and conditional-default construction. This preserves dependence of survival, intensity and exposure. As a controlled test, compare two joint models calibrated to the same marginal default curve and market snapshots. Difference in CVA then reflects dependence, with any remaining calibration differences reconciled. A historical exposure/default correlation alone does not identify the risk-neutral joint law (pp. 833–836).

## The 30-swap case study

The valuation date is December 14, 2007. Counterparties 1 through 5 have 6, 2, 3, 7 and 12 interest rate swaps. The earliest maturity shown is January 8, 2009, and the latest is December 4, 2014. Table 24.1 gives five assumed CDS maturities, March 20 in 2008 through 2012. CP1 spreads rise from 140 to 340 basis points, CP2 from 85 to 255, CP3 from 115 to 290, CP4 from 170 to 320 and CP5 from 140 to 310. Figure 24.3 shows cumulative default after bootstrapping. Figure 24.4 shows the as-of curve. The chapter refers to a MathWorks example and its swap portfolio workbook for trade inputs. The following procedure gives the object that must be replicated (pp. 837–842, 850).

1. Load notionals, payer/receiver signs, the maturity schedule, fixed and accrued floating coupons, current floating fixes, counterparty identifiers and legally enforceable netting sets. Reconcile every initial swap value to its near-zero clean mark. Keep unnetted trades in separate sets rather than netting across a counterparty by default.
2. Fit the as-of zero curve and simulate Hull–White one-factor short rates $dr=[\theta(u)-a r]du+\sigma\,dW^Q$. With constant $a$ and $\sigma$, use $r_u=x_u+\phi(u)$, where $x$ is an Ornstein–Uhlenbeck process and $\phi(u)=f(0,u)+\sigma^2(1-e^{-a u})^2/(2a^2)$ for $x_0=0$. Exact step variance for $x$ is $\sigma^2(1-e^{-2a\Delta})/(2a)$. Generate the scenario yield curve using the affine bond formula and track scenario discount factors across valuation dates. Use the original curve day counts and interpolation for a source-faithful reproduction.
3. Reprice each open trade along each path with the remaining cash-flow schedule. Carry already fixed floating coupons when a valuation date follows a reset. Match the timing of coupons and exposure observation dates and set the value to zero once the last cash flow is settled. Validate the one-path curves and trade trajectories against the qualitative behavior in Figs. 24.5–24.6.
4. For each scenario and date, sum marks within each legal netting set before applying the positive part. Sum the resulting positive exposures across sets belonging to the same name. If two trades in a set have marks 100 and $-80$, exposure is 20 rather than 100. Compute the discounted average exposure across scenarios separately for each counterparty.
5. Weight by marginal default probabilities and loss given default. Track time-step error, simulation error and CDS bootstrap residuals. Refine valuation dates that straddle coupon resets and test CDS extrapolation beyond 2012. A right-endpoint rule using a date after a trade matures can skip exposure to defaults just before its last payment.

Figure 24.7 shows the offsetting effects of growing rate uncertainty and the declining number and duration of outstanding coupons. The two highest discounted mean exposure curves peak near \$50,000 in the figure. Peaks before final maturity are plausible for amortizing exposure profiles, while the actual peak depends on start marks, netting, notional schedules and mean reversion. Table 24.2 reports charges of \$2,228.36, \$2,487.60, \$920.39, \$5,478.50 and \$5,859.30, respectively, summing to \$16,974.15. CP1 has the largest final quoted spread while CP5 has the largest portfolio CVA. Exposure paths explain why ranking by credit spreads alone fails (pp. 838–842).

The current companion documentation reports 1,000 paths, $a=0.2$, $\sigma=0.015$, monthly grid dates for the first year followed by quarterly dates, and 40% recovery. Its starting zero rates for 3m, 6m, 1y, 5y, 7y, 10y, 20y and 30y are 3.3%, 3.4%, 3.5%, 4.0%, 4.2%, 4.4%, 4.8% and 4.75%. It reports \$17,065.22 total across the five names, close to the book's number. The chapter does not supply the original scenario code revision or full swap sheet. Use the published MathWorks workflow as the reproducible successor and keep output versions distinct. [MathWorks case example and workbook reference](https://www.mathworks.com/help/fininst/counterparty-credit-risk-and-cva.html).

## Bilateral close-out, hedge and funding

In the bilateral clean-close-out setup use the first of $\tau_B$ and $\tau_C$. With simultaneous default excluded or treated explicitly,
$
\begin{aligned}
\mathrm{CVA} &= E_t^Q[D(t,\tau_C)(1-R_C)V_{\tau_C}^+
                  \mathbf1_{\{t<\tau_C<\tau_B,\ \tau_C\le T\}}],\\
\mathrm{DVA} &= E_t^Q[D(t,\tau_B)(1-R_B)V_{\tau_B}^-
                  \mathbf1_{\{t<\tau_B<\tau_C,\ \tau_B\le T\}}].
\end{aligned}
$
Then value to $B$ is $V_t-\mathrm{CVA}+\mathrm{DVA}$. With a shared pricing measure, matching close-out and opposite exposure signs, positive-magnitude $\mathrm{CVA}_B=\mathrm{DVA}_C$ and $\mathrm{DVA}_B=\mathrm{CVA}_C$, hence adjusted values are opposite. Equations (24.15)–(24.16) contain sign inconsistencies relative to this convention. Summing two unilateral adjustments skips the first-to-default restriction. When both sides can default, confidence in joint default dependence and the close-out rule matters in addition to marginal CDS calibration. Own credit spread widening may increase DVA in a valuation or accounting measure. That sensitivity is distinct from a cash inflow or easily monetized gain (pp. 842–845).

A CDS hedge protects a specified notional on default. CVA exposure at default is a random mark, so a fixed CDS notional leaves both rate and exposure uncertainty. Separate the credit-spread DV01 of the charge, rate and volatility sensitivities of the exposure, and the loss on an actual default. A dynamically rebalanced credit hedge can target marking sensitivities while jump-to-default risk remains. A credit index can help hedge counterparties whose single-name CDS do not trade, at the cost of leaving constituent and basis risk. A contingent CDS can link the payoff to exposure or market conditions. Its close-out and credit trigger terms are part of the hedge design. Netting couples trades in the same set, so calculate incremental CVA as the difference in netting-set charges with and without a proposed trade. This gives a consistent task for a centralized CVA desk (pp. 843–847).

The chapter writes funding-inclusive value as $V-\mathrm{CVA}+\mathrm{DVA}-\mathrm{FVA}$ for its charge convention. Funding can depend on the trading strategy, available rehypothecation, collateral funding, and the sign of the position. If borrowing and lending spreads differ, the amount funded can depend on the adjusted value itself, yielding a recursive valuation equation. The chapter does not calibrate a unique funding process. A desk implementation must specify the funding account, contractual margin terms and treatment of default compensation already included elsewhere. The sign and value of a funding benefit depend on these choices. This keeps risk pricing, actual hedge financing and internal allocation distinct (pp. 845–847).

## Discount and projection curves

The historical LIBOR–OIS spread chart spans December 2003 through July 2014, with the 3-month spread reaching above 300 basis points in the crisis. The chapter uses the divergence to motivate discounting collateralized cash flows according to collateral remuneration and projecting floating coupons from the applicable forward curve. For a collateral-consistent discount curve $P^c$ and forward projections $L^\ell_j(t)$ for the index $\ell$, the clean payer mark with one accrual schedule is
$
V_t=N\sum_j P^c(t,T_j)\delta_j[L^\ell_j(t)-K],
$
with a known fixing substituted when applicable. The par rate is the ratio of the discounted floating leg to the fixed annuity. The one-curve telescoping formula relies on a common discount and projection mechanism. Separate term curves or different collateral choices invalidate it directly. Identify collateral currency and remuneration, curve conventions and observations, any legally embedded collateral-switch option, and how projection and discounting co-move on simulated paths. The book's one-factor case illustrates pure CVA mechanics and does not test multi-curve calibration or a stochastic basis (pp. 847–850).
