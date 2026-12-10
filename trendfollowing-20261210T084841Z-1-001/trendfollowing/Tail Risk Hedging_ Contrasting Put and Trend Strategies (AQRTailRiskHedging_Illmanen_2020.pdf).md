# Tail Risk Hedging: Contrasting Put and Trend Strategies

Antti Ilmanen, Ashwin Thapar, Harsha Tummala, and Daniel Villalon, AQR, July 2020. Source: [AQRTailRiskHedging_Illmanen_2020.pdf](../../Finance/AQRTailRiskHedging_Illmanen_2020.pdf). All sixteen pages were inspected, including footnotes, exhibits, references, strategy descriptions, and hypothetical-performance disclosures. This is a practitioner synthesis with historical backtests, not a prospective experiment or a fully specified allocation model.

## Why this matters

Two strategies can both make money during equity crashes while imposing very different costs between crashes. A continuously renewed put program pays an insurance premium for a relatively direct contractual payoff. A diversified trend strategy seeks return from price persistence and can acquire defensive positions during a developing crisis, but has no contractual floor and can fail at a sudden reversal. Choosing between them requires distinguishing average cost, crisis reliability, payoff magnitude, basis risk, and the investor's ability to maintain the program.

The authors favor trend primarily because of its historical return advantage and the difficulty of sustaining long-put losses over many quiet years. Their evidence is stronger for the specified historical comparison than for a universal conclusion that trend dominates every option-based hedge. The report explicitly acknowledges active option-management possibilities, sharp-turn risk for trend, and differences between standalone returns and the performance of a protected portfolio.

The useful contribution is a structured comparison of direct and indirect protection, with equalized headline risk and separate fast/slow event analysis. The timing and normalization details matter at least as much as the labels “put” and “trend.” A result about passive rolling monthly puts does not identify the performance of every bespoke tail-hedging mandate.

## Baseline put strategy

The Put backtest buys a one-month index put approximately 5% out of the money at mid-month, holds it to expiry, and initiates a new 5% OTM one-month put. It uses S&P 500 options from 1996 and S&P 100 options before then because earlier S&P 500 option data are limited. The principal comparison runs January 2, 1985–March 31, 2020.

The return denominator is underlying index NAV or index notional at initiation, not the premium invested in the option. In schematic accounting, holding one index unit of put exposure over a roll period generates premium-and-mark-to-market P&L divided by the corresponding initial index value. At expiry the option payoff is $(K-S_T)^+$. The strategy must account for the initial premium, intervening marks if reporting daily returns, expiration settlement, and purchase of the replacement put. Those cash flows should not be confused with a premium-return series that can display far larger percentage gains on a small outlay.

For the headline comparison, the put series is multiplied by about 1.67 to move its full-sample volatility from approximately 6% to 10%. That scalar is determined using the completed historical sample. It provides an ex post risk-normalized comparison; it is not described as a real-time volatility-targeting rule available in 1985. A deployable normalization would require a separately specified estimation history, lag, and leverage policy.

Put results exclude trading costs and investment-management fees. They are excess-of-cash or self-financed returns, with the paper using three-month US LIBOR as the cash reference where applicable. A 10%-volatility put-return series is therefore not a promise that a ten-percent premium allocation provides the displayed wealth protection.

Exact roll dates, strike-selection tie rules, option bid/ask filtering, treatment of missing quotes, settlement conventions, collateral accounting, and historical cash-rate alignment are not specified sufficiently to reproduce every daily observation. The pre-1996 switch of option underlying is also a substantive sample splice. A replication should retain it explicitly rather than silently substitute one uniform modern option database.

## Trend construction and what remains unspecified

The Appendix defines Trend as an equal-weighted combination of one-, three-, and twelve-month trend strategies across 67 markets: 29 commodities, eleven equity indexes, fifteen bond markets, and twelve currency pairs. Rising markets are held long and falling markets short. Asset exposures are scaled to equal volatility using a rolling 36-month volatility estimate. The overall strategy targets long-term volatility of 10%, without guaranteeing that realized short-period volatility stays at that level.

Futures returns are used when available. Before a futures history exists, the source uses cash-index returns financed at local short rates. This requires historical contract availability, financing, and market-entry conventions; the aggregate count does not establish that all 67 markets are present on every date.

A schematic reconstruction is to calculate each market's return sign at the three lookbacks, average those directional signals, and divide by the market's lagged volatility before applying a portfolio normalization. That captures the stated architecture, but the paper delegates implementation detail to Hurst, Ooi, and Pedersen (2017). It does not specify every signal observation frequency, rebalance schedule, futures-roll rule, risk estimator formula, portfolio covariance adjustment, or missing-history treatment here. Those should be marked as unresolved inputs rather than filled with invented defaults and presented as the original implementation.

Trend includes estimated trading costs but excludes management fees. Put excludes both. This asymmetry does not explain the report's favorable result for Trend by giving Trend a cost advantage in the accounting; if anything, including comparable put trading costs would further reduce its reported return. Nevertheless, the two gross-of-fee series are hypothetical strategies, not returns available to an investor without implementation and advisory costs.

The diversification across asset classes is essential. This is not a comparison between index puts and trend-following on the S&P 500 alone. During early 2020, the authors report that equity trend positions lost money while other asset classes generated an overall positive result. Equity-crash protection can therefore come from rate, currency, and commodity positions as well as a short equity stance.

## Headline performance and units

Exhibit 1 reports the following full-sample statistics for the risk-scaled comparison:

| Statistic | Trend | Put |
|---|---:|---:|
| Geometric average return | 8.7% | −6.4% |
| Sharpe ratio | 0.84 | −0.61 |
| 5% CVaR | −5.7% | −5.5% |
| Maximum drawdown | −35% | −92% |
| Skewness | 0.1 | 3.5 |
| Equity correlation | −0.08 | −0.64 |

The geometric averages and Sharpe figures summarize the displayed long history. CVaR is reported as a negative return in the strategy's own worst five-percent observations, rather than as a positive loss number. The source does not fully specify the observation horizon and estimator for every summary statistic, so do not casually relabel the CVaR entries as annual losses. Maximum drawdown is path-based and cannot be inferred from volatility alone.

Positive put skewness and strongly negative equity correlation coexist with a negative long-run standalone return. This is economically coherent: insurance can be valuable precisely because it pays in adverse states, while costing money over the full sample. The drawdown of the put program also illustrates why comparing only a crisis payoff with one option premium can omit the cumulative financing of repeated expirations.

The return advantage does not alone prove portfolio dominance. The report intentionally leaves combined portfolio results to cited research. It supplies no common expected-utility function, binding wealth-floor constraint, optimal hedge allocation, or complete equity-plus-hedge rebalancing policy. Different investor objectives can rationally prefer different cost–protection tradeoffs.

## Alternative put specifications

Exhibit 2 starts February 1, 1996 and ends March 31, 2020. It compares one-month puts 5%, 10%, and 20% OTM; one-year puts 10% and 20% OTM; and delta-hedged 5% OTM one-month puts. One-month puts roll monthly. One-year puts are bought each June or December and rolled after six months into a fresh one-year contract, maintaining longer-dated exposure rather than holding every annual contract to expiry.

Delta hedges use Black–Scholes deltas and option implied volatilities. This version reduces the direct directional exposure while retaining sensitivity to option pricing and realized volatility. The paper does not give a complete hedge-frequency and transaction-cost ledger, so a reader cannot infer an executable delta-hedged return merely from the option series.

All displayed passive put variants have negative cumulative performance over this history. Unscaled equity correlations are approximately −0.65, −0.49, and −0.31 for the three one-month strikes; −0.90 and −0.84 for the annual maturities; and −0.26 for the delta-hedged version. Lower cumulative loss in a deeper or longer-dated option program is partly accompanied by lower risk and different exposure. It is not evidence that the less negative plotted line gives equally strong protection at the same notional or capital budget.

The authors state that other variants, including different roll choices and long straddles, also failed to earn positive long-run returns, but do not provide a complete numerical table for all such tests. Broader international evidence is cited rather than reproduced as a new multi-country experiment. These are supporting claims with delegated details, not additional fully documented replications in this report.

## Crisis event design and reported hit rates

Exhibit 3 separates eight large peak-to-trough equity drawdowns, lasting roughly two to thirty months, from the ten worst individual equity months over the main sample. The drawdown episodes include November 2007–February 2009, April 2000–September 2002, September–November 1987, January–March 2020, September 1989–October 1990, May–September 2011, July–August 1998, and October–December 2018.

Put is positive in seven of the eight broader episodes and all ten worst months. Trend is positive in six of the eight broader episodes and nine of the ten worst months, with October 1987 the prominent monthly failure. Put has stronger average performance in the fast-event comparison; performance is more similar across the selected longer drawdowns. The bars are descriptive event returns, not estimated conditional expectations with confidence intervals.

The ten worst months are October 1987, October 2008, August 1998, March 2020, September 2002, February 2009, August 1990, February 2001, December 2018, and September 2008. Several belong to the same broader crises, so they are not ten independent economic experiments. The peak-to-trough episode definition is also retrospective. It is useful for evaluating realized protection, not a timestamped rule for knowing when to initiate or monetize a hedge.

The authors observe that none of these worst months is the first month of its broader drawdown episode. This can help explain why trend often had time to turn defensive. Half occur at the end of an episode, which they link conjecturally to supportive central-bank responses. Neither observation estimates a causal policy effect or guarantees that a future gap will be preceded by a usable warning trend.

Simpler twelve-month-only trend signals and live CTA/trend indexes are described as having almost comparable tail results, but their detailed tables are available on request rather than included. That is a robustness indication, not a fully specified independent validation supplied with the PDF. October 1987 remains a meaningful counterexample to assuming that trend is equivalent to already-owned crash insurance.

## Economic mechanisms and reliability

Long puts are exposed to bad-state insurance demand. Investors may accept low or negative expected returns because the payoff arrives when marginal wealth is especially valuable. Equity beta, volatility, skewness, and jump-risk premia can all contribute. Implied volatility exceeding subsequent realized volatility is consistent with insurance pricing, but decomposing it into rational risk compensation and biased expectations is model-dependent.

The authors argue that the 35-year history includes enough substantial crises to make the negative-cost evidence persuasive. They acknowledge the alternative explanation that rare unobserved disasters could matter. A long sample containing several crises weakens a simple “nothing bad happened” objection, but cannot establish a distribution-free expectation for arbitrarily rare events. No formal rare-event confidence interval resolves that question here.

Trend's mechanism is different: delayed adjustment and persistent price moves can reward a directional rule. Defensive exposures develop after price information changes, producing a broad straddle-like pattern over sufficiently persistent moves. Sudden direction changes and reversals are the central vulnerability. A positive historical return and favorable crisis behavior do not prove that both attributes will persist as the strategy becomes crowded or market dynamics change.

An index put only offers its specified payoff on its own underlying at its expiry. Repeatedly rolling OTM strikes can leave a slow cumulative bear market poorly protected if each individual interval fails to cross the current strike. Option maturity and path alignment therefore matter. A foreign-equity, small-value, or otherwise mismatched portfolio can also suffer more than the hedged index. Trend has even less explicit asset-to-liability matching and can have substantial multi-asset basis risk.

Counterparty performance, collateral, clearing, and access to monetization matter during the same stress states in which protection is needed. The report discusses those risks qualitatively rather than specifying a collateralized implementation or measuring default losses. A contractual payoff is more direct than a dynamic rule, but that does not make every practical hedge a guaranteed wealth floor.

## Convexity, capital budget, and active management

A small allocation needs an exceptionally large return to offset a large loss on the rest of a portfolio. For an initial hedge fraction $h$, equity loss $\ell$, and hedge return $R_H$, a one-period unchanged-weight terminal comparison is

$
R_{portfolio}=-(1-h)\ell+hR_H.
$

Zero loss requires $R_H=(1-h)\ell/h$. With $h=0.03$ and $\ell=0.25$, the exact required hedge return is about 808.3%, a terminal wealth multiple of approximately 9.08. The source's illustrative 805% is a rounded version of this scale calculation. Return on the premium paid at a particular moment can be much larger than return on the investor's full annual hedge budget, so the denominator must accompany any “tenbagger” claim.

Deep OTM options can deliver such extreme convexity in selected states, but usually expire without payoff. Moving further OTM lowers the initial premium and the protection floor; it does not provide the same insurance more cheaply. Spreads, strike ladders, and maturity diversification change both cost and the state-contingent payout. The baseline comparison cannot rank all such designs without a defined liability or loss function.

The report discusses active monetization, maturity extension, conversion to spreads, and rotation across markets as possible improvements. It does not test a reproducible set of those rules or establish active manager alpha. Selling a valuable put after a crash and replacing it with a cheaper OTM put changes subsequent protection. A constant premium budget likewise changes insured notional as option prices move. These are economically different policies, not bookkeeping adjustments preserving identical coverage.

The CBOE Eurekahedge Tail Risk Index is described as an equal-weighted index of eight funds, with returns beginning in January 2008 but index creation in August 2015. The report cites around −2% annual return over its available history and about −8% in the bullish 2010s. Pre-creation history can contain backfill and selection effects. The index is not a clean prospective test of manager selection, and its constituent diversity need not match the passive put benchmark.

## Persistence, combined portfolios, and missing evidence

An investor can abandon a costly insurance program before the event that would have rewarded it. The authors emphasize that decade-long losses make this particularly plausible for Put, and acknowledge disappointing trend returns in the 2010s as well. They do not estimate investor cash flows, abandonment probabilities, or money-weighted performance. Their patience argument is a behavioral implementation hypothesis supported by the payoff profile, rather than a measured causal result.

One proposed response is to judge the hedge jointly with a larger equity allocation that it permits. Another is to monetize crisis gains to fund spending or rebalance into depressed assets. Both require a complete combined-portfolio policy. The source supplies no unique rule for increasing equity risk, monetizing protection, or rebalancing after a crash, so those possibilities should not be treated as demonstrated improvements to compound wealth in this paper.

The relevant investment question is therefore not simply which standalone line has the highest Sharpe. A liability-matched wealth floor, avoidance of forced sales, long-run geometric growth, and a low probability of abandoning the policy are different objectives. An insurance program can be worthwhile despite a negative standalone return; an indirect hedge with a positive mean can still fail a binding short-horizon cash need.

For reproduction, retain the notional denominator, the 1.67 ex post put scaling, the cost asymmetry, the option-data splice, all trend lookbacks and market histories, and the retrospective event definitions. Obtain the underlying data and cited detailed trend methodology before claiming exact daily replication. Test prospective costs and gap/reversal scenarios separately from reproducing the reported historical charts.

The supported finding is that this passive put program was costly and this diversified trend backtest combined stronger historical standalone returns with protection in many selected equity crises. Put retained an advantage in directness and extreme fast-move convexity. The authors' preference for trend is a conditional research conclusion about those tradeoffs, not proof that one hedge is best for every investor or every future tail event.
