# Caps/Floors and Swaptions with an Application to Mortgages

Robert L. Kosowski and Salih N. Neftci. *Principles of Financial Engineering*, third edition, Academic Press, 2015, Chapter 17, pp. 591–617. The market examples use the period's LIBOR and mortgage conventions. [Source PDF](../../Finance/FinancialEngineering2/Chapter-17---Caps-Floors-and-Swaptions-with-an-_2015_Principles-of-Financial.pdf).

## Why this matters

A holder of a prepayable fixed-rate mortgage can lose duration precisely when falling rates make fixed receipts valuable. Its prepayment option is economically a short receiver-style exposure if the mortgage is funded with noncallable fixed-rate debt. The chapter makes this connection through a model balance sheet and then prices the swaption and the caplet building blocks using different numeraires. For replication, the distinction matters. A swaption is an option on the entire fixed-leg annuity-weighted rate. A cap is a sum of separate options with different payment dates and forward rates. Identical standalone caplet volatilities do not identify the covariance across rates that determines a swaption price.

## Mortgage cash-flow replication

Use a four-year, interest-only balloon mortgage originated at $t_0$ with principal $N$, coupon $c$, annual interest dates $t_1$ through $t_4$, and one possible voluntary prepayment date $t_2$. Ignore default, servicing fees, bid–ask costs and the spread between mortgage and swap rates. The origination bank sells the mortgage to an agency or warehouse, which funds the purchase with a four-year noncallable fixed-rate note at the same coupon. Keep this financing distinct from the borrower's liability on the mortgage. If the loan does not prepay, mortgage cash flow and agency note cash flow match exactly, including principal at $t_4$.

If the homeowner pre-pays at $t_2$, the agency recovers $N$, can invest it at floating rates, and still owes fixed $c$ and maturity principal on the outstanding note. If the agency converts its reinvestment to the current par swap rate $s_{t_2}$ for the residual two years, locked excess receipts become $N\delta_j(s_{t_2}-c)$ per interval. The borrower has an incentive to refinance when the mortgage market rate falls sufficiently. Under the assumed equality with swaps, the negative mark is $-NA_{t_2}(c-s_{t_2})_+$, exactly the negative of a European receiver swaption on the remaining cash flows. Economically the agency is then forced to pay the old fixed rate and can only receive the now-lower one. Figures 17.1–17.3 present the lender, borrower and agency flows. The one-date assumption establishes the simple option mapping. A realistic mortgage amortizes, often has many probable exercise dates, and even economically sensible prepayment can depend on costs and household characteristics.

A fixed receiver swap or callable funding can reduce the negative duration/convexity exposure under suitable terms. A receiver swaption pays in states where refinancing at lower rates is valuable. A callable funding note gives the issuer an option to retire liabilities as asset cash flows disappear. Choose strike, expiry, underlying tenor and notional against exposure by cohort, then revalue both asset and liabilities after a rate shock. In a broader portfolio, higher rates can lengthen duration as the prepayment incentive declines. Both contraction and extension interact with swap-curve basis, credit and uncertainty about how many borrowers exercise.

## Par swap and swap annuity measure

For exercise/start date $U$ and fixed settlement dates $T_j>U$, write $P(t,T_j)$ for discount factors and $\delta_j$ for fixed-leg accruals. Let $A_t=\sum_j\delta_jP(t,T_j)$ be the value at $t$ of a unit fixed annuity. Let $L_t$ be the value of the floating receipts on unit notional. In the chapter's one-curve, par-at-reset example, $L_t=P(t,U)-P(t,T_n)$. Set $S_t=L_t/A_t$. In a system with an independent forward curve, value the projected floating flows using the specified discount curve before dividing by $A_t$. Align coupon schedule, business-day adjustment, accrual and settlement lag across instruments.

A physically settled payer swaption grants the right to pay $K$ and receive floating. Its exercise value is
$
N A_U(S_U-K)_+.
$
The receiver value is $N A_U(K-S_U)_+$. The difference matches the value of the forward payer swap struck at $K$. At $K=S_t$ the time-$t$ forward swap value is zero and payer and receiver premiums match on the same convention. Do not compare cash-settled contracts under a different annuity convention as if their exercise values were identical.

In the chapter's finite state model, let $q_i$ price a unit payoff at exercise in state $i$. The annuity value is $A_t=\sum_iq_iA_U^{(i)}$. Define new probabilities $p_i^A=q_iA_U^{(i)}/A_t$, which sum to one. Then the forward swap rate is the price at $t$ of the tradable floating portfolio expressed in annuity units. Under the annuity measure its normalized value is a martingale. The change of measure cancels the random annuity inside the payoff:
$
\mathrm{Payer}_t=N A_t\mathbb E^A_t[(S_U-K)_+].
$
Moving the annuity outside the expectation is justified by the change of numeraire. It is not an assumption that annuity and exercise rate are independent.

For lognormal dynamics $dS_s=\sigma S_s\,dW_s^A$ with constant $\sigma$, define $v=\sigma\sqrt{U-t}$, $d_1=\log(S_t/K)/v+v/2$, and $d_2=d_1-v$. Black prices are
$
\begin{aligned}
\mathrm{Payer}_t&=NA_t[S_t\Phi(d_1)-K\Phi(d_2)],\\
\mathrm{Receiver}_t&=NA_t[K\Phi(-d_2)-S_t\Phi(-d_1)].
\end{aligned}
$
Here $N$ is notional and $\Phi$ is the standard normal CDF. The chapter moves between payer and receiver positions and prints a receiver-oriented positive part in Eq. (17.36) before using a payer Black expression. Match signs from the actual fixed leg and apply the corresponding formula. The rate model is a quoting model. At zero volatility use discounted intrinsic value; negative-rate applications require a specified normal or shifted-lognormal convention. Valuing a Bermudan exercise schedule requires a rate model and exercise policy across dates with continuation values, neither of which the simple European equation defines.

## Caplets, floorlets and the forward swap

A caplet for fixing $t_j$ and payment $T_j$ pays $N\delta_j(L_{t_j}-K)_+$ at $T_j$. The matching floorlet pays $N\delta_j(K-L_{t_j})_+$. Under the $T_j$ forward measure, let $F_{j,t}$ be the date-$t$ forward rate for this period. Fit or take a lognormal volatility to fixing $t_j$, and define $d_{1j}$ and $d_{2j}$ by the same formulas with $F_{j,t}$ and $\sigma_j\sqrt{t_j-t}$. Then
$
\begin{aligned}
\mathrm{Caplet}_{j,t}
 &=N\delta_jP(t,T_j)[F_{j,t}\Phi(d_{1j})-K\Phi(d_{2j})],\\
\mathrm{Floorlet}_{j,t}
 &=N\delta_jP(t,T_j)[K\Phi(-d_{2j})-F_{j,t}\Phi(-d_{1j})].
\end{aligned}
$
The maturity used for the discount factor is the settlement date, whereas model variance ends at the fixing date. Summing long caplets gives the cap and summing floorlets gives the floor. For identical terms, cap minus floor is the pay-fixed swap with period payoff $N\delta_j(L_{t_j}-K)$. A printed negative sign in the setup of Eq. (17.43) should be read against that exposure and the chapter's subsequent payoff decomposition.

A quoted cap volatility is typically the single constant input that matches the price of the entire cap under the specified pricing convention. It combines caplets of different fixing dates, forward rates and moneyness. Its value is not literally their arithmetic average. Given a smooth surface, a local small-change approximation expresses the price response as the sum of caplet vegas times their local volatility changes. An approximate equal-price change in the cap volatility is that sum divided by cap vega. A shift in the forward curve can change the volatility assigned to each constituent by a smile model even for a constant cap strike. Rebuild forward rates and discount factors before repricing rather than assigning all caplets one moneyness.

## Implementing the mortgage comparison

Construct net coupon and principal grids for mortgage cohorts and funding. If the mortgage amortizes, use actual remaining principal per month and an amortizing, balance-dependent hedge. Model survival and prepayment probabilities under a dated scenario with refinancing incentive, loan age and funding, and let the expected balance feed the option exposure. A risk-neutral prepayment rule, a statistical household hazard and an optimal exercise boundary are different assumptions. The exercise material on Danish mortgages emphasizes this distinction and discusses market basis and balance-protected swap structures. Observed cross-market spreads cannot be labeled arbitrage without pricing non-delivery, imperfect model matching and financing.

Validate with unit tests for payer–receiver parity, cap–floor parity, fixing versus settlement discount dates and no-prepayment cash-flow cancellation. Then shock parallel rates, curve slopes, implied volatilities, mortgage spreads and borrower sensitivities independently and jointly. Separate hedge carry, modeled convexity and the P&L due to surprises in actual prepaid balance. The chapter provides stylized cash flows, historic market readings and worked constructions. It does not estimate a household prepayment model, a trading cost or backtest, or an observed rate or volatility surface needed for exact mortgage hedge P&L replication.
