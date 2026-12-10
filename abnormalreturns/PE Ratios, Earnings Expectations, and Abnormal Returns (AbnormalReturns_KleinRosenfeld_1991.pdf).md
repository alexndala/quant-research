# PE Ratios, Earnings Expectations, and Abnormal Returns

April Klein and James Rosenfeld. *The Journal of Financial Research* XIV(1), Spring 1991, pp. 51–64. [Source PDF](<../../Finance/AbnormalReturns_KleinRosenfeld_1991.pdf>). The local source is a fourteen-page scan; page references below use the printed journal pagination. Tables and the methodological appendix were inspected visually because OCR loses signs, column alignment, and parts of equations.

## Why this matters

A low price/earnings ratio does not identify a homogeneous investment opportunity. This study asks whether a second variable—the dollar level of analysts’ expected earnings per share—separates low-PE stocks with unusually strong subsequent returns from those without them. Its contribution is the intersection of two independently constructed rankings, coupled with evidence on earnings forecast errors and revisions. The strongest reported result is a January abnormal return of 4.46% for the intersection of the lowest PE and lowest expected-EPS quartiles during 1978–1985. The corresponding eleven-month cumulative abnormal return is only 1.49% and is statistically insignificant. The result therefore describes a seasonal conditional pattern, rather than a demonstrated persistent annual value premium.

The forecast evidence supplies a possible mechanism: analysts underestimate annual earnings most strongly for the same group, while large downward revisions later in the year accompany poor October returns. These associations help formulate a replication and a hypothesis about changing expectations. They do not establish that forecast bias causes returns or that a tradable strategy survives costs and modern risk adjustment.

## Signals, information dates, and sample construction

The sample begins with stocks followed by major brokerage analysts in the Lynch, Jones, and Ryan Institutional Brokers Estimate System, or IBES. The main restriction requires at least three annual earnings estimates. Firms must have December 31 fiscal year-ends, appear on the CRSP monthly returns tape, and have at least thirty months of returns preceding their first inclusion in a portfolio. Sixty months are used to estimate the market model when available. A footnote says that including stocks with fewer than three analysts leaves the results essentially unchanged, but supplies no separate estimates or counts for that test.

The initial ranking date is December 16, 1977. For firm $i$ and formation year $y$, define the two ranking variables as

$
PE_{i,y}=\frac{P_{i,\mathrm{Dec16},y}}{EPS^{\mathrm{reported}}_{i,y-1}},\qquad
EEPS_{i,y}=\operatorname{median}_{a}\widehat{EPS}_{i,y\mid a,\mathrm{Dec16},y}.
$

The numerator of PE is the December 16 closing stock price. Its denominator is reported EPS for the **previous** fiscal year: fiscal 1976 for the first formation date. Expected EPS is the median analyst forecast of the **current**, not next, fiscal year’s annual EPS: fiscal 1977 for the December 1977 formation. December 16 generally represents the last IBES reporting date for forecasts of that still-unreported December year-end. Consequently, this is not a forward-PE strategy and the second signal is neither forecast growth nor a forecast revision.

Each year, assign stocks independently to four PE quartiles and four expected-EPS quartiles. Subscript 1 denotes the lowest values; subscript 4 the highest. Form the sixteen intersections $G_{ab,y}=PE_{a,y}\cap EEPS_{b,y}$. Independent marginal sorts matter: sorting expected EPS separately inside each PE bucket would produce different groups and would not replicate the paper. The study repeats formation on December 16 of 1978 through 1984, producing eight annual cohorts with outcome months January through November of 1978 through 1985.

The eleven-month observation interval begins January 1 after formation and ends November 30. December returns and the period immediately following formation are not part of the reported CAR. Do not convert an eleven-month CAR into a calendar-year return or assume the portfolio is continuously invested from the December ranking date. The paper does not specify executable trade prices, funding of the intervening interval, or a full cash-account convention. It reports similar results when using September 16 as formation date, without tabulating them.

There is a material unresolved sample-count issue. Tables 1–2 and the prose label each marginal quartile as containing 395 stocks. The discussion of the sixteen intersections instead gives average membership ranging from 35.5 stocks in $PE_1/EEPS_2$ to 66 stocks in $PE_4/EEPS_1$. If all four intersection cells within a marginal quartile averaged no more than 66 firms, their combined average could not be 395. The source does not reconcile these statements, explain whether 395 is a pooled or otherwise counted quantity, or provide annual constituent lists. A replication should reproduce annual eligibility and report both unique firms and firm-year observations, rather than treat 395 as a verified annual cell count.

Other unresolved inputs include the precise security-type and exchange filters; handling of nonpositive reported or forecast EPS; missing, stale, or subsequently revised analyst data; stock splits across the price/EPS series; quartile tie-breaking; and treatment of mergers, delistings, and missing return months. The denominator is a dollar EPS level, which depends on share denomination and split adjustments. Economically equivalent firms can have different EPS simply because of their share counts. That feature makes consistent point-in-time adjustments essential and limits an interpretation of low EEPS as low aggregate profitability or pessimism alone.

## Abnormal-return model and inference

The appendix, p. 63, estimates an ordinary market model separately for each security and annual cohort using up to sixty monthly returns preceding January:

$
R_{i,t}=\widehat\alpha_{i,y}+\widehat\beta_{i,y}R_{m,t}+e_{i,t}.
$

$R_{m,t}$ is the CRSP **value-weighted** market-index return. Parameters are updated each year. The stated thirty-month minimum allows shorter histories than the preferred five years. No factor model for size, value, profitability, or momentum is used, and the specification is in realized returns rather than an explicitly stated excess-return CAPM. A modern multifactor alpha would be an additional test, not the published estimator.

For each group and event month, average residuals across the available securities with equal weights. Accumulate those monthly averages arithmetically:

$
AR_{g,t}=\frac{1}{n_{g,t}}\sum_{i\in g_t}e_{i,t},\qquad
CAR_{g,[t_1,t_2]}=\sum_{t=t_1}^{t_2}AR_{g,t}.
$

This CAR is a sum of residual returns, not a buy-and-hold compounded wealth difference. There is no market-neutral position construction, beta hedge implementation, turnover accounting, or short-side funding calculation. The tables aggregate the annual cohort outcomes over the eight-year period, but the exact weighting between years, especially with varying membership, is not documented sufficiently to reconstruct every reported standard error from the text alone.

The paper uses parametric, two-sided $t$ tests, with stars at 10%, 5%, and 1%. There is an additional issue in printed equation A4: the denominator appears as a sum of $s^2(AR_k)$ inside braces, without a visible square root; the accompanying prose describes these quantities as cross-sectional variances of individual residuals. Taken literally, this is not a dimensionally valid standard error for an average return. The appendix also does not make the division by the cross-sectional sample size explicit. Preserve the reported statistics as reported, but do not implement that printed expression uncritically.

For comparison, a conventional independence-based reconstruction would calculate an estimated variance of the group average, $\widehat{\operatorname{Var}}(AR_t)=s_e^2(t)/n_t$, and use the square root of the sum of these variances for a CAR when serial covariances are assumed zero. That is a clarification of what a standard calculation would require, **not** evidence that it exactly reproduces the authors’ code. Cross-security dependence and common calendar shocks require further covariance terms or a different inference design.

Footnote 7 says the authors use event-period residual variance and obtain virtually identical statistics when replacing it with the five-year estimation-period variance. Footnote 9 acknowledges that calendar clustering can bias the reported tests, then argues that industry diversification should keep residual correlations low; a cited average correlation of 0.06 is not an estimate of this sample’s complete covariance matrix. Even small positive correlations can matter in a large portfolio. Eight January observations also provide limited independent calendar-time evidence. The many portfolios and months are not accompanied by a multiple-testing correction.

## Main return results

Tables 1–2 provide the marginal sorts. All values below are percentage abnormal returns or percentage CARs; parentheses give the published $t$ statistic.

| Portfolio | January | January–March CAR | January–November CAR |
|---|---:|---:|---:|
| Lowest PE | 2.86 (3.03) | 4.50 (3.52) | 1.74 (0.41) |
| PE quartile 2 | 1.57 (1.72) | 3.47 (2.96) | 4.53 (1.26) |
| PE quartile 3 | 0.64 (1.32) | 1.61 (2.03) | 0.14 (0.08) |
| Highest PE | 0.25 (0.51) | 0.57 (0.81) | −1.06 (−0.61) |
| Lowest EEPS | 3.11 (3.36) | 5.16 (4.20) | 3.05 (0.92) |
| EEPS quartile 2 | 0.83 (1.11) | 2.38 (2.11) | 2.19 (0.55) |
| EEPS quartile 3 | 0.90 (1.45) | 2.02 (2.25) | 2.22 (0.74) |
| Highest EEPS | 0.45 (1.22) | 0.53 (0.88) | −1.15 (−0.47) |

The first-quarter concentration is pronounced, but it does not carry through to significant eleven-month CARs. Lowest PE has a March AR of 1.65%, $t=3.47$, and an October AR of −1.64%, $t=-2.90$. Lowest expected EPS has a March AR of 1.57%, $t=2.72$, and an October AR of −1.65%, $t=-2.32$. These negative October observations motivate the later forecast-revision analysis.

Before intersecting the two rankings, the authors examine the distribution of firms among the sixteen cells. Their Pearson chi-square association test is not significant at 10%. This is a failure to reject independence, rather than proof that PE and dollar expected EPS are statistically independent. It does indicate that the empirical sorts are not simply identical partitions in the supplied sample.

Table 4 reports the January interaction directly:

| PE quartile | Lowest EEPS | EEPS 2 | EEPS 3 | Highest EEPS |
|---|---:|---:|---:|---:|
| Lowest PE | 4.46 | 2.35 | 2.30 | 1.30 |
| PE 2 | 3.26 | 1.49 | 1.66 | 0.36 |
| PE 3 | 2.86 | 0.90 | 0.00 | −0.53 |
| Highest PE | 1.51 | −0.53 | −0.60 | 0.24 |

The last row’s second entry is **−0.53**, not the OCR reading −1.53; the table image establishes the sign and digits. Table 4’s prose gives 1.56 for the high-PE/low-EEPS cell, while the table and introduction give 1.51. The table value is used here, and the inconsistency remains a source qualification.

For the low-PE row, published January $t$ statistics are 2.99, 2.71, 2.92, and 1.77. For the low-EEPS column they are 2.99, 2.68, 2.43, and 2.93. Thus the economically large low/low January result is significant at 1% by the paper’s method, while low PE alone paired with high EEPS is significant only at 10%. The other cells away from the low-PE row and low-EEPS column are not significant at 5%.

The interaction adds economically meaningful separation. Within lowest PE, the difference between low and high EEPS is 4.46 − 1.30 = 3.16 percentage points in January. Within lowest EEPS, the analogous low-versus-high PE difference is 2.95 points. These are arithmetic contrasts calculated from the published means; the paper does not supply standard errors for those spreads. Significance of the component portfolios is not a test of significance of their difference.

Table 3 follows the four low-PE intersections through the other months. Their January–March CARs, in increasing EEPS order, are 7.02%, 3.68%, 3.91%, and 1.91%. Their January–November CARs are 1.49%, 3.94%, 4.66%, and −0.62%; none is significant at 5%. The strongest January portfolio therefore has the lowest positive eleven-month CAR of the first three cells. Its September AR is −1.73%, $t=-4.09$, and October AR is −2.74%, $t=-1.88$. A strategy that ignores the holding-window dependence could extrapolate the most attractive seasonal result into the wrong investment horizon.

## Earnings surprises: proposed January mechanism

Table 5 compares annual reported EPS with the median forecast made on December 16 of that same fiscal year. In consistent notation, the firm-level proportional forecast error is

$
FE_{i,y}=\frac{EPS^{\mathrm{actual}}_{i,y}-EEPS_{i,y}}{EEPS_{i,y}}.
$

Average these ratios over firms and the eight formation years; multiply by 100 to express percentages. Positive values mean realized earnings exceed the forecast. This is an average of individual proportional errors, not the proportional error of aggregate portfolio earnings. The distinction matters because low forecast denominators can amplify outliers.

For the marginal EEPS quartiles, mean errors are 29.6%, 5.0%, 0.7%, and −7.1%. Analysts substantially underestimate the lowest-dollar-EPS group and overestimate the highest. By PE quartile, the corresponding means are 13.5%, 4.5%, 3.0%, and 7.2%, which is not a monotonic PE pattern.

Within the lowest PE quartile, forecast errors are 42.8%, 8.0%, 6.7%, and −3.5% across increasing EEPS. Within lowest EEPS, the errors are 42.8%, 27.3%, 22.1%, and 26.2% across increasing PE. The low/low cell thus combines the largest proportional earnings underestimate with the largest January abnormal return. That is the central empirical alignment supporting the authors’ explanation.

The interpretation is that earnings become more clearly known around January and prices adjust upward when actual annual earnings exceed late-year expectations. However, the study does not align firm-specific announcement timestamps with daily returns, regress returns on surprises with control variables, or instrument forecast bias. Aggregate correspondence across cells cannot determine whether the news arrives in January, whether other seasonal forces drive both measures, or whether the result reflects low denominators, firm characteristics, and selection. The source itself presents earnings expectations as a partial explanation, alongside existing tax-loss-selling and trading-pattern explanations.

## Forecast revisions and the October reversal

Table 6 studies September 16 to November 16 changes in annual EPS forecasts during each **return year**, 1978–1985. These are subsequent observations for portfolios originally formed the previous December. Define

$
REV_{i,t}=\frac{EEPS_{i,\mathrm{Nov16},t}-EEPS_{i,\mathrm{Sep16},t}}{EEPS_{i,\mathrm{Sep16},t}}.
$

The source averages these firm-level ratios across group members and years. Negative means represent downward revisions. The low-PE marginal portfolio experiences −23.5%; the other PE quartiles have −5.7%, −8.3%, and −6.8%. By increasing expected-EPS quartile the figures are −17.6%, −12.7%, −5.1%, and −8.9%. All marginal groups are revised downward; the selected extremes are particularly exposed.

The low/low group’s revision is −38.4%, the largest decline among the sixteen cells. The other low-PE cells show −28.2%, −9.6%, and −17.7%. The authors interpret these reductions as responses to disappointing third-quarter earnings, which would help explain negative October returns. They note that forecasts released after October 16 and before November 17 generally appear as a November 16 IBES forecast.

This two-month revision statistic is not a signal available before October. It partly measures information arriving during or after the return month being explained. A replication must preserve that timing distinction: it is an ex post mechanism diagnostic, not an authorized predictive input to an October trade. The analysis also does not isolate the exact portion attributable to third-quarter announcements or provide formal causal identification of revisions’ effect on prices.

## Reimplementation priorities and practical limits

A faithful reconstruction needs archived IBES annual-estimate snapshots, actual EPS on compatible accounting and split-adjustment bases, December 16 historical prices, CRSP monthly total returns, and the value-weighted market index. Link records without using modern identifiers to retrospectively exclude failed firms. Maintain annual tables of eligibility, analyst count, usable history length, signal values, quartile membership, and later data availability. Resolve the source’s count discrepancy before interpreting differences in portfolio means as estimation error alone.

Reproduce the marginal and intersection sorts before testing alternative definitions. Estimate each security’s market model on the prescribed preceding history; freeze that model during its eleven-month event window. Store monthly equal-weighted residual averages and arithmetic CARs, separating January, first quarter, and January–November. Compute published-style statistics where possible, documenting assumptions needed to repair A4, and report calendar-time uncertainty as an additional analysis. The raw source does not specify the software, return-cleaning rules, or exact estimator behind every standard error, so bit-for-bit numerical reproduction cannot be promised.

Then reproduce the earnings-error and revision tables with their distinct fiscal-year indices. Audit extreme proportional errors, nonpositive denominators, split adjustments, and whether analyst forecasts or actuals have been restated. Do not winsorize silently: the original supplies no winsorization threshold. Report original and robust alternatives separately. Likewise, controls for market capitalization, stock price, liquidity, value, momentum, and analyst coverage would be informative extensions, but are not reported in this design.

There is no quoted bid–ask cost, commission schedule, capacity estimate, shorting assumption, out-of-sample holdout, or post-1985 validation. A gross January average cannot be adopted as an expected live trading profit. The credible takeaway is narrower and useful: test valuation jointly with the level and subsequent evolution of earnings expectations, preserve the exact forecast vintage and holding horizon, and distinguish an attractive seasonal conditional return from an economically and statistically validated implementable strategy.
