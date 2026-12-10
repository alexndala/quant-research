# Capacity Analysis for Equity Funds

Michael O'Neill, Camille Schmidt, and Geoffrey Warren, Journal of Portfolio Management 44(5), Spring 2018, pp. 36-49, DOI 10.3905/jpm.2018.44.5.036. Source: [HedgeFundCapacity_OneillSchmidtWarren_2018.pdf](../../Finance/HedgeFundCapacity_OneillSchmidtWarren_2018.pdf). Fifteen PDF pages including a download cover. Main pointers: definition on pp. 37-38; eight-step procedure on pp. 40-41; equations (1)-(2) and Exhibit 2 on p. 43; sensitivity results in Exhibit 5 on p. 46.

## Why this matters

A fund can retain a high average alpha after its ability to deploy another dollar profitably has ended. The paper defines effective capacity using marginal net alpha above an investor's minimum threshold, rather than waiting for average alpha to fall to that threshold. It then combines opportunities, alpha timing, execution costs, ownership limits, and trading participation in one capacity analysis.

The interaction is the contribution. A slowly accruing value signal can be constrained mainly by available positions and ownership limits, while immediate momentum alpha can be lost as participation limits force trades to occur later. A fixed percentage of market capitalization or a simple days-to-exit rule cannot identify all these mechanisms.

## Capacity definition and economic accounting

Let $A$ be capital allocated to the active strategy and $G(A)$ the annual expected net dollar alpha under its modeled implementation. Effective capacity is reached when the available increment in $G$ per additional dollar falls to a threshold $h$. Where differentiable, the relevant condition is $G'(A)=h$, subject also to hard holding constraints. Average alpha is $G(A)/A$, which can remain far above $h$ at that point.

The illustrative threshold is 2% annually, intended to cover fees and compensate active risk. Wealth-maximizing capacity with zero threshold would permit additional investments as long as marginal dollar alpha remained positive. Average-alpha threshold capacity would keep expanding until the entire portfolio's average alpha reached 2%; that can dilute earlier investors with low-value marginal capital.

Capacity is measured for the alpha-seeking sleeve. Core beta exposure can be scalable and need not share the same constraint. The analysis holds the underlying signal fixed while permitting changes in trading and portfolio implementation, including lower-ranked opportunities. It recommends accounting for overlapping organizational strategies because ownership and participation limits often apply across funds rather than separately to each vehicle.

## Reconstructing the model

The procedure first identifies signal or discretionary decision dates, segments opportunities by market size or liquidity, and estimates cumulative alpha profiles from those dates. The alpha index is cumulative relative wealth, not simply the sum of monthly excess returns:

$
CA_{s,t+x}=\frac{SI_{s,t+x}/SI_{s,t}}{BI_{t+x}/BI_t},
$

where $SI$ and $BI$ are stock and benchmark accumulation indices. Profiles are averaged across opportunities within segments.

Next specify the number of holdings, holding horizon, and interval at which slices of the portfolio are replaced. A six-month horizon with monthly entry/exit replaces one sixth each month and implies 200% annual one-way turnover for the active sleeve. The distinction between holding horizon and rebalancing interval is essential; monthly evaluation does not mean the entire portfolio turns over monthly.

Ownership is capped at 5% of capitalization and trading at 30% of available value in the base case. At each AUM, choose a trade schedule maximizing captured alpha after execution costs, with permanent impacts carried forward. Delaying purchases reduces impact but forgoes the early part of the alpha profile. A capacity search increases AUM and records when ownership, inability to earn sufficient marginal alpha through further trades, or the alpha threshold binds.

The paper allows arbitrary timing and shape of expected alpha but omits transaction-cost risk and joint dynamic portfolio optimization. It uses a representative stock per segment, not a full stock-by-stock stochastic control problem. Spreadsheet Solver is suggested as an implementation tool. The article does not give source code, complete solver constraints, a discretization tolerance, or a proof of global optimality.

A useful schematic reconstruction is to choose nonnegative monthly trade amounts subject to participation and inventory bounds, charge both current temporary cost and accumulated permanent cost, and apply the remaining alpha profile to capital actually deployed. The precise treatment of partial fills and exits must be documented; this schematic is an interpretation of the described schedule optimization, not an additional published equation.

Buys are assumed funded by sales with the same execution costs and zero expected alpha. Thus both trading sides enter the economics. That simplifying convention describes ongoing long-only rebalancing; a long-short fund needs a separately specified funding and shorting model.

## Execution-cost specification

The J.P. Morgan model used in the illustration is

$
MI=bI\frac{2PoV}{1+PoV}+(1-b)I+\frac S2,\qquad
I=a_1PoV^{a_2}Vol^{a_3}.
$

$MI$ and spread $S$ are in basis points; $PoV$ is participation in traded value; $Vol$ is annual volatility; $b$ is the temporary-impact proportion. The text combines Australian parameter estimates from June 2016 with June 2016 average segment inputs and adds 10 basis points brokerage. The time unit for the capacity model is monthly, so traded-value input must match that unit.

The numerical $a_1,a_2,a_3,b$ values and all segment input averages are not tabulated in the article. The plots are insufficient to recreate them exactly. Likewise, permanent-impact accumulation cannot be replaced by repeatedly charging a standalone temporary-cost curve. The distinction affects whether delaying execution actually saves much cost.

## Momentum experiment

At each quarter's last week from September 1997 through June 2016, rank the largest 300 Australian stocks on total returns over the prior twenty-six weeks, skipping the most recent week. Divide into capitalization ranks 1-100, 101-200, and 201-300. Preferred opportunities are the ten highest momentum names in each segment; track weekly relative wealth against the S&P/ASX300 over six months. Ranks 11-20 provide a second-best opportunity set.

The capacity portfolio assumes sixty holdings, twenty per size segment, with a six-month alpha/holding horizon and monthly rebalancing. Its ten trades per rebalancing imply an average trade of 1.667% of active capital. Gross annualized preferred alpha is 12.0%, 12.7%, and 16.4% across large, medium, and small segments, with sample average 13.7%. Second-best profiles are substantially weaker: 2.7%, 6.3%, and 9.1%, averaging 6.0%.

These are historically estimated opportunity profiles, not a fully out-of-sample forecast. Segmentation and portfolio choices were considered before settling on the displayed version. The article supplies no held-out selection sample or statistical uncertainty for the curves. Exact stock filters, security-event handling, and data-vintage details are not fully supplied.

## Value-manager experiment

For Investors Mutual Limited, the authors identify seventy-seven overweight bets in the Australian Share Fund from January 2002 through June 2016. Alpha accrues predominantly outside the largest twenty-five stocks. They use segments 26-50, 51-100, and outside the top 100, smooth the alpha profiles, and adopt a twenty-four-month horizon. Early alpha is modest for the first nine to twelve months.

The active sleeve has thirty-six positions distributed eight, twelve, and sixteen across those segments, with quarterly rebalancing, 50% annual turnover, and average trade size 3.125% of active capital. Gross annualized segment alphas are 7.2%, 9.5%, and 16.2%. The fund is modeled as 50% beta core and 50% active sleeve, with approximately 10%, 20%, and 20% of total assets in the three active segments.

The selected discretionary positions, decision timestamps, smoothing algorithm, and raw histories are not supplied. This prevents independently reproducing the exact value-manager profiles. An observed first trade can proxy a decision, but a delayed execution timestamp may already exclude missed early alpha.

## Capacity and sensitivity results

Exhibit 5's baseline momentum capacities are A\$10.7 billion, A\$0.9 billion, and A\$0.3 billion, totaling A\$11.9 billion. Average net alpha at those segment capacities is 6.2%, 4.1%, and 4.5%, with total capacity-weighted alpha 6.0%. The total implementation shortfall is 7.7 percentage points relative to the 13.7% target profile. Average net alpha remains materially above the 2% marginal threshold.

Value-sleeve capacities are A\$3.4 billion, A\$2.6 billion, and A\$1.4 billion, totaling A\$7.4 billion. Segment net alphas at capacity are 6.0%, 7.5%, and 13.5%; the total is 7.9%. Ownership limits bind throughout this value illustration. Slower alpha permits patient trading, so many cost assumptions change expected alpha without changing the holding-limited capacity.

Doubling the ownership cap to 10% raises momentum capacity to A\$17.2 billion and value capacity to A\$14.8 billion. Halving participation to 15% reduces momentum capacity to A\$9.4 billion but leaves value capacity at A\$7.4 billion. Raising participation to 45% does not increase baseline capacity, though it improves average momentum alpha to 6.4%.

High execution-cost assumptions reduce momentum capacity to A\$6.5 billion; value capacity stays at A\$7.4 billion while its net alpha falls. Halving gross alpha reduces momentum capacity to about A\$6.17 billion, with net alpha at 2.0%; value capacity remains A\$7.4 billion but average net alpha falls to 3.4%. Using second-best momentum opportunities raises capacity to A\$13.5 billion and lowers average alpha to 5.3%. Halving position counts roughly halves both strategies' capacities.

The active value capacity of A\$7.4 billion becomes A\$14.8 billion for a portfolio with a 50% beta core. Adjusting for an estimated 89% holdings overlap across the manager's funds gives an indicative group capacity around A\$16.6 billion, assuming nonoverlapping holdings can scale similarly. This last extrapolation is conditional, not an independently estimated organizational demand curve.

## Limits and practical takeaway

The estimates assume historical alpha profiles recur under average market conditions. Changing liquidity, competition, opportunity counts, manager behavior, and cost functions can move capacity substantially. There are no formal confidence intervals or crisis stress distributions. Correlated trading by other investors and organizational diseconomies are discussed but not fully modeled.

The result worth implementing is the integrated marginal-capacity calculation and the decomposition of what binds. Trading urgency matters for a fast signal; investable breadth and ownership matter for a slow signal. The numerical capacities are conditional illustrations. Their precision should not exceed that of the alpha profiles, segment averages, and proprietary cost calibration on which they depend.
