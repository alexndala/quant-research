# Multivariate Distributions

Rüdiger Frey, encyclopedia entry, five supplied pages; publication year is not shown in the file. [Source PDF](<../../Finance/EncyclopediaQuantFinance/MultivariateDistributions.pdf>). The exposition draws principally on McNeil, Frey and Embrechts's 2005 *Quantitative Risk Management*. This is a mathematical overview, without a new empirical dataset or backtest. Equation references below are to the entry; additional derivations are identified as reconstructions.

## Why this matters

A portfolio risk engine needs a joint distribution, not just separate return histograms. Marginal distributions do not determine the probability of simultaneous losses. Gaussian dependence is convenient for linear aggregation and conditioning, but a shared random volatility scale creates dependence that correlation alone cannot capture. The entry builds the model ladder from Gaussian vectors to variance mixtures, Student distributions, skewed mean–variance mixtures and the broader elliptical family.

For implementation, the central distinctions are covariance versus scatter, independent scales versus a common scale, finite-moment requirements, and unconditional versus conditional distributions. Confusing any of them can change portfolio tail risk even if every standalone variance appears correct. The article synthesizes established theory rather than proposing a newly estimated model.

## Joint distributions, conditioning and the computational object

For $X\in\mathbb R^d$, the joint distribution is $F(x)=\Pr(X_1\leq x_1,\ldots,X_d\leq x_d)$. Marginals follow by sending all other coordinates to infinity. Conversely, knowing every marginal does not determine $F$: a dependence model is still required. If a joint density exists, partitioning $X=(X_A',X_B')'$ gives $f_{B|A}(b|a)=f(a,b)/f_A(a)$ wherever the denominator is positive. This does not mean that conditioning a continuous variable uses a positive point probability; it uses a regular conditional distribution represented by that density ratio.

When moments exist, affine transformations obey

$
E[BX+c]=BE[X]+c,\qquad \operatorname{Cov}(BX+c)=B\operatorname{Cov}(X)B'.
$

These identities, equations (5)–(6), do not require normality. The characteristic function $\phi_X(t)=E[e^{it'X}]$ exists even when means or covariance matrices do not. It is consequently a more general way to specify the distribution than a moment pair.

Covariance must be positive semidefinite. A standard Cholesky factor requires positive definiteness. Perfectly redundant factors can produce a valid singular distribution but prevent ordinary inversion and a full-dimensional density. Adding an arbitrary diagonal adjustment changes the model; a rank-revealing factorization is a different, potentially preferable response when singularity represents a genuine identity.

## Gaussian model and its exact aggregation properties

Equations (8)–(11) define $X=\mu+AZ$, with independent standard normal coordinates in $Z$ and $\Sigma=AA'$. The characteristic function is

$
\phi_X(t)=\exp\left(it'\mu-\frac12t'\Sigma t\right).
$

For nonsingular $\Sigma$, its density is

$
f_X(x)=\frac{\exp[-(x-\mu)'\Sigma^{-1}(x-\mu)/2]}{(2\pi)^{d/2}|\Sigma|^{1/2}}.
$

A practical simulation draws one independent standard normal vector per scenario and multiplies by a factor $A$ of the covariance matrix. Correlation is not inserted by correlating random seeds or by separately scaling already correlated coordinates. An affine exposure $Y=BX+c$ remains Gaussian with mean $B\mu+c$ and covariance $B\Sigma B'$.

For linear loss $L=a'X+b$, this immediately supplies its mean and variance: $m=a'\mu+b$, $s^2=a'\Sigma a$. Its upper quantile is $m+s\Phi^{-1}(\alpha)$. That formula is a reconstruction of the risk-management use described in the article, not a fitted forecast. A nonlinear instrument needs revaluation or a controlled approximation before this linear-loss formula is appropriate.

For a block covariance matrix, equation (12) gives

$
X_B\mid X_A=x_A\sim N\left(\mu_B+\Sigma_{BA}\Sigma_{AA}^{-1}(x_A-\mu_A),\;\Sigma_{BB}-\Sigma_{BA}\Sigma_{AA}^{-1}\Sigma_{AB}\right).
$

One way to reconstruct the result is to subtract the linear projection $\Sigma_{BA}\Sigma_{AA}^{-1}(X_A-\mu_A)$ from $X_B$. The residual is uncorrelated with $X_A$; joint Gaussianity makes it independent. That final implication is special to the joint Gaussian model. The Schur-complement covariance does not depend on the realized conditioning value, an important limitation when modeling crisis states with higher conditional volatility.

The source identifies three empirical deficiencies: thin standalone tails, too few joint extremes, and elliptical symmetry. It provides no dataset, sample dates, reported normality-test statistic or p-value for these claims. It points to literature rather than supplying a new rejection experiment. A daily-return model also needs a time-series treatment: specifying a joint vector at one horizon does not establish independent observations across days.

## Common-scale variance mixtures

Equation (13) replaces the fixed variance by a nonnegative random scale:

$
X=\mu+\sqrt W AZ,\qquad W\perp Z,\qquad X\mid W=w\sim N_d(\mu,w\Sigma).
$

The **same scalar $W$** multiplies every coordinate within a scenario. Drawing independent scales by asset would define a different dependence model and lose this construction's shared stress episodes. If $E[W]<\infty$, the covariance is $E[W]\Sigma$, not $\Sigma$ itself. The location equals the mean under the needed integrability conditions; location remains a valid parameter even if a mean does not exist.

The characteristic function is $e^{it'\mu}\mathcal L_W(t'\Sigma t/2)$, where $\mathcal L_W(u)=E[e^{-uW}]$. The density, when $\Sigma$ is positive definite and the mixing law has no atom at zero, integrates Gaussian densities against the distribution of $W$. With an atom at zero there is a point mass at $\mu$ and the continuous density alone is incomplete. These are implementation details, not cosmetic qualifications.

Uncorrelated coordinates can remain dependent. An explicit reconstruction takes independent $Z_1,Z_2$ and $X_i=\sqrt W Z_i$. Then $\operatorname{Cov}(X_1,X_2)=0$ but, if $E[W^2]$ exists,

$
\operatorname{Cov}(X_1^2,X_2^2)=E[W^2]-E[W]^2=\operatorname{Var}(W).
$

Large absolute moves therefore occur together even without signed correlation. The degenerate constant-scale case returns the Gaussian model; nondegenerate shared scale generally prevents independence of nondegenerate coordinates. The squares calculation requires stronger moments than the assertion of dependence itself.

Affine transformations preserve the mixing law: $BX+c$ has location $B\mu+c$, scatter $B\Sigma B'$ and the same $W$. This is computationally useful for portfolio aggregation, but does not mean every multivariate heavy-tailed distribution can be represented by one common scalar volatility shock.

## Student distribution: normalization and a reproducible simulation

The entry's main example sets $W=\nu/U$ with $U\sim\chi^2_\nu$ independent of $Z$. Then $X\sim t_d(\nu,\mu,\Sigma)$ and

$
f(x)=\frac{\Gamma((\nu+d)/2)}{\Gamma(\nu/2)(\nu\pi)^{d/2}|\Sigma|^{1/2}}\left(1+\frac{(x-\mu)'\Sigma^{-1}(x-\mu)}{\nu}\right)^{-(\nu+d)/2}.
$

Here $\Sigma$ is **scatter**. For $\nu>2$, covariance is $\nu\Sigma/(\nu-2)$. For $1<\nu\leq2$, the mean exists but variance does not; for $\nu\leq1$, the usual mean does not exist. To match a desired covariance $C$ with $\nu>2$, set $\Sigma=(\nu-2)C/\nu$ before Cholesky decomposition.

For example, with $\nu=5$, using a covariance matrix directly as scatter makes the simulated covariance $5/3$ times too large and standard deviations about $\sqrt{5/3}$ times too large. This is an illustrative normalization check, not an empirical parameter estimate. A reproducible simulator draws $U$ and one independent standard normal vector for each scenario, computes $X=\mu+\sqrt{\nu/U}AZ$, and applies the actual portfolio valuation. The entry specifies the distribution but chooses no dimension, covariance, degrees of freedom, sample size or random seed.

A linear portfolio remains Student with the same $\nu$, location $a'\mu+b$ and scatter $a'\Sigma a$. Its quantile is $a'\mu+b+\sqrt{a'\Sigma a}\,t_\nu^{-1}(\alpha)$; replacing scatter by covariance inside this expression mis-scales the result. A model with finite variance can still have infinite fourth moment when $\nu\leq4$, affecting the reliability of empirical variance diagnostics.

Conditioning is not the Gaussian formula with normal quantiles simply replaced by Student quantiles. A useful reconstruction, beyond the entry's explicit formulas, is that conditioning on $k$ coordinates increases degrees of freedom to $\nu+k$ and multiplies the Schur-complement scatter by $(\nu+\delta_A)/(\nu+k)$, where $\delta_A=(x_A-\mu_A)'\Sigma_{AA}^{-1}(x_A-\mu_A)$. Thus extreme conditioning states alter the scale. This follows from the posterior inverse-gamma mixing distribution and explains why shared-scale models can produce state-dependent conditional risk.

## Skewness and the elliptical family

Equation (17) introduces $X=\mu+W\gamma+\sqrt W AZ$. When the relevant moments exist,

$
E[X]=\mu+E[W]\gamma,\qquad
\operatorname{Cov}(X)=E[W]\Sigma+\operatorname{Var}(W)\gamma\gamma'.
$

These follow from iterated expectation and covariance and clarify why neither location nor scatter can automatically be called mean or covariance. A generalized inverse Gaussian mixing law leads to generalized hyperbolic models, which the entry connects to infinitely divisible distributions and Lévy-process applications. It does not give the GIG density, parameter restrictions or a numerical calibration algorithm, so this part is a model-family pointer rather than a complete standalone calibration specification.

A spherical vector is invariant under orthogonal transformations. An elliptical vector is an affine image of a spherical vector; its characteristic function has the form $e^{it'\mu}\psi(t'\Sigma t)$. Gaussian and symmetric variance mixtures are examples, but not every elliptical law is a Gaussian variance mixture. Elliptical does not mean Gaussian, and elliptical symmetry does not imply independence of uncorrelated components.

The entry notes that conditional elliptical laws remain elliptical but can have a different generator. This matters when stress-conditioning a portfolio: preserving the family name does not mean keeping unconditional parameters. Mean–variance mixtures with nonzero $\gamma$ generally lose elliptical symmetry and can capture skewness, at the cost of more complicated conditioning and aggregation.

## The VaR coherence claim needs a domain qualification

The source says VaR is coherent on linear combinations of a common elliptical vector. For the usual upper-tail loss quantiles, its subadditivity argument uses a **nonnegative** common quantile multiplier. Writing $\operatorname{VaR}_\alpha(a'X)=a'\mu+q_\alpha\sqrt{a'\Sigma a}$, subadditivity follows from the triangle inequality for the scatter norm when $q_\alpha\geq0$. For a symmetric standardized distribution this includes conventional confidence levels $\alpha\geq1/2$.

If $q_\alpha<0$, the inequality can reverse; arbitrary low quantiles do not inherit the blanket claim. The portfolios also need to be linear exposures to the **same** elliptical risk vector, not unrelated portfolios fitted separately to different distributions. Nonlinear derivatives, mixtures with skewness, discontinuities and model inconsistency can invalidate this restricted argument. Coherence on that domain does not validate the distribution statistically or establish that a chosen quantile captures all relevant risk.

## What a faithful application requires

The PDF supplies exact distributions and transformations but no estimated financial model. Before empirical use, specify the horizon and risk factors, return units, time-series filtering, marginal and joint diagnostics, covariance versus scatter normalization, tail parameters and portfolio valuation. Check singularity and moment existence before using matrix inverses, covariance estimates or asymptotic standard errors. Validate joint exceedances as well as standalone tails; matching linear correlation alone does not test shared tail dependence.

The article's main practical result is a set of tractable model constructions that preserve useful aggregation properties while relaxing Gaussian tails. Its boundaries are equally useful: a common scale does not model arbitrary asymmetry, an elliptical distribution does not guarantee real-world adequacy, and a closed-form portfolio quantile is only as credible as its joint distribution and valuation approximation.
