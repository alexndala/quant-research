# Foundations of Technical Analysis: Computational Algorithms, Statistical Inference, and Empirical Implementation

Andrew W. Lo, Harry Mamaysky, and Jiang Wang (2000), *The Journal of Finance*, 55(4), 1705–1765. [Source PDF](<../../Finance/TechnicalAnalysis_LoMamayskyWang_2000.pdf>). PDF page numbers below map to printed pages by adding 1704. The supplied 61-page file includes the complete article and the beginning of Narasimhan Jegadeesh's discussion on its final page; it does not include the continuation of that discussion.

## Why this matters

The paper turns visual chart formations into explicit, testable events. Its contribution is a reproducible architecture: smooth noisy prices, identify alternating extrema, encode geometric patterns, and compare subsequent return distributions with a baseline. It thereby separates two questions often conflated in discussions of technical analysis: whether patterns contain statistical information and whether a feasible trading strategy can profit from that information after risk and costs.

The evidence supports the first claim for several patterns, particularly in the pooled Nasdaq sample. The paper does not design an optimal trading rule, estimate net strategy returns, or show that a distributional difference is an abnormal expected-return opportunity. Its enduring methodological value is the explicit event detector and distributional evaluation. Its limitations—dependent returns, retrospective normalization and sampling, numerous comparisons, and some ambiguous implementation conventions—are equally important for anyone attempting to reproduce or extend the results.

## Smoothing model and bandwidth

The initial representation is $P_t=m(X_t)+\epsilon_t$, with an unknown smooth function and white-noise disturbance. For chart recognition, $X_t=t$: the regression smooths prices against calendar position. This is a device for extracting geometric shape, not a complete equilibrium or stochastic-volatility model of prices. The kernel estimator is Nadaraya–Watson:

$
\widehat m_h(x)=\frac{\sum_{s\in W}K_h(x-s)P_s}{\sum_{s\in W}K_h(x-s)},\qquad K_h(u)=\frac{1}{h\sqrt{2\pi}}\exp[-u^2/(2h^2)].
$

$W$ is the current rolling window. Gaussian weighting is a smoothing convention; it does not assert Gaussian price changes. A small $h$ retains noise and creates too many extrema; a large $h$ erases patterns. Figure 2, PDF pages 8–9, illustrates that tradeoff using 500 points from a sine curve plus Gaussian noise of standard deviation 0.5.

Choose a preliminary bandwidth $h^*$ by leave-one-out cross-validation:

$
CV(h)=\frac{1}{|W|}\sum_{t\in W}[P_t-\widehat m_{h,-t}(t)]^2,\qquad h^*\in\arg\min_{h>0}CV(h).
$

The leave-one-out estimator must omit the observation from both numerator and denominator. The authors find that cross-validation produces curves that professional chartists consider too smooth. They therefore use $h=0.3h^*$ throughout the empirical analysis. The multiplier was selected by visual trial and error and consultation with practitioners before the return-distribution tests, and was not subsequently revised according to those results. It is an acknowledged ad hoc choice, not a statistically optimal bandwidth for predicting returns.

The PDF does not provide the numerical bandwidth-search interval, optimizer, convergence criteria, or an implementation clarifying every detail of whether cross-validation is recomputed separately in each rolling window. Window-specific fitting is explicit; the precise bandwidth-calibration scope should be recorded as an implementation decision. Boundary bias and the lack of locally adaptive smoothing are recognized problems; local polynomial regression is suggested as an extension, not used in the reported tests.

## Extracting extrema and enforcing causal timing

Set pattern span $l=35$ and detection lag $d=3$. At starting date $t$, fit the smoother using exactly $W_t=\{t,\ldots,t+l+d-1\}$, a 38-trading-day window. Move the window one trading day at a time. The final extremum completing a pattern must occur at $c=t+l-1$. Thus the detector uses three subsequent observations to confirm that extremum; it does not presume that a peak is recognizable on the peak date itself.

The algorithm evaluates the derivative of the smooth fitted curve at adjacent integer dates. A positive-to-negative derivative sign change identifies a maximum; a negative-to-positive change identifies a minimum. For a Gaussian kernel, an equivalent implementation of the derivative is

$
\widehat m_h'(x)=\frac{\sum_{s\in W}K_h(x-s)(s-x)[P_s-\widehat m_h(x)]}{h^2\sum_{s\in W}K_h(x-s)}.
$

This expression is an algebraic reconstruction for implementation. After a sign change near date $u$, find the corresponding extremum in the **raw** price series within $[u-1,u+1]$. Apply the pattern inequalities to those raw-price extrema, not directly to smoothed heights. Smoothing selects meaningful turning points; raw prices determine their levels. For zero derivatives, find the next nonzero derivative and compare its sign with the sign before the zero interval. The paper does not specify every tie-breaking rule for equal raw highs/lows or remapped extrema sharing a date. Those details can change event counts and should be disclosed.

The paper's explicit subsequent-return formula is safer to reproduce than its verbal timing descriptions, which are not perfectly aligned. It fits through $t+l+d-1$, and writes the tested gross return as $Y_{t+l+d+1}/Y_{t+l+d}$. With $c=t+l-1$, that is the return from $c+d+1$ to $c+d+2$, leaving an additional day after the fitting window ends. Elsewhere the paper calls the tested outcome the daily return three days following completion. A replication should report whether it uses the displayed subscripts or the verbal convention and show sensitivity to the offset. Neither permits using future prices in the detector to predict an earlier return.

The future-return comparison is temporally separated from the price window. That does not make the entire empirical exercise an untouched chronological holdout: universe selection, standardization, and volume classification use broader subperiod data, as discussed below.

## The ten geometric definitions

Let $E_1,\ldots,E_n$ be consecutive alternating raw-price extrema selected through the smoother, with dates $u_1,\ldots,u_n$. The first eight patterns use five consecutive extrema. “Top” and “bottom” specify the type of the initial extremum; they do not themselves impose a profitable short or long trade.

| Pattern | Initial extremum | Required inequalities |
|---|---|---|
| Head-and-shoulders, HS | Maximum | $E_3>E_1$ and $E_3>E_5$; shoulders $E_1,E_5$ close, troughs $E_2,E_4$ close |
| Inverse head-and-shoulders, IHS | Minimum | $E_3<E_1$ and $E_3<E_5$; outer troughs $E_1,E_5$ close, peaks $E_2,E_4$ close |
| Broadening top, BTOP | Maximum | $E_1<E_3<E_5$ and $E_2>E_4$ |
| Broadening bottom, BBOT | Minimum | $E_1>E_3>E_5$ and $E_2<E_4$ |
| Triangle top, TTOP | Maximum | $E_1>E_3>E_5$ and $E_2<E_4$ |
| Triangle bottom, TBOT | Minimum | $E_1<E_3<E_5$ and $E_2>E_4$ |
| Rectangle top, RTOP | Maximum | Tops close; bottoms close; lowest top exceeds highest bottom |
| Rectangle bottom, RBOT | Minimum | Tops close; bottoms close; lowest top exceeds highest bottom |

For HS/IHS, the source says paired levels must be within 1.5% of their average. Rectangle top levels and bottom levels must each be within 0.75% of their respective averages. A literal per-level implementation checks $|E_j-\bar E_G|\leq a\bar E_G$ for every member of group $G$, with $a=0.015$ or $0.0075$. The prose does not give an explicit absolute-difference formula. Testing the pairwise gap against $a$ times the average is a stricter alternative for a two-point group. Exact replication should resolve this tolerance convention against original code rather than silently treating the two versions as equivalent.

For a double top, start from a maximum $E_1$ and identify the highest later extremum $E_a$ within the analyzed sequence. Require the two levels to be close under the 1.5% convention and separated by more than 22 trading days. A double bottom starts from a minimum and uses the lowest subsequent extremum $E_b$. Unlike the other formations, these extrema need not be consecutive. Definition 5 prints $u_a-u_1>22$ for both formations, although the bottom logically needs $u_b-u_1>22$. The preceding prose says at least 22 days while the displayed inequality is strict. Both are small but material coding ambiguities; use the bottom's own date and disclose the strict-versus-inclusive choice.

The rolling algorithm additionally requires completion at the designated terminal-extremum date. This helps prevent counting the same old shape on every subsequent window, but the PDF supplies no complete event-deduplication pseudocode. Record pattern identity and extremum dates to inspect repeated detections. Figures 3–7, PDF pages 17–21, show raw prices, smooth fits, selected extrema, and completion lines for CTX over 1992–1996; a CDO rectangle bottom substitutes for a formation absent from CTX. Practitioner confirmation of those illustrations is anecdotal validation of appearance, not an independent accuracy benchmark.

## Universe, missing observations, and normalization

The data are CRSP daily stock returns and prices, 1962–1996, separated into NYSE/AMEX and Nasdaq groups. Seven five-year blocks are 1962–1966, 1967–1971, through 1992–1996. Within each exchange group and block, rank stocks by **mean capitalization over that block**, create five size quintiles, and randomly select ten stocks per quintile. This gives 50 stocks per block, or 350 stock/block observations per group; names can recur across blocks. A second independently drawn sample gives qualitatively similar results, but its tables are not printed.

The main text requires at least 75% nonmissing prices; table captions instead state 80%. Both thresholds appear in the source. The exact sampled identifiers and random seed are absent, so matching the original counts is impossible from the article alone. An implementation should freeze one threshold and repeat at the other. If the first price is missing, fill it with the first subsequent nonmissing observation. Later missing prices are carried forward from the preceding nonmissing observation. This imputation can generate zero-return runs and flat extrema. The paper does not fully specify corporate-action adjustment, delisting treatment, sign conventions for quoted CRSP prices, or the relationship between smoothing-price adjustment and total-return measurement.

For every detected pattern, collect its subsequent one-day continuously compounded return. Construct unconditional one-day returns for each stock/block. Standardize using a stock/block mean and standard deviation, then pool across the 50 stocks in that block and across the relevant reporting groups:

$
X_{i,t}=\frac{R_{i,t}-\bar R_i}{s_i}.
$

The printed conditional means are nonzero, so conditional observations are not each separately demeaned to zero. A coherent reconstruction uses the stock/block's unconditional normalization for its conditional observations too. The text is not fully explicit about all estimation subsets; that convention should be documented. These normalized effects are in units of a stock's return standard deviation, not percentage returns or basis points of profit. Normalizing the entire block also uses data unavailable at its start. This is acceptable for a retrospective distribution comparison, but a live strategy would need a lagged normalization rule and new evaluation.

Volume is measured by share turnover. Section III.D compares mean turnover in the first and second halves of each stock's subperiod. If the first-half mean exceeds 1.2 times the second-half mean, classify decreasing volume; reverse the inequality for increasing volume; otherwise neither classification applies. As written this is a broad subperiod classification, not an event-local volume slope. The PDF does not clearly reconcile that language with the motivating chart-level intuition. Using the entire five-year block would make the classification retrospective and unsuitable as a contemporaneously available trading signal. A replication must state its interpretation rather than substitute a convenient rolling-volume indicator.

## Distributional tests

The null is equality between conditional and unconditional normalized-return distributions, with IID sampling assumptions used to derive the printed reference laws. First estimate unconditional deciles, count conditional observations in each bin, and let $n_j$ be the count among $n$ conditional observations. Then

$
\widehat d_j=n_j/n,\qquad Q=\sum_{j=1}^{10}\frac{(n_j-0.1n)^2}{0.1n},\qquad Q\overset{a}{\sim}\chi^2_9.
$

The paper also provides per-bin asymptotic tests around 0.1. Equality can fail because of mean, variance, skewness, or tail differences; the statistic does not isolate expected return. Empirical unconditional thresholds, discreteness, and the overlap between the conditional subset and baseline complicate a literal independent-multinomial interpretation.

The second diagnostic is the two-sample Kolmogorov–Smirnov statistic:

$
G_{n_1,n_2}=\sqrt{\frac{n_1n_2}{n_1+n_2}}\sup_x|\widehat F_1(x)-\widehat F_2(x)|.
$

Its asymptotic null CDF is $\sum_{k=-\infty}^{\infty}(-1)^k\exp(-2k^2x^2)$ for $x>0$. The familiar 95th percentile is approximately 1.358. The supremum measures a whole-distribution difference rather than a signed trade signal.

The authors explicitly acknowledge that financial returns are not IID. Stock/block standardization does not remove serial dependence, cross-stock dependence, changing volatility, or event clustering. Rolling windows overlap and different patterns may select related outcomes. The article does not provide a block-bootstrap, date-clustered inference procedure, or family-wise correction across patterns, exchanges, quintiles, subperiods, and volume splits. Reported individual p-values therefore require caution, especially marginal results.

## Principal empirical results

Table I records 423,556 unconditional observations for NYSE/AMEX. Event counts, in pattern order HS, IHS, BTOP, BBOT, TTOP, TBOT, RTOP, RBOT, DTOP, DBOT, are 1,611; 1,654; 725; 748; 1,294; 1,193; 1,482; 1,616; 2,076; and 2,075. Table II reports 411,010 unconditional observations for Nasdaq, with counts 919; 817; 414; 508; 850; 789; 1,134; 1,320; 1,208; and 1,147. These are events across the selected stock/block observations, not the number of distinct listed companies.

For comparison the authors simulate one independent geometric Brownian-motion path per stock/block, calibrated by maximum likelihood to that stock's drift and diffusion. The NYSE/AMEX simulated sample has only 577 HS and 578 IHS events, versus 1,611 and 1,654 actual. It has 1,227 broadening tops versus 725 actual and only 122 rectangle tops versus 1,482 actual. Thus real-data shape frequencies differ sharply from this fitted IID lognormal benchmark. One simulation realization is not a sampling distribution or a formal significance calculation for each count. Figures 8–9 spread detections over calendar dates and size groups, rather than indicating that every observation is concentrated in one crisis or a handful of names.

Moment differences illustrate the nature of the information. In Table III, NYSE/AMEX unconditional normalized returns have mean approximately zero, standard deviation one, skewness 0.345, and excess kurtosis 8.122. HS outcomes have mean −0.038 and standard deviation 0.867; IHS outcomes mean 0.040 and standard deviation 0.937. Broadening-top outcomes have mean −0.005, standard deviation 1.035, skewness −1.151, and excess kurtosis 16.701. Double-top outcomes have mean 0.017, standard deviation 0.910, skewness 0.206, and excess kurtosis 3.386. A top pattern need not have a negative subsequent conditional mean.

For Nasdaq, unconditional skewness is 0.608 and excess kurtosis 12.728. Rectangle-top outcomes have mean 0.052 and standard deviation 0.948; double-bottom outcomes have mean −0.035 and standard deviation 0.880. Directional chartist labels therefore should not be converted automatically into profitable trade directions. Reduced conditional volatility or changed tails can drive rejection even when average returns offer little opportunity.

The following are the aggregate-sample tests, before any adjustment for multiple comparisons:

| Pattern | NYSE/AMEX decile-test $Q$ / p-value | NYSE/AMEX KS statistic / p-value | Nasdaq KS statistic / p-value |
|---|---|---|---|
| HS | 39.31 / rounded 0.000 | 1.89 / 0.002 | 2.31 / rounded 0.000 |
| IHS | 40.95 / rounded 0.000 | 1.22 / 0.104 | 2.68 / rounded 0.000 |
| BTOP | 23.40 / 0.005 | 1.15 / 0.139 | 1.60 / 0.012 |
| BBOT | 16.87 / 0.051 | 1.76 / 0.004 | 1.84 / 0.002 |
| TTOP | 12.03 / 0.212 | 0.90 / 0.393 | 2.81 / rounded 0.000 |
| TBOT | 17.12 / 0.047 | 1.09 / 0.185 | 2.34 / rounded 0.000 |
| RTOP | 22.72 / 0.007 | 1.84 / 0.002 | 2.69 / rounded 0.000 |
| RBOT | 33.94 / rounded 0.000 | 2.45 / rounded 0.000 | 1.90 / 0.001 |
| DTOP | 50.97 / rounded 0.000 | 1.51 / 0.021 | 2.29 / rounded 0.000 |
| DBOT | 12.92 / 0.166 | 1.06 / 0.215 | 2.06 / rounded 0.000 |

NYSE/AMEX rejects for seven patterns under the decile test but five under KS. Their disagreement is not contradictory: the tests weight distributional discrepancies differently. Nasdaq rejects for all ten under both diagnostics despite fewer events. Its decile-test statistics range from 34.12 to 92.09, all with printed p-values 0.000. Those are rounded probabilities, not literal zeros.

Pooling matters. For the largest Nasdaq quintile, Table VIII's pattern-only KS p-values all exceed 0.05; several smaller groups show stronger evidence. Subperiod results are intermittent. Aggregate rejection does not imply that every pattern works in every capitalization segment and every five-year block.

Volume supplies limited incremental discrimination. In NYSE/AMEX, the direct increasing-versus-decreasing-volume comparison is significant for TBOT, with KS 1.37 and p=0.046. In Nasdaq, Table VIII reports significance for TTOP, KS 1.73 and p=0.005, **and DBOT**, KS 1.52 and p=0.020. The surrounding prose mentions only TTOP as the exception; the table contains both. Several sparse volume/subperiod cells print a KS value of −99.00 with p-value 0.000. A KS statistic cannot be negative; these are invalid or sentinel output and cannot be treated as extreme evidence. The supplied article does not explain their coding convention.

## Bootstrap experiment and practical interpretation

The bootstrap resamples individual standardized one-day returns with replacement, compares the resampled distribution against the full baseline, and repeats 1,000 times. Two conditional sample sizes are chosen to span observed event counts, with additional exercises by size and period. It does not rebuild prices, rerun pattern detection on each resampled path, or preserve chronological and cross-stock dependence.

For the full NYSE/AMEX sample, conditional sizes 2,076 and 725 give empirical 95th KS percentiles 1.385 and 1.395, versus 1.358 asymptotically. Their 99th percentiles are 1.608 and 1.611, versus 1.628. For Nasdaq, sizes 1,320 and 414 give 95th percentiles 1.373 and 1.340. These support a reasonable approximation to the IID marginal resampling reference law at relevant sample sizes. They do not validate the IID assumption for the actual overlapping event process or resolve data-snooping concerns.

A disciplined extension would first freeze the ambiguous conventions, sampled universe, random seeds, price adjustments, and event timestamps, then verify formation counts and conditional moments before testing economic value. A subsequent trading study would need chronological training/validation splits, contemporaneous universe membership and normalization, a position/exit rule, financing and turnover assumptions, transaction costs, and dependence-aware inference. Those additions are research requirements identified here, not results delivered by the paper.

The central takeaway is narrow and useful: geometrically defined price events can partition subsequent return distributions in ways not captured by an unconditional baseline. The paper supplies a concrete algorithmic bridge from visual chart language to statistical features. Whether those features forecast expected returns after competing signals and implementation costs remains a separate empirical question.
