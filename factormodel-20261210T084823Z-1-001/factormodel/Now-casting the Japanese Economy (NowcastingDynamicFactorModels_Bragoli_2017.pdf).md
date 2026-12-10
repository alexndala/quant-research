# Now-casting the Japanese Economy

Daniela Bragoli, *International Journal of Forecasting* 33, 2017, pp. 390–402, DOI 10.1016/j.ijforecast.2016.11.004. Source: [NowcastingDynamicFactorModels_Bragoli_2017.pdf](../../Finance/NowcastingDynamicFactorModels_Bragoli_2017.pdf).

## Why this matters

GDP arrives too late to describe current conditions without a forecast. The paper constructs a small Japanese indicator panel, follows the staggered release calendar, and updates a dynamic factor model whenever new information appears. Its principal contribution is the combination of economically motivated indicator selection, historical release timing, partial real-time vintages and release-by-release news accounting. The model forecasts GDP growth; it does not test a trading strategy or estimate the return to trading macroeconomic surprises.

A particularly useful distinction is between a new observation and new information. A release equal to the model's prior expectation contributes no surprise. A large unexpected release affects the GDP estimate only to the extent that the model links that variable to GDP. Timeliness alone does not make an indicator valuable.

## Target, information set and transformations

The evaluation covers 2005Q1–2015Q4, forty-four quarters, with an expanding estimation history beginning in 1991. The target is quarter-on-quarter Japanese GDP growth. The article identifies 27 series, encompassing hard activity data, surveys, financial variables and prices, with some table rows combining exports/imports or listing preliminary/final GDP separately. Count the actual input series rather than treating every printed row as one variable.

Model A is described as the traditional activity-and-survey panel; Model B adds financial indicators and prices. Table 1 is the operational membership specification and marks CPI as included in A as well as B, despite the simplified prose contrasting A with prices. A faithful rebuild should preserve and disclose that table/prose discrepancy.

The core activity panel includes earnings, capacity utilization, construction orders, exports and imports, housing starts, industrial production, machinery orders, retail sales, unemployment, passenger-car production and vehicle sales. Surveys include Economy Watchers, consumer confidence, large firms, manufacturing PMI, small/medium enterprises and tertiary activity. The Tankan survey is excluded because the available sample is too short. Additional financial series are corporate-goods prices, M2, monetary base, Nikkei 225, nominal effective exchange rate, overnight call rate and ten-year government yield.

Table 1 specifies growth rates as log differences for earnings, construction orders, trade, GDP, housing starts, industrial production, machinery orders, retail and vehicle sales, tertiary activity and the listed prices/financial levels. It uses ordinary differences for capacity utilization, consumer confidence, unemployment and passenger-car production, and levels for Economy Watchers, large-firm, PMI and small/medium-business surveys. Interest-rate rows are marked log differences even though very low or zero rates can make that transformation problematic. The paper does not explain an offset, zero-rate exception or alternative rate transform; this is a replication issue requiring clarification rather than a license to invent preprocessing.

The data table records sources and initial availability dates. Some series begin after the 1991 estimation start, including Economy Watchers in 2000, PMI in 2001 and the large-firm survey in 2004. Missing early observations and the uneven last-release dates therefore are structural features of the panel, not observations to fill with future realized values.

## Release timing and real-time qualification

Table 2 describes releases relative to the start of the reference quarter. PMI for the first month appears around day 27. Financial observations appear around days 31–35; vehicle sales around day 35; Economy Watchers around 41. Most hard data arrive four to six weeks after their reference month: trade around day 50, employment and several production-related series near 57, retail sales 58 and industrial production 59. Machinery orders and tertiary activity are later. The preliminary quarterly GDP release is listed near day 135 and the later estimate near 160.

The text elsewhere calls preliminary GDP day 145 and describes a 235-day prediction period starting ninety days before the quarter. Figure 2 instead ends near day 132, consistent with the earlier calendar. Exact historical release dates, rather than one inconsistent synthetic endpoint, are necessary for replication.

Two historical exercises are compared. “Pseudo real-time” truncates the latest vintage according to release timing. “Fully real-time” uses OECD real-time vintages for available series plus surveys assumed unrevised. The paper reports only twelve variables with real-time information after counting those surveys. The remainder do not have a complete vintage archive in this exercise. Consequently, “fully” is the author's label for a substantially improved information set, not proof that every input is the exact archived vintage available at each decision.

## State-space model and estimation

For stationary monthly series $x_{it}$, the measurement equation is

$
x_{it}=\lambda_i'f_t+\xi_{it}.
$

Common factors follow a finite autoregression and each idiosyncratic component follows an AR(1):

$
f_t=\sum_{p=1}^{P}A_pf_{t-p}+u_t,\qquad \xi_{it}=\rho_i\xi_{i,t-1}+e_{it}.
$

The common innovations have normalized identity covariance; common and idiosyncratic shocks are uncorrelated across leads and lags. The approximate-factor justification permits limited cross-sectional idiosyncratic dependence. The article's displayed transition sum begins at zero, which would place $A_0f_t$ on the right side; the conventional lag-one-to-$P$ form above expresses the stated autoregressive model and is an explicit notational clarification.

Bai–Ng information criteria select one factor, and AIC selects two lags. Factor-count checks use several balanced subpanels because the full panel has both early gaps and a ragged edge. These checks include the evaluation period, so factor-count selection is not demonstrated to be entirely nested within each historical forecast vintage. A two-factor version of B is tried but not reported because it behaves similarly.

Parameters are initialized from principal-component factors and OLS. Given initial parameters, Kalman smoothing estimates latent states; EM alternates state expectations and parameter updates until convergence, following the cited missing-data extension. Ending after one smoothing update gives the related two-step method, whereas the paper's principal specification iterates toward quasi-maximum likelihood. Exact convergence tolerance, parameter bounds, PCA gap-filling, standardization windows and numerical initialization details are not printed.

Quarterly GDP and the large-firm survey enter through partially observed monthly counterparts following Mariano–Murasawa aggregation. For log-growth aggregation, the familiar five-month weighting is proportional to $(1,2,3,2,1)$, but the article does not print its complete mixed-frequency observation matrix or scaling. This weighting is background to the cited method, not a fully documented matrix in the source. A rebuild must specify whether latent monthly growth is summed or averaged and how percentage units are restored.

The Kalman filter handles missing releases by conditioning only on observed elements of the measurement vector. Imputing the ragged edge with later releases before filtering would violate the experiment. As each observation arrives, the model forecasts both GDP and the newly released indicator.

## News accounting

Let $\mathcal I^-$ be the information set before a release vector $z$, and define news $\nu=z-E[z\mid\mathcal I^-]$. Under the linear projection model, the explicit update is

$
E[y\mid\mathcal I^-,z]-E[y\mid\mathcal I^-]=\operatorname{Cov}(y,\nu\mid\mathcal I^-)\operatorname{Var}(\nu\mid\mathcal I^-)^{-1}\nu.
$

This is a reconstruction of the paper's “impact = news × weight” description. With simultaneous releases, the covariance inverse must account for correlated surprises; independent one-at-a-time weights need not yield an order-invariant attribution. Parameter reestimation and revisions to older observations can also change forecasts, so an implementation should distinguish those changes from pure new-release news.

Figure 3 ranks industrial production, capacity utilization, passenger cars and the small/medium-enterprise and Economy Watchers surveys as important sources. Financial variables and prices have small average impacts. These are model-relative associations and release effects, not causal contributions to GDP or asset-price reactions.

## Evaluation and numerical evidence

Benchmarks are an AR(1) GDP forecast, JCER short-term forecasts and the Bloomberg consensus. JCER observations arrive around day 53 of the quarter; Bloomberg's final consensus is available the day before GDP publication, after collecting and revising survey responses. Comparing each benchmark at its own release date is necessary; using the final Bloomberg consensus at an earlier date would give it future information.

Figure 2 shows RMSFEs around 1.3–1.4 percentage points early in the prediction period and much lower values after the quarter's activity data accumulate. The lines are graphical, not a printed numerical RMSFE table, so exact endpoint values should not be digitized casually. The real-time-vintage exercise performs worse than the latest-vintage exercise. Model A and B behave similarly. The figure does not show strictly monotonic realized improvement at every update; local increases are visible. More information need not reduce a realized sample loss even if conditional uncertainty falls under a correctly specified model.

Table 3 reports **mean squared-error differentials** relative to AR(1), with HAC standard errors in parentheses, rather than already standardized DM $t$ statistics. Negative values favor the DFM. For pseudo-real-time full-sample Model A, first and second backcast-month differences are −1.026 (0.535) and −1.166 (0.544). The second has a ratio of about −2.14. Model B's corresponding differences are −0.972 (0.529) and −1.073 (0.525). In the real-time exercise, Model A's corresponding values are −0.914 (0.636) and −1.090 (0.660), weaker relative to their uncertainty. A negative point estimate alone is not statistical significance.

The article's significance marking also highlights some pseudo-real-time nowcast improvement after excluding the earthquake interval, but not a uniform victory at all horizons. Its footnote cautions that the expanding scheme's test ignores estimation uncertainty. Kernel and lag choices for the HAC estimator are not fully documented.

The 2011 earthquake causes the model to overstate the GDP contraction. Passenger-car production, industrial production, imports and Economy Watchers send unusually negative signals. The model recovers visually by 2011Q4. This is a failure of a stable common-factor interpretation under an exceptional shock, not an argument that an ex ante forecaster can simply delete inconvenient quarters. The text excludes 2011Q1–Q3 in one discussion, while Table 4's note says Q1–Q2; exact exclusion masks must therefore be reconciled.

Table 4 illustrates the effect: full-sample pseudo-real-time passenger-car news has standard deviation 9.52 versus 6.39 excluding the earthquake, and industrial-production news 2.58 versus 1.79. GDP news has mean −0.05 and standard deviation 0.79 in the pseudo exercise, versus −0.07 and 0.82 with real-time inputs. These values characterize surprises in each series' transformed units, not portfolio risk. The source's observation that a mean lies within two **standard deviations** is not a formal test of zero mean; a standard error and temporal dependence would be required.

## Reproduction boundary and takeaway

The article specifies a clear architecture: a selected mixed-frequency panel, one factor with two lags, AR(1) idiosyncratic dynamics, EM/Kalman estimation, expanding forecasts and release-level news. Exact replication additionally needs the historical calendar, vintage archive, all transformation exceptions, standardization and seasonal-adjustment conventions, aggregation matrix, convergence settings and forecast-evaluation masks. The supplied PDF contains neither executable code nor that complete database.

The supported conclusion is that a compact activity-and-survey model tracks Japanese GDP and is broadly comparable with the examined professional forecasts. Adding timely financial series does not materially improve this particular exercise. The earthquake, data revisions and uncertainty in the loss comparisons delimit that result. Its main application is disciplined real-time economic monitoring, with an auditable explanation of why each release changes the estimate.
