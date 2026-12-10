# Taming Momentum Crashes: A Simple Stop-Loss Strategy

Yufeng Han, Guofu Zhou, and Yingzi Zhu, September 2016 manuscript, first draft January 2014. [Source PDF](<../../Finance/StopLoss_HanZhouZhu_2016.pdf>). All 52 PDF pages were read, including the equilibrium-model appendix, four figures, and twelve tables. Printed numbered pages equal PDF pages minus two. This note describes the historical experiment, not verified subsequent performance of an investable strategy.

## Why this matters

A monthly momentum backtest can hide the effect of decisions made inside the holding month. The paper replaces passive monthly holding with stock-specific exit rules and asks whether momentum's large historical crash losses can be reduced without giving up its mean premium. It reports substantially smaller worst monthly losses, higher average returns, and positive rather than negative skewness.

The innovative empirical component is not simply “use a 15% stop.” Its procedure first detects a breach, waits until a later day, and uses a second execution threshold with an end-of-day fallback. Those details determine which paths are exited and the realized fill price. A backtest that sells immediately at a 15% loss implements a different strategy. The paper also offers a stylized equilibrium explanation in which anticipated stop-induced selling depresses prices through the value of a first-passage contingent claim.

The results are strong within the supplied simulation, but the interpretation must remain conditional. An observed worst monthly loss is not a contractual cap, a small insignificant linear factor beta is not absence of all market risk, and large break-even transaction costs do not verify historical fills. The equilibrium model does not estimate the actual price impact of the empirical strategy or prove its optimality.

## Data and the conventional momentum comparator

CRSP daily prices and monthly returns supply domestic common shares on NYSE, AMEX, and Nasdaq. Eligible share codes are 10 and 11. Closed-end funds, REITs, unit trusts, ADRs, and foreign stocks are excluded. Exclude stocks with prior price below \$5 and those in the smallest size decile determined from NYSE breakpoints. Daily prices used for stop decisions and partial-month holding returns are adjusted for dividends and stock splits; the authors report essentially unchanged results excluding dividends.

At the start of month $t$, compound returns over $t-7$ through $t-2$, leaving month $t-1$ as a waiting month. Sort into deciles and hold the winner and loser legs for one month. The main portfolios are equal weighted; the value-weighted robustness test uses last-month-end market capitalization. WML is winner return minus loser return. This is a six-month ranking/one-month holding strategy with a skip, not the six-month holding-vintage strategy often used in the original momentum literature.

Underlying data cover January 1926–December 2013, but the first formed portfolio return is August 1926 after the formation history and skip. Tables sometimes label the whole underlying range; Figure 1 identifies the actual strategy range. The twelve-month ranking variant uses $t-13$ through $t-2$ and consequently needs its own initial formation history. A reproduction should not create returns before a signal exists merely to match the tables' generic sample captions.

The PDF does not fully state delisting-return handling, stale or absent daily high/low observations, zero-volume days, exact breakpoint timing, ties, or the treatment of corporate actions between the initial price and an execution day. Those inputs are material for an eighty-seven-year daily-stop backtest. In particular, daily low, high, close, and initial reference prices must be on a consistent adjustment basis. Applying a split-adjusted close to an unadjusted high or low can create artificial triggers.

Reported winner and loser means are excess returns relative to Treasury bills, while WML subtracts the two legs. Financing conventions for short collateral, stock-borrow fees, margin capital, and cash left after a covered short are not fully disclosed. The spread return should not be confused with a net return on a specified brokerage-equity account.

## Exact baseline stop algorithm

Let $P_0$ be the previous month-end close, fixed for the entire holding month. It is not a rolling high-water mark or the price from the beginning of the formation period. The baseline stop parameter is $L=0.15$, with an additional threshold equal to $L/2=0.075$.

For a long winner, the trigger price is $S_D=(1-L)P_0$. Monitor the day's low $P_d^{low}$ and trigger on the first day with $P_d^{low}\le S_D$. Do not sell on that trigger day. Beginning the next trading day, use a second threshold

$
Q_D=(1-L/2)S_D=(1-L/2)(1-L)P_0.
$

For $L=15\%$, $S_D=0.85P_0$ and $Q_D=0.78625P_0$. The latter corresponds to a 21.375% decline from the initial close, not a 15% decline or a simple 22.5% decline. The second percentage is applied multiplicatively to the trigger price.

On each subsequent day, the disclosed long-side branches are:

1. If $P_d^{low}\le Q_D\le P_d^{high}$, sell at $Q_D$.
2. If the entire day's range is below $Q_D$, meaning $P_d^{high}<Q_D$, sell at that day's close.
3. If the entire day's range is above $Q_D$, retain the position and repeat on later days.

Once sold, move the proceeds into the money market at the Treasury-bill return for the rest of the month. There is no within-month reentry specified. At the next month boundary, form the next momentum portfolio and reset its initial-price and trigger states. If no fill occurs before month-end, the ordinary holding-month liquidation applies. Handling a trigger on the final trading day needs that boundary rule explicitly in code because the source's narrative focuses on days before month-end.

For a short loser, mirror the adverse direction. Trigger when the daily high first reaches $S_U=(1+L)P_0$, then wait until the next day. The second buy threshold is

$
Q_U=(1+L/2)(1+L)P_0=1.23625P_0
$

at $L=15\%$. A fill there incurs a 23.625% price increase against the original short, before borrow and financing costs. Following the stated symmetric rule, cover at $Q_U$ if it lies within the day's range; cover at the close if the whole range is above it; otherwise retain the short and continue monitoring. Do not apply a long-stock return formula to the sign of the short P&L without explicitly maintaining the leg convention.

The source calls these limit prices, but their branches must be implemented literally rather than passed through an ordinary broker-limit-order abstraction. In particular, the long rule holds when the entire price range is above the lower threshold, whereas a standard resting sell limit below the current market would ordinarily be marketable. The empirical object is the defined daily rule. A production order protocol would need a separate mapping and validation.

Daily high–low inclusion assumes the desired quantity trades at the threshold. It does not establish available size, queue priority, quote spread, partial fills, or whether the adjustment history was observable as represented. The next-day delay avoids using the same day's breach and favorable execution without an ordering rule, but it does not remove execution risk. Gap days use a close that can be worse than either threshold. Therefore neither the individual-stock loss nor portfolio loss is mathematically bounded by 15%.

## Baseline distributional results

Table I reports monthly quantities. Sharpe ratios are monthly mean divided by monthly standard deviation, not annualized. The WML comparator has average excess return 0.99%, standard deviation 6.01%, Sharpe 0.165, skewness −1.18, worst month −49.79%, and best month 45.11%. The mean's Newey–West robust $t$ statistic is 5.36.

At the 15% rule, WML has mean 1.93%, standard deviation 4.85%, Sharpe 0.399, skewness 1.28, minimum −17.43%, and maximum 46.52%; the mean's $t$ statistic is 12.93. The mean increase is approximately 0.94 percentage points per month. Both reducing downside dispersion and increasing the mean contribute to the Sharpe change; it is not simply the result of scaling down the whole strategy.

The long winner leg rises from 1.24% to 1.53% average excess return. The long-return representation of the loser leg falls from +0.24% to −0.40%; since WML shorts it, reducing loser gains and improving winner outcomes both help. The source's leg tables should be retained in that convention rather than describing −0.40% as the short position's loss. Mean differences calculated from rounded leg entries can differ by one basis point from the rounded WML mean.

| Stop parameter | WML mean/month | Monthly volatility | Monthly Sharpe | Skewness | Worst month |
|---|---:|---:|---:|---:|---:|
| No stop | 0.99% | 6.01% | 0.165 | −1.18 | −49.79% |
| 10% | 2.32% | 4.61% | 0.504 | 1.54 | −15.37% |
| 15% | 1.93% | 4.85% | 0.399 | 1.28 | −17.43% |
| 20% | 1.62% | 4.99% | 0.325 | 1.04 | −16.79% |

These are alternative trigger parameters under the same additional-threshold design. A looser trigger does not order the empirical worst month monotonically because exits, stock composition, and dates of extremes change. The three tested values are not selected through a prespecified later validation set, and the claim that more sophisticated designs could only improve the result is speculation rather than a theorem.

The M-squared comparison scales the stop strategy to the original strategy's volatility. At 15%, the scaled mean is approximately $1.93\%\times6.01/4.85\approx2.39\%$ per month. The source reports a 141.38% relative improvement. This is a hypothetical risk-normalized comparison requiring leverage; it should not be combined with the claim that the unscaled strategy requires no additional leverage. The calculation itself does not establish feasible borrowing terms.

## Crash episodes and residual tail exposure

The three paired crash episodes emphasized in the text are July–August 1932, April–May 1933, and March–April 2009. Reported compounded original returns are −70.25%, −54.06%, and −39.30%, compared with −13.79%, +13.30%, and −12.42% under stops. These are multi-month cumulative figures, distinct from each month's arithmetic long-minus-short payoff.

Table IV lists twelve original WML months losing more than 20%. July 1932 improves from −49.79% to −9.62%; April 1933 from −39.43% to +2.83%; September 1939 from −34.46% to −17.43%; and April 2009 from −35.24% to −10.76%. The short loser basket's sharp rebounds are central in several of these episodes. Stopping a subset of names can leave other stocks performing well enough to generate a positive WML month.

The ten worst stopped-strategy months are a separate selection. For example, December 1932 has original WML −1.54% but stopped WML −11.50%; July 1933 is −10.76% versus −14.77%. Thus stops do not improve every adverse outcome and can interrupt a beneficial recovery. Selecting only the original strategy's crash months would exaggerate uniform protection. The complete distribution and the stopped strategy's own worst dates are necessary diagnostics.

No ex-ante probability bound is attached to the −17.43% minimum. It is a finite-sample observation under the modeled fills. Later periods, different universes, concentration, or simultaneous gaps can produce worse outcomes. The value-weighted and within-quintile results already demonstrate that portfolio losses can exceed this headline minimum without changing the underlying stop idea.

## Trading intensity and break-even costs

The average proportion of positions closed within a month is 10.69% for loser names and 10.05% for winners. These averages conceal months near zero and months near 100%. Figure 2 associates high closure fractions with market stress. Correlations with market volatility are 37.48% for losers and 68.49% for winners; with market returns they are +49.04% and −55.91%. These are descriptive associations, not signals used to forecast the stop level.

Table II's average monthly turnover rises from 45.05% to 58.57% for losers and from 39.11% to 49.08% for winners. Reported incremental turnover is 13.53 and 9.98 percentage points; small differences from subtraction reflect rounding. Median incremental turnover is 8.23 and 4.87 points. The authors mark remaining names at closes and exited names at execution prices when computing within-month portfolio values for turnover.

For the WML comparison, the cost per unit of incremental turnover that removes the mean improvement is 4.00%; the corresponding Sharpe equalization cost is 4.82%, and the cost reducing mean-difference significance to 5% is 3.18%. Median-turnover calculations give 7.18%, 8.65%, and 5.71%. The source does not provide enough detailed turnover normalization to equate these uncritically with a modern broker's one-way versus round-trip cost quote.

These are break-even *relative-performance* calculations, not evidence of net realizable returns after all trading frictions. They do not charge all baseline turnover afresh, establish historical borrow availability, or model higher slippage precisely on stop days. Nor does a high average break-even level validate the assumption that an entire order fills whenever a daily range contains the threshold. A meaningful implementation should compare both strategies under the same complete cost model and stress the concentration of incremental trades during rebounds and gaps.

## Factor regressions and empirical robustness

Table III estimates CAPM and Fama–French three-factor regressions with Newey–West robust inference. Original WML CAPM alpha is 1.14% per month, $t=6.86$, with market beta −0.23, $t=-2.71$. The stopped strategy's alpha is 1.97%, $t=11.5$, and beta −0.06, $t=-1.13$. In the three-factor specification, original alpha is 1.27%, $t=7.11$, while stopped alpha is 2.01%, $t=10.9$.

Stopped three-factor loadings are market −0.06, SMB +0.16, and HML −0.18, all insignificant in that regression. This establishes no statistically clear *linear unconditional* exposure to those three factors in the sample. It does not establish market neutrality in every state, independence from market returns, absence of nonlinear crash exposure, or absence of unmodeled risks. The PDF does not specify the Newey–West lag-selection rule or give a comprehensive higher-factor and option-payoff benchmark comparison.

Volatility-sorted portfolios in Table V first partition stocks into five quintiles, then form momentum within each. The lowest-volatility mean increases from 0.46% to 0.57%; the highest from 1.66% to 2.78%. However, stopped worst months are −23.47% and −34.53% respectively. The high-volatility subgroup retains substantial tail risk despite a higher Sharpe. The strongest proportional M-squared improvement occurs in the fourth rather than highest volatility quintile, so the empirical gain is not uniformly monotone in every performance metric.

Amihud-illiquidity sorts yield improvements across all five quintiles. The most liquid group's mean rises from 0.53% to 1.62%, with Sharpe 0.071 to 0.263; the least liquid rises from 0.97% to 1.41%, Sharpe 0.161 to 0.283. Exact construction/estimation windows for all sorting characteristics are not fully specified in the tables. These tests suggest the effect is not confined to the least liquid stocks, but they do not directly estimate stop-order market impact.

Size sorts also show higher means and Sharpe ratios throughout. In the largest quintile, mean rises from 0.51% to 1.03%, Sharpe from 0.077 to 0.186, yet the stopped worst month is −26.37%. The smallest quintile's mean rises from 1.18% to 2.32%. The original smallest-NYSE-decile exclusion still matters; “smallest quintile” here is not an unrestricted universe of all microcaps.

Business-cycle comparisons give original means of 1.13% in expansions and an insignificant 0.47% in recessions. Stopped means are 1.98% and 1.77%, with monthly Sharpe 0.433 and 0.304. These are retrospective state-conditioned summaries. They are not a real-time recession-timing rule, and the paper's sample/universe differs from Chordia–Shivakumar's earlier business-cycle momentum study.

Figure 4 divides history into backward-counted decades ending in 2013, with a shorter initial interval. The authors report higher stopped means throughout, including 1.04% versus 0.90% during 1944–1953 and 4.22% versus 2.06% during 1994–2003. This temporal consistency is useful but is not a later untouched holdout, and neither multiple parameter variants nor all subgroup comparisons receive a comprehensive data-snooping adjustment.

## Weighting, longer signals, and alternative stops

Value weighting lowers the baseline mean to 0.74%, volatility 6.97%, Sharpe 0.107, and minimum −64.97%. With a 15% stop parameter, mean is 1.42%, volatility 5.67%, Sharpe 0.251, skewness 0.68, and minimum −22.10%. The latter occurs in January 2001 and is attributed to daily price jumps. In April 1933, the value-weighted original loses −64.97% while the stopped strategy loses −0.99%. These reinforce both the historical benefit and the absence of a hard floor.

Using twelve-month ranking with one-month skip gives original mean 1.12%, volatility 6.21%, Sharpe 0.181, and minimum −55.10%. At a 15% stop parameter these become 2.09%, 5.06%, 0.412, and −13.48%. The 10% and 20% variants have means 2.48% and 1.76%, with minima −12.78% and −15.19%. These are different signals and should be recreated separately, not pooled to inflate the baseline sample size.

Table XII changes the execution rule to fills only when the threshold lies within the daily range, removing the close-price fallback. Mean and Sharpe rise to 2.10% and 0.437, but minimum worsens to −25.78%. Greater patience improves average performance in that simulation while allowing a larger tail loss. It does not dominate the baseline in every risk dimension.

Changing the secondary threshold from 7.5% to 4% gives mean 1.64%, Sharpe 0.335, and minimum −16.79%; changing it to 10% gives 2.09%, 0.432, and −15.83%. The larger tolerance is better on these realized metrics, but no prospective optimality or search correction is demonstrated. Both trigger and secondary threshold must be retained as separate parameters in code.

Finally, set each stock's monthly stop distance to three times its daily-return standard deviation estimated from the preceding month, still taking the secondary threshold as half that distance. This uses daily volatility directly without multiplying by a monthly square-root-of-time factor. Mean becomes 1.81%, volatility 3.38%, Sharpe 0.535, skewness 1.29, and minimum −17.69%. It is a distinct ex-ante volatility-scaled rule, not the fixed 15% strategy. Minimum daily observations, missing-day treatment, and the standard-deviation estimator remain unspecified.

## Equilibrium model: mechanism and reconstruction limits

The theoretical model has one risky asset in fixed supply and an elastically supplied risk-free asset with positive constant rate. Dividends follow an Ornstein–Uhlenbeck diffusion, $dD_t=\kappa(\bar D-D_t)dt+\sigma dB_t$. Investors have discounted exponential consumption utility, $-e^{-\rho t-c_t}$. A fraction $w$ is constrained to sell when price first hits $p_b$ and then leaves the market; remaining investors absorb the supply with limited outside capital. The stopping rule is imposed for exogenous risk-management reasons rather than derived as the unconstrained optimum of the same investor problem.

The no-stop price reported in Eq. (7) is

$
p^*(D)=\frac{\bar D}{r}+\frac{D-\bar D}{r+\kappa}-\frac{\sigma^2\theta}{(r+\kappa)^2}.
$

Here $\theta$ is the per-investor risky holding used in the market-clearing derivation; its precise relation to the earlier unit total supply and population normalization must be fixed. With stops, Theorem 1 reports

$
p(D)=p^*(D)-B\,g(D,D_b),\quad B=\frac{w}{1-w}\frac{\sigma^2}{(r+\kappa)^2},\quad g=E[e^{-r\tau_b}\mid D].
$

The discount is a present value of the absorption shock at first passage. Economically it is a one-touch, pay-at-hit contingent cash flow; calling it a down-and-out option, as the source does, is confusing because the stated payoff occurs on hitting rather than disappearing on hitting. Under its unit-normalized boundary convention, $D_b=\bar D+(p_b+\sigma^2/[(r+\kappa)^2(1-w)]-\bar D/r)(r+\kappa)$.

For an OU law with the stated parameters and starting above $D_b$, the reported first-passage transform can be evaluated using $a(D)=\sqrt{2\kappa}(D-\bar D)/\sigma$ and the parabolic-cylinder function $\mathcal D_\nu$:

$
g(D,D_b)=\exp\left(\frac{a(D)^2-a(D_b)^2}{4}\right)\frac{\mathcal D_{-r/\kappa}(a(D))}{\mathcal D_{-r/\kappa}(a(D_b))}.
$

This is a first-passage-transform expression under the chosen OU law. The appendix describes contingent claims using risk-neutral valuation elsewhere but does not consistently identify the relevant pricing-law drift in the final expectation. Calibrating it as a market-price formula therefore requires additional care; substituting physical dividend estimates automatically is not justified by the displayed expressions alone.

The proof first conjectures an affine no-stop price, obtains risky demand from a CARA HJB, and imposes market clearing. It then interprets stop-induced selling as a contingent liquidity shock and subtracts its valuation from the no-stop price. The dividend boundary follows because price is assumed monotone in dividends; the remaining transform is an OU hitting-time calculation. This explains the proposed mechanism but is not a calibrated structural estimate of the empirical momentum portfolio.

There are visible algebraic inconsistencies in the supplied proof: the affine intercept printed at the end of Appendix A has the opposite sign from the main no-stop formula; the second expression for demand loses a displayed $1/r$ factor; and the written $\Delta\theta=1-1/(1-w)$ is negative while the shock magnitude is presented as positive. The main equations should therefore be treated as the authors' reported proposition, not silently certified by those appendix lines. A complete quantitative equilibrium replication needs repaired normalization, sign conventions, and a consistently specified pricing measure.

Figure 3 illustrates a convex increase in the discounted hitting payoff near the boundary. The mechanism predicts larger price effects when stop participation or dividend volatility increases. Empirical volatility sorts are consistent with larger gains in several higher-volatility groups, but stop participation is unobserved and volatility affects trigger frequency and execution mechanically as well. This is suggestive alignment, not identification of the equilibrium channel.

## What a reproducing researcher should verify first

The first implementation milestone is an event log for every stock-month: formation eligibility, initial adjusted close, first trigger date, next-day execution eligibility, daily-range branch, actual modeled fill, and remaining cash accrual. Reconstruct long and short legs separately before combining them, and compare both ordinary and stopped means, extreme dates, and turnover. Unit tests on hand-built price paths should distinguish a same-day stop, the disclosed delayed two-threshold rule, and the no-close-fallback variant; otherwise similar labels can mask different algorithms.

A credible validation then reproduces Table I's August 1926 onward series, Table IV's original and stopped worst dates, and Table II's incremental turnover before introducing new assumptions. Stress gaps, suspensions, absent daily ranges, borrow recalls, financing, and constrained fill quantities explicitly. Parameter search, weighting changes, and modern post-2013 data should be reported as new tests. The source supplies no deployed execution system, no later holdout, and no guaranteed loss bound.

The important contribution is that within-month position management can materially change a monthly momentum payoff distribution in a historical experiment. Its execution rules and state variables are precise enough to implement once the remaining data conventions are resolved. Its large simulated improvements warrant careful reproduction, while the daily fill assumptions and incompletely consistent equilibrium derivation remain central limits on the strongest economic claims.
