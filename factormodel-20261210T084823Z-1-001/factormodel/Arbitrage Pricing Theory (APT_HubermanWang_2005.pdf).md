# Arbitrage Pricing Theory

Gur Huberman and Zhenyu Wang, August 15, 2005, original manuscript for The New Palgrave Dictionary of Economics. Source: [APT_HubermanWang_2005.pdf](../../Finance/APT_HubermanWang_2005.pdf). Nineteen PDF pages including bibliography; the manuscript says it has not yet undergone the definitive edition's review and editing. The work is a theoretical survey and critical assessment, not a new return-prediction backtest.

## Why this matters

APT does more than fit average returns to a convenient set of regressors. Its restrictions combine a pervasive factor structure, sufficiently diversifiable residual risk, and a no-arbitrage or equilibrium argument. A portfolio chosen after observing means and covariances can always be made mean-variance efficient, so its ability to price the same assets is not by itself a test of APT.

The survey's strongest practical caution concerns managed funds. A one-period linear pricing model can price the original static assets while assigning negative state prices to some derivative-like payoffs. Applying its regression alpha mechanically to dynamically managed portfolios can therefore conflict with the no-arbitrage motivation of the model.

## Factor structure and approximate pricing

For $n$ assets and fixed small factor count $k$, returns obey

$
r=\mu+\beta f+e,\qquad E[f]=0,\quad E[e]=0.
$

Here $\beta$ is $n\times k$, $\Omega=E[ee^{\top}]$, and $\mu=E[r]$. The common additional assumption $E[e\mid f]=0$ is useful but not required for every theorem reviewed. A growing-market argument uses nested universes: the first $n$ assets and their loadings remain the same when asset $n+1$ is added.

Let $X=[\mathbf1,\beta]$. Approximate APT bounds a weighted aggregate squared pricing error uniformly in $n$:

$
(\mu-X\lambda)^{\top}Z^{-1}(\mu-X\lambda)\le a,
$

for finite constant $a$ and a specified positive-definite metric $Z$, often $I$ or $\Omega$. Exact APT instead requires $\mu=X\lambda$. The intercept is the return on an available risk-free portfolio when one exists; it need not be casually identified with an observed Treasury-bill rate without that condition.

Uniform boundedness does not say that every individual asset's alpha is zero, nor give a universal numerical tolerance in basis points. Persistent errors for finitely many securities can coexist with a bounded total. Exact finite-market pricing requires stronger assumptions than the basic asymptotic argument.

## The residual-portfolio proof

The survey reconstructs Huberman's elementary argument under diagonal residual covariance with uniformly bounded variances. Project expected returns onto $X$:

$
\mu=X\widehat\lambda+\alpha,\qquad X^{\top}\alpha=0.
$

Then $\alpha$ is both zero-cost, because $\mathbf1^{\top}\alpha=0$, and factor neutral. Write $A=\alpha^{\top}\alpha$. A portfolio $w=h\alpha$ has

$
E[w^{\top}r]=hA,\qquad
\operatorname{Var}(w^{\top}r)\le h^2A\bar\sigma^2,
$

where $\bar\sigma^2$ bounds specific variances. If $A$ diverged, choosing $h=A^{-2/3}$ would make expected income $A^{1/3}\to\infty$ while variance is bounded by $\bar\sigma^2A^{-1/3}\to0$. That violates the reviewed asymptotic no-arbitrage condition. Hence squared pricing errors must remain bounded.

This arbitrage concept concerns sequences with exploding expected income and vanishing variance. It is not identical to a finite portfolio with a surely positive payoff. The form of no-arbitrage and the diversification assumptions must be matched to the theorem.

For a fixed number of sequences of well-diversified portfolios, residual variance tends to zero. If their expected returns remained a nonvanishing distance from the space spanned by the constant and their factor exposures, their residual pricing vector could be scaled to construct another forbidden sequence. Thus exact pricing emerges in the limit for the diversified portfolios even though individual finite assets need not be exactly priced.

The source contains occasional dimension slips, such as calling a coefficient vector with an intercept $k$-dimensional rather than $k+1$-dimensional. The span argument above makes the dimensions explicit.

## Generalizations and equilibrium route

Ingersoll's weighted projection uses $Z=UU^{\top}$ and projects $U^{-1}\mu$ onto $U^{-1}X$, allowing correlated residuals under additional regularity. The metric changes which errors can be diversified; arbitrary residual dependence cannot simply be ignored.

Chamberlain-Rothschild's approximate-factor framework controls residual eigenvalues rather than requiring a diagonal residual matrix. Their bound relates aggregate pricing error to a residual eigenvalue bound and the supremum of expectation-to-standard-deviation ratios over zero-cost portfolios. This makes clear why an omitted pervasive common direction can invalidate the diversification logic: its residual eigenvalue can grow with the universe.

A utility-maximizing investor's first-order condition gives a stochastic discount factor $M$ with $E[Mr]=\mathbf1$. Substituting the factor model yields

$
\mu=\mathbf1\lambda_0+\beta\lambda_1+\alpha,
\quad \lambda_0=\frac1{E[M]},\quad
\lambda_1=-\frac{E[fM]}{E[M]},\quad
\alpha=-\frac{E[eM]}{E[M]}.
$

Exact pricing requires $E[eM]=0$. A factor-linear SDF is sufficient when the usual factor-residual orthogonality holds. If $M=g(f)$ is nonlinear, $E[e\mid f]=0$ also suffices. Thus exact linear beta pricing does not require the economy's true SDF to be linear in factors.

The survey distinguishes infinite-asset diversification results from finite-economy bounds involving asset supplies, utility curvature, residual variances, and interest rates. It cites equilibrium extensions where a diversified market portfolio and fund separation support exact pricing. These are conditional results; the review does not prove that real investors have the required utilities or information structure.

## Mean-variance efficiency and testability

For traded factors, exact beta pricing is linked to a mean-variance-efficient portfolio in their span. With nontraded factors, suitable mimicking portfolios can establish related equivalences under additional conditions. Identifying those portfolios requires information about factor and residual covariance structure.

The warning is logical: a mean-variance frontier always exists for a well-defined finite return universe. Searching freely for a frontier portfolio and then observing that it prices the same assets can be tautological. A meaningful APT test also needs evidence that the proposed factors represent the pervasive common movements of returns and leave approximately nonpervasive residual dependence.

The factor structure and the pricing relation are distinct hypotheses. A characteristic that helps fit cross-sectional means need not be a common return factor. Conversely, a strong covariance factor need not have a nonzero estimated price of risk in a particular sample.

## Empirical procedures reviewed

For observed factors with nonzero sample means, estimate time-series regressions $r_t=a+\beta f_t+e_t$. OLS yields sample return means, factor means, covariance-based betas, regression intercepts, and residual covariance. A restricted maximum-likelihood fit imposes the exact pricing relation, and its residual covariance is compared with the unrestricted estimate.

Under independent normal observations and the specified regularity, the survey gives

$
LR=T\bigl(\log|\overline\Omega|-\log|\widehat\Omega|\bigr)
$

with asymptotic chi-square degrees of freedom $n-k-1$ for the stated unrestricted-intercept setup. Traded-factor or risk-free restrictions alter the test. These degrees of freedom should not be reused for an arbitrary model without checking its restrictions. Non-Gaussian or dependent settings can use moment-based methods, with appropriate covariance estimation.

Cross-sectional tests regress sample mean returns on a constant and estimated betas, optionally adding characteristics such as size. Estimated loadings create an errors-in-variables and inference problem; testing a coefficient as though betas were known is inadequate. The review cites the relevant statistical foundations rather than supplying a new small-sample correction or implementation code.

Three factor-identification routes are distinguished: statistical decomposition of return covariance; covariance-informed economic judgment, including size and value portfolio factors; and intuition-first macroeconomic variables. The last route is not an APT test unless it also establishes the required covariance structure. Examples of macro candidates include term spreads, default premiums, inflation, industrial production, consumption growth, and exchange-rate changes.

The review reports qualitative mixed findings from prior studies, not a new common empirical sample. Factor-model success depends on portfolio construction and test power. It contrasts size/book-market tests supporting Fama-French pricing with further beta-sorted tests that challenge the same specification. No universal premium estimate or new statistically significant outperformance number is supplied.

## Applications and the dynamic-strategy problem

An accepted factor structure can reduce dimensions in portfolio optimization and regularize mean/covariance estimates. If the model is uncertain, hard restrictions may be inferior to shrinkage toward them. The review discusses Bayesian and model-uncertainty approaches, without selecting a numerical prior or allocation rule.

Cost-of-capital applications face the unspecified-factor problem directly: different plausible factor sets can give different required-return estimates. The utility-regulation examples cited did not establish a universally adopted APT specification. Their institutional descriptions are historical observations from the manuscript.

For fund evaluation, factor regression intercepts are often interpreted as skill. But a linear SDF fitted only to original static returns can be negative in some states. A nonnegative option payoff concentrated in those states would then receive a negative model price, contradicting arbitrage-free pricing over the expanded payoff space. Dynamic trading can generate option-like returns, so the original one-period restriction does not automatically price managed strategies.

The implication is not that every multifactor alpha is meaningless. It is that benchmark adequacy must be checked for the payoff class being evaluated. Trend following, merger arbitrage, timing, and nonlinear exposures can require richer benchmarks or positive pricing kernels. Static factor fit alone does not establish that an intercept measures information or skill.

## Reimplementation and limits

A theoretical replication can implement the orthogonal-projection proof, check residual eigenvalue behavior as the universe grows, and separate exact from bounded-error pricing. An empirical replication needs a specified universe, sample, factor construction, data availability lags, residual-dependence diagnostics, and inference method. This survey provides the logical structure but no new dataset or complete experimental protocol.

The durable lesson is to keep three objects separate: covariance factors, prices of factor risk, and admissible payoff space. A regression can look successful while failing one of those requirements. APT's flexibility is useful only if the factor structure and scope of the pricing claim remain explicit.
