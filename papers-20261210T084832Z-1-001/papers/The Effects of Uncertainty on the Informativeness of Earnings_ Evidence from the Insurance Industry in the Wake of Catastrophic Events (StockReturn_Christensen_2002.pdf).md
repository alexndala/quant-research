# The Effects of Uncertainty on the Informativeness of Earnings: Evidence from the Insurance Industry in the Wake of Catastrophic Events

Theodore E. Christensen, *Journal of Business Finance & Accounting* 29(1)–(2), January/March 2002, pp. 223–255. [Source PDF](<../../Finance/StockReturn_Christensen_2002.pdf>). The complete thirty-three-page article includes all four tables, methodological endnotes, and references. The empirical sample is 1989–1992, not the publication year. Printed page references below equal PDF page plus 222.

## Why this matters

“Uncertainty” need not have one effect on an earnings announcement. If investors are uncertain about the underlying value of an insurer, a credible earnings report can be unusually informative. If the reported earnings number is itself noisy because claims reserves are difficult to estimate, investors should place less weight on it. The two effects can offset one another.

The paper’s contribution is an industry-specific design that tries to separate these mechanisms. It constructs a continuous estimate of each insurer’s exposure to catastrophe losses using geographic and line-of-business premiums, while controlling for historical claims-estimation error. Among 1,073 quarterly announcements for ninety-two publicly traded firms, the return–earnings-surprise relation is stronger when estimated catastrophe exposure is higher. This is evidence about the information content of announcements, not an announcement-trading strategy or a forecast of postannouncement drift.

For replication, the important components are the mapping from regulated insurance subsidiaries to publicly traded parents, the exposure formula, the historical reserve-error measure, earnings-forecast timing, two-day event returns, and the rank transformation. The article provides substantial detail but not enough to reproduce the complete original dataset without manual matching and external source methods.

## Hypothesis and theoretical mechanism

Section 2 draws on Anthony and Petroni’s adaptation of Holthausen–Verrecchia. It predicts an increasing earnings response coefficient, ERC, as uncertainty about fundamental value rises, and a decreasing ERC as earnings-signal noise rises. A catastrophe can do both: it changes expectations about losses, future premiums, capital requirements, and future cash flows, while also making current claims estimates less reliable.

A simple Gaussian-learning analogy clarifies the direction but is not the paper’s full theoretical model. If value has prior variance $\tau^2$ and an unbiased earnings-like signal has independent noise variance $\sigma_e^2$, the posterior weight on the signal is $\tau^2/(\tau^2+\sigma_e^2)$. Increasing fundamental variance increases that weight; increasing signal noise decreases it. The article does not supply the full underlying model equations or calibrate these variances. Its actual empirical test uses constructed proxies and earnings–return interactions, not this Gaussian formula as an estimated likelihood.

The hypothesis is therefore conditional: earnings become more informative with catastrophe exposure after accounting for the opposing noise mechanism. Exposure is a proxy for uncertainty rather than a direct estimate of a posterior variance. A larger expected loss can also change solvency, risk premia, reserve behavior, and the persistence of earnings; it does not isolate uncertainty by mathematical identity.

## Sample construction and event setting

Firms must have statutory accounting information on the National Association of Insurance Commissioners tapes, stock-price information in CRSP NYSE/Amex or Nasdaq files, and analyst earnings forecasts in I/B/E/S. The resulting 1989–1992 panel contains ninety-two firms and 1,073 quarterly announcements.

A simple SIC screen does not recreate the sample. Only forty firms have P&C SIC codes 6330 or 6331. Another twenty-nine are coded as insurance carriers, twenty-two of them life insurers, and twenty-three have non-insurance classifications, often because P&C operations are subsidiaries of diversified parents. The author manually traces NAIC groups to listed companies, verifies matches using Best’s insurance reports, Moody’s, and Compact Disclosure, and combines NAIC groups with a common publicly traded owner. No complete firm list, crosswalk, or matching code is published.

This matching is economically important. The dependent stock return belongs to the listed parent; the insurance premiums and reserve data may belong to multiple regulated subsidiaries. Incorrectly treating a subsidiary as a separate stock or failing to aggregate groups changes both exposure and denominator. Ownership adjustments also matter when the parent owns less than 100% of a P&C operation.

The setting has many unusually large insured events. Table 1’s historical listing gives Hurricane Andrew at \$15.5 billion insured losses in August 1992, Hugo at about \$4.2 billion in September 1989, the Oakland fire at \$1.7 billion in October 1991, Iniki at \$1.6 billion in September 1992, and Loma Prieta at \$960 million in October 1989. These are historical loss estimates in the cited industry fact books, not inflation-adjusted current loss estimates.

The industry’s catastrophe definition is an event with more than \$5 million in estimated insured losses. Table 2 contains roughly thirty-five events per year, but their magnitudes vary sharply. Quarterly aggregate losses range from \$162 million in 1989Q1 to \$17.43 billion in 1992Q3. Event frequency is not unusually different from the preceding decade; the magnitude of the largest events drives the uncertainty argument.

Some Table 1 and Table 2 event estimates differ because they use different fact-book vintages. The author explicitly explains Hugo’s \$4.200 billion versus \$4.195 billion and similar revised estimates for Loma Prieta and Oakland. A reproduction should preserve the chosen vintage rather than assume these are accidental data-entry discrepancies.

## Constructing the catastrophe-exposure proxy

For firm $i$ and accounting quarter $q$, sum over the quarter’s catastrophes $j$. The source’s exposure measure is

$
EXPOSURE_{iq}=\frac{\sum_{j\in q}GEOG\%_{ij}\left(\frac{NETPREM_{ij}}{AGGPREM_j}\right)AGGLOSS_j}{MKTVALUE_{i,t-2}},
$

with an additional adjustment for the parent’s ownership percentage in P&C subsidiaries. Here $t$ is the Wall Street Journal earnings-announcement date, so $t-2$ is two days before the event window.

$GEOG\%$ is the fraction of the insurer’s premiums written in states affected by event $j$. $NETPREM$ is its net premiums in affected insurance lines, subtracting premiums ceded to reinsurers. $AGGPREM$ is industry aggregate premiums in those affected lines. $AGGLOSS$ is the event’s estimated total insured loss. Numerator units are estimated dollars exposed to loss; division by listed common-equity market value produces a dimensionless fraction.

Geographic and business-line premiums come from the most recent annual NAIC report. Catastrophe losses come from Insurance Information Institute fact books. Ownership data come from Best’s insurance reports. The source does not publish event-by-event affected-state mappings, all subsidiary ownership histories, or exact data-availability dates for those annual reports and loss estimates. These must be assembled to reproduce the variable.

Endnote 13 scales affected lines according to their estimated sensitivity: allied lines 100%, commercial multiple peril 100%, earthquake 100% for earthquakes only, fire 100%, farmowners 95%, homeowners 90%, inland marine 70%, and automobile physical damage 40%. These weights are part of the operational definition, not freely estimated coefficients. A replica that simply sums all premiums would measure a different exposure.

The NAIC data report premiums by state and by line separately, without the full state-by-line joint distribution. Multiplying geographic concentration by overall affected-line market share is consequently an approximation. It can mismeasure exposure if the insurer’s line mix differs systematically across states. The measure also approximates economic insurance losses using premium shares, not policy-level insured values, deductibles, limits, reinsurance layers, or claims settlement data.

Scaling by parent market value is intended to reduce apparent exposure for diversified firms whose P&C segment is a smaller share of the whole. It also makes exposure larger for firms whose stock value has already fallen. The source does not identify a pure exogenous variance shock independent of this denominator or of the expected-loss level.

## Earnings noise, surprise, event return, and controls

NOISEARN is the standard deviation of prior claims-expense estimation errors disclosed in the latest NAIC statutory report, scaled by equity market value. The industry disclosure concerns development of past estimates over ten preceding years. This follows Anthony and Petroni’s approach, but uses statutory accounting rather than the annual 10-K GAAP disclosure.

The article does not give a complete reserve-development matrix formula, the precise development horizon selected for each past accident year, handling of fewer than ten years, or all consolidation rules. Those are necessary inputs for exact replication. NOISEARN is a historical estimation-error proxy, not a contemporaneously observed true earnings-noise variance. Its use as a control cannot guarantee all catastrophe-induced signal noise has been removed.

Unexpected earnings is

$
UE_{iq}=\frac{EPS^{actual}_{iq}-\overline{EPS}^{forecast}_{iq}}{P_{i,t-2}}.
$

Actual operating EPS comes from I/B/E/S Actuals; the mean analyst forecast comes from the Detail file and must be dated after relevant large catastrophes but before the earnings announcement. The denominator is the stock price two days before the WSJ announcement. Exact forecast-age limits, multiple-event handling, analyst inclusion, split adjustment, and the full tie/date convention are not supplied.

The outcome AR is a size-adjusted abnormal return over days $t-1$ and $t$. Each daily stock return is adjusted by the contemporaneous average return of its size decile, calculated separately for Nasdaq and NYSE/Amex. The source does not completely spell out whether the two daily adjusted returns are summed or compounded, or the exact decile reassignment convention. A replication should state these choices rather than replace the event study with a market-model residual.

Sensitivity controls are market value at $t-2$; PERSIST, the change in mean one-quarter-ahead EPS forecasts from before the current announcement to the thirty days afterward; the fraction of parent revenue from P&C operations in the most recent 10-K, denoted %PC; and BETA estimated over the preceding twelve months against an equal-weight market index. PERSIST is deliberately measured using postannouncement forecast revisions and is therefore not an ex ante trading signal. Return frequency and minimum observations for the beta estimate are not fully stated.

## Empirical specification and rank transformation

The raw-variable conceptual model is

$
AR_{iq}=a_0+a_1UE_{iq}+a_2(UE_{iq}EXPOSURE_{iq})+a_3(UE_{iq}NOISEARN_{iq})+u_{iq}.
$

The hypothesis is $a_2>0$; the noise mechanism suggests $a_3<0$. Extra controls enter as interactions with UE, since the object of interest is variation in the return–earnings slope. The baseline omits standalone EXPOSURE and NOISEARN terms; endnote 21 says adding them leaves the inferences unchanged but does not publish the resulting coefficients.

The main estimates are relative-rank regressions rather than OLS in the displayed raw units. Each variable’s rank is divided by $n+1$, and ranked outcome is regressed on ranked regressors. The article motivates this by skewness, outliers, and nonlinear return–earnings relations. It does not completely specify whether each raw interaction is formed and ranked as its own regressor or whether individually ranked components are multiplied, nor the ranking pool or tie method. These procedures differ and should not be conflated in a claimed exact reproduction.

Rank transformation reduces sensitivity to numerical extremes and imposes a different functional form; it does not automatically cure every form of heteroscedasticity, dependence, or omitted-variable bias. In particular, a rank interaction coefficient is not the raw-dollar derivative of price with respect to earnings. The reported 0.15 exposure coefficient cannot be multiplied by a one-percentage-point loss exposure to obtain a valid predicted stock return.

The source uses one-tailed significance thresholds for the directional regression tests. Endnote 23 says t-statistics recomputed with Froot’s covariance adjustment for within-firm observation dependence yield identical inferences. Those adjusted numerical t-statistics are not separately tabulated. Common catastrophe-quarter shocks across different firms can create another dependence dimension; the PDF does not report a modern two-way firm/date-clustered sensitivity analysis.

## Descriptive evidence and mechanism checks

Table 3 reports mean AR 0.0029, or 0.29%, with SD 5.07%, median 0.06%, and interquartile range −1.71% to 2.41%. Mean UE is −0.0056, median 0.0002, and SD 0.0701. Large negative surprises drive the difference between mean and median.

Mean EXPOSURE is 0.0029, or 0.29% of equity value, with median 0.06%, 75th percentile 0.22%, and SD 1.56%. Some observations after Andrew reach roughly 40% of equity value. Mean NOISEARN is 2.78%, median 0.88%, and SD 12.48%, indicating strong skewness. These are descriptive scaled proxies, not fitted probabilities of default or realized catastrophe-loss ratios.

Mean market value is \$2.803 billion versus median \$783.8 million. Average P&C revenue share is 61.5%, median 69.0%. Mean beta is 1.0057. The average forecast revision PERSIST is −\$0.03 per share, consistent with downward revisions during this eventful period.

Spearman AR–UE correlation is 0.3211, with displayed two-sided p 0.0001. Raw AR–EXPOSURE correlation is only 0.0421, p 0.1691; the hypothesis concerns an interaction with the earnings surprise rather than a larger unconditional positive return after catastrophes. UE is negatively correlated with exposure, −0.0788, p 0.0099, while absolute UE is positively correlated with exposure, 0.2590, p below 0.0001.

Exposure correlates with analyst forecast dispersion at about 0.33, p below 0.0001, and dispersion rises after catastrophes with p below 0.02. Endnote 9 defines dispersion using forecast SD divided by absolute mean forecast over twenty-trading-day pre- and postevent windows. The body’s wording can be read as mean absolute forecast, but the endnote specifies absolute mean; these denominators are not identical. Near-zero consensus forecasts also make the scaled measure unstable, and the source does not provide a denominator floor.

These checks support the exposure proxy’s relevance to uncertainty but do not establish that dispersion is a pure measure of fundamental uncertainty. The article itself reviews contradictory interpretations of forecast dispersion and treats the industry-specific construction as an improvement rather than a direct observation of beliefs.

## Main estimates and controls

Table 4’s first regression includes UE and UE×EXPOSURE. The coefficients are 0.21, t 3.34, and 0.13, t 2.05, with adjusted $R^2=0.1061$. Adding UE×NOISEARN gives UE 0.27, t 2.90; exposure interaction 0.15, t 2.23; and noise interaction −0.08, t −0.90; adjusted $R^2=0.1059$.

The primary result is positive directional evidence for the exposure interaction after controlling for measured noise. The baseline noise coefficient has the expected sign but is not statistically significant. It would be incorrect to describe this paper as strongly confirming both mechanisms in its principal specification.

The four additional controls are added in separate regressions, not all simultaneously in one published saturated specification:

| Added UE interaction | Exposure interaction | Its t-statistic | Added-control coefficient | Its t-statistic | Adjusted $R^2$ |
|---|---:|---:|---:|---:|---:|
| Market value | 0.14 | 1.98 | 0.02 | 0.36 | 0.1052 |
| Earnings persistence | 0.26 | 2.67 | 0.11 | 2.91 | 0.1199 |
| P&C revenue concentration | 0.14 | 2.07 | 0.18 | 1.35 | 0.1066 |
| Systematic beta | 0.13 | 1.87 | 0.06 | 0.83 | 0.1103 |

Under the table’s one-tailed convention, the exposure effect remains significant at 5% in these rank specifications. The corresponding noise interactions are −0.08, −0.21, −0.14, and −0.05, with t-statistics −0.84, −1.58, −1.34, and −0.56. Noise is only marginally significant in the persistence and concentration regressions.

The study compares its result with earlier evidence that very large earnings surprises can have lower response slopes because they are transitory or nonlinear. Since catastrophe exposure is associated with larger absolute surprises but a higher rank-based earnings response, the author interprets fundamental uncertainty as dominating that tendency here. This is an interpretation conditional on the proxy and rank model, not a formal nonparametric decomposition identifying all competing channels.

## Timing and robustness

Excluding 1992, including Andrew’s extraordinary loss quarter, reportedly gives nearly identical results. Excluding net-loss firm-quarters increases significance: UE and the exposure interaction both have p below 0.01, while the noise interaction remains insignificant. The source does not publish complete coefficients, sample counts, or standard errors for those exercises.

Quarter indicators interacted with UE account for time-varying industry earnings responses. Seven of fifteen are significant, and the exposure interaction remains positive and significant. Quarterly ERC increments correlate with the largest catastrophe loss at about 0.44, p 0.09; this aggregate check has only sixteen quarters and is weaker than a high-precision causal estimate.

Adding lagged-quarter exposure interacted with current UE yields an insignificant lagged interaction while the current exposure interaction remains positive at p 0.05. Current and lagged exposure correlate 0.5296, p below 0.0001. Replacing current exposure with lagged exposure also leaves the latter insignificant. These findings suggest limited persistence in this particular response measure, but do not prove all consequences of catastrophe uncertainty disappear at quarter-end.

The largest quarterly catastrophe precedes the earnings announcement by an average eighty days, median eighty-one. Adding UE×NUMDAYS gives a negative timing coefficient, p 0.0549, while the exposure interaction has p 0.0331. More recent catastrophes therefore coincide with stronger earnings responses, consistent with uncertainty dissipating before the announcement. The source does not report the timing coefficient’s magnitude.

Other reported checks use beta-adjusted returns, WSJ news counts as predisclosure-information proxies, exchange listing, and an alternative earnings-persistence measure based on a Foster earnings model. Most retain the main inference. A relevant exception is endnote 26: in ordinary raw-variable OLS, the beta-control specification loses significance of UE×EXPOSURE while UE×BETA becomes significantly positive. The main evidence therefore depends in part on the rank specification; the result is not invariant to every estimator and control choice.

## Reconstruction boundaries and practical interpretation

A faithful reconstruction starts with the insurer-parent crosswalk and most recent statutory reports, then builds quarter-specific catastrophe exposures with the exact line weights, geographic shares, ownership fractions, and event losses. Construct reserve-error SDs using a declared development convention; align analyst forecasts after catastrophes and before announcements; calculate the two-day exchange-specific size-adjusted return; then reproduce the raw interaction variables and rank regression with explicit tie rules. Report both the original one-tailed and appropriate dependence-adjusted inference.

The missing parent crosswalk, event-state/line mappings, reserve-error formula details, rank-interaction order, historical availability conventions, and most robustness output prevent a unique exact replication from the article alone. None should be replaced by invented sample-specific coefficients. There is no portfolio formation, turnover, transaction-cost experiment, trading lag, or out-of-sample performance claim to reproduce.

The main economic implication is that accounting information can become more relevant when an external event makes investors less certain about fundamental prospects, even if that same event makes claims accounting harder. The evidence is a positive association between catastrophe exposure and the earnings response in one regulated industry over sixteen quarters. It does not establish that catastrophes improve firm value, that noisier earnings are beneficial, or that exposure-based announcement trading earns abnormal returns after costs. Its strongest contribution is the explicit separation of uncertainty about the business from uncertainty about the signal used to value it.
