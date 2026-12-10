# Recent Stock Declines: Panic or the Purge of “Irrational Exuberance”?

Christopher D. Carroll, *The Economists’ Voice*, November 2008, three supplied pages. Source: [AssetPricing_Carrol_2008.pdf](<../../Finance/AssetPricing_Carrol_2008.pdf>). All pages and Figure 1 were inspected. This is a short historical valuation commentary updating Campbell–Shiller, rather than a new structural asset-pricing model. The discussion concerns information available in October 2008 and does not give a present-day forecast.

## Why this matters

A large price decline need not mean that equities have become unusually cheap. If the market began with unusually expensive valuations, the decline may simply restore ordinary prospective returns. Carroll uses a smoothed earnings multiple to distinguish those propositions. His conclusion is that late-October 2008 valuations were close to historical norms, consistent with roughly 6% annual real returns over the next twelve years, rather than indicating unusually high prospective returns following irrational panic.

That is a statement conditional on a historical valuation–return relationship. It does not establish that every component of the crisis-era decline was rational, that prices could not fall further, or that a twelve-year expectation predicts the next month's return.

## Valuation statistic and reconstructive regression

The Graham ratio divides the current equity price index by a ten-year average of lagged earnings. Smoothing aims to reduce the effect of temporary profitability fluctuations. The commentary follows Campbell–Shiller and Shiller's historical spreadsheet, which splices the S&P composite with earlier Cowles and other indexes and reaches back to 1872.

For reconstruction, a natural notation is $X_t=P_t/\overline E_{10,t}$ and $Y_t$ for the subsequently realized annualized twelve-year real return. The fitted relationship shown in Figure 1 is a downward-sloping linear regression,

$
Y_t=a+bX_t+e_t,\qquad b<0.
$

This notation expresses the plotted design; the article does not print coefficient estimates, standard errors, exact sample size, or a complete return-construction formula. In particular, exact reproduction needs to resolve the spreadsheet's inflation adjustment, dividend reinvestment, annualization, earnings averaging, and endpoint conventions. These cannot be recovered merely by naming a price/earnings multiple.

The horizon is twelve years rather than the more familiar ten. The immediate reason is that nearly twelve years had elapsed since the November 1996 Federal Reserve briefing that motivated Greenspan's irrational-exuberance speech. Carroll also observes that twelve years is a common multiple of U.S. political terms. That observation motivates a horizon choice; it is not an estimated political-cycle mechanism or a statistical test for twelve-year optimality.

## Sample timing and the 2008 update

Only October observations are used for the displayed scatter and fitted regression, one observation per year. This aligns the historical starting months with the late-October 2008 evaluation date. Figure 1 places a vertical line at the Graham ratio calculated using the October 24, 2008 S&P closing value. Its intersection with the fitted line gives the prospective return estimate.

The underlying spreadsheet had been posted on August 18, 2008. Carroll projects earnings and dividends forward from those latest available values to the writing date. The short article does not specify the projection algorithm or list the resulting projected observations. Its data note points to a downloadable companion archive, but that archive is not included in the supplied PDF and was not obtained for this note. Consequently the exact 2008 ratio and regression cannot be independently reconstructed from the local article alone.

The last fully realized twelve-year return corresponds approximately to an October 1996 start. Later starting observations cannot yet supply realized twelve-year outcomes in October 2008. Keeping the predictor sample, fully observed outcome sample, and forecast date separate is essential to prevent a look-ahead error.

## Numerical interpretation of Figure 1

The graph places the 1996 starting valuation near the extreme expensive end of the historical distribution; only October 1929 was slightly higher in the displayed October sample. Its realized subsequent return lies close to the fitted regression. The 1929 observation is also marked, making clear that extreme starting multiples have historically been associated with disappointing long-run outcomes.

The October 24, 2008 vertical line lies around the middle of historical experience, rather than among the very low multiples associated with the largest subsequent returns. The article reports an implied annual real return of about 6%. For scale, a constant 6% real compound rate would multiply wealth by $1.06^{12}\simeq2.01$ over twelve years. That calculation is an illustration of units, not a confidence interval, an assertion that realized returns will be constant, or proof of the paper's precise annualization convention.

The claim about the 1996 warning also needs a timing qualification. Valuations rose much further before the technology boom ended. A forecast can be informative about long-run average returns while failing to identify a profitable near-term exit or re-entry date. Carroll explicitly acknowledges that the original warning was premature in that shorter-horizon sense.

## Statistical limitations

Annual starting observations with twelve-year outcomes overlap heavily. Their regression errors are therefore unlikely to be independent, and the apparent number of scatter points exaggerates the number of independent long-horizon experiences. The note says using all months gives virtually identical results and that nonoverlapping samples are very similar, referring readers to Campbell–Shiller for statistical issues. It does not supply the alternate estimates, uncertainty bands, residual diagnostics, or an out-of-sample forecast comparison.

Moreover, the plotted historical regression is fitted with information extending to the writing date. The proximity of the 1996 realized outcome to that fitted line is a retrospective illustration. It is not itself an archived, untouched 1996 coefficient estimate scored in 2008. Testing that stronger forecasting claim would require the original estimation sample and real-time vintages.

A central fitted value near ordinary historical returns cannot rule out rationally varying discount rates, structural shifts in profitability, accounting changes, uncertainty about future earnings, or crisis-related changes in required compensation. Nor does the figure identify which fraction of the observed decline reflects those mechanisms rather than sentiment.

## Replication priorities and implication

To reproduce the article, obtain its dated spreadsheet or companion archive, document the October predictor series and fully realized twelve-year real-return observations, recover the earnings/dividend projection, estimate the same linear fit, and evaluate it at the October 24 closing price. Then report uncertainty with a method appropriate for overlapping outcomes and show the stated nonoverlapping comparison. Those inference steps are a proposed reconstruction standard, not claims that the commentary reports them.

The useful conclusion is narrowly framed: the scale of a recent drawdown is insufficient to classify the resulting valuation as cheap. Starting and ending valuations and the forecast horizon matter. Carroll's historical estimate offers a benchmark for long-horizon expectations, with substantial missing implementation and uncertainty detail, rather than an executable crisis-timing strategy.
