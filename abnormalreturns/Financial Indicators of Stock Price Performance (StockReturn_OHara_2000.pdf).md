# Financial Indicators of Stock Price Performance

H. Thomas O’Hara, Cathy Lazdowski, Calin Moldovean, and Shawn T. Samuelson. *American Business Review*, January 2000, pp. 90–100. [Source PDF](<../../Finance/StockReturn_OHara_2000.pdf>). The complete eleven-page scan was read, including Tables 1–11 and the company-level appendix. The January 2000 date is printed in the article; the later copyright stamp is not the publication date.

## Why this matters

The study asks whether long records of growth in dividends per share, cash flow per share, and earnings per share identify companies with unusually strong long-term stock-price performance. Its contribution is a set of six historical growth screens and twenty-two overlapping groups, including intersections of the screens. It compares individual-stock compound price growth, average annual price returns, and associations between financial indicators and share prices.

The central limitation is decisive: firms are selected using information assembled in 1997 and evaluated on returns extending back to 1981. The analysis therefore describes the past performance of companies later known to have sustained growth. It does **not** establish that an investor in 1981 could identify them or that a screen applied in 1997 predicts subsequent outperformance. The note preserves the reported findings while separating this retrospective association from an implementable investment strategy. Several numerical and labeling issues further constrain exact replication.

## Source universe, dates, and selection information

The authors review one full thirteen-issue cycle of the *Value Line Investment Survey*, dated February 28 through May 23, 1997. Those issues cover approximately 1,700 stocks. Value Line is used for its historical financial data rather than its short-horizon timeliness ranks. The authors record dividends, cash flow, and earnings per share for companies meeting at least one of their criteria.

The financial-history footnote identifies 1981–1996 observations as actual and 1997 as estimated. Thus selection includes a current-year forecast and, for some firms, a publication date after the last return endpoint of February 28, 1997. Even accepting that Value Line coverage is broad does not make it representative of all firms that existed in 1981 or neutralize the use of future growth histories.

Stock prices are observed on the last day of February each year from 1981 through 1997. The endpoint dates printed are February 27, 1981 and February 28, 1997. The authors choose February because they expect it to be less affected by financial reporting cycles; no empirical test validates that premise. S&P 500 index values on corresponding dates supply the benchmark.

There are seventeen annual observation dates but **sixteen elapsed annual return intervals**. The source repeatedly calls this a seventeen-year return period, while its Phase 2 discussion explicitly says it calculates sixteen annual returns. Table 10 labels those returns by ending years 1982–1997. They should be interpreted as February-to-February intervals, not calendar-year returns; the 1988 observation, for example, covers a different interval from the 1988 calendar year.

## The six growth screens

Let $X_{i,y}$ be one of the three per-share financial series for company $i$. The intended strict screen requires repeated positive changes, $X_{i,y}>X_{i,y-1}$. Type 1 allows one exception. The source’s operational descriptions are:

| Screen | Condition | Selected stocks |
|---|---|---:|
| Dividend type 0, $D_0$ | Dividends increase in all stated seventeen years | 135 |
| Dividend type 1, $D_1$ | Increase in sixteen of seventeen; one unchanged year allowed, no decline | 37 |
| Cash-flow type 0, $C_0$ | Cash flow increases in all stated seventeen years | 25 |
| Cash-flow type 1, $C_1$ | Increase in sixteen of seventeen; one flat or declining year allowed | 53 |
| Earnings type 0, $E_0$ | EPS increases in all stated seventeen years | 24 |
| Earnings type 1, $E_1$ | Increase in sixteen of seventeen; one flat or declining year allowed | 38 |

There is no minimum growth magnitude, inflation adjustment, valuation constraint, or profitability threshold. A very small nominal increase counts. A company need not pay dividends if it qualifies under cash flow or earnings. The article’s introductory references to growth in all three measures should therefore not be read as a universal joint eligibility condition.

The reported counts treat type 0 and type 1 as separate groups. Accordingly, “0+1” means their union, not addition of indicator values or intersection: $C_{0+1}=C_0\cup C_1$. A coding implementation should not define type 1 as “at most one exception” and then count type 0 twice. The intended split is a strict group and a one-exception group.

A further unresolved detail is the number of comparisons. Seventeen annual values from 1981–1997 contain only sixteen adjacent changes. Testing seventeen consecutive increases requires an additional starting value, such as 1980, which is not identified in Table 1’s date footnote. The source does not resolve whether “seventeen years” means seventeen values or seventeen growth comparisons. A replication needs the original screening worksheet or a declared reconstruction assumption.

The union of all qualifying companies contains 215 distinct stocks. The authors create twenty-two groups: the full qualifying union; three versions of each single-variable screen; three versions of each pairwise intersection; and three versions of the triple intersection. Broad intersections include mixed screen types. For example, $C_{0+1}\cap E_{0+1}$ includes combinations such as $C_0\cap E_1$, not just the union of $C_0\cap E_0$ and $C_1\cap E_1$.

## Return measures and portfolio aggregation

Phase 1 compares long-horizon compound annual **stock-price** returns with the S&P 500. The text refers to a logarithmic formula using the ratio of endpoint prices but does not print the exact equation. The conventional discrete compound rate for $H$ elapsed years is

$
g_i=\left(\frac{P_{i,1997}}{P_{i,1981}}\right)^{1/H}-1.
$

Phase 2 calculates annual price changes and averages them:

$
r_{i,y}=\frac{P_{i,y}}{P_{i,y-1}}-1,\qquad
\overline r_i=\frac1{16}\sum_{y=1982}^{1997}r_{i,y}.
$

The displayed group compound returns are averages of individual companies’ compound rates, rather than a demonstrated investable portfolio CAGR. For example, the four-member $C_1\cap E_1$ group has individual compound rates 44.12%, 24.94%, 22.64%, and 17.78%; their mean is exactly 27.37%, matching Table 11. Similarly, the twenty-five listed $C_0$ companies average approximately 17.7856%, matching the reported 17.79%.

A mean of stock CAGRs differs from the CAGR of an initially equally weighted buy-and-hold portfolio. The latter requires averaging terminal wealth ratios before taking the annual root. It also differs from compounding a periodically rebalanced portfolio’s annual mean returns. The paper does not specify a rebalancing policy, cash-account treatment, or a portfolio wealth series that would make these notions interchangeable.

The text consistently describes prices rather than total returns. It does not clearly state whether the historical stock prices incorporate dividend reinvestment, whether they are adjusted for splits, or whether the S&P benchmark is a price or total-return series. Given that dividends are themselves a screening variable, this is material. The results should be called reported stock-price returns, without silently converting them into total returns.

## Annualization check

Table 10 lists sixteen S&P annual returns whose arithmetic mean is approximately 12.5644%, matching the reported 12.56%. Compounding those sixteen published observations gives an annualized return of approximately 11.8787% when using sixteen elapsed years. Taking a seventeenth root instead gives 11.1425%, which matches the paper’s reported 11.14% compound benchmark.

This is a reproducible arithmetic check from rounded published annual figures, not access to the authors’ original spreadsheet. It strongly suggests that the compound calculation uses seventeen as its annualization denominator despite the sixteen-year price interval. The published 11.14% is retained as the source benchmark; approximately 11.88% is the corrected sixteen-period calculation using Table 10. Small rounding cannot plausibly explain the whole difference.

Changing the denominator affects every stock’s compound rate nonlinearly and could alter the magnitude of reported group differences. Corrected group rates cannot be obtained simply by multiplying a reported average CAGR by seventeen-sixteenths. The individual price ratios or individual compound rates and their actual calculation conventions are needed.

## Complete group-level reported results

The following table combines the source’s selection counts, numbers beating the compound S&P benchmark, and Table 11 return summaries. Percentages are reported values, with the annualization and aggregation qualifications above. A slash separates intersected screens; it does not denote a ratio.

| Group | Stocks | Beat S&P compound rate | Mean stock compound rate | Mean annual price return |
|---|---:|---:|---:|---:|
| All qualifying stocks | 215 | 147 | 14.43% | 18.38% |
| $D_0$ | 135 | 86 | 13.36% | 16.56% |
| $D_1$ | 37 | 23 | 14.08% | 17.74% |
| $D_{0+1}$ | 172 | 109 | 13.51% | 16.81% |
| $C_0$ | 25 | 23 | 17.79% | 22.04% |
| $C_1$ | 53 | 43 | 16.68% | 21.81% |
| $C_{0+1}$ | 78 | 66 | 17.04% | 21.88% |
| $E_0$ | 24 | 24 | 19.67% | 23.84% |
| $E_1$ | 38 | 35 | 17.87% | 22.54% |
| $E_{0+1}$ | 62 | 59 | 18.57% | 23.04% |
| $C_0/D_0$ | 12 | 10 | 15.96% | 19.00% |
| $C_1/D_1$ | 4 | 3 | 16.83% | 20.16% |
| $C_{0+1}/D_{0+1}$ | 41 | 34 | 16.09% | 19.48% |
| $D_0/E_0$ | 10 | 10 | 20.13% | 23.90% |
| $D_1/E_1$ | 4 | 4 | 19.91% | 24.41% |
| $D_{0+1}/E_{0+1}$ | 36 | 33 | 17.56% | 20.95% |
| $C_0/E_0$ | 15 | 15 | 18.23% | 22.18% |
| $C_1/E_1$ | 4 | 4 | 27.37% | 36.67% |
| $C_{0+1}/E_{0+1}$ | 47 | 45 | 18.74% | 23.05% |
| $C_0/D_0/E_0$ | 7 | 7 | 17.82% | 21.02% |
| $C_1/D_1/E_1$ | 3 | 3 | 21.79% | 26.61% |
| $C_{0+1}/D_{0+1}/E_{0+1}$ | 27 | 25 | 17.46% | 20.74% |
| S&P 500 benchmark | — | — | 11.14% | 12.56% |

All twenty-two reported group averages exceed the benchmark under both summary measures. That is not equivalent to every individual stock outperforming: 68 of the 215 qualifying companies fail to beat its compound benchmark. Seven displayed groups have all members above the benchmark, but these groups overlap heavily and some contain only three or four companies. They are not seven independent experiments.

The largest estimate belongs to $C_1\cap E_1$, the four companies with one allowed weak year in both cash flow and earnings. The Phase 2 prose incorrectly assigns the 27.37% compound and 36.67% arithmetic results to the broader $C_{0+1}\cap E_{0+1}$ group. Table 11, Table 10, and the appendix identify the four-stock group consistently. The broader forty-seven-stock group instead has 18.74% and 23.05%. This is a substantive labeling error because it changes both sample size and the apparent generality of the result.

## Concentration and company-level checks

The four-stock maximum consists of Home Depot, Gillette, Pep Boys, and Pitney Bowes. Their reported compound and average annual returns are:

| Company | Compound annual price rate | Average annual price return |
|---|---:|---:|
| Home Depot | 44.12% | 66.87% |
| Gillette | 24.94% | 28.09% |
| Pep Boys | 22.64% | 29.62% |
| Pitney Bowes | 17.78% | 22.13% |

The mean arithmetic figure from these rounded inputs is 36.6775%, close to the reported 36.67%. Removing Home Depot reduces the means to approximately 21.7867% compound and 26.6133% arithmetic. These match the three-company triple-type-1 group’s 21.79% and 26.61%, consistent with the strongest four-stock result being materially influenced by one exceptional growth stock. This is a concentration diagnostic calculated from the appendix, not an out-of-sample robustness result.

The appendix also lists constituents for strict cash-flow, strict EPS, strict triple-growth, broad triple-growth, and broad cash-flow/EPS intersections. It supplies useful company-level return summaries, but not complete annual financial histories or constituent lists for all twenty-two groups. Historical ticker symbols can change, so company names and identifiers must be reconciled before reconstructing returns.

## Annual behavior and the market-state claim

Table 10 provides annual comparisons for selected groups. In the interval ending February 1982, the S&P returns −13.83% while all qualifying companies average +8.82%. In the interval ending February 1988, the S&P returns −5.76%, all qualifying companies −5.13%, and the four-stock $C_1/E_1$ group +17.45%. These observations motivate the authors’ claim that selected companies perform relatively well in falling markets.

The pattern is not universal. All qualifying companies average 24.46% versus the market’s 31.40% in the interval ending 1996, and 19.47% versus 23.48% in 1997. Across the sixteen Table 10 intervals, that broad union beats the market in eleven, based on the displayed values. The paper says the dividend/EPS broad intersection beats the market in all but one year, and that broad EPS and strict cash-flow/EPS intersections beat it in all but two; it does not display the complete annual matrix for every group.

Neither two negative benchmark intervals nor retrospective mean comparisons establish downside protection. No conditional beta, downside capture model, drawdown analysis, volatility estimate, or matched risk control is provided. A claim of superior returns “regardless of perceived risk” is not supported by risk-adjusted estimation in this study.

## Correlation analysis and its limits

The authors calculate Pearson correlations between financial indicators and stock-price performance for each group, marking some as significant at 95%. For single-screen groups, reported correlations are 0.7419 for strict dividend growth, 0.6230 for dividend type 1, 0.5353 for strict cash flow, 0.8381 for cash-flow type 1, 0.5727 for strict earnings, and 0.9002 for earnings type 1. The pooled earnings group has 0.8548. The surrounding prose gives 0.9002 for earnings type 1, consistent with its table.

The four-stock cash-flow/earnings-type-1 intersection has correlations 0.9878 with cash flow and 0.9783 with earnings. These are strong within-selected-group associations from a very small group. They do not establish incremental predictability outside the selection sample. For the broad cash-flow/earnings group, Table 7 prints 0.8297 next to cash flow and 0.8459 next to a label “DVD,” even though dividends do not define that intersection; this appears to be a labeling problem and should be verified before assigning the second coefficient to earnings. Table 6 also lacks a corresponding displayed EPS coefficient for its broad intersection, although a value appears in the summary table.

More fundamentally, the article does not state exactly which observations enter each correlation: financial levels, cumulative growth rates, annual changes, or a particular stock-price statistic. It does not disclose whether calculations are cross-sectional across companies or use stacked/aggregated annual observations, nor how dependence is handled. A generic Pearson coefficient is the normalized covariance of paired observations, but the identity and number of those pairs are necessary to reproduce it.

If trending levels are correlated over time, high correlation can arise from shared trends without predictive information. If growth summaries are correlated cross-sectionally after selecting persistent growers, the restriction itself conditions the comparison. Either way, significance of correlation is not a test that portfolio returns exceed a risk-adjusted benchmark. Although the prose calls some mean returns significantly better than the S&P, it gives no explicit mean-difference test, standard error, confidence interval, or factor regression supporting that claim.

## What a faithful reconstruction requires

Acquire the original thirteen Value Line issues and their historical/estimated per-share series. Preserve issue date, estimate status, company identity, split basis, and data revisions. Resolve the seventeen-value versus seventeen-increase ambiguity and classify strict and one-exception screens separately. Reconstruct unions and intersections from company-level membership rather than summing overlapping counts.

Recover each February endpoint price and the exact S&P index definition. Verify splits and distributions, calculate sixteen annual changes, and distinguish individual CAGR averages from actual portfolio wealth growth. Audit the annualization denominator against the source’s benchmark and company appendices. Rebuild Tables 1–11, checking the four-stock versus forty-seven-stock label and the omitted or inconsistent correlation labels. The supplied appendix alone cannot supply the absent raw financial series or fully specified correlation estimator.

That exercise would reproduce a descriptive historical study. To test an investable strategy, a different chronological design is required: select firms using only growth histories available at each formation date, include failed and subsequently uncovered firms, then evaluate returns **after** selection. Lag reported accounting data to publication dates and preserve forecasts as forecasts. Compare with appropriate size, valuation, profitability, and industry controls; include costs, dividends, and uncertainty from searching among multiple related screens. These are proposed improvements, not results in the paper.

The authors themselves acknowledge possible survivor bias, note that Value Line cash-flow figures do not account for debt repayment, and suggest examining cash flow after debt repayment. They also propose a higher dividend-growth threshold—6% annually in their historical inflation example—to exclude trivial increases. None of those extensions is estimated here. The reliable takeaway is that companies later known to have sustained earnings and cash-flow growth had strong historical price performance in this selected sample; evidence that the screen predicts future excess returns remains to be established.
