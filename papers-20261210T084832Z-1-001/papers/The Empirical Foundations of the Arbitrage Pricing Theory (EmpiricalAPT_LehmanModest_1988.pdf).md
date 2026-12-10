# The Empirical Foundations of the Arbitrage Pricing Theory

**Authors:** Bruce N. Lehmann and David M. Modest. **Publication:** *Journal of Financial Economics* 21 (1988), 213–254; final version received January 1988. **Source:** [original PDF](<../../Finance/EmpiricalAPT_LehmanModest_1988.pdf>), 42 pages. References below give journal pages, with PDF page in parentheses where useful. This note concerns the supplied published paper, not the separate companion manuscript on optimal basis-portfolio construction.

## Why this matters

A statistical factor model can fit covariance well while failing to price expected returns. Conversely, factors can explain some characteristic portfolios without spanning the full mean–variance frontier. Lehmann and Modest build an empirical design that distinguishes those questions and makes estimated factors compete against anomalies that reject ordinary market-index models.

The paper's practical contribution is methodological: use a relatively large cross-section to estimate common risks, construct diversified factor-mimicking portfolios, and then test pricing restrictions on characteristic portfolios without fitting the factor risk premiums directly to those same anomalies. In their 1963–1982 sample, the approach largely accommodates dividend-yield and own-variance portfolios but fails on size portfolios. Tests also reject the stronger proposition that the basis portfolios alone span the efficient frontier.

These are historical in-sample asset-pricing tests. They are not an out-of-sample trading strategy, an identification of economic shocks, or a definitive rejection of every no-arbitrage version of APT. The assumptions needed to pass from an approximate pricing statement to an exact, statistically testable model are central to the interpretation.

## The theoretical restriction being tested

The return-generating process is

$
R_{it}=E_i+\sum_{k=1}^{K}b_{ik}\delta_{kt}+\epsilon_{it},
$

where factors have zero mean, idiosyncratic returns have zero mean and finite variance, and residual dependence is sufficiently limited for diversified portfolios to eliminate residual risk as the number of securities grows. Normalize factor covariance to the identity and impose zero covariance between factors and residuals. In matrix notation,

$
\Sigma=BB'+\Omega.
$

An approximate factor structure need not make $\Omega$ diagonal. The important asymptotic condition discussed by the authors is bounded residual eigenvalues, so residual risk does not become another pervasive factor. Diagonality is an estimation approximation introduced later.

Ross's no-arbitrage logic yields an approximately linear expected-return relation,

$
E_i\approx\lambda_0+\sum_{k=1}^{K}b_{ik}\lambda_k.
$

The intuition is that widespread substantial pricing errors would permit a diversified zero-cost position with nonzero expected profit and vanishing risk. A few exceptional mispriced securities are different: exploiting them can leave concentrated idiosyncratic risk. The argument therefore does not automatically imply that every asset has exactly zero pricing error. An unrestricted approximation error gives no precise null hypothesis for the finite-sample tests used here.

The authors adopt additional conditions for **exact factor pricing**. Their discussion invokes the existence of a well-diversified risky portfolio on the relevant mean–variance frontier. Rejecting their test means rejecting the joint package of exact pricing, factor measurement, and statistical assumptions, not disproving the weaker asymptotic no-arbitrage intuition.

### Spanning versus intersection

Sections 2.2–2.3 distinguish cases according to the limiting minimum-variance portfolio. If a limiting riskless portfolio exists, the pricing intercept can equal the riskless rate, and the risky basis portfolios plus that asset span the frontier. If the limiting minimum-variance portfolio remains risky but is well diversified, the basis portfolios themselves can span the frontier. If it retains idiosyncratic risk, an efficient diversified combination of the basis portfolios can exist without the basis portfolios spanning the whole frontier.

Finite cross-sections cannot resolve all limiting cases. The empirically useful comparison is therefore between a raw-return spanning formulation and a formulation with an unrestricted pricing intercept and an additional orthogonal portfolio. Let $f_t$ denote returns on $K$ invested basis portfolios. Under the stronger formulation, asset returns satisfy

$
R_{it}=b_i'f_t+\epsilon_{it},\qquad \mathbf1_K'b_i=1.
$

A regression intercept of zero tests the mean restriction; the additional coefficient-sum restriction tests a necessary implication of spanning. Under the alternative formulation,

$
R_{it}=R_{zt}+b_i'(f_t-\mathbf1_KR_{zt})+\epsilon_{it},
$

where $R_{zt}$ is the return on the minimum-variance portfolio orthogonal to the common factors. Subtracting its realized return from the stock and basis portfolios produces a regression whose intercept should be zero under exact pricing. The slope sum need not equal one.

Thus the unrestricted APT pricing intercept $\lambda_0$ is not the same object as an anomalous regression alpha. Nor is the empirical orthogonal portfolio automatically a Treasury bill.

## Estimating the common factor space

The empirical work uses maximum-likelihood factor analysis with a diagonal residual covariance estimate $D$. With sample covariance $S$, the Gaussian likelihood is, apart from constants,

$
\ell(B,D)=-\frac{T}{2}\left[\log|BB'+D|+\operatorname{tr}\{S(BB'+D)^{-1}\}\right].
$

The use of $D$ rather than the full $\Omega$ ignores residual correlations. Under suitable approximate-factor conditions, consistent estimation of the factor space can still be possible as the cross-section grows; the paper does not claim that the finite-sample residual covariance is literally diagonal.

Conventional maximum-likelihood routines then made large cross-sections costly. The authors use the expectation–maximization algorithm for factor analysis, referring to Rubin and Thayer. They estimate models with 5, 10, and 15 factors rather than selecting a single factor count by a reported information criterion. Rotation does not identify unique economic factors; the relevant object is the span of the common risks. This also explains why comparing individual numbered factor premiums across separately rotated estimates is inappropriate.

For a modern reconstruction of the cited EM method, centered observations $x_t$ and a latent standard-normal factor give posterior covariance $C=(I+B'D^{-1}B)^{-1}$ and posterior mean $z_t=CB'D^{-1}x_t$. Their sufficient statistics update $B$ by regressing $x_t$ on the conditional factor moments and update $D$ using the diagonal expected residual second moment. These are standard implementation equations implied by the Gaussian model, not numerical settings supplied by this article. The source does not disclose its initial values, stopping rule, positive-variance floor, exact rotation convention, or random seed. Those omissions prevent bit-for-bit replication and should be recorded rather than filled with alleged author choices.

## Constructing diversified basis portfolios

A natural factor estimator uses cross-sectional weighted least squares. Given loadings $B$ and diagonal residual covariance $D$, its portfolio-weight matrix is

$
W_{WLS}=D^{-1}B(B'D^{-1}B)^{-1},\qquad W_{WLS}'B=I_K.
$

With the true full residual covariance, the analogous GLS estimator is minimum-variance linear unbiased. In applications, replacing that covariance by a diagonal estimate makes “WLS” the more accurate description.

The problem is estimation error in $B$. WLS places weight on apparently informative large loadings, some of which may be large because they are noisy. Requiring unit sensitivity can also create extreme long and short weights under the factor normalization used in estimation. A mathematically normalized factor portfolio need not be a diversified invested portfolio.

The authors instead minimize estimated idiosyncratic risk for each invested basis portfolio. For factor $j$, choose

$
\min_{w_j}w_j'Dw_j
\quad\text{subject to}\quad
\mathbf1'w_j=1,\quad b_k'w_j=0\ \text{for every }k\ne j.
$

Its own-factor loading $b_j'w_j$ is unrestricted. This is equation 9, p. 224. It requires orthogonality to other estimated factors and a dollar net investment, not unit sensitivity to the target factor. Long and short positions are permitted; there is no reported gross-exposure cap.

A convenient explicit solution is obtained by defining $A_j=[\mathbf1,b_1,\ldots,b_{j-1},b_{j+1},\ldots,b_K]$ and $c=(1,0,\ldots,0)'$:

$
w_j=D^{-1}A_j(A_j'D^{-1}A_j)^{-1}c.
$

This formula requires a nonsingular constraint matrix. Numerical conditioning and the magnitude of the resulting own-factor loading should be checked. Replacing an inverse with regularization changes the original design and must be labeled as an extension.

The approach sacrifices some information in the target loading to reduce concentration induced by measurement error. Footnote 19 reports average sums of squared weights, per factor, of 0.016, 0.022, and 0.025 for the 5-, 10-, and 15-factor minimum-idiosyncratic-risk constructions. The corresponding WLS figures are 0.659, 72.689, and 255.234. These are concentration diagnostics, not percentages of annual risk. The very large WLS figures illustrate why a unit-loading normalization can generate implausibly concentrated reference portfolios.

For the excess-return specification, the authors subtract the same orthogonal portfolio from all basis returns. Those excess returns coincide, up to proportionality, with factor coefficients from a WLS cross-sectional regression that includes a constant. Consequently, the distinction between the two basis-weighting procedures mainly affects the raw-return version in this application; it is not a universal equivalence when Treasury bills replace the constructed orthogonal portfolio.

## Building the orthogonal return series

The orthogonal portfolio solves

$
\min_{w_z}w_z'Dw_z
\quad\text{subject to}\quad B'w_z=0,\quad\mathbf1'w_z=1.
$

With $A_z=[\mathbf1,B]$, its solution has the same constrained quadratic form as above. In a finite estimated model this is an estimated factor-neutral portfolio, not proof of population orthogonality or absence of residual risk.

Section 3.2.2 explains why the authors subtract its **realized returns** instead of its sample mean. If estimated neutrality leaves factor exposure, subtracting the same realized portfolio from test and basis returns can absorb the exposure through transformed regression slopes. Merely subtracting its average return can distort the intercept because that average includes factor compensation. The reverse concern arises if the portfolio has no factor risk but retains excessive residual noise: subtracting a noisy realized return can then be inferior to using its mean.

Their choice assumes that diversification makes excess residual risk small enough for the first concern to dominate. It is a judgment about the quality of the constructed portfolio, not an algebraic guarantee in every finite sample. Selected tests using the orthogonal portfolio's sample mean give similar size-related results, but those tests ignore estimation error in that mean.

## Data and experimental design

The source uses CRSP listed NYSE and AMEX equities over four nonoverlapping five-year blocks: 1963–1967, 1968–1972, 1973–1977, and 1978–1982. Within each block it retains only continuously listed securities with no missing returns. The resulting universe sizes are 1,001, 1,359, 1,346, and 1,281. The authors explicitly acknowledge but do not correct the selection bias from this requirement. A reproduction must not describe the sample as free of survivorship bias.

The daily observation counts are 1,259, 1,234, 1,263, and 1,264 (p. 227, PDF 15). Each five-year block has 260 weekly test observations. Securities are randomly reordered to avoid alphabetical clusters in the source file, and the first 750 enter factor estimation and basis construction. The remaining sets contain 251, 609, 596, and 531 securities and support separate-asset tests.

The principal procedure estimates covariance and factor loadings from **daily** returns but tests pricing with **weekly** returns. Weeks run from the first trading day after Tuesday to the last trading day before Wednesday, usually Wednesday through Tuesday. Individual and CRSP market-index weekly returns are obtained by compounding daily returns over those dates. Some endpoint observations are dropped to preserve the convention. This timing is intended to reduce holiday and day-of-week complications. It does not fully eliminate nonsynchronous trading or bid–ask effects.

Basis portfolio weekly returns equal the dot product of fixed estimated weights and constituent weekly returns. Estimation and testing use the same five-year block, under a stationarity assumption. It would be incorrect to call the procedure a rolling forecast trained only on data available before each tested week. Constant portfolio-weight arithmetic also differs from simply buying the initial holdings and allowing weights to drift for five years.

Test portfolios are formed using characteristics measured before each block. Size is market value at the end of the preceding test period. Dividend yield and own return variance use the preceding year, with own variance calculated from daily returns. Stocks are divided into approximately equal-count groups; returns within each group are equally weighted. Dividend sorts reserve one group for zero-dividend stocks and split dividend payers into the remaining groups. The main results report 5 and 20 portfolios; 10-portfolio results were similar and are omitted for space. Exact tie handling, missing-characteristic treatment, dividend adjustments, and detailed within-portfolio rebalancing conventions are not fully specified.

Robustness checks change the factor-estimation frequency to weekly or monthly, remove January returns from the size tests, and exclude all 750 factor-estimation securities from test portfolios. The last check separates assets but not calendar time; it is cross-sectional validation, not a future holdout. The January-excluded tests have 235 weekly observations, despite generic captions sometimes retaining the full-sample count. Statistical replication should use the actual regression rows, not a copied caption.

## Reconstructing the joint tests

Let $y_t$ contain $P$ test-portfolio returns, either raw or relative to $R_{zt}$; let $g_t$ contain the corresponding $K$ basis returns. Estimate the multivariate regression

$
y_t=\alpha+Bg_t+e_t.
$

The pricing null is $\alpha=0$. Equation 6 is a multivariate F test under the paper's normality assumptions. A normalization-explicit implementation avoids confusion between covariance denominators. Form $X=[\mathbf1,G]$, residual cross-product $Q=\widehat E'\widehat E$, and $c_0=[(X'X)^{-1}]_{00}$. Then the conventional Gaussian regression test is

$
F_\alpha=\frac{T-K-P}{P}\frac{\hat\alpha'Q^{-1}\hat\alpha}{c_0},\qquad F_\alpha\sim F_{P,T-K-P}.
$

Equivalently, using residual covariance $Q/(T-K-1)$ and factor covariance with divisor $T$ yields the familiar correction involving $1+\bar g'S_g^{-1}\bar g$. Mixing divisors silently changes the statistic.

For the slope-sum restriction define $v=\widehat B\mathbf1_K-\mathbf1_P$, $h=(0,\mathbf1_K')'$, and $c_h=h'(X'X)^{-1}h$. Applying the same linear-hypothesis construction gives

$
F_{sum}=\frac{T-K-P}{P}\frac{v'Q^{-1}v}{c_h}.
$

This makes the finite-sample normalization explicit when reconstructing the restriction studied in equation 8. Mean–variance spanning requires the appropriate mean restriction as well as the slope restriction; passing a slope test alone is insufficient.

For four-block summaries, the authors approximate each numerator-degrees-of-freedom times F statistic by a chi-squared variable and sum across blocks. APT pricing tests with $P$ portfolios therefore use $4P$ aggregate degrees of freedom. Market-index efficiency tests have different zero-beta restrictions, with $P-1$ numerator degrees of freedom per block. Do not substitute the APT intercept-zero test mechanically for the market-index test.

The article does not provide heteroskedasticity/autocorrelation-robust replacements, bootstrap uncertainty for estimated factors, or multiple-testing adjustment. Gaussian F probabilities condition on assumptions that can fail for weekly stock returns and generated regressors. Report this dependence alongside the results.

## Results: size remains the decisive failure

Table 1 shows strong rejection using five size portfolios. The following aggregate statistics combine the four blocks and use 20 degrees of freedom for the APT rows.

| Factor count | Raw-return pricing chi-squared | Reported p-value | Excess-return pricing chi-squared | Reported p-value |
|---|---:|---:|---:|---:|
| 5 | 61.88 | 0.0000036 | 56.68 | 0.000023 |
| 10 | 54.99 | 0.000041 | 56.31 | 0.000026 |
| 15 | 49.16 | 0.00029 | 51.46 | 0.00014 |

Changing factor-estimation frequency does not remove the problem. Excluding January weakens but does not eliminate five-portfolio aggregate rejection: Table 3 reports raw/excess statistics 42.08/42.76 for five factors, 34.24/35.14 for ten factors, and 32.26/32.96 for fifteen, with reported probabilities about 0.002–0.04.

The pattern is not confined to positive alphas on the smallest firms. The fourth size quintile also tends to lie above the pricing relation, while the largest firms lie below it. Regressions of the value-weighted index on the basis portfolios give annualized intercepts approximately −2.5% to −4.5% in all but the first block (p. 242). Those are annual units; the primary tests use weekly observations.

Using twenty size portfolios often **fails** to reject. For example, aggregate five-factor raw/excess probabilities are 0.03/0.11, while ten- and fifteen-factor specifications are less significant. This does not show that finer sorting cures the anomaly. More test assets add joint-test dimensions and residual estimation noise, reducing power against an alternative concentrated in particular parts of the size distribution. The paper also finds that estimating premiums directly from the size portfolios can erase rejection, illustrating the danger of fitting the model to the very anomaly used to judge it.

The separate-asset tests in Table 6 weaken size rejection: the five-factor raw-return aggregate statistic is 34.35, p about 0.02, and the excess-return statistic is 28.77, p about 0.09; higher-factor cases are not rejected conventionally. The authors attribute some weakening to fewer very small firms. This is a qualification to the overall size conclusion, not an independent decisive validation of the model.

## Dividend yield and own variance fare better

Table 4 contrasts APT with market proxies on dividend portfolios. For five portfolios, the aggregate CRSP equally weighted market test has statistic 86.08 and a very small probability; the value-weighted market test has 30.15, p about 0.02. Five-factor APT gives 27.48, p 0.12, for raw returns and 25.99, p 0.17, for excess returns. The larger-factor models likewise do not reject at 5% in aggregate, although some early-block results and raw-return aggregate probabilities are closer to the threshold.

Table 5 gives a similar message for own variance. With five portfolios, market-proxy statistics are 81.71 and 30.17; their APT counterparts are substantially smaller. Five-factor raw returns give 28.88, p about 0.09, and excess returns 22.96, p 0.29. Ten-factor raw/excess statistics are 18.80/18.30, with probabilities 0.53/0.57; fifteen-factor figures are 17.84/18.54, with probabilities 0.60/0.55. Many twenty-portfolio probabilities are even larger.

The appropriate statement is that these tests find much less residual pricing evidence for dividend yield and own variance after common-factor adjustment than after market-index adjustment. Failure to reject is not proof that every intercept is economically zero, and some individual patterns persist. In particular, dividend-related intercepts retain a weaker ordered pattern and high-own-variance portfolios can have imprecisely estimated residual means.

Table 7 examines factor mean returns jointly. Raw-return aggregate statistics are strongly significant: 77.69, 121.29, and 149.60 for 5, 10, and 15 factors. A useful qualification is that the five-factor **excess-return** statistic is 22.08 with reported p-value 0.34; the ten- and fifteen-factor excess-return counterparts, 73.83 and 94.10, are significant. Thus the prose's broad description of highly significant factor means should not be applied to every normalization and specification.

## Frontier spanning and the orthogonal portfolio

Table 8 rejects the stronger spanning restrictions across many characteristic sets. For example, the five-factor raw-return aggregate coefficient-sum statistics are 127.37 for size, 109.40 for dividend yield, and 102.48 for own variance. Excess-return versions produce still larger statistics. Raising the factor count softens some raw-return tests, but the broader evidence remains unfavorable to spanning, particularly with more test portfolios. This is distinct from the relatively favorable mean-pricing tests for dividend and variance portfolios.

Table 9 compares monthly orthogonal-portfolio returns with one-month Treasury bills; monthly data are used because reliable weekly Treasury bill rates were not available for the comparison. Orthogonal portfolios have monthly standard deviations roughly 1.4%–2.2%, much higher than bill-return volatility. Their means are generally positive after the first block and often statistically distinguishable from zero.

Their mean differences from bills are much less decisive. Aggregate zero-difference test statistics are 6.08, 6.36, and 7.99 with four degrees of freedom, giving probabilities approximately 0.19, 0.17, and 0.09 for the three factor counts. Differences are negative in the first and last blocks and positive in the middle blocks. This is consistent with an economically nonzero pricing intercept but does not establish equality to the riskless rate. Nor does similarity in means make a volatile orthogonal portfolio riskless.

## Interpretation and reproducibility limits

A plausible alternative to declaring exact pricing false is that the estimated factor space misses a risk borne mainly by very small firms. A factor with weak loadings on most listed stocks but a large premium can be hard to recover from a broad covariance matrix. Increasing the number of common statistical factors need not identify it reliably. This is the paper's proposed explanation, not a separately estimated small-firm factor result.

A reproduction should therefore preserve the three layers of the experiment: estimate the common space from the specified 750-stock cross-section, construct invested and orthogonal portfolios with the stated constraints, and test characteristic portfolios with both mean and slope restrictions. It should report survivor selection, same-period estimation, conditioning of the portfolio solutions, actual weekly counts, and normalization choices. The absent random seed, original factor files, EM settings, and detailed characteristic conventions limit exact numerical recovery.

The durable lesson is that factor estimation, investment normalization, anomaly selection, and test power are inseparable in empirical pricing work. This study provides evidence that common risks capture much of two characteristic effects, while size exposes a remaining failure and efficient-frontier spanning is too strong. It does not identify the economic content of the latent risks or establish that the resulting portfolios would earn implementable profits after costs.
