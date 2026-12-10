# Estimating a combined linear factor model

Alvin L. Stroyny, Chapter 10 of Linear Factor Models in Finance, pp. 210-225, stored as a 2005 chapter. Source: [combinedFactorModel_Stroyny_2005.pdf](../../Finance/combinedFactorModel_Stroyny_2005.pdf). The supplied sixteen pages include the complete chapter and references. Main locations: model (10.3), extension (10.4), estimation Sections 10.4-10.7, identification Section 10.8, experiments Section 10.9.

## Why this matters

Observed economic-factor returns, observed firm characteristics, and latent statistical factors encode different information. Fitting them separately can duplicate directions or leave common risk in residuals. Stroyny proposes one combined likelihood and a conditional-maximization algorithm whose steps are ordinary or weighted regressions. The contribution is an estimation framework, not a finding that hybrid models deliver superior out-of-sample portfolio risk forecasts.

The chapter is unusually explicit about a limitation: simulation runs can converge to the same solution, yet actual returns exhibit multiple local likelihood maxima. A sequence of solvable convex regression subproblems does not make the joint factor-estimation problem convex.

## Data, dimensions, and model

Use $n$ dates and $p$ securities, with $Y\in\mathbb R^{n\times p}$. Time is indexed by $i$ and securities by $j$. The combined model is

$
y_i=z_{ai}B_a+z_{bi}B_{bi}+z_{ci}B_c+e_i.
$

The observed economic factors $z_{ai}$ have $q_a$ entries; their constant security loadings are $B_a\in\mathbb R^{q_a\times p}$. Observed firm characteristics $B_{bi}\in\mathbb R^{q_b\times p}$ vary by date; their period-specific factor returns $z_{bi}$ are unknown. Statistical scores $z_{ci}$ and constant loadings $B_c\in\mathbb R^{q_c\times p}$ are both unknown. The characteristics can include lagged technical variables as well as accounting variables.

Economic series and characteristic arrays are treated as fixed inputs. The implemented likelihood assumes independent Gaussian disturbances across dates and securities, with security-specific variances $\sigma_j^2$. It does not impose an asset-pricing restriction on mean returns. An intercept across time can be included as a unit column in $Z_a$; a cross-sectional intercept can be included through a unit exposure row in the fundamental or constrained statistical block. Redundant intercept choices must be avoided.

Treating latent scores as nonstochastic parameters means estimating $n(q_b+q_c)$ score values. This makes residuals directly observable conditional on the fitted parameters, but increases the parameter burden and can drive estimated residual variances to zero. A Gaussian random-factor prior would yield a different likelihood and an actual expectation step; it is discussed as an extension rather than used in the main algorithm.

## Objective and alternating estimation

Apart from constants, the negative Gaussian log likelihood for homoskedastic time variation is

$
L=\frac12\sum_{j=1}^p\left[n\log\sigma_j^2+\frac1{\sigma_j^2}\sum_{i=1}^ne_{ij}^2\right].
$

Let $\Sigma=\operatorname{diag}(\sigma_1^2,\ldots,\sigma_p^2)$ and stack $B_{bci}=[B_{bi}^{\top},B_c^{\top}]^{\top}$. For current $B_a,B_c,\Sigma$, update the row of unknown factor scores by cross-sectional weighted regression:

$
z_{bci}=(y_i-z_{ai}B_a)\Sigma^{-1}B_{bci}^{\top}
(B_{bci}\Sigma^{-1}B_{bci}^{\top})^{-1}.
$

Here $z_{bci}=[z_{bi},z_{ci}]$. The formula requires full row rank in the weighted exposure matrix. Numerically it is a weighted least-squares solve; explicitly forming inverses is unnecessary.

Next form $Q\in\mathbb R^{n\times p}$ with row $z_{bi}B_{bi}$ and $Z_{ac}=[Z_a,Z_c]$. Holding scores fixed, update both constant-loading blocks:

$
\begin{bmatrix}B_a\\B_c\end{bmatrix}
=(Z_{ac}^{\top}Z_{ac})^{-1}Z_{ac}^{\top}(Y-Q).
$

Security-specific constant variance does not change each column's OLS coefficient, since its scalar weight cancels. Recompute residuals and update $\sigma_j^2=n^{-1}\sum_ie_{ij}^2$. Alternate until the likelihood or parameters converge. The chapter gives no precise numerical tolerance or maximum iteration count.

An initialization is OLS on $Z_a$ for $B_a$, positive diagonal variance estimates from total or residual returns, and random $B_c$. If convergence is troublesome, initialize the statistical block from principal components of total or economic-regression residual returns. Compare likelihoods across starts. The CM steps increase the likelihood under exact conditional maximization, but neither monotonicity nor convergence to a stationary point establishes global optimality.

## Known heteroskedasticity

The extension writes $\operatorname{Var}(e_{ij})=v_j\theta_{ij}$ with known positive time-varying scales normalized by $\sum_i\theta_{ij}=n$. Define $\Gamma_j=\operatorname{diag}(\theta_{1j}^{-1},\ldots,\theta_{nj}^{-1})$ and date-specific $\Sigma_i=\operatorname{diag}(v_j\theta_{ij})$.

The factor-score step replaces $\Sigma$ with $\Sigma_i$. Each security's constant-loading update becomes

$
b_{ac,j}=(Z_{ac}^{\top}\Gamma_jZ_{ac})^{-1}
Z_{ac}^{\top}\Gamma_j(y_j-Q_j).
$

For this stated variance model, maximizing the Gaussian likelihood gives $v_j=e_j^{\top}\Gamma_je_j/n$. The printed variance-scale expression around (10.10) has a potentially inconsistent additional normalization involving the all-ones vector. The likelihood-derived update just given states the convention explicitly and avoids silently importing a double division by $n$. The weighting scales are assumed known; the chapter does not estimate an unrestricted variance for each observation.

Heteroskedastic weights can downweight company-specific event outliers if their scales are supplied, but merely naming the extension does not provide a robust estimator. The chapter discusses mixture-normal or iteratively reweighted extensions as future possibilities. No estimated outlier-detection rule or mixture parameters are reported.

## Security-specific response intensities

The extended fundamental contribution is $z_{bi}A_jb_{bij}$, where $A_j$ is a constant $q_b\times q_b$ security-specific matrix. It lets observed characteristics have different response intensity across companies, rather than assuming that industry normalization alone makes their units comparable.

This adds scale indeterminacy between $z_b$ and $A_j$. The proposed normalization sets the cross-security average of each diagonal element of $A_j$ to one. Additional group restrictions can share intensities across industries. Such restrictions and factor rotations are part of identification; an unconstrained algorithm cannot yield a unique economic interpretation merely because it fits returns.

Given $A_j$, score updates use effective fundamental loadings $A_jb_{bij}$, and constant loadings regress returns after subtracting that contribution. Given scores and other loadings, vectorize the intensity matrix. Let

$
h_{ij}=b_{bij}^{\top}\otimes z_{bi},\qquad
h_{ij}\operatorname{vec}(A_j)=z_{bi}A_jb_{bij}.
$

Stack $h_{ij}$ into $H_j$. The third block update is a weighted regression of $y_j-Z_ab_{aj}-Z_cb_{cj}$ on $H_j$:

$
\operatorname{vec}(A_j)=(H_j^{\top}\Gamma_jH_j)^{-1}
H_j^{\top}\Gamma_j(y_j-Z_ab_{aj}-Z_cb_{cj}).
$

This writes the column-vector orientation consistently; the extracted/printed version of (10.22) is awkwardly transposed. Intercept constraints require special treatment because a free intensity can otherwise duplicate a latent factor. The chapter recommends putting the constrained unit exposure in $B_c$ for notational convenience.

## Rotations and identifiable quantities

The statistical block has familiar rotational indeterminacy: $Z_cB_c=(Z_cH)(H^{-1}B_c)$ for invertible $H$. Statistical factors can be orthogonalized and scaled with reciprocal transformations of loadings. They can also be made orthogonal to the observed economic factor series without changing fitted returns, since both loading blocks are constant through time.

The same simple argument does not carry over to fundamental factors whose observed exposure matrices change each date. A rotation mixing their returns with statistical returns generally changes the time pattern of the product. The chapter stresses that a choice of unique rotation is a convention, not a unique discovery of economically named latent factors. Likelihoods, fitted returns, and residual variances are more suitable objects for comparing starts than raw unaligned factor scores.

## Simulation and actual-return evidence

The simulations begin with $n=100$, $p=50$, $q_a=2$, $q_b=2$, and $q_c=3$. The first economic column and one statistical exposure row are units; disturbances are homogeneous. One dataset scales residual variance to an average multiple correlation coefficient of 0.85, and another to 0.27. The chapter calls these multiple correlation coefficients; they should not automatically be relabeled $R^2$.

Initial residual standard deviations are drawn uniformly from 1 to 6, and unconstrained statistical loadings from standard normal draws. With fifty securities, at least one residual variance tends to converge to zero. Increasing to 200 securities gives convergence to the same likelihood across 200 starts, averaging about twenty iterations in the high-correlation case and sixty in the lower-correlation case. A common rotation makes factor covariance structures comparable. The exact generating coefficient arrays, random seeds, and convergence tolerance are not supplied.

The historical exercise uses daily returns on 500 stocks for 499 days. The economic block contains a constant and an equally weighted return index; the fundamental/technical exposure is each stock's previous-day return. The statistical block has three factors, one with unit exposure and two unconstrained. Four of ten starts reach log likelihood 237263.1765710403 and six reach 237219.4498132423. Residual-variance and residual-PCA initialization reaches the larger observed value. The experiment therefore directly exhibits local maxima; the author does not assert that the larger is globally optimal.

The stock identities, market, dates, data vendor, missing-return filters, and exact estimation tolerance are absent. There is no train/test split, risk-forecast loss, trading portfolio, transaction cost, or comparison of realized tracking error. The experiments test algorithm behavior, not economic superiority.

## What a replication should preserve

A prototype can reproduce the model and alternating regressions from the stated likelihood, with explicit rank checks, positivity handling, identification constraints, and likelihood comparisons. Exact numerical experiments cannot be recreated without their data-generation arrays or historical panel. Missing-data EM, random-factor priors, estimated variance mixtures, and a forecast-validation study are proposed extensions, not completed results.

The method's practical attraction is that all three factor information sources enter one fitting problem. Its main risks are overfitting through many latent scores and intensity parameters, multicollinearity, boundary variances, and local optima. A successful in-sample likelihood fit is the beginning of a risk-model validation exercise, not its conclusion.
