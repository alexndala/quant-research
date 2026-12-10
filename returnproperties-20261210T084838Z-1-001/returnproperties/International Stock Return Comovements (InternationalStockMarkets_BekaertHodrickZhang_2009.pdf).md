# International Stock Return Comovements

Geert Bekaert, Robert J. Hodrick and Xiaoyan Zhang (2009), *Journal of Finance*64(6),2591–2626. [Source PDF](<../../Finance/InternationalStockMarkets_BekaertHodrickZhang_2009.pdf>). The 36 PDF pages correspond directly to journal pages 2591–2626. The eight-page [publisher Internet Appendix](https://afajof.org/wp-content/uploads/files/supplements/Internet_Appendix_to_Interna.pdf) was also read, including its classification crosswalk and robustness tables.

## Why this matters

International diversification depends on how stock returns covary, not merely on the number of countries represented. A rise in correlations can reflect higher exposure to common economic risks, a temporary increase in those risks' volatility, or lower stock-specific volatility. These channels have different implications for forecasting future diversification benefits. The paper separates them using flexible global/regional factor models and tests whether apparent globalization trends persist across a long enough sample.

Three contributions organize the study. First, freely estimated global and regional factor exposures fit international comovements better than a country/industry dummy model with fixed unit loadings. Second, broad country correlations do not show a statistically robust common upward trend over 1980–2005; Europe is the main exception. Third, the apparent 1990 s rise of industries over countries reverses after the technology episode, while large-growth versus small-value differences in international correlation become more pronounced.

This is a study of **second moments**. It deliberately avoids estimating expected-return risk prices and does not test an alpha-generating stock-selection signal. Its minimum-variance exercise tests covariance usefulness, with no transaction-cost or capacity model. Historical findings through 2005 should not be presented as a statement about current international correlations.

## Universe, returns and base portfolios

The sample covers 23 developed markets,26 industries and nine size/book-to-market styles from January 1980 through December 2005, yielding 1,357 weekly observations. Weekly frequency reduces, but does not eliminate, international nonsynchronous-trading effects. All returns are in US dollars, and excess returns subtract the US weekly Treasury-bill rate. The source converts CRSP's annualized bill quotation to a weekly rate by dividing by 52; preserve the quotation convention rather than interpreting a monthly annualized number as a monthly return.

US returns and accounting information come from CRSP and COMPUSTAT; other countries use DataStream. Firms must have capitalization above\$1 million. Markets are Canada, France, Germany, Italy, Japan, the United Kingdom, the United States, Australia, Austria, Belgium, Denmark, Finland, Greece, Hong Kong, Ireland, the Netherlands, New Zealand, Norway, Portugal, Singapore, Spain, Sweden and Switzerland. Starts differ: New Zealand and Spain begin 1986, Finland 1987, Greece and Portugal 1988. Historical coverage tends toward larger firms early in the sample.

Country-industry portfolios group firms within each country into a common 26-industry classification, reconciling 30 SIC groups and 40 FTSE level-four groups, then value-weight constituent returns. Country-style portfolios are reformed every six months using country-specific size and book-to-market thirds, producing three-by-three intersections. This within-country ranking avoids making a nominally “small” country incomparable with a much larger one. Use capitalization and book value available at the previous half-year endpoint. US book values are available at fiscal-year ends; DataStream reports monthly book values. Every portfolio needs at least five firms.

These rules imply at most 598 country-industry cells and 207 country-style cells, with actual availability constrained by history and minimum membership. The paper does not provide a complete point-in-time constituent file, every data-cleaning and delisting rule, or the precise publication-delay policy beyond the availability convention. A modern DataStream download may therefore differ from the original vintage.

## General covariance model and estimation windows

Let $R_{j,t}$ denote excess return on base portfolio$j$. The common model is

$
R_{j,t}=E(R_{j,t})+\beta_{j,t}^{g\prime}F_t^g+\beta_{j,t}^{r\prime}F_t^r+\epsilon_{j,t},
$

with zero-mean global and regional shocks. Regions are North America, Europe and the Far East. Regional factors permit partial integration without introducing an unrestricted separate country factor for every market. The model does not assert that the same integration level applies across all regions or dates.

The preferred approach estimates factors, loadings and factor covariances separately in each six-month interval, about 26 weekly observations, giving 52 covariance snapshots. Within an interval, beta is constant; between intervals, it can change freely. The authors also shift half-year starts to April as a robustness check and report qualitatively similar findings.

An alternative full-sample conditional-beta model uses

$
\beta_{j,t}=b_{0,j}+b_{1,j}r_{f,t-1}+b_{2,j}\sigma_{j,\tau-1},
$

where$\sigma$ is the portfolio's volatility over the previous half year. It reduces parameter count but imposes a potentially restrictive form linking exposures to lagged rates and volatility. Its performance is inferior here. “Time-varying beta” in the preferred specification means repeated local estimation, not this particular conditional regression.

Within a half year, combine aligned factor vectors and loadings so that

$
\operatorname{Cov}_\tau(R_i,R_j)=B_{i,\tau}'\Sigma_{F,\tau}B_{j,\tau}+\operatorname{Cov}_\tau(\epsilon_i,\epsilon_j).
$

The factor model's testable restriction is small off-diagonal residual covariance. Portfolio variances along the model covariance matrix's diagonal are set to their **sample** values. Correlations divide every covariance component by the same product of observed portfolio standard deviations. The residual contribution is therefore normalized residual covariance, not the ordinary correlation between two residual series standardized by their own residual volatilities.

The decomposition distinguishes factor-exposure movements from factor-volatility movements. Higher common-factor variance can increase correlations even when beta is constant. Larger idiosyncratic variance generally reduces correlations for fixed common covariance. None of these mathematical channels by itself identifies a causal change in financial integration.

## Candidate factor models

WCAPM uses a demeaned global value-weight market factor. WLCAPM adds a regional market return, first residualized on the global factor within each half year. Orthogonalization simplifies interpretation without changing the span of the regressors. A global-only model omits regional loadings; the world/local version allows them.

WFF adds global SMB and HML. For each country, SMB is the value-weight return difference between the smallest 30% and largest 30% of firms; HML is the corresponding high-minus-low book-to-market difference. Global style factors are demeaned value-weight averages of country factors. WLFF adds regional market, SMB and HML components, orthogonalized against the three global factors. Global factors need not be mutually orthogonal, and neither do the regional factors. Use the full factor covariance matrix rather than assuming a diagonal one.

WAPT extracts three global statistical factors using Jones's heteroskedastic factor procedure, building on asymptotic principal components and an iterative algorithm. WLAPT adds three regionally extracted factors, residualized against the global factors. Extraction and loadings are reestimated every half year. The first three factors explain roughly 50–60% of return variation. This procedure can change factor identity through time; it is not equivalent to estimating one full-sample PCA basis and holding its axes fixed.

The factor normalization gives zero means, unit volatilities and orthogonality at extraction. Regional orthogonalization and cross-region implementation still need a consistent aligned factor representation. Applying ordinary PCA without reproducing the heteroskedastic residual treatment is a related model, not an exact implementation of the preferred statistical-factor estimator.

The Heston-Rouwenhorst dummy model, DCI, fits a weekly cross-sectional regression with a world intercept plus country and industry effects. For portfolio$j$ belonging to country$c$ and industry$i$,

$
R_{j,t}=\alpha_t+C_{c,t}+I_{i,t}+\epsilon_{j,t}.
$

Capitalization-weighted country effects and industry effects each sum to zero. The intercept is then the world value-weight return. Membership imposes unit exposure to the relevant effects, without permitting different loadings within one country or industry. DCS is the corresponding country/style formulation. The authors criticize this rigidity as a covariance model while eventually agreeing with its older substantive conclusion that countries remain important.

## Model-selection loss and inference

For each half-year$\tau$, compute the capitalization-weighted mean squared off-diagonal correlation error:

$
SE_\tau=\frac{\sum_{i<j}w_{i,\tau}w_{j,\tau}(\widehat\rho_{ij,\tau}^{sample}-\widehat\rho_{ij,\tau}^{model})^2}{\sum_{i<j}w_{i,\tau}w_{j,\tau}},\qquad MSE=\frac 1{52}\sum_\tau SE_\tau.
$

Portfolio weights use previous-month capitalization. RMSE is the square root of this average. This is a weighted off-diagonal matrix-fit criterion; it should not be substituted with an unweighted error over all diagonal and off-diagonal cells. A correlation error of .08 means eight correlation points, not an 8% return error.

Compare models using the 52 half-year loss differences and Newey-West errors with four lags. A pooled bootstrap draws 1,000 samples of 52 observations from all model-pair/time differences, including each difference and its negative to center the null at zero. Its two-sided 5% critical t value is about 2.15. Resampling each pair's own differences yields similar conclusions in an alternative check. These comparisons assess estimated sample-covariance fit; they are not evidence that every fitted factor captures an economically causal risk.

Dimensionality is severe: a 598-dimensional covariance matrix contains 179,101 unique entries, while one half year has only 26 time observations. Sample covariance is singular or nearly so. The authors repeat analyses in restricted spaces and at individual-firm level, and separately test subsequent portfolio volatility. This is essential because in-sample flexibility can otherwise dominate mechanically.

## Fit results and out-of-sample portfolio design

TableIII reports country-industry correlation RMSE .362 for a unit-beta world market model, .206 for freely varying world-market beta, .129 for world/local market factors, .174 for WFF, .086 for WLFF, .166 for WAPT and .088 for WLAPT. DCI is .169. For country-style portfolios, WLFF and WLAPT achieve .058 and .068 versus DCS .141. Regional factors and heterogeneous changing exposures are more useful than merely increasing the number of fixed unit dummy factors.

Fixing betas to their cross-sectional or time-series averages sharply worsens fit. For country-industry WLAPT, time-averaged betas yield RMSE .443, compared with .088 for free betas. Statistical-factor rotations over time make this restriction especially delicate: averaging coefficients attached to changing factor identities is a diagnostic of the specified procedure, not necessarily an economically invariant constant-beta counterfactual.

TableII's country-industry loss-difference t-statistics include-8.52 for WLFF versus WLCAPM and-7.74 for WLAPT versus WLCAPM. WLFF versus WLAPT differences are not significant there. The authors use WLAPT as a robust benchmark and WLFF for interpretable beta/volatility decomposition. They do not demonstrate that one model dominates every asset subset and every evaluation criterion.

For the portfolio test, estimate covariance in one half year, compute the unconstrained global minimum-variance weights

$
w=\frac{\widehat V^{-1}\mathbf 1}{\mathbf 1'\widehat V^{-1}\mathbf 1},
$

then hold that portfolio in the next six months. Repeat and average realized volatility. The diagonal still contains sample variances, while off-diagonal entries come from the candidate model. Expected returns do not enter. The formula allows short positions and does not impose gross-exposure, turnover or country limits. The paper does not report a detailed transaction-cost model or exposure-cap sensitivity.

TableIV's country-industry realized volatility is .0961 for WLFF, .0974 for WLAPT and .1130 for DCI, compared with .1180 for a naive international equal-weight portfolio and .1419 for US-only equal weight. Read as annualized volatility, these are 9.61%,9.74%,11.30%,11.80% and 14.19%, consistent with the text's percentage-point comparisons. WLFF improves on DCI by 1.69 volatility points. For style portfolios, the parsimonious WLCAPM is best at 9.33%, compared with WLFF 9.46%, WLAPT 9.49% and DCS 11.28%.

Thus more flexible in-sample fit does not guarantee the lowest future variance. Differences among risk-factor models are modest compared with their advantage over dummy models. These are covariance-based risk results, not net portfolio returns, Sharpe ratios or guarantees under future market conditions.

## Correlation trends: statistical design

Aggregate pairwise sample covariances or correlations using capitalization-product weights, then split them into common-factor and residual contributions. Pair summation and normalization must match: equation(12)'s surrounding normalization text switches between unordered and ordered pairs. A reproducible implementation should either sum$i<j$ and normalize by the same set, or double both numerator and denominator. Mixing the two halves the statistic.

For each of the 52 observations, fit a linear time trend$y_\tau=\alpha_0+\alpha_1\tau+u_\tau$. The paper uses Vogelsang's PS 1 statistic, robust to stationary or integrated errors, and the more powerful Bunzel-Vogelsang Daniell-kernel statistic. Reported two-sided 5% critical values are 2.152 and 2.052 respectively. The latter statistic is scaled differently for 5% and 10% implementations, so its reported t values themselves change with the significance level. Ordinary OLS t tests with a normal 1.96 cutoff do not reproduce these procedures.

The authors reject unit roots in their correlation/variance measures before trend analysis. Nevertheless, only 52 low-frequency snapshots support trend inference. A failed rejection of an upward slope is not proof of constant correlations, and a fitted linear slope cannot indefinitely extrapolate a bounded correlation measure.

They also freeze either betas or factor covariances at time-series averages, applying restrictions in both numerator and variance denominator. These counterfactual series help distinguish short-lived volatility effects from changing common exposures. They are model-based attribution exercises, not randomized evidence that globalization caused a beta change.

## Country, industry and style findings

At base-portfolio level, average country-industry correlation is .366 with standard deviation .106; country-style correlation is .447 with standard deviation .123. Model counterparts closely track their aggregate time variation. All the main base-portfolio trend t-statistics have absolute value below one. Holding factor covariances constant actually produces correlation series weakly negatively correlated with the observed series, whereas fixing betas retains approximately 90–91% time-series correlation. Factor-volatility dynamics therefore explain much short-run correlation movement.

After aggregation to country returns, TableVI gives mean correlations .385 across all countries, .383 for G 7, .558 within Europe and .326 within the Far East. US-versus-Far-East correlation averages .281 and US-versus-Europe .394. Daniell trend t-statistics are 1.272 for all countries,1.224 for G 7,.401 for the Far East and 3.278 for Europe. Europe is the clear positive-trend exception under that test. Its PS 1 statistic 2.076 is below the two-sided 2.152 threshold, illustrating sensitivity to test and one-sided versus two-sided inference.

US-Europe evidence strengthens in 1986–2005: the sample Daniell statistic is 2.090, just above its 5% threshold. European decomposition remains noisy, with early-period factor models overpredicting correlation. The authors' additional beta-freezing experiments point more toward global exposure changes than purely regional exposure changes. This supports a globalization interpretation but does not identify a unique institutional cause or show that every European subgroup has the same trend.

Country/industry comparison aggregates the same base assets in two ways, producing similarly diversified country and industry portfolios. Average industry correlation is .630, well above country correlation .385. The mean country-minus-industry difference is-.245. Its full-sample trend statistic is only .090 under the Daniell method; removing technology, media and telecom does not overturn the lack of a full-period trend.

Restricting attention to 1991–2000 produces a positive difference-trend t-statistic 2.136, or 2.290 under PS 1. Figure 2 shows why: the gap rises sharply around the technology episode, briefly becomes positive and then reverses. Excluding TMT reduces significance without eliminating the short-period positive slope. The main insight is sample-endpoint sensitivity: a temporary low-frequency episode can look like permanent convergence between country and industry diversification benefits.

For styles, TableVIII gives small-stock international correlation .357 versus large-stock .457, a difference of-.100. The narrative says about .05; the table's reported full-sample difference is .10. Neither the small-minus-large trend nor the growth-minus-value trend is statistically compelling alone. Growth and value average .364 and .359.

At the joint extremes, large-growth correlation averages .345 versus small-value .235, a difference .111. Its Daniell trend t-statistic is 2.156, compared with PS 1's 1.424. Both beta and factor-covariance movements contribute in the decomposition. This is evidence of a style-dependent change under one primary trend test, not proof that every growth portfolio increasingly moves together or that small-value stocks necessarily have higher expected net returns.

## Appendix checks and remaining reconstruction inputs

The appendix supplies the actual 26-group industry crosswalk. Its subset tests retain strong factor-model performance, with WLFF ranking fourth in the small Far East extreme-style subset while WLAPT ranks first. The four-firm illustration uses Novartis, Merck, IBM and Nihon Unisys. It is an application to different assets, not a chronological forecast because firm loadings are estimated for each contemporaneous half year. The subset minimum-variance tests also favor risk-factor models over the dummy benchmark, with rankings varying across subsets. These checks reduce concern that the main result is solely an artifact of one enormous portfolio space. They do not eliminate estimation noise or establish one universal winner. Details are in [Tables IA.I–IA.IV](https://afajof.org/wp-content/uploads/files/supplements/Internet_Appendix_to_Interna.pdf).

Exact reconstruction still needs the historical constituent panel and industry codes, region membership implementation, accounting-release availability, handling of empty cells and missing returns, Jones-estimator code and convergence settings, portfolio-weight maintenance, and the precise trend-test code/scaling. Those details should be resolved before treating close numerical differences among models as meaningful. The paper acknowledges the statistical-factor estimation method and cites supplied trend-test code, but does not embed a complete executable pipeline.

## Translating the covariance design into a research implementation

The factor-model comparison is best implemented at the base-portfolio level before aggregating to country or style indices. If portfolio $a$ has constituent-cell weights $v_a$, its model variance is $v_a'\widehat Vv_a$; covariance with portfolio $b$ is $v_a'\widehat Vv_b$. Correlation is formed from those aggregated covariances and variances. Averaging cell-level correlations instead would not generally equal the correlation of the aggregated return series. The paper uses both base-level average-correlation statistics and correlations after aggregation, so retaining their distinct definitions is essential.

For the six-factor Fama-French model, save each half year's coefficient matrix, factor covariance matrix and portfolio sample variances. A fixed-beta counterfactual substitutes the time-average coefficient matrix while retaining that period's factor covariance. A fixed-factor-covariance counterfactual does the converse. Recalculate both common covariance and the return-variance denominators consistently. Holding the numerator fixed while leaving the denominator unrestricted would answer a different question about correlation changes.

The decomposition has an economic identification limit. In a single-factor model with positive exposures and independent residuals, stronger common variance often raises correlation. With multiple correlated factors, negative loadings or changing residual dependence, no universal monotonic statement applies to every pair. The paper's attribution therefore uses estimated matrices and aggregate measures, rather than deriving integration directly from the sign of one correlation change. Portfolio composition can change as well, so repeated sorting means the assets being compared are economic categories rather than permanently fixed security baskets.

Uncertainty should be attached at the frequency relevant to the hypothesis. A weekly factor regression has roughly 26 observations per local fit, while a long-run trend has 52 half-year observations. Thousands of pairwise correlations computed from those same weeks do not create thousands of independent trend histories. Their common factors and overlapping portfolio membership generate strong cross-sectional dependence. The authors' model-loss comparison uses half-year loss differences, which is more appropriate than treating every matrix cell as an independent forecast error.

Finally, out-of-sample risk evaluation needs a clear numerical policy. The raw sample matrix is not invertible in the largest spaces; the factor matrix supplies structure, but a nearly zero estimated residual variance can still create unstable minimum-variance weights. Report condition numbers, gross leverage and sensitivity to small diagonal adjustments in a replication. Such diagnostics are not additional results reported by the paper. They distinguish a covariance model that lowers variance through a robust economic structure from one whose apparent advantage depends on extreme unconstrained positions.

## Limitations and implications for risk research

The analysis is developed-market, dollar-denominated and historical. Currency conversion is part of the observed covariance, so findings cannot be transferred directly to currency-hedged local returns. Weekly sampling mitigates time-zone effects but cannot guarantee synchronous global information. Value weighting reduces some early coverage bias while also emphasizing larger firms; small-style inference remains sensitive to changing coverage.

Residual comovement is interpreted as potential contagion relative to a chosen model. Small residual averages in the best model do not establish that crises cannot transmit across markets. Statistical factors may themselves absorb a contagion shock, and this sample is not a dedicated emerging-market crisis experiment. Likewise, absence of a trend in diversified portfolio residual variance says little directly about firm-level idiosyncratic volatility.

For implementation, compare covariance models under a common investment universe, diagonal convention, estimation window and future holding period. Check numerical conditioning and imposed exposures as well as aggregate RMSE. The core lesson is to separate a structural-exposure story from a temporary-volatility story and to test apparent trends beyond a convenient endpoint. Flexible regional factor models improve measured and prospective covariance usefulness here, while the evidence leaves substantial historical international diversification benefits and important regional/style differences.
