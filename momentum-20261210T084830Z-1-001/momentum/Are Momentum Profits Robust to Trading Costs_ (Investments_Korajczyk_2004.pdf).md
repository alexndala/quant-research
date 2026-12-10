# Are Momentum Profits Robust to Trading Costs?

**Authors:** Robert A. Korajczyk and Ronnie Sadka. **Publication:** *The Journal of Finance* 59(3), June 2004, 1039–1082. **Source:** [original PDF](<../../Finance/Investments_Korajczyk_2004.pdf>), 45 PDF pages including the final copyright page. References below use journal pages; PDF page numbers are 1,038 lower. Currency amounts in capacity comparisons are expressed relative to December 1999 market capitalization.

## Why this matters

A momentum portfolio that looks best before costs can be the least scalable after trading. This paper estimates stock-level spreads and price-impact functions, embeds them in a self-financing portfolio simulation, and compares equal, value, and liquidity-aware weighting. Its central finding is that weighting matters as much as the existence of a gross momentum premium: equal weighting concentrates too much trading in relatively illiquid securities, whereas liquidity weighting preserves positive estimated abnormal returns at much larger investment levels.

The headline capacity of roughly \$4.5 billion to over \$5 billion is conditional on this historical experiment. It refers to **long positions in past winners**, not a full long–short winners-minus-losers strategy. It is an initial-investment equivalent scaled to the size of the December 1999 market, not a current capacity estimate or a constant-AUM backtest. The exercise estimates additional investment over activity already present in observed prices; it cannot measure the total capacity or profits of all existing momentum traders.

## What the authors add

The innovative components are stock-specific nonlinear execution-cost estimation, an explicit budget equation that deducts costs before subsequent returns accrue, and a liquidity-conscious allocation rule derived from a static optimization. The paper also adjusts expected returns for changing factor exposures induced by the momentum signal, rather than assuming that a winner portfolio has a constant market beta.

Four execution models are compared: effective half-spreads, quoted half-spreads, the Breen–Hodrick–Korajczyk (BHK) turnover-impact model, and a Glosten–Harris (GH) trade-impact model. Only the latter two generate percentage costs that increase with fund size. This distinction makes a fixed spread deduction inadequate for analyzing strategy capacity.

The allocation derivation is deliberately partial. It maximizes one-period expected ending wealth over a predetermined eligible set, without a variance penalty or a complete dynamic inventory problem. The empirical liquidity weights additionally assume equal expected returns among winners. They should not be mistaken for a fully optimal multi-period trading policy.

## Return data, ranking, and overlapping holdings

The portfolio sample is February 1967–December 1999, 395 months, using CRSP monthly returns. The initial analysis is restricted to NYSE stocks; robustness adds AMEX and Nasdaq, with Nasdaq entering the CRSP universe after 1972. Returns are compared with a one-month Treasury bill and Fama–French market, SMB, and HML factors.

A momentum strategy is indexed by $(J,S,K)$: rank cumulative returns over $J$ months, skip $S$ months, and hold for $K$ months. Winners are the highest-return decile, losers the lowest. The initial grid uses $J\in\{2,5,11\}$, $S=1$, and $K\in\{1,3,6,12\}$. Main cost analyses emphasize $(11,1,3)$ and $(5,1,6)$ winners.

For a concrete timeline, an 11-month ranking window ending at the end of month $t$ is followed by one skipped month; the first holding month begins after that skip. Each month a new cohort is formed. The overall strategy averages $K$ overlapping holding cohorts, with a $1/K$ fraction replaced monthly. This differs from liquidating the entire portfolio every $K$ months; the authors find that the latter implementation performs worse after impact costs. A reconstruction must preserve the cohort dates and aggregate positions before computing trades, rather than charging separate buy/sell costs for offsetting positions in different cohorts.

Equal weighting assigns equal formation weights within a cohort; value weighting uses market capitalization. The article does not supply every CRSP share-code, missing-return, delisting-return, tie-breaking, or cohort rebalancing convention. It should not be supplemented silently with modern universe filters and then called an exact replication. Pre-sample information is also needed for ranking windows and the 36-month risk proxy used below.

The main portfolio is long-only because losing stocks are less liquid and shorting introduces additional execution, lending, and historical uptick-rule issues. A winners-only test avoids claiming that the measured impact functions capture short-sale costs. It can still have positive factor alpha while bearing substantial equity-market exposure.

Before costs, NYSE $(11,1,3)$ winners have monthly excess returns of 1.60% equal-weighted and 1.17% value-weighted; corresponding $(5,1,6)$ values are 1.39% and 0.96%. Their monthly Sharpe ratios are approximately 0.24, 0.20, 0.22, and 0.17. These are excess returns and Sharpe ratios, not regression alphas.

## Measuring execution costs from intraday data

### Spreads and impact regressions

TAQ data from January 1993–May 1997 estimate costs monthly. There are 6,513 firms represented, averaging 3,699 per month; roughly two-thirds are NYSE/AMEX and one-third Nasdaq. BHK coefficients are estimated separately for NYSE/AMEX and Nasdaq. For computational reasons GH and the principal spread models use NYSE firms.

For each trade, effective percentage half-spread is the absolute difference between trade price and quoted midpoint divided by midpoint. Its monthly estimate is the simple average across trades. Quoted percentage half-spread is half the bid–ask spread divided by midpoint, measured minute by minute and averaged within the month. They are one-way costs, not round-trip rates.

The BHK regression relates a 30-minute price return to signed net turnover:

$
\frac{\Delta p_{i,u}}{p_{i,u-1}}=\lambda_i^{BHK}\,Turnover_{i,u}.
$

Net turnover is signed shares divided by shares outstanding, with a factor of 1,000 in the main text's stated convention. Trades are classified relative to the quoted midpoint, following the cited Lee–Ready approach. Buyer initiation is positive, seller initiation negative. The article does not provide all quote alignment, midpoint-tie, or TAQ cleaning rules needed to reconstruct the estimates exactly.

The GH regression is in trade-event time:

$
\Delta p_{i,u}=\alpha_i+\lambda_i^{GH}q_{i,u}+\psi_i\Delta d_{i,u}+\epsilon_{i,u},
$

where $q$ is signed shares and $d\in\{-1,+1\}$ denotes trade direction. The variable component scales with signed size; the direction-change component represents a fixed spread-like price concession. Distinguish coefficients in price units from coefficients divided by the beginning-of-month stock price, as reported in Table II.

### Extrapolating costs beyond TAQ

The long portfolio sample requires costs outside 1993–1997. Each TAQ month the authors regress estimated stock-level costs on lagged characteristics, average the monthly coefficient vectors, and apply that average to the lagged characteristics in every portfolio month. If $X_{i,\tau-1}$ is the characteristic vector and $\bar\gamma$ the time-average slope vector, predicted cost is $X_{i,\tau-1}\bar\gamma$.

The nine predictors, following the intercept, are:

1. Last-month capitalization divided by mean CRSP capitalization, minus one.
2. Total volume over the preceding three months divided by the corresponding average NYSE-firm volume, minus one.
3. Last-month price divided by the price six months earlier, minus one.
4. Absolute value of predictor 3.
5. S&P 500 membership indicator.
6. Dividend yield.
7. R-squared from monthly stock returns regressed on the NYSE index over the preceding 36 months.
8. NYSE listing indicator, where relevant to the exchange specification.
9. Inverse of the previous month's stock price.

The following Table II slopes are useful replication inputs. Column multipliers indicate how the displayed coefficients must be converted to the regression's coefficient units; “—” means the predictor is not included in that exchange-specific specification. GH columns refer to the price-normalized measures.

| Predictor | BHK NYSE/AMEX × $10^5$ | BHK Nasdaq × $10^5$ | GH variable × $10^6$ | GH fixed × $10^4$ | Effective half-spread × $10^4$ | Quoted half-spread × $10^4$ |
|---|---:|---:|---:|---:|---:|---:|
| Intercept | 2.48 | 1.38 | 0.454 | 26.60 | 35.47 | 108.29 |
| 1 | 0.25 | 0.19 | 0.005 | −0.14 | −0.03 | −0.07 |
| 2 | −0.61 | −0.15 | −0.069 | −0.71 | −1.93 | −6.01 |
| 3 | −0.63 | −0.14 | −0.060 | −54.13 | −57.00 | −158.17 |
| 4 | 0.34 | −0.21 | 0.250 | 59.83 | 70.74 | 192.43 |
| 5 | −1.68 | −0.47 | −0.201 | −14.13 | −18.44 | −48.09 |
| 6 | 4.15 | 17.70 | −0.796 | 19.13 | −51.56 | −315.34 |
| 7 | −3.42 | −2.46 | −0.540 | −27.91 | −36.08 | −86.14 |
| 8 | −0.26 | — | — | — | — | — |
| 9 | 3.23 | 3.06 | 0.566 | 121.92 | 168.64 | 363.96 |

These rounded coefficients cannot recover the original precision. Rules for negative fitted costs, exact missing-predictor handling, and full regression diagnostics are not completely specified. Verify coefficient positivity before using the convex execution model; an undocumented floor changes the original inputs.

Predictor values are lagged, but the coefficient vector is estimated using future data for much of the 1967–1999 sample. The authors acknowledge this. Calling the cost simulation a fully real-time out-of-sample backtest would be incorrect. It assumes that the cross-sectional characteristic–cost relation transports across market regimes and treats fitted costs as known at execution.

Table III illustrates cost asymmetry. For $(11,1,1)$ stocks, mean effective half-spreads are 0.501% for winners and 1.497% for losers; quoted values are 0.692% and 1.858%. Average BHK coefficients are $2.13\times10^{-5}$ and $3.81\times10^{-5}$ in the table's units. The long–short strategy therefore cannot inherit the winners' cost assumptions on both legs.

## Execution model and self-financing recursion

Let $a_{it}$ be the marked-to-market dollars already held in stock $i$ just before month-$t$ rebalancing, and $x_t$ total pre-trade wealth. For an all-invested portfolio, $x_t=\sum_i a_{it}$. A rule specifies nonnegative target weights $w_{it}$ summing to one. Post-cost wealth $z_t$ is unknown because costs depend on the trades needed to achieve those weights. Dollar trade size is

$
\delta_{it}=w_{it}z_t-a_{it}.
$

Set $w_{it}=0$ for stocks liquidated out of the eligible set. Include their sale costs rather than dropping them from the trade calculation. The common budget is

$
z_t+\sum_i C_{it}(\delta_{it})=x_t,\qquad 0\le z_t\le x_t.
$

For proportional half-spread $k_i$, $C_i(\delta)=k_i|\delta|$. For GH coefficients in unnormalized price units,

$
C_i^{GH}(\delta)=\frac{\lambda_i^{GH}}{2p_i^2}\delta^2+\frac{\psi_i}{p_i}|\delta|.
$

This is Appendix A17; the factor one-half comes from integrating linear marginal impact. If working with Table II's price-normalized variable coefficient $\lambda_i^{GH}/p_i$, divide that coefficient by $p_i$ once more to obtain the quadratic dollar-cost coefficient. Do not divide the already normalized fixed component by price again.

BHK's relative-price impact becomes exponential when integrated across infinitesimal trades without reversion. Define $\Lambda_i$ as the coefficient per **unscaled fraction of shares outstanding**, $M_i$ capitalization, and $b_i=\Lambda_i/M_i$. Then

$
C_i^{BHK}(\delta)=\frac{e^{b_i\delta}-1}{b_i}-\delta.
$

It is positive for either trade direction when $b_i>0$. For small trades it is approximately $b_i\delta^2/2$. The main text's turnover factor of 1,000 must be carried into $\Lambda_i$ if using coefficients estimated on that scaled turnover. Appendix A suppresses the turnover scaling in writing $b_i=\lambda_i/M_i$; a reproduction needs a documented unit conversion. A factor-of-1,000 mistake leaves relative liquidity weights unchanged but completely changes capacity.

Solve the scalar budget equation for each month and cost model. For BHK with valid positive coefficients, its derivative with respect to $z$ is $\sum_iw_i e^{b_i(w_iz-a_i)}>0$, so a bracketed scalar solve is straightforward. Numerically, use a stable exponential-minus-one calculation and its small-impact limit. This is an implementation consequence of the source equation, not a numerical algorithm reported by the authors. Solver tolerances are not supplied.

After execution, the net invested amount earns observed CRSP returns:

$
x_{t+1}=z_t\sum_iw_{it}(1+R_{i,t+1}),\qquad
r^{net}_{t+1}=\frac{x_{t+1}}{x_t}-1.
$

The next inventory is $a_{i,t+1}=w_{it}z_t(1+R_{i,t+1})$. Retain profits and losses; add no outside capital and make no withdrawals. Deducting a generic cost rate from a fixed-AUM gross return series does not reproduce this wealth-dependent path. The execution assumptions also exclude cross-stock impact and do not feed the simulated fund's trades back into the subsequent market return-generating process.

The BHK calibration uses 30-minute flow; GH uses individual trades. The authors interpret their implementation as rapid month-end execution over those horizons. Spreading trades patiently could lower impact, but introduces missed-execution and opportunity costs absent from this simulation.

## Liquidity-aware allocation and its proof

Appendices B–C derive a static optimum for BHK costs. Let $g_i=1+E_t[R_{i,t+1}]>0$ and $y_i$ the post-cost dollars in currently admissible stock $i$. After accounting for required liquidations, maximize $\sum_i g_i y_i$ subject to

$
\sum_{i\in I_1}\frac{e^{b_i(y_i-a_i)}}{b_i}\le A_t,\qquad c_i\le y_i\le d_i.
$

For a previously fully invested portfolio, $A_t=\sum_{I_1}1/b_i+\sum_{I_2}(1-e^{-b_i a_i})/b_i$. For an initial cash endowment $x_0$ with zero stock inventory, use $A_0=x_0+\sum_{I_1}1/b_i$. The distinction matters; omitting initial cash would not allocate the initial investment.

With positive impact slopes and a feasible nondegenerate problem, the exponential constraint is convex and the objective is linear. The binding-budget first-order condition for an interior position gives

$
y_i=a_i+\frac1{b_i}\log\frac{g_i}{\eta},\qquad
\eta=\frac{\sum_i g_i/b_i}{A_t}
$

when no bounds bind. With bounds, clip the interior expression to $[c_i,d_i]$ and determine the multiplier from the binding budget. The source implements the same logic by sorting marginal-return-to-marginal-cost thresholds and identifying lower-bound, interior, and upper-bound sets. Strictly increasing marginal costs provide the curvature underlying uniqueness in the intended setting. This is an expected-wealth optimum, without controlling second moments.

Corollary 1 specializes to an initial investment with equal expected returns and no binding upper bounds:

$
w_i^{LW}=\frac{1/b_i}{\sum_j1/b_j}
=\frac{M_i/\Lambda_i}{\sum_j M_j/\Lambda_j}.
$

Equal expected returns do not imply equal weights once impact differs. If all impact coefficients are also equal, the rule reduces to capitalization weighting. Applying this simple allocation monthly is not the same as solving the complete inventory-dependent or dynamic problem at every date; the formal corollary concerns the initial zero-inventory case.

For GH the paper uses an analogous heuristic, averaging allocations based on inverse variable dollar-impact cost and inverse proportional cost. In source notation these weights are proportional to $p_i^2/\lambda_i^{GH}$ and $1/\bar\psi_i$, respectively. Normalize the component allocations before treating their average as portfolio weights and document the convention. The GH heuristic is not established by the BHK corollary. A further strategy averages VW and LW weights 50/50.

## Conditional performance benchmark

Momentum changes risk exposures because recent high-market-return periods select different winners than weak-market periods. Let $f_t=(MKT_t,SMB_t,HML_t)'$ and $h_t$ contain the average cumulative factor returns over the $K$ overlapping $J$-month ranking windows. The benchmark is

$
r^{net}_t-R_{ft}=\alpha+(a+Bh_t)'f_t+\epsilon_t.
$

Expanding it gives three ordinary factors and all nine interactions between contemporaneous factors and ranking-window factor returns, plus the intercept. These historical ranking windows must include the skip-month alignment of their corresponding cohorts; using contemporaneous outcomes in $h_t$ introduces look-ahead.

For the $(11,1,3)$ equal-weight winner portfolio, fitted market beta ranges from 0.73 to 1.48, averaging 1.06. SMB loading ranges from 0.19 to 2.13 and HML from −0.68 to 0.47. This variation motivates the conditional benchmark; it is not evidence of market neutrality. CAPM comparisons are also significant before costs, with lower t-statistics.

The paper reports alpha, its t-statistic, the strategy Sharpe ratio, and the maximum Sharpe ratio from combining the strategy with the three factor portfolios. The factor-only maximum is 0.23 monthly. In the frontier comparisons the momentum allocation is restricted to be long, making the loss of frontier improvement interpretable as capacity exhaustion rather than an opportunity to short the now-costly strategy. Exact standard-error and numerical frontier conventions are not fully reported; no extra HAC rule or confidence interval should be attributed to the source.

## Results under proportional costs

Table IV uses NYSE stocks. Monthly conditional alphas, in basis points, are:

| Strategy | Gross | Net of effective half-spreads | Net of quoted half-spreads |
|---|---:|---:|---:|
| 11/1/3 EW | 80 | 61 | 54 |
| 11/1/3 VW | 57 | 45 | 40 |
| 5/1/6 EW | 59 | 41 | 35 |
| 5/1/6 VW | 33 | 22 | 17 |

Effective-spread alpha t-statistics are 6.86, 3.59, 5.60, and 2.31 in row order. Quoted-spread values are 6.08, 3.17, 4.72, and 1.82. Thus the weakest quoted-spread VW case is not conventionally significant at 5%, even though its alpha remains positive. Proportional costs do not establish an AUM limit because the percentage deduction is invariant to scale.

For $(11,1,3)$ EW, adding momentum to the factor portfolios raises the maximum monthly Sharpe ratio from 0.23 to 0.44 gross, 0.38 with effective spreads, and 0.35 with quoted spreads. This historical frictional comparison does not charge the factor benchmark its own complete implementation costs.

## Capacity under nonlinear impact

For each initial fund size, the authors simulate the complete 1967–1999 wealth path and rerun the conditional benchmark. They report investment on a December 1999 capitalization-equivalent basis: the conversion from initial 1967 dollars is 29.7. This rescales the initial endowment by market size; it is not the portfolio's compounded terminal value or an inflation adjustment.

Figures 4–5 and the conclusion show the ranking reversal:

- For NYSE $(11,1,3)$ EW, zero-alpha capacity is about \$200 million in the paper's example. Its high gross alpha is rapidly consumed by impact.
- Under BHK, VW alpha reaches zero at roughly \$2 billion, while LW and the 50/50 LW–VW strategy reach around \$5 billion.
- Under GH, VW alpha reaches zero above roughly \$3 billion, LW above \$5 billion, and the hybrid around \$4.5 billion. These are graphical approximations, not precision root estimates with confidence intervals.
- The broad introductory range for loss of statistical significance is approximately \$1.1–\$2.0 billion, well below the zero-alpha limits of the most scalable portfolios.

Dollar value creation, plotted as alpha times investment, peaks for liquidity-aware portfolios around \$2.5 billion in the NYSE cases. Maximizing this product is different from finding the largest fund with nonnegative alpha. Neither calculation establishes an investor's optimal AUM once fees, risk, uncertainty, and competition are considered.

Adding AMEX and Nasdaq increases capacity despite the smaller added firms being less liquid on average. Wider diversification of orders dominates the poorer average liquidity. Figure 7 shows positive LW/hybrid alpha through much of the plotted range where simple VW is exhausted. The $(11,1,3)$ rule generally dominates $(5,1,6)$ after impact.

A low-volume tilt fares poorly. Weighting winners inversely by turnover, either directly or combined with capitalization, produces negative alpha before roughly \$500 million; the pure inverse-turnover version in the full exchange universe is negative even around \$1 million. More attractive gross signals can be inaccessible when their orders concentrate in illiquid names.

## Limitations and implementation takeaways

The authors argue that fast execution, linear or convex impact, ignored price discreteness in GH estimation, and partial rather than dynamic allocation may make their capacity estimates conservative. Their argument is conditional: observed concavity might reflect trade selection or information leakage rather than an execution schedule available to this strategy. Trading more slowly can lower measured impact but can lose the signal before completion.

Other assumptions go in the opposite direction. Direct commissions are omitted. Cost coefficients are extrapolated backward from a later TAQ regime, forecasts are treated as perfectly known, and no uncertainty interval for capacity accounts for cost-estimation error. Liquidity risk is omitted from both allocation and the pricing benchmark, so some apparent alpha could compensate for systematic liquidity exposure. The long-only design also prevents extending capacity figures automatically to short losers.

A reproducible implementation should therefore freeze the cohort calendar, exchange universe, units of every impact coefficient, aggregate trade netting, and self-financing budget before comparing results. Verify the proportional-cost scale invariance, the BHK small-trade approximation, and positivity of predicted cost inputs. Match gross returns and Table IV before extrapolating AUM; otherwise a capacity discrepancy may simply reflect a different momentum portfolio or a turnover-unit error.

The paper's durable result is that transaction costs sharply reduce some momentum implementations without eliminating every feasible winner-based strategy. Liquidity-aware portfolio construction changes the capacity question substantially. The reported billions are evidence about a particular historical execution model, not a general limit on momentum or a presently validated investment opportunity.
