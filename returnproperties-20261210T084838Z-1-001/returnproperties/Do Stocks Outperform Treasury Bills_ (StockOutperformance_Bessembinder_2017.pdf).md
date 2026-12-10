# Do Stocks Outperform Treasury Bills?

Hendrik Bessembinder, Arizona State University, current draft February 2017, initial draft January 2017. [Source PDF](<../../Finance/StockOutperformance_Bessembinder_2017.pdf>). This forty-page working-paper version studies CRSP common stocks through December 2015. Its estimates should not be replaced with figures from later publication versions or subsequent global-market studies. Page references below use printed pages; PDF pages are one greater after the cover.

## Why this matters

A positive average equity premium does not imply that most individual securities beat a safe asset. In this draft, only 42.1% of common stocks outperform one-month Treasury bills over their observed CRSP lifetimes, while the aggregate stock market substantially outperforms bills. A small right tail of very successful securities reconciles these facts.

The paper quantifies this asymmetry in two different ways. First, it measures dividend-reinvested holding-period returns for individual securities and simulated one-stock strategies. Second, it measures aggregate-investor dollar wealth creation, accounting indirectly for changing invested capital and valuing the opportunity cost at bill rates. The best 983 securities, 3.81% of the sample, account for the entire net wealth creation under the latter measure. That is an ex post accounting concentration, not a portfolio-selection rule that could identify those winners in advance.

The practical relevance is the chance of omitting rare large winners when holding a concentrated portfolio. This is additional to the usual variance-reduction argument for diversification. It does not prove that every concentrated strategy lacks skill, that every stock has negative expected return, or that historical winners should be purchased after they have been identified.

## Universe, dates, and return definitions

The main sample contains 25,782 distinct CRSP PERMNO securities with common-stock share codes 10, 11, or 12, listed on NYSE, Amex, or Nasdaq. Fifty-seven securities whose shares-outstanding data are always zero are excluded. They were listed for one to nineteen months, and thirty-nine had negative mean monthly returns; the author notes their inclusion would strengthen the broad frequency result.

The text repeatedly specifies July 1926–December 2015, matching the stated start of the bill series. Table 1A’s caption instead says September 1926, and several full-sample lifetime entries show 1,073 months, which does not match the inclusive July endpoint count. An exact reproduction should reconcile the original monthly panel and these draft inconsistencies. This note follows the stated main-text period while retaining published observation counts and statistics.

Returns include dividends and CRSP delisting returns. One-month Treasury returns come from Kenneth French’s data. The article does not specify every missing-delisting-return imputation rule, simultaneous ordinary/delisting-return combination, or nontrading-month treatment. These details matter for distressed-stock lifetime returns and must be declared in a reproduction rather than filled with an assumed convention.

For observed stock months $\mathcal T_i$, the holding-period return is

$
H_i=\prod_{t\in\mathcal T_i}(1+r_{it})-1.
$

The matched bill return uses the same months. Lifetime means first appearance or sample start through delisting or sample end; it is an observed listing interval, not necessarily the corporation’s complete economic life. The unit is PERMNO, not a consolidated issuer across all share classes, mergers, and relistings. The old and postbankruptcy GM securities are explicitly distinct.

Annual intervals are calendar years. Decades are nonoverlapping 1926–1935, 1936–1945, and so on. Stocks entering or leaving within an interval contribute partial-interval returns, with benchmarks measured over the same shorter span. Requiring every stock to survive the complete year or decade would bias the sample. Conversely, a “decade return” in the tables need not represent ten full years of holding that security.

The source also computes a sum of monthly simple returns and a geometric monthly return $g_i=(1+H_i)^{1/n_i}-1$. The sum indicates the sign of the arithmetic monthly mean; it is not the investor’s buy-and-hold profit. Returns from dividend reinvestment differ from aggregate investors’ cash-flow experience, which motivates the later wealth-creation measure.

## Descriptive results across horizons

The pooled monthly dataset has 3,524,849 observations. Mean stock return is 1.13% monthly versus 0.38% for bills; median stock return is zero. Monthly stock-return SD is 18.0% and skewness 6.718. Only 48.3% of returns are positive and 47.7% exceed bills. This is a pooled stock-month distribution with each observation equally weighted, not the average month’s value-weighted market distribution.

Weighting success indicators by beginning-of-month market capitalization gives 54.5% positive returns and 53.3% beating bills. Small securities consequently contribute disproportionately to the low equal-observation success rates. Other aggregation conventions differ: the mean of individual stocks’ time-series monthly SDs is 18.79%, with mean skewness 1.026; the time average of monthly cross-sectional SDs is 13.51%, with average skewness 2.495. These are distinct estimands and should not be substituted for one another.

Table 1A’s central holding-period results are:

| Horizon/unit | Observations | Mean HPR | Median HPR | HPR skewness | Positive | Beat matched bills | Beat matched value-weighted market |
|---|---:|---:|---:|---:|---:|---:|---:|
| Stock-month | 3,524,849 | 1.13% | 0.00% | 6.718 | 48.3% | 47.7% | 46.2% |
| Stock-calendar-year interval | 315,880 | 14.72% | 5.08% | 19.922 | 55.5% | 51.4% | 44.3% |
| Stock-decade interval | 54,015 | 118.55% | 14.94% | 14.205 | 55.7% | 49.2% | 37.4% |
| Observed stock lifetime | 25,782 | 16,190.77% | −3.67% | 154.214 | 49.2% | 42.1% | 30.6% |

The lifetime mean is extreme because a few very large returns dominate it. Only 599 stocks, 2.3%, exceed that cross-sectional mean. The highest lifetime return is approximately 202.96 million percent for the security identified as Altria. These are cumulative, differently sized holding intervals, not annualized expected returns.

At the lifetime horizon, 71.3% of stocks have positive sums of monthly returns, compared with only 49.2% positive compounded returns. At the decade horizon the corresponding fractions are 73.2% and 55.7%. This illustrates why a positive average simple monthly return need not imply a profitable realized compounded investment.

Monthly geometric-return distributions are negatively skewed across stocks at the decade and lifetime horizons, with skewness −3.138 and −4.047. That does not contradict strongly right-skewed cumulative wealth: geometric returns normalize duration and apply a nonlinear transformation. It also cautions against using a mean–median comparison as a general theorem about the sign of third-moment skewness.

Figure 1 displays only cumulative returns up to 500%, so the plotted histogram excludes the largest winners. Its annual caption says rounding to 2%, while the prose says 1%; the decade plot uses 5%. Spikes near zero and near complete loss partly reflect rounding and limited liability. The figure is a visualization of the distribution, not an untruncated estimator of its extreme tail.

## Leverage, size, and share-price comparisons

The unlevered-firm exercise uses the annual zero- and almost-zero-leverage classifications supplied by Strebulaev and Yang for 1962–2009. Zero leverage means no short- or long-term debt; almost zero means book leverage below 5%. Since a firm can change leverage later, this comparison is confined to monthly and annual horizons rather than labeling its complete future lifetime unlevered.

Table 1B has 293,295 stock-months and 25,567 stock-year intervals. Unlevered monthly returns have mean 1.94%, median 0.40%, and skewness 4.365. Annual holding returns have mean 27.23%, median 7.83%, and skewness 23.958. Positive skewness therefore persists without substantial measured financial debt. This rejects a simple claim that the entire phenomenon is mechanically an equity-call payoff from corporate leverage; it is not a matched causal experiment isolating leverage from firm characteristics or sample-period differences.

For size comparisons, assign market-capitalization deciles at the end of the month before the return interval, or at first appearance for a new listing. Deciles are reset for monthly, annual, or decade experiments; these are not permanently labeled size groups. Lifetime size results are omitted because listing size poorly represents size over a long changing history.

At the decade horizon, only 43.1% of smallest-decile stocks have positive holding returns and 37.4% beat bills. Largest-decile counterparts are 80.0% and 69.6%. Yet only 44.2% of the largest stocks beat the matched value-weighted market, and 36.9% beat the equal-weighted market. The smallest decile has mean return 141.64% but median −19.05%, with skewness 13.144; the largest has mean 154.78%, median 100.27%, and skewness 3.624.

The share-price sort uses beginning share price rather than market capitalization, despite a copied Table 2B caption saying capitalization. The lowest-price decile beats bills in only 31.5% of months and 29.7% of decade intervals, versus 59.1% and 65.1% for the highest-price decile. Low share price can proxy distress and microstructure features; the source does not establish that nominal price itself causes the performance pattern or specify an investable low-price shorting strategy.

These results are descriptive frequencies and sample moments. The article does not supply standard errors robust to shared market dates and repeated observations of the same stock, a predictive cross-sectional regression, or a held-out classifier identifying future winners. They should not be presented as independent binomial trials.

## Calendar-conditioned one-stock simulations

Most securities do not span the entire sample. Median observed lifetime is 84 months and the 90th percentile 326 months; only thirty-six securities are present throughout. To study a continuously invested one-stock strategy, the author selects one available security at random separately in each month, links those monthly returns, and repeats this procedure 10,000 times.

Calendar time is preserved: a draw for an actual month comes from that month’s cross-section. This is not resampling historical months into arbitrary order. It maintains the realized market environment but redraws security identity every month, thereby discarding an individual stock’s serial path dependence. It is also not buy-and-hold in one stock selected in 1926. No trading costs, taxes, spreads, or capacity limits are deducted despite potentially complete monthly turnover.

The random selection is intended to represent an equally likely security draw rather than capitalization-weighted selection. The source does not provide random seeds, detailed handling of missing or newly listed observations, or complete universe reconciliation to its equal-weight benchmark. Each simulated path is compared with bills and market benchmarks over the same annual, decade, or full-sample interval.

Table 3B reports:

| Horizon | Mean simulated HPR | Median | Skewness | Positive | Beat bills | Beat VW market | Beat EW market |
|---|---:|---:|---:|---:|---:|---:|---:|
| One year | 16.58% | 4.03% | 7.035 | 53.59% | 50.74% | 42.86% | 40.56% |
| Ten years | 265.0% | 30.21% | 41.031 | 56.32% | 48.48% | 29.83% | 24.33% |
| Full sample | 526,325% | 13.11% | 44.328 | 50.86% | 27.58% | 3.75% | 1.23% |

The full-period bill HPR is 1,923%, the value-weighted market HPR 423,351%, and the equal-weighted market HPR 3,313,340%, converting the decimal table entries to percentages. These are total cumulative returns, not annual rates. The extreme simulated mean and very small median illustrate a distribution dominated by rare paths.

There is a useful analytical check on the simulation mean. If security draws are uniform and independent across months and the equal-weight benchmark uses precisely the same available securities, expected terminal gross wealth conditional on the historical panel equals the product of monthly cross-sectional mean gross returns. That is the corresponding frictionless rebalanced equal-weight terminal gross wealth. The reported 10,000-path sample mean is much lower than the equal-weight terminal outcome. With this degree of skewness, finite Monte Carlo means can poorly approximate that expectation; a universe or return-convention mismatch is another issue to check. This note’s identity is an implementation check, not a finding established in the source. It underscores why the reported sample mean must not be confused with a precisely measured theoretical expectation.

## Aggregate-investor dollar wealth creation

A stock’s dividend-reinvested holding return does not measure all dollars earned by its investors collectively. Investors supply capital through issuance, receive distributions and repurchases, and do not collectively reinvest every dividend into the same company. A stock can therefore end badly while having distributed substantial wealth earlier.

Let $I_{t-1}$ be dollars invested in the risky asset at the start of month $t$, $B_{t-1}$ the bill account, $r_t=r_{c,t}+r_{d,t}$ total simple stock return, and $F_t$ new investment after returns, negative for repurchases. Then

$
B_t=B_{t-1}(1+r_{f,t})+I_{t-1}r_{d,t}-F_t,\qquad I_t=I_{t-1}(1+r_{c,t})+F_t.
$

For $W_t=B_t+I_t$, the one-period wealth increment above investing all prior wealth in bills is $I_{t-1}(r_t-r_{f,t})$. Forward compounding each increment at subsequent actual bill rates gives the stock’s terminal-date contribution:

$
WC_{i,T}=\sum_{t\in\mathcal T_i}MV_{i,t-1}(r_{it}-r_{f,t})\prod_{s=t+1}^{T}(1+r_{f,s}).
$

The author substitutes beginning-period market capitalization for invested dollars and values everything at December 2015. The sum is nominal wealth above the bill opportunity cost, not an inflation-adjusted cash flow or a risk-adjusted alpha. Issuance and repurchase cash flows disappear algebraically from the incremental equation but affect future market capitalization. No separate assumption that they do not matter is justified.

The manuscript references an Eq. (3) at implementation and in Table 4, while the core displayed wealth equations are numbered (1) and (2). The generalized actual-rate formula above states the intended calculation explicitly. Dividends and delisting proceeds, capitalization timing, share adjustments, and treatment of the final observed month must be reconciled carefully in code.

Aggregate wealth creation is about \$31.8 trillion. The largest contributions are Exxon Mobil \$939.831 billion; Apple \$677.411 billion; General Electric \$597.545 billion; Microsoft \$567.701 billion; and IBM \$487.384 billion. The top thirty securities account for 31.16% of aggregate wealth creation. These are historical latest-name/PERMNO rankings in this draft, not a current market-capitalization list.

The top eighty-six securities account for 50% of net creation and the top 282 for 75%. The top 983 account for 100%. Another 9,853 have positive contributions, offset in aggregate by 14,946 negative contributors, 58.0% of securities. Thus “the other 96% matched bills” means their positive and negative dollar contributions net to approximately zero; it does not say every one of those securities earned exactly the bill return.

The cumulative contribution curve can exceed 100% before declining to 100% when negative contributors are added. Figure 2B’s caption says it includes 250 securities, but the graph and text extend to the top 1,000. The 983 count comes from the text and full cumulative calculation, not from interpreting the caption literally.

GM’s prebankruptcy PERMNO illustrates the distinction. It has about \$394.132 billion in wealth creation and substantial historical distributions despite its eventual Chapter 11 failure. That is not a claim that an investor buying shortly before bankruptcy did well. Size, longevity, return path, and capital flows all affect dollar contribution. The four-percent concentration statistic combines those effects and should not be interpreted as concentration of pure percentage-return skill.

## Compounding mechanisms and the normal-return experiment

The first analytical illustration assumes $\log(1+R)\sim N(\mu,\sigma^2)$, where $R$ is the source’s illustrative simple excess-return variable. Then

$
\mathbb ER=\exp(\mu+\sigma^2/2)-1,\qquad\operatorname{med}(R)=\exp(\mu)-1.
$

A negative median with positive mean is possible when $\sigma^2>2\log(1+\mathbb ER)$. Here $\sigma$ is log-gross-return volatility. The prose sometimes calls it excess-return variance without preserving that distinction. For a mean 0.8% monthly the threshold is approximately 12.6% log volatility. Comparing it directly to an observed 18% simple-return SD is only an indicative approximation.

Also, the variable $1+(r-r_f)$ is not exactly relative gross wealth $(1+r)/(1+r_f)$. The empirical matched-benchmark comparisons use actual compounded stock and bill returns. The illustrative excess-lognormal calculation should not replace that empirical comparison by multiplying one plus arithmetic excess returns.

Compounding can induce asymmetry even from symmetric one-period simple returns. The source’s equally likely +20%/−20% example produces two-period returns +44% with probability 25%, −4% with probability 50%, and −36% with probability 25%. Mean is zero, median −4%, probability of loss 75%, and skewness approximately 0.412. This example isolates multiplication rather than predicting observed equity returns.

Table 5 extends the demonstration with IID normal monthly simple returns, mean 0.5%, and SDs from zero to 20% in two-percentage-point increments. For each SD it simulates twelve million monthly draws: one million nonoverlapping annual outcomes, 200,000 five-year outcomes, and 100,000 ten-year outcomes. There are no predictive signals, parameter fitting, or transaction costs. The random seed and generator are unspecified.

At zero risk, compounded returns are 6.17%, 34.89%, and 81.94% at one, five, and ten years. With 10% monthly SD, median returns are 0.42%, 0.27%, and 0.14%; with 20% SD, −15.62%, −61.34%, and −85.45%. At 20% SD, skewness rises from 2.333 at one year to 19.465 at five and 41.954 at ten. At 16% monthly SD, the probability of positive return falls from 44.13% at one year to 29.41% at ten.

A literal normal simple-return distribution permits returns below −100%. The article does not state truncation or a limited-liability correction. At the highest volatility this is a small but nonzero probability and cannot be ruled out across twelve million draws. The experiment is a mechanism illustration, not an exact admissible stock-price model in every tail. Similarly, all quoted skewness estimates are finite-simulation moments and can be unstable when extreme outcomes dominate.

## Interpretation, reproducibility, and limits

This draft sometimes describes negative median excess returns as being at odds with CAPM because normality equates mean and median. CAPM does not generally require every individual realized return distribution to be normal; mean–variance preferences can also arise from quadratic utility or restricted portfolio assumptions. A negative realized median does not by itself reject a model about expected mean excess returns. The paper’s more defensible final interpretation is that a positive expected premium and frequent individual underperformance are compatible in a skewed distribution.

A reproduction needs the historical CRSP monthly, delisting, share-code, price, and shares-outstanding data; the exact French bill and market benchmarks; the auxiliary leverage classification; and explicit handling of listing intervals and missing values. Preserve partial intervals, keep PERMNO identity separate from company identity, and use beginning capitalization for wealth contributions. Reconcile the sample-start inconsistency before claiming the same counts. For the simulation, preserve calendar months and specify uniform draws, universe filters, seeds, and the number of paths.

The empirical record is U.S. listed common stocks through 2015, observed ex post. It does not establish universal country or future-period frequencies, identify future winners, quantify the required breadth of a constrained portfolio, or demonstrate that all active managers underperform for the same reason. Fees and transaction costs are omitted from the random strategy, and formal confidence intervals for the concentration estimates are not supplied.

The durable takeaway is distributional: a large average market return can coexist with a low probability that a randomly chosen individual security beats bills, because rare winners dominate cumulative wealth. Diversification reduces the chance of missing that right tail. The paper quantifies that historical risk without providing an ex ante recipe for selecting the exceptional securities.
