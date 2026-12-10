# Revisiting Hypothesis Testing with the Sharpe Ratio

Michael Christopher O’Connor, *Econ Journal Watch* 21(1), March 2024, 113–155. [Source PDF](<../../Finance/SharpeRatio_OConnor_2024.pdf>). Printed page 113 is PDF page 1. The main formulas are on pp. 125–130, secondary testing on pp. 135–138, horizon adjustment on pp. 145–147, and simulations on pp. 148–152. This note distinguishes the article's mathematical constructions from its stronger methodological judgments.

## Why this matters

A well-calibrated performance test can still have little chance of detecting a plausible improvement. For paired Sharpe ratios, detectability depends strongly on the true improvement, the length of the return history, and the correlation between the two portfolios. A high benchmark correlation reduces uncertainty in their difference; diversification across unrelated return streams can do the opposite for this particular statistical comparison.

The article's useful contribution is to emphasize power under nonzero alternatives, complementing work focused on correct rejection rates when Sharpe ratios are equal. It also proposes a secondary test of whether an improvement is smaller than an economically relevant threshold, and an adjustment for uncertainty in a future finite-horizon performance statistic. Its simulation results illustrate severe low-power cases. They do not establish that valid p-values become statistically invalid whenever power is low, or that robust bootstrap inference is generally unnecessary.

## Definitions, units, and return assumptions

Let population per-period Sharpe ratios be $S_a=\mu_a/\sigma_a$ and $S_b=\mu_b/\sigma_b$ for excess returns of portfolios a and b. Define

$
\Delta=S_a-S_b,\qquad A=S_a+S_b,
$

and let $\rho$ be contemporaneous return correlation. Hats denote sample estimates from $T$ paired observations. The benchmark may instead be any second portfolio, but the observations must refer to the same dates. Missing or asynchronous observations are not addressed in the article's empirical examples.

The author favors logarithmic investment returns minus logarithmic cash returns. The analytical idealization is IID bivariate normality. Annualization by $\sqrt{12}$ for monthly Sharpe ratios or $\sqrt{52}$ for weekly ratios is invoked only under compatible assumptions; autocorrelation invalidates that simple scaling. The article is not a demonstration that log-return Sharpe ratios and conventional simple-return Sharpe ratios are numerically interchangeable.

For outperformance, the primary directional null is $H_0:\Delta\le0$ against $\Delta>0$. The two-sided comparison instead tests $\Delta=0$ against either sign. The author often writes a nominal two-sided level $\alpha=0.05$ and compares a right-sided test using $\alpha/2=0.025$, so both have the same positive critical threshold. This is a **comparison convention**, not a general requirement that a one-sided 5% test use 2.5%. State sidedness and level explicitly when reproducing figures or applying the formulas.

## Asymptotic variance and power calculation

Equation (1a), based on Memmel's correction of the Jobson–Korkie framework, is

$
T\,SE(\Delta,A,\rho,T)^2
=2(1-\rho)+\frac{\Delta^2(1+\rho^2)+A^2(1-\rho^2)}4.
$

Equivalently, in the individual Sharpe ratios, the variance coefficient is

$
2(1-\rho)+\frac{S_a^2+S_b^2}{2}-\rho^2 S_aS_b.
$

The sampling approximation is $\hat\Delta\approx N(\Delta,SE^2)$. To implement the equality boundary of the null, set $\Delta=0$ while holding $A$ and $\rho$ fixed. Denote that null standard error by $SE_0$. The author explains that suitable constant shifts in the two return series can equalize their Sharpe ratios while preserving their sum and correlation.

The normal reference p-values are

$
p_2=2\Phi(-|\hat\Delta|/SE_0),\qquad
p_R=1-\Phi(\hat\Delta/SE_0).
$

For the article's two-sided level $\alpha$, define $c=SE_0 z_{1-\alpha/2}$. Power under a specified nonzero population alternative is

$
\pi_2(\Delta)=1-\Phi\left(\frac{c-\Delta}{SE_\Delta}\right)
+\Phi\left(\frac{-c-\Delta}{SE_\Delta}\right),
$

where $SE_\Delta$ is the alternative sampling standard error. The right-sided counterpart retains only the first term. Later simplified sensitivity calculations hold an estimated standard error fixed, giving $1-\Phi(z_{1-\alpha/2}-\Delta/\hat{SE})$. Do not silently confuse that approximation with a calculation that updates variance under each alternative.

Consistent nuisance estimates can replace unknown $A$ and $\rho$ to first asymptotic order. That plug-in result does not make the population effect $\Delta$ known. Substituting $\hat\Delta$ into a retrospective “observed power” formula largely restates the original significance result and does not identify the probability that the null is true.

For dependent or nonnormal returns, the IID-normal variance above is insufficient. Robust estimation requires the appropriate long-run covariance of return-moment influence functions, or a valid time-series bootstrap. Stationarity alone does not guarantee a central limit theorem, finite necessary moments, or bootstrap validity. The article sometimes describes stationary returns as sufficient in broad language; replication must retain the stronger regularity requirements of the chosen inference procedure.

## Quantitative power examples

Figure 1 fixes benchmark $S_b=0.10$ per observation, varies $S_a$, and considers $T=120,360,720,1200$ with correlations including −0.20, 0, 0.20, 0.60, and 0.80. It compares single-Sharpe tests with paired differences and both sidedness conventions. These are population inputs, not sample effects estimated from a particular fund history.

With monthly $S_a=0.15$, $S_b=0.10$, $\rho=0.80$, and $T=360$, reported two-sided power is about 0.32. Even 30 years therefore often fails to detect an annualized improvement around $(0.15-0.10)\sqrt{12}\approx0.17$. At $T=1200$, roughly a century of months, reported power is about 0.78. A test of $S_a$ against zero has power around 0.81 at $T=360$, but asks a different question; evidence of a positive Sharpe ratio does not establish superiority to a positive-Sharpe benchmark.

Increasing sampling frequency within the same calendar span does not generally substitute for longer history. Under IID increments, moving from monthly to daily observations increases $T$ by roughly 21 but divides per-period Sharpe differences and sums by $\sqrt{21}$. In common parameter regions the signal-to-noise ratio changes little. This argument is conditional on consistent aggregation and covariance assumptions, not an exact invariance theorem for all market data frequencies. Higher-frequency microstructure effects or stale prices can alter correlations and dependence further.

## Studentization, confidence intervals, and recovering uncertainty

A normal-approximation interval is $\hat\Delta\pm1.96\hat{SE}$ at 95%. The article also describes a studentized bootstrap statistic

$
t^*=\frac{\hat\Delta^*-\hat\Delta}{\hat{SE}^*}.
$

If its 2.5% and 97.5% quantiles are $q_{.025},q_{.975}$, the corresponding interval is

$
[\hat\Delta-q_{.975}\hat{SE},\;\hat\Delta-q_{.025}\hat{SE}].
$

This can be asymmetric; using absolute studentized values instead constructs a symmetric interval. The supplied PDF refers to Ledoit–Wolf code and provides a link to its own source code/data, but does not list every resampling setting, block-length choice, random seed, or numerical tuning parameter in the prose. The linked code was not executed as part of this source-based note, so agreement with the published figures is not an independently reproduced experiment.

If a publication reports an unrounded nonzero difference and a p-value obtained from a normal-reference statistic, one can approximately invert it:

$
\hat{SE}=\frac{|\hat\Delta|}{\Phi^{-1}(1-p_2/2)}.
$

This is not a universal conversion from every bootstrap p-value. It assumes the relevant reference mapping. Rounded zero effects or p-values near one can make the numerical calculation unidentifiable from printed data even though the underlying mathematical limit is finite. Directly estimated standard errors or confidence intervals are preferable when available.

Table 1 reanalyzes two examples from the cited literature. The Fidelity/Fidelity Aggressive Growth pair has reported monthly Sharpe ratios 0.108 and 0.011, difference 0.097, p=0.092, and a 95% interval [−0.020, 0.213]. Coast Enhance Income/JMG Capital Partners have ratios 1.461 and 1.014, difference 0.447, p=0.294, and interval [−0.390, 1.283]. The fund histories and bootstrap settings are inherited from external code; the article does not supply a comprehensive fund-universe selection study.

For the hedge-fund pair, hypothetical monthly true differences 0.40, 0.60, 0.80, and 1.00 produce reported power around 0.16, 0.29, 0.47, and 0.65 using the inferred uncertainty. They are sensitivity scenarios, not estimates that any of those enormous long-run monthly advantages actually exists.

## Secondary test of practical equivalence

A nonsignificant superiority test leaves two possibilities: an economically small difference or insufficient precision. The article introduces a threshold $d>0$, the smallest improvement regarded as practically important, and tests

$
H_{0,secondary}:\Delta\ge d
\quad\text{against}\quad\Delta<d.
$

At the article's left-tail level $\alpha/2$, reject this secondary null if

$
\hat\Delta<d+\hat{SE}\Phi^{-1}(\alpha/2),
$

or equivalently if the upper confidence bound $\hat\Delta+z_{1-\alpha/2}\hat{SE}$ is below $d$. This is a non-superiority/equivalence-margin style inference, not a way of proving the primary null exactly true. The margin must have an economic justification and preferably be set before inspecting the outcomes.

When the primary test fails to reject, the author labels results “accept” if the secondary null is rejected, meaning a practically large improvement is ruled out at the chosen level. Otherwise he labels them “don't accept,” meaning inconclusive. Failure to reject the secondary null cannot be inverted into proof of superior performance. Conversely both primary superiority and exclusion of a larger practical margin can sometimes be supported: a small positive effect and practical insignificance are logically compatible.

The author also evaluates a standard-error/MDE screen. Under a fixed-SE approximation, an effect giving 90% directional power satisfies

$
d_{.90}=\hat{SE}[z_{1-\alpha/2}+z_{.90}].
$

A small MDE can establish sensitivity to a prespecified relevant alternative; it does not show that the true effect equals that alternative. The article criticizes interpreting an MDE screen as direct control of the unknown true power. The distinction is between design sensitivity at a chosen effect and posterior certainty about an observed nonsignificant result.

Applying the secondary procedure to 47 previously nonsignificant comparisons, the author reports 13 labeled “accept,” versus nine under the standard-error screen. Chosen practical margins are 0.04 monthly or 0.02 weekly, both approximately 0.14 annualized under IID scaling. Of 15 selected Opdyke comparisons, zero pass the secondary screen; six of 22 short-history Torricelli–Bertelli comparisons and seven of nine Tavares–Caldeira comparisons pass. These are selected published comparisons, not a randomized validation sample of the screening method. Multiple comparisons and post-selection interpretation remain relevant.

## Future-horizon uncertainty

The paper proposes widening an interval when the object is a future **sample** Sharpe difference over $T_h$ periods rather than the infinite-population difference. If historical and future estimation errors are independent, stationary, and share variance proportional to inverse sample length,

$
\operatorname{Var}(\hat\Delta-\hat\Delta_h)
\approx SE_T^2+SE_{T_h}^2
\approx\left(1+\frac{T}{T_h}\right)SE_T^2.
$

Thus multiply the historical standard error by $\sqrt{1+T/T_h}$. This is a prediction-style adjustment for a future estimated performance statistic, not merely a new confidence interval for the same fixed population parameter. The independence assumption does not follow automatically from nonoverlapping dates: serial dependence across the boundary or changing regimes can violate it. Applying unchanged bootstrap quantiles with this scale factor is also an approximation, especially for a short future horizon where the Sharpe estimator may have a nonnormal distribution.

The article suggests ranking lower bounds instead of point differences for horizon-conscious decisions. That penalizes imprecision, but is not a complete asset-allocation objective or a guarantee of capital availability at retirement. Searching many lower bounds creates selection effects just as searching many point estimates does; simultaneous or selection-adjusted intervals may be needed.

## Simulation design and published outcomes

For each trial generate independent standard normals $z_{1t},z_{2t}$ and form

$
r_{at}=\mu_a+\sigma_a z_{1t},\qquad
r_{bt}=\mu_b+\sigma_b\left(\rho z_{1t}+\sqrt{1-\rho^2}z_{2t}\right).
$

Figure 2 uses $T=360$, $\mu_a=1.60$, $\sigma_a=8.00$, $\mu_b=0.60$, $\sigma_b=6.00$, and $\rho=0.85$, giving $S_a=0.20$, $S_b=0.10$, and $\Delta=0.10$. The mean and standard-deviation units are consistent with each other; their ratio determines the Sharpes. Run 1,000 independent histories and compute two-sided p-values using both the asymptotic normal method and Ledoit–Wolf implementation. Plot twenty bins of width 0.05.

Both methods produce approximately 7% of p-values above 0.05, implying power around 0.93; the analytical value is 0.929. Figure 3 retains those population parameters but reduces $T$ to 36. The nonrejection fractions are approximately 0.85 for Ledoit–Wolf and 0.80 for the asymptotic method, so power is about 0.15 and 0.20. This gap can reflect small-sample approximation and simulation variation; it is not evidence that both have exactly identical finite-sample behavior.

Another reported experiment sets $\Delta=0.05$, $\rho=0$, and $T=36$, obtaining power about 0.055 and a nearly flat p-value histogram. Under the exact null a valid continuous p-value is uniform. Under alternatives with weak standardized signal it can approach that distribution, illustrating how uninformative a single significance decision may be for discovering modest effects. With only 1,000 trials, rejection-frequency Monte Carlo errors should be reported in an independent reproduction; at a 5% rate the standard error is about 0.0069.

The final section derives the p-value density in a simplified unit-variance normal-shift approximation. With $z_p=\Phi^{-1}(1-p/2)$ and $\lambda=\Delta/\hat{SE}$,

$
f_p(p)=\frac{\phi(z_p-\lambda)+\phi(-z_p-\lambda)}{2\phi(z_p)}.
$

At $\lambda=0$ this is one. This derivation applies to that reference family. Knowing the power at a single significance cutoff generally does not determine an entire p-value distribution outside a restricted family; the article's broad suggestion otherwise should not be treated as a distribution-free theorem.

## Critical interpretation and reproducibility boundaries

The article's strongest practical warning is sound: absence of significance cannot establish absence of an economically useful effect, and size-correct robust inference cannot manufacture a long history or a large signal. Its stronger statements need qualification. Low power does not increase a correctly calibrated single test's type-I error by itself. It can worsen the proportion of false discoveries under a prior mixture and encourage repeated searching, but those are additional mechanisms.

Similarly, power is a property of a specified rejection rule under a specified data-generating alternative. It is not fixed by naming a statistic and null alone; different valid procedures can have different power. Low power does not make a valid p-value an invalid estimator, and near-uniform p-values under weak alternatives are an expected feature of difficult testing problems. Confidence intervals remain wide under the same information limitations; they express uncertainty more fully rather than remove it.

Finally, IID-normal simulations cannot establish that a robust time-series bootstrap is unnecessary for skewed, autocorrelated, heteroskedastic fund returns. Correct size and useful power are separate requirements. A reproduction should retain the idealized experiment as a diagnostic, then assess size and power under realistic dependence, stale pricing, heavy tails, alternative effect sizes, and economic selection rules. Those additional results are not supplied by this paper and should not be attributed to it.
