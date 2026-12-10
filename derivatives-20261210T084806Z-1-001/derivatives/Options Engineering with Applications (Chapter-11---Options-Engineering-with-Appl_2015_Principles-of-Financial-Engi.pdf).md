# Options Engineering with Applications

Robert L. Kosowski and Salih N. Neftci, *Principles of Financial Engineering*, third edition, chapter 11, 2015, pp. 351–392. Page references use the printed numbering. [Local PDF](<../../Finance/FinancialEngineering2/Chapter-11---Options-Engineering-with-Appl_2015_Principles-of-Financial-Engi.pdf>)

## Why this matters

A desk can translate a proposed payoff into hedge instruments by tracking the slopes between strikes. This makes it possible to price synthetic exposure, test simultaneous execution costs and make the loss limits on a position explicit. The method also exposes ambiguities in product descriptions. A note that pays if spot finishes inside a range can be replicated with two ordinary digitals. A note that requires spot to stay inside that range throughout its life needs a model or securities that account for first passage. Their final spot can be identical and their cash flows can differ.

The chapter supplies examples of parity trades, FX quote interpretation and barrier options. Its numerical illustrations and diagrams have several internal discrepancies worth checking before implementation. The most important are the strike-derivative sign for digitals, the treatment of outcomes at a discrete strike and the distinction between a terminal range and a double no-touch. The historical trade-press excerpts illustrate contract mechanics. They supply neither transaction records nor an estimate of achievable profits.

## Payoff identities and an executable conversion

Let $x=S_T$, use European options with the same expiry, and write $z^+=\max(z,0)$. A continuous piecewise-linear payoff can be written $a+bx+\sum_i w_i(x-K_i)^+$, where $b$ is the slope to the left of the lowest strike and $w_i$ is the change of slope at $K_i$. The intercept can be delivered with cash. Stock or forward provides the linear leg, with a corresponding funding adjustment. The weights follow directly from the slope on each interval. Always generate a terminal payoff column before adding premiums carried to expiry. Figures 11.1–11.5 motivate this construction. They display exposure versus terminal spot or the relevant price at the option’s settlement.

The call less the put at a common $K$ pays $S_T-K$ in every state. With discount factor $D$ and maturity-$T$ forward $F$ this gives

$
C_K-P_K=D(F-K).
$

This identity holds for matched European cash flows, with settlement and credit conditions aligned. If $K\ne F$, add a payment $K-F$ at $T$ to synthesize the current par forward. If the asset pays income, use the appropriate prepaid forward. Under deterministic rates and continuous yield $q$ this gives $C_K-P_K=S_t e^{-q(T-t)}-KD$. A futures package must also be checked for daily margin and potential futures–forward differences with stochastic rates.

The conversion on pp. 357–361 is long stock, long put and short call, with the same strike and expiry. The gross terminal cash flow is exactly $K$ if a cash-settled or seamlessly delivered trade is held to expiry. Compute actual purchase cost as stock ask plus put ask less call bid and add commissions. Compare to discounted $K$ using the executable funding rate and account for dividends or other cash-flow differences. The reverse conversion buys the call, sells the put and shorts stock, subject to stock borrow cost and availability. Its threshold comes from executable quotes on those sides. A negative price difference is unnecessary for a reversal. The relevant test is sufficiently cheap synthetic stock versus the proceeds from selling the actual stock.

The chapter’s 90-day example starts at spot and strike 100. The call exceeds the put by \$2.10, annual funding is 5% on 90/360 and fees total \$0.70 per share, including \$0.25 overhead. Its approximation gives \$1.25 financing and \$0.15 surplus. This uses the table’s \$0.25, while the earlier passage describes the margin ambiguously as 0.25 cent. Discounting the guaranteed 100 cash flow by $1.0125$ gives 98.7654. Using the costs and differential as time-zero amounts gives a \$0.1654 surplus before other frictions. Both values are small relative to a legging error or a gap in the delivered stock. Near $K$, a conversion can finish with stock exposure when exercise and assignment decisions disagree. In the chapter’s example, cancelling both options leaves a long share and exercise of the put plus assignment of the call leaves a short share. An implementation needs option exercise rules, relevant cutoffs and assignment information to measure post-expiry position risk. A terminal cash-settled identity does not settle the operational question for physically delivered options.

## Directional packages, overwriting and bounded tails

A bullish risk reversal buys the higher-strike call $K_c$ and sells the lower-strike put $K_p$. Its payoff is $(S_T-K_c)^+-(K_p-S_T)^+$, giving a gap with zero terminal option payoff between the strikes. Prior to expiry the package normally has positive delta from both legs. For an importer buying foreign currency, report spot in home currency per foreign unit. After subtracting the options from the cost of getting one foreign unit, effective terminal purchase cost is

$
S_T-(S_T-K_c)^++(K_p-S_T)^+=\min(\max(S_T,K_p),K_c).
$

Add the financed net premium and multiply by the hedged notional. A zero-premium structure uses strikes with equal executable option premia. It can have a material obligation in the favorable spot scenario and does not necessarily have the same strikes as a standard quoted 25-delta package. The chapter illustrates a French travel company purchasing USD calls and writing USD puts to hedge 30% of an estimated USD200–300 million exposure. Its options were American style and cash-flow timing may differ across invoices, so the simple European terminal formula is an illustration for one matching date. The Danish referendum exercise gives a reported six-month EUR call at DKK7.52 and EUR put at DKK7.44, with spot at 7.45. An off-center pair can still have equal premia. Quote curvature and forward carry both matter, and the strike spacing alone does not identify the two implied volatilities. See pp. 361–364 and 389–390.

A stock plus written call gives $\min(S_T,K)$ excluding retained premium and dividends. Expected incremental terminal dollars relative to holding the stock under a physical measure $P$ are $C_K/D-E^P[(S_T-K)^+]$ in a deterministic-rate setup. This calculation makes the investor’s expectation and the sale of upside explicit. If the investor would have sold at first touch of $K$, that separate liquidation rule has path-dependent outcomes and the covered call is not its exact replication. The chapter’s 2002 trade example associates overwriting with an equity rebalance and stagnant market expectations. No return sample is supplied. See pp. 365–367.

A long strangle buys a put at $K_p$ and call at $K_c>K_p$. For a short strangle with premium credit $\Pi$ at expiry, the no-cost-to-close expiry breakevens are $K_p-\Pi$ and $K_c+\Pi$. The ABC example quotes spot 1874.6, six weeks, implied annual volatility 22% and both strikes 4% away. The corresponding period standard-deviation scale is about 140.09, or 7.47% of spot. The text quotes a 2.5% credit, then uses \$37.5 and breakevens 1762 and 1987. The latter reproduce with a 2% credit and 4% strikes, ignoring funding. Taking 2.5% literally gives credit 46.865 and breakevens 1752.751 and 1996.449. The option premium is the source of the difference. A six-week price distribution and two terminal breakevens do not identify whether a realized hedged variance trade makes money. See pp. 367–370.

A straddle uses a single strike $K$ and pays $|S_T-K|$. With continuous dividend yield $q$, a long Black–Scholes straddle delta is $e^{-q\tau}(2\Phi(d_1)-1)$. Spot ATM and forward ATM are generally different from the zero-delta strike, which has $d_1=0$ in this convention. Track all three separately. A funded static long straddle can expire losing money even if realized variation was large within its breakeven interval. A delta-hedged long straddle can harvest the intervening moves. Locally, with constant hedge-model implied volatility and matching carry, its hedged P&L after financing is approximately $\tfrac12\Gamma[(\Delta S)^2-\sigma_{\rm hedge}^2 S^2\Delta t]$ before costs. Changes in the implied surface, jumps or gaps can contribute separately. The chapter’s example near Figures 11.13–11.14 uses the contrast between expiration displacement and variation, with no hedge-frequency or cost study.

Section 11.3.3 calls long straddle plus short strangle a long butterfly. With symmetric wing width $h$ it pays
$
|S_T-K|-(K-h-S_T)^+-(S_T-K-h)^+=\min(|S_T-K|,h).
$
A textbook long call butterfly with weights $(1,-2,1)$ at $(K-h,K,K+h)$ pays $(h-|S_T-K|)^+$. The two payoffs add to $h$. Describe the legs or payoff because “long butterfly” can refer to different signs in these examples. Unequal widths leave different terminal caps on each side. If pinning, tail exposure or initial vega matters, measure it from actual strikes and leg prices. Zero initial vega requires a separate weighted calculation. The exercise on p. 389 compares long 105/short 95 calls versus the same-strike put spread. Their terminal values differ by exactly 10 and their initial costs differ by $10D$, consistent with equal financed profit profiles.

## Digitals, barrier parity and path simulation

For a unit cash digital, buy $1/h$ calls at $K$ and sell $1/h$ calls at $K+h$. The combined payoff equals zero below $K$, rises linearly to one and then stays there. On a discrete aligned grid with spacing $h$, this delivers $1_{\{S_T>K\}}$ exactly. The chapter defines a weak inequality at $K$ and its spread pays zero there. To deliver $1_{\{S_T\geq K\}}$ on that grid, use the long lower-strike $K-h$ call against the short $K$ call. Separate the price tick from the actual traded strike spacing before relying on exactness. In a smooth distribution the distinction at equality has zero value. The price limit per unit is

$
D\,Q^T_t(S_T>K)=-\frac{dC(K)}{dK}.
$

Equations (11.29)–(11.30) and (11.53) omit the minus sign when identifying the strike derivative. Under Black–Scholes, $d_2=[\log(F/K)-\sigma^2\tau/2]/(\sigma\sqrt{\tau})$ and the unit digital price is $D\Phi(d_2)$. At fixed forward and maturity $\partial_\sigma d_2=-\log(F/K)/(\sigma^2\sqrt{\tau})-\sqrt{\tau}/2$. Hence zero vega is at $\log(F/K)=-\sigma^2\tau/2$, not at exact forward ATM. Terminal payoff is a step but the model price for positive time to expiry is smooth in spot. Under a strike-dependent smile the positive cash digital becomes

$
-\partial_K C_{\rm Black}(K,\sigma(K))-\mathrm{Vega}_{\rm Black}(K,\sigma(K))\,\sigma'(K).
$

Use a monotonically decreasing, convex call price curve and test $0\le -dC/dK\le D$. With widely spaced strikes, bid–ask ambiguity in the spread widens when normalized by $h$. A narrow separator improves the strike approximation when prices are clean but can make microstructure noise dominate. See pp. 373–378 and 387.

A long $L$ digital and short $U$ digital pay $1_{\{L<S_T\le U\}}$ given strict digitals. This construction depends on a single endpoint. The next equation in the text imposes a path survival condition. For monitoring times $\mathcal M$ the double no-touch payoff is $R\prod_{u\in\mathcal M}1_{\{L<S_u<U\}}$. This differs even when both products use terminal cash payment. A range accrual pays $R\sum_{u\in\mathcal M}1_{\{L<S_u<U\}}/|\mathcal M|$, under a unit fixed total reward convention. It can be priced from the sum of observation-date marginal digital probabilities with appropriate payment discounts. A double no-touch requires their joint survival probability. The closing exercises illustrate delayed barriers, USD/JPY no-touch levels of 102 and 126, and an institutional interest in daily accrual. The no-touch trade description provides an indicative premium of 15–20% for a \$1 million payout, insufficient to recover any particular day’s marked P&L. See pp. 377–378 and 390–391.

For the chapter’s down barrier $H<K$ and no rebate, let $A=\{\min_{u\in[t,T]}S_u\le H\}$. The knock-in and knock-out payoffs are the vanilla call payoff times $1_A$ and $1-1_A$. With identical terms they add pathwise to the vanilla. In constant-rate lognormal dynamics without dividends, for $S>H$ define $\eta=(r-\sigma^2/2)/\sigma^2$ and use reflection:

$
C_{\rm DI}(S;K,H)=(H/S)^{2\eta}\,
C_{\rm vanilla}(H^2/S;K),\qquad
C_{\rm DO}(S;K,H)=C_{\rm vanilla}(S;K)-C_{\rm DI}(S;K,H).
$

This is the compact form of equations (11.41)–(11.45), for continuous monitoring and the indicated relation between strike and barrier. At the barrier, the down-and-in equals vanilla and down-and-out is zero. Once the barrier has triggered, the contract state remembers the trigger even if spot later rises. Finite-difference revaluation should preserve that state. A simulator with discrete contractual observation checks only those dates. For continuously monitored lognormal dynamics, a bridge between endpoints above $H$ estimates the conditional hit probability as $\exp[-2\log(S_i/H)\log(S_{i+1}/H)/(\sigma^2\Delta t)]$. This avoids overestimating survival simply because paths cross and recover inside a grid interval. Lognormal bridge probabilities cannot be transplanted without adjustment to jump or stochastic-volatility dynamics. Rebates, discontinuous settlement or mismatched monitoring clocks modify parity. Figures 11.20–11.22 show threshold effects and the difference between in and out prices. See pp. 378–384.

## FX volatility quotes and checks

The examples on pp. 384–387 report 25-delta risk reversal quotes such as flat/0.3 and 0.3/0.6 in favor of USD calls. These are volatility-point differences for the matched signed delta labels. The bid and ask apply to opposite sides of the package. A useful system records the currency of the call, the FX quote direction, the spot or forward delta method, the premium adjustment convention and the expiry, then recovers strikes with the appropriate option-specific volatility. The volatility spread alone does not identify two prices. For example, if a quote set includes a separately defined arithmetic wing-average excess $b$ over ATM and spread $RR=\sigma_c-\sigma_p$, the wings are $\sigma_c=\sigma_{\rm ATM}+b+RR/2$ and $\sigma_p=\sigma_{\rm ATM}+b-RR/2$. A market strangle quote defined by the package price requires a calibration to that price instead of this arithmetic formula. Equal implied vols across wings also do not guarantee equal executable premia. Compute the prices with the actual delta, numeraire and deal sizes.

For replication, first build an expiry grid with both sides of every strike and any identical boundary values. Check parity and funded profits, then use a forward-based Black–Scholes pricer to reproduce the chapter’s spreadsheet and MATLAB exercises at spot 100, expiry one year, rate 8%, volatility 30% and their stated strike spacings. Retain both option PV and intrinsic payoff. For exotics compare the terminal digital spread limit, boundary handling and knock-in plus knock-out parity before adding smile or counterparty effects. Current benchmark, collateral and settlement terms must come from the actual contracts. Historical LIBOR benchmarks, FX dealer quote interpretation and floor trading practices here describe the chapter’s examples. Executable packages additionally require joint prices, liquidity and assignment rules, which the text leaves unspecified.
