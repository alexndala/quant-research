# Trading Earnings in Real Time: A Guide to Pre- & Post-Market Liquidity

Kathryn Berkow, Akram Khan, and Boris Lerner, Morgan Stanley QDS, April 9, 2014. Source: [Morgan Stanley QDS 20140409 - A Guide to Pre and Post Market Liquidity.pdf](../../Finance/Morgan%20Stanley%20QDS%2020140409%20-%20A%20Guide%20to%20Pre%20and%20Post%20Market%20Liquidity.pdf). Seven-page sales/trading study. All pages, tables, charts, and qualifications read. Session/venue descriptions are historical, not present-day exchange guidance.

## Why this matters

Earnings can create meaningful trading volume outside regular hours, but that volume is concentrated in names, event times, and venues. An average extended-session profile can conceal zero-liquidity observations and rapidly changing prices. The paper measures when liquidity appears and describes the tradeoff between early information capture and execution quality; it does not supply a tested earnings-prediction strategy.

## Dataset and event definition

The statistical sample is all full-length trading days in 2013 and S&P 500 stocks. Pre-market runs 04:00–09:30 and post-market 16:00–20:00, with regular trading continuing until the actual official auction. Pre-market earnings events include releases after the previous close or in the current pre-market session. Post-market analysis associates activity with earnings releases after the close. Exact release-feed rules and time-zone corrections are not specified.

Normalize each stock-day's session share volume by its 21-day median regular-session volume between 09:30 and 16:00. This denominator is called MDV, not mean daily volume. Define $L_{it}=V_{it}^{\mathrm{session}}/\operatorname{median}_{21}(V_i^{\mathrm{regular}})$. Then average stock-day ratios within the relevant group. An aggregate ratio of all shares would give different weights. The source does not state unequivocally whether the denominator excludes the current day; a live estimator must use only information already available.

Separate exchange prints from total activity including broker-facilitated trades. One must identify execution times rather than mistake later reporting times for economic trading times. Report zero-volume frequencies alongside averages; conditioning only on traded observations would overstate availability.

## Pre-market results

About 28% of names trade on exchanges on an ordinary sampled day; total activity including broker facilitation reaches more than half. On earnings-related days, nearly half trade on exchanges, and average exchange volume is about 3.9% of typical regular-session liquidity. Broker activity contributes another roughly 1.5%. Most ordinary observations remain below 1%.

More than 90% of pre-market exchange volume occurs between 08:00 and 09:30, and more than half between 09:00 and 09:30. Earnings activity is somewhat more evenly spread. ARCA dominates, especially before 07:00; NASDAQ and additional venues become important later. Those are observations about the then-existing market structure.

The paper plots average price distances from the forthcoming opening price and regular-session VWAP, scaled by each stock's typical regular-session spread. Quoted spread and available NBBO size improve markedly as venues open around 07:00–08:00. Price differences from future benchmarks can indicate continuing price discovery, but do not measure a realizable signed profit: a trader must already know direction, execute at available prices, and bear spread and adverse-selection costs.

## Post-market results

More than 90% of names have some total post-market activity, while just over 25% trade on exchanges ordinarily. On earnings dates roughly 40% trade on exchanges, averaging 3.1% of MDV plus another 5.7% facilitated by brokers. Exchange and broker shares describe different channels; neither is immediately accessible capacity for one participant.

Approximately 47% of post-market volume arrives between 16:00 and 16:30. Volume then decays with a small late-session rise. Spreads widen and displayed size drops immediately after the close; after early adjustments, conditions are relatively stable. Prices can already have moved materially before that stabilization. On nonevent days spreads worsen around 17:00 when one of the then-active venues closes.

The report finds more liquidity in larger-cap names, less on Monday pre-market and Friday post-market, and large sector differences. Information Technology, Consumer Discretionary, and Telecommunication show high extended-session liquidity during the 2013 earnings seasons. It explicitly warns that these rankings can change.

## Examples and interpretation

The introductory table supplies selected recent 2014 events, separate from the 2013 aggregate sample. BAC's January 15 pre-market exchange volume is USD 375 million, 23.9% of MDV, compared with USD 21 million the preceding day. CMG's January 30 post-market volume is USD 215 million, 96.7% of MDV, compared with USD 0.2 million previously. These deliberately high-volume examples are not representative averages or proof of typical fill capacity.

The proposed execution response is event-specific routing and patience when quotes are sparse, with particular caution before 08:00. The authors argue against ordinary VWAP scheduling because release timing creates unstable volume profiles. That is a practical inference from descriptive data. No randomized routing comparison, expected-shortfall objective, or quantified net cost saving is estimated.

## Replication requirements and gaps

A replication needs point-in-time index membership, clean extended-session prints, exchange and broker identifiers, contemporaneous quote messages, official auction prices, regular-session VWAP, and correctly timestamped earnings releases. Calculate the session/MDV ratios, zero-volume rates, minute profiles, venue fractions, time-weighted spread/depth, and benchmark-distance curves separately for event and nonevent days. Preserve the paper's stock-day averaging rather than pooling all shares.

Missing details include quote filters, stale/crossed-market treatment, exact benchmark-distance sign/absolute convention, trade-report corrections, stock weighting in minute profiles, and statistical uncertainty. No standard errors, event-direction model, costs, or realistic order simulation are supplied. The note is best used as a framework for measuring event liquidity and testing a proposed execution policy; it does not establish a generic right time to trade every earnings release.
