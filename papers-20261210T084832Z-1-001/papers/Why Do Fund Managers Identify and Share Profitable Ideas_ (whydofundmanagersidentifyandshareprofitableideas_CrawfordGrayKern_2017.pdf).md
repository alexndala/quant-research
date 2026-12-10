# Why Do Fund Managers Identify and Share Profitable Ideas?

Steven S. Crawford, Wesley R. Gray, and Andrew E. Kern, *Journal of Financial and Quantitative Analysis* 52(5), October 2017, pp. 1903–1926, DOI 10.1017/S0022109017000588. Source: [whydofundmanagersidentifyandshareprofitableideas_CrawfordGrayKern_2017.pdf](<../../Finance/whydofundmanagersidentifyandshareprofitableideas_CrawfordGrayKern_2017.pdf>). All 24 pages were inspected, including portfolio, matching, trading-volume, ownership, short-interest, and comment analyses. References below use printed pages and table numbers.

## Why this matters

Sharing an investment thesis can appear inconsistent with possessing profitable private information. This paper studies a setting where sharing may improve the sharer's own outcome: recruit additional arbitrage capital to accelerate convergence, or obtain feedback that improves an incomplete thesis. It uses Value Investors Club recommendations to test observable implications of those motives.

The evidence is heterogeneous. Recommendations predict abnormal returns, particularly among smaller stocks; higher-rated ideas generally perform better. Activity increases near posting dates, and highly rated ideas show some additional institutional or shorting participation. However, average buy recommendations do not produce a significant matched increase in institutional ownership, and actual member trades are unavailable. The appropriate conclusion is evidence consistent with proposed motives, not causal proof that sharing creates the profits.

## Framework and testable predictions

The awareness-sharing hypothesis adapts limits-to-arbitrage reasoning. At the first date an arbitrageur identifies a mispriced asset and takes a position, but position limits, limited assets under management, or holding costs prevent complete correction. A later adverse noise shock creates mark-to-market losses and possible investor withdrawals before terminal convergence. Sharing can attract informed capital and reduce that interim liquidation risk.

This framework predicts limited capital among sharers, position-building before disclosure, and trading by recipients afterward. Better ideas should induce stronger recipient activity. The paper supplies an economic narrative, not a newly estimated structural equilibrium with parameters for noise risk, disclosure costs, or optimal sharing intensity. Its empirical tests address implications of the narrative rather than recover those primitives.

The collaboration-sharing hypothesis draws on Stein's model of conversations among competitors. Feedback can make a promising but incomplete idea more valuable. Sharing should therefore elicit substantive exchange, and especially valuable information should remain within a limited audience. The authors proxy idea quality by community ratings and restricted dissemination by private comments. The two motives can coexist and are not separately identified as mutually exclusive causes.

## Setting, sample, and selection

VIC historically restricts membership to 250 vetted professional investors. Members submit ideas, rate others' submissions, and discuss them. Management reports that most members manage funds with roughly USD 50–250 million in assets; identities and individual account data are confidential. Membership maintenance itself requires participation. Twice-monthly awards of USD 5,000 provide another possible incentive, which the authors judge small relative to professional trading opportunities. Anonymity limits public reputation signaling, but neither motive is experimentally eliminated.

The initial dataset contains 4,911 submissions from January 1, 2000 through December 31, 2011. Poor recommendations are retained on the site, reducing ex post deletion bias. There are 4,155 U.S. submissions, but the return analysis uses only U.S. exchange-traded common-stock buy and sell recommendations. Merger arbitrage, stub arbitrage, liquidation, pair trades, options, preferred shares, and other nonlinear strategies are excluded to avoid applying linear factor models to unsuitable payoffs.

These restrictions leave 3,220 reports; requiring at least one subsequent monthly return and market capitalization in the preceding month leaves 3,175: 2,761 buys and 414 sells. This is a selected community and a selected subset of its ideas. Retention of losing reports does not remove selection into membership, selection into sharing, or the exclusion of unshared investment opportunities.

CRSP supplies stock returns and market values; Compustat supplies accounting data, with recommendations at least 90 days after fiscal year-end. Buy recommendations have median market value about USD 385 million and median book-to-market 0.626; sell recommendations have medians about USD 855 million and 0.325. Median prior-month returns are −1.1% for buys and +1.7% for sells; prior-year returns excluding the most recent month are 0.0% and 14.3%. Thus the groups differ markedly before disclosure.

## Portfolio performance design

The main performance estimator is a calendar-time portfolio regression. For each holding horizon of one, two, or three years, form monthly portfolios of active recommendations and rebalance monthly, using both equal and market-value weights. When an idea arrives during a month, its initial stub return begins on the day after posting and compounds to month-end. Incorporate CRSP delisting returns using the cited Beaver–McNichols–Price procedure.

For each portfolio estimate

$
R_{p,t}-R_{f,t}=\alpha_p+\beta_M MKT_t+\beta_S SMB_t+\beta_H HML_t+\beta_U MOM_t+\epsilon_{p,t}.
$

The reported intercept is a monthly percentage return. Overlapping holding periods are handled through calendar-time portfolios rather than treating individual long-horizon buy-and-hold outcomes as independent. Size tests reassign firms monthly using NYSE quintile breakpoints. Robustness exercises cap individual weights at 25% and use WLS weighting by portfolio capitalization; the authors report similar inferences without a full alternate table.

The PDF does not fully specify treatment of repeated recommendations for the same security, exact maximum portfolio life near the sample endpoint, all missing-return rules, or standard-error implementation for every portfolio regression. It supplies no brokerage costs, bid–ask spreads, borrow fees, short availability, or capacity model. Negative returns on sell-recommended stocks are returns to the underlying stocks, not already net realized profits of an executable short portfolio.

## Returns and the rating signal

Table 3 shows equal-weighted buy alpha of 0.78%, 0.62%, and 0.54% per month for one-, two-, and three-year horizons; corresponding value-weighted alphas are 0.61%, 0.49%, and 0.40%. Each is significant at 5%. Buy alphas are significant in the first four NYSE size quintiles, but the smallest-versus-largest alpha difference is not significant. Absence of significance for the largest firms alone does not establish a significant size interaction.

Equal-weighted sell-stock alphas are −1.44%, −1.07%, and −0.92% per month. Value-weighted values are −0.03%, +0.02%, and −0.13%, all insignificant. The sell effect is concentrated among smaller stocks. The smallest-quintile one-year sell alpha is −3.29% equal weighted versus +0.56% for the largest quintile. Table 3's sell spread row is oriented to profit from small-stock underperformance, unlike a naive subtraction of the underlying stock alphas.

Ratings run from one to ten. A rating is recorded only after at least five members participate, and the window closes two weeks after posting. From 2007 onward, when timing information is available, 60% arrive within 72 hours. To avoid allowing early returns to determine a supposedly prior quality signal, rating-based performance excludes the first two weeks. The ratings are therefore not available at the original posting time, and the rating strategies must respect that delay.

Table 4's one-year equal-weighted buy alpha is −0.22% in the lowest rating quintile and 1.23% in the highest, a significant 1.45-percentage-point monthly difference. Highest-quintile value-weighted alpha is 0.69%, with $p=0.054$, whereas the fourth quintile's 0.94% is significant. On sells, underlying-stock alpha changes from +0.27% in the lowest rating quintile to −2.09% in the highest. The table's positive 2.36% spread is the short-profit orientation. Ratings do not produce a perfectly monotonic, equally strong result under every weighting scheme.

## Trading-volume event study

Daily volume is log turnover, $v_{it}=\log(\text{shares traded}/\text{shares outstanding})$. Abnormal volume subtracts a prerecommendation average:

$
AV_{i,\tau}=v_{i,\tau}-\frac{1}{|\mathcal B|}\sum_{s\in\mathcal B}v_{i,s}.
$

The text defines the baseline as trading days −80 through −21, while the figure/table captions say −80 through −20. This one-day inconsistency should be resolved from author code or evaluated as a sensitivity check. The PDF does not specify treatment of zero turnover before taking logs. The event plots include 95% intervals and display activity through day +60; Table 5 emphasizes −5 through +5.

For all buys, abnormal log volume rises from 0.149 on day −1 to 0.314 on posting day and 0.325 on day +1. For sells the corresponding values are 0.186, 0.271, and 0.351. These are log-turnover differences, not percentage points of shares outstanding. Exponentiating a representative log difference gives a turnover ratio, but exponentiating the average is not the arithmetic mean percentage increase.

Highly rated buy ideas have day-one abnormal volume 0.586 versus 0.188 for low-rated ideas; the table's high-minus-low difference is 0.399 after rounding. The sell high-minus-low difference on that day is not statistically significant. Prerecommendation increases are consistent with position-building, but cannot identify member trades or rule out other news and correlated research. The authors explicitly acknowledge that limitation.

## Matching, institutional ownership, and short interest

For buy recommendations, a probit propensity model predicts a VIC event using prior three-month return, log size, log(1+Amihud illiquidity), prior-year daily return volatility, book-to-market, log analyst count, prior institutional ownership, two-digit SIC industry effects, and month effects. Controls are selected without replacement with a caliper of 0.0001. This initially matches 2,549 VIC observations; requiring surrounding-quarter data reduces and can unbalance the final samples.

Using Thomson Reuters 13F holdings, compare institution counts and percentage shares held from quarter −1 to +1 and −2 to +2. The difference-in-differences is

$
\widehat\Delta=(\overline Y_{VIC,post}-\overline Y_{VIC,pre})-(\overline Y_{match,post}-\overline Y_{match,pre}).
$

For all buys, institutional ownership rises 0.92 percentage points over the shorter window versus 1.17 for matches: difference −0.25 points, $p=0.49$. The longer-window difference is +0.12 points, $p=0.80$. Institution counts increase less for VIC firms than matches. Thus the full buy sample provides little evidence of incremental institutional entry caused by sharing.

The strongest result is for highly rated buys over the longer window: ownership rises from 54.11% to 58.12%, +4.01 points, versus +0.77 for matches. The reported difference is +3.25 points, $p=0.01$. Institution-count differences remain insignificant, suggesting larger holdings by existing institutions rather than clearly more new institutions. Prior ownership levels are not fully balanced; an additional outcome regression controlling matching covariates is reported as preserving this result.

For sells, replace institutional ownership in the propensity model with prior short interest. There are initially 353 matched VIC sell observations; final counts depend on surrounding data. Short interest is shares sold short divided by shares outstanding. Windows are months −1 to +1 and −2 to +2, despite a table-caption reference to quarters.

All sell recommendations show short interest increasing 1.24 points versus −0.28 for matches in the short window, a significant +1.52-point difference. The longer-window difference is +2.35 points. Highly rated sells show differences of +2.60 and +4.01 points; low-rated differences are insignificant. These are changes in outstanding short positions, not direct observations of disclosure recipients or a measure of short-sale flow.

Matching addresses observed differences, not unobserved common information or parallel-trend violations. Reports can be posted because other informed investors are independently discovering the same mispricing. Broad before/after windows strengthen this concern. The findings are associations consistent with the awareness mechanism, not randomized treatment effects.

## Collaboration evidence

Comment data cover January 2004 to approximately November 20–21, 2009; the text and table differ by a day. Earlier use of private comments was much lower, and later comments were inaccessible. The sample requires at least one comment and prior market value: 1,271 buy ideas and 228 sells.

Buys average 11.35 comments from 4.77 distinct members; sells average 13.13 from 5.20. Authors supply 38.06% and 34.07% of comments, supporting a conversational exchange. About 29.69% of buy comments and 31.32% of sell comments are private. Around 65.51% and 63.95%, respectively, arrive within 45 days, while ordinary guest access is delayed 45 days and private comments never become guest-visible.

For buys, low-rated ideas average 2.41 private comments and 26.48% private content, versus 6.23 and 32.38% for high-rated ideas. Poisson count regressions and fractional-logit share regressions report positive rating associations; OLS and negative-binomial variants give similar qualitative conclusions. The full coefficient tables and complete control specification are not provided, limiting exact reproduction.

Private-comment status distinguishes the member community from later public readers; it does not directly measure a smaller subgroup among members. More comments also do not establish that feedback improved an idea's quality or returns. The authors explicitly characterize this evidence as descriptive and cannot directly test whether managers submitted ideas because they expected valuable feedback.

## Research takeaway and unresolved inputs

Replication requires the historical recommendation archive with timestamps, rating-window closure data, private-comment flags, security identifiers, CRSP/Compustat links, 13F snapshots, and short-interest snapshots. Preserve posting-to-trading lags, the two-week ratings delay, delisting outcomes, monthly portfolio overlap, and the exact matching covariates. Resolve baseline-window discrepancies and disclose how repeated ideas, missing values, event clustering, and propensity-score ties are handled. Proprietary access and omitted implementation details prevent exact reconstruction from the PDF alone.

The paper's strongest contribution is to connect profitable shared ideas to plausible incentives for disclosure and observable recipient behavior. Its return evidence is stronger than its causal identification of motives. For an allocator or researcher, the distinction is essential: a selective community can identify useful ideas while average sharing effects remain weak, ratings are delayed and endogenous, and realized short profits depend on costs and access that the published abnormal returns do not include.
