# Learning from History: Volatility and Financial Crises

Jon Danielsson, Marcela Valenzuela, and Ilknur Zer. January 2018 manuscript, marked forthcoming in *Review of Financial Studies*. [Source PDF](<../../Finance/Deleveraging_DanielssonValenzuelaZer_2017.pdf>). All 47 PDF pages were read, including the eight tables. Page references below are PDF pages, which coincide with printed numbering. The authors' [supplementary tables](https://modelsandrisk.org/appendix/volatility-and-crises/tables/) were also inspected; their equation/table numbering reflects another manuscript version. This note uses the local January 2018 PDF as the numerical reference.

## Why this matters

A low estimate of current market risk need not mean a financial system is becoming safer. Banks and investors can respond to calm conditions by expanding credit and leverage, creating exposures whose eventual unwinding makes the system fragile. The paper tests this mechanism using an unusually long international history rather than estimating another short-sample association around 2008.

Its central contribution is an asymmetric, historically relative measure of market calm. The relevant predictor is sustained volatility below a country's changing normal level, not simply low absolute volatility or a high-volatility alarm. Five-year averages of below-trend volatility predict banking-crisis starts after macroeconomic controls; ordinary volatility levels do not. Auxiliary regressions associate prior calm with subsequent credit and financial-sector leverage gaps. These results support a risk-taking interpretation but do not identify a causal policy experiment.

The research application is a medium-horizon financial-vulnerability indicator. This is neither a tested equity timing strategy nor an instruction to short markets whenever realized volatility falls. There is no traded portfolio, transaction-cost model, or return forecast in the study. Its useful distinction is between the risk visible in prices today and the leverage accumulated while that visible risk is low.

## Sample, outcome, and historical comparability

The main underlying database combines stock-market histories and banking-crisis chronologies for 60 countries over 1800–2010, up to 211 years. There are 25 developed and 35 emerging economies under the IMF classification used by the authors. The panel is unbalanced: the U.S. and U.K. begin in 1800, several European and Australian series start during the nineteenth century, and many emerging markets enter much later. The authors describe about 3,700 country-year observations and 259 distinct banking crises before the successive estimation restrictions. These totals are not the sample size of the preferred regression.

Monthly market-index prices and CPI come from Global Financial Data. Table 1, pp. 38–39, identifies the country-specific coverage and terminal market-index names. Historical indices are spliced: for example, the U.S. uses Macaulay's early bank, insurance, and railroad prices, then the Cowles reconstruction from 1871, and S&P from 1923. A replication must obtain the historical GFD series and splice conventions rather than substitute today's broad-market index retrospectively. The source gives terminal names, not a complete country-by-country history of every predecessor index.

Returns are made real because hyperinflation would otherwise dominate some national histories. Approximately 30% of CPI observations lack monthly frequency and are linearly interpolated. The exact price-return transformation and standard-deviation denominator are not stated in the prose. These choices should be documented in a reproduction, together with index currency, price versus total return, missing-month handling, and CPI alignment. The authors report that nominal- and real-return volatility estimates have average correlations above 0.98 and that nominal-return results are qualitatively similar.

The baseline winsorizes monthly real returns at country-specific 0.5th and 99.5th percentiles, a total 1% treatment. This reduces extraordinary observations associated with wars, hyperinflation, and crises. The procedure is described using each country's return distribution; an explicitly recursive percentile-estimation protocol is not provided. Consequently, one-sided trend estimation by itself does not establish that the complete preprocessing pipeline is free of future information. A strict historical forecasting exercise should compare the reported treatment with expanding-window cutoffs fixed using information then available.

The outcome $C_{i,t}$ equals one in the first year of a banking crisis in country $i$, and zero otherwise. Reinhart–Rogoff supplies the main chronology. Events include closures, mergers, public takeovers, or large government assistance to important financial institutions. The outcome is a crisis start, not every year of an ongoing crisis, a stock-market crash, a sovereign default, or a bank-equity drawdown. Changing that label changes the experiment. Timing within the year is uncertain, which motivates the volatility measurement gap discussed below.

Descriptive crisis frequencies are country-level event counts divided by available years. Table 2 reports mean annual frequencies of 2.45% for emerging economies and 3.51% for developed economies; these are averages over heterogeneous histories, not a constant probability imposed by the model. The U.K. is at 6.64%, New Zealand 0.96%, and Brazil 5.82%. Such comparisons depend on coverage and classifications. They do not show that development itself causes crises.

## Building the volatility state without a two-sided filter

For year $t$, the volatility estimator uses the 12 monthly real returns from July of $t-1$ through June of $t$. The paper calls their standard deviation annual volatility and the figure/table notes specify multiplication by $\sqrt{12}$. A transparent reconstruction is

$
\sigma_{i,t}=\sqrt{12}\,\operatorname{SD}\{r^{real}_{i,m}:m=\mathrm{Jul}(t-1),\ldots,\mathrm{Jun}(t)\}.
$

Each annual observation therefore uses a nonoverlapping monthly block. These are not daily realized variances, implied volatilities, or a rolling twelve-month estimate evaluated every month. The midyear convention reduces contamination from a crisis beginning early in the following calendar year. Moreover, predictive regressions use lagged annual observations; the signal for crisis year $t$ never uses $\sigma_{i,t}$ directly. A reproduction should distinguish the labeling of a volatility observation from the actual final month of information it contains.

Volatility is decomposed into a slow trend and deviation. For a given country, at each observation date $T$, solve the HP problem over information available through $T$:

$
\min_{\tau_1,\ldots,\tau_T}\sum_{s=1}^{T}(\sigma_s-\tau_s)^2+\lambda\sum_{s=2}^{T-1}(\tau_{s+1}-2\tau_s+\tau_{s-1})^2.
$

Retain only the terminal trend estimate $\tau_T$ from that vintage. Repeat recursively. Filtering the complete 1800–2010 history once and then reading off earlier fitted values would use future information and would not implement the design. The baseline is $\lambda=5000$, much larger than a conventional annual-GDP smoothing parameter, because a low value would absorb temporary volatility fluctuations into the trend. Conversely, infinite smoothing would suppress genuine long-run structural changes. The paper motivates this compromise but does not estimate the smoothing parameter by a predictive validation criterion.

Let $d_{i,t}=\sigma_{i,t}-\tau_{i,t}$. The two state variables, from Eq. (2), are

$
\delta^{high}_{i,t}=\max(d_{i,t},0),\qquad\delta^{low}_{i,t}=\min(d_{i,t},0).
$

The low component is negative or zero. It is not the positive magnitude of a volatility shortfall. That sign convention matters throughout: a negative estimated coefficient on $\delta^{low}$ means a deeper shortfall increases predicted crisis risk. A programmer choosing instead $\max(\tau-\sigma,0)$ must reverse the corresponding coefficient's sign. The construction includes zeros outside the relevant regime; it does not estimate each regression only on high- or low-volatility subsamples.

Bolivia and Zambia do not have enough data to estimate the trend in this implementation. Other countries lose early observations to filtering, lags, and missing controls. Table 3's level-volatility regressions have 3,037 and 2,850 observations; the decomposition regressions have 2,211 without controls and 2,134 with controls. These differences are material when comparing model fit. A likelihood or AUROC improvement across different samples cannot automatically be attributed to the predictor alone.

Table 2 gives mean annualized volatility of 23.39% in emerging markets, 16.07% in developed markets, and 20.34% across the whole collection. Mean low components are −3.54, −2.44, and −3.06 percentage points, respectively. The historical-relative transformation is intended to avoid declaring an emerging country's ordinary volatility unusually high merely because it exceeds a developed country's level. It also permits normal volatility to change within a country over centuries.

## Crisis model and estimation

Define a backward average for any regressor $z$:

$
\bar z^{(L)}_{i,t}=\frac{1}{L}\sum_{j=1}^{L}z_{i,t-j}.
$

The preferred horizon is $L=5$. The model is a pooled panel logit with regional and decade indicators and a lagged crisis-history average. Writing the probability rather than taking a logit of the realized binary outcome, a precise representation of Eq. (3) is

$
\Pr(C_{i,t}=1\mid\mathcal I_{t-1})=\Lambda\!\left(\alpha\bar C^{(L)}_{i,t}+\beta_h\bar\delta^{high,(L)}_{i,t}+\beta_l\bar\delta^{low,(L)}_{i,t}+\gamma'\bar X^{(L)}_{i,t}+\nu_{decade(t)}+\eta_{region(i)}\right),
$

where $\Lambda(a)=1/(1+e^{-a})$. All explanatory variables, including controls and prior crisis starts, are averaged over the same lag window. These are averages, not unrestricted distributed-lag coefficients or cumulative sums. A five-year average can represent persistence, depth, or both; it does not require five consecutive negative deviations.

The controls are log GDP per capita from the Maddison database; the change in gross central-government debt divided by GDP from Reinhart–Rogoff; the Polity IV POLCOMP index of political competition; and annual CPI inflation from GFD. Higher POLCOMP represents better institutional quality in the paper's interpretation. These are historical proxies, not a comprehensive observed set of bank balance-sheet or monetary-policy conditions.

The authors initially describe time and cross-section fixed effects in generic notation, but operationally use decades and regions because rare crisis events cause identification problems with more granular country and year effects. Decades begin with 1800–1809, 1810–1819, and so forth. Standard errors are robust and clustered on both country and year. Neither independent country-year observations nor one-way country clustering reproduces their inference.

Maximum-likelihood convergence, exact region coding, HP initialization/minimum history, missing-data rules, the treatment of separations, and the precise marginal-effect averaging convention are not fully specified. The manuscript also does not give an executable forecasting implementation. These gaps should be identified when reproducing the results; filling them with sensible defaults is a new implementation choice, not recovered author information.

## Principal estimates and their units

Table 3's level-volatility coefficient is 0.08 with standard error 0.029 without controls, but −0.02 with standard error 0.049 with controls. The apparent positive level relationship disappears. Absolute deviation from trend remains significant with controls: coefficient 0.26, standard error 0.100. Splitting the deviation shows which side survives conditioning.

In the controlled asymmetric specification, $\beta_h=0.20$ with standard error 0.128, while $\beta_l=-0.31$ with standard error 0.115. The high-volatility coefficient is not significant at conventional levels; the low-volatility coefficient is significant at 1%. Pseudo-$R^2$ is 0.106 on 2,134 observations. A coefficient of −0.31 is a log-odds slope in the table's scaling, not a 31% change in the probability of crisis.

The reported marginal effect for the low component is −1.011 in the table's percentage-probability presentation. The authors interpret a one-percentage-point deeper below-trend volatility shortfall, sustained in the historical average, as approximately a 1.01-percentage-point increase in annual crisis probability. It should not be restated as a 1.01% *relative* increase or applied linearly over arbitrary ten- or twenty-point deviations. Logistic probabilities are nonlinear; the local marginal effect depends on the other regressors and estimated baseline probability.

The signed high and low marginal effects differ, with equality rejected at $p=0.0015$. However, equality of their absolute magnitudes is not rejected: $p=0.3795$. This is an important limit to the asymmetry claim. Significant low volatility and insignificant high volatility do not establish that the absolute low effect is statistically larger. The high side is estimated imprecisely.

The lagged crisis-average coefficient is −7.86, standard error 2.039, consistent with reduced recurrence shortly after a crisis. Political competition has coefficient −0.09, standard error 0.048; the debt/GDP change has coefficient −0.07, standard error 0.026. These conditional associations should not become independent claims that more public debt prevents crises. The authors discuss bank-versus-sovereign vulnerability and the institutional changes following a crisis as possible interpretations.

Table 4 varies $L$ through eleven years. Reported low-volatility probability marginal effects are −0.644, −0.677, −0.801, −0.923, −1.011, −0.939, −0.839, and −0.751 for the displayed horizons 1, 2, 3, 4, 5, 9, 10, and 11. The negative coefficient is significant through ten years, but not at eleven. Different horizons have different usable samples. The five-year maximum is evidence of a medium-run pattern in this exercise, not a prospectively chosen globally optimal holding period or a precisely identified duration of overoptimism.

## Predictive validation

The early-warning analysis estimates a specification retaining low volatility as the predictor and evaluates predicted crisis probabilities over different classification thresholds. The reported in-sample AUROC is 0.76, with 95% confidence interval [0.72, 0.80]. AUROC describes discrimination across thresholds: it does not mean 76% of crises were forecast correctly at a chosen cutoff, nor that calibrated probabilities are correct 76% of the time.

Using the Schularick–Taylor country/time sample and crisis definition for comparison, low volatility yields AUROC 0.80; combining it with credit growth gives 0.85. Those figures differ from the main sample and should be labeled accordingly. The paper contrasts them with the earlier credit-growth model's 0.72 while acknowledging model differences. The comparison is suggestive of complementary information, not a clean isolated horse race with identical estimation choices.

For pseudo out-of-sample validation, the authors estimate using data through 1980, predict each country's crisis probability for 1981, then extend the estimation history annually through 2010. Despite language about rolling forward, this description is an expanding historical sample, not a fixed-length rolling window. They repeat the exercise for different starting training endpoints and report cross-sectional averages of Estrella–Mishkin pseudo-$R^2$: 22.2% when training initially ends in 1980, and 18.0% with a 1960 endpoint.

The source does not report a full sequence of historical probability forecasts, an operational alarm threshold, a policymaker loss function, or precision/recall and intervention costs at an implementable cutoff. It also does not fully explain how decade effects are handled when forecasts enter a decade absent from the training sample. That detail, real-time data revisions, and percentile preprocessing must be resolved before treating the exercise as a deployment-ready early-warning system.

## Credit and leverage mechanism tests

These tests use smaller, more recent samples. BIS private nonfinancial-sector credit/GDP covers 37 countries from the 1960s. Financial-sector assets/equity, from Lee and coauthors, covers 31 countries from the 1980s and aggregates commercial banks, broker-dealers, and other institutions. The source's broad coverage statements are not the final regression counts: Table 5 has 875 credit observations and only 118 leverage observations in the baseline mechanism columns.

For credit ratio $CR$ and leverage ratio $LR$, define positive gaps above recursively estimated trends, for example $G^{CR}_{i,t}=\max(CR_{i,t}-\tau^{CR}_{i,t},0)$. The analogous leverage gap is $G^{LR}_{i,t}$. HP smoothing is 100 for these trends, not the volatility value 5000. The panel regression includes the lag averages of high/low volatility, its own dependent variable, the earlier macro controls, real interest rates, and region/decade effects. Thus it tests whether historical volatility states precede unusually elevated credit or leverage rather than merely explaining their unconditional levels.

Table 5 reports low-volatility coefficients of −2.64 (standard error 0.778) for high credit and −0.59 (0.218) for high leverage. Because $\delta^{low}$ is negative, deeper calm is associated with larger positive gaps. Including high and low dividend-yield components gives −2.39 (0.809) for credit and −0.54 (0.272) for leverage. With aggregate credit also controlled in the leverage equation, the coefficient is −0.57 (0.225). The conditional leverage association therefore is not wholly absorbed by the included credit-level measure.

The prose translates mechanism results into percentage changes, including 0.73% for credit and 0.63% for leverage, but the displayed raw slopes use gap variables and different scaling. It also uses potentially confusing language about an increase in low volatility. A reproduction should prioritize the explicitly signed variables and reproduce the reported transformation before quoting these prose magnitudes as directly comparable elasticities. They are not the crisis-probability marginal effect.

Positive gaps have a mass at zero. Ordinary least squares on them is not automatically an uncensored latent-gap model. The [online supplementary tables](https://modelsandrisk.org/appendix/volatility-and-crises/tables/) compare censored estimators and alternative gap definitions; the low-volatility signs remain negative. They also examine a longer, narrower historical bank-loan dataset. The site differs in some numbering and entries from the local PDF, so its tables should not silently substitute for January 2018 estimates.

These tests support the proposed sequence from calm to risk-taking, but not a uniquely identified causal pathway from volatility through leverage to crisis. Credit demand, policy, asset prices, institutions, and beliefs can move together. No instrument, randomized shock, or structural mediation decomposition isolates their separate effects. The leverage sample's 118 observations is especially important when assessing the mechanism's breadth relative to the century-spanning main result.

## Robustness, limits, and a reconstruction sequence

Table 6 changes the calm-state construction to ten-year historical means, one-standard-deviation bands, and Hamilton-style autoregressive trend extraction. It also changes volatility to calendar-year returns, absolute returns, or GARCH(1,1); adds high/low macro controls and dividend yields; removes fixed effects; uses OLS; removes lagged crisis history; includes the trend; adds real rates or credit gaps; sets HP smoothing to 100; and merges alternative crisis histories. Low-volatility coefficients retain their negative signs and conventional significance in the displayed variants. The precise Hamilton lag search and some GARCH implementation details are not sufficient for bit-for-bit reconstruction from the PDF alone.

Subsamples are informative rather than uniformly supportive. Before 1914, neither high nor low volatility is significant. Postwar data support both; the 1985–2006 Great Moderation supports the low side. The low-volatility marginal effect is −1.400 for developed economies and −0.596 for emerging economies, whereas high volatility is significant only in the emerging subset. The short 1967–2006, 24-OECD-country Romer–Romer chronology produces no significant relationship, and matching the original chronology to that same restricted sample also yields insignificance. The result depends on historical and cross-sectional information richness.

Removing major world/regional crisis periods still leaves a significant low coefficient, −0.39 with standard error 0.172. A separate exercise groups crises into 48 historical episodes, averages preceding five-year signed deviations within each, and then treats episodes as observations. Their average is −0.534 percentage points, with $p=0.0478$. This addresses the possibility that a small number of synchronized crises drive the panel, but the episode grouping is itself a substantive historical classification.

A practical reconstruction starts by rebuilding Table 1's country/index histories and crisis-start labels, then verifying real returns and percentile clipping. Next compute annual July–June volatility in documented units, preserve each recursive HP vintage, and build the signed high/low components. Join controls only after tracking missingness, construct backward averages, and reproduce Table 3's observation counts before comparing coefficients. Re-estimate with two-way clustered inference, calculate probability marginal effects explicitly, and only then implement the expanding forecast exercise. The credit/leverage regressions require separate joins and smoothing parameters and should not inherit the main panel's sample mechanically.

For a modern application, the defensible takeaway is to retain historical calm as a vulnerability variable alongside credit and balance-sheet measures, while maintaining a separate measure of immediate market stress. The source provides evidence that those horizons differ. It does not provide a universal alarm cutoff, a validated capital rule, or a profitable trading overlay. Converting its statistical relationship into any of those decisions requires new calibration and genuinely later data.
