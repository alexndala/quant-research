# The implications of passive investing for securities markets

Vladyslav Sushko and Grant Turner, BIS Quarterly Review, March 2018, pp. 113–131. [Source PDF](<../../Finance/PassiveInvesting_SushkoTurner_2018.pdf>). This note covers the supplied 19-page special feature, including both boxes and the regression tables. References use printed pages. All market shares and observations describe the historical study period, not present-day market structure.

## Why this matters

The paper distinguishes the investment mandate from the behavior of the investor using it. A passively managed fund can serve a long-horizon saver or an intraday trader. Moreover, ETF secondary-market turnover, ETF creation/redemption flows, and mutual-fund investor flows are different quantities with different connections to underlying securities. Collapsing these into a single “passive flow” variable can misidentify the mechanism transmitting stress.

The contribution is a conceptual synthesis supported by three descriptive empirical exercises: S&P 500 additions, corporate-bond index weights, and bond-fund flows/trading versus index returns. The strongest conclusion is differentiation, not that passive investing is universally destabilizing. Index mutual funds had relatively stable balances in the stress episodes examined; active mutual funds had persistent outflows; ETFs had more volatile flows but an indirect price-transmission channel through arbitrage. None of these exercises establishes a universal causal effect of passive assets on market stability.

## Measurement and the relevant denominators

As of June 2017, the authors estimate passive funds at approximately \$8 trillion, 20% of global investment-fund assets versus 8% a decade earlier. ETFs represented over 40% of passive assets, compared with approximately 30% in 2007. US passive equity funds exceeded \$4 trillion and represented 43% of **US equity-fund assets**. This is not 43% of the stock market.

Table 1 estimates passive fund holdings relative to outstanding market capitalization, using end-June observations:

| Market | 2007 | 2017 |
|---|---:|---:|
| European equities | 2.3% | 3.3% |
| Japanese equities | 2.0% | 5.5% |
| US equities | 6.0% | 14.7% |
| Emerging-market equities | 1.2% | 2.3% |
| European bonds | 1.0% | 0.9% |
| US bonds | 1.2% | 4.5% |

The numerator comes from Lipper fund data; equity denominators use Bloomberg capitalization indices and bond denominators the specified Bloomberg Barclays aggregate/high-yield indices. Other institutional holdings remain outside the fund numerator. Closet indexing and internally managed passive pensions or insurance portfolios imply that explicit passive-fund assets are an incomplete measure of index-sensitive ownership. Smart-beta construction further blurs a binary classification. Approximately 2% of ETF assets were actively managed in the authors' sample; for convenience the feature treats all ETFs as passive. That study-specific convention should not be generalized to every ETF.

A cap-weighted portfolio's weights drift with prices without requiring a trade. Index changes and investor subscriptions/redemptions create trading needs. This distinction prevents a common mistake: price appreciation does not itself force a no-flow cap-weighted portfolio to buy the winner again. Whether passive ownership stabilizes or destabilizes prices therefore depends heavily on investors' flows and on intermediaries' responses.

## The economic arguments and their limits

The authors review market-efficiency and arithmetic-of-active-management arguments for low-cost indexing. In an exhaustive, consistently defined market portfolio, active investors' aggregate gross performance cannot all exceed the market; costs then lower their aggregate net result. This accounting logic does not rule out skilled individuals, and benchmark changes or predictable index trading can create opportunities for informed traders. Agency problems also matter: selecting a manager requires information about skill and incentives, whereas indexing reduces discretion over security selection.

The paper reports European active-fund benchmark outperformance falling from 35% over 2011–12 to 8% over 2011–16. This is a change in the measurement horizon, not a statement that the same 35% cohort mechanically decayed to an 8% conditional survival rate. Figures compare fees and benchmark-relative outcomes without offering a new fund-selection algorithm. Since 2010, roughly 70% of cumulative passive inflows went to the three largest managers, supporting economies of scale and fee compression but also increasing provider concentration.

At the security level, basket trading may increase comovement and reduce incentives to acquire firm-specific information. Yet greater anomalies can raise the reward to informed active trading and produce an offsetting equilibrium response. Increased comovement can also reflect faster incorporation of common information rather than noise. The feature presents these alternatives explicitly; it does not identify a passive-ownership threshold at which price discovery fails.

For issuers, market-value-weighted debt indices direct more investment toward large debt issuers. Downgrades can trigger mechanical removal from investment-grade benchmarks. Equity-country reclassification can similarly redirect capital across countries. The source cites around \$2 billion of Israeli equity outflows when MSCI reclassified Israel in 2010, but this is cited evidence, not a new event study in the feature. Index development can also deepen markets and lower issuance costs. Passive investors' inability to exit one issuer while tracking an index does not eliminate governance through voting or engagement.

## S&P 500 additions: event-study reconstruction

Graph 3, printed p. 120, uses 462 stocks joining the S&P 500 from January 2000 through September 2017. It excludes stocks subject to mergers/acquisitions, those with poor data availability, and those leaving within 30 days after inclusion. Event time zero is the inclusion date. Correlations of daily stock returns with the S&P 500 compare trading days −200 through −1 with +1 through +200. The reported average correlation rises from 0.45 to 0.52, a 0.07 absolute increase, not a seven-percentage-point return.

The same figure shows daily trading volume normalized to one at event day −200 and a bid/ask spread expressed as a percentage of midpoint. Volume jumps near inclusion and stays higher; spreads narrow from the pre-inclusion range toward roughly 0.10% in the plotted post period. These are chart-level observations, not a published regression coefficient with a reported standard error. Bloomberg and Thomson Reuters Eikon are the data sources.

To reconstruct the intended calculation, build each stock's event window, compute return correlations separately on the two 200-day sides, normalize volumes at the stated baseline, and align spread observations by inclusion date. The feature does not give a downloadable security list, a detailed missing-data cutoff, every aggregation convention, or inference for the plotted differences. Corporate-action treatment and survivorship around subsequent exits must be resolved from the underlying data.

This is not a matched-control or randomized inclusion design. Index eligibility, size, liquidity and publicity can change around inclusion. Active benchmarkers also trade index events. Consequently the graph establishes a before/after association, not that passive demand alone causes every change. Increased liquidity alongside increased correlation also makes it inappropriate to equate every measured index effect with poorer market quality.

## Corporate leverage and bond-index representation

Box A, p. 122, examines the Bank of America Merrill Lynch Global Broad Market Corporate Index as of March 27, 2017. It matches 1,341 of 1,938 issuers to first-quarter 2017 balance sheets. For matched issuer $i$, define

$
w_i=\frac{\sum_{b\in i}P_bQ_b}{\sum_{j\in\mathcal M}\sum_{b\in j}P_bQ_b},
$

where $\mathcal M$ is the matched issuer set. Missing-data issuers are excluded from the weight denominator as well as from regressions. Bond debt is proxied by total debt minus commercial paper and bank debt. Missing firms could have systematically different leverage, an acknowledged selection limitation.

The cross-sectional regressions include a constant and log bond price control. Table A reports:

| Specification | Main slope(s), standard errors | Observations | $R^2$ |
|---|---|---:|---:|
| Total debt/assets | 0.026 (0.012), significant at 5% | 1,341 | 0.003 |
| Bond debt/assets | 0.042 (0.013), significant at 1% | 1,341 | 0.008 |
| Log total debt | 0.029 (0.001), significant at 1% | 1,358 | 0.425 |
| Log debt plus log assets | 0.025 (0.003); 0.005 (0.003), respectively 1% and 5% significance | 1,338 | 0.425 |

Sample sizes differ across specifications; do not silently force all columns onto the initial 1,341 matches. Log-price coefficients are not marked significant. The authors also report qualitatively similar regressions using log weight because weights are nonnormal, but do not display their coefficients. They do not identify the covariance estimator behind the parenthesized standard errors.

One numerical interpretation in the prose needs care. It says a 1% increase in debt produces a 0.025 percentage-point weight increase, and a 1% asset increase produces 0.005 percentage point. For a standard level-on-natural-log regression, a 1% input change instead multiplies the displayed coefficient by $\log(1.01)\approx0.00995$. Thus the predicted change is $0.025\log(1.01)$ **in the table's dependent-variable units**. If weights are fractions, that is approximately 0.0249 percentage point, consistent with the prose; if weights are already in percent units, it is approximately 0.000249 percentage point. The table does not explicitly label its weight scaling. Preserve this convention before converting units; the robust comparison is that the displayed debt coefficient is five times the asset coefficient, while the prose calls it about four times. These are associations conditional on the model, not causal effects of new borrowing on passive demand.

## Stress-flow comparison: design and findings

Graph 4 uses EPFR weekly net flows, shown both in dollars and as a percentage of assets. It examines three episodes: May–June 2013's taper tantrum for bond funds; August–September 2015 equity turbulence for equity funds; and November–December 2016 post-US-election turbulence for bond and emerging-equity funds. Advanced-economy government bonds are separated from emerging-market, corporate and high-yield bonds. Passive mutual funds are omitted where their asset base is too small.

The recurring patterns are relatively low flow volatility for passive mutual funds, larger relative positive and negative flows for ETFs, and the most persistent outflows for active mutual funds. The authors interpret index-mutual-fund investors as relatively stable during these episodes. Dollar and percentage scales must remain distinct: active funds' large absolute outflows partly reflect their larger asset base. ETF flows can offset over successive weeks even when their weekly variation is large.

These comparisons are descriptive. The article gives no universal flow-volatility coefficient, investor-level matching, randomized vehicle assignment or formal decomposition into selection versus vehicle effects. Long-horizon institutions and tactical traders can choose different vehicles. Hence “passive mutual funds were stable in these episodes” does not mean passive management causally makes every owner stable, nor that future stress must look the same.

## Bond flows versus prices: exact regression objects

Table 2, p. 128, focuses on funds benchmarked to the Barclays US Aggregate Bond Index, including float-adjusted variants for passive mutual funds. The index is described as about 8,200 securities worth \$20 trillion. The monthly sample is February 2003–November 2017 and includes 12 ETFs, 21 closed-end funds, 465 active mutual funds and 19 passive open-end mutual funds.

First estimate the index's log return on an intercept, change in the ten-minus-two-year term spread, log MOVE index, and Citigroup Economic Surprise Index. Let $u_t$ be the residual. “Abnormal” means unexplained by **these controls**, not necessarily mispricing. The first reported second-stage specification is

$
u_t=a+b_E\frac{F^E_t}{MC_t}+b_P\frac{F^P_t}{MC_t}+b_A\frac{F^A_t}{MC_t}+e_t,
$

where $F$ denotes net flows by vehicle group and $MC$ index market capitalization. Results are ETF −12.455 (21.518), passive mutual fund −17.102 (15.684), active mutual fund 7.402 (2.353), and constant −0.001 (0.001), with 177 observations and $R^2=0.055$. Only the active-flow coefficient is significant, at the reported 1% level. Its approximate coefficient/standard-error ratio is 3.15. The nonsignificant passive coefficients do not prove their true effects are zero.

The second specification uses **absolute** abnormal return and secondary-market turnover changes:

$
|u_t|=c+d_E\,\%\Delta V^E_t+d_C\,\%\Delta V^C_t+v_t.
$

The ETF coefficient is 0.004 (0.001), significant at 5%; the CEF coefficient is −0.002 (0.002), not significant; the constant is 0.006, with displayed standard error rounded to 0.000. There are 169 observations and $R^2=0.036$. Percent changes versus fractional changes must follow the original data scaling before interpreting magnitude. A standard error rounded to zero is not literally zero uncertainty. The printed significance marks should be retained rather than reverse-engineered from heavily rounded values.

This is a contemporaneous association between ETF volume variation and unexplained return magnitude, not a directional return forecast. Low explanatory power, common responses to shocks and reverse causality limit causal interpretation. The feature supplies neither an instrument nor a lagged identification design. It also does not give complete fund identifiers, raw series, transformation conventions for zero volumes, missing-observation treatment or standard-error estimator. Those are unresolved reproduction inputs, not details that can safely be invented.

## Why ETF flow is not ETF turnover

Box B distinguishes two markets. Investors trade ETF shares among themselves in the secondary market. Authorized participants can create/redeem units directly with the sponsor, often exchanging securities baskets. A secondary-market sale need not cause an immediate basket sale. APs can warehouse received securities or use inventory; arbitrage can transmit price pressure before a creation/redemption occurs. The study's Graph 5 shows that creation/redemption days are relatively infrequent compared with continuous ETF trading.

By contrast, open-end mutual-fund redemptions transact with the fund at NAV, with sales of underlying assets needed after accounting for available cash and offsetting inflows. The paper notes that cash hoarding and first-mover incentives can amplify redemptions rather than merely absorb them. These mechanisms are especially relevant for less liquid bonds. The comparison is institutional, not a statement that ETF arbitrage is frictionless or that every ETF uses identical in-kind settlement.

## Implications and boundaries

The paper supports monitoring index-sensitive ownership, investor-flow persistence and secondary-market arbitrage separately. Index additions may improve liquidity while increasing common movement; bond-index weighting can favor indebted issuers; active mutual-fund redemptions can be an important crisis channel. An ETF's primary flows alone can miss its price transmission through secondary trading.

The evidence is historical and descriptive, with modest regression fit and incomplete data-release detail. It cannot establish an optimal active/passive market share, a guaranteed destabilization threshold, or a profitable strategy exploiting index flows. The central research lesson is to define the vehicle, investor behavior and transmission variable before estimating an effect. The strongest replication would preserve the event windows, matched-issuer denominator and two-stage residual construction above while explicitly documenting the inputs the feature leaves unspecified.
