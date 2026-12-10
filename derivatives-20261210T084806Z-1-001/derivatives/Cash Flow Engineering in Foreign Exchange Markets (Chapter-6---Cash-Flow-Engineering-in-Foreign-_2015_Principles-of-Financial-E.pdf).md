# Cash Flow Engineering in Foreign Exchange Markets

**Robert L. Kosowski and Salih N. Neftci · Principles of Financial Engineering, third edition · Academic Press, 2015 · Chapter 6, pp. 175–210.**

[Source PDF](../../Finance/FinancialEngineering2/Chapter-6---Cash-Flow-Engineering-in-Foreign-_2015_Principles-of-Financial-E.pdf)

## Why this matters

A treasury desk can create the same scheduled currency receipts and obligations with instruments that require different credit lines, financing and settlement mechanics. This chapter derives those choices from dated cash-flow identities and works through a foreign-currency bond issue. The method is reusable as a valuation and reconciliation algorithm. Specify each cash flow by date and currency, find feasible hedges, and check residual funding and basis exposures before comparing costs.

## Currency forwards and executable replication

Define spot $S$ in USD per EUR. A long $M$ EUR forward at strike $K$ receives $M$ euros and pays $MK$ dollars at $T$. Borrow $MK P_D(0,T)$ dollars, convert into euros at spot, and lend euros to receive $M$ euros at $T$. Here $P_D$ and $P_E$ are the dollar and euro discount factors per unit of terminal currency. Equal initial values imply the fair forward rate

$
F_{0,T}=S\frac{P_E(0,T)}{P_D(0,T)}
       =S\frac{1+r_D\tau_D}{1+r_E\tau_E}.
$

The second equality uses simple money-market rates and separate currency accrual fractions. Figure 6.2 presents the other side as borrowing euros, buying dollars and depositing the dollars. Shorting a euro bill and buying a dollar bill gives the same terminal payments under matched credit and default assumptions and known funding costs. A later long-euro forward valuation is $M[S_tP_E(t,T)-K P_D(t,T)]$ when the curves represent the same collateral convention. In a pricing system infer the relevant foreign discount curve from forwards and currency basis where applicable. Use the true spot value date, actual reset and accrual calendars, and synchronized executable rates and FX marks.

Let $G_C^\ell$ and $G_C^b$ be lend and borrow accumulation factors for currency $C$. To sell euros synthetically, borrow them, convert at spot bid and invest dollars. To buy euros synthetically, finance in dollars, convert at spot ask and invest euros. The executable replication quotes are

$
F_b^{\rm syn}=S_bG_D^\ell/G_E^b,\qquad
F_a^{\rm syn}=S_aG_D^b/G_E^\ell.
$

A direct bid above the synthetic ask makes the source of any prospective trade explicit. Corporate credit terms, collateral, cross-currency settlement, liquidity and available trade sizes determine whether both legs can be locked at the formula inputs. The 1997 news case reports a dollar borrowing premium around 40 basis points for Japanese banks, versus less than 30 the week before. Borrowing yen, exchanging the proceeds and forward-selling the dollars for future yen repayment gave access to dollar funding under different credit lines. The case supports the substitution mechanism. It gives too few simultaneous inputs to calculate the banks' realized savings.

For exercise 1 use EUR/USD 1.1500/1.1505, dollar lend/borrow 2.25%/2.27%, euro lend/borrow 2.35%/2.36%, and the stipulated ACT/365. The 14-day synthetic bid/ask is 1.1499515/1.1504647 and the 60-day pair 1.1497929/1.1503493. For positive 14-day market points 10/20 on the quoted spot, the outright bid 1.1510 is greater than the synthetic ask, a difference of about \$535.27 on one million euros before additional costs. Borrow dollars to buy and deposit euros, sell those future euros at the market bid, and compare the dollars received to the financing repayment. The source illustration accrues from March 1, 2004. An execution check uses the actual start date for each instrument.

For outright 1.0210/1.0220 and spot 1.0202/1.0205, separately subtracting the matching spot side gives 8/15 points in increments of 0.0001. With spot 0.8567/0.8572, the source's one-year −28.3/−27.3 points imply 0.85387/0.85447, and its two-year +44/+54 points imply 0.86110/0.86260. Historical feeds may omit negative signs, so use the feed's bid/offer convention and pip scale. The exact spot sensitivity of forward points at fixed rates is $G_D/G_E-1$. In Eq. 6.32 the 133 bp annual rate gap, quarter-year accrual and 0.0100 spot-price move imply a linearized forward-point move of 0.00003325, less than one four-decimal pip. The prose calls the move 0.01% but the calculation uses 0.0100 price units. Small expected moves in forward points do not imply their independence from spot.

The remaining applications use the same cash-flow algebra. Buy a foreign bill with converted domestic funds and forward-sell its redemption to synthesize a domestic bill. The withholding example's eight-unit bill interest becomes 6.4 at its assumed 20% tax. The synthetic comparison depends on actual tax treatment and equivalent risk. In a cross rate, convert through the third currency so intermediate balances cancel. If $S_{X/Y}$ is units of $Y$ per unit of $X$, the route $X$ to $Y$ to $Z$ multiplies same-side bids or asks. Reverse any displayed quote by reciprocating while switching the quote side. Historical capital-control illustrations show why cash-flow equivalence and the ability to trade the ingredients are separate questions.

## Swap types and collateral-consistent valuation

An FX swap comprises near and far exchanges with opposite directions, typically without intervening coupons. In a dollar borrowing example the party delivers euros and receives dollars at the near date, then returns dollars at the forward rate to receive back the euros. Figures 6.6–6.7 show that adding an opposite spot trade removes the near exchange, leaving an outright forward if the dates match. The period dollar accumulation for euro funding is $(F/S)(1+r_E\tau_E)$. The annualized simple rate is $[(F/S)(1+r_E\tau_E)-1]/\tau_D$, which corrects the presentation of the gross factor as a rate in Section 6.7.1.2. Swaps can reduce separate spreads and balance-sheet usage versus two unsecured loans, but cash liquidity, replacement costs, settlement and collateral remain model inputs. The historical LIBOR example should be implemented with the rate and accrual specified by the actual contract. Covered-parity gaps during the financial crisis coincided with dollar funding pressure and one-sided FX-swap demand. Those observations do not isolate a risk-free profit.

A constant-notional currency swap exchanges the principals at initiation, pays and receives periodic interest in different currencies, then returns the original principal amounts. With dollar notional $N$ and spot $S_0$ in dollars per euro, the EUR notional is $M=N/S_0$. A party initially receiving dollars pays floating interest on $N$, receives floating interest on $M$ and returns dollars at maturity. At each interval use the fixation dictated by the contract and each leg's accrual fraction. At the first three-month fixing in Fig. 6.8, USD \$1 million converts at 0.95 EUR per USD. USD 3% plus 6 bp for a quarter is \$7,650 and EUR 3.5% for the same fraction is EUR 8,312.50. Future floating coupons remain uncertain. The FX swap instead embeds the differential in the final exchange rate. In the chapter's 2013 BIS figures, daily turnover is about \$2.2 trillion for FX swaps and \$54 billion for currency swaps.

For a general swap, discount forecast cash flows in a consistent collateral currency. With dollar collateral, one implementation converts each euro flow with its own maturity's forward rate and discounts the dollar equivalent. Include initial and final principals and already fixed coupons. If the dollar leg pays a constant spread $x$ over projected coupons and the zero-spread receive-minus-pay value is $V_0$, the par spread solves $V_0=xN\sum_i\tau_iP_D(0,t_i)$. Rework the sign and annuity if the spread applies to the receive or euro leg. The chapter's historical clearing and collateral examples describe conditions at publication.

## New-issue case and checks

Tables 6.1–6.2 and Fig. 6.11 show an issue of \$100 million face with 6% annual coupon and a two-year maturity. Gross issuer proceeds at 100.75 per 100 face fall by 1.25 commission points and \$75,000 expenses to \$99.425 million. Solve $99.425=6/(1+y)+106/(1+y)^2$ in millions for an annual rate of 6.315011%. The printed coupon amounts of 60,000 in Eq. 6.41 do not reconcile with the cash-flow diagram. Its reported 6.3150% follows from \$6 million coupons.

Receive fixed USD 5.46% and pay floating on an equal notional in an aligned interest-rate swap. Net regular funding coupons then equal dollar floating plus 54 bp. The 54 bp refers to the coupon gap, and the below-par net cash receipt still affects the funding IRR. To fund in pounds, pay GBP floating and receive USD floating through a cross-currency swap. Retain the 54 bp USD spread as a separate cash flow or explicitly exchange it for GBP debt service. Verify the \$575,000 initial proceeds gap against the principal exchanged. The opening discussion mentions GBP 100 million and three years, while the executed illustrative issue table says USD 100 million and two years. A matched three-year GBP IRR cannot be inferred from the printed quotes and mismatched terms. Reproduce the two-year dollar result first. An all-in comparison requires matching amount and horizon, refinance if needed, projected curves, cross-currency spread and notional, and issue costs.

The remaining exercises extend this ledger to forward-start loans and repo. For the cross-currency repo, accrue the 4% coupon on EUR 40 million face to derive dirty price from the 97 clean price, convert marked value at 1.1150 dollars per euro, and apply the 3% haircut to net funding. Multiply funding by 3% and the repo accrual fraction for interest. The exercise does not specify every convention required for one exact invoice and repo interest amount. A reconstruction should preserve those inputs as separate fields and reconcile the cash-flow vectors for each date and currency before valuing the position.
