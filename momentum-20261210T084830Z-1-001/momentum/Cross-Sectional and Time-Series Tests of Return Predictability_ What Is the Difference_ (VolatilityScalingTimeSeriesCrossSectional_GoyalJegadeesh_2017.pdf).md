# Cross-Sectional and Time-Series Tests of Return Predictability: What Is the Difference?

**Amit Goyal and Narasimhan Jegadeesh.** *Review of Financial Studies* 31(5), 2018, 1784–1824; advance publication November 16, 2017. DOI: 10.1093/rfs/hhx131. Source: [VolatilityScalingTimeSeriesCrossSectional_GoyalJegadeesh_2017.pdf](../../Finance/VolatilityScalingTimeSeriesCrossSectional_GoyalJegadeesh_2017.pdf). The complete 41-page published article, including its printed standard-error appendix, is covered. A separate Internet Appendix is referenced but is absent from the local library and was not retrievable from the publisher during this review. Its findings below are identified as reports in the main article, not independently inspected supplementary tables.

## Why this matters

Comparisons of time-series momentum and cross-sectional momentum often change several things simultaneously: the rule for classifying winners and losers, the amount of gross exposure, the net investment in risky assets, and the asset-class composition. A positive intercept in a regression of one strategy on the other can therefore reflect market exposure or leverage rather than a new source of asset-selection skill.

The paper's main contribution is to make these differences explicit and construct a comparison portfolio. It adds to a dollar-neutral cross-sectional strategy the same time-varying net market investment taken by the time-series strategy. For individual U.S. stocks, much of the apparent difference then disappears at conventional momentum horizons. For international futures, inverse-volatility scaling changes portfolio composition sharply, especially by increasing bond exposure. Equally scaled cross-sectional strategies earn larger average returns in important comparisons, but time-series strategies can still have higher Sharpe ratios and smaller drawdowns.

The useful research lesson is consequently about attribution and experimental design, not that one signal is always better. Match the intended exposure constraints, report market timing separately from asset selection, and distinguish expected-return comparisons from stand-alone risk-adjusted attractiveness. These controls are essential before claiming that a new factor subsumes an established one.

## Strategies and exact normalizations

Let $x_{i,t-1}^{(J)}$ be asset $i$'s cumulative excess return over a $J$-month ranking window ending before month $t$, and let $r_{i,t}$ be its subsequent monthly excess return. Define $\bar x_{t-1}=N^{-1}\sum_i x_{i,t-1}$ and $\bar r_t=N^{-1}\sum_i r_{i,t}$ over the eligible universe. The paper denotes ranking and holding windows by $J\times K$.

For the basic cross-sectional strategy, form $L_C=\{i:x_i\ge\bar x\}$ and $S_C=\{i:x_i<\bar x\}$. Its weights are

$$
w^C_{i,t-1}=\begin{cases}1/N_C^+,&i\in L_C,\\-1/N_C^-,&i\in S_C.\end{cases}
$$

Thus each side has one unit of notional, gross exposure is two, and net risky-asset exposure is zero. Classification is relative to the cross-sectional *mean*, not median or a top/bottom decile cutoff. Equal numbers on the two sides are neither required nor generally observed. Because a common risk-free return cancels from cross-sectional comparisons, ranking raw versus excess returns does not change these relative classifications when the same risk-free benchmark applies.

For the basic time-series strategy, $s_i=1$ if $x_i\ge0$ and $s_i=-1$ otherwise, with

$$
w^T_{i,t-1}=\frac{2}{N}s_i,\qquad
R^T_t=\sum_iw^T_{i,t-1}r_{i,t}.
$$

The factor two makes gross exposure equal to the cross-sectional strategy's two units. It does *not* force each TS side to have one unit. If 60 of 100 assets are positive, the strategy is 1.2 units long and 0.8 short. Excess-return accounting implicitly finances a net long risky position at the risk-free rate and invests short proceeds at that rate. “Net long” refers to risky exposure, not a failure to account for financing.

Let $n_t=\sum_iw^T_{i,t-1}$ be the TS net exposure known at formation. The paper's time-varying market position is

$$
R^{TVM}_t=n_t\bar r_t,
\qquad
R^{C+TVM}_t=R^C_t+R^{TVM}_t.
$$

The equal-weighted market uses the same eligible assets as the strategy. Eligibility can depend on ranking-window length, so its historical average return need not be identical for every $J$. This adjustment matches TS net exposure; it does not necessarily match every factor loading, risk measure, or the resulting gross exposure after positions are combined. Those residual distinctions matter when interpreting the adjusted portfolio.

The return difference $R^T-R^{C+TVM}$ is generally nonzero for the sign-based strategies. The paper's exact equivalence result applies to a different, linear-weight construction discussed below. Confusing empirical similarity of two nonlinear sort strategies with an algebraic identity would overstate the result.

## U.S. equity design

The stock sample is CRSP common stocks with share codes 10 or 11, from 1946 through 2013. This excludes ADRs, units, trust components, closed-end funds, preferred shares, and REITs under the stated share-code screen. Microcaps are removed: a stock must exceed the twentieth percentile of NYSE market capitalization at the end of its ranking period. The screen is contemporaneous, not a selection based on later survival or final sample size.

The ranking and holding grids are 1, 3, 6, 12, 36, and 60 months. Holding periods beyond one month use overlapping portfolios, following the conventional monthly vintage approach: form a new portfolio each month and average returns from the active holding vintages. The baseline uses the complete prior ranking window rather than stating a skipped most-recent month. A skipped month would define a different experiment, especially for the one-month reversal results.

The main text does not fully document delisting-return treatment, historical CRSP corrections, missing-data handling within a holding vintage, or whether equal weights are restored within each holding cohort versus allowed to drift. It does require sufficient past return data for the ranking horizon. Reproducing exact results requires resolving these implementation details and any pre-1946 history used to initialize long ranking windows. They should not be silently assigned modern defaults.

The reported returns are annualized percentages from monthly strategy returns. The tables are gross strategy comparisons: no bid–ask spreads, commissions, borrow fees, market impact, or funding asymmetry are deducted. A two-unit gross strategy return should not be confused with a return on a fully invested long-only fund or with net return on a specified margin account.

Table 1 demonstrates the apparent paradox. The 1×1 TS strategy earns 4.03% annually ($t=1.90$), while CS earns −5.09% ($t=-5.03$). At 6×6, TS earns 5.79% ($t=2.68$) and CS 3.90% ($t=3.48$). At 60×60, TS earns 7.71% ($t=3.61$) and CS −2.00% ($t=-3.40$). The negative CS values at short and long horizons mean that reversing its positions would exploit return reversal; they do not mean those horizons contain no predictability.

Cross-alpha regressions amplify the apparent distinction. For 1×1, regressing TS on CS yields an annualized intercept of 10.78%, while regressing CS on TS yields −6.31%. At 60×60 the analogous intercepts are 10.86% and −2.93%. These are regressions of one excess-return strategy on another with different net risky exposures. They do not, by themselves, establish economic spanning or a separate behavioral phenomenon.

## Net-exposure adjustment and equity results

Table 3 supplies the key comparison:

| Strategy | TS | CS | CS plus TVM | TS minus adjusted CS | $t$ statistic of final difference |
|---|---:|---:|---:|---:|---:|
| 1×1 | 4.03% | −5.09% | 2.85% | 1.18% | 2.57 |
| 6×6 | 5.79% | 3.90% | 5.75% | 0.03% | 0.07 |
| 12×12 | 3.45% | 1.72% | 2.88% | 0.57% | 1.09 |
| 60×60 | 7.71% | −2.00% | 7.20% | 0.51% | 0.94 |
| 12×1 | 9.25% | 4.98% | 9.42% | −0.17% | −0.27 |

The raw TS–CS gap at 1×1 is 9.12 percentage points; exposure matching reduces it to 1.18. At 60×60 the raw gap is 9.71 points, reduced to 0.51. At intermediate momentum horizons, TS and adjusted CS perform similarly. The 1×1 and 3×1 differences remain statistically significant in the raw-return comparisons, consistent with CS more directly identifying short-term reversal when its sign is reversed.

Average TS long/short notionals increase in imbalance with ranking length. For 1×1 they are approximately 1.06/0.94, for 12×1 1.24/0.76, and for 60×60 1.50/0.50. Figure 1 plots net exposure over time and shows that the long-horizon strategy is rarely net short. In a sample with a positive equity premium, this mechanical long bias can generate positive average returns even when relative winners subsequently underperform relative losers.

CAPM and Fama–French three-factor alphas are also reported. For equal ranking/holding periods, three-factor alphas of TS minus adjusted CS are insignificant at 3×3, 6×6, and 12×12, but positive at 36×36 and 60×60. At 6×6 the difference is −0.21% ($t=-0.42$); at 60×60 it is 1.01% ($t=2.75$). Thus the most precise statement is similarity at ordinary momentum horizons, not equality at every horizon and under every risk adjustment.

Liquidity diagnostics use NYSE-decile ranks of size, share turnover, daily volatility, and Amihud illiquidity, measured at formation or during its last month. There are hundreds of securities on each side. For 6×6, average TS long/short counts are 878/623 versus CS 653/849. Broad liquidity characteristics are similar, although long-horizon TS short portfolios are somewhat less liquid. Monthly turnover, defined as the sum of absolute changes in stock weights across both sides, is 195% versus 207% at 1×1, 69% versus 79% at 6×6, and 20% versus 28% at 60×60. These are turnover measurements, not modeled cost savings.

Risk statistics qualify the return comparison. At 6×6, TS, CS, and adjusted CS annualized standard deviations are 17.81%, 9.24%, and 21.04%; Sharpe ratios are 0.32, 0.42, and 0.27; maximum drawdowns are 0.57, 0.37, and 0.69. At reversal horizons, Table 6 computes CS drawdowns after reversing the strategy's sign, while other moments retain the original sign convention. The negative displayed CS Sharpe ratios therefore should not be paired uncritically with the sign-reversed drawdowns as if they described one unchanged portfolio.

## Decomposing market exposure into premium and timing

The sample mean of the market overlay admits the elementary decomposition

$$
\overline{n r_M}=\bar n\,\bar r_M+\widehat{\operatorname{Cov}}_T(n,r_M),
$$

where the covariance uses divisor $T$ for this exact identity. The first term is the average risky allocation times the average market premium; the second captures whether exposure is high before high realized returns. The paper labels them risk premium and market timing respectively. An unbiased sample covariance with divisor $T-1$ needs a factor $(T-1)/T$ in the identity.

For U.S. 1×1, Table 7's 7.94% TVM return consists of 1.09% from average exposure and 6.85% from timing. The net exposure correlates 92% with the preceding market return, while the equal-weighted market's first-order return autocorrelation is 14%. Thus the signal can obtain aggregate-market continuation while CS reveals individual-stock reversal. These are different return components, not a contradiction.

For 60×60, TVM earns 9.20%, with a 9.68% premium contribution and a −0.48% timing contribution. Long-horizon profits are largely the reward to persistent net long exposure. At 12×1, TVM earns 4.44%, split 4.33%/0.11%; at 6×6 it earns 1.86%, split 3.22%/−1.37%, up to rounding. Market timing is not uniformly beneficial just because the overall TS strategy has positive returns.

The printed appendix gives formulas for standard errors of a product of sample means and a sample covariance, substituting $X_t=n_t$ and $Y_t=r_{M,t}$. Its covariance formula contains the central cross fourth moment $d_{XY}=E[(X-\mu_X)^2(Y-\mu_Y)^2]$. Its displayed product-of-means formula is not a general finite-sample identity for arbitrary random variables: higher mixed moments and assumptions about serial dependence matter. No HAC treatment for overlapping portfolios is specified there.

A modern robustness check, distinguished from the published procedure, would estimate long-run covariance for the vector $(n_t,r_{M,t},n_tr_{M,t})$ and use the delta method. The gradients for the premium and timing components are $(\mu_Y,\mu_X,0)$ and $(-\mu_Y,-\mu_X,1)$. This directly accounts for dependence if the long-run covariance estimator is appropriate. The source does not report the bandwidth or block-bootstrap choices needed for such a check, so its table $t$ statistics should be described as reported rather than independently validated inference under arbitrary dependence.

## International futures data and volatility scaling

The second sample comprises daily settlement prices for 55 futures markets from Commodity Systems, Inc., 1985–2013, spanning equity indexes, bonds, currencies, and commodities. The contracts correspond to the Kim–Tse–Wald sample cited by the authors. The nearest contract is used until the first trading day of its maturity month; the second-nearest is used within the delivery month. Daily percentage excess returns are compounded into monthly returns. The main article refers readers elsewhere for the full contract list, so the exact instrument histories, currency conventions, and roll-return implementation are not completely self-contained here.

The international comparison uses 1-, 3-, 12-, and 60-month ranking periods and a one-month hold. Unscaled strategies use the same normalizations as above. Scaled strategies apply $a_{i,t-1}=0.40/\widehat\sigma_{i,t-1}$, where volatility is annualized from daily exponentially weighted squared deviations:

$$
\widehat\sigma_{i,t-1}^2
=261\sum_{s=0}^{\infty}(1-\delta)\delta^s
(r_{i,t-1-s}-\overline r^{EW}_{i,t-1})^2,
\qquad \frac{\delta}{1-\delta}=60.
$$

Thus $\delta=60/61$. The exponentially weighted mean uses the same weights. Indexing inside this formula is daily, even though the portfolio rebalance is monthly. The source does not give the finite-history truncation, initialization, or a volatility floor; these matter for newly listed or extremely low-volatility contracts.

The scaled TS portfolio is

$$
w^{T,s}_{i,t-1}=\frac1N s_i a_i.
$$

There is no extra factor two here. Gross exposure is $G_t=N^{-1}\sum_i a_i$, while net exposure is $n_t^s=N^{-1}\sum_i s_ia_i$. Define positive long and short magnitudes $L_t=N^{-1}\sum_{s_i=1}a_i$ and $S_t=N^{-1}\sum_{s_i=-1}a_i$; then $G_t=L_t+S_t$ and $n_t^s=L_t-S_t$. The 40% number targets each contract's standalone scaled annualized volatility before aggregation; it is not the portfolio's achieved volatility target.

The scaled CS comparator retains the original relative-return classification, weights assets inversely by volatility within each side, and gives each side gross notional $G_t/2$:

$$
w^{C,s}_{i,t-1}=\begin{cases}
\dfrac{G_t}{2}\dfrac{a_i}{\sum_{j\in L_C}a_j},&i\in L_C,\\
-\dfrac{G_t}{2}\dfrac{a_i}{\sum_{j\in S_C}a_j},&i\in S_C.
\end{cases}
$$

Hence scaled TS and scaled CS have identical total active notional at each date, but scaled CS remains dollar neutral. This comparison changes position sizing, not the ranking signal to volatility-adjusted returns. Normalizing the ranking returns by volatility would be a separate strategy.

Finally, the market overlay uses the inverse-volatility-weighted index

$$
r_{M,t}^s=\frac{\sum_i a_ir_{i,t}}{\sum_i a_i},
\qquad R_t^{C+TVM,s}=R_t^{C,s}+n_t^sr_{M,t}^s.
$$

This matches scaled TS net notional in the corresponding scaled asset universe. It does not equalize realized volatility, bond duration, or marginal risk contributions. In particular, equalizing gross notional is not the same as equalizing total risk.

## International results and the bond-composition mechanism

For the pooled 12×1 experiment, Table 9 reports:

| Construction | TS | CS | CS plus TVM | TS minus adjusted CS |
|---|---:|---:|---:|---:|
| Unscaled | 10.23% | 9.86% | 12.60% | −2.37% ($t=-1.82$) |
| Scaled | 14.75% | 21.55% | 26.13% | −11.38% ($t=-3.04$) |

The scaled TS portfolio averages 3.28 units long and 1.73 short, about five units gross and 1.55 net long. Comparing it directly with the unscaled CS strategy's one-unit long and one-unit short positions confounds signal with exposure scale. Matching gross notional reverses the simple average-return ranking in this important case.

Bond exposure explains part of the composition difference. For scaled 12×1, TS is 2.22 units long and 0.97 short in bonds, whereas CS is 0.78 long and 1.37 short. Bonds have positive excess returns more frequently and substantially lower volatility than the other asset classes in this historical sample. The absolute zero threshold puts them on the long side often, and inverse volatility magnifies the position. Table 8 gives annualized equal-weighted asset-class mean/standard-deviation pairs of 6.32%/16.14% for equities, 3.12%/4.48% for bonds, 7.04%/13.54% for commodities, and 3.19%/8.34% for currencies.

The composition effect should not be interpreted as proof that bonds were overpriced or that positive expected returns are a defect in a trading strategy. It shows that a nominal “momentum comparison” also compares asset allocation. An investor might intentionally prefer a bond-heavy allocation, but then should attribute its behavior to that choice rather than exclusively to superior trend identification.

Risk-adjusted return regressions use the U.S. market, SMB, HML, UMD, Barclays Global Aggregate Bond, and S&P GSCI commodity factors. For scaled 12×1, annualized alphas are 10.70% for TS, 16.79% for CS, and 18.32% for adjusted CS. The adjusted-CS-minus-TS alpha is 7.62 percentage points, with $t=2.14$. The source additionally reports, without tabulating, a within-asset-class demeaning adjustment that gives qualitatively similar conclusions. That robustness check is a reported finding, not a result reconstructed from data here.

The average-return advantage is not a universal stand-alone preference. For scaled 12×1, Table 11 reports standard deviations of 11.97%, 26.14%, and 28.18% for TS, CS, and adjusted CS; Sharpe ratios 1.23, 0.82, and 0.93; drawdowns 0.17, 0.53, and 0.55. TS has the highest Sharpe ratio and smallest drawdown in this comparison. Figure 4's rolling ten-year Sharpe ratios suggest its advantage was especially pronounced early in the sample and became smaller later. A statement that CS “outperforms” needs to specify whether it refers to average return, a factor alpha, or a risk objective.

The within-class experiments are also informative. For equities, currencies, and commodities, TS and adjusted CS are generally not statistically distinguishable. Bonds show larger differences. At 12×1 within bonds, scaled TS earns 18.18% and adjusted CS 26.26%, but the difference has $t=-1.42$ for TS minus adjusted CS and is not conventionally significant. At 60×1 the corresponding difference is −11.75% with $t=-2.04$. Thus the article's broad prose about bond superiority is stronger than some individual-horizon estimates.

For pooled scaled assets, Table 13 attributes the 12×1 overlay's 4.58% return to 4.79% from average allocation and −0.21% from market timing. The timing $t$ statistic is −0.19. This differs from the strong short-horizon equity timing component. Within currencies and commodities some shorter-horizon timing estimates are significant, but the table does not support uniformly significant timing at every horizon, construction, and asset class.

## Exact result for linear return weights

The Lo–MacKinlay-style comparison weights assets by return magnitude rather than merely its sign:

$$
w_{i,t-1}^{T,LM}=\frac{x_{i,t-1}}{N},\qquad
w_{i,t-1}^{C,LM}=\frac{x_{i,t-1}-\bar x_{t-1}}{N}.
$$

For every asset, the weight difference is the same number, $\bar x_{t-1}/N$. Consequently,

$$
R_t^{T,LM}-R_t^{C,LM}
=\bar x_{t-1}\bar r_t
=R_t^{TVM,LM}.
$$

This is an exact pathwise identity with a common universe, not an approximate empirical relation or an independence assumption. It explains why Table 14 shows identical TS and adjusted-CS returns. Differences in these linear-weight strategies reveal the behavior of the aggregate equal-weighted index and cannot by themselves identify a distinct source of relative asset-selection performance.

The scale of LM strategy positions is determined by the magnitude and units of past returns, so their return levels should not be directly compared with the fixed-two-unit sign strategies. This is another reason to keep portfolio construction explicit when interpreting algebraic decompositions as evidence about a practical strategy.

## Source inconsistencies and reproducibility limits

The numerical tables contain several internal presentation problems. The introduction quotes 60×60 equity returns of 7.50% and −2.08%, while Tables 1 and 3 show 7.71% and −2.00%; this note uses the tables. A sentence associates 9.25% with 6×1, but Table 1 assigns it to 12×1. In Table 11, the scaled 3×1 mean row repeats its median values and disagrees with Table 9; the unscaled 60×1 mean row repeats skewness values and is inconsistent with the reported Sharpe ratios. Use Table 9 for those means, and do not silently combine the erroneous rows with other moments.

Table 8's caption simultaneously calls figures annualized and “percent per month”; the surrounding discussion and magnitudes support annualized percentages for means and standard deviations. The prose also attributes certain serial-correlation values to equities that the table assigns to bonds. These are table/text discrepancies, not fresh estimates produced in this note. The central 12×1 rows emphasized above are consistent across the main tables.

The article reports $t$ statistics but does not fully specify serial-correlation adjustments for all overlapping holding-period portfolios. The printed appendix's formulas do not settle that issue. The separate Internet Appendix contains decile comparisons and regressions involving dividend-price ratio, default spread, term spread, and three-month T-bill yields. The main text says these variables explain little of TVM profitability, but the missing supplement prevents checking its exact specifications and numbers here.

For a reimplementation, the core objects are sufficiently explicit to rebuild the strategy families and decompositions. Exact numerical replication still requires the source datasets, contract list and roll details, delisting and cohort-rebalancing conventions, EWMA initialization, supplementary tests, and complete inference choices. None of these omissions should be repaired with invented claims about the original implementation.

The paper's durable implication is that a strategy threshold is not an economic explanation by itself. Before introducing a TS momentum factor or claiming it subsumes CS momentum, identify the market overlay and exposure scaling already present. At the same time, a useful decomposition does not prove that the overlay is redundant in every pricing model or investor portfolio: time-varying exposures and aggregate timing may matter independently. The empirical evidence here is strongest for matching constructions and attributing differences, with the risk/return tradeoffs reported alongside the mean-return comparisons.
