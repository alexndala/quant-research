# Long-Term Market Overreaction or Biases in Computed Returns?

Jennifer Conrad and Gautam Kaul, *Journal of Finance* 48(1), March 1993, pp. 39–63. [Source PDF](<../../Finance/Reversal_ConradKaul_1993.pdf>). The local PDF has 26 pages including its copyright page; printed page numbers are used below. The study examines NYSE returns through 1988. Its historical evidence should not be read as a measurement of present-day reversal profitability.

## Why this matters

A reversal backtest can appear to show gradual correction of mispricing when its performance statistic accumulates a small measurement bias every month. The authors connect this problem to a particular economic setting: past losers tend to have low nominal share prices, making a given dollar bid–ask spread large relative to price. Their contribution is to bring the return-measurement mechanism into the long-horizon overreaction debate and test its implications using alternative performance measures, nominal-price controls, and portfolios formed on price alone.

The central result is especially stark outside January. Over three years, the loser-minus-winner arithmetic cumulative abnormal return is 12.2%, whereas the corresponding difference in buy-and-hold returns is −1.7%. This does not mean that every sum of returns is an erroneous statistic. It means that a sum of monthly returns is not the payoff from holding a fixed initial position for three years, and transaction-price noise can affect the two estimands very differently. A researcher must specify the trading strategy and the economic hypothesis before choosing the return aggregation rule.

The paper argues that its remaining January profits are associated with nominal price rather than past performance. Its tests are informative about this sample and portfolio construction, but they do not establish universal market efficiency, identify the cause of January returns, or supply a modern executable strategy after costs.

## Hypothesis, portfolios, and competing return measures

Let $R_{it}$ be a monthly simple return and $R_{Mt}$ the equally weighted NYSE market return. The conventional formation statistic is the sum of market-adjusted returns over the preceding 36 months:

$
CAR_i^{F}=\sum_{t=-35}^{0}(R_{it}-R_{Mt}).
$

At each formation date the 35 lowest-ranked stocks are losers, $L$, and the 35 highest-ranked are winners, $W$. The paper retains these same memberships when changing the subsequent performance measure. Consequently the main comparison does not inadvertently substitute a different signal or a different set of securities.

For evaluation horizon $k$, the conventional statistic averages individual cumulative abnormal returns:

$
ACAR_p(k)=\frac{1}{n_p}\sum_{i\in p}\sum_{t=1}^{k}(R_{it}-R_{Mt}),\qquad p\in\{L,W\}.
$

The difference $DACAR(k)=ACAR_L(k)-ACAR_W(k)$ cancels the common market benchmark. Although the paper sometimes calls this a return on an arbitrage portfolio, it is better interpreted as a long–short profit statistic per unit initial leg exposure. A zero-net-investment position has no ordinary return denominator without a collateral, margin, or capital convention. No such implementation convention is estimated here.

The alternative first compounds each stock's returns and then averages across stocks:

$
HPR_i(k)=\prod_{t=1}^{k}(1+R_{it})-1,\qquad AHPR_p(k)=\frac{1}{n_p}\sum_{i\in p}HPR_i(k).
$

The market holding-period return is constructed in the same fashion: average individual NYSE stocks' holding-period returns. It is **not** the compounded sequence of the monthly equally weighted market index. Those are different objects because monthly equal weighting entails rebalancing whereas an initially equally weighted buy-and-hold portfolio develops drifting weights. Abnormal performance is $AHPAR_p=AHPR_p-AHPR_M$, and $DAHPAR=AHPAR_L-AHPAR_W$ again cancels the market comparator.

These details matter for replication. Compounding an average monthly portfolio return would not reproduce the authors' buy-and-hold measure. Likewise, averaging a set of stock-level compounded returns differs from summing their monthly returns even when every observation is perfectly measured. The paper motivates buy-and-hold as the natural test of a hypothesis about holding past losers and winners through a long correction period. Its evidence should not be translated into a claim that all rebalanced contrarian strategies are fictitious.

## Measurement model and mechanism

Section I introduces a multiplicative error in an observed transaction price:

$
P^o_{it}=(1+U_{it})P_{it}.
$

Here $P$ is the latent true price, $P^o$ the observed price, and $U$ a proportional measurement error with zero mean, independent over time and independent of true prices. Equivalently the additive error is $U_{it}P_{it}$. With dividends suppressed in this theoretical illustration, the observed gross return is

$
1+R^o_{it}=(1+R_{it})\frac{1+U_{it}}{1+U_{i,t-1}}.
$

An error in the denominator has an asymmetric effect. Under the stated independence assumptions, the zero mean of $U$ does not make the expected reciprocal $1/(1+U)$ equal to one. Convexity raises the expected observed return. Positivity of observed prices and existence of the reciprocal expectation are implicit requirements; zero or nearly zero denominators would invalidate an unqualified Taylor approximation.

The paper's equation (7) writes the second-order bias approximately as $\operatorname{Var}(U_{i,t-1})$. More precisely, expanding the preceding gross-return expression while retaining the gross expected true-return multiplier gives an increment approximately $(1+E[R_{it}])\operatorname{Var}(U_{i,t-1})$. The paper's simpler expression neglects the product with expected return. This distinction is a small-return approximation, not a separate empirically estimated correction.

For the bid–ask illustration, trades occur at bid and ask with equal probability and the latent price is their midpoint. Define the proportional spread

$
s_i=\frac{P_{Ai}-P_{Bi}}{(P_{Ai}+P_{Bi})/2}.
$

Then the proportional error is approximately $\pm s_i/2$ and the monthly upward bias is approximately $s_i^2/4$. This is an approximation under a stylized trading model, not a claim that actual closing trades independently choose bid or ask with probability one half. The authors acknowledge that systematic bid/ask endpoint selection can change the first month's bias, and other measurement mechanisms can also matter.

Let $B_p=n_p^{-1}\sum_{i\in p}s_i^2/4$ and define $B_M$ similarly. Under the paper's constant-spread approximation, its equations (9a–c) imply

$
ACAR_p^o(k)\approx ACAR_p(k)+k(B_p-B_M),
$

$
DACAR^o(k)\approx DACAR(k)+k(B_L-B_W).
$

If losers have larger proportional spreads than the market and winners have smaller spreads, loser abnormal returns are biased upward and winner abnormal returns downward. The resulting loser-minus-winner drift grows mechanically with the number of return observations. A longer apparent correction horizon need not indicate a longer behavioral correction process.

Compounding individual stock returns links adjacent noisy prices: intermediate endpoint errors cancel from the product. Only the beginning and ending observed prices remain. The corresponding buy-and-hold bias is therefore approximately a single-period endpoint bias rather than $k$ copies of it; equations (11–12) express this using $B_p-B_M$ and $B_L-B_W$. The same simplifications about true gross-return multipliers apply. The paper's constant-bias language is thus best understood within its approximation, not as an exact general statement for arbitrary price dynamics or time-varying measurement errors.

Figure 1 illustrates the scale with a fixed dollar spread of 25 cents. For a stock priced at one dollar, $36s_i^2/4=56.25\%$, while the single endpoint approximation is 1.5625%. At three dollars the 36-period arithmetic-sum bias is 6.25%. Averaging a one-dollar and five-dollar stock gives a three-dollar average price but a 29.25% average bias. Using the spread at the average price would sharply understate the bias. The relevant operation is to average squared proportional spreads, not square an average spread or infer it from average price.

## Empirical design and reproducibility

The evaluation sample consists of 20 nonoverlapping three-year periods, January 1929–December 1931 through January 1986–December 1988. Each is preceded by a three-year formation period, with the first beginning in January 1926 and the last in January 1983. The same calendar spacing applies to the price-sorted experiment. Horizons of 12, 24, and 36 months are evaluated within each cohort.

The universe is NYSE stocks. The paper discusses CRSP data and uses monthly security returns, transaction prices, share structures and market values. It requires a complete three-year formation-return history rather than the unbroken 85-month history required in the earlier DeBondt–Thaler implementation. Selected losers and winners must have transaction prices and share structures available at the end of formation. A security with a missing return during evaluation is dropped for the remainder of that three-year evaluation interval.

That last rule is material. The article does not provide a modern delisting-return treatment, an explicit cash-reinvestment rule for an exited buy-and-hold constituent, or a complete accounting description of weights after disappearance. An exact implementation must disclose its interpretation rather than silently substitute a contemporary delisting convention. The requirement to observe end-of-formation price and shares also changes eligibility relative to a purely return-based screen.

No risk-factor regression is used to define the principal abnormal returns. The comparator is the equally weighted NYSE market constructed appropriately for each aggregation method. There is no market-capitalization weighting, volatility targeting, sector neutralization, transaction-cost model, stock-borrow charge, margin requirement, or capacity constraint. Tables report gross historical measurements. The authors explicitly set aside a full explanation based on changing risk, so these are not estimated alphas under a fully specified conditional asset-pricing model.

For each cohort, compute each performance statistic, then average the 20 cohort estimates. Tables I, II, V and VI provide standard errors from their distribution. The article does not report a bootstrap procedure or a richer dependence correction for common economic regimes. Nonoverlapping evaluation windows avoid mechanical overlap of the return intervals, but do not guarantee independently distributed cohort outcomes.

The non-January experiment sets January returns to zero for **every stock and the market** before aggregation. It does not remove January observations only from the long or short leg, and it does not subtract an estimated January factor. For buy-and-hold calculations the January gross-return factor becomes one. This is a counterfactual decomposition, not an operational instruction to enter and exit costlessly around each January.

Section II.C estimates separate cross-sectional regressions within the pooled loser and winner observations, relating three-year raw performance to initial log price and log market value. It uses price alone, market value alone, and both together. White heteroskedasticity-consistent standard errors supply the reported $t$ statistics. The specification does not report clustering by stock or cohort; repeated firms and shared cohort shocks are therefore a limitation for inference. The nonlinear motivation is that proportional-spread effects are stronger at low prices; the regression itself uses log price rather than an exactly calibrated inverse-price-squared correction.

## Main performance results

The following are proportions converted to percentage points. Standard errors in parentheses are also percentage points. Tables I–II, printed pp. 50 and 52, are the primary comparison.

| Horizon | Loser-minus-winner cumulative sum, all months | Buy-and-hold difference, all months | Cumulative sum, non-January | Buy-and-hold difference, non-January |
|---|---:|---:|---:|---:|
| 1 year | 6.8 (8.4) | 1.1 (5.3) | 8.7 (4.9) | −6.8 (4.6) |
| 2 years | 25.4 (8.9) | 11.8 (12.9) | 6.2 (11.6) | −5.8 (9.3) |
| 3 years | 37.5 (15.3) | 27.1 (15.7) | 12.2 (10.8) | −1.7 (8.1) |

The three-year all-month cumulative decomposition is loser 26.3% versus winner −11.2%. Under buy-and-hold it is 20.4% versus −6.7%. Outside January the cumulative decomposition is 6.4% versus −5.8%, while the buy-and-hold decomposition is −3.9% versus −2.2%. Thus 10.3 percentage points of the 13.9-point non-January gap between estimators come from losers and 3.6 from winners. This concentration in the low-priced leg is consistent with the proposed measurement mechanism.

There is substantial uncertainty: the 27.1% three-year all-month buy-and-hold difference has a 15.7-point standard error, and −1.7% outside January has an 8.1-point standard error. Failure to find positive non-January performance is not a precise estimate of a negative economic premium. The broad inference is that the striking non-January upward drift in the arithmetic statistic does not survive the buy-and-hold comparison in this design.

Initial prices help explain why monthly measurement biases might matter. Across cohort averages, losers have mean price 11.480 dollars versus winners 38.576 dollars; the lowest cohort-average loser price is 1.623 dollars, versus 9.323 dollars for winners. More than 10% of loser observations have prices below one dollar. The three extreme positive loser cumulative abnormal returns are 175.01%, 154.65%, and 82.70%, associated with cohort-average initial prices of 1.75, 2.49, and 1.82 dollars. This is suggestive joint variation, not a direct observation of each historical transaction spread.

## Price, size, and a competing portfolio experiment

Table III's all-month regression of loser cumulative raw return on log price alone has slope −0.470, $t=-10.628$, and adjusted $R^2=0.252$. With log market value included, log price remains −0.438 ($t=-8.760$), while log market value is −0.033 ($t=-1.138$). For winners, the joint price slope is −0.296 ($t=-5.920$), while market value is 0.015 ($t=0.600$). The apparent size relationship loses marginal explanatory power conditional on price.

Outside January the joint cumulative-return price coefficients remain −0.250 for losers ($t=-5.208$) and −0.234 for winners ($t=-4.333$). With holding-period returns, Table IV's joint non-January slopes shrink to −0.070 ($t=-1.667$) and −0.162 ($t=-2.051$), respectively. The authors describe the price relationship as largely eliminated. The winner coefficient's absolute $t$ slightly above two is a useful qualification to a blanket claim that every non-January coefficient is indistinguishable from zero. Explanatory power is small: the joint adjusted $R^2$ values are 0.002 and 0.012.

The separate price-sort experiment selects the 35 lowest-priced and 35 highest-priced NYSE stocks at the same evaluation dates, without conditioning on prior returns. Mean initial prices are 2.574 and 182.913 dollars. This is an attempt to isolate the nominal-price mechanism: if low price alone produces the relevant patterns, a past-loss signal is not required.

Tables V–VI report three-year price-sort differences of 67.0% under the all-month cumulative measure and 56.6% under buy-and-hold. Outside January these are 19.7% and −4.0%. The 56.6% all-month buy-and-hold difference has a 23.8-point standard error, and the −4.0% non-January difference an 11.8-point standard error. The non-January estimator gap is 23.7 percentage points, with 18.7 attributable to low-priced stocks and 5.0 to high-priced stocks.

The printed discussion on p. 57 compares price-sort cumulative profits with 5.4%, 18.1%, and 24.6%; these are the earlier DeBondt–Thaler comparison row, not this paper's main 6.8%, 25.4%, and 37.5% estimates in Table I. The tables should control any reproduction. The price-sort profits remain larger, but the exact ratios depend on the comparator.

Additional regressions conditioning holding-period returns on price reportedly leave no relationship with past performance, but their detailed estimates are not printed. The paper therefore cannot support an independent reconstruction of those coefficients or their precise uncertainty. Nor does a price control establish whether low nominal prices proxy for taxes, liquidity, risk, investor behavior, or another characteristic.

## Spread calibration and its limits

Section II.C.3 simulates approximate biases using 700 loser observations and 700 low-price observations: 35 stocks times 20 cohorts. Because NYSE historical spreads are unavailable, the authors assign dollar spreads by price category using NASDAQ-NMS spread information from a randomly selected day. For sub-dollar securities the chosen spreads range from 1/32 to 1/8 of a dollar. They divide the assigned spread by each stock's initial price, square the proportional spread, average across the 700 observations, and multiply by $33/4$ for the 33 non-January months.

The resulting approximate biases are 7.7% for losers and 16.8% for the low-price sample, compared with observed arithmetic-versus-buy-and-hold gaps of 10.3% and 18.7% for those legs. This demonstrates that the order of magnitude need not be implausible even when average portfolio prices look innocuous.

It is not a fully reproducible microstructure estimate. The full price-category spread schedule, chosen day's identity, security-level assigned inputs, and historical NYSE spreads are not supplied. The calibration holds proportional spreads fixed over each three-year period and cannot identify how much of the observed estimator difference is specifically bid–ask noise rather than genuine return autocovariances or portfolio-weight differences. The authors call the estimates lower bounds and argue that within-category and time variation in spreads would raise average squared spreads. That argument is plausible under their approximation, but it does not establish an empirically rigorous lower confidence bound for the actual historical bias.

## Interpretation and practical use

A faithful replication should preserve the common formation ranking, construct both return estimands at security level, retain the 20 cohort-level results, and reconcile the table values before extending the analysis. Modern extensions could compare midpoint-based and transaction-price returns, incorporate observed spreads and delistings, and estimate explicit rebalanced portfolio payoffs with costs. Those are proposed extensions, not tests conducted in this article.

The reported findings support a narrower and more useful conclusion than “reversal never works”: nominal-price-related measurement effects can generate a persuasive long-run cumulative-return drift, and the effect can be large in a handful of extremely low-priced observations. January accounts for the residual positive buy-and-hold contrast in these portfolios, but its causal explanation remains open. The article is therefore a warning to identify the payoff, benchmark, calendar decomposition, and observation mechanism before interpreting a smooth event-study curve as evidence of slow correction of mispricing.
