# Frontiers in VaR Forecasting and Backtesting

Maria Rosa Nieto and Esther Ruiz, *International Journal of Forecasting* 32 (2016), pp. 475–501; DOI 10.1016/j.ijforecast.2015.08.003. [Source PDF](<../../Finance/VaRBacktesting_NietoRuiz_2016.pdf>). The complete 27-page review, empirical tables, figures, and references were inspected. Page references use journal pagination. Regulatory descriptions are the review's historical context, not a statement of current capital rules.

## Why this matters

A useful tail-risk system needs a forecast, a measure of uncertainty in that forecast, and a validation procedure appropriate to rare events. Getting the average number of exceptions right is insufficient if exceptions cluster predictably. Conversely, failing to reject a model with only a few tail observations is weak evidence of adequacy. Ranking calibrated forecasts also requires a loss function that rewards the intended quantile rather than excessive conservatism.

Nieto and Ruiz organize the literature into direct conditional-quantile models and location-scale models that first estimate conditional moments. They distinguish point forecasts, uncertainty intervals, adequacy tests, and comparative forecast evaluation. Their original empirical illustration applies a broad menu to S&P 500 daily returns under two rolling-window designs. The review does not introduce one new universally preferred estimator; its contribution is a methodological synthesis and a common-data comparison demonstrating how conclusions depend on sample regime, window length, innovation distribution, and backtest.

The illustration favors relatively parsimonious asymmetric volatility models with skewed heavy-tailed innovations, but does not establish a permanent winner. Many more elaborate methods are reviewed through cited studies rather than implemented in the article. Reproducing every cited algorithm would require those primary papers; this note separates the survey's implemented methods from extensions that it only describes.

## Consistent notation and source corrections

Let $R_t$ be a daily return and $q_{\alpha,t}$ its left-tail conditional quantile given information at $t-1$. Use $\alpha=0.01$ for the empirical exercise and define the loss threshold

$
V_{\alpha,t}=-q_{\alpha,t},\qquad
I_t=\mathbf1\{R_t<q_{\alpha,t}\}=\mathbf1\{R_t<-V_{\alpha,t}\}.
$

In the application the threshold is positive; this sign convention should be kept separate from the signed return quantile throughout code and tables. Correct conditional calibration means $E[I_t\mid\mathcal F_{t-1}]=\alpha$, subject to the usual continuity qualification at the quantile. An observed loss beyond the threshold is an exception, not a realization that by itself invalidates a 1% forecast.

The review's equation (9) writes $\mu_t+q_\alpha^\varepsilon\sigma_t$ as VaR, which is the signed return quantile rather than its negative. Later loss functions and quantile-regression equations similarly switch between positive VaR and negative quantile notation. This note consistently uses $q$ for scoring returns and $V=-q$ for positive loss reporting.

Other printed expressions need care. The Hill estimator below equation (7) uses successive order-statistic differences that telescope and takes logs of symbols previously defined as negative left-tail returns. The standard implementable loss-tail expression is given below. Equation (10) reuses standardized-error notation where GARCH requires the unstandardized return residual; equation (11) uses a contemporaneous innovation in a conditional-variance recursion. The causal recursions below correct that indexing. These are implementation corrections checked against the rendered source, not newly reported empirical results.

VaR does not measure the severity of losses beyond its quantile, and subadditivity is not guaranteed for arbitrary finite-moment distributions. The review's discussion of heavy-tail subadditivity should not be read as a universal theorem that finite first moments suffice. Tail regularity, probability level, and dependence assumptions matter. Its literature-based claims about risk measures are distinct from its own univariate forecasting experiment.

## Empirical design

The full daily S&P 500 sample spans July 25, 2005–May 19, 2014 and contains 2,220 observations in the two reported splits:

| Design | Estimation window $T$ | Forecast count $H$ | First estimation endpoint | Forecast evaluation |
|---|---:|---:|---|---|
| 1 | 1,220 | 1,000 | May 27, 2010 | May 28, 2010–May 19, 2014 |
| 2 | 1,970 | 250 | May 21, 2013 | May 22, 2013–May 19, 2014 |

Every procedure uses a fixed-length rolling estimation window and produces a one-day-ahead 1% forecast. The longer first evaluation contains the 2011 turbulence; the short final-year period is relatively tranquil. Both initial estimation samples include the financial crisis. Thus differences reflect both estimation-window length and evaluation regime; the designs do not isolate one effect while holding everything else fixed.

The evaluation-to-estimation ratios are approximately 0.82 and 0.127. The survey notes that some standard backtests behave better when this ratio is small, since estimation uncertainty can otherwise matter. Even under correct calibration, expected exceptions are only ten in the first period and 2.5 in the second. Independence, duration, and high-lag tests have very little tail information in a 250-day sample.

Returns have little significant linear autocorrelation and an insignificant mean, so the empirical location-scale models set $\mu_t=0$. Absolute returns show persistence in most subperiods, and negative returns correlate with higher future absolute returns. The final year has much weaker detected volatility persistence. These are sample diagnostics, not a proof that conditional volatility is truly constant in that year.

Matlab implementations were written by the first author, with external code used for DQ. The article does not fully identify the downloadable price-data vintage, log-versus-simple-return construction, all missing-day rules, optimization starts and tolerances, variance backcasts, CAViaR initial quantiles, every weighting parameter actually used, or bootstrap counts and seeds. The dates, counts, model families, principal EVT settings, and rolling protocol are clear; exact numerical duplication requires resolving the remaining details rather than fabricating defaults.

## Direct quantile methods

**Historical simulation.** At an origin, sort the preceding $T$ returns increasingly and take $\widehat V=-R_{(\lfloor T\alpha\rfloor)}$ under the paper's order-statistic convention. Quantile indexing and interpolation should be recorded explicitly. Raw HS pools old calm and crisis observations without adjusting for today's volatility. A large negative observation entering or leaving the window can cause predictable jumps; a long window can preserve crisis-era risk long after current volatility falls.

Figure 2 illustrates that mechanism. The 1,220-observation window eventually drops 2008 observations and its forecast falls, while the 1,970-observation window retains their influence through the final year. A smooth estimate can therefore be sluggish rather than reliable. Long-window HS is not a conditional model merely because the window rolls.

**Weighted historical simulation.** More recent observations receive larger exponentially decaying weights, and the forecast is the corresponding weighted quantile. The surveyed Zikovic-Aktan method selects decay through a size-adjusted exception loss and reports values near 0.99. The survey's WHS paths are much lower and more responsive than HS and nearly coincide across the two window designs. That is an empirical illustration, not a mathematical invariance to window length. The subsequent backtests reject WHS strongly, so lower reported risk is not evidence of improved calibration.

**CAViaR.** Conditional quantiles are specified recursively rather than by modeling a complete density. In positive-threshold notation the reviewed families include an autoregressive threshold with lagged absolute return, separate positive/negative return slopes, an adaptive hit-response rule, and an indirect-GARCH square-root recursion. An explicit asymmetric-threshold parameterization is

$
V_t=\beta_0+\beta_1V_{t-1}+\beta_+\max(R_{t-1},0)+\beta_-\max(-R_{t-1},0).
$

This absorbs the survey's nested slope coefficients into $\beta_+,\beta_-$. The adaptive form is

$
V_t=V_{t-1}+\eta\left[\{1+\exp(c[R_{t-1}+V_{t-1}])\}^{-1}-\alpha\right],\qquad c>0,
$

and the indirect form is $V_t=(\beta_0+\beta_1V_{t-1}^2+\beta_2R_{t-1}^2)^{1/2}$. Estimate parameters by minimizing the quantile check loss for $q_t=-V_t$, with admissibility constraints and initial conditions specified. Nonlinear recursive quantile objectives can have local minima; the review does not document a complete initialization search.

Figure 3 shows adaptive and symmetric absolute-value forecasts depend more on estimation window than asymmetric CAViaR and indirect GARCH. Later calibration tests nevertheless distinguish those models. The review also discusses noncrossing quantiles, time-varying coefficients, implied-volatility and liquidity predictors, threshold extensions, and expectiles, without establishing that each extension improves forecasts. An expectile's asymmetry parameter is not automatically the desired quantile probability; the mapping must be estimated or specified.

**Nonparametric conditional distributions.** Kernel-smoothed order statistics, double-kernel distribution estimators, local-polynomial conditional quantiles, and Bayesian predictive-density models avoid rigid distributional forms. Bandwidth selection, sparse tail data, covariate dimension, and computational burden become central. The authors do not implement these procedures in their S&P comparison, so the review supplies a research map rather than a complete executable specification for them.

## Extreme-value methods

Work with positive losses $L_t=-R_t$, sorted decreasingly as $L_{[1]}\geq\cdots\geq L_{[T]}$. For peaks over threshold choose $u=L_{[k+1]}$ and fit a generalized Pareto distribution to the $k$ exceedances $L-u$. With estimated shape $\widehat\xi$ and scale $\widehat\sigma$,

$
\widehat V_\alpha=u+\frac{\widehat\sigma}{\widehat\xi}
\left[\left(\frac{\alpha}{k/T}\right)^{-\widehat\xi}-1\right].
$

At zero shape use the continuous limit $u+\widehat\sigma\log[(k/T)/\alpha]$. This extrapolates below the exceedance probability $k/T$, with the GPD support condition enforced. A tail threshold too low increases approximation bias; one too high leaves too little data and inflates variance.

For a regularly varying positive loss tail, the Hill estimate is

$
\widehat\xi_H=\frac1k\sum_{j=1}^k\log\frac{L_{[j]}}{L_{[k+1]}},\qquad
\widehat V_\alpha=L_{[k+1]}\left(\frac{\alpha}{k/T}\right)^{-\widehat\xi_H}.
$

This requires the heavy-tail/Fréchet case and positive tail losses. It is not the successive-difference formula printed in the review. Tail index often denotes $1/\xi$; confusing it with shape reverses the interpretation of thicker tails.

Block maxima divides observations into blocks, models each maximum with a generalized extreme-value distribution, and converts block-extreme probabilities to the desired underlying quantile. Fréchet, Gumbel, and Weibull correspond to positive, zero, and negative shape. Discarding all but maxima uses data less efficiently than POT; block size and the block-to-daily probability conversion must be fixed.

Raw financial returns are not IID. Filtering conditional volatility before EVT aims to obtain more homogeneous residuals; mere absence of residual autocorrelation is not a guarantee that tail dependence has disappeared. The review also describes Hawkes-POT and duration-based exceedance models for dependence, and time-varying tail-distribution extensions. They are cited developments rather than all being fitted in the illustration. EVT asymptotic convergence can be slow, so a flexible tail model does not remove finite-sample risk.

## Location-scale forecasting and residual tails

Write

$
R_t=\mu_t+\sigma_t\varepsilon_t,\qquad E\varepsilon_t=0,\quad E\varepsilon_t^2=1,
$

with IID standardized innovations under the maintained model. The consistent forecast is

$
q_{\alpha,t}=\mu_t+\sigma_tF_\varepsilon^{-1}(\alpha),\qquad
V_{\alpha,t}=-\mu_t-\sigma_tF_\varepsilon^{-1}(\alpha).
$

A causal GARCH(1,1) recursion uses raw residual $a_t=R_t-\mu_t$:

$
\sigma_t^2=\beta_0+\beta_1a_{t-1}^2+\beta_2\sigma_{t-1}^2,
$

with positive intercept, nonnegative coefficients, and $\beta_1+\beta_2<1$ for the usual finite-variance stationary specification. IGARCH sets the sum to one; zero-intercept RiskMetrics is an EWMA variant. The survey mentions 0.95 for the variance persistence in its historical discussion; this should not be silently replaced by a different convention.

An equivalent causal version of the paper's uncentered EGARCH parameterization is

$
\log\sigma_t^2=\beta_0+\beta_1(|\varepsilon_{t-1}|-\gamma\varepsilon_{t-1})+
\beta_2\log\sigma_{t-1}^2.
$

Centering the absolute-innovation term changes the intercept convention. The leverage sign must be interpreted with the exact parameterization; importing a coefficient sign from another package without translating it can reverse the effect. APARCH, jumps, regime switches, long memory, stochastic volatility, and high-frequency realized measures are reviewed as alternative scale models. Most are not part of the common empirical table.

The implemented parametric innovation laws are Gaussian, Student-t, and Hansen skewed Student-t. Student innovations must be scaled to unit variance; an ordinary $t_\nu$ requires factor $\sqrt{(\nu-2)/\nu}$ when $\nu>2$. Hansen skewed-t is a particular distribution, not any library function named skew-t. Fitting a richer tail without correctly standardizing scale confounds volatility and tail thickness.

Figures 4–6 show that estimated volatility parameters can differ across window lengths while resulting VaR paths remain close. Student tails tend to generate larger thresholds in this example, and distributional differences are most visible during August–December 2011. This is not a general result that estimating volatility parameters accurately is unimportant.

**Conditional HS** computes empirical quantiles of fitted standardized residuals and rescales them with the next conditional volatility. **Conditional EVT** fits a tail model to those residuals instead. The illustration uses GARCH filtering, block size thirty for block maxima, and $k=100$ for GPD and Hill. That tail count corresponds to approximately 8.2% or 5.1% of the two estimation windows, so a common count is not a common tail fraction. Alternative threshold rules by Gonzalo-Olmo and Gençay-Selçuk materially change forecasts; the latter gives higher risk thresholds in this example.

**Filtered historical simulation** resamples standardized innovations and generates predictive returns through the fitted dynamics. Basic FHS holds parameters fixed. The separate bootstrap procedure incorporates parameter uncertainty, changing forecasts and generally raising them in the illustration. For one-step predictions, residual simulation alone does not create a novel economic source of information; it approximates the predictive residual distribution. Multi-step simulation would also propagate future conditional variances, but the empirical exercise is one-step.

The survey additionally covers robust GARCH/GPD fitting, Bayesian predictive simulation, local adaptive volatility, and combinations of forecast models. Their benefits depend on the error law and estimation regime. Combining quantile forecasts is a forecast-combination rule, not generally the same as taking the quantile of a mixture density. Weights should be fitted using information available before the evaluation date.

## Uncertainty intervals

An interval around estimated VaR describes uncertainty about the conditional quantile. It is different from a return prediction interval and from the tail-loss distribution beyond VaR. A sharp point estimate can have a wide uncertainty interval when few tail observations or unstable parameters determine it.

The review surveys analytic quantile approximations, likelihood and empirical-likelihood intervals, data tilting, and bootstrap methods. It emphasizes whether each includes quantile uncertainty alone or also volatility-parameter uncertainty. Fixed-parameter FHS omits the latter; a bootstrap that refits the complete procedure can include it under its assumptions. Heavy tails without fourth moments can invalidate familiar normal approximations or residual bootstraps, especially with asymmetry. Subsample methods and robust procedures are discussed as alternatives.

These methods do not uniformly cover model misspecification. Repeating estimation within a wrong parametric family can give narrow intervals around the wrong quantile. The article calls forecast intervals underused, but does not report a complete common-data interval-coverage competition for all illustrated estimators. Claims about which interval procedures were unavailable refer to the review's publication period.

## Adequacy tests: what each null actually says

Unconditional coverage checks $E[I_t]=\alpha$. The Kupiec likelihood-ratio statistic compares a Bernoulli likelihood with probability $\alpha$ against one with empirical exception frequency. It does not test whether violations are predictable. A model alternating between underprediction and overprediction can have the correct average count.

Christoffersen conditional coverage adds a first-order Markov dependence test to the coverage statistic. It can detect some clustering, but is not equivalent to testing calibration against every variable in $\mathcal F_{t-1}$. The first-order transition counts are particularly sparse at 1% coverage. Rejection and nonrejection both require finite-sample interpretation.

Center the hit sequence as $\delta_t=I_t-\alpha$. Correct conditional calibration implies $E[\delta_tX_{t-1}]=0$ for every admissible instrument. The DQ test uses a finite set of lagged hits and quantile-related predictors. Its power depends on that choice, and its asymptotic reference distribution can be distorted in rare-event samples. The survey uses Manganelli's Matlab code but does not provide a full independent instrument/initialization specification.

The Ljung-Box diagnostic uses sample hit autocorrelations:

$
LB(J)=H(H+2)\sum_{j=1}^J\frac{\widehat r_j^2}{H-j}.
$

The illustration uses $J=5$ and twenty with asymptotic chi-square critical values. The review itself warns those values can be misleading for small samples and 1% tails. Monte Carlo or bootstrap calibration can improve size control under appropriate assumptions.

Duration tests examine time between exceptions. Under independent correctly calibrated hits, durations are geometric with mean $1/\alpha=100$ days. Censoring at sample boundaries and the tiny number of observed durations matter. Quantile-regression validation instead regresses returns on a **signed** forecast quantile and tests intercept zero and slope one. Using the positive loss threshold would require slope minus one. These alternatives can use more information than exception counts but still have finite-sample and stationarity requirements.

Tests across several probability levels use nested hits or predicted densities to gain information. Nested exceptions at nearby levels are highly dependent; the contemporaneous covariance matrix cannot be treated as diagonal and may become nearly singular. Full-density adequacy is stronger in some respects but can prioritize the center over the tail a risk manager cares about.

Parameter estimation and forecast-window scheme matter for all these tests. Rolling, recursive, and fixed fits create different dependence between forecasts and estimation errors. The survey discusses corrections and block bootstrap procedures for this reason. Passing an uncorrected asymptotic test is not a certificate that these issues are absent.

## Actual backtest results

Table 3 uses a 10% rejection threshold. Selected p-values below retain the two evaluation periods separately; rounded 0.00 means very small, not exactly zero.

| Model | CC, period 1 | CC, period 2 | LB(5), period 1 | LB(20), period 1 | DQ, period 1 | DQ, period 2 |
|---|---:|---:|---:|---:|---:|---:|
| HS | 0.00 | 0.00 | 0.00 | 0.00 | 0.02 | 0.33 |
| WHS | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 |
| Asymmetric CAViaR | 0.57 | 0.56 | 0.02 | 0.01 | 0.62 | 0.60 |
| GARCH skewed-t | 0.75 | 0.56 | 0.01 | 0.08 | 0.71 | 0.58 |
| EGARCH normal | 0.01 | 0.63 | 0.76 | 0.62 | 0.01 | 0.31 |
| EGARCH Student-t | 0.21 | 0.93 | 1.00 | 0.01 | 0.12 | 0.70 |
| EGARCH skewed-t | 0.90 | 0.93 | 0.12 | 0.55 | 0.99 | 0.68 |
| Conditional HS | 0.90 | 0.56 | 0.00 | 0.00 | 0.12 | 0.53 |
| Conditional EVT GPD | 0.38 | 0.56 | 0.00 | 0.14 | 0.45 | 0.58 |
| FHS | 0.08 | 0.08 | 0.00 | 0.00 | 0.04 | 0.28 |
| Parameter-uncertainty bootstrap | 0.76 | 0.56 | 0.01 | 0.76 | 0.82 | 0.59 |

Only skewed-t EGARCH survives every reported test in both periods at that threshold. Several methods pass CC and DQ yet fail a longer hit-dependence diagnostic. Conversely, HS passes DQ in the tranquil short sample while failing CC. The review's discussion sometimes groups rejections across tests loosely; the table is the appropriate source for exact model-by-test claims.

The second period's many high p-values do not show that all models are equally accurate. With expected exceptions of 2.5, rejection power is limited. Multiple model/test/window comparisons also create selection issues: identifying one survivor after the fact is not a prespecified out-of-sample model-selection procedure.

## Ranking forecasts and interpreting losses

A quantile-consistent loss in signed-return notation is

$
\ell_\alpha(R_t,q_t)=(\alpha-\mathbf1\{R_t<q_t\})(R_t-q_t).
$

This check loss is nonnegative and targets the desired conditional quantile under standard conditions. More general consistent scores replace the linear difference by the difference of an increasing function. The generalized piecewise-linear expression printed in the review is not a safe universal implementation over negative returns and arbitrary powers; the check loss is unambiguous.

An exception-only squared loss, $\mathbf1\{R_t<q_t\}(R_t-q_t)^2$, measures a different objective. Moving the threshold far enough into the left tail can reduce exceptions and loss without estimating the intended 1% quantile accurately. The survey explicitly warns that such regulatory losses are not generally quantile-consistent.

Table 4 illustrates the difference. In period one, exception-squared loss is 0.66 for Student-t EGARCH, 2.25 for skewed-t EGARCH, and 9.24 for asymmetric CAViaR. Their predictive quantile losses are respectively 0.33, 0.31, and 0.32. Conditional GPD and the parameter-uncertainty bootstrap both have quantile loss about 0.33. In the final tranquil year, many quantile losses are about 0.06; Student-t EGARCH is 0.07, block-maxima EVT 0.10, adaptive CAViaR 0.17, and FHS 0.37. These reported aggregate loss values depend on return scaling and implementation; they are not percentage capital savings.

Comparative inference can use loss differentials, conditional predictive-ability tests with lagged information, or Hansen's superior predictive-ability procedure with a benchmark and stationary bootstrap. The review rotates each eligible model as benchmark. The SPA null in the main text is that the benchmark is not inferior to the alternatives; Table 4's caption instead describes an inferiority null. Use the explicit loss-differential definition and main-text null when interpreting p-values, not the contradictory caption.

A further printed claim equates a sign/median loss-differential test with a HAC t-test on the raw differential. Those test different functionals and are not generally equivalent: signs concern the probability or median of a positive difference, while a t-test concerns its mean. Dependence also invalidates an unconditional binomial reference for signs unless appropriately handled. A replication should specify the desired comparison and use its matching statistic.

Model rankings change with period and scoring rule. The review reports no universal statistically superior procedure. Similar average quantile losses can coexist with different coverage rejections, because adequacy and relative predictive performance answer different questions.

## Data integrity and practical use

Section 5.3 summarizes an external study of large banks' disclosed risk systems, not a new dataset collected by Nieto and Ruiz. It reports that fewer than 6% of the studied banks used appropriately uncontaminated backtesting data in 2005–2008, and that a particular rejection rate fell from 23.5% to 10.8% when fees and intraday revenue were included. The methodological point is that adding revenues outside the forecast's risk definition can mechanically reduce apparent exceptions. A sophisticated backtest cannot repair a mismatch between forecast P&L and realized P&L definitions.

For reimplementation, retain daily records of the estimation window, forecast origin, signed quantile, positive threshold, realized return, hit, residual scale, tail parameters, convergence status, and loss. Fix data timing and transformations first; compare a compact set of prespecified raw-HS, asymmetric-CAViaR, GARCH/EGARCH, and filtered-tail alternatives; then report coverage, hit dependence, conditional tests, quantile loss, and uncertainty together. Additional bootstrap or comparison tests need their own documented resampling counts, block lengths, and estimation/refitting rules. This is an implementation synthesis of the review, not code supplied by its authors.

The survey concerns univariate one-day left-tail forecasts. It does not solve multivariate portfolio dependence, liquidity-adjusted liquidation losses, changing positions, ten-day aggregation under nonlinear dynamics, or a full capital-allocation optimization. Square-root-of-time scaling appears as historical regulatory context, not a general theorem for heteroscedastic heavy-tailed returns. Its final discussion of expected shortfall concerns the limitations of scoring that functional alone; it should not be expanded into a claim that every richer tail-risk system is impossible to validate.
