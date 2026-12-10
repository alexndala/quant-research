# Gambling and Comovement

Alok Kumar, Jeremy K. Page, and Oliver G. Spalt, *Journal of Financial and Quantitative Analysis* 51(1), February 2016, pp. 85–111. DOI: 10.1017/S0022109016000089. [Source PDF](<../../Finance/LotteryComovement_KumarPageSpalt_2016.pdf>). The supplied article has 27 pages, including variable definitions. Its separate nine-page [publisher-hosted Online Appendix](https://static.cambridge.org/content/id/urn%3Acambridge.org%3Aid%3Aarticle%3AS0022109016000089/resource/name/S0022109016000089sup001.pdf) was also inspected. Printed page numbers and table numbers refer to the main article unless otherwise stated.

## Why this matters

A portfolio of many speculative stocks can remain exposed to a common investor-demand shock even when its firms have different businesses. If investors who enjoy lottery-like payoffs trade those stocks together, ordinary industry and broad market factors may fail to describe their covariance. The paper investigates this demand-based mechanism rather than estimating another stand-alone stock-return anomaly.

Its contribution combines three forms of evidence: lottery-stock returns covary after controlling for standard factors; that covariance is stronger where a geographic proxy indicates stronger gambling preferences; and investor holdings and trades exhibit the concentration and correlation needed for the proposed mechanism. State lottery sales and local economic conditions provide additional tests of when that common demand component strengthens.

The principal result is about **comovement**, not expected return, a priced risk premium, or a net trading strategy. A beta on a lottery-stock portfolio is not itself an alpha. The authors interpret it as partly nonfundamental sentiment exposure, but the empirical design is observational. Religion-based geography, investor selection, and imperfect measures of fundamentals prevent treating the estimated interaction as a fully isolated causal effect of gambling.

## Hypothesis and empirical structure

The underlying habitat idea is that an investor group concentrates its trading within a category of securities. Correlated changes in that group's willingness or ability to invest can move prices together within the category. Here the category consists of low-priced, volatile, positively skewed stocks, and the proposed investors seek a small chance of a large payoff at a modest purchase price.

Three conditions matter. First, the relevant stocks must share exposure beyond conventional factors. Second, investors with stronger gambling preferences must actually favor and actively trade them. Third, their orders must contain a systematic component; independent speculative decisions would not necessarily produce category-wide demand shocks. The paper tests these separately rather than inferring an entire mechanism from a return correlation alone.

The design is a two-stage empirical analysis. First estimate an annual stock-specific loading on a characteristic portfolio using daily returns. Then regress those estimated loadings across stock-years on lottery characteristics, a gambling-preference proxy, their interaction, and controls. Related tests use investor portfolio choices and trading-imbalance loadings as dependent variables. There is no structural equilibrium model estimating preference parameters or mapping a demand shock quantitatively into price impact.

## Data, periods, and observations

The primary universe is the CRSP/COMPUSTAT merged database, share codes 10 and 11, over 1980–2005. The text reports 66,752 stock-year observations for 8,935 unique stocks before the complete-control sample; the main regressions use 65,981 observations. These counts refer to stock-years, not independent daily returns or distinct firms.

Daily returns, prices, market capitalization, and volume come from CRSP; accounting characteristics and headquarters locations come from COMPUSTAT. Market, size, value, momentum, and risk-free returns come from the Kenneth French library. The source does not publish complete code, all data-linking decisions, minimum daily observation requirements, outlier rules, or point-in-time headquarters reconstruction. Those details remain necessary for an exact numerical reproduction.

Religious adherence comes from the Association of Religion Data Archives' Churches and Church Membership files, covering 133 Judeo-Christian church bodies. Census files provide local demographics. Religion and demographic observations are available for 1980, 1990, and 2000, with linear interpolation for intermediate years. The exact extension rule for 2001–2005 is not stated in the main methods description. A reproduction should not silently extrapolate or forward-fill and call that choice documented.

County inputs are aggregated to metropolitan statistical areas (MSAs) using counties containing headquarters in the sample and weights proportional to the number of firms in each county. This is not automatically a resident-population-weighted MSA measure. Rebuilding geography with a modern MSA map, population weights, or headquarters observed only at the end of the sample could change the experiment.

Several validation samples differ from the main panel. Individual investor trades and month-end holdings come from one large U.S. discount brokerage during 1991–1996. Institutional holdings from Thomson 13F cover 1980–2005. Small-trade proxies from ISSM/TAQ are used during 1983–2000, deliberately stopping before decimalization and widespread institutional order splitting weaken the retail interpretation. State lottery-ticket sales cover 37 states during 1990–2002, so those tests use a shorter and geographically restricted sample.

## Constructing the lottery index

Each year, assign stocks to 20 bins for price, volatility, and skewness. Reverse the price ranking so that the cheapest stocks receive 20; the highest-volatility and highest-skewness stocks also receive 20. Add the three ranks and normalize:

$
LIDX_{iy}=\frac{b^{price}_{iy}+b^{vol}_{iy}+b^{skew}_{iy}-3}{57}.
$

The resulting index lies between zero and one. Equal spacing in this rank index is a construction choice, not a claim that the economic distance between adjacent bins is constant. The index combines three correlated attributes rather than identifying skewness preference independently of volatility and nominal price.

There is a material definition conflict. Section II.A and several table captions refer to **idiosyncratic** volatility and skewness. The printed variable appendix instead defines volatility as total daily-return standard deviation and skewness as total daily-return skewness. It supplies no residual-return model for an idiosyncratic implementation. The source therefore does not determine an unambiguous residual-based signal. A reproduction should document both alternatives or obtain clarification; this note does not invent a factor model and present it as the authors' method.

For characteristic return indices, define lottery stocks above the 70th NYSE percentile of LIDX, low-price stocks below the 30th NYSE price percentile, high-volatility stocks above the 70th NYSE volatility percentile, and high-skewness stocks above the 70th NYSE skewness percentile. The variable appendix specifies prior-year information for the price, volatility, and skewness category screens. The main narrative sometimes abbreviates the lottery cutoff as the 70th percentile without mentioning NYSE; use the more detailed category definition when reconstructing it.

The article says index ranks are assigned across CRSP stocks, while NYSE breakpoints determine the category portfolios. These are distinct steps. It does not fully state rank tie rules, within-year index reconstitution, or all weighting dates. The economically natural lagged annual formation should be made explicit in code rather than inferred to use future daily-return moments during the same outcome year.

## Annual return-comovement estimation

For each stock and year estimate the following daily regression:

$
R_{it}-R_{ft}=\beta_{0,iy}+\beta_{L,iy}C_{-i,t}+\beta_{M,iy}RMRF_t+\beta_{S,iy}SMB_t+\beta_{H,iy}HML_t+\beta_{U,iy}UMD_t+\epsilon_{it}.
$

The characteristic portfolio $C_{-i,t}$ is equal weighted and excludes the stock being explained. That exclusion is essential: leaving the stock in its own index would mechanically induce covariance. The methods describe the characteristic index as an excess return, although the printed appendix sometimes calls it simply a return; this benchmark convention should be kept consistent with equation (1).

The loading $\beta_L$ is the main dependent variable in the second stage. It is a regression coefficient conditional on correlated factors, not a pairwise correlation bounded by one. A coefficient above one or a negative coefficient is possible. The characteristic indices correlate strongly with market and size factors, about 0.65–0.77, making the incremental coefficients conditional decompositions rather than clean orthogonal exposures.

Estimate separate variants using the lottery, low-price, high-volatility, or high-skewness portfolio. These estimated betas are highly correlated: lottery beta correlates about 0.97 with low-price and high-volatility betas and 0.90 with high-skewness beta. Thus the four outcomes provide related robustness evidence, not four independent replications.

The paper also describes value-weight characteristic indices and lottery-minus-nonlottery factors as robustness alternatives. Main estimates use the equal-weight category excess return. Neither the article nor the separate robustness exercise reports an investment strategy optimized or validated using these betas. No forward portfolio construction, transaction costs, or capital allocation follows directly from the estimation.

## How much comovement is observed?

Table 2 first averages annual stock betas cross-sectionally within year, then across years. The mean lottery-index loading across all stocks is 0.336. It rises across LIDX quintiles from −0.076, 0.007, 0.187, and 0.489 to 0.884 in the highest quintile. Corresponding low-price and high-volatility loadings rise similarly; the highest-quintile high-skewness loading is 1.244.

Conditional market beta declines from 0.957 in the lowest LIDX quintile to 0.155 in the highest, while the size-factor loading declines from 0.414 to 0.159. This does not mean lottery stocks have no market risk in an unconditional model. The lottery index itself contains market and size variation and competes with those factors in the same regression.

At a nominal 5% stock-level significance threshold, 14.27% of stocks have a significant lottery-index loading; those stocks account for 12.01% of total market value. Comparable reported stock fractions are about 39.14%, 23.14%, 15.52%, and 13.18% for market, size, value, and momentum loadings. These figures demonstrate economically broad residual category exposure under the authors' model.

They do not estimate the share of total market variance caused by gambling, and 12.01% is not the market-value fraction whose price is proven irrational. The article does not present a multiple-testing-adjusted count or a causal decomposition of each significant beta. Failure to reject other betas, including the reported high rate of joint insignificance among high-LIDX stocks, should not be equated with evidence that their true fundamental exposures are exactly zero.

## Geographic proxy and baseline regression

The gambling-preference proxy is

$
CPRATIO_{a,y}=\frac{\text{Catholic adherents in area }a}{\text{Protestant adherents in area }a}.
$

The argument relies on differences in local gambling norms and some local bias in stock ownership. Headquarters-area preferences matter only to the extent that local investors participate in the stock. This is an aggregate social-environment proxy, not a measurement of an individual shareholder's religion, conduct, or risk preference. A regression association cannot be used to classify every member of a religious group.

The main second-stage specification is schematically

$
\widehat\beta_{L,iy}=a+b_1CPRATIO_{a,y}LIDX_{iy}+b_2CPRATIO_{a,y}+b_3LIDX_{iy}+\boldsymbol c'X_{iy}+\text{industry effects}+\text{year effects}+u_{iy}.
$

Firm controls are previous-year return and turnover, log age in CRSP months, log market capitalization, market-to-book, and an industry-cluster indicator. The cluster indicator requires both that an industry constitute at least 10% of local MSA market value and that the MSA contain at least 10% of that industry's market value. Geographic controls include population, educational attainment, male/female ratio, married households, non-White population share, median age, urban share, and a state macro index. There are 48 Fama–French industry indicators and year effects. Baseline standard errors cluster by firm.

Table 3's lottery-beta interaction coefficient is 0.070 with $t=5.98$. The CPRATIO main effect is −0.035 and the LIDX main effect 0.827. Therefore the conditional effect of the regional proxy is $-0.035+0.070LIDX$: it is not uniformly positive across all stocks. The mechanism concerns the **interaction with lottery characteristics**.

The other interaction estimates are 0.075 for low-price beta, 0.068 for high-volatility beta, and 0.095 for high-skewness beta, with $t$ statistics 6.49, 5.99, and 5.41. Adjusted explanatory power is 0.169 for lottery beta. Because the dependent variable is an estimated annual loading, its sampling error varies across firms; the paper does not report a precision-weighted second stage or a full bootstrap propagating first-stage estimation uncertainty.

For economic scale, compare LIDX 0.33 and 0.68 and CPRATIO 0.72 and 3.20. The interaction implies that the LIDX change affects beta by about 0.307 at the lower CPRATIO and 0.368 at the higher one. The difference in those effects is roughly 0.061 beta units. Comparing the high-LIDX/high-CPRATIO stock directly with the low/low stock also includes the two main effects, giving about 0.34, close to the paper's rounded 0.33 example. These are different contrasts; the larger number is not the pure interaction effect.

Adding MSA fixed effects and clustering by MSA produces a lottery interaction of 0.069 with $t=7.02$. Other characteristic-beta interactions remain similar. This absorbs time-invariant differences in average MSA outcomes, but it does not remove every local characteristic whose effect varies with LIDX or over time. The slow-moving geographic measure is not randomly assigned, and the design lacks a clean excluded instrument or randomized shock to gambling preference.

## Holdings-based and demographic evidence

To reduce reliance on local ownership bias, the authors use actual shareholder portfolios to proxy gambling preference. A household's past portfolio lottery preference is based on LIDX in its prior twelve months of holdings; an institution's uses the previous four quarters. The stock-level measure aggregates its owners' past preferences with holdings-value weights. This links a stock to its actual measured clientele rather than its headquarters location, but introduces endogenous portfolio selection: liking high-LIDX stocks can correlate with unobserved strategies or exposures.

Table 4 instead uses average characteristics of brokerage investors associated with the stock. The caption describes value-weighted characteristics of investors who trade it, while the text emphasizes holders; the precise participation and weighting definition should be preserved as an unresolved detail. Characteristics from 1996 are held fixed for subsequent years through 2005, so later observations are not fresh measurements of the contemporaneous retail clientele.

Reported lottery-beta coefficients are +0.006 on average investor-area CPRATIO ($t=2.81$), −0.001 on age ($t=-2.40$), +0.032 on the male share ($t=2.90$), +0.053 on portfolio concentration ($t=4.72$), and −0.002 on the education measure ($t=-4.34$). Income, professional status, and marriage have the predicted negative signs but are not statistically significant in that table. The prose's broader list of supporting demographics therefore exceeds the set of individually significant results.

The sample for this clientele table is 32,101 observations with industry and year controls. These are correlations involving an incomplete brokerage clientele, not direct observations that each investor was gambling or that demographic attributes cause speculative trading.

## Trading concentration and correlated demand

Table 5 first tests investor-level portfolio lottery exposure, weight in the top two LIDX quintiles, overall turnover, and turnover of high-LIDX stocks. Both retail and institutional investors in higher-CPRATIO areas have greater measured lottery exposure and trade more. Retail tests use about 1.97 million observations over 1991–1996; institutional tests are much smaller and span 1980–2005. Control coefficients are suppressed, and all exact turnover accounting and unit conventions are not fully printed, so the reported slopes should not be turned into precise percentage-point investment effects without verifying scale.

For correlated retail trading, use trades no larger than 5,000 dollars as a retail proxy during 1983–2000. For each stock-month define

$
BSI_{im}=\frac{VB_{im}-VS_{im}}{VB_{im}+VS_{im}},
$

where $VB$ and $VS$ are dollar buy and sell volume. Regress this imbalance on the equal-weight imbalance of a characteristic portfolio, excluding the stock itself, and the market return. Estimate the regression annually using monthly observations. The coefficient on the portfolio imbalance is called retail trading correlation, RTC, but is a beta rather than a normalized correlation. It is estimated from only about twelve observations per stock-year, making minimum-observation rules and estimation noise important; those rules are not fully reported.

Institutional trading correlation, ITC, uses quarterly changes in 13F holdings as a proxy for trades. Changes in holdings are net position changes, not gross order flow, and require corporate-action handling. The article describes ITC as analogous to RTC but does not fully explain how the coarser quarterly observations support its annual estimation or all adjustments. Weak institutional findings may partly reflect this coarseness.

In Table 5 Panel C, the CPRATIO–LIDX interaction for lottery RTC is 0.013 ($t=2.12$); for the retail volume proportion it is 1.025 ($t=5.39$), in the table's reporting units. The interaction for low-price RTC is not significant, and the high-skewness variant is also weaker. It is therefore more accurate to say the direct trading evidence is supportive but uneven across category definitions.

The corresponding institutional lottery ITC interaction is 0.023 with $t=1.80$, below conventional two-sided 5% significance; institutional volume share has a positive interaction with $t=2.07$. These results do not justify treating retail and institutional evidence as equally strong. Neither BSI nor inferred institutional net trading observes investors' subjective motives, and the trade-direction classification procedure is delegated to earlier ISSM/TAQ studies.

## Sources of common demand variation

The first proposed coordinating mechanism is changing enthusiasm for gambling, proxied by annual per-capita state lottery sales. Split state-years at the annual median and repeat the baseline regression. In 1990–2002, the lottery-beta interaction is 0.081 ($t=4.31$) in the high-sales group versus −0.005 ($t=-0.19$) in the low-sales group. A full specification includes the high-sales indicator and all lower-order terms; the triple interaction is 0.083 ($t=2.82$). Comparing significant and insignificant subgroup estimates alone would be insufficient; the triple interaction supplies the more direct difference test.

Lottery sales are not a pure exogenous sentiment shock. Lottery design, availability, income, and state policies can affect them. The evidence supports common variation in gambling-related demand under this proxy but does not isolate a causal shift in taste.

The second mechanism is investors' ability to fund speculative positions when local income and economic conditions improve. The state macro index averages standardized labor-income growth, relative unemployment, and a housing-collateral ratio. Income growth is a year-over-year log difference; relative unemployment divides the current rate by its previous sixteen-quarter moving average; the collateral ratio is log housing equity relative to labor income. The paper does not fully specify sign orientation and standardization windows for combining indicators, even though stronger unemployment would normally indicate weaker conditions. This is a replication gap, not a reason to invent a transformation.

The lottery interaction is 0.125 ($t=5.07$) in high-macro-index state-years versus 0.057 ($t=4.58$) in low-index years. A triple-interaction estimate is 0.086 ($t=3.22$). Retail trading correlation also strengthens in the high-index subsample: lottery RTC interaction 0.016 ($t=2.27$), versus −0.003 and insignificant in the low-index group. The authors interpret this as a funding/income effect conditional on broader conditions, not a contradiction of evidence that gambling appetite may rise during hardship. The empirical index is still a proxy, and local fundamentals can affect both investors and firms.

## Robustness and supplement

The main article reports robustness to industry-adjusted betas, additional fundamental controls, county/state definitions, religiosity, alternative Catholic–Protestant measures, exclusion of cheap stocks, liquidity controls, large-city controls, and regional exclusions. These checks narrow particular confounds without exhausting all alternative explanations.

The separate Online Appendix's Table A1 quantifies several checks. For lottery beta, the interaction is 0.062 with market/industry-adjusted betas, 0.041 with added fundamentals, and 0.063 after excluding stocks below five dollars. Holdings-preference interactions are positive for retail and institutional owners, with different scales from CPRATIO. Excluding New York gives 0.095; excluding each broad region also preserves a positive estimate. The supplement clarifies holdings-value weighting and prior-year averaging. Its checks support robustness, but cannot establish geography's exclusion from all other channels. [Online Appendix, Sections A.1–A.2 and Table A1](https://static.cambridge.org/content/id/urn%3Acambridge.org%3Aid%3Aarticle%3AS0022109016000089/resource/name/S0022109016000089sup001.pdf).

## Reimplementation and interpretation

A careful reconstruction should preserve lagged annual category formation, distinguish the rank index from NYSE category cutoffs, exclude each dependent stock from its characteristic portfolio, estimate annual daily-return betas, and retain the stated firm/MSA clustering choices. It should separately build each investor-data sample and avoid treating 1996-frozen clienteles as contemporaneous. The total-versus-idiosyncratic moment conflict, demographic extrapolation, macro-index orientation, trade classification, ITC estimation frequency, and missing-data rules require explicit decisions or author clarification.

The evidence establishes a robust association between speculative-stock characteristics, measured investor clienteles, common trading, and residual return comovement. The causal interpretation as gambling-induced nonfundamental demand is plausible and supported across several tests, but not uniquely identified. For portfolio research, the useful implication is to stress-test correlated demand across lottery-like holdings rather than assume that business diversification alone eliminates common exposure. The article does not estimate the economic cost of ignoring that covariance, a replicating risk factor with a priced premium, or a profitable hedge after implementation costs.
