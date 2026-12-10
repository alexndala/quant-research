# The Delisting Bias in CRSP's Nasdaq Data and Its Implications for the Size Effect

Tyler Shumway and Vincent A. Warther, *Journal of Finance* 54(6), December 1999, 2361–2379. Source: [DelistingBias_Shumway_1999.pdf](../../Finance/DelistingBias_Shumway_1999.pdf). The 20-page PDF includes a JSTOR cover followed by the nineteen-page article. All six tables and the correction derivations were inspected. The analysis uses a historical CRSP vintage; the proposed imputation is not a statement about the coverage of every later database release.

## Why this matters

A portfolio backtest can retain the returns before a firm fails and silently omit the final loss when the stock disappears from its main trading venue. If this omission is concentrated among small, distressed firms, the data can manufacture an apparent premium for holding them. Removing firms with incomplete returns does not solve the problem: that can discard precisely the adverse outcomes the strategy must bear.

Shumway and Warther document this issue in historical Nasdaq data, collect postdelisting prices, add a liquidity adjustment, and repeat a size-portfolio analysis. Their contribution is both measurement and inference: the correction substantially lowers small-stock means and removes the reported statistical evidence for a Nasdaq size effect in their sample.

The paper's recommended −55% missing return is an estimate built from observed prices and explicit assumptions about unobserved firms. It is not an observed return for every delisting. Its significance is the demonstrated sensitivity of an anomaly to omitted losses, not a universal instruction to overwrite every delisting with a constant.

## Historical data and event classification

The initial audit uses all stocks in CRSP's Nasdaq daily database from 1972 through 1995, specifically the 1995 daily file. A delisting event is checked for an available delisting return. The text identifies codes 500 and 505–588 as performance-related and excludes 501–502, which represent moves to NYSE or AMEX. It treats historical “reason unavailable” distressed delistings as performance-related because older coding grouped distressed events together.

Table I also places SEC delistings with code 700 in its performance-related list, outside that stated numeric range. Reproducing its event totals therefore requires reconciling the table's explicit classification with the prose rule rather than mechanically assuming the range alone explains all observations. Mergers, exchanges, and venue migrations are economically distinct events. Announced liquidations are discussed separately because much of their information may already be reflected before delisting.

The table records 4,188 permanent performance-related delistings, with 99.8% of their delisting returns missing. Mergers number 2,463 and have only 0.9% missing; exchange events number 292 with 1.0% missing; moves to NYSE/AMEX number 1,476 with 0.7% missing. Liquidations have 71% missing, but the authors argue that prior announcements make the associated omission less predictably adverse.

The missingness is thus highly selective, not approximately random across all exits. Treating a missing return as zero implicitly asserts no incremental loss in the most distressed category while retaining merger gains much more completely. The economic direction of the resulting bias follows from that selection.

Table II covers 1973–1995 and includes temporary exits. It reports an average 220 performance-related Nasdaq delistings per year, against about 3,931 listed firms, or 5.6%. The corresponding NYSE/AMEX figure cited from earlier research is 1.2%, giving the approximate 4.7-fold frequency comparison. That ratio concerns event incidence; it is not a complete decomposition of average portfolio-return bias because loss magnitudes and holdings weights also matter.

## Are the losses already anticipated?

If the entire delisting effect were known and incorporated before the last observed exchange price, missing subsequent returns might be small. The authors inspect Bloomberg company news for 159 firms delisted for performance reasons in 1993. Two stories indicate a predelisting announcement, 41 explicitly describe surprise, 81 contain company news without a delisting mention, 28 have no located stories, and seven describe an impending merger or liquidation.

This supports concern that the terminal exchange record does not reliably capture the subsequent event. It is not proof that investors had no expectations of distress: news coverage is incomplete, and a missing announcement differs from an unforeseeable deterioration. The test helps motivate collecting postdelisting values rather than assuming all relevant price changes precede the recorded exit.

## Temporary exits and future information

The authors locate 869 temporary delistings with missing interval returns. A firm later appears again on Nasdaq, sometimes after a long gap; 595 gaps exceed ten months and one exceeds twenty years. The historical CRSP policy described in the paper often omits interval returns when trading stops for more than ten periods, with some omissions even for shorter gaps.

Simply comparing the prices before and after relisting is unsafe. The firm may have reorganized, old equity may have become worthless, or a reverse split may make the raw prices incomparable. The fact that a particular disappearance later turns out to be temporary is also future information. A contemporaneous portfolio cannot assume that favorable resolution at the exit date.

The baseline therefore applies the same missing-return treatment to temporary and permanent performance-related exits. There are 4,179 permanent events missing returns plus 869 temporary gaps, giving 5,048 omissions to address. The temporary classification is necessarily coarse because these intervals lack the same explicit delisting codes. The paper later repeats the size analysis leaving temporary gaps uncorrected as a sensitivity check.

## Recovering postdelisting values

The price-recovery study uses a narrower set of 3,330 permanent delistings from 1977 through June 1994. Pink Sheets summaries are unavailable to the authors before 1977, and ending in mid-1994 allows at least four subsequent semiannual issues to search. The sources are semiannual Pink Sheets, Bloomberg, and the Directory of Obsolete Securities.

When multiple dealer quotes exist, the constructed price averages the highest bid, lowest bid, highest ask, and lowest ask. Use the first located quote within two years of delisting; observations with no price within that interval are dropped from the directly priced group. Outliers are investigated for reorganizations and reverse splits. Identified splits are adjusted. Unidentified reverse splits can make apparent subsequent prices too high, biasing recovered returns upward.

For firms absent from the quote source, the directory identifies 201 securities becoming worthless within five years of exit, to which the authors assign −100%. Overall they obtain 2,107 returns, about 63% of the 3,330-event sample. The mean recovered return is −26.3%, median −30.0%, and mean t statistic −20.87. The distribution has a mass at complete loss and a positive upper tail.

The first postdelisting quote can occur long after the exit. These observations do not all measure a one-day event return at a common horizon. Quotes in the historical Pink Sheets are also not guaranteed executable prices. Those limits matter when interpreting the recovered observations as wealth realizable immediately after delisting. They nevertheless provide direct evidence against assuming no loss simply because the main database stops reporting.

## Unfound firms: the key missing-data assumption

The unlocated 37% are unlikely to be a random sample of the found firms. A complete disappearance from available records may indicate more severe distress. Assigning all of them the found mean could therefore be too favorable; assigning all of them −100% could be too severe.

The baseline assumes half of the unlocated firms resemble the found group and half become worthless. The mean return for the first half is −26.5%, a category-frequency-weighted mean, slightly different from the directly found overall −26.3%. The calculation is

$
\bar R_{post}=0.63(-0.263)+0.37[0.5(-1)+0.5(-0.265)]\approx-0.40.
$

This gives an estimated roughly 40% price loss before the liquidity adjustment. The half-worthless assumption is not estimated from an identified selection model and no posterior or confidence distribution for it is provided. The authors use sensitivity cases rather than claim exact knowledge of the unobserved firms.

That distinction should remain visible in replication. The paper establishes that omitted outcomes are adverse and materially important. Its exact average correction additionally depends on unobserved recoveries, quote availability, and how delayed prices approximate a liquidation value.

## Liquidity adjustment and the −55% correction

For 320 firms with both postdelisting quotes and a pre-exit quote in at least one of the last three listed days, the mean relative spread increases from 0.41 to 0.82. Relative spread is $(ask-bid)/[(ask+bid)/2]$: these figures mean 41% and 82%, not 41 and 82 basis points. Medians rise from 0.33 to 0.86.

If pre-exit midpoint is $P$, its bid-side value is $P(1-0.41/2)=0.795P$. After a 40% midpoint loss and the larger spread, bid-side value is $P(1-0.40)(1-0.82/2)=0.354P$. The estimated investor loss relative to the pre-exit bid is

$
R_{corr}=\frac{0.354P}{0.795P}-1\approx-0.555.
$

The recommended rounded imputation is −55%. It measures a bid-to-bid wealth change, incorporating both price deterioration and reduced liquidity. It is not a midpoint-to-midpoint return plus an arbitrary extra percentage fee. The choice of a pre-exit liquidation benchmark also matters when combining this correction with a particular strategy's recorded prices.

Using actual bid-to-bid observations for the smaller quote-matched subset gives a mean near −41% before accounting for unfound firms and worthless equity, leading to a similar final correction. This is a useful internal cross-check, but not an independent random sample of all missing events. Quoted and effective spreads differ, and nonfirm postdelisting quotations create additional uncertainty.

## The generalized formula and a printed algebra error

Let $F$ be the fraction with found returns, $R_F$ their mean, and $S_0,S_1$ the pre/post relative spreads. Under the simplifying assumption that half of the unfound group has return $R_F$ and half loses everything, the coherent expression is

$
R_{corr}=\frac{[F+0.5(1-F)](1+R_F)(1-S_1/2)}{1-S_0/2}-1
=0.5(1+F)(1+R_F)\frac{1-S_1/2}{1-S_0/2}-1.
$

This follows from Eq. (4) on printed p. 2376. The simplified Eq. (5) instead prints $1-R_F$ and omits the final minus one. It cannot be used as a return formula as written. Keeping the gross recovery factor $1+R_F$ and subtracting one after the ratio repairs the expression.

The aggregate calculation also multiplies representative recovery and spread terms. In heterogeneous data, the mean of a product need not equal the product of means. The paper's bid-to-bid check partly addresses this concern, but does not identify every dependence between recovery, missingness, and liquidity. The constant correction is an empirical approximation, not a security-level pricing theorem.

## Applying the correction without double-counting

The recommendation applies where a relevant delisting loss is missing, not where an observed return is available. Retain actual recorded losses when present, including complete losses, and classify the economic exit reason before imputing. Do not charge the −55% loss on ordinary trading days, on all mergers, or on every exchange migration.

The paper warns that a later historical monthly CRSP field called a delisting return can contain only the partial-month change from the previous month end to the last exchange price. That is not necessarily the postdelisting loss being recovered here. Field names alone are therefore insufficient; audit their economic interval and database-vintage definition.

When a regular partial-period return and a nonoverlapping terminal delisting return both apply, their gross returns compound: $(1+r_{regular})(1+r_{delist})-1$. Adding percentages or replacing an already complete return can create a second bias. This is an accounting requirement for a coherent reconstruction; the exact insertion date and every daily-to-monthly convention used in the article's program are not supplied.

The historical estimate should not be applied blindly to a later database that already contains revised terminal returns. A replication must inspect its own vintage and missingness before deciding which observations need imputation. The article supports a data audit and calibrated sensitivity analysis, not automatic overwriting of all missing-value codes irrespective of their meaning.

## Size-portfolio experimental design

Each year assign Nasdaq stocks to twenty portfolios by market capitalization measured at the end of the previous year. Calculate equal-weighted monthly stock returns within those fixed annual size groups, first using the unmodified daily-file-based data and then after imputing the missing permanent and temporary event returns. Portfolio one represents the smallest five percent of firms.

The baseline comparison uses 1972–1995. The average capitalization of the smallest group is about USD 1.1 million, compared with roughly USD 1.071 billion for the largest. These historical microcapitalization portfolios are very different in liquidity and exit incidence; their means are not evidence of easily tradable, costless long–short profits.

To test differences in means, the authors stack each portfolio's monthly return series with a monthly average-return series and regress on a constant plus twenty portfolio dummies. Individual dummy t statistics compare portfolio means with the aggregate reference; an F statistic tests the joint differences. The text does not fully specify a cross-sectional/dependence-robust covariance calculation for this stacked panel. The reported tests should be attributed to the source's implementation rather than relabeled modern clustered tests.

The study does not estimate a new multifactor risk model or optimize a strategy. It revisits an earlier size-portfolio result under corrected realized returns. Its primary experimental contrast is the same portfolios and sort rule before versus after missing-loss treatment.

## Main estimates

In the smallest portfolio, performance-related delistings occur at about 2.95% per month. The next groups have frequencies 1.59%, 1.15%, and 0.87%, while the largest has about 0.05%. A constant event loss therefore has a strongly size-dependent effect on average returns even if the conditional loss itself does not vary with size.

Table IV shows the smallest group's mean monthly return falling from 3.79% to 1.97%, a reduction of about 48%. Its mean-difference t statistic falls from 4.83 to 1.86. Group two falls from 2.52% to 1.56%, with t statistic 2.36 to 1.05. The largest group changes only from 1.09% to 1.06%.

The joint F statistic falls from 3.52 with p value 0.0001 to 0.58 with p value 0.930. Thus the corrected sample does not reject equal mean returns across the size portfolios under the reported test. It does not prove that the true premium is identically zero or that all size-related expected-return hypotheses are false. The result is a major loss of empirical support in this data and design.

For 1973–1985, the smallest group's mean changes from 2.87% to 1.26%; the reported joint F falls from 0.99 to 0.08. For 1986–1995, it changes from 4.98% to 2.44%, with F falling from 3.72 to 0.78. The authors therefore reject a simple story that the corrected Nasdaq effect existed early and merely disappeared later. Their conclusion is confined to the sampled Nasdaq history, rather than a theorem about every exchange or future period.

## Sensitivity and bid–ask bounce

Leaving temporary exits uncorrected raises the smallest-portfolio mean to 2.23% but leaves the joint test insignificant, with F 0.82 and p 0.685. Treating all unfound firms as worthless produces a more negative recommended event correction, approximately −66%; treating them all like found firms produces approximately −43%. Table V reports insignificant joint size tests in both cases, with p values 0.998 and 0.502. This is the main robustness argument for the mean-return inference despite uncertainty in the exact imputation.

The authors also compute annual buy-and-hold returns to reduce the separate bid–ask-bounce bias studied by Blume and Stambaugh. Sort annually as before, compound each stock's monthly returns, and replace postdelisting months with returns on the broad CRSP value-weighted market index. Convert the annual result to an equivalent compounded monthly rate for display.

Under that convention, the smallest group's displayed mean declines from 2.90% to 1.85% with correction. Joint F changes from 1.19, p 0.258, to 0.18, p rounded 1.00. An annual buy-and-hold measure and a monthly equal-weight rebalanced portfolio are economically different constructions; the comparison is a robustness exercise, not an identical strategy at a different reporting frequency.

Table VI examines whether the found fraction, found return, and spread-adjustment ratio vary systematically with size. Evidence is sparse for larger groups: the quote-matched size analysis has only 241 observations, with no observations in several large-stock groups. The authors find no clear systematic size pattern and use one correction. Absence of a detectable pattern in such small cells is not proof of exact equality of conditional losses across sizes.

## Interpretation and research limits

The evidence challenges explanations that treat the historical small-Nasdaq mean premium as compensation for distress risk. Small stocks are indeed more likely to exit badly, but omitting those losses creates part of the apparent reward for holding them. This does not establish a causal refutation of every risk-based size model: the study is one historical exchange sample, uses imputed outcomes, and tests particular portfolio mean differences.

It also enlarges a historical NYSE-versus-Nasdaq return-differential puzzle because the missing-loss correction is more severe for Nasdaq. The paper discusses that implication without resolving it. A corrected return database can overturn one explanation while leaving other economic questions open.

A serious replication needs the archived CRSP vintage, code mappings, permanent and temporary event definitions, recovered quote dates and identifiers, reverse-split adjustments, missing-firm assumptions, spread sample, portfolio sort boundaries, and reinvestment accounting. No complete machine-readable event file or analysis code accompanies the supplied PDF. Delayed quotes, unreliable OTC execution, and unavailable firms remain material limitations.

The durable lesson is to preserve the economic path through disappearance from a database. Known terminal losses, missing terminal losses, and incomplete partial-month returns are different objects. Before interpreting a small-stock or distress backtest as a premium, reconstruct those objects and show how inference changes under defensible alternatives. Here that exercise turns a statistically strong uncorrected pattern into an insignificant corrected one, demonstrating how return measurement can dominate the apparent economic anomaly.
