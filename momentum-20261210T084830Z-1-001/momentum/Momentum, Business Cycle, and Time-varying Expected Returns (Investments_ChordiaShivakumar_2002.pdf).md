# Momentum, Business Cycle, and Time-varying Expected Returns

Tarun Chordia and Lakshmanan Shivakumar, *Journal of Finance* 57(2), April 2002, pp. 985–1019. [Source PDF](<../../Finance/Investments_ChordiaShivakumar_2002.pdf>). All 35 PDF pages were read, including both appendices and all ten tables. Printed page number equals PDF page number plus 984. The note uses the published sample and numerical results, without treating the paper as evidence about later momentum performance.

## Why this matters

Momentum can reflect continuation in firm-specific shocks, persistent industry movements, or persistent differences in conditional expected returns. Those mechanisms suggest different risk controls and different reasons for an apparent abnormal return. This paper tests whether a small common set of macroeconomic predictors can account for stock and industry momentum profits even though a conventional unconditional factor adjustment does not.

The innovation is a sequence of stock-level rolling forecasts, return-component sorts, and conditional double sorts. The authors find that momentum formed from macro-predicted return components earns positive returns, while momentum formed from unexplained components does not. They also show that industry adjustment alone leaves individual-stock momentum, whereas macro-predictability adjustment removes its positive average in their tests.

The central qualification is that the return model is a forecasting regression, not an estimated equilibrium pricing kernel with cross-sectional restrictions. The paper explicitly allows a behavioral interpretation of common macroeconomic predictability. It therefore supplies an alternative decomposition and evidence consistent with time-varying expected returns, not proof that momentum is rational compensation for a particular priced risk. In practice, an “explained” return can also be a noisy fitted component; forecast calibration and portfolio inference must be examined separately.

## Universe, dates, and the baseline six-by-six strategy

The universe is NYSE–AMEX stocks in monthly CRSP, not the broader universe including Nasdaq. Each formation month $t$, eligible stocks must have returns from $t-6$ through $t-1$. Rank their six-month formation returns into deciles. Within each decile, stocks receive equal weights. The top decile is P10 and the bottom P1; long P10 and short P1 for months $t$ through $t+5$.

Form a new vintage every month. The monthly strategy payoff combines the six currently active formation vintages with equal one-sixth allocations. This produces one calendar-time monthly return series rather than treating every overlapping six-month holding return as an independent observation. Portfolio vintages still overlap economically, and rolling estimation later creates dependence requiring appropriate inference. A six-month formation horizon, six-month holding horizon, and monthly vintage initiation are distinct parts of the design.

The main baseline has no gap between formation and holding. A robustness check instead ranks $t-7$ through $t-2$ and begins holding at $t$, introducing a month for implementation and reducing bid–ask bounce concerns. That gap version yields 1.02% per month in July 1963–December 1994, stronger than the no-gap baseline. It should not be substituted silently into the other tables.

Raw-strategy coverage starts in July 1926 and ends in December 1994. The authors report separately July 1926–December 1950, January 1951–June 1963, and July 1963–December 1994. Forecasting-model estimation begins in January 1951, following the Treasury–Federal Reserve Accord, because Treasury-bill yields were then allowed to vary more freely. With at least two years of estimation data, many forecast-adjusted results begin in January 1953. A direct comparison of raw and adjusted strategies must use the same eligible stock-months.

No explicit stock-price cutoff, microcap filter, transaction costs, stock-borrow constraints, financing assumptions, delisting-return convention, or detailed missing-security treatment is disclosed. Equal-weight deciles can be sensitive to small illiquid firms. The gross long-minus-short payoff is not automatically a net investable return or a return on a uniquely specified margin-capital account. A replication should record these unresolved implementation choices and reproduce the source's universe before testing modern screens.

Table I's monthly mean payoffs are 0.27% for the complete 1926–1994 sample, with $t=1.10$; −0.61% before 1951, $t=-1.12$; 0.83% for January 1951–June 1963, $t=3.28$; and 0.73% for July 1963–December 1994, $t=2.51$. The full-sample average is not significantly positive despite the familiar post-1951 result. This sample dependence is part of the evidence, not a footnote to remove when describing momentum's profitability.

January is particularly important. In July 1963–December 1994, the mean is 1.51% outside January, $t=6.52$, but −7.97% in January, $t=-4.34$. Overall, 67.46% of monthly payoffs are positive. The sign-test percentages are different evidence from a mean-return test: frequent modest gains can coexist with unusually large negative January outcomes. The paper discusses tax-loss selling as a possible reason but does not estimate a causal tax mechanism.

## Macroeconomic predictors and the rolling forecast

Four common lagged variables predict each stock's next monthly return:

- DIV: trailing twelve-month dividends on the CRSP value-weighted market index divided by its current level.
- YLD: the yield on a three-month Treasury bill.
- TERM: average Treasury-bond yield for maturities greater than ten years minus the three-month Treasury-bill yield.
- DEF: Moody's BAA corporate-bond yield minus its AAA yield.

These are predictor levels, not realized factor-portfolio returns, contemporaneous macro announcements, or stock-specific characteristics. Their economic motivation is time variation in risk premia and business conditions. The authors acknowledge data supplied by Jeffrey Pontiff. Exact vendor revisions, monthly observation conventions, release-time availability, and units used in every table are not completely documented. A coefficient on yields measured in percentage points cannot be transferred directly to decimal yields without rescaling.

For stock $i$, the forecasting equation is

$
R_{i,t}=c_{i0}+c_{i1}DIV_{t-1}+c_{i2}YLD_{t-1}+c_{i3}TERM_{t-1}+c_{i4}DEF_{t-1}+e_{i,t}.
$

Estimate it separately for each stock and each month using the preceding 60 months, with at least 24 available observations. Apply the estimated slopes to predictors dated $t-1$ to forecast month $t$. Optional specifications add a dummy for the return month being January. Coefficients are permitted to change through the rolling windows, but are constant within each estimation window. There is no regularization, cross-stock pooling, hyperparameter optimization, or independent validation-window selection in the disclosed method.

A crucial convention concerns the intercept. For the main decomposition, the predictable macro component excludes the estimated intercept. If $x_{t-1}$ collects the four predictors, define $\widehat m_{i,t}=\widehat c_{i,t}'x_{t-1}$ using slopes only, and $u_{i,t}=R_{i,t}-\widehat m_{i,t}$. Then $u_{i,t}$ is estimated intercept plus forecast error. It is not the OLS residual alone. The reason is to avoid removing cross-sectional average-return differences accidentally captured by the intercept from formation-period information. The authors say including the intercept in the predicted component does not change their qualitative conclusions.

This definition is statistical rather than an orthogonal structural decomposition of every realized return. Out-of-sample forecast errors need not have zero mean, and the component called “stock-specific” can retain common omitted influences. It should not be identified automatically with pure firm-specific news. Conversely, a macro-predicted component may include expectation biases as well as rational expected return variation.

Appendix A motivates the regression from a multibeta model. If $E[R_{i,t}\mid x_{t-1}]=\lambda_0+\sum_k\beta_{ik}\lambda_{k,t}$ and each conditional factor premium is linear, $\lambda_{k,t}=a_{k0}+a_k'x_{t-1}$, then reduced-form stock slopes are $c_{ij}=\sum_k\beta_{ik}a_{kj}$. The empirical exercise does not estimate the common factor-premium coefficients or enforce that cross-sectional factorization. Thus the reduced form is compatible with a conditional risk model, but compatibility is weaker than testing its equilibrium restrictions.

## Forecast timing, fit, and different uses of the model

For most tables, forecasts are generated recursively one month ahead, refitting each month on $t-60$ through $t-1$. A sensitivity check leaves a six-month gap and estimates on the stated $t-67$ through $t-7$ interval. The prose calls this a five-year interval although inclusive endpoints span 61 month labels. Code should resolve that endpoint discrepancy explicitly and compare the adjacent 60-observation convention rather than conceal it.

Figure 1 is a separate event-time descriptive exercise. The authors estimate coefficients before a formation period and hold them fixed while displaying predicted returns over event months $t-12$ through $t+5$. The same $t-67$ through $t-7$ interval is stated. Earlier event-month fits therefore are not all genuine contemporaneous forecasts: some use coefficients estimated with data later than those earlier event dates. The figure demonstrates cross-portfolio structure around formation; it is not an implementable return series. The later rolling-table forecasts should not inherit that fixed-coefficient convention.

Average adjusted $R^2$ is approximately 3.5% without the January dummy and 6% with it for the individual-stock regressions. The authors argue that a low signal-to-noise ratio is unsurprising at the stock level and that the fit does not drive their findings. Splitting by high and low model fit gives insignificant adjusted momentum payoffs in both groups. They also report an insignificant correlation of about +0.03 between adjusted fit and predicted returns.

Low explanatory power does not logically invalidate a forecast mean, but it also does not establish that the fitted value is a well-calibrated expected return. Only 24–60 observations support an intercept and four potentially persistent, correlated macro slopes. Forecast estimation error can be large. The paper's very negative average forecast-adjusted payoffs and correspondingly large uncertainty should be read as model-dependent results, not as precise estimates that momentum's true alpha equals zero.

## Adjustment of raw momentum and the matched-sample control

First keep the usual raw-return ranking and replace realized holding returns with $u_{i,t}$. This asks whether the conventional winner–loser return difference remains after subtracting forecast macro components. It does not ask whether residual-ranked portfolios are profitable; that is the next experiment.

Table III reports the following percentage monthly winner–loser payoffs for the forecast-eligible sample:

| Period | Raw payoff | Forecast-adjusted, no January dummy | Forecast-adjusted, January dummy |
|---|---:|---:|---:|
| Jan. 1953–Dec. 1994 | 0.69 ($t=2.95$) | −1.94 ($t=-1.41$) | −2.02 ($t=-1.47$) |
| Jan. 1953–June 1963 | 0.90 ($t=3.11$) | −3.70 ($t=-1.62$) | −2.62 ($t=-1.23$) |
| July 1963–Dec. 1994 | 0.62 ($t=2.10$) | −1.36 ($t=-0.81$) | −1.81 ($t=-1.08$) |

The positive matched-sample raw result is necessary: losing young or incomplete-history stocks could otherwise explain the difference between Tables I and III. Yet adjustment overshoots the raw premium substantially. “Disappears” means no significantly positive adjusted mean; it does not mean a tightly estimated residual near zero. For the later sample without a January dummy, non-January adjusted payoff is approximately −0.01%, while January is −16.47%. These large seasonal residuals reveal why full-sample mean and precision deserve attention.

The one-month formation/holding gap gives qualitatively unchanged adjusted conclusions. A twelve-month holding experiment has raw payoff 0.69% monthly over January 1953–December 1994, $t=3.66$; after adjustment it is insignificant and below 0.1% in absolute magnitude. That longer-holding result supports persistence of the macro component, but does not replace the six-month baseline or constitute a modern out-of-sample test.

## Direct strategy regression and subperiod checks

To reduce noise from individual-stock regressions, regress the monthly raw winner–loser payoff directly on the four lagged predictors. Refit using the preceding 60 months with at least twelve observations. Define RES as the fitted intercept plus current prediction error, maintaining the same convention of subtracting slopes rather than the full fitted value. The twelve-observation minimum here differs from the stock-level 24-observation requirement.

Table IV uses Newey–West autocorrelation-consistent standard errors because rolling estimates are dependent. The exact bandwidth is not stated. Over January 1952–December 1994, without a January dummy, mean RES is −9.67% with $t=-3.71$ and the mean intercept is −9.09% with $t=-3.42$. With the dummy, they are −5.15%, $t=-2.13$, and −4.77%, $t=-1.92$. These unusually large negative values are printed in the source; they should not be misread as −0.967% or treated as a small pricing alpha.

In the later subperiod, adding the January dummy reduces RES to −1.90%, $t=-1.00$. TERM and YLD slope averages are positive and significant, while the DEF slope is negative in the later sample. In the no-dummy full period, their reported averages are TERM 3.56, YLD 2.62, and DEF −4.43. Units depend on the predictors' yield scale. The signs describe the reduced-form payoff regression, not individual stocks' structural factor betas.

Table V instead estimates independent nonoverlapping five-year subperiod regressions, with 1991–1994 as the last shorter block. TERM and YLD coefficients are positive in all nine displayed blocks. Without the January dummy, their averages are 3.54 and 3.39, with $t=3.97$ and 4.32; average intercept is −8.40, $t=-1.83$. With the dummy, average intercept is −3.84, $t=-0.79$, and mean January coefficient is −7.87, $t=-4.61$. Inference on block-average coefficients assumes independent draws across subperiods, a different construction from the rolling Newey–West exercise.

A footnote also reports regressions fitted on *future* observations as a robustness exercise. Those use $t+1$ through $t+61$ to explain month $t$ and cannot support a tradable forecasting claim. They are an ex-post diagnostic only. Distinguishing the valid lagged procedure from this deliberate forward-looking comparison is essential for reproduction.

## Sorts on predicted and unexplained returns

The more direct component test compounds each stock's six monthly unexplained returns, ranks those compounded values, and holds the top-minus-bottom deciles for six months using raw realized holding returns. Table VI Panel A gives −0.06% per month for January 1953–December 1994, $t=-0.44$, with 49.50% positive months. In July 1963–December 1994 it gives 0.03%, $t=0.18$. Thus this particular macro-residual signal does not reproduce the conventional momentum premium.

Repeating the sort on compounded predicted components gives 0.48% monthly over 1953–1994, $t=2.70$, with 63.15% positive months. The later subperiod is also 0.48%, $t=2.14$. Outside January the complete-period predicted-sort payoff is 0.93%, $t=6.42$, but January is −4.56%, $t=-3.73$. Macroeconomic prediction does not eliminate the seasonal crash pattern simply by becoming the ranking signal.

The compounded component signals are not arithmetically additive: $\prod_s(1+R_s)-1$ generally differs from the sum of products formed separately from $\widehat m_s$ and $u_s$. The paper uses each constructed series as its own sorting signal. An implementation should not force their six-month compounded values to sum to the raw six-month return, nor replace the disclosed compounding with a six-month average without labeling the change.

Table VII conducts sequential five-by-five sorts for July 1963–December 1994. First sort on raw six-month return and, within each quintile, sort on compounded predicted return; then reverse the sequence. Equal-weighted portfolios are held for the next six months. Sequential sorts and independent double sorts are not identical; the authors report similar conclusions from the latter as a robustness check.

When predicted return is sorted first, most raw-return winner–loser differences within its quintiles are insignificant. The highest predicted quintile is an exception: 0.40% monthly, $t=1.99$. Predicted-return spreads remain generally positive within raw-return quintiles, reaching 0.60%, $t=3.82$, in the highest raw-return group. These are graded results, not an exact disappearance of every conditional momentum effect. Table VII's caption also states a twelve-month minimum for estimating stock forecasts, unlike the main 24-month rule. That discrepancy requires a dedicated replication branch rather than an assumed uniform minimum throughout the study.

## Industry momentum and stock momentum after industry control

The industry test forms equal-weighted returns for the twenty industries used by Moskowitz–Grinblatt. Each month rank industries on their prior six-month return, long an equally weighted basket of the top two and short the bottom two, and hold six months with overlapping vintages as before. The source references the earlier classification but does not reproduce a complete SIC mapping in this PDF.

Table VIII gives raw industry momentum of 0.58% monthly for July 1926–December 1994, $t=6.68$; 0.06%, $t=0.35$, before 1951; 0.92%, $t=10.27$, for January 1951–June 1963; and 0.85%, $t=7.39$, thereafter. Unlike individual-stock momentum, later-sample industry momentum is positive in January: 0.70%, though $t=1.49$. The two strategies' seasonality is not interchangeable.

Forecast-adjusted industry momentum over January 1953–December 1994 is −1.97%, $t=-3.01$. In the later subperiod it is −1.11%, $t=-1.47$. The same four macro predictors therefore capture more than the positive average in these portfolio regressions. As with stock-level adjustment, that finding is conditional on the forecasting specification, intercept treatment, and rolling estimation.

Next subtract each stock's industry return during formation and rank the resulting industry-adjusted six-month signal. Holding-period returns remain raw for the main test. Table IX gives 0.76%, $t=3.16$, for January 1951–June 1963 and 0.56%, $t=2.02$, for July 1963–December 1994. Industry adjustment does not fully subsume stock momentum in this universe. The paper attributes differences from the earlier industry study partly to decile versus 30% tail selection and exclusion of Nasdaq.

Macro-adjusting those holding returns gives −1.99%, $t=-1.48$, over January 1953–December 1994 and −1.57%, $t=-0.95$, in the later subperiod. Hence the macro relationship is not merely the industry component relabeled. A robustness check also adjusts holding returns for industry effects, with qualitatively similar conclusions. It remains inappropriate to interpret these residuals as a statistically identified unique economic cause.

## Business cycles and persistence around formation

NBER expansion/contraction labels divide historical holding months, not forecasts of states known in real time. Table II gives expansion momentum of 0.53%, $t=2.35$, and contraction momentum of −0.72%, $t=-0.92$. The difference is 1.25 percentage points per month, $t=2.10$. Some individual recessions have positive payoffs, including six of nine postwar recession episodes. The paper's aggregate statement that profits occur in expansions must not become a claim of negative momentum in every recession.

Table X examines distant event windows using portfolios selected on $t-6$ through $t-1$. In July 1963–December 1994, measuring $t+6$ through $t+11$ gives 0.67% monthly, $t=2.84$. The six months before formation, $t-12$ through $t-7$, give 0.59%, $t=3.73$, and the more distant prior window gives 0.67%, $t=4.95$, over the corresponding endpoint-adjusted sample. These earlier-return comparisons sort using later formation information and are descriptive persistence tests, not historical trading returns available at the earlier date.

The logic is that persistent cross-sectional expected-return differences can appear on both sides of formation, whereas a transitory firm-news reaction might decay. This is suggestive, not uniquely discriminating: common behavioral misvaluation can also persist. Repeated event windows and model variants are not evaluated with a comprehensive multiple-testing correction in the paper.

## Decomposition, appendix calibration, and replication limits

Section III writes returns as conditional expected return plus common factor, industry, and firm-specific components. Under the specified contemporaneous and lead–lag orthogonality assumptions, relative-strength profits decompose into persistence of cross-sectional conditional means, factor autocovariances weighted by loading dispersion, industry autocovariances weighted by industry-loading dispersion, and average own-stock residual autocovariance. The derivation concerns weights proportional to prior return minus the cross-sectional mean, not the exact equal-weight decile strategy. Its clean terms rely on the assumed absence of cross-component serial covariances.

Appendix B further assumes serially uncorrelated factors and a simple residual persistence parameter $\rho$. For the same formation-weighted strategy, the decay between adjacent payoff horizons is $\Delta\Pi=\rho(1-\rho)N^{-1}\sum_i e_{i,t-1}^2$. The observed decay is about four basis points: 0.34% versus 0.30% in successive postformation windows. Residual second moments estimated under constant means or CAPM are 0.07–0.10. Intermediate persistence values between roughly 0.05 and 0.95 would imply more decay than observed; the authors view the implied alternatives as implausible. This calibration rejects a simple mechanism under its assumptions, not all models of delayed information or heterogeneous persistence.

A careful reconstruction should maintain separate output series for raw ranking/raw holding, raw ranking/forecast-adjusted holding, component ranking/raw holding, industry ranking, and industry-adjusted stock ranking. Verify Table I, then the matched-sample raw control in Table III before interpreting adjustments. Preserve the rolling window and minimum-history differences, lag predictor dates, optional January dummy, and overlap convention. Only after matching the historical tables should one introduce point-in-time data, explicit borrow/costs, robustness to forecast shrinkage, and a genuinely later holdout.

The practical implication is to test common predictive structure before labeling a momentum premium entirely firm-specific. The strongest limitation is that common forecastability does not establish priced risk, and highly negative adjusted means with broad uncertainty do not establish a precisely zero alpha. The paper offers a replicable historical challenge to one interpretation of momentum while leaving its structural economic explanation open.
