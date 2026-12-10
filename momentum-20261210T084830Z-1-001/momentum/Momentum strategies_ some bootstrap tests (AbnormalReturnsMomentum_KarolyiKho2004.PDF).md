# Momentum strategies: some bootstrap tests

G. Andrew Karolyi and Bong-Chan Kho. *Journal of Empirical Finance* 11 (2004), 509–536. DOI: 10.1016/j.jempfin.2004.02.004. Source: [AbnormalReturnsMomentum_KarolyiKho2004.PDF](../../Finance/AbnormalReturnsMomentum_KarolyiKho2004.PDF). All 28 PDF pages were read, including the concluding methodological qualifications and references. Printed pages equal PDF pages plus 508. Central evidence is Tables 1–5 and Figure 1.

## Why this matters

A return model can fail to match the observed momentum portfolio even while accounting for a substantial fraction of its average payoff. Conversely, a bootstrap that destroys serial dependence can itself generate reversals. This paper distinguishes these issues by estimating alternative stock-level return models, resampling their residuals, rerunning the momentum sort, and decomposing the resulting portfolios into predicted and residual components.

Its contribution is methodological and quantitative: compare sampling with replacement against permutation without replacement; assess how conditioning information changes simulated momentum; and trace the difference to the portfolio components. The evidence does not establish that momentum is entirely rational, nor that bootstrap failure proves behavioral mispricing. The conditioning models reproduce roughly three quarters to four fifths of the observed six-month/six-month spread with replacement, but none of the 500 simulations reaches the actual spread. The percentage explained and the null rejection answer different questions.

## Observations, exclusions, and portfolio timing

The stock panel comprises 9,807 NYSE, AMEX, and Nasdaq stocks observed from January 1963 through December 2000, 456 possible monthly observations. A stock must have at least 24 monthly returns. At the start of a holding period, stocks priced below USD 5 and stocks below the smallest NYSE market-capitalization decile cutoff are excluded. The average stock has 153 observations and the median 112: the panel is substantially unbalanced, not a survivor-only rectangular matrix. The simulation preserves each stock's available time span.

Table 1 reports portfolios for 1965–2000 and subperiods 1965–1989 and 1990–2000. Some narrative descriptions use 1964; a literal reconstruction should reconcile the first reported strategy month with the table rather than silently treating the dates as interchangeable. The stock-data window begins earlier than the strategy-return window because formation histories and estimation observations are needed.

At each monthly formation date, rank eligible stocks by their preceding $J$-month performance, where $J\in\{3,6,9,12\}$. Buy the highest-return decile and sell the lowest-return decile, holding each cohort for $K\in\{3,6,9,12\}$ months. Stocks within each decile receive equal weights. Maintain overlapping cohorts and update the aggregate portfolio monthly. In the main design there is no intervening skipped month: for a six-month formation ending at month zero, months minus five through zero determine the rank, and months one through six are the holding interval. The paper also discusses a one-month-skip variant.

A reconstruction should define formation performance using cumulative holding-period returns and document its implementation; the article describes the past-$J$-month sort but does not give a complete code-level treatment of every missing-return case. Remove stocks after their final available observation, as described in the source. Explicit treatment of delisting distributions, subsequent within-cohort weight normalization, exact breakpoint ties, and startup cohorts is not sufficiently documented to invent precise conventions.

The winner-minus-loser spread is the payoff on a unit long position and a unit short position. It is not a fully collateralized investor return unless a capital and financing convention is separately imposed. Published returns are gross of transaction costs; liquidity exclusions alone do not turn them into implementable net returns.

## Empirical momentum to be explained

Table 1's main six/six strategy returns 1.460% per month, with a reported $t$-statistic of 6.15. The loser decile earns 0.769% and the winner decile 2.228%; their independently rounded figures differ by 1.459 percentage points. Across formation/holding combinations, the three/three strategy earns about 0.78% monthly, while the nine/six strategy earns about 1.58%.

The six/six spread is 1.25% monthly in 1965–1989, with $t=5.07$, and 1.95% in 1990–2000, with $t=3.61$. This is not a phenomenon confined to the earlier sample. Seasonality is large: the full-sample January spread is minus 2.01%, versus plus 1.77% outside January. Positive spread months represent 68.8% overall, 30.6% in January, and 72.2% outside January. These are frequency statements, not success probabilities for an independent trade.

The average loser price is USD 15.8 versus USD 29.8 for winners; their average market capitalizations are USD 347 million and USD 634 million. The reported size-decile statistics are averages of firm ranks, not ratios of those average capitalizations. Winner and loser portfolios therefore differ in characteristics as well as recent returns.

Skipping a month generally raises shorter-holding-period spreads and lowers longer-holding-period spreads in the discussion. The full bootstrap comparison centers on six/six, so descriptive results for the 16 formation/holding combinations should not be represented as 16 separately bootstrapped model-selection tests.

## Eight fitted return-generating models

Let $y_{it}$ denote a stock's excess monthly return, $M_t$ the CRSP value-weighted market excess return, and $SMB_t,HML_t$ the Fama–French size and value factors. Table 5 explicitly describes excess-return components and adds the risk-free return to recover raw returns. That convention should govern the fitted decomposition and the raw returns used for sorts; it should not be inferred that the source's generic $R_{it}$ always denotes the same adjusted variable in every displayed table.

The random-walk family begins with a stock-specific constant:

$
y_{it}=a_i+\epsilon_{it}.
$

The second model adds the stock's own lag and the lagged market return:

$
y_{it}=a_i+\rho_{0i}y_{i,t-1}+\rho_{1i}M_{t-1}+\epsilon_{it}.
$

The third version adjusts for conditional heteroskedasticity before fitting the analogous regression. The adjustment divides individual returns and relevant regressors by conditional volatility of the value-weighted market, estimated from a GARCH(1,1) model. It is not an individually fitted GARCH process for each of 9,807 stocks, nor a full conditional covariance model. Exact fitted GARCH coefficients and every contemporaneous-versus-lagged scaling convention are not supplied in the paper and should be disclosed as unresolved reproduction inputs.

The fourth model replaces the constant in that volatility-adjusted regression by a linear function of instruments:

$
a_i(Z_{t-1})=a_{i0}+\sum_{j=1}^{5}a_{ij}Z_{j,t-1}.
$

The instruments are the one-month Treasury-bill yield, default spread, term spread, CRSP value-weighted dividend yield, and a January indicator. The bond spreads are from Ibbotson data. Instruments are demeaned over each stock's available estimation period. The January indicator is known calendar information, not a return observed in advance.

Models five through eight repeat this progression with contemporaneous Fama–French factors:

$
y_{it}=a_i+b_iM_t+c_iSMB_t+d_iHML_t+\epsilon_{it},
$

then add the own-stock and market lags, then volatility scaling, then instrument-dependent intercepts. Table 2's sixth-model own-lag typography is inconsistent with the surrounding description; the intended extension is an own-stock lag, not a contemporaneous dependent variable on both sides.

These eight models have estimated stock-specific intercepts. The instrument specification makes the intercept conditional; it does not impose a complete equilibrium pricing restriction with zero conditional alphas. Earlier conditional-beta approaches are discussed, but factor-by-instrument interactions are not the central eight-model design. Calling the simulated component a candidate rational explanation must therefore be qualified: explanatory conditional means are not, by themselves, proof of rational compensation for priced risk.

Parameters are estimated using all available observations for each stock. This is a retrospective null experiment with full-sample information, not an expanding-window investment strategy. The same caution applies to per-stock instrument demeaning. The paper explicitly recognizes look-ahead bias from this procedure.

Table 2 reports a cross-stock mean constant of about 0.956% monthly in the simplest model, with cross-stock standard deviation 2.144 percentage points. The average adjusted $R^2$ is approximately 19.4% for the basic three-factor model, 2.6% for the most elaborate random-walk-family specification, and 20.8% for the most elaborate factor specification. These fit measures are individual-stock averages. They are not the fraction of the momentum portfolio explained.

## Bootstrap algorithm and its limitations

For each fitted specification, retain its stock-specific coefficients, historical regressors, availability dates, and estimated residual scale. Standardize residuals by their estimated standard deviation, scramble the residual sequence within that stock, restore the scale, and combine with the fitted return components. Do not pool residuals across companies. Repeat the complete panel generation and momentum construction 500 times.

With replacement, residual draws can reuse the same original observation. Without replacement, scramble each stock's available residual history as a permutation, using every observation once. This latter procedure is not a generic subsampling estimator with a shorter sample size. Factors and instruments retain their historical dates. Return sorts must be recomputed on each synthetic panel; using the original winner and loser assignments would answer a different question.

Table 5's caption says the estimated return components are maintained as in the actual data and only residuals are scrambled. This supports a fixed-design interpretation. The article does not give sufficient implementation detail to claim that its own-stock lag is recursively replaced by a newly simulated lag at every step. A reproduction should implement the caption's fixed components as the primary version, explicitly distinguish a recursive autoregression variant, and seek original code before presenting the two as equivalent.

The method destroys residual serial dependence and much cross-stock residual dependence. It retains cross-sectional comovement induced by the common historical factors, but that is not the same as preserving joint residual shocks. The authors suggest wild and block bootstrap extensions as possibilities, not as procedures already performed. Parameter estimation uncertainty is also not comprehensively propagated merely by shuffling fitted residuals with coefficients held fixed.

For a zero-mean finite pool of $n$ residuals with population variance $v$, two distinct draws without replacement have covariance $-v/(n-1)$. Consequently, a positive residual history selected into a winner portfolio leaves fewer positive residual observations available for the holding period; the analogous loser history leaves fewer negative ones. This finite-pool dependence can induce reversal. It is an exact conditional sampling property, not evidence that real stock returns must reverse by that amount.

With-replacement draws are conditionally independent given the empirical distribution. Reusing an observation is not itself genuine time-series predictability. Nonetheless, estimated stock means and selection on synthetic formation performance can produce momentum under the fitted null. The experiment makes clear why the bootstrap's definition, not merely its label, matters.

## Main simulated spreads and inference

Table 4 reports the following monthly winner-minus-loser percentages:

| Return model | With replacement | Without replacement |
|---|---:|---:|
| Constant only | 0.640 | -0.184 |
| Constant plus own/market lags | 0.625 | -0.171 |
| Above plus volatility adjustment | 0.644 | -0.160 |
| Above plus instruments | 1.097 | 0.364 |
| Three factors | 0.782 | 0.113 |
| Three factors plus lags | 0.759 | 0.108 |
| Above plus volatility adjustment | 0.784 | 0.123 |
| Above plus instruments | 1.181 | 0.580 |

The actual spread is 1.460%. Adding lags and market-volatility scaling alone does little to close the gap. The substantial change comes from instruments in the intercept. With replacement, the conditional random-walk-family mean reaches 75.1% of the actual spread and the conditional three-factor mean 80.9%, using Table 4's rounded numbers. Without replacement, the corresponding proportions are only about 24.9% and 39.7%.

For every spread specification, the reported upper-tail simulation fraction is zero: none of 500 bootstrap means exceeds the observed mean. This is not a population probability of exactly zero. A plus-one Monte Carlo estimate would be $1/501$, approximately 0.002; with zero independent exceedances, the binomial one-sided 95% upper bound is approximately 0.006. These calculations are numerical interpretations of finite simulation resolution, not additional results reported by the authors.

The tables also report simulated return $t$-statistics. A mean of those statistics is not a Monte Carlo standard error for the average bootstrap mean. Nor does an upper-tail fraction of one for the loser decile mean that the model matches the losers: it means simulated loser returns generally exceed their unusually low actual returns. The gap can involve both the long and short legs even when the overall spread is economically large under the null.

## What Table 5's decomposition actually adds up to

Its columns C1 through C5 are cumulative fitted components: C1 is the constant; C2 adds own autocorrelation; C3 adds market cross-correlation; C4 adds factors where present; and C5 adds instruments. C6 is the residual. One must not sum C1+C2+C3+C4+C5 as independent contributions. The relevant identity is C5 plus C6, with the risk-free addition cancelling in the long-short spread.

In the actual conditional random-walk-family portfolio, C1 is 0.618%, C2 0.535%, C3 0.476%, and C5 1.107%, while the residual is 0.354%. Thus the incremental instrument component is 0.631 percentage points, not 1.107 points on top of all the earlier columns. The final total is about 1.461% after rounding. With replacement, C5 is 1.100% and the residual minus 0.003%; without replacement C5 is 1.119% but the residual minus 0.755%. The weak without-replacement result comes largely from the residual component.

For the actual conditional factor model, C1 is 0.624%, C2 0.462%, C3 0.429%, C4 0.528%, and C5 1.170%, leaving a 0.291% residual. The incremental factor component is only 0.099 points and the incremental instrument component 0.642 points. With replacement, fitted C5 is 1.187% and the residual minus 0.007%; without replacement C5 is 1.205% but the residual minus 0.626%.

The actual fitted components 1.107/1.461 and 1.170/1.461 produce the frequently discussed approximately 75–80% explanatory shares. These are conditional accounting decompositions after portfolio selection. Free intercepts, common regressors, full-sample estimation, and endogenous sorts preclude treating them as causal shares of an anomaly attributable to a particular economic mechanism.

## Longer horizons and a practical reconstruction sequence

Figure 1 follows cumulative average returns out to 60 months. Actual momentum rises for roughly the first year and subsequently reverses over the longer horizon. With-replacement conditional-factor simulations continue to show positive cumulative performance and do not reproduce the observed reversal. Without-replacement simulations show more reversal, but finite-pool depletion contributes mechanically. Matching the curve under that scheme is not independent confirmation of structural mean reversion. The 5th/95th simulated quantiles describe the replication distribution, not confidence intervals for its mean.

A useful replication would first reproduce Table 1's six/six return and seasonal split on the actual availability mask, then reproduce the basic Table 2 coefficient and fit summaries, then validate that each synthetic panel preserves the intended fitted components and stock dates. Run paired replacement/permutation experiments, verify C5+C6 equals each reported spread, and only then analyze the long-horizon curves. Record seeds, residual standardization degrees of freedom, missing-data rules, volatility alignment, cohort weights, and precise return timing, because the paper does not report all of them.

Any extension to block residuals, rolling estimation, costs, borrow restrictions, or stronger conditional-pricing restrictions should be labeled an extension. Those changes could materially alter both the simulated spread and the null distribution. The paper's durable lesson is that conditional expected-return variation can be economically substantial while still falling short statistically, and that resampling-induced reversal must be separated from reversal in the underlying asset market.
