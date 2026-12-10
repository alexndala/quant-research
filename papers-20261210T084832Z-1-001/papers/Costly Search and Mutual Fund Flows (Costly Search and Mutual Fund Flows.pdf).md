# Costly Search and Mutual Fund Flows

Erik R. Sirri and Peter Tufano, *The Journal of Finance* 53(5), October 1998, pp. 1589–1622. [Source PDF](<../../Finance/Costly Search and Mutual Fund Flows.pdf>). The entire thirty-four-page article, including all seven tables, Figure 1, footnotes, and references, was inspected. Printed pages equal PDF page plus 1588. This paper substantially revises an earlier working paper titled *Buying and Selling Mutual Funds: Flows, Performance, Fees, and Services*.

## Why this matters

Mutual-fund assets depend on both investment performance and how investors discover and evaluate products. Sirri and Tufano show that flows respond very differently to excellent and poor past performance. Top-ranked funds receive large subsequent inflows, whereas the poorest performers do not suffer a comparably steep marginal penalty. Marketing and distribution can change how strongly investors react to good performance.

The innovative empirical contribution is to connect this nonlinear performance–flow relation to proxies for search costs: fund-family size, fees interpreted partly as marketing resources, and media attention. It is not a structural estimation of consumer search, a randomized marketing experiment, or a demonstration that chasing winners improves investor returns. The strongest result is the convex historical association between performance and flows; the various search-cost tests provide different degrees of support for its proposed explanation.

This distinction matters for asset-management economics. A fee stream based on assets can create a convex reward to favorable performance, even without an explicit performance fee. It also matters for empirical replication: aggregate family effects, fee units, piecewise rank variables, survival rules, and media timing substantially affect the specification. The paper offers a useful design that can be reconstructed from a historical fund panel, but does not provide every underlying record or data-cleaning convention.

## Economic hypotheses rather than a fully estimated search model

The paper starts with an investor who can observe and process mutual-fund information at no cost. Given evidence available at the time about persistence of poor performance and expenses, this benchmark motivates sensitivity to poor returns, fees, and risk, and potentially some response to past winners. The authors then argue that real households face many alternatives, incomplete information, limited expertise, and costs of comparing funds.

Marketing can place a fund inside a consumer's consideration set and make selected product attributes salient. Historical returns are especially easy to advertise. A well-marketed winner may therefore attract substantially more attention and money than an equally successful but less visible fund. Larger families may have stronger brands and distribution, and news coverage may make a fund easier to identify.

These mechanisms produce testable interaction hypotheses, but the paper does not estimate a consumer utility function, dollar search cost, optimal stopping rule for information acquisition, or an equilibrium advertising policy. Fees and family size can reflect services and investor composition as well as visibility. The data can test associations consistent with search costs without uniquely identifying search as their cause.

## Data, universe, and historical availability

The primary dataset was purchased from the Investment Company Data Institute. It includes publicly offered open-end US equity funds with objectives of aggressive growth, growth and income, or long-term growth. Specialty sector and international funds are excluded. The underlying records run from December 1971 through December 1990; tables describe annual analyses over 1971–1990. These date descriptions should be reconciled with the actual available lagged observations rather than assuming a complete twenty-year balanced panel.

Monthly records include net asset values and distribution information, while total net assets are observed quarterly. Fund age, objective, distribution method, and family identifiers are available as cross-sectional descriptors as of December 1990. The authors supplement the database with annual expense ratios, front-end loads, and available distribution-fee information from Wiesenberger Investment Reports, Barron's, and Morningstar. Questionable database entries were checked with ICDI and corrected or confirmed.

The total sample comprises 690 funds from 288 fund families: 632 funds still offered at the end of 1990, plus 58 funds that ceased to exist during 1987–1990. The live-fund database originally removed the full histories of dead funds. Consequently, the earlier panel is survivor-biased, although it represents a large portion of sector assets. Over the study period the sample covers about 87% of assets and 71% of funds in the relevant categories, with coverage more complete for large funds and later years.

For 1987–1990 the authors obtain histories of funds that disappear and use this more complete subsample for a survival check. Earlier disappeared funds are not recovered by that procedure. Classification data also come from the terminal snapshot; point-in-time changes in objectives or family ownership are not fully documented. These limitations matter when reproducing the sample or describing the analysis as free of look-ahead selection.

Table I reports 228 sample funds in 1971, 264 in 1980, and 632 in 1990. Total fund assets are respectively approximately \$35.5 billion, \$36.7 billion, and \$171.7 billion. Average annual expense ratios rise from 0.96% to 1.05% to 1.44%, while the proportion charging loads falls from 74% to 53% to 52%. Fees paid at purchase and ongoing expenses therefore need a common convention before comparison.

The source does not publish fund identifiers, a complete merger treatment, a historical objective-change mapping, or an observation-by-observation missing-data rule. It also does not specify every rule for matching family assets outside the three studied equity categories. An exact replication requires those historical records and documented decisions; substituting a modern survivor-free database changes both coverage and identifiers.

## Constructing net flows, performance, fees, and controls

Annual net flow is asset growth after removing the growth due to investment returns:

$
\operatorname{FLOW}_{i,t}
=\frac{\operatorname{TNA}_{i,t}-\operatorname{TNA}_{i,t-1}(1+R_{i,t})}
        {\operatorname{TNA}_{i,t-1}}.
$

It is a fraction of beginning assets, not dollar inflow, the percentage change in total assets without return adjustment, or a pure new-sales measure. It nets purchases and redemptions. The convention assumes flows arrive at period end and distributions are reinvested. Footnote 8 says beginning-, midpoint-, and continuous-flow conventions do not change the reported conclusions, but detailed alternative estimates are not provided.

Some figure and table captions contain a malformed version of the flow formula. Equation (1), on printed page 1594, is the unambiguous specification above. Using the caption's misplaced multiplication would fail to remove reinvested performance correctly. A replication should test its accounting with a zero-flow example: if assets grow only by $R$, the numerator must be zero.

Monthly total returns are calculated from NAVs and distributions, reinvesting distributions at the prevailing NAV on their payment dates. Annual performance is then computed from that monthly history. These returns reflect ongoing expenses in NAV; front-end loads are separately included in the fee variable. The paper does not demonstrate that every advertised return measure incorporated purchase loads.

For each objective category and year, rank funds by prior performance on a fractional scale $r_{i,t-1}\in[0,1]$, from worst to best. Figure 1 groups funds into twenty approximately equal rank bins and plots average next-year flows. The regression uses continuous piecewise rank variables rather than only twenty bin indicators. Exact tie handling and endpoint rank normalization are not specified.

The baseline risk measure is the standard deviation of monthly returns over the preceding twelve months. It is a monthly volatility in decimal-return units, not annual volatility. Total annualized fees are

$
\operatorname{FEE}_{i,t}=\operatorname{ExpenseRatio}_{i,t}
                       +\frac{\operatorname{FrontEndLoad}_{i,t}}7.
$

The seven-year amortization is undiscounted and based on an approximately 14% annual redemption rate implying a seven-year holding period. It is a rough common annualization for a new investor, not a present-value calculation or each investor's observed holding horizon. Different holding periods would change the economic cost of a load.

Fee regressors are expressed in percentage points: an increase from 1% to 2% is one unit. Flow remains a decimal fraction. Thus a coefficient of −0.029 means 2.9 percentage points less annual flow for a one-percentage-point higher fee, not 0.029 basis points and not a 2.9% elasticity. Return ranks, by contrast, use the zero-to-one scale.

The core controls are log lagged fund TNA and contemporaneous net flow to the objective category. Later specifications add log lagged family TNA. Category flow absorbs broad demand for an investment style; because it is contemporaneous, the regression is an explanatory cross section, not an information-set-valid forecast available at the preceding year-end. The paper does not provide all details needed to decide whether a fund's own flow is excluded from the category aggregate.

## Piecewise regression and annual inference

For the parsimonious three-segment specification define

$
L(r)=\min(r,0.2),\qquad
M(r)=\min(\max(r-0.2,0),0.6),\qquad
H(r)=\max(r-0.8,0).
$

These sum to $r$. The coefficient on each is the marginal slope inside its own rank interval. It is not a separate additive intercept for belonging to that interval. A fund at rank 0.9 has $(L,M,H)=(0.2,0.6,0.1)$, so its fitted performance component uses all three coefficients.

The annual cross-sectional regression is of the form

$
\operatorname{FLOW}_{i,t}=c_t+b_{S,t}\log\operatorname{TNA}_{i,t-1}
+b_{C,t}\operatorname{OBJFLOW}_t+b_{V,t}\operatorname{VOL}_{i,t-1}
+b_{F,t}\operatorname{FEE}_{i,t-1}
+b_{L,t}L(r_{i,t-1})+b_{M,t}M(r_{i,t-1})+b_{H,t}H(r_{i,t-1})+u_{i,t}.
$

Initially the authors use five 20%-wide segments; later they combine the middle three. Estimate OLS separately by year, average coefficients across available years, and calculate uncertainty from the time series of annual coefficients in a Fama–MacBeth procedure. The tables report p-values, not standard errors, below coefficients.

This avoids treating every fund-year as an independent pooled observation and accommodates substantial contemporaneous cross-fund dependence through the annual estimates. It does not automatically eliminate serial dependence between annual coefficients. The source does not specify a HAC lag or a serial-correlation adjustment to that time series. There are only about twenty annual cross sections, fewer in some history-intensive specifications, and the paper reports no modern family-clustered or cross-sectional bootstrap comparison.

Sample counts differ by specification because lagged returns, fee changes, media coverage, and five-year histories are not all available for every fund-year. A replication should reproduce each sample rather than compare coefficient changes as if every column used identical observations. No train/test split, held-out predictive evaluation, or regularized selection of controls is reported.

## Core performance–flow result

Table II's five-segment specification uses 4,098 observations and has adjusted $R^2$ of 14.2%. Its lowest-to-highest segment slopes are −0.007, 0.104, 0.283, 0.061, and 1.693. The top coefficient is strongly significant, the bottom is essentially zero with p=0.971, and the middle coefficients are mixed. The third-quintile coefficient is individually significant at p=0.009, so the result should not be summarized as literally no response anywhere below the top quintile.

Moving from the 85th to the 90th percentile increases fitted flow by $1.693\times0.05=0.08465$, or about 8.5 percentage points of starting assets. A five-percentile movement in other segments produces much smaller fitted changes. These are rank movements within an objective category, not a five-percentage-point increase in fund return.

The three-segment column gives slopes −0.035 for the bottom quintile, 0.170 for the middle 60%, and 1.633 for the top quintile. Their p-values are 0.843, below 0.001, and below 0.001. Adjusted $R^2$ is 14.3%. The economically relevant pattern is a steepening at the top, with weak marginal discipline among the poorest performers.

Other baseline coefficients are log size −0.048, category flow 0.965, monthly volatility −1.068, and total fees −0.029. Volatility's p-value is 0.101 and fees' p-value 0.057: neither is strong two-sided 5% evidence in this particular column. A one-percentage-point increase in monthly volatility corresponds to roughly 1.07 percentage points lower flow using the point estimate, but the paper's broader conclusion of weak or mixed risk sensitivity is appropriate.

The convexity has an incentive interpretation when fees depend on assets. Exceptional returns can generate a large increase in fee-paying capital, while disappointing performance produces a flatter marginal outflow response. This resembles an option-like reward and may encourage risk taking. The article references separate tests of managers' risk changes; it does not directly estimate a causal effect of its flow curvature on portfolio variance or prove that every manager optimally increases risk.

## Alternative performance measures and survival checks

Table III repeats the design with three-year and five-year returns, separate ranks for each of the previous three years, market-model excess returns, and Jensen alphas. The top-segment slopes are 0.998 for the three-year-return rank and 1.545 for the five-year-return rank. In the specification including separate annual histories, the top slopes are 1.027 for the most recent year, 0.313 for two years back, and 0.401 for three years back. This supports a large role for recent performance without implying that every older return is irrelevant.

The market-model excess return subtracts $R_f+\widehat\beta_i(R_m-R_f)$ from the fund return, using the CRSP equally weighted market and the 90-day Treasury-bill rate. Footnote 13 describes beta estimation using all available monthly data, whereas some table language refers to past monthly returns. The full-history version is a descriptive ex post adjustment and should not be presented as a real-time signal construction.

The separate Jensen-alpha measure is estimated from a rolling preceding sixty months, requiring at least sixty observations. The five-year alpha-rank top slope is 2.165, with 2,675 observations compared with 4,098 in the base design. The article notes that the history requirement removes about 35% of the sample. Joint specifications retain a relationship between raw return rank and flows even with alpha included, consistent with consumers responding to readily available raw-return information. They do not establish a superior forecasting method for future fund performance.

For the 1987–1990 survival check, assign −100% flow in a fund's death year and re-estimate with both live and disappeared funds. The authors report the same broad high/low asymmetry, without displaying the full regression. This is useful evidence against the simplest explanation that excluding dead funds mechanically creates the entire result. It cannot fully remove survivor selection from the earlier sample, and treating every disappearance as complete outflow is a modeling rule rather than an observed transaction record for each liquidation or merger.

Load and no-load subsamples also show the qualitative asymmetry. Thus differences between brokered and direct investors do not by themselves account for the pattern. Full coefficients for those checks are not reported, limiting independent assessment of their precision and sample sensitivity.

## Fee changes: sign conventions and asymmetric responses

Table IV adds changes in annualized total fees and controls for family size. Increases and decreases are represented as signed components, $\Delta F^+=\max(\Delta F,0)$ and $\Delta F^-=\min(\Delta F,0)$. A negative coefficient on the decrease component therefore implies higher flow when fees fall. Replacing it with a positive absolute decrease without changing the coefficient sign would reverse the interpretation.

The aggregate fee-change coefficient is −0.119, p=0.015. Separating directions gives +0.042 for increases, p=0.529, and −0.213 for decreases, p=0.012. A 20-basis-point reduction is −0.2 percentage points, producing a fitted flow increase of about 4.26 percentage points. This is an association conditional on controls, not a causal price elasticity estimated from random fee changes.

Splitting annual expenses from loads shows expense changes at −0.253, p=0.001, versus load changes at +0.004, p=0.442. With directional terms, expense increases are +0.070, p=0.126, while expense decreases are −0.689, p reported as 0.000. Load increase and decrease coefficients are +0.022 and +0.011, with p=0.614 and 0.106. The asymmetry is principally associated with expense reductions; it is not strong evidence of a response to every load change.

The authors interpret loads partly as selling incentives: raising them may increase price but also encourage distribution, leaving opposing effects. Expense ratios combine management, administration, and some marketing, so they are not clean nonmarketing prices either. Exact timing of every fee-change measurement relative to the annual flow window is less explicit than the base lagged-fee equation. A replication should document that timing rather than assume that all changes were announced and known before the year began.

## Family size and marketing interactions

Table V uses log prior family assets and a LARGE indicator for above-median family size. Family assets have a coefficient of 0.029, p=0.029, in column A. Increasing a family from \$316 million to \$416 million implies $0.029\log(416/316)\approx0.008$, about 0.8 percentage points higher flow. This is a level effect conditional on other variables.

The interactions of LARGE with low, middle, and high performance are statistically weak. The top interaction is only 0.046 with p=0.939 in column A. Larger families grow faster in this design, but do not demonstrably obtain a steeper performance–flow slope. Brand visibility, breadth of services, convenient switching, and distribution can all contribute to the family coefficient; the paper explicitly acknowledges this identification ambiguity.

Marketing intensity is proxied by HIGHFEE, which indicates fees above the category's annual median. This is a proxy because the source cannot comprehensively observe advertising spending, broker schedules, and nonload marketing costs. In column B the top-performance base slope is 1.123 and its HIGHFEE interaction is 1.127, p=0.029, making the combined high-fee slope approximately 2.250. A five-percentile movement within the top segment therefore corresponds to about 5.6 percentage points of flow for the low-fee group and 11.3 for the high-fee group, using the fitted coefficients.

With family-size interactions also included, the top HIGHFEE interaction remains 1.230, p=0.048. The middle interaction is −0.132, p=0.089. The proposed interpretation is selective salience: marketing emphasizes a star performance record while potentially diverting attention from ordinary results to services or other attributes. The data do not observe the actual advertising message, so that mechanism remains an interpretation rather than a measured mediation channel.

Direct tests based on load status do not reproduce the same distinctive top-performance interaction, and the authors report a later-subsample 12b-1 result consistent with the marketing interpretation without displaying full estimates. These qualifications matter: a fee is not a pure advertising treatment, and an insignificant unconditional fee coefficient in an interaction model is not proof that investors ignore price.

## Media construction and endogeneity

The authors search Lexis/Nexis under current and prior fund names and collect more than 33,000 mentions. Nine periodicals are Business Week, Changing Times, Consumer Reports, Financial World, Forbes, Fortune, Money, The Economist, and US News and World Report. Eleven newspapers are Chicago Tribune, Financial Times, Los Angeles Times, Newsday, St. Louis Post-Dispatch, St. Petersburg Times, Boston Globe, New York Times, Washington Post, USA Today, and Wall Street Journal.

Weight each mention by publication circulation and calculate a fund's share of the annual circulation-weighted mentions in its objective category. The annual share controls for increasing overall coverage. The source does not provide the complete query syntax, circulation series, disambiguation decisions, or duplicate-article treatment. Nor does it classify positive versus negative stories; a fund scandal and favorable performance article both count as attention.

Table VI regresses this media share on fund size, fees, volatility, family size, and piecewise performance. Its sample has 3,305 observations and adjusted $R^2$ 4.39%. Low-performance slope is −0.019, p=0.044; top slope +0.028, p reported as 0.000. This U-shape suggests both good and bad extreme performance attract coverage, so unequal attention to winners and losers alone does not explain investors' asymmetric response.

The reported family-size coefficient is −0.001 with p reported as 0.000 conditional on fund size. This conflicts with a concluding prose description that larger families receive more attention. The numerical conditional coefficient should not be silently changed to positive. Fund size itself is positive at 0.003, and fees and volatility have positive but marginal coefficients.

In Table VII, contemporaneous media share has flow coefficient 3.055, p=0.001. Current flows could attract news, so the paper explicitly rejects a causal reading of this coefficient. Lagged media share is 0.997, p=0.262; lagged residual media share, after removing predicted coverage using Table VI controls, is 1.360, p=0.262. Neither is statistically significant. Residualizing coverage does not make it exogenous or create an instrument for media exposure.

Performance-by-media interactions are not consistently significant. The source's definitions are internally inconsistent: the Table VII caption describes top-decile media indicators, while row labels refer to above-median media and sometimes call performance segments quartiles despite the quintile/60% design. The prose says multiple median, quartile, and decile thresholds were examined. The exact threshold behind the displayed estimates cannot be resolved confidently from the PDF alone and should be flagged in replication.

The authors speculate about short-lived attention, noisy sentiment-blind measurement, and changing coverage over time. Some annual 1980s tests are favorable for particular thresholds, but there is no robust overall lagged result. The appropriate conclusion is a strong contemporaneous association and weak evidence for the proposed lagged or interaction channels, not a validated media-driven flow forecasting rule.

## Family spillovers and broader implications

The final exercise identifies a family with another fund in the top 2.5%, 5%, or 10% of its category and adds a star-family indicator to the base flow regression. Some specifications yield coefficients near 0.04, suggesting four percentage points of additional flow, but the effect is not robust to the star threshold. Large families also have more chances to produce a star. The article does not tabulate the full spillover tests and explicitly avoids a definitive conclusion.

The findings support taking distribution, visibility, and organization seriously alongside investment returns. They do not show that marketing raises expected investor welfare, that expensive funds outperform, or that the historical coefficients remain stable in later electronic distribution environments. References to other papers' profitable flow-following strategies are background; this paper does not itself implement a costed portfolio sorted on predicted flows.

A faithful reimplementation needs the historical survivor and dead-fund records, annual TNA and distribution-adjusted returns, objective and family definitions, fee units and lag rules, rank conventions, three-segment construction, and annual rather than pooled regressions. Media tests additionally need the original archive searches and circulation weights. Important robustness extensions include point-in-time classifications, merger-aware flows, separate sales and redemptions, direct marketing expenditures, alternative holding periods for loads, dependence-aware inference, and a genuine causal design for publicity. Those would extend the evidence, not reproduce inputs already supplied in the article.

The durable result is the convex response of net new money to past rank, with a much steeper slope among top performers. Higher-fee funds exhibit especially strong top-end sensitivity, consistent with marketing making success salient. Family-size and media results are informative but do not uniquely establish search costs as the cause. Keeping that evidential hierarchy intact is essential when using the paper to model manager incentives or forecast the asset-management business.
