# Fermat, Schubert, Einstein, and Behrens-Fisher: The Probable Difference Between Two Means When σ₁² ≠ σ₂²

Shlomo S. Sawilowsky, *Journal of Modern Applied Statistical Methods* 1(2), Fall 2002, pp. 461–472. Source: [ttest_Sawilowsky_2002.pdf](../../Finance/ttest_Sawilowsky_2002.pdf). The title's symbols are restored from the printed PDF; extraction renders them incorrectly. The paper concerns applied psychology and education, with a small Monte Carlo illustration and a historical/methodological argument.

## Why this matters

A test can answer the wrong scientific question even when its reference distribution is calculated carefully. Sawilowsky argues that applied researchers should distinguish a mean shift from a treatment that changes both mean and variability, rather than concentrate almost exclusively on the classical unequal-variance mean-comparison problem. He also criticizes choosing a mean test after first testing variance equality.

The useful contribution is this separation of estimands and testing procedures. Several stronger claims in the article, including the asserted practical irrelevance of Behrens–Fisher and the interpretation of its simulation's experiment-wise error rate, require caution. The note distinguishes what the source reports from what follows mathematically, rather than treating a polemical conclusion as an established general result.

## The unequal-variance mean problem

For independent groups with means $\mu_1,\mu_2$ and unknown variances $\sigma_1^2,\sigma_2^2$, the Behrens–Fisher problem tests a mean difference without assuming equal variances. In modern standard notation, the familiar separate-variance statistic is

$
t_W=\frac{\bar X_1-\bar X_2-\Delta_0}{\sqrt{s_1^2/n_1+s_2^2/n_2}},
$

with Welch–Satterthwaite approximate degrees of freedom

$
\nu=\frac{(s_1^2/n_1+s_2^2/n_2)^2}{(s_1^2/n_1)^2/(n_1-1)+(s_2^2/n_2)^2/(n_2-1)}.
$

Here $s_i^2$ is the usual unbiased sample variance. This is a clarification of the common frequentist formulation, not a literal reproduction of every historical fiducial convention printed in equation 2. The article distinguishes fixed unknown population parameters with random sample statistics from Fisher's fiducial treatment and Bayesian inverse-probability arguments. Similar-looking formulas need not embody the same inferential claim.

By contrast, a pooled-variance test uses

$
s_p^2=\frac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2},\qquad t_P=\frac{\bar X_1-\bar X_2-\Delta_0}{s_p\sqrt{1/n_1+1/n_2}}.
$

Its exact normal-theory reference distribution assumes a common variance. Unequal group sizes and variances can interact unfavorably. Nonnormality and long tails introduce another dimension of robustness beyond variance heterogeneity. The paper reviews many proposed corrections and emphasizes evaluating actual finite-sample error and power, rather than relying solely on asymptotic elegance.

## Hypotheses and the author's proposed change of focus

Table 1 separates known-variance $Z$ tests, one- and two-sample location-shift tests, unequal-variance mean tests, and simultaneous location/scale changes. For the last category it prints a joint null of equal means and equal variances, with an alternative in which both differ.

That alternative is narrower than the logical complement of the joint null. Rejecting “equal means and equal variances” can be caused by a difference in either component; it does not prove that both changed. A test claiming that both effects are present needs an explicit conjunction criterion or separate inferential evidence. This logical distinction matters when interpreting the proposed joint procedures.

The author argues that interventions often make groups more homogeneous or more heterogeneous while shifting their mean, and reports not encountering convincing equal-mean/unequal-variance examples in large psychology/education datasets. He cites 440 datasets in that discussion. This is an empirical and disciplinary judgment, not a theorem making heteroskedastic mean inference irrelevant. Under a null hypothesis, unequal variances can be nuisance parameters even if exact population equality of means is not directly observable in a finite dataset. A null's calibration remains meaningful without requiring an applied dataset that proves its exact truth.

The historical analogies to unfinished mathematical, musical and physical problems motivate the article's rhetoric but contribute no statistical identification or test calibration. The substantive question is which scientific change the investigator wants to detect and which assumptions justify the procedure.

## Small Monte Carlo experiment

The new numerical illustration uses two independent groups with $n_1=n_2=5$, nominal level 0.05 and 100,000 repetitions. Data are drawn from either a normal distribution or chi-square with two degrees of freedom. A constant location shift $c$ creates alternatives while preserving scale. Normal shifts are 0, 0.95 and 2.0; chi-square shifts are 0, 1.5 and 3.5. The note below uses the table's left/right tail labels without assuming that the shifts are standardized equally across distribution families.

The program is written in Fortran. For each replication, the comparison records an unconditional pooled test, a pooled test used conditionally on a nonrejected variance $F$ test, and the variance test's rejection rate. The source does not provide the program, random generator, seed, normal-population location/scale normalization, exact variance-test tail allocation or a complete specification of what happens after variance rejection. These omissions limit exact numerical replication.

Table 2 reports:

| Distribution and shift | Unconditional left | Unconditional right | Conditional left | Conditional right | Variance-test rejection under zero shift |
|---|---:|---:|---:|---:|---:|
| Normal, 0 | 0.025 | 0.025 | 0.023 | 0.023 | 0.051 |
| Normal, 0.95 | 0.000 | 0.265 | 0.000 | 0.252 | — |
| Normal, 2.0 | 0.000 | 0.790 | 0.000 | 0.750 | — |
| Chi-square(2), 0 | 0.023 | 0.019 | 0.015 | 0.013 | 0.172 |
| Chi-square(2), 1.5 | 0.000 | 0.252 | 0.000 | 0.202 | — |
| Chi-square(2), 3.5 | 0.000 | 0.735 | 0.000 | 0.632 | — |

Because both groups come from the same family and scale before a location shift, the variance-equality null remains true in this illustration. The normal-theory $F$ test rejects it much more frequently under the skewed chi-square distribution, 17.2% rather than about 5.1%. That supports the warning that the variance pretest itself is sensitive to nonnormality.

## What the reported error and power comparisons mean

The author adds the variance-test rejection rate to the displayed conditional mean-test tails: $0.051+0.023+0.023=0.097$ under normality and $0.172+0.015+0.013=0.200$ under chi-square. He calls these experiment-wise Type I rates, nearly twice and four times the nominal level.

Those sums concern a procedure that counts a variance rejection as an error alongside a conditional mean rejection, apparently with mean-test branches recorded on disjoint events. They do **not** by themselves establish the Type I error rate of the usual complete rule “use pooled $t$ if the variance test passes, otherwise use Welch.” That rule's false mean-rejection probability also requires the mean-test outcomes on the variance-rejected branch. The table does not show them. Nor is it valid to add marginal rejection probabilities indiscriminately if their events overlap. This is a material limit on the article's broad interpretation.

The displayed conditional right-tail detection rates are lower than unconditional ones: 0.265 to 0.252, and 0.790 to 0.750 under normality; 0.252 to 0.202, and 0.735 to 0.632 under chi-square. Relative declines are approximately 4.9%, 5.1%, 19.8% and 14.0%, respectively. These reproduce the source's stated approximate losses. If the conditional columns count rejection only on the passed-pretest branch, a reduction partly reflects excluding that branch rather than a full comparison of two complete mean-testing procedures. The source's denominator and branch accounting need to be fixed before calling this the total power loss of switching.

The footnote explicitly says shifts were not chosen to create equal standardized effect sizes across families. The normal and chi-square alternative rows therefore are not a controlled cross-distribution power comparison at one common effect size. With 100,000 independent replications, a rejection probability near 0.05 has Monte Carlo standard error about $\sqrt{0.05(0.95)/100000}=0.00069$; this is a calculated simulation-precision diagnostic, not an uncertainty estimate printed by the author. It does not address missing design details or real-data validity.

## Procedures for simultaneous location and scale changes

The article reviews O'Brien's generalized test. Regress a binary group indicator on the observed outcome $w$ and its square:

$
\hat y=\beta_0+\beta_1w+\beta_2w^2.
$

A two-degree-of-freedom test of $\beta_1=\beta_2=0$ can detect differences associated with both first- and second-order distribution features. Logistic regression is mentioned as an alternative. A sequential version checks whether the quadratic term is near zero, then switches to a one-predictor test. The text's reduced-model null is printed as $\beta_0=0$; for association between group and outcome, the relevant slope null is $\beta_1=0$. The intercept tests group prevalence, not the treatment contrast. This is an explicit correction of the printed statement.

The author notes that the sequential choice itself inflates error and cites two remedies: an approximate two-thirds-alpha rule and Blair's corrected critical-value table. This paper does not reproduce that table or a complete implementation of its correction. A reader cannot reconstruct a fully calibrated generalized test solely by using ordinary regression $p$ values after selection.

Brownie–Boos–Hughes-Oliver's modified statistic replaces pooled variance with control-group variance:

$
t^*=\frac{\bar X_1-\bar X_2}{\sqrt{s_1^2(1/n_1+1/n_2)}},
$

where group one is control and the discussed reference degrees of freedom are $n_1-1$. The PDF prints a product $(1/n_1)(1/n_2)$ under the square root in equation 6. The sum above is the variance-of-a-difference scaling under the control-variance construction; it is an explicit reconstruction, not a literal transcription of that incorrect sample-size scaling. The exact original Brownie–Boos–Hughes-Oliver definition should be checked before implementing this secondary account. It targets situations where treatment can increase variability. The article reports from earlier simulations that the uncorrected procedure is not robust to nonnormality and does not naturally accommodate decreasing scale.

Permutation analogues, including $pF^*$ and $pF^*_{min}$, are reviewed as corrections. The latter uses the smallest-variance group as the control-like denominator. Exact permutation validity requires the null/randomization structure that justifies relabeling; equal means alone does not guarantee exchangeability under heterogeneous distributions. The source refers to earlier papers for statistic definitions, critical values and randomization details. It does not provide enough information to implement all those procedures faithfully here. Re-selecting the minimum-variance group inside every permutation would also be an essential convention to establish rather than silently choose.

## Rank tests and scope of the claims

The review mentions trimmed-mean procedures, modified likelihood estimators and rank-based alternatives. It reports favorable Wilcoxon power in certain nonnormal location-shift settings and encourages its use in psychology/education. A rank-sum test does not universally test equality of arithmetic means under arbitrary unequal shapes and scales. Its estimand and null depend on the distributional assumptions. Replacing every unequal-variance mean comparison with a rank test would therefore change the question in some applications.

Likewise, the source's small-sample robustness claims are conditional on distribution shapes, balanced samples and tail choices reviewed from other studies. They are not a guarantee that thirty observations solve heavy-tail or dependence problems. Financial return series, in particular, can be serially dependent and conditionally heteroskedastic; this independent-groups simulation does not validate a daily-return $t$ statistic or a strategy Sharpe test.

## Reproduction boundary and takeaway

The small simulation can be approximately reconstructed from the stated families, shifts, sample sizes and repetitions, but exact table reproduction requires the omitted program and branch definitions. The joint tests require the cited original methods and corrected reference values. The paper supplies no financial universe, trading costs, return model or portfolio experiment.

Its useful lesson is to state whether the scientific target is a mean change, a distributional change or evidence that both location and scale changed, and to evaluate the **whole** data-dependent procedure under that target. The article's claim that Behrens–Fisher is practically irrelevant is an opinion tied to its disciplinary experience. Its numerical warning about preliminary testing is worth examining, but the printed error-rate sums should not be mistaken for a demonstrated calibration of every pooled-versus-Welch switching rule.
