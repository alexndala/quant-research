# Profitability of Price Momentum Strategies: The DAX 100 Evidence

Paul Ryan and Ingo Overmeyer. *The Journal of Investing*, Summer 2004, pp. 55–62. [Source PDF](<../../Finance/Investments_Ryan_2004.pdf>). The nine-page local scan contains the complete article, six exhibits, endnotes, references, and a rights page. Tables were checked against page images because OCR obscures decimal points and column alignment. References below use printed journal pages.

## Why this matters

This paper tests whether medium-horizon price momentum exists among the largest German stocks, where institutional implementation should be more plausible than in illiquid small companies. Its contribution is a sixteen-strategy formation/holding grid for DAX 100 constituents, followed by diagnostics of beta, size, valuation, common-factor timing, trading costs, and returns out to three years after formation. The benchmark six-month/six-month winner-minus-loser strategy earns a reported 1.02% per month before the cost adjustments.

The paper interprets the evidence as consistent with delayed reaction to firm-specific information. That interpretation is weaker than a demonstrated behavioral mechanism: there is no firm-news dataset or causal design. There are also material ambiguities in sample timing, overlapping-cohort aggregation, cost accounting, and several table entries. A reader can reconstruct the intended experiment, but cannot reproduce every result exactly without resolving those gaps.

## Universe, observation window, and information timing

The stated dataset consists of monthly returns for stocks in the DAX 100 from January 1, 1990 through April 30, 1999, a 112-month period. At each monthly formation date, stocks need at least twelve months of return history. Prices are adjusted to include dividends, according to endnote 4. Thus the intended ranking and holding returns include distributions rather than reflecting unadjusted price changes alone.

A critical eligibility condition appears in endnote 5: a stock must be in the DAX 100 for the entire formation period **and the following month**. Requiring future index membership can introduce look-ahead relative to a portfolio formed at the end of the ranking window. It is not enough to describe this as a point-in-time constituent universe. The paper does not explain how the following-month condition could be applied in real time, or quantify the effect of removing it.

If a stock is delisted during the holding period, its investment is replaced by the equally weighted index of all stocks in the sample for the remaining holding months. This differs from substituting cash, excluding the stock retrospectively, or reinvesting in the official capitalization-weighted DAX index. The exact delisting return convention, transition date, and treatment of suspensions are not supplied. The sample index is also not automatically identical to the value-weighted index used in a separate timing regression.

The text does not name a market-data vendor, list monthly constituents, state the number of distinct firms or eligible observations, or provide identifiers and corporate-action procedures. At least twelve months of preformation history is required, but the availability and start date of pre-1990 observations are not explained. These omissions matter if the reported January 1990 portfolio performance is to be reconstructed.

## Portfolio algorithm and return accounting

At the start of each month, rank eligible stocks on their past $J$-month return, using $J\in\{3,6,9,12\}$. Divide the cross-section into five equally weighted quintiles. Portfolio 1 contains the highest past returns and is the winner leg; portfolio 5 contains the lowest and is the loser leg. Quintiles rather than deciles are used because the German large-stock sample is much smaller than the full U.S. CRSP universe.

An explicit reconstruction of the cumulative ranking signal is

$
M_{i,t}^{(J)}=\prod_{s=t-J}^{t-1}(1+r_{i,s})-1,
$

with $r_{i,s}$ a dividend-adjusted return and dates aligned to the formation convention. The article describes past price performance rather than printing this formula; the exact vendor construction and tie rule remain unspecified. The portfolio is held for $K\in\{3,6,9,12\}$ months. This creates sixteen $J\times K$ strategies.

There is a **one-week gap** between the end of the ranking period and the start of the first holding-period return, intended to reduce short-term price-pressure effects. This is not a one-month skip. Because the data are described as monthly, implementing this rule requires additional within-month prices or a separately defined first-week adjustment. The article does not explain which observations support it or whether the final holding date shifts by a week. A replication should document that missing timing input rather than replace it silently with a conventional monthly skip.

Stocks are equally weighted at portfolio formation, held without rebalancing within the holding window, and evaluated using stock buy-and-hold returns. For a cohort formed at $t$, a compatible cumulative leg return is the mean of its stocks’ cumulative returns:

$
B_{W,t}(K)=\frac{1}{n_{W,t}}\sum_{i\in W_t}\left[\prod_{h=1}^{K}(1+r_{i,t+h})-1\right],
$

with the actual first holding observation shifted to implement the one-week gap. This is distinct from re-equalizing the stocks every month. A buy-and-hold portfolio’s weights drift as its constituents appreciate differently.

A new cohort is formed each month while older cohorts can still be held. The usual implementation averages returns from all active cohorts, but the paper does not explicitly specify their capital weights, the conversion of stock-level buy-and-hold outcomes into its reported average monthly figures, or whether the tabulated standard errors account for overlapping observations. These choices cannot be inferred merely from its reference to Jegadeesh–Titman methodology. They should be fixed and disclosed before attempting numerical replication.

The zero-cost spread is winner return minus loser return. “Zero-cost” refers to offsetting initial long and short notionals, not zero collateral, zero risk, or unlimited leverage. The study supplies no cash-equity denominator or stock-borrow financing model for this spread. Reported spread returns should not be interpreted as a return on a fully specified margin account.

## The sixteen strategy results

Exhibit 1 reports average monthly returns in decimal form. The following table converts the published winner-minus-loser values into percentages; parentheses retain the reported $t$ statistics.

| Formation $J$ | Holding 3 months | Holding 6 months | Holding 9 months | Holding 12 months |
|---|---:|---:|---:|---:|
| 3 months | 1.32 (5.06) | 0.99 (5.11) | 0.85 (6.16) | 0.90 (5.92) |
| 6 months | 1.09 (3.61) | 1.02 (5.07) | 1.03 (5.98) | 0.92 (5.66) |
| 9 months | 1.22 (4.05) | 1.10 (4.52) | 0.86 (5.46) | 0.73 (4.90) |
| 12 months | 1.31 (3.99) | 1.08 (4.30) | 0.75 (4.55) | 0.53 (3.88) |

Every published spread is positive and statistically significant by the reported tests. The largest mean is the three-month/three-month strategy at 1.32% per month; twelve-month/three-month is nearly as high at 1.31%. Longer holding periods generally produce smaller means, although the grid is not perfectly monotonic. These values are monthly averages, not returns for the entire holding window and not annual compound yields.

There are internal arithmetic discrepancies in the exhibit. For $J=9,K=6$, the winner and loser entries are 0.83% and −0.08%, implying a 0.91% spread, whereas the reported spread is 1.10%. For $J=9,K=9$, 0.90% minus −0.02% gives 0.92%, versus a reported 0.86%. For $J=9,K=12$, 0.89% minus −0.02% gives 0.91%, versus 0.73%. These differences exceed ordinary rounding at the printed precision. The table above preserves the source’s spread row rather than choosing an undocumented correction.

The six-month/six-month cell is internally consistent: the winner earns 0.83% per month, the loser −0.19%, and the spread 1.02%. Subsequent diagnostics concentrate on this strategy, selected for comparability with prior research rather than because it is the best cell in this table. Endnote 6 says its spread is positive in 74 of 112 months, or roughly 66%. Negative periods are concentrated in 1990, 1992, late 1996, and early 1997. This is a useful frequency diagnostic, but it is not an independent sample or a tail-loss analysis.

## Risk characteristics and what they establish

Exhibit 2 reports post-ranking betas for the five six-month/six-month quintiles: 0.80, 0.81, 0.85, 1.00, and 0.98. The spread beta is reported as −0.19; subtraction of the rounded extreme values gives −0.18, a small difference compatible with rounding or averaging conventions. Winners do not have higher market beta than losers. The positive winner-minus-loser mean therefore does not have the simple explanation that the strategy consistently buys the higher-beta group.

The paper does not disclose the beta estimation window, exact market series, frequency beyond the general monthly setting, estimator uncertainty, or a full regression table for alpha. A negative estimated spread beta is not proof of no systematic risk. It leaves exposure to other priced risks, time-varying betas, nonlinear payoffs, and estimation error unresolved.

Exhibit 3 gives these portfolio characteristics:

| Quintile | Mean market capitalization, DM million | Market-to-book |
|---|---:|---:|
| Winner | 11,650 | 5.22 |
| 2 | 11,204 | 3.94 |
| 3 | 9,843 | 5.67 |
| 4 | 8,776 | 3.69 |
| Loser | 4,536 | 2.83 |

Winners are substantially larger than losers, and their market-to-book ratio exceeds that of losers. The spread thus buys larger, more growth-like stocks and shorts smaller, more value-like stocks on these average characteristics. The middle quintile has the highest market-to-book ratio, so valuation is not monotonic across momentum ranks.

The authors argue that conventional size and book-to-market premiums would not explain these returns and could make the momentum alpha larger. This is a directional characteristic argument, not a reported Fama–French regression estimating factor loadings and alpha with joint uncertainty. Average characteristics are not interchangeable with factor exposures. The paper’s stronger statement that momentum is uncorrelated with traditional factors goes beyond what these exhibits alone establish.

## Common-factor timing diagnostics

The first diagnostic asks whether positive serial correlation of common-factor returns could generate momentum. Under the single-factor reasoning adopted from prior work, the equally weighted sample portfolio would need positive serial correlation. Its measured serial **covariance** of six-month returns is instead −0.0110. This is a covariance, not a correlation coefficient. The paper does not report its standard error, scaling convention, or a robustness interval.

The second diagnostic tests a delayed response to the common factor. The printed equation on p. 59 includes a **squared** demeaned lagged market return:

$
R_{p,t,6}=\alpha+\theta\left(r_{m,t,-6}\right)^2+\mu_t.
$

$R_{p,t,6}$ is the six-month return of the relative-strength portfolio formed at $t$ from the preceding six-month ranking; $r_{m,t,-6}$ is the demeaned return on the value-weighted index over months $t-6$ through $t-1$. Omitting the square, as OCR can do, changes the model. The estimated coefficient is $\widehat\theta=-3.10$, with $t=-1.03$. The authors expect a positive coefficient under their delayed-factor-reaction explanation, so the negative estimate does not support that mechanism.

The statistic is not significantly negative at conventional two-sided thresholds either. Failure to find the expected positive sign in a noisy estimate cannot establish that all common-factor timing mechanisms are absent. The diagnostics are conditional on the assumed single-factor framework and the selected index; they are not a direct test identifying firm-specific underreaction as the only remaining explanation.

## Trading-cost exercise

Exhibit 4 gives annualized net spread returns for the six-month/six-month strategy under four cost assumptions:

| Stated transaction-cost rate | Annualized return | Published $t$ statistic |
|---|---:|---:|
| 1.0% | 4.21% | 1.62 |
| 0.5% | 8.53% | 3.19 |
| 0.3% | 10.30% | 3.81 |
| 0.1% | 10.54% | 4.56 |

A positive mean at the 1% cost setting is not a statistically significant positive result at the usual 5% two-sided threshold. Lower-cost scenarios have stronger reported statistics. The study notes a nominal commission of 0.06% of traded market value, with discounts for larger orders, and argues that the biggest German stocks should be relatively cheap to trade. Its discussion of an auction market and implicit bid–ask spreads is historical context for this sample, not a description of current German market structure.

The cost rate’s interpretation is insufficiently documented: per side versus round trip, application to overlapping sleeves, turnover netting across vintages, long versus short gross notional, and annualization are not specified. The exhibit is not accompanied by an executable transaction ledger, and changes across its cost columns cannot be reconstructed from a stated linear turnover formula. The study also omits borrowing fees, locate availability, rebates, cash financing, market impact, participation limits, and taxes. It supports a gross-to-net sensitivity claim under its assumptions rather than a complete institutional implementation forecast.

## Three-year event-time results

The authors track the benchmark strategy for 36 months after formation to distinguish continuation from later reversal. Exhibit 5 reports positive monthly winner-minus-loser returns in every event month except month 29, whose return is −0.09%, $t=-0.18$. Early means rise from 0.74% in month 1 to 1.11% in month 2, 1.33% in month 3, and a peak of 1.42% in month 8. Month 12 earns 0.75%, $t=1.61$; month 13 falls to 0.15%, $t=0.37$. Month 36 is 0.39%, $t=0.89$.

Months 2–11 have reported $t$ statistics above approximately two. Some later means also stand out: month 22 is 1.08%, $t=2.67$, and month 23 is 1.20%, $t=2.57$. The prose calls months 21, 25, and 33 significant as well, but their table statistics are 1.91, 1.81, and 1.87; this requires a weaker threshold than 5% two-sided. Treating every claimed significant month as a conventional 5% finding would overstate the evidence. No adjustment is supplied for testing 36 event months.

Exhibit 6 shows cumulative returns continuing upward to roughly the upper twenties in percentage terms over three years. The paper finds no substantial average reversal, unlike some prior studies. This is an absence of an observed reversal in this sample and specification, not proof that German large-stock momentum never reverses. Investor-base explanations are explicitly speculative and are not supported by measured ownership or trading-behavior data.

There is a serious horizon inconsistency. Endnote 10 says the formation sample for this extension runs January 1990–April 1997 to accommodate the longer holding period. A full 36-month follow-up for an April 1997 cohort requires observations through April 2000, beyond the main dataset’s stated April 1999 endpoint. The article does not identify an extended outcome dataset or explain a changing-cohort endpoint. Its footnote about beta-adjusted robustness also cross-references Exhibit 4 while the adjacent discussion concerns extended performance. An exact reproduction needs clarification of both the extended sample and the referenced result.

## Reconstruction plan and defensible takeaway

The first replication deliverable should be a dated DAX membership panel, adjusted return series, and eligibility audit. Resolve whether future membership is required, how the one-week gap is computed, and which data extend beyond April 1999. Record the number of eligible securities and formation cohorts for each cell. Keep the published eligibility rule and a strictly point-in-time alternative separate so that a bias correction is not mistaken for a faithful reproduction.

Next, generate all sixteen cohort-level portfolios, preserve buy-and-hold weight drift, implement delisting reinvestment in the specified equally weighted sample index, and declare the active-cohort capital weighting. Reconstruct winner and loser legs before their spread; specifically investigate the inconsistent nine-month-ranking cells. Estimate uncertainty with the overlap structure visible, and reproduce the benchmark beta, characteristic, and squared-market-return regressions with documented market indexes. A modern multifactor regression and dependence-robust inference would be valuable extensions, but are not supplied results.

Finally, charge costs from actual traded weights and gross notional, distinguish collateral-account returns from spread returns, and test the three-year extension only where complete follow-up exists. The source provides no out-of-sample validation after its research period or estimate of capacity. Its strongest supported conclusion is historical momentum among German large stocks under the published construction. The interesting research questions are whether it survives a fully point-in-time universe, reproducible cost accounting, corrected tables, and dependence-aware inference, and whether the absence of later reversal persists in a properly documented follow-up sample.
