# Arbitraging Arbitrageurs

Mukarram Attari, Antonio S. Mello, and Martin E. Ruckes. *The Journal of Finance* 60(5), October 2005, pp. 2471–2511. Source: [original PDF](<../../Finance/Arbitrage_AttariMelloRuckes_2005.pdf>). PDF page 1 is the archive cover; printed page 2471 is PDF page 2. The model is in Sections I–II; funding is Section III; extensions are Section IV; the appendix supplies the equilibrium formulas and proofs.

## Why this matters

Knowledge of another investor's position and financing can be a trading signal even without superior information about fundamental value. The crucial object is the investor's response to its capital constraint. A relatively small constrained long must sell; a sufficiently large constrained long may instead buy to support the marks on its remaining inventory. A trader anticipating the first behavior buys into liquidation. A trader anticipating the second can sell into price support, making survival more expensive and sometimes precipitating collapse.

This distinction makes the paper more specific than the proposition that distressed investors attract predatory trading. Its main contribution is a model in which the same strategic trader can either stabilize or destabilize the market, depending jointly on inventory, depth, capital requirements, and indebtedness. It also explains why a counterparty might lend to a weak investor in order to preserve profitable trading opportunities against that investor. These are equilibrium possibilities, not empirical allegations about any particular lender.

For implementation, this is a small theoretical market simulator rather than an estimated trading strategy. The source provides no historical dataset, out-of-sample test, transaction-cost calibration, or statistical confidence interval. Its numerical figures illustrate comparative statics of the analytical equilibrium. Their units are the model's asset units and monetary units; they are not basis-point forecasts for actual markets.

## Market, timing, and information

There are two trading dates, $t=1,2$, following initial holdings at $t=0$. The asset has constant intrinsic value $I$. Three groups interact: liquidity/value traders, one constrained arbitrageur, and one strategic trader. Aggregate liquidity-trader order flow is

$
D_t^L=\varepsilon_t-\beta(P_t-I),\qquad \varepsilon_t\overset{\mathrm{iid}}\sim U[-R,R],\quad \beta>0.
$

The first term is transitory noise demand. The second draws value buyers into the market when price is below intrinsic value and value sellers when it is above. Larger $\beta$ means greater depth: a unit net order has smaller price impact. In the absence of the two large traders, $P_t=I+\varepsilon_t/\beta$. Noise price pressure disappears after one period; it is not a permanent information shock.

The arbitrageur starts with a long position $\theta_0>0$ and debt $B_0>0$. It observes $\varepsilon_t$, knows the other trading rules, is risk neutral, and has unlimited liability. Unlimited liability matters: the mechanism does not require equity holders to gamble with creditors' money. To isolate liquidation timing, the baseline imposes $\theta_2=0$. The choice at date 1 is the remaining inventory $\theta_1$, hence the arbitrageur's order is $\theta_1-\theta_0$. A negative order is a sale.

The strategic trader knows the arbitrageur's initial inventory and debt, the market's demand schedule, and the distribution of liquidity shocks, but does not observe the realized shock. Its date-1 order is $x$; it reverses that position at date 2 with order $-x$. Positive $x$ therefore means buy now and sell later. The trader cannot condition its initial order on whether the arbitrageur actually collapses. The paper deliberately gives it less information and a simpler strategy set than the arbitrageur.

Debt evolves by self-financing trades at zero interest:

$
B_t=B_{t-1}+(\theta_t-\theta_{t-1})P_t.
$

There are no intermediate external equity injections or withdrawals. Market clearing gives equation (4):

$
P_t=I+\frac{\theta_t-\theta_{t-1}+x_t+\varepsilon_t}{\beta}.
$

Thus $P_1=I+(\theta_1-\theta_0+x+\varepsilon_1)/\beta$ and $P_2=I+(-\theta_1-x+\varepsilon_2)/\beta$. Both traders account for their own price impact. Replacing either price with intrinsic value would eliminate an essential part of the model.

## Capital constraint and the inventory-size threshold

At each date the arbitrageur must satisfy

$
\theta_tP_t-B_t\geq |\theta_t|M,\qquad M>0.
$

Here $M$ is required own capital per asset unit. It can be interpreted as a fraction of intrinsic value or a fixed reference price. It is not a margin percentage multiplied by the current execution price. The latter specification is a different, nonlinear problem. The paper's baseline holds $M$ constant when prices temporarily move.

Substitute the self-financing debt equation and the market-clearing date-1 price. For a continuing long position,

$
\theta_0\left[I+\frac{\theta_1-\theta_0+x+\varepsilon_1}{\beta}\right]-B_0\geq M\theta_1.
$

Define $E_0=\theta_0I-B_0$ as equity evaluated at intrinsic value, solely as convenient notation. The same constraint becomes

$
(\theta_0-\beta M)\theta_1\geq\theta_0(\theta_0-x-\varepsilon_1)-\beta E_0.
$

The sign of $\theta_0-\beta M$ determines whether financing requires inventory to be below or above a bound. This is the paper's central comparative-static threshold. “Large” is not an absolute fund-size category; it is large inventory relative to depth and capital required per unit.

For $\theta_0<\beta M$, the constraint gives the upper bound

$
\theta_1\leq c_s(x,\varepsilon_1)=\frac{\beta E_0-\theta_0(\theta_0-x-\varepsilon_1)}{\beta M-\theta_0}.
$

Reducing inventory releases sufficient required capital to offset the adverse marking effect of a sale. A negative upper bound means no positive position can satisfy the constraint; the arbitrageur exits by full liquidation. This exit is an allowed outcome when continuing trading is infeasible, not a claim that liquidation necessarily leaves a solvent entity satisfying its former operating margin rule.

For $\theta_0>\beta M$, the constraint instead gives a lower bound

$
\theta_1\geq c_\ell(x,\varepsilon_1)=\frac{\theta_0(\theta_0-x-\varepsilon_1)-\beta E_0}{\theta_0-\beta M}.
$

A sale depresses the mark on so much remaining inventory that it destroys more apparent equity than it releases in required capital. Continuing may require less selling than desired or an outright purchase. Buying to support marks is costly because the larger residual inventory must be sold at date 2. The source's regular formulas divide by $\theta_0-\beta M$; the equality case should be handled directly using the original inequality rather than those ratios.

## Arbitrageur's optimization and exact response

Conditional on the observed $\varepsilon_1$, expected terminal wealth is equation (10):

$
W(\theta_1;x,\varepsilon_1)=E_0-\frac{(\theta_1-\theta_0)(\theta_1-\theta_0+x+\varepsilon_1)+\theta_1(\theta_1+x)}{\beta}.
$

The expectation integrates out the zero-mean date-2 liquidity shock. The continuing-inventory objective is strictly concave. Its unconstrained maximizer is

$
\theta_1^U=\frac12\left(\theta_0-x-\frac12\varepsilon_1\right).
$

The coefficient on $\varepsilon_1$ is $-1/4$, not $-1/2$. Equation (12), visually inspected in the source, is particularly easy to misread in extracted text. The paper assumes $\theta_0>R/2$ to avoid date-1 short positions in its relevant unconstrained equilibrium. Positive noise demand lets the arbitrageur sell more immediately; negative demand makes delaying liquidation more attractive.

For the small-inventory case, the solution is the unconstrained inventory if it satisfies the upper bound, the upper bound if it binds and is positive, and zero if continuation is infeasible. In the parameter region studied this can be represented by

$
\theta_1^*(x,\varepsilon)=\max\{0,\min[\theta_1^U,c_s(x,\varepsilon)]\}.
$

For reconstructing the appendix, the shock cutoff between unconstrained and constrained trading is

$
\bar h(x)=\frac{2[(\beta M+\theta_0)(\theta_0-x)-2\beta E_0]}{\beta M+3\theta_0}.
$

For small inventory the full-liquidation cutoff is

$
\underline h_s(x)=\frac{\theta_0(\theta_0-x)-\beta E_0}{\theta_0}.
$

Equation (13) selects unconstrained inventory for $\varepsilon\geq\bar h$, constrained inventory between the two cutoffs, and zero below $\underline h_s$. Clip shock intervals to $[-R,R]$ when integrating probabilities or expectations.

For large inventory, the constrained continuation candidate is $c_\ell$. It is relevant when the unconstrained solution is below that lower bound. It must also dominate immediate liquidation. Comparing $W(c_\ell;x,\varepsilon)$ against $W(0;x,\varepsilon)$ yields equation (15):

$
\theta_0-x-\frac12\varepsilon\geq c_\ell(x,\varepsilon).
$

The resulting liquidation cutoff is

$
\underline h_\ell(x)=\frac{2[\beta M(\theta_0-x)-\beta E_0]}{\beta M+\theta_0}.
$

Equation (16) uses $\theta_1^U$ above $\bar h$, $c_\ell$ between $\underline h_\ell$ and $\bar h$, and zero below $\underline h_\ell$. At the latter boundary there can be a discontinuous jump from a large continuing position to zero. Treating the large investor as merely the small investor with a bigger upper-bound number would miss precisely this behavior.

## Strategic equilibrium and a reproducible solution procedure

The strategic trader earns $x(P_2-P_1)$. Its expected profit is equation (8):

$
\Pi(x)=\frac{x}{\beta}\left(\theta_0-2E[\theta_1]-2x\right).
$

The paper solves the simultaneous best-response equilibrium with equation (9):

$
F(x)=\theta_0-2E[\theta_1^*(x,\varepsilon)]-4x=0.
$

This is a fixed-point condition. In the strategic trader's own best response, the other trader's order policy is held fixed; consistency subsequently substitutes the arbitrageur's response to the equilibrium $x$. Do not instead differentiate a composed leader objective $x[\theta_0-2E\theta_1^*(x)-2x]/\beta$, including a total derivative of expected inventory. That would introduce commitment power absent from the reported solution and generally change the answer.

A numerical reconstruction can avoid transcription of the appendix's lengthy square-root formulas. Set $(\theta_0,B_0,I,\beta,M,R)$; for each proposed $x$, compute the two shock cutoffs, intersect each regime with $[-R,R]$, and integrate its inventory rule under the uniform density $1/(2R)$. Each continuing rule is affine in the shock, so interval integration is exact. Integrate zero in the liquidation interval. Solve $F(x)=0$ with a bracketed root method and verify that its cutoffs satisfy the regime used. Around branch transitions, use the full piecewise response instead of extrapolating a single appendix formula beyond its domain.

After solving, compute expected wealth by integrating $W$, liquidation probability from the zero-inventory shock interval, and prices from market clearing. Expected strategic profit at an equilibrium root simplifies to $2x^{*2}/\beta$. This supplies a useful independent arithmetic check. Repeat across a debt grid; compare to the constrained market with $x=0$ and, separately, to the financially unconstrained benchmark. The paper supplies analytical regime boundaries, but does not prescribe numerical tolerances, root libraries, or grid resolution. Those are implementation choices and should be reported in a numerical replication.

Two endpoint checks are exact. If the arbitrageur is always unconstrained, $E\theta_1=(\theta_0-x)/2$, implying $x^*=0$. The trader cannot profit simply from knowing a financially healthy investor has inventory to liquidate: that investor can adjust timing. If the arbitrageur always liquidates immediately, $E\theta_1=0$ and $x^*=\theta_0/4$. Then $P_1=I-3\theta_0/(4\beta)+\varepsilon_1/\beta$, and expected strategic profit is $\theta_0^2/(8\beta)$. The trader buys depressed inventory and incurs price impact again when unwinding.

## Results for small and large positions

Proposition 1 divides increasing debt into five regions for small positions. Region I is always unconstrained and strategic trading is zero. Region II mixes unconstrained and constrained continuation. Region III either has the constraint binding in every shock state or, with wider shock support, mixes all three outcomes. Region IV mixes constrained continuation and full liquidation. Region V always liquidates. Whenever the constraint has positive probability of binding, strategic trading is positive: the trader buys, and the purchase increases monotonically with debt until reaching $\theta_0/4$.

Figures 1–2 use $\theta_0=5$, $R=0.5$, $\beta=5$, $M=2$, and $I=10$. The debt cutoffs are 41.875, 43.75, 45.5, and 46.75. Above the last cutoff, $x^*=1.25$ units and expected strategic profit is $0.625$ monetary units. These numbers are model calculations using the reported inputs, not estimates from a fund sample. The figures separate date-1 gains relative to intrinsic value from the cost of closing the position at date 2; ignoring the closing cost overstates profitability.

Corollary 2 shows that the strategic buyer reduces both the amount the small arbitrageur must sell to meet a binding constraint and its probability of full liquidation. It provides liquidity for profit. A constrained arbitrageur therefore benefits from the strategic trader's presence in this case, even though the trader's motive is exploiting predictable order flow.

Proposition 2 gives corresponding regions for large positions, but the strategic order changes sign. In the early binding region, the arbitrageur supports price and the strategic trader sells. Increasing debt initially increases the magnitude of strategic selling. Once full liquidation becomes possible, the optimal strategic order rises with debt: it can be negative, zero, or positive in the mixed regimes, eventually reaching $\theta_0/4$ when immediate liquidation is certain. At an intermediate debt level $B_0(0)$, the trader abstains because the mixture of continuing price support and collapse offers no profitable direction.

Figures 3–5 use $\theta_0=25$, $R=5$, $\beta=5$, $M=2$, and $I=10$. Their reported debt cutoffs are 141.25, approximately 167.22, approximately 169.17, and 230. Unlike the small case, this specification produces a deep negative strategic-order trough before the order turns positive. In region V, the exact endpoint is $x^*=6.25$ units and profit $15.625$ monetary units. These endpoint calculations help check the plotted quantities without claiming more precision for interior curves than the source reports.

Strategic profit is nonmonotonic in debt because it is proportional to squared equilibrium order size. There are two profitable extremes separated by a zero-profit point: selling against attempted price support, and buying against inevitable liquidation. “More fragile means more attractive to attack” is therefore an incomplete description. Direction, expected response, and the possibility of collapse all matter.

Corollary 4 states the associated failure-risk result. Below $B_0(0)$, strategic selling raises the probability of immediate full liquidation and reduces the probability of successful price support. Above $B_0(0)$, strategic buying reduces liquidation probability and helps the arbitrageur continue. Figure 5 compares the same market with and without the strategic trader; it does not compare observed distressed funds with an independently estimated counterfactual.

## Prices, funding, and institutional interpretation

Section II.D studies prices in a regime containing constrained continuation and collapse. Strategic selling can raise the conditional price when the arbitrageur survives: it induces an even larger price-support purchase. In collapse states the same strategic selling lowers the price further. Hence the price range expands. Strategic buying has the opposite cushioning effect. Figure 6 explicitly displays the discontinuity at the collapse threshold. It would be wrong to infer the sign of the equilibrium price response solely from the strategic order's direct price impact.

The comparison also distinguishes intrinsic value from the price generated by an unconstrained liquidator. Even a financially healthy investor's liquidation creates temporary price pressure. Corollary 5 measures additional distortion relative to that healthy benchmark. Since the two large traders' cumulative flow across dates is fixed at $-\theta_0$, additional date-1 distortion is reversed at date 2. The welfare discussion concerns impaired liquidity provision and price distortions; it is not a full numerical social-welfare calibration.

Section III permits the strategic trader to make a loan without the capital requirement attached to the other financing. The arbitrageur's original debt obligation remains in terminal wealth, but the operating constraint behaves as though constrained debt fell from $B_0$ to $B_0-b$, where $b$ is the new loan amount. This is a change in financing terms, not the creation of free equity. At zero interest with riskless repayment in the baseline, the loan itself has no standalone expected financing profit.

The strategic trader lends only if the associated trading profits increase. It never does so for small positions, because reducing effective debt reduces the monotonically increasing profitable buying opportunity. For large positions, trading profits are nonmonotonic, so a loan can move the investor toward a more profitable region. Proposition 3 establishes cases in which both lender and arbitrageur gain. Acceptance is essential: a loan that merely preserves the borrower's ability to be exploited need not be in the borrower's interest. The proof uses continuity to construct a loan that improves the arbitrageur's continuation payoff while strictly increasing strategic profit.

The discussion extends the intuition to risky lending, where expected losses can be justified by trading gains, and to the opposite incentive: tightening collateral or capital terms to accelerate an impending liquidation. These are mechanisms illustrated by the model. The baseline does not estimate endogenous loan rates, competition among lending desks, legal constraints on information use, or the empirical incidence of such behavior.

## Extensions, proof logic, and limits

Section IV.A considers position-dependent capital requirements and forward-looking risk constraints. If required capital rises sufficiently steeply with position size relative to price impact, buying to support marks cannot restore compliance. Correctly specified forward-looking VaR or credit-risk constraints can also prevent the manipulation mechanism. The qualification is implementation: historical volatility can understate prospective risk as a large position accumulates and market depth weakens. The paper does not claim every practical VaR system produces the same equilibrium.

A longer horizon adds a precautionary region in which today's constraint is slack but the possibility of future constraints changes present liquidation. Financial flexibility has option value. More time can make price support worthwhile in states where the two-date investor would exit, while anticipatory selling creates additional predictable flow. The extension is qualitative and recursive; it supplies no estimated horizon or calibrated dynamic policy for real funds.

With $n$ symmetric strategic traders, the equilibrium condition becomes $\theta_0-2E\theta_1-2(n+1)x^*=0$, where $x^*$ is each trader's order and aggregate strategic flow is $nx^*$. The unconstrained arbitrageur responds to aggregate flow. For certain immediate liquidation, each trader buys $\theta_0/[2(n+1)]$. More strategic buyers cushion a small investor's liquidation. For a large investor still supporting prices, more strategic sellers increase the cost of continuation and can raise collapse risk. The number of informed counterparties is therefore an economically relevant funding choice, not uniformly good or bad competition.

The appendix proves the main propositions by integrating the piecewise inventory response, solving the strategic fixed point separately in each regime, and imposing consistency of shock cutoffs. Comparative statics follow by differentiation and by comparing liquidation cutoffs with and without strategic flow. This proof structure explains both why the inventory/depth threshold matters and why the signs change when collapse enters the support of outcomes.

The strongest practical takeaway is to evaluate financing exposure together with endogenous liquidation response. Position visibility, debt, depth, and margin terms jointly determine whether other traders profit by supplying liquidity or by selling against continued support. The model does not establish a profitable executable signal from those variables without further work: real inventories and funding terms are imperfectly observed; depth is uncertain and time varying; permanent impact, spreads, default, risk aversion, multiple assets, and endogenous information are absent from the baseline. Those omissions define the boundary of the paper's result rather than inputs to be silently invented in replication.
