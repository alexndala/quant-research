# Fear and Greed: a Returns-Based Trading Strategy around Earnings Announcements

Ivo Ph. Jansen and Andrei L. Nikiforov, *The Journal of Portfolio Management*, Summer 2016. Source: [AbnormalReturnsTiming_Jansen_2016.pdf](../../Finance/AbnormalReturnsTiming_Jansen_2016.pdf). The sixteen-page file contains the manuscript and three exhibits; printed manuscript pages are one behind PDF page numbers after the cover.

## Why this matters

A short-term contrarian signal needs more than an assertion that a price move is excessive: it needs a reason for correction to occur during the holding period. This paper uses the scheduled earnings announcement as that event. It documents reversals among stocks with extreme size-adjusted returns during the preceding week, and asks whether the announcement creates a stronger reversal than ordinary weekly contrarian trading.

The innovative element is the combination of a simple return screen and a scheduled information event. The proposed fear-and-greed mechanism is an interpretation of the price evidence. Investor sentiment, private information and retail order flow are not directly measured in the main design, so the experiment does not uniquely identify that mechanism.

## Event definition, sample and information timing

The sample runs from the second half of 1971 through 2012. Quarterly announcement dates and earnings information come from Compustat; prices, volume, capitalization and returns come from CRSP. The authors retain common shares on NYSE, AMEX and NASDAQ, remove observations with missing data, and exclude stocks priced below \$2. There are 643,669 firm-announcement observations. The document does not give the full security-code filters, missing-data accounting, corporate-action conventions or the exact date on which the price filter is applied.

Set day zero to the Compustat announcement date. The default formation window is trading days $-5$ through $-1$, inclusive. The holding window is days zero and $+1$, intended to capture both daytime and after-hours releases. At the start of the holding window, buy extreme prior losers and short extreme prior winners.

The study treats announcement dates as known beforehand. A historical implementation would still need archived expected announcement dates, updates and release times, rather than relying only on the realized Compustat date. An announcement before the market opens and one after the close imply different executable prices. The paper does not specify intraday timestamps or an execution protocol that aligns each signal, order and earnings release. A close-to-close daily event return is therefore not automatically an attainable entry-to-exit return.

## Signal and return measurement

For an event $i$ and window $[a,b]$, the natural reconstruction of the stated buy-and-hold abnormal return is

$
\operatorname{BHAR}_i[a,b]=\prod_{t=a}^{b}(1+r_{it})-\prod_{t=a}^{b}(1+r_{d(i),t}),
$

where $r_{d(i),t}$ is the contemporaneous return of the stock's size-decile benchmark. This is a difference of compounded returns, not a sum of daily alphas and not the compounded return of daily stock-minus-benchmark spreads. The paper does not provide the complete size-decile assignment, reconstitution or weighting code. Those details must be fixed before exact replication.

For threshold $c$ equal to 5%, 10% or 15%, select the long side when formation BHAR is below $-c$ and the short side when it exceeds $c$. Holding-period abnormal returns are then averaged within the selected events. A negative holding BHAR in the short group is a positive contrarian payoff before borrowing, financing and other short-sale effects.

This distinction matters for interpreting a “long–short return.” Exhibit 1 reports event-level averages separately, and the text combines them with observation-count weights. It does not construct a fully specified daily dollar-neutral book, with simultaneous active events, capital constraints, position limits and cash between events. The larger winner group consequently receives more weight in the reported combined mean.

Market-model and Fama–French three-factor adjustments produce qualitatively similar results according to the sensitivity discussion, but the manuscript does not tabulate their estimates or estimation-window settings. The main displayed results remain size-adjusted BHARs.

## Main estimates

Exhibit 1 on PDF page 15 provides the event counts and returns:

| Screen magnitude | Long events | Mean formation BHAR, long | Mean holding BHAR, long | Short events | Mean formation BHAR, short | Mean holding BHAR, short |
|---|---:|---:|---:|---:|---:|---:|
| 5% | 85,538 | −9.33% | 0.80% | 95,473 | 11.38% | −0.68% |
| 10% | 25,226 | −15.01% | 1.49% | 37,568 | 18.08% | −1.20% |
| 15% | 8,690 | −20.75% | 2.26% | 17,674 | 24.81% | −1.74% |

At the emphasized 10% screen, 3.9% of all observations qualify as losers and 5.8% as winners. The count-weighted contrarian payoff is approximately

$
\frac{25226(1.49\%)+37568(1.20\%)}{25226+37568}=1.32\%.
$

This is a two-day event average. It is not a claim that a balanced portfolio earns the sum, 2.69%, on a unit of fully financed capital. More extreme screens increase the mean reversal but greatly reduce the number of opportunities. The paper reports $p<0.0001$ for all Exhibit 1 returns. It does not give enough information about firm clustering, common event dates, return dependence or event-weighted inference to reconstruct those significance calculations exactly.

The authors annualize the two-day mean by multiplying by 126, based on 252 trading days. This produces the headline above 160% before costs. It is a linear extrapolation, not compounded realized annual wealth. It assumes the two-day opportunity can be repeated continuously at the same scale. Earnings clustering, idle capital, limited stock availability and correlated positions are not incorporated into that conversion.

## Persistence, market regimes and cross-sectional tests

Exhibit 2 shows annual event averages. The long leg is profitable in forty of forty-two calendar years, the short leg in thirty-eight, and the count-weighted combination in forty. These are signs of yearly event means, not forty independent annual returns on a specified capital account.

Exhibit 3 divides the sample using a retrospective bull/bear calendar from J. P. Morgan Asset Management. Bear intervals are January 5, 1973–October 3, 1974; November 28, 1980–August 12, 1982; August 25–December 4, 1987; March 24, 2000–October 9, 2002; and October 9, 2007–March 9, 2009. The rest are bull periods. This is a descriptive regime partition, not an ex ante regime-prediction signal.

In bull markets, the long payoff is 1.63% and the short payoff 1.08%; in bear markets they are 1.12% and 1.63%. The combined means quoted in the text are 1.29% and 1.40%. Reversals are therefore not confined to the favorable equity-market state in this historical partition.

Size terciles use annual NYSE capitalization breakpoints at the 33rd and 67th percentiles. Long holding BHARs are 1.66%, 0.87% and 1.40% for small, medium and large firms; short-group BHARs are −1.29%, −1.18% and −0.48%. The large-stock short estimate has $p=0.003$; other Exhibit 3 entries are reported significant at 0.0001. The long large-stock group has only 1,834 events versus 18,450 small-stock events, and the short large-stock group 3,238 versus 26,558. Economic opportunity is not distributed evenly across capitalization groups.

Liquidity terciles use total dollar volume during the **holding window**, with the original sample divided into equal-size groups before applying the return screen. Long reversals are 1.90%, 1.29% and 1.31%; short-group BHARs are −2.22%, −1.35% and −0.40%. Thus average reversals persist among events subsequently associated with high volume. However, the volume used to identify that group is not known when the position is initiated. It cannot serve as an implementable pretrade liquidity filter without a new, lagged-volume test. In addition, volume by itself does not establish available depth at an acceptable execution price.

## Costs and alternative windows

For 2000–2012 the authors subtract a uniform 70-basis-point round-trip trading cost, motivated by published aggregate trading-cost estimates. Net abnormal payoffs are 0.49% on the long side, 0.96% on the short side and 0.76% for the weighted combination. The combined net event mean is positive in every year in that subperiod. The quoted 95% annualized net figure again comes from multiplying by 126; it is not a simulated capital-account return.

The cost allowance is not estimated separately for the extreme-move stocks at earnings. It does not demonstrate coverage of event-specific spreads, impact, borrow availability, stock-loan fees, recalls, financing or short-sale constraints. A high unconditional average cost assumption can still be insufficient for a particular hard-to-trade event. A replication should retain the paper's 70-basis-point subtraction as one scenario while separately identifying what it omits.

The robustness section reports comparisons with five artificial announcement dates, two, four, six, eight and ten weeks before the actual announcement in the same fiscal quarter. Reversal around the true date is about 60% larger. This supports an event association beyond generic weekly reversal, although the detailed online tables are not contained in this PDF. Their full estimates and inference cannot be independently recovered from the supplied document.

Extending the holding window to day $+5$ slightly improves profitability; extending to $+10$ reduces it. Lengthening formation to start at $-7$, $-10$ or $-20$ progressively weakens the result. Moving day $-1$ from formation into the holding period produces a $[-5,-2]$ screen and $[-1,+1]$ hold. Long payoff rises from 1.49% to 2.36%, and short payoff from 1.20% to 1.59%; both legs then have positive yearly means in all forty-two years. Including day $-2$ in the holding window instead causes a substantial decline. These variants show strong sensitivity to event timing. They are robustness comparisons from the same historical research exercise, not an untouched validation set for the best window.

## What is established and what a rebuild still needs

The source establishes a sizable historical conditional mean reversal around reported earnings dates, a stronger reversal at more extreme formation returns, and persistence across the displayed time and cross-sectional partitions. The evidence is consistent with an information event correcting some prior overreaction. It does not distinguish that explanation conclusively from alternative sources of conditional expected returns or microstructure effects.

To reconstruct the statistical study, a researcher needs the quarterly event panel, contemporaneous size benchmark, daily total returns and explicit sample filters. To reconstruct a trading strategy, additional indispensable inputs are timestamped expected announcement calendars, entry and exit prices, lagged liquidity filters, dollar allocation across overlapping events, borrow handling, execution costs and a dependence-aware inference method. None should be silently invented. The gap between a striking event-study average and an investable annual return is the central implementation risk in applying this paper.
