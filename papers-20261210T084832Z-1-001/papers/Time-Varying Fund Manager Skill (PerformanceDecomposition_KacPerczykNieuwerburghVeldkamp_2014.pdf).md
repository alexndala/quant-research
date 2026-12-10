# Time-Varying Fund Manager Skill

Marcin Kacperczyk, Stijn Van Nieuwerburgh, and Laura Veldkamp. Manuscript labeled “Forthcoming Journal of Finance,” SSRN abstract 1959902, with an appended Internet Appendix carrying a 2013 citation placeholder. The library filename identifies the 2014 paper. [Source PDF](<../../Finance/PerformanceDecomposition_KacPerczykNieuwerburghVeldkamp_2014.pdf>). All 60 file pages were read, including endnotes, nine main tables, Figure 1, and six Internet Appendix tables. Main printed page numbers are one less than PDF page numbers after the title page; appendix numbering restarts.

## Why this matters

A manager can have persistent ability without producing the same kind of observable success every month. This paper argues that skilled managers allocate attention differently over the business cycle: stock-specific selection is more valuable in expansions, while aggregate market timing is more valuable in recessions. Evaluating those tasks separately and unconditionally can miss the underlying ability to switch between them.

The empirical contributions are a holdings-based decomposition of performance into aggregate and stock-specific components; evidence that the same funds excel in expansion picking and recession timing; and a state-weighted Skill Index that predicts subsequent net fund performance. The paper does not estimate a structural model of attention allocation. That interpretation is motivated by a separate theoretical paper and by the patterns documented here.

The Skill Index is useful as a manager-screening hypothesis, but a genuine implementation requires publication-time holdings, vintage recession probabilities, and causal normalization. Several details of those inputs are not fully specified in the manuscript. Full-sample “top fund” classifications establish descriptive cross-state relations; they should not be confused with the separate prospective sorting exercise.

## Sample, matching, and exclusions

The main sample spans January 1980–December 2005, 312 calendar months, of which 38 are NBER recession months, about 12%. CRSP's Survivorship Bias Free Mutual Fund Database supplies returns, assets, age, expense ratios, turnover, loads, and names. Thomson Reuters supplies equity holdings. CRSP stock returns and CRSP/Compustat characteristics provide market capitalization, book-to-market, and momentum. The aggregate market return is the value-weighted return of stocks in CRSP.

The universe is domestic, open-end, diversified, actively managed equity funds. Index and sector funds are excluded, as are fund-quarter observations with less than 80% of assets in stocks. Incubation controls remove observations before a fund's reported starting year and those with missing names. Additional exclusions are less than \$5 million assets in the prior month or fewer than ten stocks. The stock-allocation filter is based on the current quarter, so a prospective reconstruction must distinguish a historical sample restriction from information available to investors at that date.

Endnote 5 gives a hierarchy for objective classification. Exclude CRSP international, municipal-bond, bond/preferred, and balanced objectives. Include ICDI AG, GI, LG, or IN. If ICDI criteria are unavailable, use Strategic Insight AGG, GMC, GRI, GRO, ING, or SCG. If neither is available, use Wiesenberger G, G-I, AGG, GCI, GRI, GRO, LTG, MCG, or SCG; absent these objective codes, a CS common-stock policy can establish eligibility. Reproducing this hierarchy is preferable to replacing it with a modern equity-fund flag.

Share classes are consolidated because they share a portfolio. Sum assets across classes; retain the oldest class's qualitative attributes; average returns, expenses, and loads using lagged class assets as weights. The CRSP–Thomson match follows Kacperczyk–Sialm–Zheng (2008), with approximately 95% matching coverage. The resulting broad panel has 3,477 distinct funds and 250,219 fund-months. Monthly counts range from 158 in May 1980 to 1,670 in July 2001. These are not the exact observation counts of every regression: the main controlled skill regressions use 221,306 observations, for example.

Holdings came from mandatory and voluntary reports. Most of the sample required semiannual disclosure; approximately 49% of funds disclosed quarterly. For 4.6% of otherwise valid CRSP observations, no holdings are available in the preceding six months. The PDF does not provide a complete monthly carry-forward, share-adjustment, stale-holdings, or filing-publication-lag algorithm. Those omissions materially limit a claim to exact replication or immediate live implementation.

Manager names are assembled from CRSP, Morningstar, Nelson's directory, Zoominfo, and Zabasearch, producing 4,267 managers. The source does not give a complete team-manager attribution rule or explain every duplication when several managers share a fund. Manager-level regressions consequently require more than simply treating fund identifiers as people.

## Holdings-based timing and picking

For fund $j$, let $w^j_{i,t}$ be stock $i$'s weight in total fund assets at the beginning of the holding interval, and $w^m_{i,t}$ its share of total market capitalization. Let $\beta_{i,t}$ be estimated by a twelve-month rolling regression of stock excess returns on market excess returns, using months $t-11$ through $t$. The article writes the subsequent realized return as $R_{t+1}$ for the interval from the start of $t$ to the start of $t+1$. A replication must align these labels explicitly to avoid accidentally using a holding-period return in its pre-holding beta estimate.

Equations (1)–(2), main p. 9, define

$
\mathrm{Timing}^j_t=\sum_{i\in H_{j,t}}(w^j_{i,t}-w^m_{i,t})\beta_{i,t}R^m_{t+1},
$

$
\mathrm{Picking}^j_t=\sum_{i\in H_{j,t}}(w^j_{i,t}-w^m_{i,t})\left(R^i_{t+1}-\beta_{i,t}R^m_{t+1}\right).
$

A timing winner has overweight high-beta exposure before a strong market or underweight exposure before a decline. A picking winner overweights subsequently strong stock-specific returns. The return residual is the stock return minus its beta-scaled market component; it is not the residual after subtracting a separately estimated intercept and multiple style factors. The source estimates beta on excess returns but labels returns in these two displayed measures as $R$; it does not resolve every gross/excess convention through executable code. Preserve that distinction when reconciling numerical results.

Both measures are hypothetical monthly returns on beginning-of-period active holdings. They are not CRSP reported fund returns net of expenses or a strategy that executes fund trades at observed prices. Their sum is the active stock return over the stocks included in the summation. The baseline sums over stocks the particular fund holds, not the entire investable market. Therefore the market weights in the sum do not add to one, and Timing is not mechanically cross-sectionally mean zero. The authors report robustness to summing over all stocks held by any sample fund.

That support convention is consequential. With the full universe and zero weights for unheld stocks, the measure includes all underweights; restricting to held stocks removes some of them. A replicator should implement the baseline support first, then the stated robustness, rather than silently normalizing market weights within each fund's holdings.

The definition of skill also differs from conditional public-information alpha. Here using public or private information effectively can count as skill because acquiring and processing either consumes scarce attention. The paper does not subtract all returns available to an investor who can implement every publicly conditioned dynamic benchmark. It therefore should not be read as contradicting a conditional-alpha study that intentionally gives no credit for that activity.

## Business-cycle regressions and inference

The baseline panel regressions separately explain Timing and Picking by a recession indicator and controls. Controls are log fund age in years, log assets in millions, expense ratio, turnover, new-money flow, total front/back load, and holdings-based size, value, and momentum styles. Flow is

$
\mathrm{Flow}^j_t=\frac{\mathrm{TNA}^j_t-\mathrm{TNA}^j_{t-1}(1+R^j_t)}{\mathrm{TNA}^j_{t-1}}.
$

Flow and turnover are winsorized at the 1% level. Controls are demeaned, so the intercept is the expansion value for a fund at average controls and the recession coefficient is the conditional difference. Style measures average stock characteristic ranks with portfolio weights. Size and book-to-market use quintile ranks. The momentum endnote switches between “percentile” and “quintile” language; exact ranking conventions are not fully consistent in the prose and table captions.

Standard errors are clustered in both fund and time dimensions. This is essential because recession is common to all funds in a month. A large fund-month count does not create hundreds of thousands of independent observations on business-cycle variation. Alternative clustering by fund alone, style, or family yields much smaller standard errors; those alternatives do not justify discarding the time-clustered baseline.

Table I reports recession effects of 0.139 percentage points monthly for Timing, standard error 0.068, and -0.146 for Picking, standard error 0.047, with controls. These are 13.9 and -14.6 basis points monthly, approximately +1.67 and -1.75 percentage points annualized by multiplication by twelve. Expansion intercepts are 0.007 and -0.010 percentage points monthly, statistically indistinguishable from zero. Recession timing is positive relative to the expansion baseline, while average picking deteriorates; the result is not that the average fund earns positive net alpha in every state.

Table II replaces the NBER dummy with two continuous measures. Chauvet–Piger's real-time recession probability comes from a dynamic-factor Markov-switching model of payroll employment, industrial production, real personal income excluding transfers, and real manufacturing/trade sales. It enters the regression in percentage units, not fractions: mean 7.52 and standard deviation 17. The timing slope is 0.004 percentage points per probability percentage point, standard error 0.002; picking is -0.002, standard error 0.001. A 50-percentage-point probability increase consequently implies about +20 and -10 basis points monthly using rounded table coefficients; prose uses more precise estimates for approximately -12 basis points picking.

The second measure is minus the Chicago Fed National Activity Index's three-month average. Its timing slope is 0.094, standard error 0.058, and picking slope -0.059, standard error 0.029. At 0.7, rounded coefficients imply about +6.6 and -4.1 basis points monthly. The timing estimate is less precise than rhetoric about uniformly strong significance might suggest. CFNAI is released in the third week of the following month, so calendar alignment and vintage availability must be honored in a live score.

## Who changes tasks, and is it the same manager?

Quantile regressions estimate the cycle effect at the 50th, 75th, and 95th conditional quantiles. Inference uses block bootstrap with 2,000 repetitions to accommodate cross-fund dependence; the source does not fully specify block length, resampling seed, or every implementation detail. Timing recession coefficients are 0.059, 0.114, and 0.251 percentage points monthly, with standard errors 0.023, 0.041, and 0.082. Picking coefficients are -0.084, -0.091, and -0.173, with standard errors 0.021, 0.022, and 0.067. The stronger tail response supports heterogeneous task switching, but quantiles are not fixed groups of managers followed through time.

To test a common group across states, first rank fund-month Picking observations within expansions. For each fund, calculate the fraction of its expansion observations that lie in the top quartile. Define Top as the quarter of funds with the highest such fractions; the text gives 884 funds. This is more specific than simply selecting a top-quartile average return. Membership uses the historical sample and is not a prospective trading signal.

Table IV compares Top to other funds separately by state, controlling for characteristics:

| Measure | Expansion Top difference | Recession Top difference |
|---|---:|---:|
| Timing, percentage points monthly | -0.001 (0.004) | 0.037 (0.013) |
| Picking, percentage points monthly | 0.059 (0.005) | -0.054 (0.017) |

Higher expansion picking is partly built into selection. The new cross-state fact is higher recession timing. Top funds are not uniformly better at each task in every state; their recession picking is worse. The authors discuss negatively correlated decomposition errors as one possible contributor, but that alone cannot explain the cross-state relation using distinct expansion and recession subsamples.

Manager-level regressions give recession Timing +0.156 and Picking -0.192, with standard errors 0.074 and 0.053. With manager fixed effects, estimates remain +0.160 and -0.187. This weakens a simple explanation based only on different people entering the sample in different states. It does not establish a causal effect of an individual cognitive trait, because unobserved time-varying incentives and portfolio opportunities remain.

Table VI uses reported fund returns before expenses, rather than hypothetical holdings returns, to estimate rolling CAPM, three-factor, and four-factor alphas. Top differences are 0.068, 0.040, and 0.058 percentage points monthly, standard errors 0.028, 0.018, and 0.016. Linear annualizations are 81.6, 48.0, and 69.6 basis points. These gross results indicate that weak recession picking does not erase total historical outperformance, but they are not automatically investor net returns.

## What portfolios change, and what alternatives are tested?

Internet Appendix Table IV reports implied cash rising by 3.278 percentage points in recessions, standard error 0.535, from an expansion intercept of 5.252%. Reported cash rises by 0.362, standard error 0.087, from 4.656%. Implied cash is total assets minus measured equity holdings and can include non-equity positions or measurement gaps; it is not a clean observed cash account. The equity-only holdings beta falls by 0.106, standard error 0.027, from 1.111. That equity beta normalizes weights within stocks, separating lower-beta stock choice from increased cash.

The cash-change column needs care. Its recession coefficient is 0.545 and expansion intercept -1.495. The nearby prose calls this a positive recession change of 0.5, but the regression's implied level is approximately -0.950 under the reported specification. Its caption labels the variable percentage change, whereas prose describes percentage-point changes. The robust finding is a higher recession cash-change measure; the exact economic unit and level require resolving the inconsistency.

Industry allocation shifts generally favor defensive exposures, but the appendix is more informative than the narrative alone. Recession changes in active weights are +0.817 points non-durables, +0.541 healthcare, +0.384 wholesale/retail, and +0.741 finance; decreases include -0.493 telecom, -1.565 business equipment/services, and -0.278 manufacturing. Utilities' +0.246 is imprecise. Durables are +0.123, also imprecise, despite prose saying durables decline. Energy's -0.311 is not precisely estimated. These are conditional average weight differences, not a backtested sector-timing strategy with independently estimated execution costs.

Composition checks add fund fixed effects, retaining recession effects around +0.148 Timing and -0.146 Picking. Manager fixed effects similarly preserve the result. The authors also simulate 1,000 stocks and 500 funds with state-varying CAPM parameters and mechanical strategies: random 50/75/100-stock portfolios, or selections from upper/lower halves of alpha, total-return, or beta distributions. These examples fail to reproduce the joint cycle pattern. The PDF does not report all calibration values, draws, or seeds, so this is a limited exclusion of specified mechanical explanations, not a proof against every return-based artifact.

A career-concern herding explanation predicts more similar portfolios in recessions. The paper instead finds a dispersion recession coefficient 0.347, significant at 5%, and a positive recession-by-manager-age interaction of 0.40, standard error 0.08. Dispersion references average-fund weights in that exercise, while other concentration tables reference market weights; those baselines should not be conflated. Evidence against this particular herding channel does not rule out all incentive-based explanations.

Top funds are smaller, younger, and more active: average assets approximately \$621 million versus \$1,019 million, age 10.01 versus 15.20 years, expenses 1.48% versus 1.22%, and annual turnover 130.41% versus 79.89%. Managers' subsequent hedge-fund departure rates are 10.43% versus 6.12%. An MBA difference of 2.60 percentage points has p=0.128 and should not be described as statistically established. These are associations for an ex post selected group, not causal predictors validated on a separate cohort.

## The prospective Skill Index

Equation (7) combines standardized realized measures:

$
\mathrm{SI}^j_{t+1}=p_t\,\widetilde{\mathrm{Timing}}^j_t+(1-p_t)\,\widetilde{\mathrm{Picking}}^j_t,
$

where $p_t\in[0,1]$ is real-time recession probability and each tilde variable has mean zero and unit standard deviation across funds in the month. The index is available only after the returns used to measure the preceding period's Timing and Picking have been realized. Evaluate fund returns over the next interval, not the interval used in score formation. The reported index standard deviation is approximately 0.96; correlated components mean a convex combination of standardized measures need not itself have unit variance.

Main text specifies monthly cross-sectional normalization, but Table IX's caption instead says full-sample normalization. This matters: full-sample scaling can incorporate future distributional information and changes relative weights across states. A replication should report which definition it implements and test both; only causal monthly or expanding historical estimates support a strict real-time interpretation.

The authors state that holdings and real-time recession probabilities are known by score formation. Securities returns may indeed be realized, but report-date holdings can become public later. The article does not supply a filing-date availability experiment. Nor does it give a complete vintage macro archive. Consequently “constructed without future returns” does not, by itself, establish that an outside investor could trade the published portfolio at the claimed monthly formation date. This is a reproducibility qualification, not evidence that the authors deliberately used future returns in the score.

Each month funds are sorted into five SI quintiles and subsequent reported net-of-expense returns are equally weighted. At each horizon, construct a monthly time series and estimate CAPM, Fama–French three-factor, or Carhart four-factor intercepts. Table VIII horizons are individual months after formation, not cumulative returns over those horizons. The source notes this time-series portfolio approach avoids the panel exercise's overlapping rolling-alpha construction. It does not report portfolio-sort standard errors in Table VIII.

## Predictive results, persistence, and limits

The following are reported monthly Q5-minus-Q1 alpha spreads, in percentage points, from Table VIII:

| Months after formation | CAPM | Three-factor | Four-factor |
|---:|---:|---:|---:|
| 1 | 0.519 | 0.293 | 0.257 |
| 3 | 0.541 | 0.288 | 0.252 |
| 6 | 0.526 | 0.294 | 0.248 |
| 9 | 0.566 | 0.293 | 0.255 |
| 12 | 0.172 | 0.064 | 0.051 |

The one-month four-factor spread is about 3.08% annualized linearly; the twelve-month-after-formation spread is about 0.61% annualized. They are not realized cumulative one-year long-short returns. The high quintile's one-month four-factor alpha is 0.113%, while the low quintile's is -0.144%; the average fund is -0.036%. Thus relative selection can matter even when the unconditional average fund does not outperform. Shorting ordinary mutual funds is generally unavailable, so the spread is a diagnostic, not a costless trade prescription.

Panel predictive regressions control for the same characteristics. One-month-ahead SI slopes are 0.202, 0.103, and 0.094 for CAPM, three-factor, and four-factor alpha, with standard errors 0.038, 0.019, and 0.017. One-year-ahead slopes are 0.197, 0.090, and 0.091, standard errors 0.028, 0.023, and 0.013. Multiplying by SI standard deviation 0.96 and twelve gives approximately 2.33%, 1.19%, and 1.08% annualized near-horizon effects. These are regression associations, not forecasts guaranteed for a new fund population.

Endnote 22 defines a monthly alpha outcome as the final realized return minus estimated factor exposures times that month's factors, equivalent to fitted intercept plus residual. The beta estimation window includes the outcome month. The longer-horizon outcome uses future-window estimates. Table IX also labels outcomes cumulative, whereas the footnote gives this final-period residual construction. Those descriptions do not fully agree. The resulting regression is an ex post performance evaluation, not a trading algorithm with future betas known at formation. The portfolio-sort results provide a cleaner separate prospective comparison, subject to score-input availability.

Figure 1 follows initially ranked groups. Individual Timing and Picking spreads dissipate quickly, while the SI spread stays positive through twelve months and is statistically significant for approximately six. Its caption reverses the subtraction direction in one sentence, but the chart title and discussion clearly intend Q5-minus-Q1. Positive through twelve months should not be confused with statistical significance through twelve months.

Appendix alternatives assign timing weight 0.8 in recession and 0.2 otherwise, using either real-time probability above 20% or CFNAI below -0.7. They retain positive predictive slopes; four-factor slopes are 0.083 and 0.078 one month ahead, and 0.098 and 0.097 one year ahead. These reinforce the qualitative state-weighting result without resolving the normalization, holdings-lag, or alpha-outcome ambiguities.

The most defensible takeaway is that a manager's useful task can change with the opportunity set, and an evaluation system should allow for that. The evidence supports a common group with expansion picking and recession timing success, plus relative predictive content in a state-weighted historical score. Exact live replication still needs causal holdings availability, consistent return and beta timing, a specified recession-data vintage, explicit normalization, and a fully defined performance outcome. The source leaves those details partly unresolved; they should remain visible rather than be filled with fabricated implementation choices.
