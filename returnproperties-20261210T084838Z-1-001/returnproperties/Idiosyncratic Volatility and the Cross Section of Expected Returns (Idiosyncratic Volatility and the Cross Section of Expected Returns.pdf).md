# Idiosyncratic Volatility and the Cross Section of Expected Returns

Turan G. Bali and Nusret Cakici, *Journal of Financial and Quantitative Analysis* 43(1), March 2008, pp. 29–58. This note uses printed page numbers throughout. [Local article](../../Finance/Idiosyncratic%20Volatility%20and%20the%20Cross%20Section%20of%20Expected%20Returns.pdf) · [Publisher record](https://doi.org/10.1017/S002210900000274X)

## Why this matters

An equity characteristic strategy involves a return forecast, a universe, and a weighting rule. Bali and Cakici demonstrate how much the other two choices can change the apparent forecasting result while the inputs to the volatility rank stay fixed. Their extension of Ang, Hodrick, Xing and Zhang (AHXZ, 2006) produces a high-minus-low spread of −0.93% per month with count-based sorting and cap weighting. For the very same memberships, equal weighting changes the spread to +0.02%. Moving the cutoffs to equal total capitalization across quintiles leaves a cap-weighted spread of −0.04%. The two changes address distinct sources of portfolio dependence. The former changes the relative influence of names within a portfolio. The latter moves the boundaries of the portfolio itself.

The appendix identifies where the headline result comes from. The highest-volatility quintile represents 1.92% of broad-universe capitalization yet contains 20% of the eligible names. Within that quintile, its largest tenth contains 59.32% of its capitalization and returns −0.22% per month on an equal-weighted basis. Its smallest tenth contains 0.55% of its capitalization and returns +6.41% on the same basis. The trial is valuable even for an investor who considers neither configuration implementable. A general statement about the cross section can instead describe a narrow combination of breakpoint construction, a small-cap opportunity set, and an implicit weighting of the names within it.

The empirical result is conditional on a particular risk measure. The signal is historical residual dispersion around a factor model. A rolling estimate of risk from the previous month and one from the previous five years can capture different aspects of the stock process. The study compares both and then asks which resembles two models of conditional risk. The dependence on this choice gives a practical test for any prospective use of realized idiosyncratic risk as an expected-return characteristic.

## Sample and measurement

The stock-return universe comprises CRSP NYSE, AMEX, and NASDAQ financial and nonfinancial firms. The data start in July 1958 and end in December 2004. The one-month portfolio return series spans July 1963 to December 2004, giving a calendar maximum of 498 months and allowing five years of preformation information. The NYSE-only experiments both estimate the cutoffs and form the holdings from NYSE securities. In the broader-universe experiments, NYSE breakpoints modify only which stocks determine the cutoffs. Eligible AMEX and NASDAQ stocks still enter the portfolios. See Sections II and III, pp. 34–41.

For a stock $i$, formation month $t$, and observation $\tau$ inside the measurement window, fit the regression

$
R_{i,\tau}-r_{f,\tau}
=\alpha_{i,t}+\beta_{i,t}(R_{m,\tau}-r_{f,\tau})
+s_{i,t}SMB_\tau+h_{i,t}HML_\tau+\varepsilon_{i,\tau}.
$

Here $R_m-r_f$ is the market excess return and $SMB$ and $HML$ are the size and value factor returns. The stock-specific intercept and exposures are reestimated over each measurement window. The characteristic $x_{i,t}$ is the standard deviation of the fitted residuals. The paper also describes the analogous market-only regression on raw returns (equation 2) and reports qualitatively similar findings for that definition. The published portfolio exhibits use equation 3, the Fama–French three-factor (FF-3) model.

The daily specification fits the model with the returns within the immediately preceding month and derives one characteristic per stock from that month. The monthly specification uses the previous 24 to 60 monthly returns as available. In implementation notation, a portfolio formed after the close of month $t$ uses daily observations during $t$ or monthly observations through $t$ and holds the stocks in $t+1$. This convention expresses the lag in the portfolio tables and prevents using returns from the holding month in the score. The monthly signal requires two years of monthly returns and can use up to five. For the daily variant, the article describes the frequency and calendar window. The precise day-count convention used to scale the residual standard deviation to monthly units and the minimum number of feasible daily observations are unspecified in the local article. A constant common multiplier per formation month leaves the ranks and within-quintile normalized inverse-volatility weights unchanged. A stock-specific scaling choice for incomplete months can affect both.

A least-squares estimate of residual dispersion may use a residual degrees-of-freedom correction. The paper gives a standard deviation definition without specifying how it estimates the divisor in short windows. For a like-for-like replication, keep the divisor consistent across stocks, document the convention, and inspect its effect when the number of paired observations varies. For the lagged price screens and cap weights, a replicator needs end-of-formation-month capitalization and absolute quoted price as separate inputs. The price choice prevents interpreting a conventionally signed CRSP quote field as a negative economic price. Screen inputs and universes should remain explicit, because reinstating a stock for breakpoint estimation and excluding it at return realization can change the rank and realized weights in different ways.

## Portfolio formation and estimands

Let $\mathcal U_t$ be the eligible holding universe and $M_{i,t}$ the formation-date market capitalization. Rank by $x_{i,t}$ in increasing order. The three cutoff rules are:

1. **CRSP counts.** Take the 20th, 40th, 60th and 80th percentiles of the score over the full eligible NYSE, AMEX, and NASDAQ universe. The intent is equal numbers of stocks in the quintiles. Large and small stocks receive the same influence on a cutoff.
2. **NYSE counts.** Take the corresponding unweighted percentiles of the score among eligible NYSE stocks. Apply the resulting four volatility cutoffs to the designated holding universe. Switching the cutoff sample and switching the holding universe are two independent operations in the paper.
3. **Equal market share.** Sort all stocks in the designated universe by volatility and calculate the cumulative share of market capitalization. Take score cutoffs at cumulative shares of 20%, 40%, 60%, and 80%. A stock is indivisible in a standard membership assignment, so a replicator should record how a boundary-crossing security is assigned and how close each resulting group comes to 20%. The published tables report 20% for every group. Equal total capitalization does not impose equal average company size or equal numbers of holdings.

Set the highest volatility quintile to 5 and the lowest to 1. Compute next-month portfolio returns from the formation-date memberships and normalized weights. For quintile $\mathcal Q_{q,t}$, write

$
R_{q,t+1}=\sum_{i\in\mathcal Q_{q,t}}w_{i,q,t}R_{i,t+1},
\qquad
w_{i,q,t}=\frac{a_{i,t}}{\sum_{j\in\mathcal Q_{q,t}}a_{j,t}} .
$

Use $a_{i,t}=M_{i,t}$ for cap weighting, $a_{i,t}=1$ for equal weighting, or $a_{i,t}=1/x_{i,t}$ for inverse risk weighting as tested in Section V. Inverse volatility here means inverse standard deviation. It is a way to downweight large residual-volatility scores within the quintile. It does not mechanically neutralize market beta, size exposure, or trading capacity. Document how a zero or missing residual standard deviation is treated before normalizing weights.

For each formation variant, keep both the high-minus-low raw mean and the high-minus-low factor-adjusted intercept. The second comes from the time-series model

$
R_{5,t+1}-R_{1,t+1}
=\alpha+\beta(R_{m,t+1}-r_{f,t+1})
+s\,SMB_{t+1}+h\,HML_{t+1}+u_{t+1}.
$

The long and short risk-free legs cancel in the spread. With the same months and regressors for each separate quintile, the intercept of the spread regression equals the difference of quintile intercepts. For inference, work with the spread series itself to retain sampling covariation between the portfolios. The paper reports Newey–West $t$ statistics for means and alphas. The choice of HAC bandwidth is not stated. For each variant store both the mean and alpha in percentage points per month, their test statistics, and the pre-return capital share of each group. The paper uses the raw expected-return relation and the unexplained spread under FF-3 as separate empirical objects. If the long and short factor exposures differ, a near-zero average return can coexist with a substantial alpha.

## Return evidence

Reported monthly percentages and Newey–West statistics from Tables 1–4 and 8, pp. 35–48, are shown below. A sign refers to high minus low.

| Score window and eligible stocks | Cutoffs and weights | Raw spread (%) | FF-3 alpha (%) |
| --- | --- | ---: | ---: |
| Daily, broad | CRSP, cap | −0.93 (−2.68) | −1.27 (−6.33) |
| Daily, broad | CRSP, equal | +0.02 (+0.06) | −0.34 (−1.53) |
| Daily, broad | CRSP, inverse volatility | +0.08 (+0.23) | −0.34 (−1.26) |
| Daily, broad | NYSE, cap | −0.37 (−1.37) | −0.68 (−4.67) |
| Daily, broad | Equal cap shares, cap | −0.04 (−0.15) | −0.22 (−1.70) |
| Daily, NYSE only | NYSE, cap | −0.23 (−1.02) | −0.64 (−4.40) |
| Daily, NYSE only | Equal cap shares, equal | +0.41 (+2.16) | −0.01 (−0.07) |
| Monthly, broad | CRSP, cap | −0.39 (−1.08) | −0.64 (−3.26) |
| Monthly, broad | CRSP, equal | +0.33 (+0.85) | +0.01 (+0.06) |
| Monthly, broad | Equal cap shares, inverse volatility | +0.44 (+1.71) | +0.06 (+0.41) |
| Monthly, NYSE only | NYSE, equal | +0.52 (+1.94) | +0.01 (+0.10) |
| Monthly, NYSE only | Equal cap shares, equal | +0.48 (+2.00) | +0.04 (+0.26) |

The baseline daily cap-weighted means across all five CRSP groups are 0.96%, 1.06%, 1.09%, 0.73%, and 0.03%. The spread is an endpoint comparison, and the five returns do not form a monotone sequence. With the same memberships, equal-weighted means are 1.20%, 1.45%, 1.48%, 1.33%, and 1.22%. Most of the change comes from the high-volatility endpoint. The cap-share imbalance persists under NYSE breakpoints applied to the broad universe, with 41.05% in quintile 1 and 7.18% in quintile 5. With a monthly score and CRSP breakpoints the imbalance becomes larger, 64.79% versus 1.71%, yet the estimated raw premium is smaller in magnitude. Large differences in size composition are one diagnostic. Signal persistence and which securities populate the ends of the distribution also matter.

A few entries are important for a fair reading of the conclusion. Several daily score variants preserve substantially negative FF-3 alphas even though mean spreads become imprecise. The daily NYSE-only equal-weighted spread with NYSE breakpoints is +0.24% with $t=1.03$, while its FF-3 alpha is −0.31% with $t=-2.56$ (Table 2). The monthly NYSE-only equal-weighted spreads are positive with $t$ statistics near two, but the alphas are near zero (Table 4). These table results qualify the paper's broad language about weak returns for NYSE stocks. At the individual portfolio level, the relation is design-sensitive. Across designs, the evidence for a negative *raw* premium is concentrated, and changes in benchmark exposure can remain important after that raw premium weakens.

## Concentration, liquidity, and size screens

Table 5 compares the stocks assigned to the two extreme daily CRSP groups. The mean capitalizations are \$614 million and \$30.57 million. Median prices are \$51.86 and \$9.12. Average market betas are 0.60 and 1.14. Median book-to-market is 0.66 in both groups. On the table's scaling, average illiquidity rises from 0.21 to 10.04. Table 5 shows a high-group monthly IVOL of 27.62%, consistent with the annualized percentage given in the surrounding paragraph. The paragraph prints 21.62% for the same monthly statistic. Use the table for calibration and retain the discrepancy in a replication log. See p. 42.

The monthly liquidity measure divides the absolute monthly return by monthly dollar volume,

$
ILLIQ_{i,t}=\frac{|R_{i,t}|}{VOLD_{i,t}}.
$

This monthly construction follows the intuition of Amihud's price-change-per-dollar proxy. A daily average of ratios generally yields a different stock ranking. The authors screen by removing stocks priced below \$10, stocks below the NYSE first size decile, and stocks above the NYSE ninth illiquidity decile. Use the NYSE median market capitalization to split the remaining three-exchange universe into small and large groups, then form the daily IVOL quintiles and repeat the three breakpoint rules within the size-conditioned exercises. The \$10 rule is a nominal price cutoff. Holding its purchasing power fixed would constitute a new experiment.

Table 6 reports that the triple screen leaves a meaningful negative raw spread among the remaining smaller names. The cap-weighted CRSP-breakpoint spread is −0.84% with $t=-2.76$, and the corresponding FF-3 alpha is −0.84% with $t=-4.30$. The equal-cap-share spreads for screened small stocks are −0.81% under both cap weighting and equal weighting. Among the large names under the CRSP cutoff, the raw spread is −0.23% with $t=-0.93$, and under the equal-cap-share cutoff it is +0.01% with $t=0.04$. A distinction between passing microstructure filters and belonging to an above-median size universe matters for interpreting the paper. Small-stock concentration extends beyond the excluded tail in this sample.

Table 7 changes the screens to intersections of pairs of restrictions. For “large and liquid,” take the NYSE median cutoff for size and the NYSE median cutoff for illiquidity. For “large and high price,” apply the median size and \$10 price thresholds. For “liquid and high price,” use the median illiquidity and price thresholds. The three cap-weighted mean spreads are −0.22%, −0.22%, and −0.26%, each with $|t|<1$. The liquid/high-price FF-3 alpha is −0.36% with $t=-2.02$, an exception to the general weakening of benchmark-adjusted spreads. Size, liquidity and price are correlated here, and changing their joint distribution does not identify any one of them as a causal mechanism. See Sections IV and V and appendix, pp. 41–48, 54–56.

## What the appendix contributes

To reproduce Table A2, freeze the highest-volatile portfolio from the all-exchange daily count sort, then rerank its constituents by capitalization each formation month. Form ten equal-count bins from smallest to largest. Store each bin's cap share within the high-volatility group, its equal-weighted return, and its contribution to the group's cap-weighted return.

For sub-bin $d$, use cap within the high-IVOL quintile as the denominator for its contribution:

$
C_{d,t+1}=
\sum_{i\in \mathcal D_{d,t}}
\frac{M_{i,t}}{\sum_{j\in\mathcal Q_{5,t}}M_{j,t}} R_{i,t+1},
\qquad
R_{5,t+1}^{VW}=\sum_{d=1}^{10} C_{d,t+1}.
$

Read the final return column as contributions so the rows add up to the group's reported +0.03% average. Computing weights that sum to one within each decile would instead produce decile-level returns, whose capital-share-weighted sum each month equals the high-volatility group return. In general, the average of each product cannot be reconstructed from the average capital share and average decile return separately. A reimplementation needs the underlying monthly panels to verify the appendix.

The first decile's mean capitalization is \$2.15 million and its mean cap share is 0.55%. It earns +6.41% equal-weighted yet contributes just +0.0268 percentage points to the high group. The last decile averages \$412.17 million and 59.32% of group capitalization and contributes −0.1423 points. Together the last two deciles account for 73.36% of group cap. Average IVOL falls from 39.52% in the first decile to 23.45% in the last. It is possible for the high-volatility portfolio to earn much less than the low-volatility portfolio even as its own most volatile stocks earn more under equal weighting. The appendix reports that excluding the top size decile of the high-volatility group removes the negative premium. In an independent check, calculate that exclusion with the weights renormalized at the formation date and track whether the full-sample mean change reflects a few months or a persistent change in exposure. The printed paper does not provide the recalculated return series or its test statistic.

## Conditional risk comparisons

In Section VI the authors treat GARCH and EGARCH conditional standard deviations as benchmarks for expected monthly idiosyncratic volatility. Fit the monthly FF-3 conditional mean with a GARCH or EGARCH residual variance. With conditional variance $v_{i,t}$ and standardized shock $z_{i,t}=\varepsilon_{i,t}/\sqrt{v_{i,t}}$, the two recursions in equations 6 and 7 can be written as

$
v_{i,t}=\omega_i+a_i\varepsilon_{i,t-1}^2+b_iv_{i,t-1},
$

$
\log v_{i,t}=\omega_i+\gamma_i z_{i,t-1}
+a_i\left(|z_{i,t-1}|-\sqrt{2/\pi}\right)+b_i\log v_{i,t-1}.
$

In the first equation, variance responds symmetrically to positive and negative shocks. The coefficient $\gamma_i$ in the second gives unequal responses, and its negative sign produces larger variance following a negative shock than following a matched positive shock. The EGARCH magnitude term is centered by the Gaussian expected absolute standardized shock. Both recursions represent model-implied conditional risk. The result to be fitted in Equations 8–11 is its square root.

The full-sample benchmark estimates stock-specific parameters by maximum likelihood on names with more than 30 monthly returns. The paper also reports rolling estimation using the previous 60 months, with the preceding month's estimated conditional standard deviation used for the current month's out-of-sample benchmark according to the timing in Section VI. Preserve that explicit lag when comparing to the benchmark and record separately any experiment that uses the recursion to compute a one-step-ahead forecast by updating with the last shock. Compare each benchmark to the lagged daily and monthly realized-volatility estimates by separate single-predictor regressions with an intercept. For the cross-sectional tests, regress across stocks in each month and summarize $R^2$ across months. For the time-series tests, regress over time by security and summarize $R^2$ across securities. Pair the observations on the same support in replications so that a difference in eligible histories does not determine the comparison.

In Table 10, the in-sample median cross-sectional GARCH $R^2$ is 34.57% for the daily measure and 60.92% for the monthly measure. Under the rolling benchmark the corresponding medians are 32.58% and 68.75%. Rolling median time-series GARCH explanatory power is 11.35% and 30.75%. For rolling EGARCH it is 5.46% and 9.35%. The near-full-span monthly fit smooths transitory volatility and is closer to monthly-frequency benchmarks in much of the distribution. The attribution of this advantage to more accurate forecasts is limited by overlapping inputs. A long monthly residual window and a benchmark estimated from monthly residual dynamics can share slow-moving estimates and data. The exercise uses model outputs, rather than a separate realized target, to judge the proxies. Out-of-sample refers to the risk-benchmark parameter estimation and the lagged variables used in the comparison. It does not make the reported percentile distribution a forward trading result. See pp. 49–53.

## Reproduction checks and limitations

First reproduce the broad daily count sort and its average cap shares. Compare the vector of five raw returns to Table 1 before attempting a factor-adjusted interpretation. For that same assignment vector, swap cap weights for equal and inverse-volatility weights. Check the arithmetic change in the high and low legs separately. Then hold weights fixed while varying cutoff population and holding universe across Tables 1–4. This order makes a membership error distinguishable from a weight or return error. Test cap-share sorting by comparing realized group shares and counts by month. A monthly cap-share audit also reveals whether NYSE reference cutoffs were accidentally applied to CRSP holdings using the wrong score regression or a retrospective exchange identifier.

Next rebuild the factor spreads on the exact return-series support, then calculate the contribution of each Appendix A2 size decile with formation-date weights. Reproduce the screened small and large groups even if an implementable liquid investment universe is the final target. Absence of those groups in an implementation would remove evidence about where the documented relation occurs. The high-share decile in the appendix itself remains a small slice of the full market because the original high-risk group accounts for roughly 2% of capitalization.

The article states the broad CRSP coverage, windows, benchmark factors, screening logic, cutoff rules and weighting alternatives. It omits some inputs needed for close replication, including the exact CRSP security and historical exchange filters, delisting-return conventions, source vintage and precise missing-data rules. It also gives limited detail on handling factor alignment gaps, ties at count cutoffs, stocks crossing cap-share thresholds, exact rolling GARCH initialization and optimizer choices, and HAC lag order. The appendix relies on the original monthly constituent and holdings histories. Exact realized portfolio means cannot be backed out from table-level aggregate characteristics alone.

This is an observational comparison of historical stock portfolios. Screens and weights change multiple characteristics, so the tests quantify how the anomaly depends on those design choices. The reported gross returns do not address bid–ask bounce in the daily volatility estimator, the implementation cost of frequent turnover, borrowing availability in the highest-IVOL quintile, or an attainable microcap execution price. These gaps matter most for the strata with the largest estimated conditional spreads. The study provides limited evidence about a relation involving a different forward-looking risk forecast. For this 1963–2004 CRSP panel, its durable evidence is the concentration and specification sensitivity of the negative average-return spread generated from daily three-factor residuals.
