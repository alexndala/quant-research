# Risk Aversion and Skewness Preference: A Comment

Thierry Post, Haim Levy, and Pim van Vliet, 2003 working-paper manuscript inside ERIM report ERS-2003-009-F&A. The report cover and catalog list only Post and van Vliet, while the interior title page includes Levy; this note follows the manuscript title page and preserves the discrepancy. Source: [Risk Aversion and Skewness Preference.pdf](<../../Finance/Risk Aversion and Skewness Preference.pdf>), 19 PDF pages. All pages, tables, figures, and footnotes were read. Manuscript printed page 1 is PDF page 4.

## Why this matters

A factor-pricing regression can fit average returns while the preferences supposedly motivating it do not make the market portfolio optimal. This comment applies that distinction to three-moment CAPM interpretations. It does not dispute that coskewness can correlate with mean returns. It asks whether a representative, risk-averse cubic-utility investor can rationalize the estimated premium.

The contribution is to estimate utility coefficients directly, impose curvature restrictions in coefficient space, and compare the market portfolio's utility with feasible benchmark portfolios. The central warning is general: first-order pricing equations are necessary optimality conditions, not sufficient evidence of global optimization when the objective is nonconcave. The paper's own empirical inference and global-optimum language also require qualifications, discussed below.

## Economic model and notation

There are $N$ risky assets and a risk-free asset in a one-period economy. Let $x\in\mathbb R^N$ be excess returns and $\lambda$ risky-asset weights, with residual wealth in the risk-free asset. The stated optimization is unrestricted over $\lambda\in\mathbb R^N$. A representative investor maximizes $E[u(x'\lambda)]$. The value-weighted market's risky weights are denoted $\tau$, and its excess return is $Y=x'\tau$.

Utility is normalized as

$
u(z)=z+q_1z^2+q_2z^3,\qquad
u'(z)=1+2q_1z+3q_2z^2,\qquad
u''(z)=2q_1+6q_2z,\qquad u'''(z)=6q_2.
$

Normalization $u(0)=0,u'(0)=1$ fixes the irrelevant positive affine transformation. The empirical returns are in percentage-point units: coefficients estimated on numbers such as 0.471 and 4.467 cannot be applied unchanged to decimal returns. Reexpressing $z=100z_d$ and renormalizing marginal utility at zero gives decimal-unit coefficients $100q_1$ and $10,000q_2$.

Assuming differentiability and integrable moments, stationarity at the market is

$
E[u'(Y)x]=0.
$

The regularity conditions are increasing utility, $u'>0$; concavity, $u''\le0$; and a preference for nonincreasing absolute risk aversion. The article uses $u'''\ge0$ as a necessary condition for the latter. It is not sufficient: with $A(z)=-u''(z)/u'(z)$, actual nonincreasing absolute risk aversion requires $u'''u'\ge(u'')^2$. Thus the paper's restriction $q_2\ge0$ captures positive third derivative, not every implication of NIARA.

## From Euler equations to the security market plane

Let $\mu=E[x]$, $m=E[Y]$, $v=E[(Y-m)^2]$, and $s_3=E[(Y-m)^3]$. Define

$
\beta_i=\frac{E[(Y-m)(x_i-\mu_i)]}{v},\qquad
\gamma_i=\frac{E[(Y-m)^2(x_i-\mu_i)]}{s_3}.
$

The gamma denominator is the market's signed third central moment, not its standard deviation cubed or the absolute value of skewness. This definition is undefined if the market third central moment vanishes. When market skewness is negative, an asset with a negative gamma increases the portfolio's third moment locally, holding other normalization conditions fixed. Signs should be interpreted through the numerator and signed denominator, not by assuming gamma is always a positive measure of undesirable risk.

Because marginal utility is exactly quadratic, its expansion about the market mean is exact, not a truncated Taylor approximation. Substituting it into the Euler equations gives

$
\mu_i=r_1\beta_i+r_2\gamma_i,
$

$
r_1=-\frac{(2q_1+6q_2m)v}{1+2q_1m+3q_2E[Y^2]},\qquad
r_2=-\frac{3q_2s_3}{1+2q_1m+3q_2E[Y^2]}.
$

The denominator is $E[u'(Y)]$, assumed positive. Since market beta and gamma are one, the exact population model also requires $m=r_1+r_2$. With positive variance and negative market third moment, positive beta and gamma premia imply $2q_1+6q_2m\le0$ and $q_2\ge0$. These restrictions constrain curvature at the mean and the sign of the third derivative. They do not imply concavity across the return support.

For $q_2>0$, utility becomes convex above $z_*=-q_1/(3q_2)$. A nonzero cubic term cannot be concave on all of the real line. If unrestricted real-line concavity is required, $q_2$ must vanish; global nonsatiation then imposes further restrictions on a nonconstant quadratic. The paper's useful empirical alternative is to enforce the restrictions only on a stated bounded return interval. Such finite-domain preferences must be distinguished from globally valid utility under unlimited leverage.

## Estimation design

The data are monthly, month-end-to-month-end returns from July 1963 through December 2001, 462 observations, from Ken French's library. The market is the value-weighted NYSE/AMEX/Nasdaq portfolio, the risk-free asset is the one-month U.S. Treasury bill, and test assets are ten size-decile portfolios. Subtract the monthly bill return from each risky return before forming moments. No individual-stock reconstitution, transaction-cost backtest, or out-of-sample signal exercise is performed.

For market return $Y_t$, define the asset-level Euler moment vector

$
g_t(q)=[1+2q_1Y_t+3q_2Y_t^2]x_t,\qquad
\bar g(q)=T^{-1}\sum_{t=1}^{T}g_t(q).
$

Estimate two parameters by continuously updated GMM, minimizing $J(q)=\bar g(q)'W(q)\bar g(q)$, updating the weighting matrix as $q$ changes. A reproducible independent-observation implementation would estimate $S(q)=T^{-1}\sum_t[g_t(q)-\bar g(q)][g_t(q)-\bar g(q)]'$ and set $W(q)=S(q)^{-1}$ when nonsingular. Centering, finite-sample divisor, regularization, optimization settings, and the treatment of near-singularity should be documented.

There is a source error or omission here: the manuscript prints $W=(\bar g\bar g')^{-1}$, describing it as an inverse covariance. An outer product of one $N$-vector has rank at most one and cannot be inverted for ten test assets. The time-series covariance construction above is a standard reconstructive interpretation, not a claim to have recovered the authors' actual code. Exact numerical replication requires resolving their intended weighting estimator.

For bounded domain $[b_-,b_+]$ and $q_2\ge0$, concavity is equivalent to the linear inequality $2q_1+6q_2b_+\le0$. The weak premium-sign restriction instead uses the market sample mean in place of $b_+$. The distinction makes direct utility estimation useful: the economically important restriction is simple in $q$ space but not a simple independent sign constraint on estimated premia.

The authors also bound marginal utility between $1/a$ and $a$, using $a=10$, to prevent extreme weighting of returns. Under concavity it suffices to require

$
1+2q_1b_-+3q_2b_-^2\le a,\qquad
1+2q_1b_++3q_2b_+^2\ge1/a.
$

Without concavity, checking these two endpoints alone does not establish the bound throughout the interval. The minimum of the quadratic marginal utility can occur at an interior vertex. A reconstruction should test that vertex when it lies inside the interval and evaluate both endpoint extrema. The paper says the nonconcave model keeps the endpoint restrictions but does not provide a complete numerical account of every interior-bound check.

The exact choice of bounds $b_-,b_+$ is also insufficiently clear for an exact code match. The prose calls them sample extrema, but one must distinguish market-return extrema, pooled test-asset extrema, and extrema attainable by feasible portfolios. They are different. Even an exact bound on the observed market path does not establish concavity for all leveraged alternatives.

## Data moments and coefficient estimates

Table I reports market mean excess return 0.471% monthly, standard deviation 4.467%, skewness minus 0.502, and range minus 23.09% to plus 16.05%. The smallest decile has mean 0.703%, volatility 6.494%, beta 1.090, skewness minus 0.083, and gamma 1.653. The largest has mean 0.439%, volatility 4.288%, beta 0.932, skewness minus 0.297, and gamma 0.829. Several deciles are less negatively skewed than the market despite being less diversified.

The prose misquotes the largest portfolio's gamma as 1.829 and its Treynor ratio as 0.227. Table I gives gamma 0.829 and implies mean/beta $0.439/0.932\simeq0.471$. Use the table rather than those sentences. Negative market skewness alone does not mathematically force every asset's gamma positive; the sample signs are an empirical fact, while the denominator determines how to interpret a given numerator.

Table II's reported estimates are:

| Model | $q_1$ | $q_2$ | Monthly beta premium | Monthly gamma premium | Unscaled $J$ | Reported p-value |
|---|---:|---:|---:|---:|---:|---:|
| Curvature-restricted | -0.0123 | 0.0003 | 0.475% | 0.034% | 0.011 | 0.748 |
| Without concavity | -0.0104 | 0.0020 | 0.270% | 0.242% | 0.009 | 0.839 |

For the restricted model, reported parameter p-values are 0.008 for $q_1$ and 0.459 for $q_2$; for the unrestricted case they are 0.212 and 0.140. These values are source reports, not newly recomputed inference. Multiplying the monthly gamma premiums by twelve yields approximately 0.408% and 2.904% annually. Thus most of the large gamma premium disappears under the stated concavity restriction. The market's arithmetic annual premium from Table I is about 5.65%.

The table's utility coefficients are heavily rounded relative to an active curvature boundary. Substituting the rounded restricted pair into $u''(16.05)$ yields a small positive value, so those printed numbers do not themselves certify concavity at the market maximum. An unrounded $q_2$ near the lower end of its rounding interval could remove that discrepancy. Do not declare the actual optimization violated the constraint from the rounded table alone, but do not use the rounded pair as an exact feasible solution either.

The reported premia sum to 0.509% and 0.512%, respectively, rather than exactly the market sample mean 0.471%. The identity $m=r_1+r_2$ holds at an exact Euler solution; overidentified sample GMM leaves residual errors. The empirical table is not a pointwise exact fit. A replication should report these residuals instead of forcing reconciliation by altering the data.

## What utility comparisons establish

With the unrestricted estimates, Table III gives market mean utility 0.229. Every individual size-decile portfolio has larger sample utility: from 0.231 for ME6 to 0.395 for ME1. For example, ME2 is 0.327, ME5 0.312, and ME10 0.248. The market therefore is not the best of this finite set under the fitted utility in the observed sample, despite its relatively small Euler errors.

The authors describe the market as more likely a global minimum than a global maximum. A precise interpretation is narrower: the market loses to all ten tested single-decile alternatives. That does not establish a global minimum over arbitrary portfolios, prove local minimality through a Hessian test, or supply sampling significance for every pairwise utility difference. The table uses fitted utility on the same data that estimated it.

Indeed, an unrestricted cubic objective can be unbounded over leveraged portfolios. For any asset with nonzero $E[x_i^3]$, $E[u(cx_i)]$ is cubic in leverage $c$ and its leading term has opposite signs as $c\to+\infty$ and $c\to-\infty$. This mathematical observation is an extension of the paper's nonconcavity concern: a literal finite global optimum may not exist on its stated unrestricted domain. Describing an observed market allocation as a global minimum would then be especially misleading.

Under the restricted utility, market sample mean utility is 0.218. ME1, ME2, and ME10 are lower, but seven other deciles are higher, including ME5 at 0.317 and ME7 at 0.286. The restricted table therefore also does not demonstrate exact sample global optimality. The paper's claim is nonrejection of pricing moments under its GMM test, not proof that the fitted market strictly dominates every observed alternative.

The J-test footnote uses $TJ$ with $N-2=8$ degrees of freedom. Thus raw entries 0.011 and 0.009 become about 5.08 and 4.16 before comparison with a chi-square law. Treating the printed J values themselves as chi-square statistics is wrong. Rounded statistics explain small discrepancies with reported p-values. If inequalities bind, standard unconstrained GMM reference distributions and parameter p-values also need boundary-aware justification; the PDF does not detail such a treatment.

## Robustness, limits, and reconstruction

Footnotes state similar qualitative results for July 1963–September 1982 and October 1982–December 2001, for book-to-market deciles, and for industry portfolios. Outputs are available from the authors rather than tabulated. Sensitivity to the marginal-utility bound is described as leaving the qualitative shape and model ranking intact, but the exact tested grid and estimates are not given. These statements are reported robustness claims, not numerical evidence independently reproduced in this note.

A reconstruction should first match all Table I moments, using percentage-point units and signed coskewness normalization. Establish the exact return domain and impose nonsatiation and curvature there. Implement a nonsingular time-series GMM covariance rather than the printed rank-one outer product. Solve both models from multiple starting points because continuously updated weighting need not make the parameter objective globally convex. Preserve unrounded estimates, constraint residuals, covariance conditioning, and optimizer tolerances.

Then derive premia from those estimates, check Euler residuals and $TJ$ scaling, and evaluate utility for the market, individual deciles, and any explicitly constrained feasible portfolio set. If the objective is asserted concave, verify it over the outcomes of that entire feasible set. Use resampling or appropriate asymptotics to quantify uncertainty in utility comparisons, rather than treating fitted rankings as population proofs.

The paper's strongest conclusion survives these qualifications: positive beta and coskewness premia do not establish the risk aversion assumed in a representative-investor interpretation, and low first-order pricing errors do not establish optimality without valid curvature and feasibility conditions. It does not prove that investors never value skewness, that coskewness has no forecasting value, or that heterogeneous-investor models cannot price it. The challenge is to the economic interpretation of a statistical fit under a particular cubic representative-agent model.
