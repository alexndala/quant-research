# Cross-Sectional Volatility and Return Dispersion

Ernest M. Ankrim and Zhuanxin Ding, *Financial Analysts Journal* 58(5), September/October 2002, 67–73. Source: [Dispersion_AnkrimDing_2002.pdf](<../../Finance/Dispersion_AnkrimDing_2002.pdf>), nine PDF pages. The PDF inserts two issue-summary pages after article page 67; article pages 68–73 are PDF pages 4–9. All pages, Appendix A, notes, and numerical exhibits were read with local OCR. Tables and the appendix were verified visually. The issue summaries about other papers are not part of this study's evidence.

## Why this matters

A wide spread between successful and unsuccessful active managers does not necessarily mean that managers have become more skilled, more reckless, or more different from one another. The market can make the same active positions pay off more dramatically when returns across sectors become more dispersed. This paper links that cross-sectional opportunity/risk environment to the contemporaneous distribution of manager outcomes.

Its contribution is a weighted sector-return dispersion measure, an exact conditional second-moment decomposition, and descriptive comparisons across U.S. large and small caps, Canada, Japan, and the U.K. It is not a causal test of unchanged manager holdings or a validated forecasting model for manager performance. Its strongest empirical result is the correspondence between rising sector dispersion and much wider historical manager-return ranges around the technology bubble.

## Measurement: cross-section versus time series

Let $r_{i,t}$ be the return of sector $i$ during month $t$, and $w_{i,t-1}$ its beginning-of-month capitalization weight, summing to one. The market return is $r_t=\sum_iw_{i,t-1}r_{i,t}$. Appendix A defines squared cross-sectional volatility as

$
D_t^2=\sum_{i=1}^nw_{i,t-1}(r_{i,t}-r_t)^2
=\sum_iw_{i,t-1}r_{i,t}^2-r_t^2.
$

Its square root has return units. This weighted population dispersion uses no sample degrees-of-freedom correction across sectors. The weights are lagged: using end-of-period weights would overweight sectors after their returns were observed and change the statistic. A consistent market return must be built from the same sectors, weights, currency, and return definition for the algebra to reconcile.

This statistic is observed once the period's returns are known. It is not a forward risk forecast simply because it is labeled volatility. Nor is it the historical standard deviation of market returns over, for example, a sixty-month rolling window. A market can have a large common return shock and zero sector dispersion if all sectors move together. Conversely, sectors can move sharply in opposite directions while the aggregate market return is small.

The main U.S. implementation uses twelve Russell 1000 sectors. The other markets use their respective local index sectors, including FTSE for the U.K. and Russell/Nomura for Japan. The footnote's Canadian index label appears inconsistent—it calls the 300-stock Canadian index “Tokyo Stock Exchange 300.” Exact vendor identifiers and constituent mappings should be resolved rather than treating that label as a usable data specification.

An inserted issue synopsis mentions S&P 500 data from November 1989 to December 2000, whereas the main article's figure and footnote specify Russell 1000 sectors and a longer history. For reconstructing the displayed exhibits, prioritize their own captions and the main methodology. The supplied PDF does not reconcile the synopsis with the final article.

## Exact conditional decomposition

Condition on information at $t-1$, so weights are known. Write $\mu_i=E_{t-1}[r_{i,t}]$, $\mu_m=\sum_iw_i\mu_i$, sector variance $\sigma_i^2$, and market variance $\sigma_m^2$. Expanding each squared sector-minus-market return gives

$
E_{t-1}[D_t^2]
=\sum_iw_i\sigma_i^2-\sigma_m^2
+\sum_iw_i(\mu_i-\mu_m)^2.
$

To obtain this, note that the weighted sector/market covariance is $\sum_iw_i\operatorname{Cov}(r_i,r_m)=\operatorname{Var}(r_m)$. In the expansion, one market-variance term remains after subtracting twice that covariance. The final term is dispersion in conditional expected returns. The formula concerns the expected **squared** dispersion; taking its square root does not give $E[D_t]$ without another approximation.

The identity is an accounting result under consistent weights, not an estimated causal model. It does not by itself show that mean-return dispersion is constant, or that all increases in realized dispersion reflect variance changes. The authors regard the mean-dispersion component as relatively stable and focus on sector variances and correlations. That assumption is interpretive rather than independently tested in the article.

For scale, consider an illustrative equal-weight, twelve-sector model with equal conditional variance $\sigma^2$, equal expected returns, and common correlation $\rho$. Then $E[D^2]=(11/12)(1-\rho)\sigma^2$. Higher sector volatility raises dispersion at fixed correlation; lower correlation raises dispersion at fixed sector volatility. This example makes the mechanism explicit but is not the covariance structure estimated by the source. In the general case, the relevant correlation changes are weighted by sector risks and weights; no single unweighted average correlation is enough to reconstruct the statistic.

## Why manager outcomes can spread out

For a fully invested manager holding benchmark constituents, let $a$ be active weights with $\mathbf1'a=0$. Its active return is $a'r=a'(r-r_m\mathbf1)$. If all constituent returns equal the benchmark return, every such active return is zero, regardless of how aggressive the allocation is. As cross-sectional payoffs diverge, those positions can earn larger positive or negative outcomes.

The size of an individual manager's result still depends on alignment, not just the scalar dispersion. For benchmark weights $w_i>0$, weighted Cauchy–Schwarz gives the useful illustrative bound

$
|a'(r-r_m\mathbf1)|\le
\left(\sum_i a_i^2/w_i\right)^{1/2}D.
$

This derivation clarifies the economic argument without asserting an exact equality. Equal dispersion can coexist with very different manager returns if the dispersion occurs in different sectors or manager bets rotate. The paper does not estimate a common aggressiveness parameter from holdings or identify a stable proportionality coefficient between $D$ and manager quantile spreads.

Sector dispersion also omits stock-selection differences within sectors. A sector-only model cannot attribute all cross-manager variation when managers have different individual-stock positions, styles, cash, leverage, or off-benchmark assets. The zero-dispersion thought experiment applies to identical returns across every security being held; zero sector dispersion alone need not eliminate within-sector selection returns.

## Historical design and sample conventions

Manager dispersion is the difference between annual returns at the 95th and 5th percentiles in Frank Russell's manager universes, rather than the maximum-minus-minimum range. This reduces sensitivity to single extreme observations, while still being a tail-range statistic rather than standard deviation or tracking error. U.S. large-cap examples focus on the large-cap market-oriented universe.

Figures compare rolling four-quarter manager outcomes with a twelve-month combination of monthly cross-sectional volatility, described in Figure 3 as a rolling twelve-month average. Adjacent observations overlap heavily and are not independent. The exact implementation of “combined” volatility in the early figure, month-end alignment, return compounding, and treatment of incomplete histories is not fully specified. A reproduction should distinguish an arithmetic average of monthly standard deviations from the square root of an average of monthly variances; they are not interchangeable.

The main historical comparison is 1990–1998 against the technology-bubble period and a 2001 update. Japanese sector history extends to 1980, allowing a longer comparison. The article provides no regression specification, formal standard errors, bootstrap confidence bands, predeclared break test, or out-of-sample validation. The manager-universe details needed for exact reconstruction—entry/exit rules, survivorship treatment, fee basis, and number of managers per date—are also not supplied.

## Numerical findings

For U.S. large-cap managers, the 95th-minus-5th annual-return spread generally lies around 10–30 percentage points during much of 1988–1998, then reaches about 66 points in March 2000. The main text also reports a 44-point range in December 1998, showing that the simple historical band is not an exact bound. Dates and statistics from different figures should not be merged into a single repeated observation.

Across 1986–1997, the average smoothed cross-sectional volatility is 2.6%, and manager dispersion averages 20.7 percentage points. For the year ending December 1999, the figures are about 5.0% and 50 points; by June 2000, they are 6.1% and 61.6 points. This correspondence is economically large, but the article does not use it to estimate how much of manager dispersion is uniquely explained after controlling for changes in bets or universe composition.

Table 1 compares annual average manager spreads in 1990–1998 with the four quarters ending June 2000. Despite the row label “1999–2000,” the latter is a specific trailing year, not a two-year average:

| Market | 1990–1998 average spread | Four quarters through June 2000 |
|---|---:|---:|
| U.S. large cap | 18 percentage points | 60 percentage points |
| U.S. small cap | 34 | 97 |
| Canada | 17 | 49 |
| Japan | 26 | 70 |
| U.K. | 16 | 30 |

The increase is broad, ranging from roughly 1.9 times in the U.K. to 3.3 times for U.S. large cap. Wider ranges describe more extreme realized winners and losers; they do not show that the better managers acquired persistent skill or that the worse managers made larger active allocations.

Table 2's mean cross-sectional volatilities rise from 2.8% to 5.9% in U.S. large cap, 2.7% to 6.2% in small cap, 3.8% to 7.1% in Canada, 3.5% to 6.7% in Japan, and 3.3% to 6.2% in the U.K., comparing 1990–1998 with 1999–2000. The 2001 values remain elevated. There is a source inconsistency: Table 2 gives U.S. large-cap 2001 volatility 5.6%, whereas Table 3 reports 6.2% for its corresponding total-market row. No explanation is supplied; retain the discrepancy rather than silently selecting one as the definitive estimate.

Japan's longer history shows that a high-dispersion environment is not unique to the late 1990s. The twelve-month average ending June 1987 is 9.47%, exceeding the recent 2000 peak of 8.64%. That establishes an earlier Japanese episode. It does not establish an unobserved matching episode in every other market; the authors' extrapolation to other countries is conjectural because their data histories are shorter.

## Excluding technology

The paper recomputes dispersion without technology sectors. For U.S. large and small caps, this corresponds to removing the technology sector; other markets require broader judgmental groupings. The U.K. definition includes telecommunications, technology hardware, software/computer services, media/photography, information-technology-related electricity, and electrical/electronic equipment. Japan uses precision instruments, electrical appliances, and communications; Canada uses industrial products and communications/media. These heterogeneous classifications are historical vendor choices, not a common modern sector taxonomy.

Table 3's ex-technology mean dispersions increase from 2.6% to 4.5% for U.S. large cap, 2.5% to 5.4% for small cap, 3.9% to 6.0% for Canada, 3.5% to 6.5% for Japan, and 3.2% to 5.2% for the U.K. These are increases of about 73%, 116%, 54%, 86%, and 63%. The growth is therefore not confined to technology. That exercise does not prove technology is causally irrelevant: correlated moves in nontechnology industries can still reflect the same economic shock.

Reconstruction also requires a normalization decision after exclusion. Reweighting remaining sectors to sum to one and recomputing their market mean produces a clean ex-technology dispersion; keeping original weights or the original all-market mean answers another question. The PDF does not provide the exact code for this step. The comparison should document the chosen convention and its sensitivity.

## Implications and limits

The authors suggest that managers reassess whether their existing bets are appropriate when the payoff environment becomes more dispersed. But reducing positions after observing high dispersion can also leave the strategy too close to the index if dispersion subsequently subsides. No optimal dynamic scaling rule is estimated or tested. The paper's observation that recent dispersion remained high in 2001 is not a current forecast and should not be presented as one.

The proposed causes—retail participation, cheaper trading, financial innovation, focused corporate structures, younger public companies, compensation, leverage, and discount-rate shocks—are hypotheses. The article explicitly says it does not know the cause. Its data show contemporaneous patterns and several robustness comparisons, not an identification strategy separating those mechanisms.

For manager evaluation, a useful application is to condition the interpretation of extreme outcomes on the opportunity environment and investigate whether bets actually changed. Do not infer skill merely because the best result is unusually high in a high-dispersion year. Conversely, this study does not establish that all winners are lucky or that every manager's performance should be divided by one sector-dispersion number. A holdings-based covariance model is needed to distinguish changing exposures, changing risks, and forecasting skill.

To reproduce the evidence, first reconcile sector returns and beginning weights to each local index; compute $D_t^2$ and its square root; implement the stated twelve-month smoothing explicitly; and reproduce manager annual-return quantiles with a stable universe policy. Then match the country tables, exclusion definitions, and the Japanese 1987 comparison. Report overlapping-window uncertainty and the 2001 inconsistency. The exact appendix identity is reusable; the empirical mapping from that measure to manager dispersion remains descriptive and specific to the supplied historical samples.
