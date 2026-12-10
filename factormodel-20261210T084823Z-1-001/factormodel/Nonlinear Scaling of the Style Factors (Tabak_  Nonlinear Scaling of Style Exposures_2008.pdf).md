# Nonlinear Scaling of the Style Factors

“Esteban,” *Evolving draft*, April 7, 2008. The stored filename attributes the draft to Tabak, but the document itself prints only the given name; a full author identity or publication venue is not established here. Source: [Tabak_ Nonlinear Scaling of Style Exposures_2008.pdf](<../../Finance/Tabak_  Nonlinear Scaling of Style Exposures_2008.pdf>), 24 pages. The first three pages contain the text and algorithm; pages 4–24 contain the full results panels. All text and every results panel were inspected. This is a preliminary methodological draft, not a completed out-of-sample risk-model validation.

## Why this matters

A linear factor model assumes that increasing a style exposure by one unit has the same return effect everywhere in its range. That can be too restrictive: the difference between moderately cheap and moderately expensive stocks may matter less than a particular tail of the value distribution. This draft learns monotone transformations of existing style exposures while retaining a linear factor-return regression in the transformed coordinates.

The innovative component is an alternating fit: weighted least squares for factor returns, then small nonlinear exposure updates chosen to reduce weighted residual returns. Sharing the transformation across dates is intended to reduce instability. The results are exploratory fits to two cross sections. They show that nonlinear mappings can lower in-sample residual error and often compress an exposure into near-threshold groups; they do not establish persistent alpha, superior covariance prediction, or an economically identified nonlinear exposure function.

## Inputs and objective

For one date, let $r\in\mathbb R^n$ be realized asset returns, with $n=4,200$ in the stated example. Let $X_I$ be industry indicator exposures, and let $X_S$ contain nine existing style descriptors. Returns for assets in thin industries have already been adjusted before the procedure; the adjustment and its estimation are not specified.

For each style $j$, learn an increasing one-to-one function $G_j$, and form $A_S(i,j)=G_j(X_S(i,j))$. The full design is $A=[X_I,A_S]$. The model is $r=Af+u$, and it minimizes

$
E(G,f)=\sum_iw_i[r_i-(Af)_i]^2=(r-Af)'W(r-Af),\qquad W=\operatorname{diag}(w_i).
$

The nine styles are growth, leverage, liquidity, market sensitivity, medium-term momentum, short-term momentum, size, value, and volatility. Their raw descriptor formulas, universe identifiers, data sources, return units, weight formula, exposure standardization, and industry taxonomy are absent. These omissions matter: the same nonlinear fit can mean something different if an input is an unscaled accounting ratio rather than a standardized composite.

For fixed $A$, solve $f=(A'WA)^{-1}A'Wr$ when the matrix is invertible. A numerical implementation should solve the weighted least-squares system with a stable factorization rather than form the inverse explicitly. The draft does not report singular-value thresholds or handling of nearly constant transformed columns. It explicitly states that an intended robust least-squares procedure for outliers has not yet been implemented; the displayed results therefore use the ordinary weighted criterion.

## Alternating nonlinear updates

Initialize the exposure transformations, fit factor returns, then change the transformations through elementary maps applied to the current rescaled exposures. The prose about sampling the current rescaled distribution supports a composition interpretation, $G_j\leftarrow h_j\circ G_j$, but does not provide source code specifying every update order. A reproduction must record whether updates are sequential by style, simultaneous, or followed by a refit after each individual map.

The printed elementary family is

$
h(x)=x+x_0+\gamma\sqrt{\epsilon^2+[(1-\sigma)x-x_0]^2}.
$

The transition location $x_0$ is drawn from a normal distribution centered at the weighted mean of the current style exposure, with half its weighted standard deviation. This describes the proposal distribution, not an empirical distribution assumed for returns. The draft calls the map three-parameter, with vector $(\gamma,\sigma,x_0)$, while also calling $x_0$ randomly selected; it does not fully specify whether the selected location is then optimized or held fixed during each descent step.

Holding $\epsilon$ fixed while differentiating with respect to $x$, the literal formula gives

$
h'(x)=1+\gamma(1-\sigma)
\frac{(1-\sigma)x-x_0}{\sqrt{\epsilon^2+[(1-\sigma)x-x_0]^2}}.
$

A sufficient condition for positive slope everywhere is $|\gamma(1-\sigma)|<1$, with $\epsilon>0$. When $1-\sigma>0$, the left and right limiting slopes are $1-\gamma(1-\sigma)$ and $1+\gamma(1-\sigma)$. The source instead says they are approximately $1-\sigma\mp\gamma$. Those are not the limits of its printed map. A different family, $(1-\sigma)x+x_0+\gamma\sqrt{\epsilon^2+(x-x_0)^2}$, would have the latter pair of slopes. This alternative is a diagnostic reconstruction, not a claim about the author's actual implementation.

Consequently the formula cannot be copied together with its stated slope rule without deciding which is intended. The graphically near-binary maps are still described as one-to-one: nearly flat segments do not imply an exact discontinuous binary sort. A finite numerical implementation should check monotonicity on and beyond the observed exposure range instead of assuming that small unconstrained gradient steps preserve it.

The smoothing width is printed as $\epsilon=\sqrt{2\pi\sigma}\,n_p\exp[x_0^2/(2\sigma)]$, intended to expand transitions in sparsely populated regions. Its notation is ambiguous: $\sigma$ also appears as a dimensionless slope parameter, whereas this expression resembles the reciprocal of a normal density with variance $\sigma$. Moreover, if $n_p$ literally counts points in a probability sample, a density-based transition width normally also involves the total number of observations; that normalization is not stated. The actual $n_p$, width bounds, and any empirical-density substitution are not reported. This is an unresolved reproduction input, not a license to choose a convenient width and present it as the source method.

## Centering and the descent direction

Initially the draft centers each transformed style using $z_i=h(x_i)-\sum_kw_kh(x_k)$, intended to retain $\sum_iw_iA_S(i,j)=0$. This expression assumes normalized weights $\sum_iw_i=1$. For arbitrary positive least-squares weights, divide the weighted sum by total weight first. Otherwise the proposed subtraction does not ensure zero weighted mean.

For a transformation parameter $\theta$ affecting one column $j$ while $f$ is held fixed,

$
\frac{\partial E}{\partial\theta}
=-2f_j\sum_iw_i u_i\frac{\partial A_S(i,j)}{\partial\theta}.
$

With centering, the exposure derivative is the raw map derivative minus its weighted mean. This reconstructs the gradient the prose refers to but does not display. If the elementary width depends on the same parameter or on $x_0$, its derivative must also be included; holding it fixed defines a different update. The draft does not settle that distinction.

After changing a map, refit factor returns and continue reducing the criterion. When the least-squares solution is unique and differentiable, the envelope argument justifies evaluating the derivative of the profiled error at the current fitted $f$. However, a small descent step in one block does not prove convergence to the global joint optimum. The joint problem is nonlinear, and changing near-flat columns can create ill-conditioning or different local solutions.

Learning rates, line search, parameter bounds, style-update order, random seed, initialization, and stopping criterion are unreported. The plots run about 3,000 iterations; this is a displayed computational horizon, not a theorem or a specified universal stopping rule. There are no repeated-seed confidence summaries.

## Bias allocation and identification

The initial centering forces the industry component to absorb the shared cross-sectional intercept or bias. A second June 1, 2006 experiment omits centering and leaves the maps at $h(x)$ rather than $z(x)$. The author observes nearly unchanged single-day fit and qualitatively similar shapes, although transformed exposures acquire different means.

This has a linear-algebra explanation. If the industry indicators span the all-ones vector, adding a constant to one style column can be offset by an opposite shift to all industry factor returns, leaving fitted asset returns unchanged. Thin industries, whose adjustments are treated as fixed, complicate the exact equivalence. Translation is therefore partly a factor-coordinate identification issue, not a newly discovered economic source of return.

There is also scale indeterminacy: multiplying a style exposure by a positive constant and dividing its factor return by that constant preserves fitted returns. Without normalization, numeric exposure levels and factor-return coefficients are not independently meaningful. The joint fit's large leverage offset near minus 100 is a visible example of why raw transformed levels should not be interpreted as economic leverage units.

The draft conjectures that letting styles share the bias may improve covariance realism. It does not estimate or validate a covariance model to demonstrate that claim. For a fixed invertible change of factor basis, total covariance is unchanged only when exposures and factor covariance are transformed consistently. A different time-varying basis or nonlinear learned exposure system requires additional estimation and validation; improved regression fit alone does not establish improved predicted portfolio risk.

## Two-date extension

To stabilize the maps, minimize the sum of weighted residual errors over multiple days while using common $G_j$ functions and separate daily factor returns. For dates $t$, the natural form is

$
\min_{G,\{f_t\}}\sum_t\sum_iw_{i,t}[r_{i,t}-A_t(G)f_t]_i^2.
$

The draft uses only June 1, 2006 and March 1, 2007, with equal day weights. It preprocesses to the assets present on every selected day. An exponentially decreasing date weight is suggested but not implemented in the example. The intersection filter is known with hindsight when applied to the earlier date, so the joint exercise is an in-sample cross-sectional fit rather than a real-time rolling risk-model test.

A shared function cannot in general have zero weighted mean on every date when descriptor distributions and weights change. The author therefore allows style bias in this setting. One could define date-specific recentered versions of a shared underlying shape, but that would need an explicit convention for the corresponding industry returns and covariance representation. That extension is not specified in the draft.

## Graphical evidence and reported magnitudes

The June 2006 single-date objective falls from approximately 4.04 to 3.94 over roughly 3,000 iterations, a relative reduction around 2–3%. The March 2007 objective falls from about 3.14 to 3.06. The joint objective falls from about 7.31 to 7.16, around 2%. These are visual readings from plotted weighted-error axes, not exact tabulated estimates, percentage-point alpha gains, or out-of-sample error improvements. The weight and return units are not supplied, so the objective level should not be assigned a portfolio-risk unit.

Single-date curves often produce sharp changes near a threshold. Growth, liquidity, size, value, and medium-term momentum show substantial compression of broad exposure ranges into narrow transformed clusters. Market sensitivity and short-term momentum can expand the tails. The March and June fits differ materially, which motivates the shared-map experiment rather than demonstrating stable transformation estimates already.

In the joint fit, growth, liquidity, size, and volatility retain substantial threshold-like behavior. Leverage is approximately linear in shape despite its large offset. Medium-term momentum becomes more spread out; market sensitivity and short-term momentum preserve much of their original form while treating high values differently. Value mainly distinguishes a low-value tail. The author explicitly cautions that extreme-value discrimination may need economic justification.

Displayed joint factor-return labels include growth 0.16 and 0.25 on the two dates; liquidity 0.35 and 0.24; market sensitivity 0.97 and minus 0.093; short-term momentum 1.0 and 0.8; size minus 0.26 and minus 0.15; value minus 0.20 and minus 0.19; and volatility 0.20 and minus 0.23. These are coefficients on learned, differently normalized exposures in the source's unspecified units. They are not returns from tradeable factor portfolios and cannot be compared directly with a standardized vendor factor series.

The joint medium-term momentum labels are 0.055 and minus 0.058, versus positive labels in both separate fits. That change is a reminder that co-estimated exposures and coefficients can redistribute fitted returns across correlated factors. It should not be interpreted as a new negative expected momentum premium from two observations.

## What a reproducible implementation still needs

The draft supplies the core alternating architecture and its loss, but not enough inputs to reproduce every plot exactly. Recover the asset list, raw descriptors, thin-industry preprocessing, observation weights, return conventions, random seed, map parameterization, width normalization, monotonicity enforcement, update schedule, and optimization tolerances. Establish a normalization for map location and scale before comparing factor returns across runs.

A clean diagnostic implementation can test the weighted least-squares normal equations, centered exposure means, analytic map derivatives against finite differences, and decrease of the loss after accepted steps. Those checks validate code consistency, not the author's undocumented choices. Fit a held-out date using transformations estimated strictly beforehand to test the stabilization claim, and compare predicted asset covariance and realized portfolio risk with the linear baseline. The source performs neither test.

The useful research idea is that monotone nonlinear style mappings can capture threshold behavior without abandoning a factor-regression framework. The supplied evidence is a small exploratory demonstration, with two formula ambiguities and substantial identification and replication gaps. It should be used as a prototype to investigate, not as an established production factor model or proof that additional in-sample flexibility improves investment performance.
