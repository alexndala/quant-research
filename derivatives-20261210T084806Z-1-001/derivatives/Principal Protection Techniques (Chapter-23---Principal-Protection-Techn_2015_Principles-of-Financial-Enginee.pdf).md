# Principal Protection Techniques

Robert L. Kosowski and Salih N. Neftci. *Principles of Financial Engineering*, third edition, Academic Press, 2015, Chapter 23, pp. 809–826. [Source PDF](../../Finance/FinancialEngineering2/Chapter-23---Principal-Protection-Techn_2015_Principles-of-Financial-Enginee.pdf).

## Why this matters

A contractual guarantee and a portfolio rule can produce similar terminal payoffs in a frictionless model and very different shortfalls under jumps, illiquidity and spread moves. This chapter describes option-based and dynamically rebalanced protection and works through a funded-capital construction using an unfunded credit tranche. The example shows how to separate risky notional, seller upfront receipts, collateral cash and the cost of purchasing the principal floor. Which entity absorbs a loss once those amounts no longer add up is part of the economics.

## From a funded floor to a dynamic strategy

For a target principal $N$ at $T$, let $P(t,T)$ be the price of a default-free zero-coupon bond. Set the floor $F_t=NP(t,T)$. A static option-based design buys that bond and uses residual budget $V_0-F_0$ to buy a call or a basket of calls. A protective put secures the terminal minimum of an equity holding under its terms. Cost depends on maturity, implied volatility, strike and payout. Earlier exits, issuer creditworthiness and coupon cash flows require separate treatment.

Constant proportion portfolio insurance (CPPI) updates the risky asset dollar position with the cushion $C_t=V_t-F_t$. Given a fixed multiplier $\lambda>1$ and rebalance dates $t_i$, invest $X_{t_i}=\lambda(C_{t_i})_+$ in risky assets and $V_{t_i}-X_{t_i}$ in the safe account while the floor remains attainable. A negative cash allocation entails funding, so enforce a contractual leverage or borrowing cap if applicable. Choosing a cap makes the actual exposure differ from the constant proportion when the cap binds. If the portfolio falls to the floor, switch into the maturity-matched safe bond, leaving no cushion for renewed risky exposure under the unmodified rule.

For a scheduled rebalance in a one-asset funded implementation, let $g_i$ be realized simple risky return over the interval and $b_i$ the safe-account return. Before the next allocation,
$
V_{i+1}^{-}=X_i(1+g_i)+(V_i-X_i)(1+b_i)-k_{i+1},
$
where $k_{i+1}$ includes fees or other cash leakage recognized in that interval. Revalue $F_{i+1}$ separately from the actual safe holdings, calculate the new cushion, and apply the rule and trading costs to the new exposure. In the simplified case where the floor and safe account have the same growth, with no costs or caps and positive initial cushion,
$
C_{i+1}=C_i\bigl[1+b_i+\lambda(g_i-b_i)\bigr].
$
A risky return below $b_i-(1+b_i)/\lambda$ causes a gap. For a short interval with near-zero safe return, the trigger is close to a loss of $1/\lambda$. This is an interval-return condition. With jumps, waiting until the next scheduled trading time can leave too little to buy the guarantee bond. If rates change and the floor's duration differs from the reserve, a rise in the floor can compound an asset loss.

### Continuous diffusion and its limit

Under constant interest rate $r$, frictionless continuous rebalancing, and $dS_t/S_t=\mu\,dt+\sigma\,dW_t$, the floor accrues at $r$. With $X_t=\lambda C_t$,
$
dC_t=C_t[r+\lambda(\mu-r)]dt+\lambda\sigma C_t\,dW_t.
$
The exact solution from $t_0$ is
$
C_t=C_{t_0}\exp\{[r+\lambda(\mu-r)-\lambda^2\sigma^2/2](t-t_0)+\lambda\sigma(W_t-W_{t_0})\}.
$
This follows directly from self-financing plus the floor's growth (pp. 813–815). The correct diffusion term is $\lambda\sigma C_t\,dW_t$. In particular Eq. (23.17)'s printed use of $dS_t/S_t$ in addition to the displayed drift would count risky drift twice. With $C_0>0$ the continuous model gives positive cushion at every finite time. With $\mu>r$, mean terminal value rises with $\lambda$, while the typical compounded cushion has a term $-\lambda^2\sigma^2/2$ in its log drift. Mean value can rise alongside more severe downside concentration in typical paths. The high multiplier result is especially fragile once gap risk, funding limits, spread and liquidity are included.

A design test chooses a breach tolerance and estimates $\Pr(\min_{t_i\le T}(V_{t_i}-F_{t_i})<0)$ and expected shortfall of promised principal under a joint path model. Simulate clustered jumps, rates, spread changes and liquidity caps with the same ordering used in actual accrual and collateral processing. State whether the guarantee target is maturity principal or a path floor maintained at all times. The chapter suggests calibrating $\lambda$ by Monte Carlo or semiparametric gap-risk estimates. It does not present an estimation dataset, calibrated jump distribution or numerical implied gap probability. Contemporaneous spread widening and falling government yields are a relevant stress because the risky asset deteriorates while the cost of future safe principal rises. A guarantee or a tail hedge has a credit and liquidity profile of its own.

## Credit-linked CPPI example

Sections 23.5–23.5.1 model a CPPI note tied to protection sold on the iTraxx equity tranche, with the structurer exposed to first tranche losses. It uses a five-year note of par 100, a flat discount curve of 5.095%, assumed deposit LIBOR 5%, multiplier 2, daily planned adjustments and zero bid–ask costs. The tranche quoting convention is an initial fraction $q$ of tranche notional paid to the protection seller, plus 500 bp annual running premium paid quarterly. Use the historical product quoting convention for this example. An executable price model would include accrued premium, discounted remaining coupons and the full credit loss structure.

At inception, $F=100/(1.05095)^5\approx78$, $C\approx22$ and target risky exposure is about 44. At $q=20\%$, $n=44/(1-q)=55$ units of equity tranche protection sold. Upfront cash $qn=11$ and 44 units of investor proceeds cover the 55 gross notional on the stated bookkeeping. Another 56 units are in reserve. The equity position is unfunded, so tracking net exposure as 44 does not mean that the seller could lose only 44 before applying collateral. Contractual tranche liability at full exhaustion is 55.

For an immediate move to $q=15\%$, keeping the floor and all interest accruals unchanged as in the discrete illustration, the mark-to-market gain on 55 existing units is $55(0.20-0.15)=2.75$. Risk-equivalent exposure becomes $55(1-0.15)=46.75$, net value 102.75, cushion 24.75 and current ratio 1.89. Rebalancing to $2\times24.75=49.5$ increases net exposure by 2.75. The incremental notional is $2.75/(1-0.15)=3.2353$, whose upfront receipt is 0.4853. The book prints 2.353 units for the added position, from a numerator of 2, with inconsistent multiplication for its fee. Reprice directly from the target and then reconcile actual trade-date cash. The 2.75 gain on the old position is a mark. It does not appear as free cash before realization or margin receipt. For a move instead to a 25% upfront quote, the same simplification gives value 97.25, cushion 19.25, exposure 41.25 and desired 38.5, so decrease net exposure by 2.75.

If the original tranche is completely exhausted after the position is opened, the payout is 55 against 111 in total cash proceeds and reserves, leaving 56, while the maturity guarantee then costs about 78 to purchase. The 22 gap in this stylized balance sheet must be met by the guarantee provider to deliver the promised principal. The chapter's phrase about switching near the floor works only when a transition trade executes in time and sufficient assets remain. One cannot price an adjustment after a realized default using the same tranche notional and quote without recalculating outstanding principal, recovery and unpaid premiums.

## Alternative rules and a reproducible comparison

A CPDO targets promised returns by adding risky credit exposure as a shortfall to a target grows, subject to caps. CPPI adds risk when the cushion rises and cuts it when the cushion falls. A CPDO's contractual cash-out and risk decisions can behave very differently following spread widening. Dynamic proportion portfolio insurance generalizes CPPI to $X_t=\lambda_t(C_t)_+$, choosing a multiplier sensitive to such variables as volatility, market depth and curve conditions. This makes the dated multiplier rule another model input that must be frozen before a historical test. Individual CPPI in insurance allows policy-specific floors and horizons. Synthetic risky exposure can reduce the need to trade physical holdings and moves some mechanics into collateral and derivative credit exposure. Partly allocating to a guaranteed third-party fund addresses cash lock in some designs, with that fund's exact terms and liquidity entering the risk.

Compare protection designs with identical terminal principal definition, initial cost, maturities and cash flows. Specify a safe curve and observed asset distribution, precommit trading and leverage limits, and record wealth after fees at every rebalance. Report floor breaches, depths of gaps, maximum required collateral and frequency of persistent cash lock alongside average and lower-tail performance. The chapter highlights that persistent market trends and repeated reversals are different environments for a rule that buys after gains and sells after losses. It gives no backtest establishing one protection technique's dominance across both. If the risky asset is a credit tranche, use correlated default and recovery simulations plus trading after spread moves before realized credit loss. A proxy index put for a discontinuous illiquid credit loss leaves basis risk under precisely the stress where it is needed most.
