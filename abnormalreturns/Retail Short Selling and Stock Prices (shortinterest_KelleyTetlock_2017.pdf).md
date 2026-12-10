# Retail Short Selling and Stock Prices

Eric K. Kelley and Paul C. Tetlock, *Review of Financial Studies* 30(3), March 2017, pp. 801–834. DOI: 10.1093/rfs/hhw089; advance publication December 24, 2016. [Source PDF](<../../Finance/shortinterest_KelleyTetlock_2017.pdf>). The local published article has 34 pages. The authors' [university-hosted manuscript and Internet Appendix](https://business.columbia.edu/sites/default/files-efs/pubfiles/6123/Kelley_Tetlock_Retail_Short_Selling.pdf) were also inspected; the appendix occupies PDF pages 49–59 of that combined file. Main-paper pointers below use printed pages.

## Why this matters

Treating all individual investors as uninformed obscures a selected group: individuals willing and able to establish short positions. Their information, account permissions, trading costs, and incentives can differ from those of long-only retail customers. The paper asks whether retail short-sale **flow** contains information about future returns beyond public signals, total short positions, and institutional trading.

Its main finding is predictive: heavy retail shorting forecasts lower subsequent risk-adjusted returns. The signal is particularly informative in small stocks and stocks heavily purchased by other retail customers, and it predicts returns around subsequent earnings announcements and analyst news. The evidence suggests complementary information across retail and institutional short sellers rather than a uniformly superior class of investor.

The headline annualized alpha is a hypothetical portfolio result from proprietary order flow, not an estimate of the actual investors' net profits or a publicly available trading rule. The article observes orders but not trader identities, complete portfolios, borrowing costs, or all retail trades. It cannot identify the exact information source or show that a strategy built from a modern public retail-trading proxy reproduces the result.

## Data and eligible universe

Two related over-the-counter market centers supplied orders routed from clients of dozens of retail brokers. Their combined dataset covers an estimated one third of self-directed U.S. retail buying and selling from February 26, 2003 through December 31, 2007. It contains more than 225 million orders and about 2.60 trillion dollars in executed value. One center primarily handles NYSE/AMEX stocks and the other NASDAQ stocks.

Order codes distinguish retail from other orders and short sales from long-position sales. Nearly seven million executed retail short-sale orders represent about 144 billion dollars: 103 billion in marketable orders and 41 billion in nonmarketable limit orders. More than four million additional short-sale orders do not execute. Main tests aggregate executed orders across types. Mean retail short trade size is 20,870 dollars versus 11,566 for all trades in this dataset. That selected population is not representative of every household investor.

Start with common stocks on NYSE, AMEX, or NASDAQ. Exclude stocks whose prior-quarter closing prices fall below one dollar and require nonzero retail shorting during the prior quarter. The latter screen removes stocks that retail customers may be unable to short, but also conditions the study on past activity in this provider's data. The final return sample begins June 4, 2003 and ends December 31, 2007, averaging 3,376 stocks per day. Results therefore do not cover the 2008 crisis or subsequent changes in retail execution and commission structures.

CRSP supplies prices, returns, volume, and shares; COMPUSTAT supplies book equity and earnings dates; I/B/E/S supplies analyst forecasts and announcement dates. Additional sources include Regulation SHO short-sale transactions, Ancerno institutional trades, opportunistic insider sales, Dow Jones/RavenPack news, OptionMetrics, and fails-to-deliver records. Exact order-level replication requires proprietary access subject to the authors' confidentiality restrictions. The paper does not release the raw orders, retail-client identities, or a full data-processing implementation.

## Signals, denominators, and transformations

For a formation date $t$, aggregate activity over the five trading days $[t-4,t]$. The main signal is

$
RtlShort_{it}=\frac{\sum_{s=t-4}^{t}\text{retail shares shorted}_{is}}{\sum_{s=t-4}^{t}\text{CRSP share volume}_{is}}.
$

This is a **flow fraction**, not outstanding short interest. Alternative denominators are shares outstanding, producing $RtlShortShrout$, and retail shares bought plus sold, producing $RtlShortFrac$. Retail net buying, $RtlBuy$, is shares bought minus sales of long positions, scaled by total volume; it excludes short sales. $RtlTrade$ uses retail buys plus sells over total volume. Replication must preserve the provider's order-side classification rather than infer retail shorting from small trade sizes.

Variables with highly skewed distributions are logged. When a variable can be zero, add a date-specific constant equal to the tenth percentile of strictly positive observations before logging. Thus “log retail shorting” means a shifted log, not the logarithm of zero or an arbitrary fixed epsilon. In daily cross-sectional regressions, independent variables are standardized each day, so return coefficients refer to a cross-sectional standard deviation. In size-interaction specifications, shorting variables are standardized within each size quintile each day, as footnote 17 specifies.

Retail shorting is small relative to total exchange volume: the average equal-weight cross-sectional mean is 0.162%, and the median stock has only 0.007%. About half of eligible stocks have zero retail shorting in a typical weekly window. The average cross-sectional correlation between logged retail and institutional shorting is only about 0.12, leaving scope for incremental information. A small signal fraction does not imply a small price effect, but it makes coverage, classification, and denominator errors consequential.

Institutional shorting is proxied using all short-sale transactions reported under Regulation SHO from January 3, 2005 through July 6, 2007. Define $AllShort$ analogously to $RtlShort$ using all shares shorted, then $InstShort=AllShort-RtlShort$. This residual includes retail trades missing from the proprietary sample. It is therefore an imperfect “nonobserved-retail” residual rather than a pure institutional classification. Its mean is around 26% of volume, orders of magnitude above observed retail shorting.

Total outstanding short interest is a separate control, scaled by shares outstanding, using the most recently reported value and its recent log change. It should not be substituted for executed institutional short-sale flow. The latter can be computed comparably to retail flow only during the Regulation SHO subsample.

## Portfolio experiment: formation, weights, and holding horizons

Each day, place all zero-retail-shorting stocks into group one. Divide stocks with positive weekly shorting into four equal-count groups, labeled two through five. Despite “quintile” terminology, the first group contains roughly half the universe and each remaining group roughly one eighth. An ordinary five-way equal-count sort would not reproduce the analysis. Main-paper average group counts are 1,612 in group one and 441 in each positive-shorting group.

Within each formation cohort, stock weights on return day $u$ are proportional to the stock's gross return on day $u-1$. Normalize these lagged gross returns across eligible cohort members. This gross-return-weighting procedure is designed to mitigate bid–ask-bounce bias while retaining an approximately equal-weight economic interpretation. It is not market-cap weighting or a standard buy-and-hold weighting scheme accumulating all returns since formation.

For horizon $[x,y]$, the calendar-time return on date $u$ averages the day-$u$ returns of cohorts formed on dates $u-x$ through $u-y$:

$
r^{[x,y]}_{q,u}=\frac{1}{y-x+1}\sum_{h=x}^{y}r_{q,u}^{\text{cohort formed at }u-h}.
$

The main window $[2,20]$ therefore combines 19 daily cohorts. Replacing the expiring cohort introduces at most one nineteenth of the cohort allocation per day, although within-cohort gross-return weighting is also updated. This is a calendar-time overlapping-cohort strategy, not independent 19-day event returns treated as separate observations.

Define the displayed spread as group five minus group one: long heavily shorted stocks and short zero-shorting stocks. It has negative alpha. The strategy that **mimics short sellers** takes the opposite orientation and therefore has positive reported alpha. The main table and most text use this sign convention consistently, but Figure 1's caption describes the opposite position while labeling it Q5−Q1. The plotted direction and numerical table should govern interpretation.

Daily excess portfolio returns are regressed on Fama–French market, size, and value factors. The intercept is alpha; Newey–West inference uses five lags in the portfolio tables. The main tests skip day one because short-horizon transaction-price effects could contaminate it. Information in days −4 through zero is only known at formation; attractive preformation paths are descriptive and unattainable using that future signal.

The article does not fully specify all data-cleaning decisions, return-history minimums, exact prior-quarter price-screen implementation, tie handling, or terminal missing-return treatment. It also does not estimate execution prices for a follower obtaining the proprietary signal, transaction costs, stock-loan fees, recalls, collateral returns, market impact, or turnover-adjusted capacity.

## Portfolio results and units

Table 3 gives daily three-factor alphas for the five-minus-one spread:

| Postformation horizon | Daily alpha, percent | Reported $t$ statistic |
|---|---:|---:|
| Day 1 | −0.067 | −8.01 |
| Days 2–20 | −0.036 | −4.92 |
| Days 21–40 | −0.031 | −4.04 |
| Days 41–60 | −0.019 | −2.38 |
| Days 61–252 | −0.022 | −3.28 |

The days-2–20 alpha corresponds to about −0.684% across 19 trading days and approximately −9.1% when a daily alpha is multiplied by 252. The mimicking orientation reverses those signs. These are linear annualizations of estimated daily alpha, not compounded realized annual profits or a return on a fully specified margin-capital account.

The corresponding average daily excess-return spread is −0.023%, with $t=-1.78$, less impressive than the risk-adjusted result. Heavily shorted stocks have higher market exposure: beta 1.068 versus 0.794, a difference of 0.274. The spread also has a size-factor loading of 0.335. In this rising-market sample those exposures offset some negative alpha in raw excess returns. Thus the distinction between statistical alpha and actual spread performance is material.

At days 2–20, group-one alpha is +0.011% per day and group-five alpha −0.025%; both contribute, with the heavier contribution from low returns in heavily shorted stocks. Before formation, the high-shorting group has strongly positive abnormal returns, consistent with contrarian short entry. Subsequent underperformance persists rather than reversing within the examined year. That persistence weakens a simple story of temporary pessimistic retail pressure, but absence of reversal within one year does not establish fundamental value or exclude slower price effects.

The main text reports approximately −9.6% annualized spread alpha under equal weighting and −3.0% under value weighting, with the latter statistically insignificant. This is important for economic scope: the evidence is strongest where small firms receive significant portfolio weight. It does not demonstrate a similarly strong scalable signal across the largest stocks.

## Cross-sectional regression design

The main dependent variable is $CAR_{i,t}[2,20]$, a sum of daily three-factor abnormal returns over days $t+2$ through $t+20$. Factor exposures are estimated using daily returns over the prior year. This is a security-level forecast residual based on lagged estimated loadings, distinct from the time-series alpha of a sorted portfolio. Retaining the daily abnormal-return definition matters; a compounded raw excess-return regression is a reported robustness alternative, not the baseline.

Each day estimate a cross-sectional regression of future CAR on standardized logged retail shorting and controls, weighting observations by lagged gross returns. Average the daily coefficients and use Newey–West standard errors with 19 lags to match the overlapping return window. The design is explanatory in-sample prediction; it does not present a rolling training/validation split or a held-out investment test.

Public controls include previous-week returns $[-4,0]$, previous-month returns $[-25,-5]$, earlier-year returns $[-251,-26]$, weekly turnover, and prior-month idiosyncratic volatility from a daily three-factor model. Additional controls include lagged total short interest and its change, retail net buying, and size interactions. Size quintiles use NYSE market-equity breakpoints from the prior June, encoded −2 through +2. A typo in one prose list omits the minus sign on the second category; the table's coding is unambiguous.

Table 4's retail-shorting coefficient is −0.271 percentage points of future CAR per standardized unit in the univariate model ($t=-7.39$). Adding public controls gives −0.234 ($t=-8.90$); adding outstanding short-interest controls gives −0.185 ($t=-7.48$). Controlling for other retail net buying instead gives −0.236, essentially unchanged from the public-control specification. Retail long buying and retail shorting can therefore carry distinct information; they need not be opposites of a single retail-sentiment factor.

With size interaction, the direct retail coefficient is −0.146 and interaction +0.031, implying weaker negative predictability at larger size ranks. The $t$ statistic on the interaction is 1.93, borderline in an ordinary two-sided 5% test. The article sometimes calls this significant at 5%; the reported uncertainty is the more precise description.

## Retail versus institutional information

During the Regulation SHO subsample, Table 5 first estimates retail-only specifications, then adds institutional short flow and its size interaction. Retail's central-size coefficient falls from −0.148 to −0.131, about a 12% reduction. The institutional coefficient is −0.090. Their direct coefficient difference is not statistically significant; the evidence does not support a blanket claim that retail is better informed at every size.

The size interactions differ: +0.050 for retail and −0.041 for institutional flow. The difference has $t=3.34$. At size rank −2, implied coefficients are −0.231 for retail versus −0.008 for institutions; at +2 they are −0.031 versus −0.172. These are conditional standardized-flow sensitivities, not realized profits of individual traders. They suggest that retail's information advantage is concentrated in smaller firms, while institutional information matters more in the large-stock segment in this particular period.

Possible mechanisms include retail customers encountering firm-specific information through work or social networks and institutions facing fixed research costs or agency incentives. The data do not directly observe those channels. The imperfect institutional residual and changing subsample also limit a strict clean comparison of trader types.

## What other investors buy

Table 6 interacts retail and institutional shorting with quintile ranks of net buying by retail customers and Ancerno institutions. Net buying is initially measured during the same five-day formation window; later specifications use the preceding month, days −25 through −5. Buying quintiles are coded −2 through +2. All models retain public controls and size interactions.

In the contemporaneous Regulation SHO model, retail shorting's interaction with retail-buying rank is −0.060 percentage points ($t=-3.93$). Combining it with the direct coefficient gives approximately −0.247 in the top retail-buying quintile and −0.006 in the bottom. Institutional shorting's analogous interaction with retail buying is only −0.012 and insignificant. Thus retail shorting is most informative where other retail investors buy heavily.

Institutional shorting instead has a negative interaction with institutional buying, −0.024 with $t=-1.90$, which is suggestive but not conventionally significant at a two-sided 5% level. Retail shorting's interaction with institutional buying is positive in that specification. Similar retail-buying results using lagged buying reduce reliance on exactly contemporaneous order matching.

These results support the interpretation that each group understands its own community's demand pressures. They do not establish that short sellers directly see other clients' orders, distinguish private fundamental information from anticipated demand shocks perfectly, or prove that all retail buying is uninformed. Indeed, retail net buying's direct effect is often positive in these regressions.

## News-event tests

Section 3.3.2 focuses on abnormal returns over days 2–5 and whether news occurs during those same future days. RavenPack identifies earnings-related stories, including guidance and analyst estimates, and analyst-rating or price-target changes relevant to one or two U.S. stocks. Separate earnings-announcement dates use the earlier COMPUSTAT/I/B/E/S date. This event conditioning is for mechanism diagnosis; future news occurrence is not a tradable input known at formation.

Estimate daily cross-sectional regressions including retail and institutional shorting, news indicators, their interactions, controls, and size interactions. Inference uses Newey–West with four lags. In Table 7 Model 1, the retail direct coefficient is −0.021%, with additional coefficients −0.109% for earnings-related news ($t=-1.82$) and −0.104% for analyst news ($t=-2.17$). In the earnings-announcement specification, the incremental retail coefficient is −0.220% ($t=-2.69$).

When all news terms are included, retail retains interactions of about −0.196% with actual earnings announcements and −0.105% with analyst news, while the separate earnings-story interaction becomes negligible. Institutional shorting strongly predicts returns around analyst news, with an interaction around −0.170%, but its earnings-announcement interaction is imprecisely estimated. Differences between corresponding retail and institutional event coefficients are not statistically significant.

The pattern is consistent with information entering prices around news. It does not prove insider trading, advance knowledge of announcements, or analyst tipping. Analysts could respond to information already circulating, and news types are correlated. The article discusses multiple interpretations explicitly.

## Insider controls, order sizes, and alternative explanations

Table 8 adds an opportunistic insider-sale indicator. The insider coefficient is −0.256% ($t=-2.15$), while retail shorting remains −0.184%, nearly identical to −0.185% without that control. This shows incremental predictive information relative to the observed insider proxy, not independence from every private information network.

Retail short-sale orders are split by each stock's prior-quarter dollar-order-size distribution, using the 25th and 75th percentiles over days −67 through −5. Small, medium, and large components all predict lower returns, with coefficients −0.073%, −0.109%, and −0.094%, respectively, each statistically significant. Mean order sizes are approximately 5,808, 18,851, and 35,697 dollars. The prose prints “large” with the wrong inequality; the intended upper-tail category and its reported sizes make clear that it is above the upper cutoff. Predictability across size categories does not establish information across many distinct individuals because large traders may split orders and identities are unavailable.

The internalization test uses a broker subset representing 39% of observed orders. An internalization ratio compares publicly reported internalized order value with orders routed to these centers; a rank variable is zero for no internalization and one through four for positive-ratio quartiles. Retail predictability remains −0.129% ($t=-2.98$), and its interaction with internalization is +0.004% ($t=0.18$). This weakens the particular selective-routing explanation but cannot prove the provider sample is free of all selection bias. The text reverses the benchmark/internalization column labels in one passage; Table 9 places the benchmark first and the internalization model second.

A liquidity-provision test removes prior-return controls. The retail coefficient remains about −0.146%, suggesting the result is not mainly compensation for trading against predictable short-term reversals. News-event predictability also makes a purely temporary-liquidity explanation incomplete. Other forms of liquidity risk are not fully modeled.

An attention/disagreement explanation predicts stronger effects when shorting is more constrained. Proxies are no traded options in the prior quarter and fails to deliver above 0.1% of shares outstanding on any day in the preceding week. These classify about 48% and 15% of stocks, respectively. Neither retail-short interaction is significant, and direct predictability persists. Proxy noise and the prior-shorting eligibility screen limit any broader conclusion that borrowing constraints never matter.

## Internet Appendix checks

The separate appendix confirms similar five-factor and equal-weight results. Table IA.1 gives a days-2–20 five-factor spread alpha of −0.035% daily ($t=-5.19$). Table IA.3's value-weight equivalent is −0.012% ($t=-0.97$). Size-sorted gross-return-weighted spreads range from −0.043% daily in the smallest quintile to −0.003% in the largest. Robustness tables vary flow denominators, daily versus weekly signals, exchange subsamples, retail-domain interactions, and regression weights. The weekly panel uses Wednesday formation dates and returns on days 2–5 to avoid overlapping observations. With firm and time effects its retail coefficient is −0.065% ($t=-5.85$), clustering by time. These checks support incremental predictability while preserving the small-stock qualification. [Authors' appendix, Tables IA.1–IA.9](https://business.columbia.edu/sites/default/files-efs/pubfiles/6123/Kelley_Tetlock_Retail_Short_Selling.pdf).

## Reproduction limits and practical implications

The core experiment is reconstructible conceptually: identify actual retail shorts, build the five-day flow fraction, preserve the zero group, form daily overlapping cohorts with lagged-gross-return weights, estimate portfolio alphas, and run daily standardized-flow regressions with horizon-matched inference. A literal numerical replication remains blocked without the proprietary order data and complete cleaning conventions. Public short interest or a small-trade proxy is not the same signal.

No out-of-sample model-selection exercise, net implementation analysis, or causal experiment is reported. The finding is strongest in a short historical period and smaller stocks, where borrow and execution costs may matter most. Persistence over the examined year and prediction around news favor an information interpretation, but do not identify whose information it is or why other traders fail to incorporate it faster. The useful takeaway is that retail flow must be disaggregated by activity and constraints: selected retail short sellers can contain information that both aggregate retail buying and institutional shorting miss.
