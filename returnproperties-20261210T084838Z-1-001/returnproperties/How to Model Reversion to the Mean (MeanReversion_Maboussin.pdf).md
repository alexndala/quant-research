# How to Model Reversion to the Mean

Michael J. Mauboussin, Dan Callahan, Bryant Matthews and David A. Holland. Credit Suisse, Global Financial Strategies, September 17, 2013. Subtitle: *Determining How Fast, and to What Mean, Results Revert*. [Source PDF](<../../Finance/MeanReversion_Maboussin.pdf>). All 26 supplied pages, endnotes, three appendices and fourteen exhibits were inspected. Page references use PDF pages. The company example and sector estimates are historical, not updated forecasts.

## Why this matters

A profitability forecast needs two separate inputs: how much of a firm's current advantage is likely to persist, and the level toward which that advantage is expected to fade. A slow fade toward the wrong sector average can be as misleading as an implausibly fast fade toward a sensible average. The report supplies historical cash-flow profitability data and a simple correlation-based starting point for making both assumptions explicit.

Its most useful warning is that the observed convergence of initially extreme groups does not prove a competitive mechanism or declining dispersion across all companies. Imperfectly persistent noise alone can make initially high performers subsequently look less exceptional. The identity of the best performers can change while the population's distribution remains wide. That distinction matters when interpreting apparent competitive advantage, selecting managers or extrapolating recent business results.

The model is a forecasting heuristic supported by descriptive data, not a causal estimate of competitive erosion or an independently validated valuation strategy. Several simplifying conditions are needed to translate correlation into a forecast in original units. The authors themselves note that their equation is most appropriate for a one-time adjustment rather than a complete dynamic model.

## What is original and what is background

The statistical idea is established regression toward the mean. Historical examples involving Secrist's business ratios, fathers' and sons' heights, and baseball illustrate the idea rather than constitute the report's financial innovation. Its original financial evidence uses HOLT cash-flow return on investment, or CFROI, to compare persistence, typical profitability and dispersion across ten global sectors.

The main deliverable is a set of sector reference values for a corporate-performance fade. Consumer staples are relatively persistent and have a stable high average; energy has much less persistent relative performance and a lower, more variable average. The report also shows that raising a one-year correlation to a multiyear power can exaggerate the fade observed in actual multiyear correlations.

The source does not estimate a stock-return premium, trade a long/short portfolio, report transaction costs or demonstrate valuation alpha. CFROI is a corporate operating-return measure, not the shareholder return on an investment in the firm's stock. The note therefore belongs with return-property and forecasting research rather than being treated as an implementable reversal signal.

## Data and measurement

Appendix A, page 17, uses HOLT's proprietary database of global publicly traded companies over 1985–2012. Non-US companies first exceed half the sample in 1987 and subsequently represent about 65% on average. Both active and inactive companies are included. Eligible market capitalization is at least \$250 million in current-dollar-adjusted terms. The precise inflation index, historical currency conversion and whether the size screen is applied separately at each observation are not fully specified.

The authors winsorize CFROI, plowback/reinvestment and CFROI volatility at the second and ninety-eighth percentiles to reduce spurious accounting or measurement outliers. The report does not give a complete codebook for the percentile pools, whether thresholds are recomputed within sector/year, or how missing data and changes in sector membership are treated. Including inactive firms is an important safeguard, but estimating correlations between two years still requires paired observations; the resulting attrition rule must be recovered before claiming survivorship bias has been fully removed.

CFROI is an inflation-adjusted economic return on operating assets. HOLT first relates inflation-adjusted gross cash flow available to all capital owners to inflation-adjusted gross investment, then translates the ratio into an internal rate of return using the finite life of depreciating assets and the residual value of nondepreciating assets. Replacing it with accounting ROA or a simple cash-flow/assets ratio would not recreate the source metric.

Financial companies use cash-flow return on equity, CFROE, to recognize the role of liabilities in their business. The report gives long-run global averages of 6% for CFROI and 7.5% for CFROE, but its sector-based forecasts use sector levels rather than imposing those global numbers everywhere. Detailed HOLT accounting adjustments and the full security-level panel are not provided, so exact numerical replication requires proprietary data and methodology access.

## The forecasting equation and its conditions

The report's central rule on page 6 is

$
\widehat y=\mu+r(x-\mu).
$

Here $x$ is the current outcome, $\mu$ the population mean and $r$ a correlation between outcomes at the relevant horizon. A high positive correlation preserves more of the current deviation; a low correlation shrinks it strongly. The height example takes a 76-inch father, a 70-inch mean and correlation 0.50 to obtain a predicted son height of 73 inches.

For faithful implementation, the general best linear predictor is instead

$
\widehat Y=\mu_Y+r_{XY}\frac{s_Y}{s_X}(X-\mu_X).
$

This follows from the OLS slope $\operatorname{Cov}(X,Y)/\operatorname{Var}(X)$. The simple rule requires equal predictor/outcome means and standard deviations, or a suitable standardization. Appendix endnote 13 discusses standardizing outcomes when their distributions differ. The report's visual identification of a regression slope with correlation likewise needs standardized or equal-scale axes; a perfectly correlated pair with different standard deviations need not lie on a 45-degree line in raw units.

There is a second distinction: a best linear prediction equals the actual conditional expectation only if that expectation is linear, as under a bivariate-normal model. Correlation alone cannot rule out nonlinear predictability. Zero correlation means that a single linear predictor offers no slope; it does not prove statistical independence or that the unconditional mean is optimal among every nonlinear model. The source's broad prose about zero correlation should be read with this qualification.

Negative correlations also require care. They can imply overshooting to the other side of the mean rather than simple monotone shrinkage. Correlation below one is not, without scaling and distributional conditions, a universal theorem that every raw-unit outcome moves closer to a common mean. For corporate work, estimate the means, dispersions and slope explicitly before replacing them with the simpler heuristic.

## Statistical regression does not identify competitive decay

Pages 2–4 discuss Secrist's claim that initially exceptional business ratios converge because competition drives firms toward mediocrity. The source separates two errors. First, observing convergence after sorting on an extreme realization is insufficient to identify competition as its cause. Second, initially sorted groups can converge without the unconditional population becoming more concentrated around its mean.

A simple reconstruction illustrates this. Suppose performance is $X_{i,t}=A_i+e_{i,t}$, where stable ability $A_i$ varies across firms and transitory noise is independent through time. Under a linear-Gaussian specialization, next-period expected performance shrinks toward the population mean because the current extreme includes some unusually favorable noise. Yet cross-sectional variance remains $\operatorname{Var}(A)+\operatorname{Var}(e)$ in every period. Firms exchange positions rather than the population necessarily becoming uniformly average.

This is an explanatory reconstruction, not an estimated model in the report. It also shows why persistence does not uniquely measure skill: stable business exposure, persistent accounting effects or other omitted heterogeneity can produce a high correlation. A causal claim about competition requires additional economic identification, not merely a declining line for the initially highest quintile.

The reverse-time illustration is revealing. Sort companies by their final-year performance and examine earlier outcomes; the same statistical compression appears looking backward. That does not mean later performance causes earlier performance. It demonstrates the selection geometry that makes a forward-only causal story unsafe.

## Empirical construction and its reproducibility boundary

Exhibit 5 uses 1,195 consumer-discretionary companies for 2002–2012. It first forms quintiles using 2002 CFROI and follows those cohorts forward. The highest-to-lowest spread falls from approximately 25 percentage points to 10 percentage points over ten years. A second panel forms quintiles using 2012 CFROI and traces them backward. Both show convergence relative to the sorting endpoint.

For the persistence estimates, the relevant quantity is a cross-sectional correlation between company CFROI levels in two calendar years. Although captions refer to a one-year or four-year “change,” the scatterplots plot the level in the later year against the level in the earlier year. They are not regressions of CFROI differences on earlier CFROI. Confusing these designs would change both the sign and interpretation of the coefficient.

Appendix B prints year-by-year one-year and four-year correlations. The four-year table has endpoint rows 1990–2012, using earlier observations back to 1986; the one-year table also prints endpoints 1990–2012. Captions use broader date labels such as 1989–2012 or 1986–2012. A reproduction should reconcile observation dates from actual pair construction and table rows instead of treating every caption as a distinct extra set of observations.

The report does not specify market-cap weights for those correlations, the exact minimum pair count, sector classification vintage or year-end availability lag. The charts and notation suggest cross-sectional company pairs, but weighted versus unweighted estimation cannot be recovered conclusively from an omitted codebase. There is no rolling out-of-sample forecast experiment, parameter-selection protocol or prediction-error table. The published estimates are historical descriptive benchmarks.

## One-year versus four-year persistence

Exhibit 6 compares consumer staples with energy using 2012 endpoints. Staples have one-year correlation 0.88 and four-year correlation 0.73; energy has 0.68 and 0.39 respectively. These are illustrative specific-year estimates, not the averages across all table years.

The multiyear comparison is critical. A ten-percentage-point current deviation multiplied four times by 0.88 leaves approximately 6.0 points after four years. Multiplying once by the directly observed four-year correlation 0.73 leaves 7.3 points. Thus chaining the one-year coefficient produces materially more fade than the observed four-year relationship suggests.

The identity $r_h=r_1^h$ holds for a stationary scalar AR(1) process under its usual assumptions, not for every persistent corporate panel. Fixed company effects, heterogeneous persistence or measurement error can break it. The report appropriately prefers a horizon-matched multiyear correlation for a multiyear forecast, while acknowledging in endnote 15 that a richer dynamic model would be preferable.

A diagnostic implied by the numbers is that a single homogeneous AR(1) model should not be assumed without checking its autocorrelation structure. It is not legitimate to call 0.88 an annual structural persistence parameter, repeatedly compound it, and then claim the resulting four-year forecast reproduces the report's 0.73 evidence.

## Sector reference estimates

Exhibits 7 and 11 give the following estimates. Four-year correlations are averaged across endpoint years; CFROI means and medians are summarized over 1990–2012. The temporal standard deviation is the variability of annual sector means, not the cross-sectional dispersion of company CFROIs.

| Sector | Mean four-year correlation | SD of that correlation through time | Average sector mean | Average sector median | SD of annual sector means | Cross-sectional coefficient of variation |
|---|---:|---:|---:|---:|---:|---:|
| Consumer staples | 0.70 | 0.036 | 9.2% | 8.0% | 0.5 pp | 0.76 |
| Health care | 0.60 | 0.068 | 6.5% | 7.8% | 1.4 pp | 1.68 |
| Consumer discretionary | 0.56 | 0.044 | 8.7% | 7.7% | 0.6 pp | 0.88 |
| Utilities | 0.54 | 0.104 | 4.1% | 3.7% | 0.6 pp | 0.72 |
| Industrials | 0.52 | 0.048 | 7.3% | 6.5% | 1.0 pp | 0.81 |
| Telecommunications | 0.47 | 0.128 | 4.6% | 5.5% | 1.7 pp | 1.82 |
| Materials | 0.44 | 0.044 | 4.1% | 4.4% | 0.8 pp | 1.82 |
| Financials, CFROE | 0.43 | 0.085 | 6.8% | 6.6% | 1.6 pp | 1.41 |
| Information technology | 0.38 | 0.065 | 7.7% | 7.9% | 2.4 pp | 1.38 |
| Energy | 0.36 | 0.070 | 5.1% | 5.2% | 1.5 pp | 1.25 |

The mean annual correlations in Appendix B are approximately 0.85 for staples, 0.80 for discretionary and health care, 0.77 for industrials, 0.73 for telecommunications and utilities, 0.69 for materials and technology, 0.67 for financials and 0.61 for energy. These are again cross-sectional persistence estimates, not market-return autocorrelations.

The ranking suggests greater relative persistence in consumer-oriented sectors and less in commodity-sensitive energy. But the table provides no standard errors for the cross-sectional correlations themselves. Their time-series standard deviations are not confidence intervals for a true invariant parameter. The prose's roughly 68% ranges use a familiar one-standard-deviation interpretation; actual coverage requires the empirical distribution and cannot be inferred from a standard deviation alone.

## Forecast arithmetic and dynamic interpolation

The AutoZone illustration on page 11 uses current CFROI 20.8%, consumer-discretionary mean 8.7% and four-year correlation 0.56:

$
\widehat{CFROI}_{t+4}=8.7\%+0.56(20.8\%-8.7\%)=15.476\%\approx15.5\%.
$

The retained excess is 6.776 percentage points versus an initial 12.1 points. This is an outside-view forecast for companies in a comparable sector, not an individual-company prediction with a published uncertainty band. The authors explicitly allow evidence-based company-specific adjustments.

One way to reproduce a smooth fade curve matching a four-year coefficient is the interpolation $d_h=d_0r_4^{h/4}$, where $d$ denotes deviation from the assumed sector mean. This is an analyst's exponential interpolation consistent with the horizon endpoints, not an estimated transition law supplied by the report. With $r_4=0.70$, a ten-point initial advantage leaves seven points at year four; with 0.36, it leaves 3.6 points. The equivalent annual factors are approximately 0.915 and 0.775, with illustrative half-lives of about 7.8 and 2.7 years.

Those half-lives describe the chosen exponential extension, not independently measured economic half-lives. Applying it indefinitely would assume away permanent firm heterogeneity and changing industry conditions. Endnote 15 specifically warns that the basic equation mainly describes one-time adjustments. A valuation model should disclose where an interpolation ends and a distinct terminal assumption begins.

## A richer explanation for the horizon discrepancy

The source proposes, but does not fit, a trait–state–error model. A transparent reconstruction is

$
X_{i,t}=\mu+A_i+S_{i,t}+e_{i,t},\qquad S_{i,t+1}=\phi S_{i,t}+u_{i,t+1}.
$

Here $A_i$ is permanent heterogeneity, $S$ a persistent temporary state and $e$ measurement/transitory error, with mutually orthogonal components in this illustrative version. Under stationarity and independent innovations,

$
\operatorname{Corr}(X_{i,t},X_{i,t+h})=\frac{\sigma_A^2+\phi^h\sigma_S^2}{\sigma_A^2+\sigma_S^2+\sigma_e^2}.
$

The permanent component prevents all long-horizon correlation from disappearing, while measurement error depresses short-horizon correlation without compounding repeatedly through the permanent component. This explains how a directly estimated four-year correlation can exceed the fourth power of the one-year correlation.

The report cites separate Spanish-company research assigning roughly 30% of return variation to permanent effects, 60% to the autoregressive component and 10% to error. Those fractions are not estimated for the HOLT global sectors. They should not be used as the report's calibrated parameters. The reconstruction above identifies what additional components would have to be estimated before claiming a dynamic reimplementation.

## Choosing the mean and interpreting dispersion

The second forecasting task is the future sector reference level. The report recommends inspecting the stability of historical means and the economic factors that could shift them. Energy profitability may depend on oil markets; financial-sector profitability can depend on regulation. Competition can change the mean even though it is not required to explain statistical regression within the cross section.

Consumer staples' average sector CFROI is 9.2%, with temporal SD of annual means 0.5 percentage points, versus energy's 5.1% and 1.5 points. The report suggests historical averages are more usable for stable sectors and mid-cycle adjustments for volatile sectors. It supplies no fitted model for those cycle adjustments or quantitative rule translating an oil-price change into the forecast mean. Such an adjustment is an explicit analyst assumption, not an identified coefficient.

Appendix C plots annual sector means, medians and upper/lower quartiles. These distinguish movement of the whole sector from redistribution among firms. A stable sector average can coexist with large differences between individual companies, while a shifting average can make apparent company-level fade harder to interpret. A model should distinguish the target sector level from the company's deviation around it.

The source says mean and median can often substitute approximately because they are close, but this is not an identity. Health care's 6.5% mean and 7.8% median differ by 1.3 points; staples' values differ by 1.2 points. For an expected-value forecast under squared error, the mean is the relevant location; the median corresponds to an absolute-error criterion. Mixing the mean-based correlation formula with a median target changes the estimator and should be disclosed.

The coefficient of variation divides typical cross-sectional SD by typical mean. It is dimensionless and differs from the temporal SD column. Near-zero or negative means can make it unstable or economically awkward, so it is not universally a better dispersion measure. Compare like units, and do not infer the cross-sectional SD by dividing the temporal SD by the reported mean.

## Relation to HOLT fade and limits for implementation

Endnote 1 describes HOLT's broader three-stage fade: an explicit five-year phase tied to the corporate life cycle; a residual phase eliminating 10% of the remaining economic spread each year; and a terminal phase assuming return on capital equals cost of capital with earnings continuing in perpetuity. Eliminating 10% of the remaining spread is multiplicative decay, not subtracting ten percentage points annually. A ten-point spread becomes nine points after one residual year.

That production convention is not the same as the empirically estimated sector correlations. A model combining them must state which stage uses which assumption. Nor is return on capital equal to cost of capital numerically identical to the sector's historical CFROI mean under every accounting/economic definition. The source does not present a complete reconciliation from the simple statistical forecast to every HOLT warranted-value calculation.

To reconstruct the empirical exhibits, obtain the proprietary metric and historical panel, define sector membership and size filters, preserve inactive companies and pair availability, reproduce winsorization, and calculate one- and four-year cross-sectional correlations separately. Report sample sizes by sector/year and distinguish the distribution of firm profitability from the distribution of estimated annual correlations. Then test forecasts on later data if predictive performance is the objective; no such held-out experiment is reported here.

The practical contribution is an explicit outside-view discipline: estimate horizon-matched persistence, choose an economically defensible target level, and keep individual uncertainty visible. The report offers useful historical reference values but does not justify treating correlation as an unconditional dynamic slope, inferring causation from convergence, or forecasting every company to the same profitability with certainty.
