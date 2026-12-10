# Systematic Errors in Growth Expectations over the Business Cycle

Jonas Dovern and Nils Jannsen. Kiel Working Paper No. 1989, February 2015. This note summarizes the working-paper version in the library, rather than substituting a later publication.

Source: [InvestorExpectations_Dovern_Jannsen_2015.pdf](<../../Finance/InvestorExpectations_Dovern_Jannsen_2015.pdf>). All 40 PDF pages were read, including the data appendix, current-vintage robustness appendix, tables, and all figures. The first two PDF pages are covers; PDF page 3 begins printed page 2. References below identify sections, tables, and figures directly.

## Why this matters

An unconditional assessment of GDP forecasts can hide their most consequential errors. Small average optimism may combine substantial overprediction during recessions, underprediction during recoveries, and little short-horizon error during established expansions. For a researcher using consensus growth expectations, the relevant question is therefore not just whether the average forecast is biased, but how the error changes with the target year's business-cycle state, the forecast horizon, and the distance from a turning point.

The paper's contribution is a three-way empirical distinction. It evaluates a 19-country panel against first-release GDP growth, treats recovery years separately from ordinary expansions, and combines annual target classifications with quarterly turning-point dates. This exposes delayed and gradual adjustment around severe recessions and recoveries. It also shows that evaluating the same forecasts against revised GDP can materially change the conclusion about expansion-period errors.

The classifications are retrospective. The evidence does not establish a trading strategy that could observe the eventual regime and correct a forecast in real time. Nor do conditional errors by themselves prove irrationality: a simple model in the paper demonstrates how an optimal unconditional forecast can have systematic errors conditional on a subsequently realized rare event.

## Stylized model: conditional errors are not unconditional bias

Section 2 considers growth

$
y_t=x_t+z_t I_t,\qquad
x_t=\mu+\rho x_{t-1}+\varepsilon_t,
$

with $\varepsilon_t\sim N(0,\sigma^2)$, $z_t\sim N(\Delta\mu_r,\sigma_r^2)$, $\Delta\mu_r<0$, and $I_t\sim\operatorname{Bernoulli}(p_r)$. The innovations, recession shocks, and indicators are independent across time and of one another. The baseline component is persistent and predictable; the rare recession occurrence and depth are not. The derivation conditions on the baseline state $x_t$. It is a thought experiment, not an estimated state-space model for the data.

Under quadratic loss, the one-period-ahead conditional mean is

$
\widehat y_{t+1|t}=\mu+\rho x_t+p_r\Delta\mu_r.
$

With error defined as actual minus forecast, its unconditional expected error is zero. Conditional on no recession, the mean error is $-p_r\Delta\mu_r>0$; conditional on recession it is $(1-p_r)\Delta\mu_r<0$. Thus a large negative error in realized recessions need not violate optimal forecasting when the event was unpredictable.

An alternative forecaster reports only the expansion-regime expectation, $\mu+\rho x_t$, perhaps because reputational incentives reward accuracy in ordinary periods and tolerate missed recessions. Then the conditional error is zero in expansions and $\Delta\mu_r$ in recessions, while unconditional bias is $p_r\Delta\mu_r<0$. The paper offers this as a possible mechanism, not an identified explanation of forecasters' utility or a calibrated estimate of information rigidity.

The empirical analysis extends beyond this two-regime model by distinguishing recoveries and tracking turning-point adjustment. Its evidence is consistent with sluggish information processing, but does not estimate the structural model or separate agency incentives from rational learning, data uncertainty, or unforeseen shocks.

## Forecast panel, horizons, and outcome vintages

The forecast source is Consensus Economics. Each month, professional forecasters predict annual real GDP growth for the current and next calendar years. The paper uses the cross-forecaster average, not individual respondents. For country $i$, target year $t$, and horizon $h$, denote that consensus by $F_{i,t,h}$. Each target can have 24 observations, from January of the preceding year through December of the target year.

The horizon counts December of the target year as $h=1$, January of the target year as $h=12$, December of the preceding year as $h=13$, and January of the preceding year as $h=24$. For example, September 2013's forecast for 2014 is $h=16$. For a survey in month $m$ of calendar year $y$, the consistent index is $h=12(t-y)+13-m$. One turning-point example in Section 3 labels a July-prior-year forecast as horizon 16; that calendar month corresponds to 18 under the stated convention. Use dates and the general indexing rule rather than propagating that isolated example's label.

The sample covers target years 1990–2013 in Austria, Belgium, Canada, Switzerland, Germany, Denmark, Spain, Finland, France, Greece, Ireland, Italy, Japan, the Netherlands, Norway, Portugal, Sweden, the United Kingdom, and the United States. Greece starts with target year 1993. There are 10,677 consensus forecasts. Most countries contribute 566 or 567 observations; Greece contributes 482. The panel is not a complete 19-by-24-by-24 rectangle.

Let $A_{i,t}^{\rm first}$ be annual growth from the first vintage that supplies, or permits computation of, the annual rate. The evaluation error is

$
FE_{i,t,h}=A_{i,t}^{\rm first}-F_{i,t,h}.
$

Negative error means growth was overpredicted; positive error means growth was underpredicted. Units are percentage points of annual real GDP growth, not relative percentage error. The first-release target is chosen because the authors argue that professional forecasts generally aim at the initial official outcome.

First-release observations combine OECD Original Release Data and Revisions Database (ORDRD), the Dallas Fed Real-Time Historical Dataset for the OECD (RTHDS), and OECD Economic Outlook (EO) vintages. Appendix A.2 specifies the country-year stitching:

| Countries | ORDRD target years | Earlier/fallback sources |
|---|---|---|
| Canada, Switzerland, Germany, France, Italy, Japan, UK, US | 1998–2013 | RTHDS 1990–1997 |
| Austria | 1998–2013 | RTHDS 1993–1995; EO 1990–1992, 1996–1997 |
| Belgium | 1998–2013 | RTHDS 1997; EO 1990–1996 |
| Denmark, Finland, Netherlands, Norway | 1998–2013 | RTHDS 1993–1997; EO 1990–1992 |
| Spain | 1998–2013 | RTHDS 1994–1997; EO 1990–1993 |
| Greece | 2001–2010 | EO 1990–2000 and 2011–2013 |
| Ireland | 2002–2013 | EO 1990–2001 |
| Portugal | 1998 and 2000–2013 | RTHDS 1997; EO 1990–1996 and 1999 |
| Sweden | 1998–2013 | RTHDS 1990–1997 |

The data appendix's Greek GDP history begins before its available consensus panel; it does not imply forecasts exist before 1993. Exact survey files, observation-level vintage timestamps, and code are not included in this PDF.

## Dating target years and turning points

A crucial distinction is that **forecast errors use first-release GDP, while regime dating uses the latest-vintage GDP available to the researchers**. The latter is intended to represent the eventual economic state as reliably as possible. It is not the information set available to forecasters at each survey date. To keep notation unambiguous, let $A^{\rm date}_{i,t}$ denote the revised annual series used for classification.

The annual indicators are

$
R_{i,t}=\mathbf1\{A^{\rm date}_{i,t}<0\},\qquad
R^*_{i,t}=\mathbf1\{A^{\rm date}_{i,t}<0,\ A^{\rm date}_{i,t-1}\geq0\},
$

$
U_{i,t}=\mathbf1\{A^{\rm date}_{i,t}\geq0,\ A^{\rm date}_{i,t-1}<0\}.
$

They identify a recession year, the first year in a recession sequence, and the first nonnegative-growth year after a recession. All remaining years are expansions. Recovery is therefore a one-year classification, not every quarter after a trough. Across countries the annual rule identifies 45 recession episodes, 74 recession years, and 39 recovery years. Recoveries are fewer because six economies remain in recession when the sample ends in 2013.

Quarterly dates use the Harding–Pagan adaptation of Bry–Boschan to real GDP levels. A recession starts in the first month of the quarter after a peak; recovery starts in the first month of the quarter after a trough. Quarterly dating identifies 74 episodes, more than the annual rule because some quarterly contractions do not produce negative annual growth. These are called mild recessions in the event analysis.

Define $L_{i,t,h}$ and $V_{i,t,h}$ to indicate that the associated recession or recovery has begun by the forecast date. Once activated for a given target, an indicator remains one through the end of that target year. These are not simply contemporaneous recession-status dummies that turn off when a subsequent phase begins. The paper's prose is less explicit about assigning events to every target in complex multi-episode cases; an exact replication needs the dated event-to-target mapping.

Also define $\Delta^R$ and $\Delta^U$ as survey-month distances to the relevant starts. Figure 1 illustrates US recession onset in January 2008 and recovery onset in July 2009 under this convention. Japan's mild 2001–2002 quarterly recession need not generate either an annual recession or an annual recovery label. The two dating systems answer different questions.

The PDF identifies the quarterly algorithm but does not list every implementation setting, end-point treatment, or data download date. Those missing inputs matter when reproducing all 74 turning points. The start indicators also approximate information availability: a quarterly event date does not tell when a forecaster learned it, because release delays differ across countries.

## Econometric model and tests

The baseline Holden–Peel test regresses forecast error on a constant. The panel versions add country effects $a_i$ with $\sum_i a_i=0$. The fully augmented specification, written with distinct recovery and recession coefficients to correct a typographical duplication in Equation (5), is

$
FE_{i,t,h}=\alpha+a_i+\beta_1R_{i,t}+\beta_2R^*_{i,t}+\beta_3U_{i,t}
+\delta_1L_{i,t,h}+\delta_2V_{i,t,h}
$

$
\quad+h\left(\gamma_1+\gamma_2R_{i,t}+\gamma_3R^*_{i,t}
+\gamma_4U_{i,t}+\gamma_5L_{i,t,h}+\gamma_6V_{i,t,h}\right)
+\varepsilon_{i,t,h}.
$

Equation (5) prints $\delta_1$ on both forecast-period terms, but Table 2 and the discussion estimate separate $\delta_1$ and $\delta_2$. Country effects shift intercepts only. Business-cycle and horizon effects are pooled across countries because there are too few recession episodes per country to estimate them reliably country by country.

Table 2 builds six nested models: M1 uses country intercepts; M2 adds recession targets; M3 adds first-recession-year targets; M4 adds recovery targets; M5 adds whether the relevant turning point has already occurred; M6 adds the linear horizon and all displayed interactions. No portfolio optimization, hyperparameter tuning, or out-of-sample forecast correction is performed.

State-specific unbiasedness requires testing a linear combination, not merely one coefficient. In M6 an expansion forecast at horizon $h$ has average fitted error $\alpha+h\gamma_1$. A later recession-year forecast made after onset has $\alpha+\beta_1+\delta_1+h(\gamma_1+\gamma_2+\gamma_5)$; add $\beta_2+h\gamma_3$ for a first recession year. A recovery-year forecast after onset has $\alpha+\beta_3+\delta_2+h(\gamma_1+\gamma_4+\gamma_6)$. Table 2 reports joint F-tests for selected combinations. An example in the text switches 13 to 12 in its alternative hypothesis; the tested combination should use the same specified horizon under both null and alternative.

The authors also regress errors on a complete set of 24 horizon indicators separately for expansion, recession, and recovery targets. This estimates flexible mean-error curves without imposing linearity, but does not simultaneously include the full forecast-period interaction structure. Event-time regressions replace horizon indicators with 19 month-distance indicators covering −6 through +12 months around recession or recovery starts, separately for severe annual-recession cases and mild quarterly-only cases.

Table 2 uses Huber–White heteroskedasticity-robust standard errors. It does not report country, target-year, or global-time clustering. The same annual realization appears in up to 24 errors, and countries share macro shocks, so independence assumptions deserve scrutiny. A replication extension should distinguish the paper's reported inference from more demanding dependence-robust inference; it should not silently call the published t-statistics clustered.

## Average results: a small unconditional error hides state dependence

M1's intercept is −0.380 percentage points, with t-statistic −25.62. The sample's average consensus forecast is therefore too optimistic by roughly 0.4 points. Once recession targets enter M2, the normal-period intercept falls to −0.033 and is insignificant, while the recession increment is −2.108 with t-statistic −7.86. M3's first-recession-year increment is −0.034 and insignificant: the data do not show a materially smaller error simply because a recession is already in its second year.

In M4, the ordinary-expansion intercept is −0.098 and the recovery increment is +0.623, t-statistic 3.43. The fitted recovery error is thus about +0.525 points, not +0.623 in total; the latter is the difference relative to expansion. M5 distinguishes whether turning points have occurred. Its recession increment is −3.354 and its after-recession-start increment +1.375. With the −0.098 intercept, fitted recession errors are approximately −3.452 before onset and −2.077 after onset, before distinguishing first-year effects. Its recovery increment is +0.322 and after-recovery-start increment +0.418, yielding greater pessimism after the start, conditional on the specification.

M6 provides the following parameter values, with t-statistics:

| Parameter | Estimate | t-statistic |
|---|---:|---:|
| $\alpha$ | 0.081 | 1.92 |
| $\beta_1$, recession | 0.008 | 0.01 |
| $\beta_2$, first recession year | −0.257 | −0.76 |
| $\beta_3$, recovery | −0.637 | −2.03 |
| $\delta_1$, recession begun | 0.553 | 0.96 |
| $\delta_2$, recovery begun | 0.646 | 2.02 |
| $\gamma_1$, baseline horizon | −0.015 | −3.53 |
| $\gamma_2$, recession horizon | −0.139 | −4.30 |
| $\gamma_3$, first-year horizon | 0.000 | 0.01 |
| $\gamma_4$, recovery horizon | 0.056 | 2.90 |
| $\gamma_5$, recession-begun horizon | −0.071 | −2.49 |
| $\gamma_6$, recovery-begun horizon | 0.015 | 0.93 |

All models use 10,677 observations; reported $R^2$ rises to 0.40 in M6. Intercepts and regime levels at $h=0$ are extrapolated parameters, not directly observed zero-month errors. The meaningful estimates are their combinations at actual horizons.

For expansions, rounded coefficients imply errors of +0.066 at $h=1$, −0.114 at $h=13$, and −0.279 at $h=24$. Corresponding Table 2 F-statistics are 2.76, 5.25, and 10.13. The linear model does not reject zero at 5% for horizons 1–12 but does for longer horizons. The flexible horizon graph suggests the transition is closer to 14–15 months; this is a specification-dependent boundary, not a universal information cutoff.

The recession error grows more negative with horizon: the pre-onset slope is approximately −0.154 points per additional month, and after onset the added −0.071 steepens the slope to about −0.225. Thus the error corrects faster as the horizon contracts after the recession begins. The text says both recovery horizon terms are insignificant, but Table 2 reports $\gamma_4=0.056$ with t=2.90. The table supports a recovery-specific horizon effect; only the additional post-recovery-onset slope is clearly insignificant. This source inconsistency should not be concealed.

## Turning-point adjustment and changing sample composition

Figure 3 motivates the asymmetric event window. There are relatively few eligible forecasts far before turning points, while counts stabilize afterward. Comparing −12-month and +12-month means would therefore compare very different event compositions. The chosen window is −6 through +12 months, although some composition changes remain.

Figure 4 shows severe-recession forecast errors around −3 to −4 points near onset, followed by gradual improvement. The authors describe correction beginning roughly three months after onset, with the largest adjustments six to twelve months afterward. At twelve months the error is still approximately −1.5 points and statistically different from zero. Mild recessions have errors around −1 point before onset; correction begins roughly four months afterward and errors become statistically indistinguishable from zero around month nine.

For recoveries after annual recessions, forecast errors are positive and can increase while the preceding recession continues. Forecasters become more pessimistic about the subsequent year and then do not immediately revise upward enough when recovery begins. The graph retains a positive error through twelve months after recovery onset. After mild recessions, the initial negative error corrects more quickly and becomes insignificant around three months after recovery starts. These are pooled event-time averages, not estimates that every country's forecasters learn after exactly the same delay.

A seemingly counterintuitive worsening of severe-recession errors before onset is partly a composition artifact. Section 5.2 constructs a synthetic path by taking consecutive-month changes in errors for available forecast sequences, averaging those changes by event month, anchoring the synthetic level to the observed error at event month zero, and accumulating backward and forward. Because actual annual growth is unchanged within a target, a consecutive error change is the negative forecast revision.

Figure 5's synthetic path shows some downward forecast adjustment before recession onset, though far too little to remove the large error. This differs from an assertion that forecasters make no anticipatory adjustment. The construction reduces compositional jumps but is not a balanced-event reestimate, causal correction, or independent validation sample. The paper reports that adding horizon controls to the event regressions gives similar results, but those detailed estimates are available only on request.

## Cross-country heterogeneity and the trend-growth hypothesis

The country-specific M1 errors range from about −0.7 points in Italy to +0.3 in Ireland; their fixed-effect dispersion is 0.24. In M5, expansion-period errors range from approximately −0.3 in Italy to +0.6 in Ireland, with dispersion 0.21. Conditioning on business-cycle states therefore removes only a modest part of the cross-country variation. The correlation between M1 errors and M5 expansion errors is 0.87 including Ireland, and 0.59 excluding it; the latter has p=0.054. Figure 6's separate recession/recovery country curves are imprecise because each country contributes few events.

Section 5.3 tests whether changed trend growth explains long-horizon errors. Restrict forecasts to $h\geq13$, reestimate M1 and M5, and compare their country effects with the difference in average potential-GDP growth between 2009–2013 and 1985–1989. Potential output is OECD series GDPVTR, primarily the spring 2014 Economic Outlook vintage. Germany's early-period estimate comes from spring 2005; Greece and Ireland use spring 2011 for that early period. Figure 8 visibly omits Greece and Ireland from its plotted country comparison despite the general 19-country panel; its numerical cross-country exercise should not be assumed to have 19 usable observations.

The authors report a positive association for overall long-horizon bias, with slope 0.17 significant at 5%, versus 0.08 and insignificant for expansion-period systematic errors. The prose describes a regression orientation that is not numerically clear from Figure 8's axes, which put trend-growth changes on the vertical axis. Treat 0.17 and 0.08 as the reported coefficients rather than inferring a reverse-regression slope from the figure. Raw data or code are needed to resolve that detail.

The economic conclusion is narrower than rejecting all learning about trends. If trend-growth misperception were a state-independent cause of forecast errors, it should also appear in expansion forecasts. Its weak relationship there makes it an incomplete explanation of the country differences. The study does not identify a replacement causal mechanism.

## Revised-data check and reproducibility limits

Appendix B repeats the regressions and horizon curves using current-vintage GDP. M1's error becomes −0.112 rather than −0.380. In the fully augmented model, however, the baseline expansion intercept rises from 0.081 to 0.427; with its horizon coefficient −0.014, implied expansion errors remain positive over much of the horizon range. Figure B.1 consequently suggests systematic expansion pessimism that is largely absent when forecasts are judged against first releases. This is a change in evaluation target, not evidence that forecasters had access to revised GDP.

The current-vintage panel has 10,663 observations, 14 fewer than the first-release panel. A rigorous replication should separate vintage effects from that small sample difference rather than treating the two regressions as perfectly matched. The appendix does not explain each omitted observation. Figure A.1 shows the first-release, revised, and previous-December consensus series country by country, making the revisions economically visible.

The paper is reconstructible at the level of its panel design, regression equations, target definitions, and data-source stitching. Exact numerical reproduction still requires licensed historical Consensus files, the precise archived GDP vintages and missing-data decisions, quarterly algorithm settings, and the event-to-target assignments. It supplies no fitted forecasting correction tested on unseen years, no investment universe or trading costs, and no causal estimate of inattention. The appropriate takeaway for quantitative work is to preserve real-time outcome vintages, inspect regime and horizon interactions, and distinguish retrospective forecast diagnostics from information that an investment process could actually have used.
