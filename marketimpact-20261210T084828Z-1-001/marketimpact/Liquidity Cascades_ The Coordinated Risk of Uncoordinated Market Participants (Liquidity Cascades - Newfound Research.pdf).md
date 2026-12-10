# Liquidity Cascades: The Coordinated Risk of Uncoordinated Market Participants

Newfound Research LLC, 2020; corporate authorship in the supplied PDF. [Source PDF](<../../Finance/Liquidity Cascades - Newfound Research.pdf>), 19 pages, including option-hedging and annual-return appendices. The backtest ends August 31, 2020. This is a practitioner synthesis and hypothetical portfolio demonstration, not an identified causal estimate of passive investing or monetary policy. References below use PDF pages.

## Why this matters

Different participants can become simultaneous forced sellers without coordinating. Dealers short gamma, volatility-targeted portfolios and daily-reset leveraged products can demand liquidity just as market makers reduce it. Traditional diversification by manager label does not necessarily diversify this shared response to stress. The paper places the S&P 500 at the center of linked cash, futures, options and volatility markets, and calls liquidity the common constraint connecting otherwise separate investment narratives.

Its principal contribution is an integrated “Market Incentive Loop”: low rates and policy backstops encourage risk taking; passive flows and benchmarking affect where risk accumulates; derivative hedging and risk controls transform price changes into further trading; stress then induces intervention and restarts the process. The paper also specifies parts of a diversified defensive portfolio. The narrative is economically plausible but mixes identities, model-based mechanisms, cited studies and suggestive charts; these have different evidential strength.

## The feedback mechanisms

Pages 4–5 argue that yield targets and fixed liabilities push investors toward higher risk when safe yields fall. The source's example seeks 7.5% expected return and shows a portfolio requiring almost three times its 1995 volatility. This is a historical capital-market-assumption illustration, not a universally estimated mapping from policy rates to portfolio leverage. Option-writing fund counts and assets are described as growing from fewer than 20 funds and roughly \$20 billion in 2010 to over 150 funds and \$80 billion by the report's period.

A long one-month 25-delta SPX strangle chart is used to suggest that convexity became less costly as institutional option selling expanded. The chart does not independently identify that cause; rates, realized volatility, skew, contract selection and timing also affect the result. Figure 4 compares policy actions in 2008 and March 2020, and the text argues that previously slow emergency measures were deployed within a month in 2020. The cited associations between policy announcements and hedge-fund exposure breaks are not a new causal experiment in this PDF.

The active-to-passive argument separates two effects. Benchmark-sensitive inflows reward recent winners while outflows force losers to be sold. Separately, switching from an active portfolio to its benchmark unwinds active weights. If $a=w^{active}-w^{index}$, moving capital from active to passive trades $-a$: sell overweights and buy underweights. That identity is exact for matched capital and portfolio definitions. The assertion that it systematically favors mega-cap stocks depends on the actual active holdings and flows, and is not an identity.

The report illustrates this with S&P 500 Pure Value holdings minus S&P 500 holdings as of June 30, 2020, and notes that the ten largest index names approached 30% of index weight. High active share does not mathematically require every manager to underweight every mega-cap; the paper is describing a prevalent configuration. Likewise, a capitalization-weighted portfolio does not have to trade merely because prices change. Its flow-related argument concerns **new subscriptions, withdrawals and active-to-passive switching**, not continuous rebalancing of a buy-and-hold cap-weighted basket.

Convergent investors buy after falls and sell after rises around a valuation anchor. Divergent investors trade with continuation. If the marginal trading population shifts toward momentum, risk-driven selling or benchmark flow, stabilizing demand may weaken. This is a classification of response functions, not proof that all passive investors are destabilizing or that all value investors provide unlimited crisis liquidity.

## Cross-sectional illustrations and their design

Figure 5 uses Sharadar's top 1,000 US stocks by market capitalization. It ranks size by capitalization, value by book-to-price, volatility by trailing 252-day realized volatility, and momentum by 252-to-21-day realized return. It buys the top rank quintile and shorts the bottom quintile, equal weights within each leg, with monthly rebalancing. The chart runs from late 2011 through the report's 2020 period and highlights momentum's relative success. The PDF does not specify every ranking direction explicitly, accounting-data publication lags, survivorship handling, delisting treatment or a borrow model. The results are hypothetical, dividend-reinvested and gross of fees, costs and taxes.

Figure 7 compares an equal-weight long portfolio of the top ten capitalization names with an equal-weight short portfolio of the other 990 stocks. It begins in April 1998 and marks roughly 71% relative growth in the highlighted recent period, alongside an April 2015 regulatory annotation. This is not the ordinary cap-weighted large-minus-small factor and does not identify the regulatory change or passive flows as the cause. Figure 11 uses French-library dividend-yield portfolios: high-minus-low yield versus high-minus-zero yield from 1927. The report says the pattern survives intra-industry sorts but does not provide a full industry-sort implementation or inference table.

These charts motivate hypotheses about marginal demand. They do not control jointly for profitability, investment, sector composition, interest rates, valuation or changing firm characteristics. No pre-registered breakpoint test, standard errors or out-of-sample forecast comparison is supplied. An implementation should preserve the actual portfolio definitions rather than substituting familiar factor series and claiming replication.

## Dealer gamma: a reproducible local model

Appendix A, p. 17, provides a transparent numerical example: index $S=100$, call strike $K=105$, maturity two months, annual implied volatility 20%, and zero interest rates. Under the zero-dividend Black–Scholes reconstruction,

$
d_1=\frac{\log(S/K)+(\sigma^2/2)T}{\sigma\sqrt T},\qquad
\Delta_C=\Phi(d_1),\qquad
\Gamma_C=\frac{\phi(d_1)}{S\sigma\sqrt T}.
$

With $T=2/12$, gamma is approximately $0.042$, consistent with the source's rounded $0.04$. A dealer **long** the call hedges with $-\Delta_C$ shares. For a small index move $dS$, the adjustment is approximately $-\Gamma_CdS$: sell into rises and buy into declines. At $S=100$, a one-unit move implies roughly four currency units of underlying trade per one-share option exposure. Contract multipliers and contract counts must be applied before interpreting this as market-wide notional.

For a signed option inventory $q_j$ and multiplier $M_j$, a local estimate is

$
\Delta H_{\$}\approx-S\left(\sum_jq_jM_j\Gamma_j\right)\Delta S.
$

The paper's convention calls negative trading pressure stabilizing: selling on an upward move. A dealer short puts has negative position gamma and therefore buys after rises and sells after falls. Far-out-of-the-money calls lose gamma as the market declines, while previously distant protective puts can gain gamma near their strikes. Aggregate hedging can consequently switch sign.

This mechanism is not established by open interest alone. The report assumes a prevalent customer pattern of call selling and protective-put buying; real dealer ownership, offsets across expiries, OTC positions and hedge timing can differ. The estimate also holds implied volatility and time locally fixed. Vanna, charm, jumps, discrete trading, funding and changes in customer positions can matter. Figure 22 plots estimated dollar pressure per one-point SPX change, but the PDF does not disclose sufficient inventory inference details to reconstruct its historical series exactly.

A further loop is volatility targeting: with target $\sigma^*$ and estimated volatility $\hat\sigma_t$, a simple exposure rule is $L_t=\sigma^*/\hat\sigma_t$, subject to limits. Falling estimated volatility permits more exposure; rising volatility induces sales. This formula reconstructs the described mechanism, not a disclosed common rule for every CTA or risk-parity fund. Estimation horizons, lags and caps are not supplied.

The source attributes a December 24, 2018 intraday episode to a put roll, reporting about \$3.35 billion of dealer selling, an approximately 1.5% price fall, then \$2.13 billion of hedge buying. This is an event illustration sourced to QVR Advisors, without the underlying trade tape or a counterfactual price-impact estimate. It should not be treated as a clean causal elasticity.

## Daily-reset leverage and a numerical inconsistency

Page 10 gives the rebalance flow for starting assets $A$, target leverage $L$ and one-day underlying simple return $r$:

$
D=A(L^2-L)r.
$

Ignoring fees, flows and financing, end-of-day NAV is $A(1+Lr)$; desired exposure is $LA(1+Lr)$, while the marked old exposure is $LA(1+r)$. Their difference yields the equation. For $L>1$ or $L<0$, $L^2-L>0$, so rebalancing trades in the same direction as the day's market move. For $L=1$ or $0$ the flow vanishes. The formula need not have that sign for every fractional positive leverage.

The MORL/MRRL example reports combined assets near \$1 billion and 2× exposure, implying approximately \$2 billion of full liquidation pressure. It also says a 10% daily move would create \$400 million of ordinary rebalancing. Under the displayed formula, **\$1 billion starting NAV, $L=2$, $r=10\%$ implies \$200 million**, not \$400 million. The PDF does not reconcile the asset-base convention. Its reported intraday underlying prices, 24.16 to 13.03, imply a roughly 46.1% high-to-low fall, recovering to 19.67 at the close. A price path and simultaneous liquidation are suggestive evidence, not proof that one flow explains the whole move.

## Arbitrage links and their limits

Pages 10–11 connect the cash basket, ETFs, futures and options. Funding, transaction costs and inventory constraints make practical arbitrage bands wider in stress. VIX prices can reflect expensive or uncertain hedging as well as expected variance and risk premia. It is therefore useful as a stress indicator, but not a pure or uniquely identified measure of liquidity.

One source statement needs precision: VIX's derivation from SPX options does not create a simple static arbitrage equality between a present option strip and every VIX future. Future variance uncertainty and nonlinear square-root effects intervene. The paper's network diagram is an economic transmission map, not a complete replication theorem. Similarly, ETF discounts can reflect stale underlying bond marks; an ETF–mutual-fund price gap is not automatically an executable riskless profit. The report shows BND trading over 6% below the related mutual-fund series in March 2020, and a spread over 15% between distinct municipal vehicles, which additionally carries basis risk.

## The hypothetical Daedalus portfolio

Appendix B specifies data from June 17, 2005 to August 31, 2020, using Sharadar, Stevens Analytics, CBOE, Tiingo and MSCI. All results are hypothetical, gross of fees, trading costs and taxes, with distributions reinvested. The equity comparator is SPY. The six funded sleeve weights plus collateral are:

| Sleeve | Stated allocation | Disclosed rule |
|---|---:|---|
| Trend equity | 30.83% | Newfound US Trend Equity Index; ensemble switching total-market equity and short Treasuries |
| Momentum equity | 28.43% | MSCI USA Momentum Index |
| OTM SPX calls | 2.40% | Buy 12-month 20-delta calls; sell with six months left; six-position ladder; target monthly spend 20 bp NAV |
| Quality equity | 27.23% | Top 250 distance-to-default names within top 1,000 US-cap universe; equal weight |
| OTM SPX puts | 3.60% | Buy six-month 25-delta puts; sell with two months left; four-position ladder; target monthly spend 30 bp NAV |
| Cash collateral | 7.50% | Assumed zero return |

These rounded weights sum to 99.99%. A **100% notional** tactical ten-year Treasury-futures overlay is additional exposure, not another fully funded 100% cash allocation. Quality rebalances quarterly through three overlapping monthly implementations. The Treasury series is a continuously adjusted front-month TY contract, rolled when second-contract open interest exceeds front-contract open interest. Its ensemble combines trend, valuation and carry, with further details only “available upon request.” The trend-equity ensemble rules, Treasury signal parameters, Merton input conventions and the exact total-portfolio rebalancing rule are not disclosed.

Option-ladder spending must be distinguished from returns on allocated premium capital. The annual table's option returns are small relative to ordinary fully funded option returns, and the presentation does not fully resolve the normalization linking the sleeve percentages and monthly NAV spends. Do not multiply these table columns by the stated weights again without establishing the original convention. Bid/ask, settlement, delta selection, holiday handling and contract sizing are also missing. These gaps prevent an exact independent reproduction of the whole portfolio, despite meaningful detail about its components.

## Reported outcomes and interpretation

The appendix reports annualized return/volatility of 13.68%/11.97% for Daedalus versus 9.75%/16.96% for SPY. It gives 2008 returns of −8.62% versus −36.81%, 2017 returns of 29.88% versus 21.70%, and 2020 through August of 27.06% versus 9.68%. Trend equity lost 9.32% in that partial 2020 period, while momentum returned 23.11%, quality 21.88%, calls 8.95% and puts 4.29% in the table's conventions. The example illustrates why strategies responding to different paths can complement each other; trend did not mechanically protect every rapid decline and rebound.

The portfolio's reported worst calendar year is −8.62%, **not maximum peak-to-trough drawdown**. Quality's 2008 row is −28.14%, whereas its “Worst Year” cell says −28.00%, an internal discrepancy. No confidence intervals, turnover, cost sensitivity, independent holdout or portfolio-selection search analysis is reported. The portfolio was designed after the events it illustrates, so its attractive gross backtest is not independent validation of the Market Incentive Loop.

The authors favor balancing rapid-crash option protection, prolonged-decline trend following, and upside participation rather than assuming policy backstops make leverage safe. Their speculative policy and regulatory scenarios are possibilities, not forecasts. The actionable research lesson is to model signed hedging demand against available liquidity under multiple price and volatility scenarios, then evaluate protection across both sudden endogenous cascades and slow economic drawdowns. Neither a gamma estimate nor an ETF discount alone establishes a tradable forecast, and none removes funding or model risk.
