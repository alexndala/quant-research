# Backtesting

Campbell R. Harvey and Yan Liu, *The Journal of Portfolio Management*, Fall 2015, pp. 12–28. Source: [DataSnooping_HarveyLiu_2015.PDF](<../../Finance/DataSnooping_HarveyLiu_2015.PDF>), 17 PDF pages; printed page equals PDF page plus 11. All pages, the correlation-adjustment appendix, endnotes, and exhibits were inspected. This note distinguishes the paper's reported calculations from an implementation correction to its printed false-discovery recursion.

## Why this matters

A strategy with an annual Sharpe ratio of 0.5 has very different evidential strength if it was specified before seeing the data than if it was selected from hundreds of trials. A fixed 50% discount does not reflect the sample length, observed strength, correlation among trials, or acceptable rate of false discoveries. This paper converts a multiple-testing-adjusted significance level back into a Sharpe-like number, making those dependencies explicit.

The innovative object is the **haircut Sharpe ratio**: the single-test Sharpe ratio that would deliver the same p-value as the selected strategy after multiplicity correction. It is an evidence-equivalent performance score. It is not an unbiased estimate of the strategy's true Sharpe ratio, a forecast of its next-period return, or a posterior probability that the strategy works. Those distinctions matter when using the score in an allocation process. The paper also computes minimum mean-return hurdles for proposed strategies, conditional on an assumed search history.

The framework is useful when a committee has strategy summary statistics but cannot inspect every discarded return series. That convenience comes at a price: absent a complete trial ledger, it replaces unknown search history by a calibrated model. The robustness of the haircut to that model is part of the inference, not a detail to suppress.

## Return model and the Sharpe-to-test mapping

Let $r_t$ be a monthly zero-investment payoff or excess return, for example a long-minus-short equity portfolio, over $T$ observations. Let $\hat\mu$ and $\hat\sigma$ be its sample mean and standard deviation. For a prespecified strategy, the null is $H_0:E[r_t]=0$, against a two-sided alternative. The authors use two sides because a reliably negative long-short strategy could have its positions reversed. This symmetry is an assumption about feasible implementation: shorting, financing, and costs may make the reversed strategy different in practice.

Under independent normal returns,

$
t_{obs}=\frac{\hat\mu}{\hat\sigma/\sqrt T}=\widehat{SR}_{month}\sqrt T,
\qquad p_S=2[1-F_{t_{T-1}}(|t_{obs}|)].
$

If the supplied Sharpe ratio is annualized in the conventional independent-month manner, then $t_{obs}=\widehat{SR}_{ann}\sqrt{T/12}$. Annualizing a monthly standard deviation multiplies it by $\sqrt{12}$, while annualizing the arithmetic mean multiplies by 12. The number of observations in the degrees of freedom remains $T$, not $T/12$.

The Student distribution is exact only under the stated normal independent setup. A central-limit approximation can justify an asymptotic normal statistic under weaker conditions, but not under arbitrary serial dependence with the same standard error. The paper provides an autocorrelation correction following Lo; it does not supply a general treatment of negative skewness, clustered jump losses, or state-dependent variance estimation. This is a limitation of the base p-value, before multiplicity correction even begins.

For any adjusted two-sided p-value $p_M\in[0,1]$, define

$
t_H=F_{t_{T-1}}^{-1}(1-p_M/2),\qquad
HSR_{ann}=t_H\sqrt{12/T},\qquad
h=1-\frac{HSR_{ann}}{|\widehat{SR}_{ann}|}.
$

The displayed form uses a nonnegative magnitude; preserve the original direction separately if reporting a signed strategy. If the observed Sharpe is zero, the percentage haircut is undefined even though the adjusted score is zero. If $p_M=1$, $t_H=0$. A numerical implementation should use survival functions and inverse survival functions in extreme tails rather than subtract two nearly equal floating-point numbers.

This transformation does not change the observed return history. It maps a corrected significance assessment onto a familiar scale. Allocating as if the historical mean had literally fallen by $h$ is an additional decision rule not derived by this paper. A confidence bound on the unknown mean would be another different object.

## Independent trials: exact selection probability

Suppose $N$ independent null strategies were searched and the reported strategy is the one with largest absolute t-statistic. Then the chance of seeing a maximum at least as extreme as the observed one is

$
p_M=1-(1-p_S)^N.
$

For $N=10$ and $p_S=0.05$, this is approximately 0.4013, not 0.05. For small $Np_S$, expansion gives $p_M\simeq Np_S$; this is the relationship to Bonferroni. The exact independence formula and Bonferroni's arbitrary-dependence upper bound should not be described as the same calculation. The exact formula requires independence and a global null, while Bonferroni's error guarantee uses the union bound and does not require independent tests.

The article's illustrative twenty-year monthly strategy has annual Sharpe 0.75, a single-test p-value around 0.0008, and 200 trials. The adjusted p-value is about 0.15 and evidence-equivalent annual Sharpe about 0.32, a haircut near 60%. Exact reproduction depends on retaining full precision and the finite-sample t distribution. A normal approximation will be close, but should be labeled as an approximation.

The rule is inherently nonlinear. If the original p-value is already extremely small, multiplying it by a moderate number can leave the equivalent t-statistic fairly large. A borderline t-statistic can lose most of its evidential strength. The same percentage penalty is therefore inappropriate for a barely significant strategy and a much stronger one, even when the trials count is held constant.

## Error criteria and ordered adjustments

For $M$ tested hypotheses, let $R$ be the number rejected and $V$ the number of false rejections. Family-wise error is $P(V\ge1)$. False-discovery rate is $E[V/\max(R,1)]$. Neither is the probability that a particular accepted strategy is true. Controlling FDR also does not guarantee that the realized fraction of false strategies in any one portfolio lies below the nominal level.

Order the p-values as $p_{(1)}\le\cdots\le p_{(M)}$ and retain their original indices. Bonferroni uses $q_{(i)}=\min(1,Mp_{(i)})$. Holm uses

$
q^{Holm}_{(i)}=\min\left(1,\max_{j\le i}(M-j+1)p_{(j)}\right).
$

The cumulative maximum is essential: adjusted significance cannot improve merely because an originally less significant test sits later in the ordering. Holm is weakly less conservative than Bonferroni and controls family-wise error for valid marginal p-values under arbitrary dependence. It controls the probability of at least one false rejection at the chosen level; it does not literally eliminate every false discovery.

For the six p-values $(0.005,0.009,0.0128,0.0135,0.045,0.06)$, Bonferroni produces $(0.03,0.054,0.0768,0.081,0.27,0.36)$. Holm produces $(0.03,0.045,0.0512,0.0512,0.09,0.09)$. Thus one and two hypotheses, respectively, survive a 5% cutoff. The paper has a nearby prose reference to four single-test discoveries; the supplied sequence actually contains five values below 0.05. Use the explicit numbers when reconstructing the example.

For arbitrary-dependence false-discovery control, let $c_M=\sum_{j=1}^M1/j$. The standard Benjamini–Yekutieli adjusted values are

$
q^{BY}_{(i)}=\min\left(1,\min_{j\ge i}\frac{Mc_M}{j}p_{(j)}\right).
$

**Printed-recursion qualification:** the article initializes its largest adjusted value at $p_{(M)}$, rather than $\min(1,c_Mp_{(M)})$. Its resulting example ends with 0.06, 0.06. The standard recursion instead gives $(0.0496125,0.0496125,0.0496125,0.0496125,0.1323,0.147)$. Both examples reject the first four at 5%, but their large adjusted p-values differ. This note uses the standard formula for reconstruction; the paper's reported simulation outputs remain reported outputs. The distinction is consistent with the official [SciPy documentation and linked implementation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.false_discovery_control.html), which implements BY's harmonic-factor correction. The authors' code was not obtained here, so its treatment of the printed initialization cannot be established from the PDF.

This correction also matters for haircut construction: an adjustment that leaves the largest p-value unchanged can transmit that value backward through a cumulative minimum. Matching the first four rejection decisions in one example does not validate every reported evidence-equivalent Sharpe. A literal-PDF implementation and a standard-BY implementation should be compared explicitly rather than mixed silently.

## Modeling missing trials and correlated strategies

Holm and BY need the joint collection of marginal p-values, but in practice only successful trials are visible. The authors use a structural distribution calibrated in Harvey–Liu–Zhu to the published factor literature. This is a model of unseen competitors, not a direct observation of a firm's complete research search.

Each synthetic strategy has zero population mean with probability $p_0$. Otherwise its monthly mean is exponential with mean $\lambda$. Conditional on these means, return innovations are normal with common monthly standard deviation 15%, contemporaneous pairwise correlation $\rho$, and no serial correlation. The mixture distinguishes truly zero-return strategies from heterogeneous positive-mean alternatives. A negative candidate is still tested two-sided even though the alternative-mean mixture is nonnegative; keep this modeling asymmetry visible.

Exhibit 7 provides the calibration grid:

| Correlation $\rho$ | Null fraction $p_0$ | Mean alternative monthly return $\lambda$ |
|---:|---:|---:|
| 0.0 | 0.396 | 0.550% |
| 0.2 | 0.444 | 0.555% |
| 0.4 | 0.485 | 0.554% |
| 0.6 | 0.601 | 0.555% |
| 0.8 | 0.840 | 0.560% |

Convert percentages consistently: a monthly volatility of 15% is 0.15 in decimal returns, and 0.555% mean is 0.00555. Confusing monthly and annual volatility changes simulated t-statistics substantially. These parameters are borrowed estimates, not freshly estimated from the candidate strategy. They encode assumptions about publication bias and unobserved failed factors.

Linearly interpolate $p_0$ and $\lambda$ between grid points. At $\rho=0.3$, the values are $p_0=0.4645$ and $\lambda=0.5545\%$, displayed rounded in the text. The default correlation is 0.2. For correlation above 0.8 the paper extends the line through the 0.6 and 0.8 estimates; mathematically this is extrapolation. An implementation must validate that the resulting null probability remains in $[0,1]$. Extrapolating to correlations near one can violate that probability constraint; the PDF does not specify a safe boundary rule.

For nonnegative equicorrelation, correlated innovations can be generated as $\sigma[\sqrt\rho Z_{0t}+\sqrt{1-\rho}Z_{it}]$, using independent standard normals. This is a reconstructible representation of the stated covariance model, not an extra estimation result. A general negative correlation requires an admissible equicorrelation matrix and a different factorization; the reported grid does not identify how the program handles that case.

## Monte Carlo algorithm for a new strategy

Specify the candidate's sample frequency, observation count, Sharpe convention, autocorrelation treatment, number $N$ of alternative trials, and assumed mean cross-strategy correlation. Compute its single-test p-value using the appropriately converted t-statistic. Interpolate the mixture parameters, then perform 5,000 independent Monte Carlo replications.

Within each replication, draw $N$ strategy means from the zero/exponential mixture and simulate return series with the specified common volatility and correlation. Compute the $N$ t-statistics and two-sided p-values. Append the candidate's p-value, so the ordered adjustment operates on $N+1$ hypotheses. Apply each method to the entire ordered list, map its result back to the candidate's index, and store that candidate-specific adjusted p-value.

Finally take the median adjusted p-value across replications and invert it to obtain the haircut Sharpe. The median is not the probability that the candidate's null is true, and uncertainty in simulated competitors is not the same as uncertainty in the fitted mixture parameters. Report Monte Carlo variability by repeating seeds or calculating simulation quantile intervals; the article's median point outputs do not supply those intervals.

The distinction between $N$ alternatives and a total count $M$ deserves a unit test. The standalone adjustment example speaks of $M$ hypotheses; the new-strategy algorithm describes $N$ simulated competitors plus the candidate. An off-by-one error is minor when hundreds of trials are assumed but avoidable. Similarly, tie handling must not lose the candidate's identity when its p-value equals a simulated value.

Bonferroni does not need simulated competitors' p-values once the total count is fixed. Simulation matters for the rank-sensitive Holm and BY corrections and for their reported medians. Therefore one can check the simulation machinery against the deterministic Bonferroni result, and use the independent global-null maximum formula as a second diagnostic under its narrower assumptions.

A strategy with very high correlation to many others is not automatically safe from selection bias. Correlation changes the effective information in the search and, in the borrowed calibration, changes the inferred null fraction as well. Replacing these two effects by a guessed effective number of tests is a different approximation. The note does not claim that the mixture model recovers every nonlinear or adaptive research search.

## Empirical illustrations and their interpretation

The first illustration uses earnings-to-price, momentum, and betting-against-beta strategies. E/P is long the highest earnings-yield decile and short the lowest; momentum is long past winners and short past losers. E/P and momentum come from Ken French's library, July 1963–December 2012. BAB summary statistics are extracted from Frazzini–Pedersen rather than independently rebuilt. These are gross, before-cost examples, and do not share an asserted identical sample history merely because they appear together in a table.

Exhibit 1 reports E/P monthly mean 0.43%, standard deviation 3.47%, annual Sharpe 0.43, and t-statistic 2.99. Momentum has monthly mean 1.36%, volatility 7.03%, annual Sharpe 0.67, and t-statistic 4.70. BAB has monthly mean 0.70%, volatility 3.09%, annual Sharpe 0.78, and t-statistic 7.29. The BAB t-statistic is much larger despite only a modestly higher annual Sharpe, reflecting its different effective sample length and underlying source statistics. Do not recompute all three t-statistics using a single assumed $T$.

With ten trials, the E/P haircut is 26.6%, momentum 10.9%, and BAB 4.6%. At fifty trials the corresponding haircuts are 50.0%, 19.2%, and 7.9%; at one hundred they are 61.6%, 23.0%, and 9.3%. E/P's adjusted annual Sharpe falls to about 0.16 at one hundred trials, compared with 0.71 for BAB. These are the paper's reported independence-based illustrations, not estimates of actual post-publication decay.

The exhibit is captioned as a Bonferroni adjustment, while the main discussion uses the exact independent-maximum formula and notes its small-p equivalence to Bonferroni. For E/P at fifty trials, the exact formula gives about 0.135 rather than the union-bound value about 0.144. This difference is large enough to notice if trying to match displayed haircuts precisely. A reproduction should state which branch it uses; the label alone is insufficient.

The broad correlation-model plots show annual Sharpe below roughly 0.4 often receiving a haircut exceeding 50%, whereas Sharpe above one receives less than about 25% in those configurations. These are conditional patterns within the plotted sample sizes and trial assumptions. They are not universal numerical thresholds invariant to data length. A Sharpe of one over a few observations is not equivalent to one measured over decades.

## Autocorrelation and minimum profitability

The software example begins with annualized Sharpe one over 120 monthly observations, monthly autocorrelation 0.1, one hundred assumed tests, and cross-strategy correlation 0.4. For an AR(1)-style autocorrelation profile, the finite-year annualization factor is

$
SR_{ann,AC}=SR_{ann,iid}\left[1+2\sum_{k=1}^{11}(1-k/12)\rho_{AC}^{k}\right]^{-1/2}.
$

This yields about 0.912 for $\rho_{AC}=0.1$, as reported. The correction estimates a ratio at a longer aggregation horizon under that serial-correlation model. It is not a universal correction for arbitrary dependence, and autocorrelation should not be counted twice by both supplying an already-corrected ratio and requesting another correction.

Exhibit 5 reports adjusted annual Sharpes 0.232 under Bonferroni, 0.262 under Holm, and 0.438 under the paper's BHY calculation. Haircuts are 74.6%, 71.3%, and 52.0%, measured relative to the autocorrelation-adjusted 0.912 baseline, rather than the original one. The average displayed score is 0.298, a 67.3% haircut. Averaging methods with different error criteria is a presentation choice, not a new procedure with a demonstrated FWER or FDR guarantee.

For a required two-sided significance threshold, translate the necessary t-statistic into a mean-return hurdle. With monthly observations and annualized volatility $\sigma_{ann}$,

$
\mu_{month,hurdle}=t_{crit}\frac{\sigma_{ann}}{\sqrt{12T}}.
$

This is an arithmetic mean in monthly decimal units. At 240 months and annual volatility 10%, the single-test 5% hurdle is about 0.365% monthly, or 4.38% annual arithmetic mean. Exhibit 4's multiple-testing hurdles for 300 tests are 0.702% Bonferroni, 0.688% Holm, and 0.616% BHY. The separate program example with average correlation 0.4 gives 0.621% BHY and 0.670% as the average multiple-test hurdle. These slightly different outputs should not be forced into equality by rounding.

The Profit_Hurdle routine takes the significance level, monthly observation count, annual volatility, assumed trials, and average cross-strategy correlation. It does not support return autocorrelation in the stated implementation. A user cannot simply feed the eight Haircut_SR inputs into it or infer that every serial-dependence correction in the first routine also applies to the second.

## Boundaries of the evidence

The paper's multiple-testing and out-of-sample discussions address different risks. Reusing a holdout to revise a strategy turns that holdout into part of the search. Conversely, correcting full-sample p-values does not establish temporal stability, prevent a structural break, charge costs, or demonstrate a feasible signal timestamp. The authors suggest intersecting survivors of lenient in-sample screening, held-out validation, and full-sample multiplicity correction, but leave a complete combined procedure for future work. It is not a tested algorithm in this article.

The assumptions most likely to fail in practice are valid marginal t-statistics, a credible count of attempted strategies, a representative dependence structure, and a suitable mixture for discarded trials. Nonlinear payoffs can have attractive measured Sharpe and severe rare losses. Turnover, borrowing costs, capacity, and financing can erase a statistical mean. The paper explicitly treats the demonstration strategies as before-cost and acknowledges skewness as unresolved.

A faithful implementation should archive the selected strategy's direction and return definition, all unit conversions, the trial-count convention, correlation and mixture inputs, the standard versus printed BY choice, seed, and Monte Carlo dispersion. Verify the six-p-value examples, exact independent-tail formula, autocorrelation example, and return-hurdle units before applying the method to a new research ledger. The useful conclusion is a calibrated significance discount whose dependence on search intensity is visible; treating it as an automatic estimate of future economic profitability would go beyond the source.
