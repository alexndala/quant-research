# Now-Casting and the Real-Time Data Flow

Marta Bańbura, Domenico Giannone, Michele Modugno, and Lucrezia Reichlin (2013), Chapter 4 of *Handbook of Economic Forecasting*, Volume 2A, pp. 195–237. DOI: 10.1016/B978-0-444-53683-9.00004-9. This note follows the complete 43-page library chapter, including its temporal-aggregation and EM appendix and the bridge-equation results. Printed page number equals PDF page number plus 194.

[Source PDF](<../../Finance/Nowcasting_BanburaGiannoneModugnoReichlin_2013_survey.pdf>)

## Why this matters

A macroeconomic nowcast is a sequence of estimates for a fixed target period as releases arrive, rather than one regression forecast. Its operational difficulty is that GDP, employment, surveys, financial prices, and other indicators have different observation frequencies, release dates, historical coverage, and revision schedules. Treating the latest revised database as if it had been available at each decision date can change both apparent forecast accuracy and the attribution of important information.

The chapter unifies these problems in a joint state-space system. It explains how to infer an underlying economic state from mixed-frequency, incompletely observed data and how to express a nowcast revision as model-based news multiplied by model-based weights. Its original empirical contribution is a daily dynamic factor model for US GDP using 24 quarterly, monthly, weekly, and daily series. The central negative result is valuable: adding the selected high-frequency financial series does not materially improve GDP nowcast accuracy over a broad monthly model, despite their timeliness.

The framework supports an auditable macro research process: preserve vintages, estimate expectations before releases, distinguish surprises from raw values, and reconcile revisions. It does not establish a tradable response to economic announcements or a structural causal interpretation of a statistical common factor.

## Information sets and the joint model

Use $t$ for the economic observation date on the model's time grid and $v$ for a data vintage or release event. These are different clocks. A payroll release observed on one day may concern the preceding month; multiple releases may arrive on the same day. Let $\Omega_v$ contain all observations available at vintage $v$, indexed by their reference periods rather than by publication date. A target such as current-quarter GDP growth is denoted $q$.

Low-frequency observations are treated as high-frequency concepts observed only at specified intervals. Missing observations include both structural gaps between quarterly or monthly measurements and the ragged edge created by publication lags. Unavailable early history is another missing-data pattern, not a reason to discard the entire panel.

The general system, source equations (1)–(2), is

$
Y_t^{K}=\mu+Z_tX_t+g_t,\qquad
X_t=A_tX_{t-1}+h_t,
$

with Gaussian, serially independent disturbances and covariance matrices $R_t$ and $Q_t$. The matrices may vary deterministically with the calendar. $Y_t^K$ holds observed concepts at their respective frequencies; $X_t$ includes latent factors and aggregation states. At each date, select only observed measurement rows. Do not replace unavailable observations with zero measurements.

Conditional on parameters $\theta$, the Kalman filter and smoother give $\widehat X_{t|v}=E_\theta[X_t\mid\Omega_v]$ and its error covariance $P_{t|v}$. Under Gaussian assumptions these are conditional expectations; under suitable non-Gaussian conditions they are minimum mean-square linear projections. Smoothing here conditions on observations available in the given vintage, which may include later reference dates than $t$. It must not condition on later publication vintages in a prospective evaluation.

The dynamic factor model underlying the daily implementation is

$
Y_t=\mu+\Lambda F_t+e_t,\qquad
F_t=\sum_{\ell=1}^{p}\Phi_\ell F_{t-\ell}+u_t,
$

where the high-frequency concepts share a small number of factors. The maintained idiosyncratic covariance is diagonal. Dynamic information and cross-sectional covariation jointly infer missing observations. A large number of series need not imply a separate unrestricted forecasting equation for every pair of variables.

The review attributes foundational nowcasting ideas to Evans and Giannone–Reichlin–Small, principal-components/two-step estimation to earlier work, and large-factor likelihood theory to Doz–Giannone–Reichlin. These are background foundations. The chapter's extension is the treatment and empirical evaluation of a daily system containing flow and stock variables, together with a real-time US exercise.

## Temporal aggregation: reproduce the economic concept first

For a stock variable measured at the end of an interval, the low-frequency level is its high-frequency end value. A $k$-period change is the sum of the underlying $k$ one-period changes. If $y_t=\Delta z_t$, the weights are

$
y_t^{k,s}=\sum_{i=0}^{k-1}y_{t-i}.
$

For a flow level $z_t^{k,f}=\sum_{i=0}^{k-1}z_{t-i}$, its difference between adjacent intervals has triangular weights on high-frequency level differences:

$
y_t^{k,f}=\sum_{i=0}^{2k-2}\omega_i^{k,f}y_{t-i},\qquad
\omega_i^{k,f}=\begin{cases}
i+1,&0\le i<k,\\
2k-i-1,&k\le i\le2k-2.
\end{cases}
$

For $k=3$ the unnormalized weights are $(1,2,3,2,1)$. A stationary flow level itself requires a simple within-period sum rather than the triangular filter used for its change. These distinctions prevent accidental use of an end-of-quarter observation as though it were quarterly production.

The chapter extends the triangular idea to log differences using a Mariano–Murasawa approximation. There is a normalization issue in the displayed derivation on printed pp. 201–202: it replaces the log of a sum with a sum of logs without the averaging factor. Literally, for comparable positive levels,

$
\log\!\left(\sum_{i=0}^{k-1}z_{t-i}\right)
\approx\log k+\frac1k\sum_{i=0}^{k-1}\log z_{t-i}.
$

Consequently, if $y_t$ means the ordinary one-period log difference, the approximate log growth of the flow uses $\omega_i^{k,f}/k$. The chapter prints the unnormalized weights. This is a clarification derived from the definitions, not an additional empirical finding. Constant normalization can be absorbed by an estimated loading for a series or a consistently rescaled latent construct, but the printed approximation is not an exact identity for literal daily log growth. Replication code must document which convention it uses, especially when converting estimates back to percentage growth units.

Instead of retaining every daily factor lag through two quarters, the appendix builds recursive aggregators. For stock-type variables maintain a running within-period weighted sum, resetting at the start of each period. For flow-type changes maintain two states: the current triangular aggregation and the portion of the current interval that will contribute to the next interval. With $R(a,k)$ the positive remainder, the constant-length flow recursion is

$
\begin{pmatrix}F_t^{k,f}\\ \overline F_t^{k,f}\end{pmatrix}
=\begin{cases}
\begin{pmatrix}\overline F_{t-1}^{k,f}+\omega_{k-1}^{k,f}F_t\\0\end{pmatrix},&t=1,k+1,2k+1,\ldots,\\
\begin{pmatrix}F_{t-1}^{k,f}+\omega_{R(k-t,k)}^{k,f}F_t\\
\overline F_{t-1}^{k,f}+\omega_{R(k-t,k)+k}^{k,f}F_t\end{pmatrix},&\text{otherwise}.
\end{cases}
$

The weights outside their support are zero. Separate aggregators are maintained for quarterly flow, monthly flow and stock, and weekly flow and stock concepts, plus the daily factor. With $r$ factors these blocks contain $2r+2r+r+2r+r+r=9r$ entries before any extra factor-VAR lags. The measurement loadings select the appropriate block; the flow auxiliary state's direct loading is zero. Calendar-dependent transitions implement resets and accumulation. Source equation (7) is implicit because contemporaneous $F_t$ enters the aggregation identities; premultiplying by the inverse of its left-hand matrix produces a conventional transition equation.

The appendix also accommodates unequal business-day counts. Let the current interval contain $a$ days, the previous one $b$, and let $k$ be the average interval length. For working-day-adjusted level flows it approximates the reported total by $k/a$ times the current daily sum. The change's weights become

$
\omega_{t,i}^{k,f}=\begin{cases}
k(i+1)/a,&0\le i<a,\\
k(a+b-i-1)/b,&a\le i\le a+b-2,\\
0,&\text{otherwise}.
\end{cases}
$

Those are the appendix's level-difference weights. Log-growth scaling still requires the explicit normalization convention above. Use actual period boundaries and business-day counts rather than permanently treating every month as 22 days. Holiday calendars, treatment of nontrading days, and exact vintage timestamps are practical inputs not fully enumerated in the chapter.

## Estimation, uncertainty, and missing data

The daily model is estimated by maximum likelihood through EM. Initialization uses principal components after spline interpolation of missing observations and filtering to reflect observation intervals. Interpolation is an initialization device, not permission to feed interpolated future releases into the final vintage-specific likelihood.

The E-step runs the Kalman filter and smoother using the current parameters and obtains smoothed means, second moments, and lagged cross moments. The M-step maximizes the expected complete-data likelihood. For the simple centered one-lag factor model, define $M_t=E[F_tF_t'\mid\Omega_v]$ and $M_{t,t-1}=E[F_tF_{t-1}'\mid\Omega_v]$. The transition update is

$
\Phi^{\mathrm{new}}=\left(\sum_tM_{t,t-1}\right)
\left(\sum_tM_{t-1}\right)^{-1}.
$

With complete measurements, the loading update is $\Lambda^{\mathrm{new}}=(\sum_tY_t\widehat F_t')(\sum_tM_t)^{-1}$. For missing data, the source gives a vectorized selection-matrix expression. An equivalent rowwise form under diagonal measurement covariance, useful for implementation, is

$
\lambda_n^{\mathrm{new}}=
\left(\sum_{t:\,n\ \mathrm{observed}}(y_{nt}-\mu_n)\widehat F_t'\right)
\left(\sum_{t:\,n\ \mathrm{observed}}M_t\right)^{-1}.
$

This rowwise expression is a reconstruction of the source's least-squares M-step, not a separately reported estimator. In the daily model, replace $F_t$ with the corresponding frequency/type aggregator and impose zero-loading restrictions. Update diagonal measurement variances from expected squared residuals and the factor innovation covariance from expected transition residual products. Crucially, these expectations include $P_{t|v}$ and lagged covariances; regressing on smoothed factor means alone discards state-estimation uncertainty and is not the same EM algorithm.

For example, a measurement variance update uses

$
E[(y_{nt}-\mu_n-\lambda_nF_t)^2\mid\Omega_v]
=(y_{nt}-\mu_n-\lambda_n\widehat F_t)^2+\lambda_nP_{t|v}\lambda_n'.
$

For transition covariance use the full expansion of $E[(F_t-\Phi F_{t-1})(F_t-\Phi F_{t-1})'\mid\Omega_v]$. Iterate smoothing and parameter maximization. The chapter does not supply the numerical convergence tolerance, maximum iterations, factor-sign normalization, state initialization, all standardization details, or a machine-readable specification of the empirical lag order. Its appendix illustrates a one-lag factor VAR. These choices must be recovered from an implementation or registered transparently; they should not be presented as reported settings.

The assumed observation-frequency idiosyncratic errors are white noise even though aggregation of daily errors generally produces moving-average dependence. Daily financial data also exhibit fat tails and heteroskedasticity. The review cites asymptotic robustness of factor extraction to such misspecification as motivation, while explicitly recognizing possible finite-sample gains from modeling it. That is not a guarantee that model-based confidence intervals are calibrated during crises.

“Filter uncertainty” is the conditional signal-extraction variance for fixed parameters, constructed from smoothed state covariances and measurement loadings. It does not include all parameter, model, or data-revision uncertainty. Re-estimating parameters at each historical forecast origin updates estimates; it does not by itself integrate parameter uncertainty into a predictive distribution.

## News attribution and revision accounting

Suppose $\Omega_{v+1}$ adds a vector of released observations $z$ and temporarily assume old observations are not revised. Define model-based news $a=z-E[z\mid\Omega_v]$, its conditional covariance $V_a$, and target-news covariance $C_{qa}$. Under the joint linear-Gaussian projection,

$
E[q\mid\Omega_{v+1}]-E[q\mid\Omega_v]
=C_{qa}V_a^{-1}a=\sum_j\delta_ja_j.
$

This is source equation (8) in compact notation. A release exactly matching its model forecast creates no news-driven revision. Its raw level can be extreme without changing the nowcast if the model already expected it. The weights reflect timing, predictive covariance, the previous information set, and correlations among simultaneous releases. They are not fixed regression coefficients attached permanently to an indicator.

For a simultaneous batch, use the joint news covariance. Ignoring correlations can double count overlapping information. Contributions can be summed by series groups, but they remain statistical attributions conditional on the model. A change in a series' total fitted contribution is also different from news released about that series: covariance with another newly observed variable can change the former without any new observation of the series itself.

The conditional uncertainty reduction is $C_{qa}V_a^{-1}C_{qa}'$. It is nonnegative for a coherent covariance system at fixed parameters. That theoretical reduction is not proof that realized out-of-sample errors decrease at every update.

Revised back-data break the nested-information assumption. The 2008 illustration separately measures the revision effect by comparing the old observation pattern populated with newly revised back-data against the previous vintage; news effects then concern genuinely new observations. Parameter re-estimation is a further potential source of change. A production reconciliation should retain these components rather than forcing all differences into new-release surprises. Cross-time smoothed covariances needed for news are computed with direct formulas referenced to De Jong–MacKinnon; appending a very large number of state lags is an alternative but can be expensive.

## Exact empirical design and indicator universe

The US application has one factor and 24 series: one quarterly, sixteen monthly, two weekly, and five daily. Table 4.1 reports transformations and illustrative release delays from January 2011. “Log difference” below means both columns are marked; “difference” means only the differencing column is marked.

| Frequency | Indicators and transformations | Illustrative delay after reference period |
|---|---|---|
| Quarterly | Real GDP, log difference | 28 days |
| Monthly | Industrial production, log difference | 14 days |
| Monthly | Manufacturing PMI, difference | 3 days |
| Monthly | Real disposable personal income; personal consumption expenditure, log differences | 29 days |
| Monthly | Unemployment rate, difference; nonfarm payrolls, log difference | 7 days |
| Monthly | Housing starts; new residential sales, log differences | 19; 26 days |
| Monthly | Durable-goods orders, log difference | 27 days |
| Monthly | Finished-goods PPI; CPI, log differences | 13; 14 days |
| Monthly | Imports; exports, log differences | 43 days |
| Monthly | Philadelphia Fed business conditions, difference | -10 days |
| Monthly | Retail and food services sales, log difference | 14 days |
| Monthly | Conference Board consumer confidence, difference | -5 days |
| Weekly | Bloomberg consumer comfort, difference; initial jobless claims, log difference | 4 days |
| Daily | S&P 500; WTI oil; 10-year Treasury rate; 3-month Treasury bill rate; major-currency trade-weighted exchange index, log differences | 1 day |

Negative survey delays mean release before the reference month ends. The table marks log transformations for the two interest rates as well; replacing them with raw yield changes would modify the specification. The source does not enumerate every raw provider identifier, seasonal-adjustment vintage, or handling rule for nonpositive rates. Indicators were selected as headline “market moving” releases, not by a reported recursive variable-selection contest.

Forecast evaluation spans 1995–2010. Estimation expands from the first business day of January 1983; consumer comfort begins in 1985 and is handled as shorter history. Forecasts are produced on days 7, 14, 21, and 28 of each of four months: the three months of the target quarter and the first month afterward, giving sixteen evaluation positions. The model is re-estimated at every origin. Outcomes are GDP growth from the June 2011 vintage, rather than the advance release.

ALFRED provides historical vintages, but coverage is incomplete. For example, retail-sales vintages begin only in June 2001. For January 1995–May 2001 the exercise uses June 2001 values with a stylized 14-day release delay. Thus the exercise is more realistic than final-vintage pseudo-real-time analysis, but is not uniformly free of later revisions. The paper does not give a complete per-series table of these substitutions. A faithful reconstruction needs both observation values and vintage availability maps.

The comparison models are: the full daily benchmark; a monthly factor model excluding daily and weekly variables; a five-series hard-data factor model using GDP, industrial production, real disposable income, retail sales, and employment, labeled BCDC; twenty-three separate bridge regressions and their equal-weight forecast average; and the Survey of Professional Forecasters at its mid-second-month release date. Bridge predictors are aggregated to quarterly frequency, with missing monthly observations forecast using AR models whose lag orders are selected by BIC. Daily and weekly predictors are first averaged to monthly frequency for those regressions, so partial-month high-frequency information is discarded. The bridge AR lag search range is not specified.

## Findings, numerical scale, and limits of inference

Figure 4.1 reports RMSFE in the plotted quarterly GDP-growth scale. Its bars are not accompanied by an exact numerical factor-model table. Approximate readings are: benchmark RMSFE falls from about 0.60 at first-month day 7 to 0.46 at next-quarter first-month day 28; the monthly model falls from about 0.57 to 0.42; BCDC from about 0.62 to 0.45; and the bridge average from about 0.66 to 0.58. These are graphical approximations in quarterly growth percentage-point units, not annualized percentage points or published exact estimates. SPF is around 0.49 at mid-second-month timing. Precision should not be manufactured by reporting additional decimals read from bars.

The broad monthly model generally matches or improves on the full daily benchmark. Both improve as information accumulates and outperform the bridge average. The hard-data-only comparison performs worse for much of the sequence, consistent with timely surveys being informative. However, BCDC also differs in panel size and indicator composition; its comparison does not isolate surveys through a single-variable randomized intervention. The chapter does not present a full table of pairwise forecast-comparison test statistics establishing every accuracy difference.

Appendix Table A supplies exact two-decimal bridge RMSFEs. Industrial production improves from 0.63 at the earliest origin to 0.49 at the last; payrolls from 0.60 to 0.53; initial claims from 0.63 to 0.52; retail sales from 0.69 to 0.58. In contrast, S&P 500 alone moves from 0.69 to 0.65, and WTI from 0.69 to 0.67. Durable-goods orders improve from 0.71 to 0.57, while the PPI bridge ends at 0.70. These are separate univariate bridge results, not marginal contributions conditional on the multivariate factor model.

Three monotonicity tests examine whether mean squared forecast error weakly decreases, mean squared forecast weakly increases, and forecast-target covariance weakly increases across expanding information sets. Table 4.2 gives benchmark $p$ values 0.50, 0.49, and 0.50; the other model rows are 0.50 throughout. The reported Bridge row averages equation-level $p$ values, which is not itself a calibrated omnibus significance test. Failure to reject monotonicity supports compatibility with the required inequalities; it does not prove strict improvement or forecast rationality. The chapter's concluding language is stronger than this inferential distinction warrants.

For the fourth quarter of 2008, daily updates run from October 1 through January 2009. This explanatory exercise fixes parameters estimated over 1983–2010, so it uses future information relative to the crisis episode and must be distinguished from the recursive out-of-sample comparison. Printed p. 219 reports filter uncertainty declining from 0.066 to 0.015 before the GDP release. The authors attribute 92% of the reduction to macro variables and 8% to daily variables. Monthly employment reports create the largest uncertainty reductions; industrial production also matters. Publication of previous-quarter GDP contributes little after more timely current-quarter indicators are known.

Figure 4.3 shows substantial downward news from September industrial production released in mid-October, followed by generally negative macro news. Financial surprises can move estimates materially but alternate in direction, while weekly contributions are small. The final plotted pre-release nowcast remains above the subsequently revised GDP outturn. The exercise illustrates a mechanism, not perfect crisis foresight or an independent forecast validation.

The estimated daily factor and GDP common component use the latest vintage and full 1983–2010 parameter estimates. They closely track broad GDP fluctuations but are smoothed descriptive series. The common component of S&P 500 returns is much smaller at daily frequencies. Figure 4.6 reports common-component spectral density relative to total stock-return spectral density: around 30% at an approximately eight-year periodicity and below 2% for cycles shorter than a year. These are frequency-specific variance ratios, not total daily stock-return $R^2$ values or evidence of return predictability.

The frequency conversion uses 264 business days per year in the discussion, whereas another footnote uses 244 for an annual aggregation interval. That inconsistency should be resolved explicitly in replication. More broadly, the stock commonality results are model-based decompositions, conditional on one factor and constant parameters, rather than a structural valuation model linking prices to identified cash-flow or discount-rate shocks.

## Reconstructing the exercise responsibly

A reproducible implementation needs a release-indexed archive of each indicator's reference date, publication date, value, revision history, and transformation. Construct each vintage before estimating its means or scaling constants. Map stock and flow observations to the proper aggregation states and test calendar resets on artificial constant and trending series. The log-flow normalization deserves an explicit unit test because a fitted loading can conceal a scale error until output is converted back to GDP units.

At every historical forecast origin, estimate the specified joint model on available data, produce the fixed-quarter nowcast, and preserve both parameters and forecasts. Score all origins against the same designated GDP vintage; separately score advance-release accuracy if that is a different objective. Preserve missing-vintage substitutions as limitations rather than silently calling them genuinely real-time observations.

For release attribution, freeze parameters, evaluate expectations before new releases, and use the joint innovation covariance for simultaneous batches. Reconcile new-observation news, revised back-data, and any parameter changes separately. Check that contribution sums match the actual nowcast change to numerical tolerance. Report conditional filter variance alongside its scope, rather than labeling it complete forecast uncertainty.

The chapter's practical lesson is that timely, coherent processing of headline releases is more valuable than indiscriminately increasing update frequency. Its negative result for five financial indicators is specific to this information set, linear factor structure, GDP target, and evaluation period. The authors discuss conflicting evidence from richer financial panels and leave stochastic volatility, nonlinearities, structural-model links, density forecasts, and alternative data for further research. Those extensions are plausible next experiments, not results established by the source.
