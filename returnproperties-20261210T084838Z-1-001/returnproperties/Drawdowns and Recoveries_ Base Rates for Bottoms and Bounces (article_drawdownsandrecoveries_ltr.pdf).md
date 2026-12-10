# Drawdowns and Recoveries: Base Rates for Bottoms and Bounces

Michael J. Mauboussin and Dan Callahan. Counterpoint Global Insights, *Consilient Observer*, May 21, 2025. Morgan Stanley Investment Management practitioner report. [Source PDF](<../../Finance/article_drawdownsandrecoveries_ltr.pdf>). All 24 pages, endnotes and exhibits were inspected. Page references use the supplied PDF's page numbers. Corporate examples and acquisition descriptions below are as reported at publication, rather than updated assessments of those companies.

## Why this matters

A large rebound can coexist with permanent destruction of most of an investor's original capital. Conversely, a stock that ultimately becomes a great long-term investment can pass through an extremely large drawdown. The report quantifies both propositions and argues that drawdown magnitude alone is an insufficient guide to either business quality or the attractiveness of buying after a fall.

The study is especially useful for separating three questions: how far a security fell from its previous peak, how much it subsequently rose from the trough, and whether it ever regained the original peak. Those quantities have different denominators. A 95% fall followed by a 500% gain leaves the investment at only 30% of its original price. An event chart normalized at the trough can make such an experience look spectacular while hiding the unresolved loss.

Its strongest-looking returns are explicitly retrospective. The researchers know each company's eventual maximum-drawdown trough and select securities that continued to trade after it. Investors in real time do not know that a current low is the final trough. This is a descriptive base-rate and investor-experience study, not an executable buy-the-bottom strategy or an estimated causal effect of falling stock prices.

## Contribution and research architecture

The original empirical contribution is a collection of stock and mutual-fund drawdown/recovery distributions, severity-conditioned tables, event-time paths and illustrative cases. It combines proprietary FactSet/Morningstar data work with a short review of prior research. The report does not introduce a structural asset-pricing model, fit a forecasting algorithm or optimize a portfolio under drawdown constraints.

The distinction between original results and cited evidence matters. The opening discussion of approximately 28,600 US companies since 1926, with roughly 2% accounting for 90% of aggregate wealth creation, comes from Bessembinder's broader research and updated data. It is not the sample underlying the report's own approximately 6,500-company drawdown tables. Similarly, the perfect-foresight investment exercise is attributed to Wesley Gray. The report uses it to illustrate path risk, not as its own attainable backtest.

The main analyses have different universes and endpoints. Reading all tables as one unchanged panel would prevent reproduction and exaggerate comparability. The endnotes contain particularly important methodological information about sample extension into 2025 and the expected-return adjustment.

## Definitions and the accounting required for reproduction

Let $P_{i,t}$ be a consistently adjusted price for security $i$ and $H_{i,t}=\max_{s\leq t}P_{i,s}$ its previous running peak. A standard implementation of the stated price drawdown is

$
D_{i,t}=\frac{P_{i,t}}{H_{i,t}}-1,\qquad D_i^{\min}=\min_tD_{i,t}.
$

The associated maximum-drawdown episode has a prior peak date $p_i$ and trough date $\tau_i$. Peak-to-trough duration is $\tau_i-p_i$. The prior peak price is called *par*. A recovery date is the first later date at which the price reaches that prior peak, provided that date is observed. Recovery duration starts at the trough, not at the original peak. Total time underwater is the sum of the two durations.

The report's peak recovery as a percentage of par is a level ratio, $100\max_{t>\tau_i}P_{i,t}/P_{i,p_i}$. It is not the percentage return from the trough. If drawdown magnitude is $d\in[0,1)$ and a subsequent price reaches fraction $q$ of par, its trough-to-recovery wealth multiple is $q/(1-d)$ and its return is $q/(1-d)-1$. A full recovery requires a return of $d/(1-d)$; a 90% fall therefore requires +900%, not +90%.

These equations formalize the report's definitions; it does not publish executable extraction code. Exact reproduction still requires tie-breaking for repeated peaks/troughs, treatment of intraday high/low ordering, corporate-action adjustments and the first eligible observation. If daily highs and lows are used, an algorithm must avoid pairing an intraday low with a high that occurred later that same day unless event ordering is available.

Price drawdowns differ from total-return drawdowns. The report uses price changes for identifying drawdown episodes, while many recovery-return tables use total shareholder returns (TSRs). Dividends can therefore improve total-return recovery without the quoted price regaining par. Never use the dividend-reinvested wealth series to select an episode and assume that it reproduces the reported price-based episode.

## Sample, exclusions and observation dates

The broad US stock analysis covers companies listed on the New York Stock Exchange, NASDAQ and NYSE American over the period described as 1985–2024. It excludes ADRs and securities that never attained an end-of-month market value of at least \$1 million in 2024 dollars. Most importantly, companies must continue trading after their maximum drawdowns; delistings for cause or bankruptcy are excluded. The authors acknowledge that such excluded failures can have approximately 100% losses.

The sample is therefore not a complete unconditional census of all losses available to an investor at an earlier date. Eligibility depends partly on future outcomes. The threshold also means “reached the size criterion at the end of any month,” rather than “was above the threshold at every portfolio formation date.” Treating it as a point-in-time investability filter would change the design.

Exhibit 4's severity-bin counts sum to 6,582 companies. The text appropriately describes more than 6,500. There is no published security-level list, full identifier history, inflation index specification or data-extraction script. FactSet is the source for the original stock work. The observations are not restricted to year-end 2024 despite the exhibit titles: endnote 4 says Exhibits 1–6 and 11 extend through January 31, 2025, while Exhibits 7–10 and 12–13 extend through April 11, 2025. The extension allows a fuller five-year recovery window for stocks bottoming during the 2020 pandemic shock.

A stricter sample is used in the event-time quintile plots and best/worst long-run-stock comparisons. Their footnotes require stocks to trade for the entire period and exclude companies below \$1 billion at the beginning or \$250 million at the end of the maximum-drawdown episode, both in 2024 dollars. These restrictions are far larger than the \$1 million screen and create a full-period-survivor sample. One cannot transfer recovery probabilities from that sample to the broad panel without qualification.

## Overall base rates

Exhibit 1, page 3, reports a median maximum price drawdown of −85.4%, compared with a mean of −80.7%. Median peak-to-trough duration is 2.5 years and the mean is 3.9 years. Median peak recovery reaches 89.6% of par, while the mean reaches 338.5%. Approximately 54% of stocks do not regain par during observation. For recoveries that occur, reported median trough-to-par time is 2.5 years and the mean is 3.8 years.

The large gap between mean and median recovery reflects skewness: a minority of extreme successes can pull up an average while the typical security does not regain its high. The equality of the two reported median durations does not imply that every stock declines and recovers symmetrically. The recovery statistic is conditional on reaching par, whereas the decline-duration statistic covers the relevant broader set. Adding separately computed medians does not recover the median of total time underwater.

Failure to regain par by the data endpoint is an observed nonrecovery, not proof of never recovering in the indefinite future. Recent troughs have less time to recover than older ones. The report uses plain historical frequencies rather than a published censoring-adjusted survival model, so “ever” in its descriptive prose should be understood within the available follow-up.

Exhibits 2 and 3 show clustered episode start and trough dates. Peak clusters correspond to the dot-com boom, the pre-global-financial-crisis period and the 2021 rebound. Troughs cluster around the dot-com aftermath, 2009 and 2020. This dependence matters for inference: thousands of stocks do not create thousands of independent macroeconomic drawdown experiments. No cluster-robust standard errors or confidence bands accompany these frequencies.

## Severity-conditioned recovery evidence

Exhibit 4 on page 4 divides the broad sample by maximum drawdown. Selected rows show the economic pattern:

| Drawdown magnitude | Count | Mean peak-to-trough years | Median peak recovery, % of par | Observed recovery to par | Mean years to par among recoverers |
|---|---:|---:|---:|---:|---:|
| 95–100% | 1,842 | 6.7 | 16% | 16% | 8.0 |
| 90–95% | 830 | 4.3 | 65% | 37% | 5.8 |
| 85–90% | 678 | 3.7 | 78% | 42% | 4.6 |
| 80–85% | 584 | 3.2 | 100% | 49% | 4.2 |
| 75–80% | 501 | 3.1 | 122% | 54% | 3.8 |
| 65–70% | 394 | 2.3 | 134% | 67% | 3.2 |
| 50–55% | 241 | 1.4 | 150% | 77% | 2.0 |
| 0–50% | 455 | 1.0 | 146% | 80% | 1.5 |

The 95–100% bin accounts for about 28% of the 6,582 names. Larger falls generally take longer to unfold, regain par less often and take longer to recover when recovery occurs. This is a cross-sectional association conditioned on the eventual worst episode. It is not an estimate of how a stock's recovery probability changes after a newly observed incremental fall.

The apparently inconsistent 80–85% row—100% median peak recovery but only 49% regaining par—can arise from rounded displayed levels and probabilities. It should not be “corrected” by altering one entry. A data-level reproduction should examine the unrounded distribution and endpoint conventions.

The report illustrates denominator effects using a price initially at \$100. A 77.5% fall leaves \$22.50; reaching 122% of par means \$122, approximately 5.4 times the trough. A 97.5% fall leaves \$2.50; reaching only 16% of par means \$16, or 6.4 times the trough. The second has the larger bounce multiple despite leaving the original investor much worse off. Both calculations assume the low can be identified after the fact.

## Returns from the retrospectively identified trough

Exhibit 5 reports median annualized TSRs for horizons of one, three, five and ten years after the trough. In the 95–100% drawdown bin these are 294.7%, 85.0%, 54.9% and 32.6%. In the 0–50% bin they are 47.1%, 29.8%, 23.3% and 19.0%. The severe-drawdown stocks have extraordinary percentage rebounds from very small starting prices.

These are annualized returns, not cumulative gains. At horizon $h$ years the wealth multiple corresponding to annual CAGR $g$ is $(1+g)^h$. A mean or median CAGR should not be added across years. Nor can the median initial drawdown and median subsequent CAGR be combined to produce a valid median complete-path return: the relevant order statistics can come from different stocks and available-horizon samples.

Exhibit 6 adjusts returns for a market-risk proxy. Endnote 5 defines expected return as the S&P 500 return multiplied by the stock's beta. Beta is estimated in FactSet using a regression of monthly stock price returns on monthly S&P 500 price returns over the preceding sixty months. Before 1992, abnormal-return calculations use price returns for both stock and index; from 1992 onward, they use TSRs for both. The shift is due to index total-return data availability and is a material splice in the measurement method.

In schematic form, the report's adjustment is $AR_{i,t}=R_{i,t}-\widehat\beta_{i,t}R_{m,t}$. It is not a fully specified excess-return CAPM with an explicit risk-free term, nor a multi-factor alpha. The report does not completely specify whether each exhibit compounds monthly adjusted returns or subtracts annualized expected returns after aggregation, or exactly how beta is refreshed across the recovery horizon. These details should be requested or fixed transparently in a reconstruction rather than invented.

The adjusted median annualized results for the largest-drawdown bin are 233.8%, 52.3%, 25.3% and 18.9% at one, three, five and ten years. For the smallest bin they are 30.0%, 19.1%, 13.9% and 10.4%. Market adjustment attenuates, but does not remove, the retrospective bounce pattern. There are no reported inference statistics establishing that those differences survive all selection biases or constitute implementable abnormal performance.

## Event-time paths and dispersion

Exhibits 7 and 8 normalize each selected stock's trough month to 100 and align twenty-four months before and sixty months afterward. The largest and smallest maximum-drawdown quintiles have visibly different paths. The high-drawdown group rebounds sharply but its raw-return event index remains around 80% of its level two years before the trough after five recovery years. On the abnormal-return version it is around 40%. The smaller-drawdown group finishes substantially above its pre-trough value.

These event-time curves combine stocks with different calendar trough dates. They are not the wealth curve of a single calendar-time portfolio that could buy all names at one known date. The report does not supply full details of constituent weighting, rebalancing and missing-data aggregation, so an analyst should not label a guessed implementation the original exact portfolio construction.

Exhibits 9 and 10 isolate 89 stocks whose maximum drawdown lies from −75.499% to −74.500%, rounding to −75%. Every path begins at 100 at its identified low and continues for up to sixty months; lines stop on delisting. The reported median five-year TSR CAGR is 25.8%, corresponding to an ending index near 316. Median abnormal CAGR is 10.7%, with an ending index near 166. Extreme lines are far above these medians, demonstrating dispersion within a narrow severity group.

The narrow group is not the same as the full 75–80% severity bin, whose five-year median TSR is 35.2%. Distinct selection ranges and follow-up can produce different statistics. In addition, stopping acquired companies' lines changes the set of observed paths through event time; absence at sixty months must not automatically be treated as either a zero return or a failure.

## Long-run winners, losers and perfect foresight

The report cites Gray's exercise using S&P 500 constituents or a precursor from 1927–2016, selecting the fifty stocks with the best next-five-year TSRs and rebalancing every five years with capitalization weights. Despite impossible foresight and very high long-run returns, that portfolio had a 76% drawdown from August 1929 to May 1932 and five drawdowns of at least 30%. The point is that excellent terminal outcomes do not imply tolerable interim paths.

Its own Exhibit 11 selects the twenty best and twenty worst full-period TSR stocks over 1985–2024, within the stated survivor/size-screened sample. The best group has median annual TSR of 19.2%, median maximum drawdown of 72%, median decline duration of 2.9 years and median recovery duration of 4.3 years. The worst group has corresponding values of 4.4%, 96%, 8.2 years and 8.9 years among recoverers; only 35% regain par. Full-period selection uses future knowledge in both groups.

The S&P 500 comparison has 11.8% annual TSR, a 58% maximum price drawdown, 1.4 years peak to trough and 4.2 years back to par. Index diversification makes the comparison economically informative, but a capitalization-weighted evolving index is not the same object as an individual-company survivor sample. Do not infer that a typical concentrated holding can be expected to recover on the index's schedule.

Exhibits 12 and 13 instead compare the best and worst long-run TSR quintiles on aligned event paths. The raw seven-year event-path CAGRs are approximately +10.5% for the best group and −2.1% for the worst; adjusted CAGRs are +4.1% and −10.2%. Starting at the trough alone conceals much of the difference that appears when the preceding two-year loss is included.

## Mutual funds and cases

Exhibit 14 uses roughly 1,000 US-domiciled active equity funds with full-period return histories from 2000–2024, sourced from Morningstar Direct and FactSet. The top twenty have median annual return of 11.4%, median maximum drawdown of 59%, decline duration of 1.6 years and recovery time of 1.9 years. The bottom twenty have 2.0% return, a 65% drawdown, 2.6-year decline and 11.6-year median recovery time. Their median post-trough alpha is 2% in the first year and approximately zero at three, five and ten years; the top group's corresponding median alphas are 11%, 5%, 3% and 2%.

Funds are anonymous in the table. Share-class consolidation, fee treatment and the exact alpha estimator are not sufficiently documented for exact reproduction. Full-period existence also excludes liquidated or merged funds, making this a survivor comparison rather than an estimate of the average fund experience available to investors in 2000.

The two company cases illustrate why severity is not enough. NVIDIA falls approximately 90% from January 4 to October 8, 2002, a decline of 0.8 years, then takes about 4.1 years to regain par in November 2006. Foot Locker's predecessor business falls approximately 91% from July 13, 1990 to February 18, 1999, taking 8.6 years down and 13.6 years back to par in September 2012. Similar percentage losses conceal radically different business conditions and time commitments. The report interprets the first partly as an industry cycle and the second as secular deterioration in older retail formats; these are illustrative narratives rather than a statistically identified treatment contrast.

## A reproducible data ledger for the descriptive experiment

The event-selection procedure can be reconstructed as a sequence, while keeping undocumented details visible. For each eligible security, build an adjusted price history, compute running highs and drawdowns, identify the largest episode over the full observation window, and retain its peak, trough, depth and dates. Apply the report's continuation and size rules for the particular exhibit. Then search later observations for the first return to the episode's prior peak, and separately record the highest observed post-trough price relative to that peak. Store a nonrecovery indicator instead of assigning an arbitrary recovery duration.

For each one-, three-, five- and ten-year return statistic, record the number of securities with sufficient follow-up and the treatment of intervening acquisitions or other delistings. The report does not publish those horizon-specific denominators. A table with identical severity rows can nevertheless use different available observations at different horizons. A reproduction should show both the source-style result and its denominator, rather than assuming all 6,582 names contribute to every long-horizon median.

The same ledger should distinguish three prices: the peak defining par, the trough defining event month zero, and the later maximum used for peak recovery. The later maximum can occur after an intervening return to par and is not necessarily the five-year endpoint. Interchanging these quantities can produce superficially plausible but irreconcilable recovery figures. Similarly, peak-to-trough duration is measured before event zero, whereas the reported time back to par is measured afterward.

Finally, perform simple arithmetic checks before interpreting the charts: severity-bin counts should sum to the selected sample; reported percentages should reconcile within rounding; converting an annualized return to a wealth multiple should match the event-index interpretation. Use price-adjusted episodes and total-return recovery series in separate fields. These checks would catch a dividend convention accidentally changing the selected trough, a recovery percentage being treated as a return percentage, or two time intervals being added across different conditional samples.

This reconstruction remains a descriptive full-history procedure. Retaining future troughs and future survival is appropriate for matching the report but inappropriate for claiming a live trading strategy. A prospective test would need a different, date-by-date selection ledger, so its results should be reported as a new experiment rather than a corrected version of these historical base rates.

## Qualitative framework and replication boundary

Pages 17–18 suggest examining cyclical versus secular problems, basic unit economics, lumpiness of investment, financial strength, capital access and management's response. A cited HOLT turnaround exercise defines deterioration as two years below the cost of capital after two years above it, and sustained recovery as three subsequent years above the cost of capital. Among nearly 1,200 technology/retail companies, only 29% have sustained turnarounds and nearly half no turnaround. This supports caution but is distinct from the stock drawdown sample and is not a fitted predictor in this report.

The distinction between solvency and liquidity matters for a rebound thesis: a business with positive long-run asset value can fail before that value is realized if short-term funding disappears. Unit economics can also distinguish recoverable overexpansion from an unviable underlying offering. The source gives no numerical decision threshold or validated scoring system combining these considerations, so translating them into a signal would require new research.

A faithful reproduction needs separate sample ledgers for each exhibit, the intraday adjusted-price method, delisting reasons, historical size/inflation screens, observation endpoints, dividend series, recovery censoring and beta estimation. A prospective extension would define entries using only information available at each date, include failures, impose an execution delay, and evaluate net returns with genuinely held-out periods. Those extensions are necessary to test tradability; none is supplied by the retrospective charts.

The defensible takeaway is that recovery experience is highly skewed and conditional, and that large drawdowns are compatible with both eventual excellence and enduring impairment. The report supplies useful historical benchmarks and denominator discipline. It supplies no reliable way to recognize the ultimate bottom in real time, and its own selection rules prevent interpreting the headline rebound returns as an unconditional investment premium.
