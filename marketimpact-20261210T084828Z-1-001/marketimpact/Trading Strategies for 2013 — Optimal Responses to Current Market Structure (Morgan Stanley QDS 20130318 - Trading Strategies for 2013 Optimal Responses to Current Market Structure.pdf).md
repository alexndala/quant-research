# Trading Strategies for 2013 — Optimal Responses to Current Market Structure

Charles Crow and Simon Emrich, Morgan Stanley Quantitative and Derivative Strategies, *Quant Times*, March 18, 2013. Source: [Morgan Stanley QDS 20130318 - Trading Strategies for 2013 Optimal Responses to Current Market Structure.pdf](<../../Finance/Morgan Stanley QDS 20130318 - Trading Strategies for 2013 Optimal Responses to Current Market Structure.pdf>), 11 pages, all read. The trade-persistence, strategy, and half-hour exhibits on pages 5–7, 9, and 10 were inspected visually. This is a sales/trading communication, not a Research Department publication. Its recommendations are historical hypotheses about execution, not present-day instructions.

## Why this matters

Repeated small child orders can reveal a persistent parent order even when each individual trade looks innocuous. At the same time, a passive fill can be costly if the short-horizon return process has shifted from reversal to continuation. The report links those two observations to a recommendation for fewer, larger, opportunistic lit-market executions, alongside careful sourcing of natural counterparties.

The distinctive empirical contribution is a combination of trade-sign persistence, intraday return-reversal diagnostics, and half-hour calendar patterns. It does not identify traders directly, reconstruct proprietary execution algorithms, or demonstrate a costed implementation advantage for a specific child-order policy.

## Historical market measurements

The report compares share and dollar volume for Russell 3000 constituents from 2005 onward. Share volume in 2012 is 13.4% below 2011, whereas dollar volume is described as roughly stable because average prices are higher. Thus fewer traded shares do not automatically imply an equivalent decline in capital changing hands. The series lacks a full point-in-time membership, trade-filtering, and corporate-action specification.

Closing-auction share for the Russell universe, smoothed over 60 days, rises to about 5% from an average around 4% over 2009–2011. The corresponding then-current S&P 500 figure is 4.6%. The last hour of continuous SPX-stock trading rises from roughly 20% of daily volume in 2006 to about 25%, mostly at midday's expense. The auction change is described as more recent than the earlier continuous-session shift.

ETF share of equity dollar volume falls from nearly 30% around August 2011 to approximately 18% in early 2013. The authors interpret this alongside their index-related trading metric as less basket-driven trading and lower perceived macro risk. ETF turnover and latent basket activity are not identical measures, and no causal test isolates investor motive from the accompanying market changes.

## Three stages of the trading day

Using 2012 spread, available size, dispersion, turnover, correlation, and index-related trading profiles, the source defines price discovery from 09:30–10:00, institutional rebalancing from 10:00–15:30, and index-related trading from 15:30–16:00. These are interpreted dominant activities, not a complete partition in which other trading disappears.

Exhibit 4 rescales each metric to lie between zero and one. The overlay therefore compares timing and shape, not common units or the economic size of different risks. It does not report the full aggregation method behind every line. The index-related measure is labeled by an R-squared scale elsewhere and refers to an earlier paper for its construction; an R-squared should not automatically be called the fraction of actual identified index orders.

The practical distinction is that volume is backloaded but much intraday price adjustment occurs near the open, when spreads are wider. A schedule optimized only to average traded volume can miss that timing difference. The report does not solve a time-varying impact/alpha optimization or supply calibrated coefficients for doing so.

## Trade-sign persistence estimator

For consolidated trades in SPX constituents, classify a trade above prevailing NBBO midpoint as a buy and below midpoint as a sell. A midpoint trade inherits the preceding trade's sign. Let $q_j\in\{-1,+1\}$ denote the resulting direction in event time. For lags $n=1,\ldots,100$, the displayed statistic is

$
p_n=\frac1{M_n}\sum_j1_{\{q_{j+n}=q_j\}}.
$

The source finds high short-lag persistence and values still above one-half beyond 20 trades. Exhibit 8's first-lag value is approximately 77%, declining toward roughly 50–51% at long lags. These are approximate chart readings, not tabulated exact estimates. The authors call the remaining persistence statistically significant but provide no test statistic, uncertainty band, or multiple-lag adjustment.

A neutral baseline is one-half only with balanced independent signs. If the buy probability is $\pi$, independent signs match with probability $\pi^2+(1-\pi)^2$. With mean sign $m=E[q]$, a stationary sign autocorrelation can be reconstructed from the same-direction probability as $[2p_n-1-m^2]/(1-m^2)$. That correction is an implementation qualification, not an estimator reported by the source.

The midpoint carry-forward rule itself can create apparent persistence, especially if many trades occur exactly at the midpoint. Fragmented reports of one market order can likewise produce several same-sign prints. The authors recognize the latter explanation for small lags, but the source does not report trade grouping or a sensitivity check to the midpoint convention. Quote/trade synchronization, stale quotes, locked markets, auction prints, venue filtering, and overnight lag treatment are also unspecified.

Exhibit 9 groups persistence by five-minute time bins. It is lower near the open, stabilizes by about 10:30, and increases late in the day. Event-time lags should not be confused with fixed clock-time lags: 100 trades can represent very different durations across stocks and sessions. How observations are weighted across stocks and days must be recovered for an exact reproduction.

## Reversal strategies as liquidity diagnostics

The report distinguishes front-loaded liquidity provision, akin to posting limit orders and managing the resulting inventory, from back-loaded provision that first anticipates persistent demand and later exits into it. It labels them mean-reversion and momentum strategies respectively. These are economic interpretations; empirical return autocorrelation does not uniquely identify a particular trader type.

Exhibits 10–11 compare intraday mean-reversion strategies with lookback/holding horizons from one to sixty minutes over 2006–2012, with a separate post-2010 view. Most of the strong long-run gross reversal profits accrue before or around 2009. Since 2011, intermediate short horizons perform poorly, while the one- and two-minute variants recover later. Longer horizons do not all move together; the ten-minute line behaves differently from several three-to-five-minute lines in the later panels.

Crucial strategy details are missing: whether signals use returns relative to the market or cross-sectional ranks, position normalization, universe eligibility, overlapping positions, execution at mid versus bid/ask, capital denominator, rebalance timing, and corporate-action treatment. Large plotted cumulative percentages therefore cannot be interpreted as returns on a defined funded portfolio. The disclosures exclude transaction costs. These charts are useful qualitative diagnostics but are not enough to implement the paper's proprietary strategy or compare net Sharpe ratios.

## Time-of-day and half-hour findings

Exhibit 12 decomposes cumulative average reversal returns within each trading day, separately by year. The source highlights an early-session change by 2009 and the disappearance of much later-session reversal profitability around 2011. In 2012, late-day gains account for much of the positive one- and two-minute strategies. The 2013 panel ends March 8 and is a much shorter subsample than the complete prior years.

Exhibit 13 groups average per-minute strategy returns by the unwind minute within each half-hour. Thus 09:31, 10:01, 10:31, and analogous observations belong to the same relative-minute bin. The printed example's second group includes an inconsistent 10:20 alongside 09:32 and 10:32; grouping modulo 30 minutes expresses the intended method rather than following that isolated typo.

After 2009, the early part of a half-hour tends to show positive mean-reversion returns and the remainder negative values. The authors suggest schedule-based execution waits passively early in an interval, then becomes aggressive to meet its end-of-bin target. A reversal strategy unwinding soon after that boundary may earn from the preceding urgency.

This interpretation requires careful signal and payoff alignment: a return credited at an unwind time may relate to trading initiated several minutes earlier. It is not safe to read each plotted bar as a same-minute gain to a new trade. No parent-order identifiers, actual schedule parameters, or natural experiment validate the proposed mechanism. Intraday seasonality, information releases, and quote effects are alternative contributors not eliminated by the charts.

## Proposed execution response

The authors suggest accessing lit markets less frequently but in larger sizes to reduce repeated information leakage, especially during roughly the first 25 minutes of a half-hour. During the last five minutes they favor more liquidity provision through limit orders. They also recommend natural matches through desks and selected dark venues, where the benefit depends on actual counterparty quality rather than the venue being dark by definition.

The proposal balances larger immediate impact against less persistent signaling. It is not a theorem that larger orders are always cheaper, nor that every market participant can supply liquidity simultaneously. The paper gives no child-order size function, aggression threshold, fill model, adverse-selection estimate, or impact/urgency objective. Named firm tools appear in a commercial context, without a controlled comparison of their realized execution costs.

Waiting for a natural match also has opportunity cost. A sound implementation would connect portfolio alpha decay, urgency, residual-order risk, and venue quality rather than simply minimize spread paid. The source advocates that feedback loop but does not estimate its components.

## Replication priorities and boundaries

The most directly reconstructible empirical object is trade-sign persistence. A replication should timestamp-align consolidated trades with prevailing quotes, preserve the midpoint rule as a baseline, and report alternative sign and trade-grouping rules. Estimate both raw same-sign probabilities and balanced-sign autocorrelation, with uncertainty accounting for within-stock temporal clustering.

For strategy diagnostics, the omitted signal and portfolio normalization must first be recovered from the referenced methodology. Reproduce yearly and minute-of-half-hour panels only after fixing entry/unwind timing, overlapping books, and capital accounting. Then test the proposed execution change on comparable real parent orders or a validated fill simulator, including costs and unfinished-order opportunity risk. Those are new evaluation requirements, not results already present in this report.

The enduring finding is descriptive: the intraday environment and return patterns used to justify execution schedules can change, and child-order repetition can reveal persistent demand. The claim that a particular aggressive opportunistic response is optimal remains conditional on missing impact, fill, and signal inputs, rather than established by the historical charts alone.
