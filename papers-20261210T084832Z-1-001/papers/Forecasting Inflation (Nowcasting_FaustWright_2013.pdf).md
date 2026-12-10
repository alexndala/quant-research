# Forecasting Inflation

Jon Faust and Jonathan H. Wright (2013), *Handbook of Economic Forecasting*, Volume 2A, Chapter 1, pp. 3–56. DOI: 10.1016/B978-0-444-53683-9.00001-3. [Source PDF](<../../Finance/Nowcasting_FaustWright_2013.pdf>). The supplied file contains a section divider followed by the complete chapter; printed chapter pages equal PDF page numbers plus one. All table and figure references below are to the chapter.

## Why this matters

The chapter explains why sophisticated inflation forecasts often struggle to beat a very restricted model. Much of the useful information lies in two endpoints: a good assessment of current-quarter inflation and a credible estimate of its slowly moving long-run level. Once those endpoints are chosen well, a simple decay path between them is difficult to improve systematically. Flexibility can increase estimation error more than it adds useful signal.

The authors combine a broad review with a recursive historical forecast comparison. They compare conventional autoregressions, Phillips curves, stochastic-volatility models, large predictor sets, Bayesian averaging, term-structure models, a DSGE model, and professional forecasts. They then give selected models the same survey nowcast to isolate the contribution of knowing the current state. This endpoint-controlled comparison is the central experimental innovation.

The findings are historical, predominantly from 1985–2011. They do not prove that inflation is universally unforecastable beyond the endpoints, that structural models have no policy value, or that the same shrinkage coefficient will remain optimal in every regime. For a research implementation, the chapter supplies a strong baseline and a careful warning about data vintages, release timing, and model complexity. For inflation-linked instruments, it also separates forecasts from risk premia, liquidity effects, and option-implied risk-neutral probabilities.

## Forecast target, sample, and information set

The four U.S. targets are GDP-deflator inflation, PCE-deflator inflation, headline CPI inflation, and CPI excluding food and energy. GDP uses the GNP deflator before 1992. Define annualized quarter-on-quarter inflation in percentage points as

$
\pi_t=400\log(p_t/p_{t-1}).
$

For monthly CPI data, use the end-of-quarter index value rather than the quarter's average index. Forecast **one particular quarter's inflation**, not cumulative inflation from the forecast date to a distant horizon. Horizons are current quarter $h=0$ and quarters $h=1,\ldots,8$; most tables print 0, 1, 2, 3, 4, and 8. This choice avoids mixing a good nowcast with weak distant-quarter information inside one cumulative average.

Forecasts are made around the middle of the middle month of each quarter. The first is February 1985 and the last November 2011. Model estimation data extend back to 1960Q1, using the vintage available by the forecast cutoff. Published quarterly inflation at that cutoff generally ends at $t-1$. Philadelphia Fed real-time data and vintage Greenbook databases provide the historical information sets.

Evaluate each forecast against the inflation vintage recorded two quarters after the target quarter, rather than the latest indefinitely revised observation. This avoids penalizing forecasters for later conceptual or benchmark revisions they were not attempting to predict. CPI revisions are small; GDP and PCE revisions can be substantial. At distant horizons, only forecast origins whose targets and evaluation vintages have become available enter the error calculation. The last forecast-production date therefore does not imply the same error-evaluation endpoint or sample size for every horizon.

The 77-predictor methods are an explicit exception to strict real-time inputs: their predictors use a single recent revised vintage. The chapter cites evidence that this distinction may not greatly change relative performance, but the design should still be labeled quasi-real-time rather than universally vintage-clean. International exercises also use revised data. Model specifications and priors were selected with knowledge acquired over the broader historical sample; the authors acknowledge that a forecast exercise cannot eliminate the profession's accumulated specification search.

Private Blue Chip and Survey of Professional Forecasters forecasts are aligned to releases available before the cutoff. Use the second monthly Blue Chip release in the quarter, and the SPF release near the beginning of the middle month. For the Fed staff Greenbook, use the meeting forecast closest to but preceding the cutoff. Greenbook observations stop in 2006 because of the publication embargo in the authors' dataset; Blue Chip and SPF extend through the crisis. Consequently, direct comparisons of full-row errors need matching origins if interpreting differences between institutions.

A further qualification is policy conditioning: Greenbook forecasts are conditional on an assumed interest-rate path, not necessarily a forecast of the rate path that actually occurs. The chapter evaluates them as though unconditional, setting that issue aside. Superior or inferior RMSPE under this convention is not a complete assessment of the institution's conditional policy forecast.

## The endpoint benchmark

Measure the local inflation level $\tau_t$ using the latest Blue Chip five-to-ten-year-ahead inflation projection, available twice annually since 1979. Blue Chip supplies long-run GDP-deflator and CPI forecasts. Use GDP-deflator expectations for PCE and CPI expectations for core CPI. Before 1979, approximate the trend by exponential smoothing, $z_t^{ES}=0.95z_{t-1}^{ES}+0.05z_t$, on real-time inflation. The long-run survey is held at its latest available value until updated.

Define the stationary inflation gap $g_t=\pi_t-\tau_t$. Forecast the trend as a random walk, so its forecast remains at the current survey value. The restricted benchmark is

$
g_t=\rho g_{t-1}+\epsilon_t,\qquad \rho=0.46,
$

with no fitted intercept or slope during the evaluation exercise. The coefficient comes from an AR(1) fitted to 1947Q2–1959Q4 GDP-deflator inflation in the 1985Q1 vintage. Thus it is predetermined relative to evaluation outcomes, though not literally free of all historical estimation.

With the most recent observed gap at $t-1$, the natural implementation is $\widehat\pi_{t+h|t}=\tau_t+\rho^{h+1}g_{t-1}$, using the appropriately constructed historical gap. When given a survey current-quarter nowcast $\pi_t^{NC}$, it becomes

$
\widehat\pi_{t+h|t}^{NC}=\tau_t+\rho^h(\pi_t^{NC}-\tau_t),\qquad h\geq0.
$

At $h=0$ this equals the survey nowcast exactly. A starting gap of one annualized percentage point decays to 0.46, 0.212, and 0.045 points after one, two, and four quarters. These are implications of the coefficient, not independently estimated persistence statistics for every target. Historical trend construction must respect the survey vintage at each date; using today's survey value to detrend all previous observations would change the experiment.

This benchmark already contains judgment through its local-mean endpoint. Calling it a purely mechanical forecast independent of surveys would obscure the paper's main comparison. The nowcast extension uses judgment at both ends of the path while imposing the intervening dynamics very strongly.

## Competing models and reconstructible specifications

The conventional direct model fits a separate regression for each horizon, $\pi_{t+h}=a_h+\sum_{j=1}^{p}b_{h,j}\pi_{t-j}+e_{t+h}$. An iterated autoregression estimates a one-step equation and recursively generates intermediate forecasts. Phillips-curve variants add lagged unemployment. Gap versions replace inflation by $g_t$ and add back $\tau_t$ at the forecast origin. Another gap Phillips curve replaces unemployment with its deviation from a time-varying NAIRU, proxied by the long-run Blue Chip unemployment forecast; before 1979 use exponentially smoothed unemployment.

The lag order is chosen by BIC in the AR-GAP specification and reused in models sharing $p$ inflation/gap lags, rather than independently optimizing every model's lag count. The chapter's AR-GAP description prints a horizon-specific equation but also says it is iterated forward. The direct-versus-iterated convention should be resolved against implementation code for exact replication. The maximum BIC lag order and every tie rule are not given.

Two naive forecasts are the last observed quarterly inflation rate and the average of the previous four quarters, the Atkeson–Ohanian version. Their difference matters: one noisy quarterly observation is a poor estimate of the local inflation level, while averaging can remove transient movements.

The unobserved-components stochastic-volatility model is

$
\pi_t=\tau_t+\eta_t^T,\qquad \tau_t=\tau_{t-1}+\eta_t^P,
$

with conditionally Gaussian transitory and permanent shocks of variances $\sigma_{T,t}^2$ and $\sigma_{P,t}^2$. Each log variance follows a random walk, with their innovation vector distributed $N(0,0.2I_2)$ as specified in the chapter. The point forecast is the filtered permanent component. This is not the survey-based trend; it is inferred from inflation alone. Initial state/variance priors, filtering or posterior simulation settings, and burn-in details require the cited model implementation. A time-varying-parameter VAR(2) in inflation, unemployment, and Treasury bill yields generalizes the idea; coefficients and volatilities drift, following the referenced Primiceri methodology.

The term-structure model fits Nelson–Siegel level, slope, and curvature to quarter-end zero-coupon yields, fixing decay at 0.0609 in the source's maturity units. Fit a VAR(1) in these three factors, inflation gap, and unemployment. No-arbitrage restrictions are not imposed. Exact yield maturities, weighting, maturity-unit normalization, and fitting details must be recovered from source data/code before reproduction.

Large-data methods use a balanced panel of 77 quarterly predictors available from 1960Q1. Table 1.1 lists the exact series and transformations: industrial production, payroll categories, labor-market durations and hours, earnings, housing starts, expenditure/output components, yields and spreads, and equity returns/factors. Transformations are levels, logs, log differences, or first differences as indicated. This table, rather than a modern generic macro panel, defines the intended universe.

For each predictor $x_i$, estimate $g_{t+h}=a_i+\sum_jb_{i,j}g_{t-j}+c_ix_{i,t-1}+e_{i,t+h}$. Equal weighting averages these individual-model forecasts. Bayesian averaging assigns equal prior model probabilities and a normal regression-coefficient prior with covariance proportional to $\phi\sigma^2(W_i'W_i)^{-1}$, setting $\phi=2$, and an improper scale prior proportional to $1/\sigma$. Combine posterior-mean forecasts using posterior model probabilities. The prior mean vector is denoted but not fully operationalized in this chapter; the cited Wright implementation supplies additional choices. The authors explicitly treat BMA as pragmatic shrinkage because exogeneity and IID assumptions behind its formal derivation are false here.

The factor-augmented VAR standardizes predictors, extracts their first $m$ principal components, and fits a VAR to gap inflation plus those components. The chapter does not fully specify the factor count/selection rule or all recursive standardization details. Those missing inputs prevent exact reproduction from the prose alone.

The structural competitor is the Smets–Wouters DSGE model, forecast recursively from vintage datasets and reestimated by MCMC at each origin. Use the mean predictive inflation forecast integrating over parameter uncertainty. It forecasts GDP-deflator inflation only. Its standard prior fixes steady-state inflation around 2.5%; DSGE-GAP instead centers that prior on the contemporaneous long-run survey. Posterior-mode forecasts were reportedly similar. Full equations, priors, observables, measurement transformations, and simulation settings are delegated to the cited DSGE work. The chapter is a comparison of that model, not a self-contained DSGE specification.

## Loss, inference, and key forecast results

For model $m$ and horizon $h$, calculate $e_{m,t,h}=\pi_{t+h}^{eval}-\widehat\pi_{m,t+h|t}$ and RMSPE as the square root of its mean squared error. Relative RMSPE divides by the restricted fixed-$\rho$ benchmark's RMSPE on the relevant sample. Values below one are improvements; they are ratios, not percentage-point errors. Ratios from different targets or horizon-specific samples should not be compared as absolute forecast difficulty.

Inference uses a Diebold–Mariano loss-difference statistic, rectangular long-run-variance window with lag truncation equal to the forecast horizon, and the Harvey–Leybourne–Newbold small-sample adjustment. The object is equal **finite-sample forecast accuracy**, distinguished from the null that a smaller nested model is the true population specification. The authors note qualifications for forecast combinations and data revisions. Asterisks denote 10%, 5%, and 1% significance, without a reported family-wise adjustment for the many comparisons.

Selected Table 1.2 ratios are:

| Target and method | $h=0$ | $h=1$ | $h=2$ | $h=4$ | $h=8$ |
|---|---:|---:|---:|---:|---:|
| GDP deflator, direct | 1.06 | 1.00 | 0.96 | 1.09 | 1.34 |
| GDP deflator, iterated AR | 1.06 | 1.02 | 1.01 | 1.24 | 1.53 |
| GDP deflator, UCSV | 0.98 | 0.96 | 0.91 | 0.94 | 1.07 |
| GDP deflator, BMA | 1.00 | 0.91 | 0.89 | 1.09 | 1.19 |
| GDP deflator, DSGE | 1.06 | 1.02 | 1.06 | 1.08 | 1.16 |
| GDP deflator, DSGE-GAP | 1.02 | 0.95 | 0.97 | 0.97 | 1.05 |
| GDP deflator, Blue Chip | 0.81 | 0.85 | 0.87 | 0.94 | unavailable |
| GDP deflator, SPF | 0.82 | 0.84 | 0.86 | 0.91 | unavailable |
| GDP deflator, Greenbook | 0.84 | 0.83 | 0.82 | 0.82 | unavailable |
| CPI, Blue Chip | 0.80 | 0.98 | 1.00 | 0.99 | unavailable |
| CPI, SPF | 0.78 | 0.97 | 1.00 | 0.99 | unavailable |
| Core CPI, iterated AR | 1.05 | 1.11 | 1.54 | 1.71 | 2.13 |
| Core CPI, Greenbook | 0.95 | 0.91 | 0.88 | 0.87 | unavailable |

Stationary level models often drift toward an obsolete long-run historical mean. Gap specifications, stochastic trends, and averaging perform more reliably, but added parameters are not automatically helpful. In PCE inflation, even many apparently competitive methods have ratios above one at every printed horizon; for example AR-GAP is 1.09 at the nowcast and 1.23 at eight quarters. The absence of a PCE survey row reflects forecast availability, not evidence that surveys fail for PCE.

Survey nowcasts improve on the benchmark by roughly 18–22% for GDP and headline CPI. At longer CPI horizons the full survey forecasts are almost indistinguishable from the simple baseline, while GDP surveys retain improvements. All of these percentage changes refer to RMSPE, not squared-error percentages: a ratio of 0.8 means 20% lower RMSPE and 36% lower mean squared error.

## Giving models the same starting point

Table 1.3 injects the Blue Chip current-quarter nowcast into selected model information sets and compares against the **nowcast-augmented** restricted benchmark. At horizon zero, model forecasts equal the supplied nowcast by construction. This changes the denominator from Table 1.2; comparing a 0.9 across those tables as if it were the same experiment would be incorrect.

For GDP deflator, nowcast-augmented UCSV ratios are 0.95, 0.89, 0.90, 0.92, and 1.04 at horizons 1, 2, 3, 4, and 8. DSGE-GAP gives 0.88, 0.89, 0.96, 0.97, and 1.05. Blue Chip remains 0.91, 0.90, 0.91, and 0.94 through horizon four; SPF gives 0.90, 0.88, 0.88, and 0.91. Thus endpoint selection explains much, but not all, of the GDP-survey advantage.

For CPI, the restricted nowcast path is especially competitive: Blue Chip is 0.98, 1.00, 0.98, and 0.99 through horizon four, while AR-GAP is 1.08, 1.05, 1.07, and 1.07. Additional model flexibility generally does not help. Models using the large panel are not all given an equivalent current-quarter predictor nowcast, because that information is unavailable in this dataset; the controlled comparison is therefore not a perfectly uniform treatment of every candidate.

The authors summarize four principles: professional judgment is hard to beat; account for a slowly changing local mean; obtain a high-quality nowcast; and shrink the remaining forecast path heavily. The interpretation is that judgment supplies policy credibility, institutional details, release-specific source information, and exceptional events that a parsimonious macro regression misses. The evidence does not determine whether that judgment could eventually be reproduced with a carefully designed mixed-frequency nowcasting system.

## Robustness, conditional comparisons, and forecast dependence

Removing forecasts for quarters after 2007Q3 leaves the main rankings broadly intact. In the pre-crisis GDP sample, the UCSV four-quarter ratio is 0.88, DSGE-GAP 0.94, Blue Chip 0.93, and SPF 0.89. The crisis raises absolute errors, but does not drive the overall endpoint/shrinkage conclusion. This is a limited robustness comparison, not validation across every future inflation regime.

Many forecasts contain nearly the same information. At four quarters, GDP fixed-$\rho$ forecasts correlate 0.96 with Blue Chip and 0.94 with SPF; the two surveys correlate 0.98. Standard DSGE correlates −0.08 with the restricted baseline over the full sample because it stays near its 2.5% prior center while survey-based trends decline. Shifting its prior raises correlation to 0.50. Similar RMSPE therefore need not imply similar economic dynamics, and good DSGE predictive performance alone does not validate every structural mechanism. Combination exercises often choose all or almost all weight on the survey; some DSGE-GAP mixtures help modestly.

Conditional evaluation defines elevated inflation when the preceding four-quarter average exceeds the trend. Elevated unemployment means the real-time unemployment rate exceeds its preceding twelve-quarter average by more than 0.5 percentage points. That rule selects 1990Q4–1993Q1, 2001Q4–2003Q4, and 2008Q3–2011Q1. These states are observable at the forecast date; NBER-dated early-expansion windows are ex post classifications and cannot directly define a real-time switching strategy.

Table 1.7's high-unemployment results are weaker for Phillips curves than the surrounding prose might suggest. GDP PC-GAP has ratios 1.05, 1.01, 1.05, 1.08, 1.11, and 1.12 across the printed horizons: it does not beat the fixed-$\rho$ benchmark there. It can improve relative to other less restricted alternatives or in particular episodes. Surveys and some short-horizon averages do better: BMA gives 0.83 and 0.82 at one and two quarters; Blue Chip gives 0.78 and 0.83. Small state-conditioned samples and multiple comparisons limit strong claims about a stable regime-switching advantage.

Forecast efficiency is different from winning a horse race. Regressing forecast errors on available information can reveal predictable errors even in the best-performing survey. Such a rejection suggests potential improvement, but estimating a correction need not improve out-of-sample accuracy after parameter uncertainty. The chapter discusses multi-horizon efficiency and variance-bound tests without presenting a universal corrected forecast rule.

## Market inflation compensation is not a direct forecast

Nominal Treasury minus TIPS yields embed expected inflation, inflation-risk compensation, relative liquidity, and other contractual effects. Higher inflation insurance value tends to widen breakevens; a liquidity discount on TIPS tends to raise real yields and narrow them. Inflation swaps also reflect pricing and hedging premia. The chapter's 2008 example shows swap rates and TIPS breakevens diverging as TIPS became distressed collateral; it presents collateral liquidation as an explanation drawn from cited work rather than independently identified causality in this chapter.

For 1999–2011, five-to-ten-year forward breakeven changes have standard deviations 5.1 basis points daily, 21.4 monthly, 27.8 over three months, and 33.9 over six months, using 22 trading days per month. Heteroskedasticity-robust variance-ratio test statistics are −1.38, −2.34, and −2.13 for the latter horizons. The three- and six-month results reject at 5%, indicating mean reversion relative to a martingale-change benchmark.

Two qualifications prevent overinterpretation. First, variance scales with elapsed observations under the relevant martingale benchmark; standard deviation scales with the square root, despite imprecise “volatility” wording in the prose. Second, a rolling five-to-ten-year forward average is not literally the conditional expectation of the same fixed terminal random variable at every date. Treating it as a martingale requires the intended long-run-anchor interpretation and additional stability assumptions. The evidence supports contamination by premia and liquidity, rather than a general theorem that rational rolling-horizon forecasts must be martingales.

An inflation cap pays a notional fraction $\max\{(1+\pi)^n-(1+s)^n,0\}$ at maturity, with realized average inflation $\pi$, strike $s$, and tenor $n$ years; a floor reverses the payoff direction. Option prices reveal risk-neutral tail pricing under a pricing model, not physical deflation probabilities without risk-premium assumptions. The chapter's remarks about emerging derivatives and sample length describe its publication period, not present-day market availability.

## Density forecasts, disaggregation, and international evidence

Point-error accuracy does not provide a complete uncertainty assessment. Constant-width Gaussian or historical-error bands assume stable error distributions. The chapter favors allowing volatility to vary, whether through stochastic volatility, GARCH, quantile models, or judgmental densities. Its UCSV illustration estimates the probability of average GDP inflation over the next two years exceeding 4% or falling below zero. High-inflation probabilities are elevated early in the sample and later near zero; modeled sustained-deflation probability stays below 10%, including the crisis, because permanent-shock variance is estimated to be small. These are model-conditional probabilities, not observed frequencies or a demonstration of calibrated tail coverage.

For headline CPI, Table 1.10 compares direct aggregate forecasts with forecasts of core, food, and energy combined using contemporaneously available CPI weights. All components are expressed relative to the headline trend. Restrict food and energy gap persistence to zero and core persistence to 0.46 to obtain a particularly competitive disaggregate model. At horizons 0, 1, 2, 3, 4, and 8, its absolute RMSPEs are 2.44, 2.44, 2.45, 2.47, 2.48, and 2.43 annualized percentage points. The unrestricted aggregate AR gives 2.65, 2.68, 2.70, 2.80, 2.75, and 2.83. The roughly 14% one-quarter improvement over the unrestricted aggregate AR is a derived comparison; relative to the already restricted aggregate benchmark, the gain is only about 3.6%. The denominator matters.

Forecasting core and evaluating it as headline can also reduce estimation noise when food and energy movements are largely unpredictable and do not pass through persistently. Table 1.11 gives relative RMSPEs of 0.89 for the one-quarter direct core forecast, 0.94 for AR-GAP, and 0.70 for the naive random walk, each relative to the **same method applied to headline**, not relative to the main chapter benchmark. This is a conditional bias/variance argument, not a claim that food and energy do not matter to welfare or policy objectives.

The foreign exercise covers Canada, Germany, Japan, and the United Kingdom, with revised quarterly 1960Q1–2011Q4 data, X12 seasonal adjustment, and recursive forecasts beginning 1985Q1. Long-run Consensus Forecasts supply trend endpoints. The restricted benchmark is hard to improve for Canada, Germany, and the UK. Japan is an exception: AR-GAP ratios are 0.92, 0.87, 0.85, 0.88, 0.86, and 0.87 across the printed horizons, with significant gains. Persistent deflation makes an estimated negative intercept or different trend dynamics useful. These results are not fully real-time and do not include a matched international quarter-on-quarter survey forecast panel.

## Replication priorities and practical takeaway

A faithful reconstruction should begin with the closed-form endpoint path and its exact forecast timestamps, then verify target-vintage extraction and RMSPE denominators before adding model complexity. Save forecasts by origin, target, horizon, input vintage, local-mean survey, and nowcast source. Reestimate only on observations whose outcomes were released by that origin; this is especially important for direct long-horizon regressions. Keep the latest revised predictor-panel results separate from fully vintage-controlled comparisons and match samples when comparing surveys ending in different years.

Exact reproduction of every candidate additionally needs the original series panel, lag-search bounds, UCSV and TVP priors/filter settings, factor-number rule, BMA prior center, yield-curve details, DSGE code/priors/MCMC settings, and handling of missing survey horizons. The chapter supplies the conceptual model family and many important hyperparameters, but delegates substantial implementation to the cited sources. Those omissions should be identified rather than filled with invented historical settings.

The practical conclusion is a forecasting discipline: distinguish current-state measurement, long-run anchoring, and intermediate-horizon dynamics; give competing methods comparable information; and measure whether their extra complexity improves a strong endpoint-controlled baseline. The chapter's historical success for a restricted glide path is evidence about finite-sample forecasting performance. It is a demanding benchmark for further research, not a timeless inflation law or an investment recommendation.
