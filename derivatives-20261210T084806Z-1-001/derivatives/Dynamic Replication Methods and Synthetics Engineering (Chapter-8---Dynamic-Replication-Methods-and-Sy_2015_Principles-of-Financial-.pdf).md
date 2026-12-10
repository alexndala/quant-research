# Dynamic Replication Methods and Synthetics Engineering

**Robert L. Kosowski and Salih N. Neftci · Principles of Financial Engineering, third edition · Academic Press, 2015 · Chapter 8, pp. 237–266.**

[Source PDF](../../Finance/FinancialEngineering2/Chapter-8---Dynamic-Replication-Methods-and-Sy_2015_Principles-of-Financial-.pdf)

## Why this matters

A hedge may match a derivative's local sensitivity while requiring future cash top-ups. A synthetic that spans future cash flows with self-financing rebalances fixes the initial cost under the model. The chapter makes that distinction concrete by pricing a missing two-period bond from a traded longer bond and a rolling money account. It uses the same technique to value a call, and the numerical trees show where apparent replication fails when rounding, financing or no-arbitrage constraints are neglected.

## Cash-flow matching and duration immunization

The application seeks \$100 at time 2. Trading a time-3 zero and a one-period money account is allowed, while the two-period zero and a directly usable forward loan are unavailable. A rolling one-period deposit invested from time 0 has final value $C_0(1+r_0)(1+r_1)$ under annual periods. The random $r_1$ prevents setting a known $C_0$ to produce \$100 in all states. At time 1 a top-up of $100/(1+r_1)-C_0(1+r_0)$ would close the gap, which requires additional funding. A longer zero bought and held cannot change the time of its maturity cash flow.

If trading a time-2 to time-3 loan at fixed forward rate $f$ is feasible, borrow \$100 at time 2 under that contract and buy $1+f$ units of the \$100 time-3 zero today. The asset redemption and \$100 principal plus interest cancel at time 3, delivering the \$100 borrowing proceeds at time 2. This deals in a forward-start loan with actual disbursement at time 2. A cash-settled FRA instead pays only the discounted interest difference and must be combined with actual time-2 funding and a contractually aligned accrual. A missing maturity is a spanning question. It does not require guessing a future short rate.

The approximate strategy in Section 8.4 uses current price and slope matching. With parallel yield shocks, annual compounding, flat $y$ and par 100, use $B_m=100/(1+y)^m$ and $\partial_yB_m=-m B_m/(1+y)$ for a zero with maturity $m$. For target maturity 2, set hedge dollar values $z_3=\theta_3B_3$ and $z_{0.5}=\theta_{0.5}B_{0.5}$. Solve

$
z_3+z_{0.5}=B_2,\qquad
3z_3+0.5z_{0.5}=2B_2.
$

This gives $0.6B_2$ and $0.4B_2$ in the three-year and six-month bonds. At 8%, positions are 0.6480 and about 0.3564 units. For the 5% exercise use 0.6300 and about 0.3718. Value and first derivative match at today's yields. Curvature differs. For the time-$m$ zero the second derivative is $m(m+1)B_m/(1+y)^2$, so even a perfectly parallel finite shift separates the portfolios at second order. A nonparallel move can create a first-order difference. Check going-forward funding because adjusting the hedge to match revised sensitivities can require external cash.

## State-by-state dynamic replication

Let $A_j$ be the traded money account, over the next interval growing by known factor $G_j$ at each time-$j$ node. Let $X$ be the other asset, with ex-payment child prices $X_u,X_d$ plus any child dividends or redemption counted separately. Use price cum cash flow in the one-step payoff matrix. Denote total desired next-node wealth by $V_u,V_d$, inclusive of any required payout. With $X_u\ne X_d$ and $A_jG_j>0$, solve

$
\Delta_j=\frac{V_u-V_d}{X_u-X_d},\qquad
b_j=\frac{V_d-\Delta_j X_d}{A_jG_j},\qquad
V_j=b_jA_j+\Delta_j X_j.
$

Here $b_j$ is in money-account units. Start from the expiration payoff and traverse backwards. At time $j+1$, use proceeds from the parent positions to purchase the new node's holdings and pay any prescribed cash flow. The old value equals those uses by construction. Prove self-financing by verifying this equality for both children at every node. This gives the same valuation as risk-neutral recursion with $q_j=(G_jX_j-X_d)/(X_u-X_d)$ and discount $1/G_j$ for a non-dividend-paying asset. This is an implied pricing probability; empirical move frequencies and the physical drift are separate inputs.

For the bond example in Figs. 8.7–8.8, initially $A_0=1$ and $X_0=72$, where $X$ pays 100 at time 3. The first-stage rates are 10% at inception, then 8% (up) or 15% (down). Time-1 long-bond quotes are 85 and 75. At time 2 the target pays 100 in all four branches. Its time-1 replication therefore holds only the money account. The dollar value is $100/1.08=92.5925926$ at the up node and $100/1.15=86.9565217$ at the down node. Start with 0.5636071 of the three-period bond and \$40.6236276 in the money account, costing \$81.2033377. In the up node, for example, \$44.6859903 of cash plus about \$47.9066023 from selling the bond funds \$92.5925926 at the node. At the down node the same initial positions fund \$86.9565217. Rolling the proceeds at each node delivers \$100. The source rounds intermediate states and reports 0.57 units and a price of 81.14. Its displayed root equation does not evaluate to that price. Use the rates and unrounded account values for the calculation.

Check the exogenous price tree separately. The time-1 expected long-bond values under the pricing probabilities must equal 85 times 1.08 or 75 times 1.15. The child values in Fig. 8.7 are 94.3/91.7 and 89.3/84.7, which straddle those respective products. At maturity the underlying zero has one known payoff, so the time-2 quote must exactly equal 100 divided by the node's next one-period accumulation factor. Rounded outputs such as 91.7 can be consistent within display rounding. The root implied probability is $(1.1\cdot72-75)/(85-75)=0.42$. Across before-maturity nodes the necessary bracketing condition for a nondegenerate complete one-factor model is $X_d<G_jX_j<X_u$. With equal child prices there is no additional spanning direction and consistency requires $X_d=X_u=G_jX_j$. Strictly positive state prices and equality of the discount-martingale relation for every traded security then check the particular finite-state model. There is no need for initial and intermediate observed risks to be captured by one factor in a real yield curve.

## Call replication and exercise checks

The European call of Section 8.5.6 has strike 100, underlying 100 at inception and 140/80 at the first date. From 140 it can go to 160 or 142 and from 80 to 100 or 84. The option payoffs are 60, 42, 0, 0. At the first up node, buy one share and borrow \$92.5925926 at the node. The debt repayment is 100 in both child states, giving replicating value \$47.4074074. In the first down node the claim expires worthless in both cases and hedge and value are zero. At inception the parent hedge is 0.7901235 shares plus a short money-account position of \$57.4635241. The implied risk-neutral up probability is $(110-80)/(140-80)=0.5$. The initial option value is \$21.5488215, with the slight difference from the chapter's \$21.30 reflecting inconsistent intermediate rounding and an arithmetic mismatch in Eq. 8.79. A useful unit test verifies the future hedge payoff against the target at all nodes without revaluing the option from the printed total.

For exercise 2 one reconstruction is a five-step Cox–Ross–Rubinstein tree with ACT/365 and continuously compounded rate. Each step is 40 days. Take $u=e^{\sigma\sqrt{\Delta t}}$, $d=1/u$, and $q=(e^{(r-\delta)\Delta t}-d)/(u-d)$, where $\delta$ is known continuous carry deducted from ex-dividend growth. With $S_0=K=100$, $r=0.06$, $\sigma=0.12$, and no dividends, $q=0.5730815$ and the call is \$5.47928. For the exercise 4 put in dollars on pounds, $S_0=1.4$, $K=1.5$, $r=0.02$, $\delta=0.05$, and $\sigma=0.10$. This gives $q=0.4421589$ and European and American values both approximately \$0.12890 in this particular lattice. To implement the American exercise use the larger of intrinsic and continuation at each node. A known cash dividend changes ex-dividend node prices and can prevent recombination. A proportional scheduled dividend scales prices at that date. These calculations use one explicit discretization and day-count choice. The chapter also proposes a separate exercise with drift-shifted step factors.

## Failure modes

A two-state, two-security hedge can work exactly without continuous trading inside the model. More states, multiple rate factors, default, discrete jumps or restrictions on traded instruments can make the continuation payoff vector lie outside the span of traded securities. Test spanning directly as a matrix-rank and residual problem. Local duration or delta then yields an approximation. Continuing to delta-hedge a short put after a drop can require selling the underlying as the hedger's long delta rises, while the long put holder increases stock holdings to offset a more negative option delta. Exposure is the net position across strikes and maturities, and anecdotal selling cannot identify aggregate gamma. Discrete rebalancing, fees, funding spreads, quoted depth, changing volatility and failed executions all change the cash requirement. Specify the trade clock, liquidity, expiry and dividend schedule and reconcile every cash transfer before interpreting the initial outlay as a replication price.
