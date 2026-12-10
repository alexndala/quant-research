# Axioma Global Model: Update

Simon Bell, Frank Siu, and Rob Stubbs, Axioma, August 4, 2008. Source: [GlobalModelUpdate.pdf](../../Finance/GlobalModelUpdate.pdf). Seven pages, including Appendix A. This is a model-methodology note, not a forecast-performance backtest. Equation numbers refer to the source.

## Why this matters

Country and industry factors both span the market when every stock belongs fully to one country and one industry. A naive cross-sectional regression is unidentified; dropping one factor or imposing an asymmetric normalization can move the same market return into whichever category the model designer happens to retain. The paper separates the underlying asset-risk estimate from the convention used to describe that risk.

Its useful contribution is an explicit invertible factor transformation: start with a symmetric global-market specification, then produce country-focused or industry-focused attribution without changing fitted asset returns, specific returns, or modeled portfolio variance. A change in reported country versus industry importance need not represent a change in economic risk.

## Restricted return estimation

Let $y=r-r_f$ contain local-currency returns less each asset's domestic risk-free return. With asset-by-factor exposure blocks,

$
y=B_Mf_M+B_Cf_C+B_If_I+B_Sf_S+\epsilon.
$

$B_M$ is normally the vector of ones, while $B_C\mathbf1=B_I\mathbf1=\mathbf1$. Hence a constant can be shifted between market, all countries, and all industries without changing fitted returns. The model selects a normalization through

$
\min_f(y-Bf)^\top W(y-Bf),\qquad
\gamma^\top B_Cf_C=0,\quad\gamma^\top B_If_I=0.
$

$W$ supplies regression weights, while $\gamma$ supplies market-capitalization weights in the identifying restrictions. They perform different jobs and must not be silently interchanged. Normalize $\gamma$ consistently; multiplying an entire homogeneous restriction by a nonzero scalar does not change feasibility.

For a direct implementation, assemble the restriction matrix $A$ with its nonzero country and industry blocks. Solve the equality-constrained least-squares KKT system, or parameterize $f=N\theta$ with $AN=0$ and solve weighted least squares on $BN$. Uniqueness requires the restricted design to have full rank. The document does not specify the production estimation universe, exact $W$, style construction, outlier treatment, or missing-return rules.

Country return $f_{C,j}$ describes an overweight relative to the global market after controlling for industries and styles. The corresponding pure country return is $f_M+f_{C,j}$. Industry factors have the analogous interpretation. This is conditional model attribution, not proof that national or industry shocks are independent causes.

## Transforming the factor basis

For an invertible matrix $U$, define

$
\widetilde B=BU,\qquad \widetilde f=U^{-1}f.
$

Then $\widetilde B\widetilde f=Bf$ exactly. To move market returns into countries, use the identity transformation except that the country rows of its first column are $-\mathbf1$. Its inverse therefore adds $f_M$ to every country return:

$
\widetilde f_M=f_M,\quad
\widetilde f_C=f_C+\mathbf1 f_M,\quad
\widetilde B_M=B_M-B_C\mathbf1.
$

When $B_M=\mathbf1$, the transformed market-exposure column is zero. The identifying country condition becomes $\gamma^\top B_C\widetilde f_C=(\gamma^\top\mathbf1)\widetilde f_M$, while the weighted industry sum remains zero. This is Model-Country in Section 2. Replacing country with industry gives Model-Industry. The transformed zero-exposure market variable retains an identifying role through the restriction even though it no longer directly explains stock returns.

If instead $B_M$ contains estimated global betas, the transformed column is $\beta-\mathbf1$ and is not eliminated. Its meaning changes to differential market sensitivity. Applying the all-ones interpretation to a beta-exposure model would therefore be wrong.

The source represents identifying restrictions with two artificial zero-return assets and large regression weights. In generic constrained least squares a finite quadratic penalty only approximates equality constraints. Here the redundant country/industry/market parameterization allows normalization along fitted-return-preserving directions, which explains why exact restrictions can be compatible with unchanged residuals. A direct restricted solve makes the convention unambiguous and avoids selecting arbitrary penalty magnitudes or relying on ill-conditioned normal equations.

## Risk invariance and attribution changes

If $\Omega$ is factor covariance and $D$ specific covariance, transform the former as

$
\widetilde\Omega=U^{-1}\Omega U^{-\top},\qquad
\widetilde B\widetilde\Omega\widetilde B^\top+D=B\Omega B^\top+D.
$

The cancellation proves identical asset covariance and identical total risk for every holdings vector. Specific returns and their covariance remain unchanged because fitted returns are unchanged. This is an algebraic result about transforming one model; separately estimating a new covariance model with different shrinkage or factor-specific adjustments need not preserve it.

Appendix A assumes zero factor-specific covariance and diagonal specific covariance. Cross-sectional WLS orthogonality, $B^\top W\epsilon=0$ on a given date, does not by itself prove time-series independence or zero covariance of factor returns and each asset's residuals. Those are risk-model assumptions, not consequences of changing basis.

For holdings $w$, factor $j$'s transformed return contribution is $(w^\top\widetilde B e_j)\widetilde f_j$. These contributions sum to the same modeled return but usually differ individually from the original basis. The appendix splits variance into individual-factor terms and separate cross-factor covariance terms. Its term $(w^\top\widetilde B e_j)^2\widetilde\Omega_{jj}$ is not an additive Euler risk contribution that automatically absorbs covariance. Keep the covariance allocation convention explicit.

## Currency and benchmark conventions

Section 1 defines currency return relative to numeraire $N$ as $\phi^{LN}+r_f^L-r_f^N$. Thus foreign local excess return plus currency excess return approximates total numeraire excess return. The relationship is exact for consistently defined log returns and approximate for arithmetic returns because of the product term. Currency enters at the risk-model level rather than the local equity-return regression described here.

A portfolio with growth exposure -0.2 against a benchmark exposure -0.3 has active growth exposure +0.1. The sign change reflects the reference portfolio, not a new stock characteristic or economic gain. Consistent recentering must transform exposures, factor returns, and covariance together.

## What can be reproduced

Given exposures, local returns, regression weights, capitalization weights, and a factor/specific covariance estimate, the restricted fit and both transformations are fully reconstructible. Verify unchanged fitted returns, residuals, and asset covariance, then reconcile total return and variance while allowing individual labels to change. No empirical sample, error bars, comparative backtest, or claimed improvement in realized investment performance is supplied. The result establishes equivalence of representations; it does not validate the underlying covariance forecast.
