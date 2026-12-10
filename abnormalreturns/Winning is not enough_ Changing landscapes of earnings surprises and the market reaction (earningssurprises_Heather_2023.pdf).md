# Winning is not enough: Changing landscapes of earnings surprises and the market reaction

John C. Heater, Ye Liu, Qin Tan, and Frank Zhang. Working-paper version January 26, 2023; SSRN abstract 3853030. [Source PDF](<../../Finance/earningssurprises_Heather_2023.pdf>). The original filename spells “Heather,” while the author on the title page is Heater. This note uses the supplied version. Printed pages are one less than PDF pages after the cover; Table 3 is PDF page 52 and Table 8 is page 59.

## Why this matters

Beating a consensus analyst EPS forecast need not mean beating the market's actual expectation. If analyst forecast errors are predictable, investors can anticipate a positive error before the announcement. A reported one-cent beat can then be disappointing news. This paper documents a long-run increase in reported forecast errors alongside a downward shift in announcement returns and offers a simple adjustment to the consensus benchmark.

The innovative component is an earnings-error prediction model combining four own-firm lags, earlier-announcing industry peers, forecast revisions, and intervening returns. It predicts the bias in the consensus rather than discarding the consensus and forecasting earnings entirely from accounting characteristics. The paper then evaluates whether its residual surprise better aligns with announcement returns. It also shows implications for apparent earnings-management discontinuities and pooled earnings-response regressions.

The model is a proxy for expectations, not direct observation of investor beliefs. A residual near zero accompanied by an average return near zero is useful calibration evidence, but does not establish that every market expectation is rationally or fully captured. The reported predictive adjusted $R^2$ is 11.6%, leaving substantial firm-quarter uncertainty.

## Sample and key measurements

The main panel contains 453,408 firm-quarter observations from 1993–2021 with nonmissing forecast errors and announcement returns. Actual and consensus EPS come from I/B/E/S unadjusted files; fundamentals come from Compustat; returns and market equity come from CRSP. The start date avoids earlier inconsistencies between analyst forecasts and reported EPS. The report does not provide a complete executable security-linking protocol, detailed exchange/share-code filters, or a point-in-time database archive.

Let $A_{it}$ be actual quarterly EPS and $F_{it}$ the median consensus forecast before the I/B/E/S announcement date. Define

$
FE_{it}=A_{it}-F_{it}.
$

Both inputs are unadjusted for splits. Main results use dollar-per-share errors without price scaling; a one-cent surprise is $0.01$, not a 1% earnings surprise. A robustness version divides by stock price on the forecast date. Exact consensus snapshot selection and the cutoff between the last preannouncement forecast and announcement time are not fully specified. Intraday release timing matters for a tradable reconstruction even if a three-day event study is less sensitive.

Announcement return, $ARET$, is the three-day cumulative stock return less the corresponding value-weighted market return over trading days $[-1,+1]$, with day zero the I/B/E/S announcement date. It is market adjusted, not a multi-factor alpha. The text does not spell out whether “cumulative” is implemented as a sum of daily abnormal returns or a difference of compounded three-day returns; retain that as an implementation choice to reconcile with source code. No adjustment for concurrent revenue news, guidance, or other announcements is part of the baseline return definition.

Each year, variables other than stock returns and market value are winsorized at the 1st/99th percentiles. The model table's generic caption says all variables are winsorized; the explicit main-data exception for returns should be retained and investigated if reproducing exact coefficients. Full-year cutoffs use information unavailable early in the year, so a live prediction implementation should separately evaluate trailing or training-only cutoffs. Such a change is a robustness extension, not the reported design.

Table 1 gives mean/median $FE$ of 0.004/0.010 dollars per share, with quartiles −0.020 and 0.050. Mean/median $ARET$ are 0.001/0.000 in decimal-return units. Its standard deviation is 0.095, and its maximum is 5.989; returns are intentionally not winsorized. These extreme observations make verification of raw returns, splits, and event dates particularly important. Pearson and Spearman correlations between $FE$ and $ARET$ are 0.151 and 0.274.

## The new predictive model

For each calendar-quarter cross section, estimate

$
FE_{it}=a_t+\sum_{k=1}^4b_{kt}FE_{i,t-k}
+c_tFEPeer_{it}+d_tREV_{it}+e_tRET_{it}+\epsilon_{it}.
$

The explanatory variables are:

- Four preceding **quarterly** forecast errors. They exploit persistence in analyst biases or delayed adjustment to earnings information.
- $FEPeer$: the average error of firms in the same two-digit SIC industry whose announcements occurred earlier in the same calendar quarter. Same-day or future announcements must not enter. The article does not define a fallback when no peer has yet reported, a minimum peer count, or a special weighting scheme; “average” indicates the ordinary peer mean.
- $REV$: revision in the analyst forecast over the two-month preannouncement window, in EPS units. The source does not fully specify how endpoints are chosen if no forecast occurs exactly on a boundary.
- $RET$: market-adjusted stock return from two days after the prior quarterly announcement through two days before the current announcement. This avoids the immediate prior/current announcement windows. Return units are decimal fractions.

A simplified model removes $REV$ and $RET$, reducing missing-data attrition. Firm-quarter lags, announcement-calendar assignment, and the distinction between fiscal and calendar quarters must be explicitly maintained. The paper does not supply a rule for share-basis adjustment of lagged unadjusted $FE$ across a split, although it explicitly adjusts splits for separate seasonal-EPS robustness measures. That is another detail to resolve before calling a stock-level implementation exact.

Table 3 reports averages of cross-sectional coefficients, not a single universal model to apply unchanged through the whole sample:

| Input | Full model coefficient | t-statistic | Simplified coefficient | t-statistic |
|---|---:|---:|---:|---:|
| Intercept | 0.000 | 0.30 | −0.002 | −1.81 |
| $FE_{t-1}$ | 0.202 | 26.12 | 0.210 | 26.51 |
| $FE_{t-2}$ | 0.108 | 19.48 | 0.108 | 18.71 |
| $FE_{t-3}$ | 0.084 | 18.06 | 0.082 | 17.24 |
| $FE_{t-4}$ | 0.074 | 13.81 | 0.073 | 13.69 |
| $FEPeer$ | 0.254 | 19.37 | 0.281 | 20.07 |
| $REV$ | 0.087 | 8.66 | — | — |
| $RET$ | 0.066 | 18.68 | — | — |

Average adjusted $R^2$ is 0.116 for the full specification and 0.100 for the simplified one. If each own lag and the peer mean rises by one cent, the full-model prediction rises by $0.722$ cents: the sum of those five coefficients is 0.722. A 1% preannouncement return contributes $0.066\times0.01=0.00066$ dollars, or 0.066 cents, holding other inputs fixed.

For prediction in quarter $t$, use coefficients estimated in **quarter $t-1$**, multiplied by current available regressors. Do not use the table's full-period averages or coefficients estimated with current-quarter realized errors. The resulting forecast-error prediction $\widehat{FE}_{it}$ defines the adjusted earnings forecast and residual:

$
\widehat A_{it}=F_{it}+\widehat{FE}_{it},\qquad
UFE_{it}=FE_{it}-\widehat{FE}_{it}.
$

The appendix diagrams illustrate the identities: actual EPS can exceed consensus while falling short of adjusted expected EPS. A positive $FE$ and negative $UFE$ are therefore perfectly compatible.

The report says quarterly coefficient inference uses 118 quarters, although 1993–2021 contains 116 calendar quarters. It does not reconcile the extra estimation periods. Training dates and forecast-date assignments need to be recovered before reproducing the exact coefficient-series t-statistics. No regularization, machine-learning hyperparameters, rolling multi-year estimation window, or model-selection grid is part of the stated model; it is a sequence of cross-sectional linear regressions.

## Predictive coverage and calibration to market returns

The full model produces 353,591 predictions, approximately 78% of the main panel. The simplified version covers 362,243. Missing predictors therefore meaningfully alter coverage; the main descriptive sample and prediction sample should not be treated as identical.

Full-model predicted errors have mean 0.008 dollars and median 0.007; residuals have mean 0.000 and median 0.004. Simplified predicted/residual means are 0.006 and 0.001. These are pooled descriptive summaries, not evidence that every firm or year is unbiased.

Figure 3 shows predicted errors moving from around −1 cent in the 1990s to +1–2 cents in the 2010s and nearly 10 cents in 2021. The authors caution that the pandemic years may be exceptional. The residual mean is much more stable around zero. That observation reflects a bias adjustment but does not imply all realized forecast errors have become predictable.

Calibration uses two event-study tests. First, “around zero” means strictly between −0.005 and +0.005 dollars per share, roughly a half-cent band. For 30,520 observations with residual $UFE$ in that band, average announcement return is −0.01%, Fama–MacBeth t=−0.95. For 51,097 observations with raw $FE$ in the same band, average announcement return is −0.74%, t=−10.13. These percentages are relative to the main sample: approximately 6.7% and 11.3%, respectively.

Second, among 63,040 observations with $FE\ge0$ but $UFE<0$, mean announcement return is −0.49%, t=−7.75. This group is 13.9% of the main panel. It is the clearest illustration of “winning is not enough”: meeting the published analyst target can still accompany negative news relative to a predictable higher benchmark.

The two around-zero samples are not matched firm-quarters, so their mean-return difference is not by itself a causal effect of changing the benchmark. Other simultaneous news and selection can contribute. The authors report robustness to controlling for managerial guidance surprises, but provide no full result table for that check. A zero average return around the modeled zero is supportive rather than conclusive evidence of the market's latent expectation.

## Secular change in reported surprises and returns

Mean raw $FE$ is approximately −1 to −2 cents in the 1990s, +1 to +2 cents in the 2010s, and much larger in 2020–2021. Average market-adjusted announcement returns move from about +0.30% in the 1990s to about −0.30% in the 2010s, with important positive exceptions such as 2009 and 2020. The paper's description of a negative recent premium should not be read as a negative return in every recent year.

The composition of positive errors changes. Just-meeting frequency falls from roughly 17% around 2002 to under 5% by 2021; one-cent beats fall from roughly 14% to under 5%. Beats greater than five cents grow from high-teen percentages in the 1990s to about 30% in the late 2010s and around 45% in the pandemic years. Large misses remain closer to 20%, outside crisis spikes. A linear trend in the aggregate meet-or-beat frequency is insignificant, coefficient 0.00054 and t=0.67. The growth in average errors is primarily about **beat magnitude**, not a steadily rising probability of avoiding a miss throughout the whole sample.

Table 2 documents changing returns at fixed cent-sized errors. Just meeting earns approximately 0.0% in 1993 but −0.9% in 2019 and 2021. A one-cent beat earns 0.4% in 1993 and −0.7% in 2021. Two-cent beats fall from 1.3% in 1993 to −0.2% in 2021. These are historical group averages, not estimates of a current rule or a claim that one cent has the same economic scale across all stocks.

For each error category, regress firm-quarter $ARET$ on $TIME$, where 1993 is 1 and 2021 is 29. Standard errors are clustered by firm and year. Selected trend coefficients are −0.00044 for one-cent misses, −0.00035 for exact meets, −0.00034 for one-cent beats, and −0.00042 for two-cent beats. These imply declines of approximately 3.4–4.4 basis points per year in the three-day return. The large-beat category above five cents has coefficient −0.00024, t=−1.54, and is the notable nonsignificant exception. Its average beat size also rises, complicating a constant-news interpretation.

The source multiplies annual trend coefficients by 29 to describe its sample span; the difference between endpoint year codes is 28. Preserve that distinction when calculating fitted 1993-to-2021 endpoint changes rather than blindly repeating the inclusive-year multiplication.

## Comparison with a characteristics-based earnings forecast

The comparison adapts So (2013)'s originally annual model to quarterly EPS. Predictors include positive EPS and negative-EPS indicators at one- and four-quarter lags, positive/negative accruals per share, asset growth, a dividend indicator, dividends per share, book-to-market, and price. Asset growth and changes in net current assets less cash/short-term investments use four-quarter comparisons. The article delegates the complete underlying accounting construction to the cited model; it does not list every Compustat field or point-in-time availability rule.

The quarterly characteristics regression has average adjusted $R^2=0.713$. This is an EPS-level regression, so its fit must not be compared directly with the 0.116 fit of an **error** regression. Reported average coefficients include 0.314 on positive one-quarter-lag EPS, 0.563 on positive four-quarter-lag EPS, −0.171/−0.104 on their negative-EPS indicators, −0.029 on lagged book-to-market, and 0.002 on price.

Let $CFE$ be actual EPS less the characteristics-based prediction. Pooled mean absolute errors are 0.090 dollars for the new model and 0.184 for the comparator. But their coverage differs: 353,591 versus 262,199 observations. The paper reports a significant difference in annual average absolute errors, t=−16.36. A reproduction should also compare both on the exact common sample; the displayed pooled error difference is not already such a comparison.

Table 4C uses a common 245,773 observations for return regressions. Separate announcement-return slopes are 0.152 for $UFE$, t=25.61, and 0.043 for $CFE$, t=30.12; adjusted $R^2$ values are 0.044 and 0.016. In the joint regression, slopes are 0.140 and 0.012 with adjusted $R^2=0.046$. The equality test reports F=469.98. The text calls the joint slope ratio fourteen, but the rounded coefficients imply about 11.7; unrounded values or a draft discrepancy may explain the difference. The table also prints a joint-regression constant identical to the $UFE$ coefficient and t-statistic, an apparent duplication error. Do not implement that as a known intercept.

A larger slope alone does not prove greater correlation, since slopes depend on predictor scale and measurement error. The common-sample fit comparison and forecast-error evidence are more informative than the slope ratio alone. Moreover the new model starts from analyst consensus and uses recent peer information, while the comparator originates in an annual characteristics setting. The result establishes relative performance in this adaptation, not universal dominance over the original model's intended application.

## Robustness and qualifications

Firm fixed-effects trend regressions give a positive $FE$ trend of 0.0022 dollars per year, t=2.41, and an $ARET$ trend of −0.0003, t=−3.60. Listing cohorts are based on the first Compustat availability year: pre-1990, 1990s, 2000s, and 2010s including 2020–2021. This is an entry-into-database proxy, not necessarily the legal IPO date. Forecast-error trends are positive across cohorts, but announcement-return declines are insignificant for the 2000s and 2010s cohorts, with t=−1.45 and −0.06.

Annual terciles of size, lagged sales growth, and lagged profitability generally retain positive error trends and negative return trends after controlling for $FE$. The article's prose sometimes calls all size-group return trends significant, but Table 6's smallest-size group has t=−1.50. Industry results are heterogeneous: some sectors have insignificant or negative error trends, and several return trends lack conventional significance. Broad robustness should not be expanded into a universal statistically significant effect in every partition.

Seasonally differenced EPS and sales forecast errors do not have significant time trends. EPS differences are adjusted for intervening splits; sales forecast data start in 1998. These checks argue against explaining everything by a general increase in fundamentals. They do not independently identify strategic pessimism, managerial pressure, or analysts' incentives as the sole causal mechanism.

## Distributional discontinuity and earnings-response design

The paper tests whether a cent-sized bin around a small miss has fewer observations than expected from neighboring bins. For bin $j$, expected count is $(n_{j-1}+n_{j+1})/2$ and the unexpected count is its difference from $n_j$. The reported approximate variance is

$
N p_j(1-p_j)+\frac N4(p_{j-1}+p_{j+1})(2-p_{j-1}-p_{j+1}).
$

Divide the unexpected count by its estimated standard deviation for the paper's normal-reference statistic. This is its published approximation, not a clustered-panel resampling result. The peak bin at zero is especially problematic for a smooth-neighbor benchmark, so the authors emphasize the −0.01 bin.

For the pooled sample, the one-cent-miss bin has an unexpected frequency −1.90 percentage points, t=−31.75; the exact-meet bin has +3.49 points, t=50.08. In 1995 the corresponding **unexpected**, not actual, percentages are −2.47 and +4.99; in 2021 they are approximately zero and +0.60, with t=0.02 and 1.75. The small-miss discontinuity is insignificant in 2018–2021. The prose sometimes calls these unexpected values raw frequencies; the figure labels resolve the distinction. A disappearing local discontinuity does not establish that all earnings or expectations management has disappeared.

The earnings-response comparison finds an average time-specific slope of 0.106 versus a pooled slope of 0.071 for unscaled $FE$, a 33% difference relative to the former. For price-scaled $FE$, slopes are 0.770 versus 0.258, about 66%. Adjusted fit is also higher for the time-specific regressions. Intercepts trend downward; the scaled slope trend is insignificant, while the unscaled slope declines partly because of unusually low pandemic-period values.

The mechanism is omitted time variation: if mean surprises rise while baseline returns fall, pooling can flatten the estimated relation. This is not a theorem that Fama–MacBeth always gives an unbiased structural earnings-response coefficient. It averages different time-specific projections with different weights than pooled estimation, and can still face omitted news, endogenous expectations, and measurement error. Year fixed effects are a relevant pooled alternative, also noted by the authors. Their practical recommendation is shorter firm-specific estimation windows and explicit treatment of changing intercepts.

## Reimplementation priorities and investment limits

A useful replication should build a dated event panel; verify the last eligible consensus; compute unscaled errors and lagged errors on consistent share bases; exclude future and simultaneous peers; construct revisions and returns strictly before release; fit the prior-quarter cross section; and retain prediction-coverage flags. Reconcile the stated 118 quarters, return accumulation convention, empty-peer treatment, full-year winsorization, and the comparator's accounting/reporting lags before judging exact numerical agreement.

Then reproduce the around-zero and sign-disagreement event studies, common-sample forecast comparisons, cent-bin distributions, and time-specific return regressions. Report coefficient time variation and sensitivity to extreme returns. Fama–MacBeth t-statistics here rely on time series of estimated coefficients; no explicit Newey–West lag specification is provided, so temporal dependence handling cannot be assumed from the name alone.

This is not a trading backtest. $UFE$ uses actual reported earnings and is known only at release; the $[-1,+1]$ return includes a preannouncement day. A portfolio formed after observing the report cannot earn that entire window. Predictability of consensus error need not imply abnormal post-release profit, and the paper supplies no turnover, execution, borrow, or capacity analysis. The defensible takeaway is a better research benchmark for what constitutes an earnings surprise, with evidence of substantial historical benchmark drift, rather than a ready-made earnings arbitrage.
