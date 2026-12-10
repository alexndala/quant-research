# Can Hedge-Fund Returns Be Replicated? The Linear Case

**Authors:** Jasmina Hasanhodzic and Andrew W. Lo. **Publication:** *Journal of Investment Management* 5(2), second quarter 2007, 5–45. **Source:** [original PDF](<../../Finance/HedgeFunds_Lo_2007a.pdf>), 41 pages. Page references below use journal pages; PDF page numbers are four lower. This note summarizes the supplied published version, not the separately cited 2006 working-paper draft.

## Why this matters

Some returns sold as hedge-fund performance compensate for systematic exposures that can be taken through simpler instruments. The economically relevant question is how much of a fund's expected return, volatility, liquidity profile, and diversification benefit can be obtained from a transparent factor portfolio. A clone need not reconstruct individual trades to provide a useful alternative exposure.

This paper fits broad risk factors to individual funds and constructs five-factor portfolios with volatility scaled toward the corresponding fund. It distinguishes a retrospective fixed-weight clone from a 24-month rolling clone. Some styles are partly replicable, especially global macro and managed futures in the reported tests; emerging markets, event driven, and fixed-income arbitrage are much harder to match. Much of the attractive fixed-weight evidence weakens in the rolling experiment.

The study's strongest contribution is a simple, implementable statistical baseline for separating transferable exposures from omitted components. It does not demonstrate exact return replication, genuinely net-of-all-cost clone performance, or a survivor-free real-time hedge-fund replacement strategy.

## Two examples define the limits of replication

Section 2 contrasts two simulated funds. Capital Decimation Partners sells S&P 500 puts approximately 7% out of the money with maturities up to three months. Its 1992–1999 simulated annualized arithmetic mean is about 43.1%, annualized volatility about 20%, and reported reward-to-volatility ratio 2.15. Only six of 96 months are negative, but August and September 1998 lose 18.3% and 16.2%. The attractive average compensates for selling downside insurance; it need not be evidence of unique forecasting skill. The example uses an initial \$10 million and a stated collateral fraction of 66% of the assumed margin requirement. It illustrates a replicable nonlinear risk exposure, not a payoff that the paper's eventual five linear factors fully reproduce.

Capital Multiplication Partners instead selects the better of the S&P 500 and Treasury bills each month with perfect foresight. Its return is $\max(R_{M,t},R_{f,t})$, an intentionally unattainable timing rule. Regressing it on the stock market gives R-squared about 70.3%, yet the fixed linear clone has average monthly return about 0.7% versus 2.6% for the perfect timer. The regression slope is approximately 0.5476 and its intercept 0.0206 monthly. A substantial R-squared can coexist with missing most of the payoff's economically important asymmetry and mean.

These examples motivate evaluating means, tail shape, serial dependence, financing, and benchmark correlations alongside fit. They do not imply that the same five-factor model prices every relevant tail or liquidity premium.

## Dataset and sample selection

The main sample is February 1986–September 2005, chosen to match availability of all factors. The authors use the **TASS Live** database as of the endpoint, excluding Graveyard funds. The final sample contains 1,610 funds satisfying these filters: monthly US-dollar returns, returns reported net of fees, actual reported assets under management rather than missing or estimated AUM, and at least 36 monthly return observations.

| TASS style | Funds |
|---|---:|
| Convertible arbitrage | 82 |
| Dedicated short bias | 10 |
| Emerging markets | 102 |
| Equity market neutral | 83 |
| Event driven | 169 |
| Fixed-income arbitrage | 62 |
| Global macro | 54 |
| Long/short equity hedge | 520 |
| Managed futures | 114 |
| Multi-strategy | 59 |
| Fund of funds | 355 |

Returns include reinvested distributions and are net of management fees, incentive fees, and other fund expenses under TASS's NAV-return definition. Histories differ by fund, and inclusion in the final Live sample uses endpoint information. Database participation is voluntary, historical returns can be backfilled, and reporting can lag. The study acknowledges survivorship, backfill, and selection concerns but does not correct them comprehensively.

The authors hope these biases affect funds and matching clones similarly, leaving relative comparisons informative. That is a hypothesis, not a demonstrated cancellation: selection on a fund's residual performance or reporting smoothness can affect the clone comparison differently from selection on factor returns. A rolling fit avoids using future observations in coefficient estimation, but it does not remove the final-sample survival screen or backfilled data.

Main statistics are averages across individual funds, not AUM-weighted industry results. The separate equal-weight portfolio tests aggregate available fund returns by calendar date and must not be confused with cross-sectional averages of each fund's lifetime statistics.

## Six-factor attribution model

For each fund, estimate an unrestricted OLS regression with an intercept:

$
R_{it}=\alpha_i+\beta_i'f_t+\epsilon_{it}.
$

The six contemporaneous monthly factors are:

1. USD: US Dollar Index return.
2. BOND: Lehman Corporate AA Intermediate Bond Index return.
3. CREDIT: return difference between the Lehman BAA corporate bond index and Treasury index; table captions specify the long credit/long Treasury series.
4. SP500: S&P 500 total return.
5. CMDTY: Goldman Sachs Commodity Index total return.
6. DVIX: change in the end-of-month CBOE VIX level.

CREDIT is a bond-return spread, not the level or change of a BAA–Treasury yield spread. DVIX is an index-level difference, not a return earned from buying VIX. Substituting either definition changes the regression and units. A one-unit beta on a percentage-point VIX change also differs numerically from one using decimal VIX levels; preserve the source's data convention.

The factor model provides

$
E[R_i]=\alpha_i+\beta_i'E[f],\qquad
\operatorname{Var}(R_i)=\beta_i'\Sigma_f\beta_i+\sigma_{\epsilon,i}^2.
$

The covariance term includes **twice** each unique pairwise factor covariance in a scalar expansion. It cannot be omitted or assigned to one factor without an allocation convention. Residual orthogonality here is the OLS/model orthogonality to contemporaneous factors, not evidence that the residual is riskless, independent over time, or managerial skill.

The paper calls the intercept manager-specific alpha while explicitly allowing omitted factors to generate it. Its causal meaning is limited by the six-factor specification, reporting effects, and selection. Mean stock beta is approximately −0.88 for dedicated short bias, 0.05 for equity market neutral, and 0.38 for long/short equity. Mean **adjusted** R-squared ranges from 10.4% for equity market neutral to 40.4% for dedicated short bias. Low adjusted fit is not automatically high skill, and high fit is not sufficient for successful cloning.

## Expected-return contribution: compute averages correctly

For each fund, the OLS intercept identity implies a sample decomposition

$
\bar R_i=\hat\alpha_i+\sum_k\hat\beta_{ik}\bar f_{ik},
$

using factor averages over that fund's actual estimation dates. Table 6 divides each component by the fund's own sample mean, then averages the **percentages** across funds within a category. For factor $k$, the reported quantity is an average of $\hat\beta_{ik}\bar f_{ik}/\bar R_i$, not a ratio of category-average component to category-average return.

This distinction explains otherwise puzzling numbers. Convertible-arbitrage average alpha is positive in the level regressions, yet its average alpha percentage contribution is −33.3%. Its mean percentages include USD 67.1%, bonds 34.9%, credit 27.1%, commodities 31.8%, stocks −19.3%, and DVIX −8.4%. For dedicated short bias, alpha contributes 225.6% while the stock component contributes −108.2%. A near-zero or negative denominator can dominate these ratio averages.

Across all 1,610 funds, the average alpha percentage is 61.0%, leaving about 39% assigned to the six factors in this averaging convention. That does not mean 39% of every fund's return, or exactly 39% of an investable industry's average dollar profit, is replicable. It also differs from explained variance. Equity-market-neutral alpha contributes about 80.8% by the same ratio calculation; global macro about 48.6%; managed futures −27.5%. These are descriptive historical attribution statistics with unstable-denominator risk.

## Clone estimation differs from attribution

The actual clones omit DVIX because direct liquid volatility implementation was not sufficiently developed over the sample. They use the other five factors, remove the intercept, and constrain the weights to sum to one:

$
\hat\beta_i^c=\arg\min_\beta\sum_{t\in\mathcal T_i}(R_{it}-F_t'\beta)^2
\quad\text{subject to}\quad\mathbf1'\beta=1.
$

Negative coefficients are allowed. This is not a long-only Sharpe-style regression, nor is it simply deleting the estimated alpha from the unrestricted six-factor fit. Omitting the intercept forces the five factor means to help fit the fund mean; the sum restriction changes the fitted exposures further.

For a full-rank factor design $F$, let $A=F'F$ and $\hat\beta^{OLS}=A^{-1}F'R_i$. The constrained solution can be computed as

$
\hat\beta_i^c=\hat\beta^{OLS}
-A^{-1}\mathbf1\frac{\mathbf1'\hat\beta^{OLS}-1}{\mathbf1'A^{-1}\mathbf1}.
$

A constrained least-squares or KKT solve avoids explicit inversion. This formula restates the paper's optimization for implementation; the source does not specify its numerical solver, singularity handling, or regularization. Adding ridge penalties, weight bounds, or factor selection would change its experiment.

The preliminary clone series is $R^*_{it}=F_t'\hat\beta_i^c$. It is then volatility matched:

$
\gamma_i=\frac{s(R_i)}{s(R_i^*)},\qquad
\widetilde R_{it}=\gamma_iR^*_{it}.
$

Use the ratio of **standard deviations**, equivalently the square root of the variance ratio, with sample variances calculated over matching observations. A zero or nearly zero fitted variance makes scaling undefined or unstable; the source supplies no explicit cap or fallback rule.

### Fixed-weight experiment

Both coefficients and volatility scale are estimated over the fund's complete available history and applied retrospectively to that history. It is therefore an in-sample attainable-fit comparison with look-ahead. Fixed weights still require rebalancing as market values change and rolling futures/forward contracts; the authors explicitly replace an earlier “buy-and-hold” label for that reason.

Volatility matching makes each fixed clone's sample volatility equal to its own fund by construction. The equality is not an independent empirical success. It does not make the equal-weight portfolio of all clones have the same volatility as the corresponding portfolio of funds because their covariance structures differ.

### Rolling experiment

For each fund and evaluation month $t$, estimate the same no-intercept constrained model using 24 prior valid monthly observations, nominally $t-24$ through $t-1$. If missing observations occur, extend backward until 24 observations are obtained. Estimate the scale from that same calibration window, then apply the exposures to factors at $t$:

$
R^*_{it}=F_t'\hat\beta_{it}^c,\qquad
\widetilde R_{it}=\gamma_{it}F_t'\hat\beta_{it}^c.
$

For a consistent within-window scale calculation, use historical factor observations multiplied by the **current window's fitted coefficients**. Do not substitute previously generated out-of-sample clone returns with different historical coefficients; the first calibration window would not even have that complete series. This follows the source's stated within-window estimation logic.

The first 24 observations of each fund are excluded from rolling performance evaluation, and each clone is compared with the matching fund over the same resulting dates. Thus fixed and rolling fund benchmark means differ. The source chooses 24 months as a compromise and does not search other windows to reduce specification backtest bias. Monthly re-estimation adds turnover and substantial estimation error with five factors but only 24 observations.

A reported prior-month NAV may arrive after the next month has begun. The paper does not implement a fund-specific publication-delay calendar. Exact investment-time information therefore remains a practical gap even in the rolling experiment.

## Financing and the meaning of leverage

After scaling, net factor weights sum to $\gamma$, not one. The paper introduces a residual borrowing/lending position $\delta=1-\gamma$:

$
\widetilde R_{it}=\gamma\hat\beta_i^{c\prime}F_t+(1-\gamma)R_{l,t}.
$

It does not assume a particular borrowing/lending rate or include a complete financing charge in the main performance calculations. It notes that futures and forwards permit exposure through collateral and embedded leverage. That observation is not evidence that funding, collateral remuneration, margin liquidity, spreads, rolls, or credit constraints are costless.

Moreover, $\gamma$ is not gross leverage. Gross factor notional is $\gamma\sum_k|\hat\beta_k^c|$, which can exceed $\gamma$ substantially when weights have opposite signs. A credit-return spread is already a long–short exposure, and dollar-index or bond-index returns require an actual instrument mapping. A statistical sum-to-one restriction alone does not specify all cash, hedge-leg, and margin accounting.

Table 8 reports fixed scales with median 1.81, mean 2.05, and maximum 18.35. For rolling clones the cross-sectional average of each clone's time-series-mean scale is 1.62, with cross-sectional standard deviation 0.46. Mean scales by style range approximately 1.38 for funds of funds to 1.97 for managed futures. These figures describe the scaling exercise; they are not a capacity study or proof that all stress-margin requirements could be met.

## Performance measures and comparison conventions

Footnote 2 defines the paper's annual “Sharpe ratio” as $\sqrt{12}\,\bar R/s(R)$ using **total returns**, without subtracting a risk-free return. It is a zero-cash-benchmark reward-to-volatility ratio. Replacing it with the conventional excess-return Sharpe will not reproduce the tables. Annualized arithmetic mean and annual compound growth are also separate statistics; do not interchange them.

Positive serial dependence makes simple square-root-of-time volatility scaling an imperfect estimate of long-horizon risk. This particularly affects smooth fund NAV series. Lower clone autocorrelation is informative, but can reflect marking conventions and omitted smoothing as well as better trading liquidity.

The paper reports both cross-sectional averages of individual statistics and statistics of equal-weight portfolios. The mean of individual reward-to-volatility ratios is not category mean return divided by category mean volatility. Likewise, differing fund start dates explain why an equal-weight calendar portfolio's mean need not equal the average of individual lifetime means.

## Individual-fund comparisons: fixed versus rolling

Table 7 gives the following annualized arithmetic means, in percent. Rolling fund columns use the corresponding post-calibration evaluation histories.

| Style | Fixed-history funds | Fixed clones | Rolling-history funds | Rolling clones |
|---|---:|---:|---:|---:|
| Convertible arbitrage | 8.41 | 7.40 | 4.04 | 2.78 |
| Emerging markets | 20.41 | 14.77 | 21.12 | 5.17 |
| Equity market neutral | 8.09 | 10.00 | 5.71 | 4.43 |
| Event driven | 13.03 | 9.84 | 11.65 | 6.96 |
| Fixed-income arbitrage | 9.50 | 8.35 | 7.80 | 4.47 |
| Global macro | 11.38 | 15.54 | 9.01 | 12.97 |
| Long/short equity | 14.59 | 13.12 | 11.90 | 9.08 |
| Managed futures | 13.64 | 27.97 | 11.84 | 19.24 |
| Multi-strategy | 10.79 | 10.32 | 8.97 | 5.33 |
| Fund of funds | 8.25 | 9.29 | 7.34 | 5.67 |

Dedicated short bias illustrates outlier sensitivity. Fixed clone mean is 6.70% versus funds' 5.98%, but removing fund 33735 leaves clone mean 3.61% versus funds' 4.92%. That fund has a small positive stock beta despite its category; volatility normalization magnifies the positive clone mean. Rolling dedicated-short means are 6.83% for clones and 2.58% for funds, with substantial dispersion and only ten funds.

For all non-fund-of-funds observations, fixed clone/fund mean returns are nearly identical, 13.27% and 13.29%. Rolling values are 8.42% versus 11.15%, while annualized volatilities average 14.20% versus 12.38%. Corresponding average reward-to-volatility ratios are 0.79 versus 1.38. Thus rolling normalization does not ensure full-history volatility matching or preserve the fixed model's apparently close mean performance.

Managed-futures clone superiority is especially dispersed: fixed-clone annual means have cross-sectional standard deviation 16.32%, compared with 9.35% for funds. The paper cautions that mean gaps need not be significant. Cross-sectional dispersion alone is not a full paired significance test accounting for common factor returns and unequal histories; the study does not supply all such uncertainty calculations.

## Aggregated portfolios and diversification

Tables 9–10 combine the individual clones into equal-weight calendar portfolios. Over the fixed-history experiment, the all-funds clone portfolio has annualized mean 20.44%, volatility 10.23%, and reward-to-volatility ratio 2.00; the fund portfolio has 14.76%, 9.06%, and 1.63. Their annual compound growth rates are 21.85% and 15.34%, respectively. These retrospective clone returns incorporate full-history fitted weights and scales.

For the rolling experiment, clone mean is 12.69%, volatility 10.60%, and ratio 1.20, compared with funds' 13.71%, 8.51%, and 1.61. Annual compound growth is 12.83% versus 14.21%. This is a more modest and practically relevant outcome than the fixed-history aggregate superiority.

Style-specific portfolio results also differ from individual averages. Rolling equity-market-neutral clone and fund portfolios have ratios 1.42 and 1.04; global macro 1.48 and 1.39; funds of funds 1.68 and 1.61. Rolling managed-futures ratios are 0.78 and 0.82 despite a higher average individual clone ratio. Covariance and averaging matter.

Correlation preservation is partial. Across 28 benchmark indexes, the all-funds fixed clone agrees in correlation sign 86% of the time, with mean absolute difference 19 percentage points. Rolling clones agree 93% of the time, with a 12-point mean absolute difference. Those are comparisons with external benchmark correlations, not direct fund–clone correlations or tail-dependence measures.

Examples reveal meaningful changes: the fixed all-funds portfolio's S&P 500 correlation is 44% for funds and 69% for clones. The fixed equity-market-neutral portfolio's bond-factor correlation rises from 11% to 67%. A clone can share broad directional exposures while providing quite different portfolio diversification in specific states. Correlations with the corresponding hedge-fund style indexes are generally lower for clones.

## Liquidity, tail risk, and omitted compensation

Average individual convertible-arbitrage first autocorrelation is 42.2% for funds and 10.7% for fixed clones; rolling matched values are 42.3% and 6.4%. For funds of funds, fixed values are 23.2% and −0.1%; rolling values 22.6% and 0.0%. Clones usually have much less serial dependence, though managed futures is already low in both cases.

Ljung–Box tests use 12 autocorrelations for fixed histories and six for the shorter rolling samples. Their statistic is

$
Q=T(T+2)\sum_{k=1}^{m}\frac{\hat\rho_k^2}{T-k},
$

with the usual asymptotic chi-squared reference under no autocorrelation. Average p-values summarize heterogeneous individual tests; they are not one joint population test. Significance also does not uniquely identify liquidation costs.

The fixed-income-arbitrage fund portfolio has reported skewness about −6, kurtosis statistic about 59, and first autocorrelation 27%; its fixed clone has skewness near zero, kurtosis statistic about 3, and autocorrelation −2%. These are the table's reported kurtosis conventions and rounded values. A liquid linear clone loses some of the original crash and illiquidity exposures, and may therefore lose their compensation. Matching volatility cannot restore those payoff features.

This is economically important rather than merely a defect in replication: an investor might prefer the simpler exposure precisely because some tail and liquidity risks are absent. But then the product is an alternative, not a statistically identical replacement. Residual underperformance cannot automatically be labeled fees or manager skill.

## Reimplementation priorities and limits

A faithful reconstruction needs the historical Live-database snapshot, exact fund-date observations and currency/net-fee filters, the six factor series, and careful common-date alignment. Compute six-factor attribution separately from five-factor cloning. Use matching per-fund factor means for contribution ratios; inspect near-zero mean denominators. Solve the no-intercept sum-constrained regression, scale with a standard-deviation ratio, and keep all normalization information.

For rolling evaluation, retain 24 prior valid observations, extend the calendar window for missing data, apply the resulting exposures only forward, and compare with fund returns over identical dates. Aggregate individual exposures and returns on a common calendar rather than averaging annual summary statistics. Preserve the paper's total-return reward-to-volatility convention while separately reporting a conventional financed excess-return measure in any practical extension.

Important missing implementation inputs include publication-time NAV availability, contract-level factor replication, funding rates, collateral rules, transaction costs, roll costs, exposure limits, and handling of degenerate fitted variance. Fund net returns are compared with clone series before these complete costs. No empirical dollar-capacity calculation supports the scalability claim, which instead rests on the proposed instruments' liquidity.

The study establishes that a simple factor portfolio can capture useful parts of selected hedge-fund styles and offers a transparent benchmark for evaluating active management. It also shows why retrospective fit overstates what is known at the time of trading, why omitted nonlinear and liquidity exposures matter, and why a high R-squared or matched volatility alone is insufficient evidence of successful economic replication.
