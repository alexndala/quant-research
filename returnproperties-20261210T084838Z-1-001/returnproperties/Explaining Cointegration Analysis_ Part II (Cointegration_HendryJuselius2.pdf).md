# Explaining Cointegration Analysis: Part II

David F. Hendry and Katarina Juselius, supplied 34-page manuscript version. No explicit cover date appears; references include the published 2000 Part I and other 2000 work. The PDF contains draft placeholders and reporting errors, so this note identifies this source version rather than assuming a later corrected edition.

Source: [Cointegration_HendryJuselius2.pdf](<../../Finance/Cointegration_HendryJuselius2.pdf>). Page references follow the PDF. All sections, tables, available figures, and references were inspected; some figure panels are missing from the supplied manuscript.

## Why this matters

A cointegrated spread does not reveal which variable adjusts, how many independent long-run relations exist, or whether the equilibrium is stable enough to forecast. Those are system questions. This paper explains how a vector autoregression separates long-run relationships, adjustment, short-run dynamics, deterministic shifts, and permanent shocks, then illustrates the specification decisions with two weekly gasoline prices.

For an implementer, the central lesson is to determine rank, deterministic terms, and conditioning jointly rather than treat a Johansen test as an isolated software call. An apparently significant second relation can represent near-stationarity of a price itself, rather than useful relative-price information. A statistically fitted equilibrium can also forecast in the wrong direction after its mean shifts. The paper offers a framework for investigating those problems, not a complete trading rule or proof that any detected spread is executable.

## Contribution and scope

Part II extends the single-equation exposition to systems. Its distinctive content is the duality between cointegration and common stochastic trends, the consequences of where intercepts and trends enter, likelihood estimation through reduced-rank regression, rank determination, identification, weak exogeneity, and forecasting after equilibrium shifts. The gasoline example demonstrates how those decisions interact.

This is an explanatory methods paper. A hypothetical three-price system involving crude oil motivates the notation, but the reported empirical estimation uses only two gasoline prices. Results about oil driving gasoline must therefore be distinguished from estimated evidence. Cointegration alone does not establish causal direction, and a zero adjustment row is a statement about long-run weak exogeneity for specified parameters, not unrestricted structural causality.

## VAR, VECM, and sign conventions

Let $x_t$ be a $p$-vector. The basic levels model is

$
x_t=\pi+A_1x_{t-1}+A_2x_{t-2}+\varepsilon_t,\qquad\varepsilon_t\sim IN_p(0,\Omega),
$

with constant parameters, positive-definite innovation covariance, and no residual serial dependence. Gaussianity makes equation-by-equation OLS coincide with unrestricted Gaussian maximum likelihood when regressors are common across equations. Non-Gaussianity does not automatically invalidate every OLS point estimate, but the stated likelihood-based inference requires its assumptions or an appropriate robustness argument.

Use the conventional long-run matrix $K=A_1+A_2-I_p$ and short-run matrix $\Gamma=-A_2$. Then

$
\Delta x_t=\Gamma\Delta x_{t-1}+Kx_{t-1}+\pi+\varepsilon_t.
$

The source instead defines $\Pi=I_p-A_1-A_2=-K$ and writes a minus sign before it. Its reduced-rank convention is $\Pi=-\alpha\beta'$, so the actual level feedback is $+\alpha\beta'x_{t-1}$. This note uses $K=\alpha\beta'$ to prevent sign confusion.

Moving the lagged levels term from $t-1$ to $t-2$, or rewriting the equation in second differences, is a reparameterization of the unrestricted model, not a restriction. The residual sequence and likelihood remain unchanged. Individual coefficient t-statistics can change considerably under that reparameterization, so a larger count of significant terms does not establish greater explanatory power.

The companion matrix is

$
\mathcal A=\begin{pmatrix}A_1&A_2\\I_p&0\end{pmatrix}.
$

All companion eigenvalues strictly inside the unit circle give a stable stationary stochastic component. A unit eigenvalue gives a unit-root direction, while an eigenvalue outside gives explosive behavior. The source's wording “inside or on” must include **at least one on** to distinguish the unit-root case from ordinary stationarity. Polynomial roots in the lag variable are reciprocals of companion roots, another frequent implementation confusion.

## Cointegration rank and common trends

For an $I(1)$ system, $K=\alpha\beta'$ has rank $r<p$, with both $p\times r$ matrices full column rank. The $r$ combinations $\beta'x_t$ are stationary after the relevant deterministic terms are removed; $\alpha$ determines which variables respond to those disequilibria. There are $p-r$ independent permanent stochastic trends.

Reduced rank alone is not sufficient to establish an $I(1)$ process. Nonunit roots must be stable, and the matrix $\alpha_\perp'(I_p-\Gamma)\beta_\perp$ must be nonsingular to rule out additional integration. Here $\alpha_\perp$ and $\beta_\perp$ are full-column-rank orthogonal complements. The draft's rank statements sometimes omit the stability qualification. Full rank of $K$ only excludes a root exactly at one; it does not by itself exclude roots outside the unit circle.

Ignoring deterministic terms and fixed initial components for the moment, the common-trends representation has the form

$
x_t=C\sum_{j=1}^t\varepsilon_j+\text{stationary component},
$

$
C=\beta_\perp[\alpha_\perp'(I_p-\Gamma)\beta_\perp]^{-1}\alpha_\perp'.
$

This formula states exactly which accumulated shocks have permanent effects. Since $\beta'C=0$, the cointegrating combinations remove them. Long-run impact matrix $C$ has rank $p-r$, with permanent innovations proportional to $\alpha_\perp'\varepsilon_t$. These innovations are reduced-form combinations; without further restrictions, they are not uniquely identified economic supply or demand shocks.

The manuscript's displayed common-trends formula uses $\Phi=\Gamma-I_p$ without the corresponding sign correction, and its informal factorization of an entire matrix polynomial by a scalar $(1-z)$ is not generally valid for a partially cointegrated system. The standard representation above uses a consistent sign convention and avoids treating every matrix entry as if it shared the unit-root factor.

For two gasoline prices and $r=1$, price homogeneity gives $\beta'=(1,-1)$ on the stochastic variables. Both prices can share a permanent trend while their difference is stationary. If the second price has zero adjustment to that spread, its cumulated innovations can drive the permanent component, with short-run dynamics determining the scale. It would overstate the result to infer every long-run loading is numerically one from $\alpha$ and $\beta$ alone without specifying the dynamic normalization.

## Deterministic terms are part of the model

In a VECM, an unrestricted constant can generate drift in levels as well as the mean of a cointegrating relation. An unrestricted linear trend can generate a quadratic path in levels. A term restricted to the span of $\alpha$ instead changes the long-run relation's intercept or trend. These placements imply different rank-test distributions and forecast behavior.

For a trend-free cointegrating space, let $g=E[\Delta x_t]$ and $m=E[\beta'x_t]$. Taking expectations gives

$
(I_p-\Gamma)g=\alpha m+\pi,\qquad\beta'g=0.
$

Thus $\pi=(I_p-\Gamma)g-\alpha m$. A software “constant” option cannot be interpreted without knowing whether it is unrestricted or inside the cointegrating relation.

The paper distinguishes five cases, numbered from most to least general:

| Source case | Deterministic specification | Implication |
|---|---|---|
| 1 | Unrestricted constant and trend | Can permit quadratic level trends |
| 2 | Unrestricted constant; trend restricted to cointegration | Linear level trends and possibly trend-stationary relations |
| 3 | Unrestricted constant; no explicit trend | Linear level drift cancels from stationary relations |
| 4 | Constant restricted to cointegration; no trend | Nonzero equilibrium means without deterministic level growth |
| 5 | No constant or trend | Zero equilibrium means and no deterministic growth |

Case numbering differs across software packages. Match the mathematical restrictions rather than copying a case integer. The source has a sentence near the end of Section 8 that swaps the verbal labels for cases 2 and 4; the earlier definitions make the intended interpretation clear. For its gasoline data, approximately zero mean price changes motivate case 4.

Intervention placement also matters. A permanent level shift creates an impulse in first differences; a one-period level blip creates a +1/−1 pair in differences. A step restricted to the cointegrating relation changes its mean, whereas an unrestricted step in a differenced equation can imply continuing growth. These are different economic hypotheses, not interchangeable ways to remove an outlier.

## Likelihood estimation as a reproducible reduced-rank algorithm

For a selected lag order and deterministic specification, define $z_{0t}=\Delta x_t$, $z_{1t}=x_{t-1}$ augmented by any restricted deterministic terms, and $z_{2t}$ containing lagged differences and unrestricted deterministic terms. Regress $z_0$ and $z_1$ separately on $z_2$; retain residual vectors $R_{0t}$ and $R_{1t}$. This concentrates out short-run and unrestricted nuisance coefficients.

Set $S_{ij}=T^{-1}\sum_tR_{it}R_{jt}'$. A computational reconstruction of the canonical-correlation step is the generalized eigenproblem

$
S_{10}S_{00}^{-1}S_{01}v=\lambda S_{11}v.
$

Order eigenvalues $\widehat\lambda_1\ge\cdots\ge\widehat\lambda_p$. Choose the eigenvectors corresponding to the largest $r$, with a valid normalization, as $\widehat\beta$. Then

$
\widehat\alpha=S_{01}\widehat\beta(\widehat\beta'S_{11}\widehat\beta)^{-1}.
$

Recover the concentrated-out coefficients by OLS conditional on those long-run estimates. The draft describes this procedure verbally; the moment-matrix equations here make its implementation explicit. Restricted constants, trends, and shifts belong in the appropriate augmented level block rather than being indiscriminately residualized as unrestricted regressors. Use linear solves and a symmetric/generalized eigensolver rather than explicitly inverting poorly conditioned matrices in production code.

The eigenvalues are squared canonical correlations between residualized level combinations and residualized differences. They are not companion roots or probabilities that a relation is stationary. Small sample eigenvalues need testing and contextual interpretation.

For a candidate rank $r$, the trace statistic is

$
LR_{trace}(r)=-T\sum_{j=r+1}^{p}\log(1-\widehat\lambda_j).
$

Use the effective regression sample $T$ and critical values matching deterministic terms and intervention treatment. Sequentially test rank at most zero, then at most one, and so on. Nonrejection does not prove exact rank. Unmodeled breaks, residual dependence, and I(2) behavior can invalidate the reference distribution. The paper advocates checking roots, adjustment strength, recursive evidence, stationarity of fitted relations, and economic meaning alongside the test, while acknowledging that such judgment is distinct from a mechanically fixed test rule.

## Empirical sample and interventions

The empirical example uses the two gasoline prices from Part I, weekly over 1987–1998. Table 1 labels the usable interval 1987:26–1998:29, and the discussion reports 576 observations. This differs slightly from Part I's stated starting week. The locations, fuel grade, currency/tax basis, source file, and missing-data treatment are not identified. Exact numerical reproduction requires those series and the original preprocessing conventions.

The starting model is a bivariate VAR(2) with a constant and no interventions. Its four companion-root moduli are 0.93, 0.72, 0.72, and 0.56. Thus the estimated unrestricted model is technically stationary, but one direction is persistent enough to motivate a unit-root approximation. The residuals show substantial excess kurtosis and an unusually large movement around 1990:31, associated with the Kuwait war.

The final specification restricts a constant and a war-related step to the cointegrating space, includes current and lagged war impulses unrestricted, and adds seven further outlier interventions. Table 2 lists impulses at 1989:13, 1989:39, 1989:51, 1990:49, 1991:03, and 1993:43, plus a transitory +1/−1 dummy at 1998:11. The source's outlier criterion $|\widehat\varepsilon_{it}|>3.3$ must refer to a standardized residual, given residual scales near 0.02; it is not a literal 3.3-log-unit threshold. The exact iterative selection algorithm and all recalculation steps are not supplied.

The war step is named Ds90.31 in the setup and Table 3, but the restricted equation later prints Ds94.34. Its boundary wording is also potentially off by one relative to the impulse date. These are source inconsistencies to resolve against code. The note retains the war interpretation while flagging the label conflict rather than silently shifting the event to 1994.

Direct war-impulse coefficients are 0.18 and −0.09 at location 1, and 0.11 and −0.02 at location 2. The paper interprets these as approximately +18% then −9%, and +11% then −2%, leaving a roughly 9% direct effect in each location. Since dependent variables are log changes, exact contemporaneous percentage changes are $100(e^b-1)$; moreover, the full dynamic effect also includes feedback through lagged changes and equilibrium correction. Summing the two dummy coefficients is not the complete system impulse response.

The short-run matrix in Table 2 is approximately

$
\widehat\Gamma=\begin{pmatrix}0.52&0.14\\0.05&0.53\end{pmatrix}.
$

The cross-effect from lagged price 2 to price 1 has t-statistic 2.3, while the reverse coefficient's t-statistic is 1.3. Innovations have correlation 0.66. The displayed covariance block has diagonal ones and should be read as a correlation matrix, not raw covariance in log-price units. The model still shows ARCH and nonnormality after interventions; splitting around 1992:40 reportedly removes those features without changing the basic economic findings. Detailed split-sample estimates are not printed.

## Rank choice: what the test says versus the maintained model

Table 3 gives canonical eigenvalues approximately 0.13 and 0.02. Trace statistics are 91.1 against a 95% critical value of 20.0 for rank zero, and 14.4 against 9.1 for rank at most one. Both nulls are rejected by the displayed asymptotic test, formally favoring full rank two and stationary prices. It is incorrect to say the trace test accepts one cointegrating relation.

The authors nevertheless proceed with $r=1$ as an economically motivated near-unit-root approximation. Under full rank the largest companion root is 0.93; the second canonical vector largely resembles price 2 itself and contributes little relative-price interpretation. Its adjustment coefficients are small, though one is statistically significant. With 576 observations, a small departure from a unit root can be detectable while leaving conventional stationary approximations unattractive in finite samples.

The first unrestricted relation has coefficients approximately $(1,-0.97,-0.02,0.02)$ on price 1, price 2, war step, and constant. Its adjustment coefficients are −0.15 in the first equation, $|t|=7.5$, and −0.02 in the second, $|t|=1.2$. The second relation is roughly $(-0.25,1,0.03,0.41)$ and has much slower mean reversion. Figure 4 visually supports a persistent second relation. Nearby prose says it is “more strongly” mean reverting, which conflicts with the graph and subsequent interpretation.

Some referenced recursive-trace and root figures are absent from the supplied draft, which retains captions and “Figure ??” placeholders. Their qualitative behavior is described in the text, but numerical paths cannot be recovered from missing panels. The choice of rank should therefore be presented as the authors' maintained modeling judgment, with full-rank sensitivity still relevant, rather than a uniquely compelled statistical conclusion.

## Identification and testing economic restrictions

Only the product $\alpha\beta'$ is invariant without normalization. For any nonsingular $r\times r$ matrix $Q$, replacing $\beta$ by $\beta Q$ and $\alpha$ by $\alpha Q^{-T}$ leaves the model unchanged. Normalizing a vector and imposing enough restrictions merely to choose a basis does not consume testable economic degrees of freedom.

The paper distinguishes those identifying conventions from additional restrictions that reduce likelihood. Restrictions can be written $\beta_i=H_i\kappa_i$ or $R_i'\beta_i=0$. Common restrictions across all vectors, restrictions on only one vector, and genuinely overidentifying structures require different identification checks. Count independent testable restrictions after accounting for basis invariance rather than blindly counting printed zeros.

In the gasoline example with maintained $r=1$, price homogeneity restricts the two price coefficients to sum to zero. The likelihood-ratio statistic is 0.55 on one degree of freedom, $p=0.46$. After normalizing the first price coefficient to one, the reported relation is approximately

$
ecm_t=p_{1t}-p_{2t}-0.02D_t-0.010,
$

subject to the step-label inconsistency noted above. The step coefficient has $|t|=1.8$ and the constant $|t|=0.6$. Retaining an insignificant intercept can still be justified by the measurement-level and deterministic specification; it is not automatically eliminated by a marginal t-test.

## Weak exogeneity and the conditional model

For inference on $\beta$, zero rows of $\alpha$ mean a variable does not adjust to the long-run relation. With rank $r$, at least $r$ rows must remain capable of supporting the full column rank of $\alpha$, so no more than $p-r$ independent zero-row restrictions are possible. The manuscript reverses an inequality in its verbal explanation. A test of $q$ zero rows normally imposes $qr$ scalar restrictions under regular identification; its changing notation for $s$ should not be copied uncritically into degrees-of-freedom calculations.

For the bivariate rank-one system, the test that price 2 has no long-run adjustment gives LR 0.48 on one degree of freedom and is not rejected. Under homogeneity, adjustments are approximately −0.14 for price 1, $|t|=7.3$, and −0.01 for price 2, $|t|=0.8$. This supports conditioning on price 2 for efficient long-run inference. It does not establish that no contemporaneous or short-run feedback exists.

A conditional equation includes current changes in the weakly exogenous variables because innovations can be correlated. In a Gaussian partition, the contemporaneous projection coefficient is $\Omega_{12}\Omega_{22}^{-1}$; the conditional residual covariance is the corresponding Schur complement. This explains the variance reduction without interpreting correlation as a causal identification scheme.

The reported conditional model is

$
\Delta p_{1t}=0.48\Delta p_{1,t-1}+0.86\Delta p_{2t}-0.33\Delta p_{2,t-1}-0.12ecm_{t-1}+\text{interventions}+v_t.
$

The draft omits a printed plus sign before the 0.86 term; its intended positive effect is clear from the model context. Reported t-statistics are 14.8, 25.1, 7.2, and 8.7; residual standard error is 0.016 and $R^2=0.77$. Five original outlier dummies initially become insignificant after conditioning, but the lower residual scale produces new flagged dates, leaving seven interventions at different locations. The final replacement dates are not listed, so this equation is not a complete final design matrix for exact replication.

## Forecasts, breaks, and practical interpretation

For a first-order levels system $x_t=\pi+Ax_{t-1}+\varepsilon_t$, an $h$-step conditional-mean forecast is $A^hx_T+\sum_{j=0}^{h-1}A^j\pi$. Under stable cointegrating dynamics, forecasts of stationary combinations converge to equilibrium means and forecast changes converge to drift. Forecast levels retain permanent-trend uncertainty. Valid rank restrictions can improve forecast accuracy, but the source does not provide a full held-out forecast comparison or trading evaluation in Part II.

A small adjustment coefficient can accumulate into a large long-run effect. More importantly, a model corrects toward its **specified** equilibrium. If the true spread mean permanently shifts but the model retains the old mean, it predicts convergence in the wrong direction. This is why “equilibrium correction” is more accurate than claiming the model automatically corrects forecast errors. Drift and equilibrium-mean breaks can dominate gains from imposing cointegration.

For reproduction, assemble the exact weekly sample, estimate and diagnose the unrestricted VAR, specify deterministic terms and interventions, then residualize and solve the reduced-rank problem. Report the formal trace-test preference alongside the maintained near-unit-root rank. Test homogeneity and zero adjustment rows before conditioning, and track changes to outlier selection after residual variance falls. Verify stability, long-run impact signs, and numerical equality under reparameterization.

The paper's principal value is a self-consistent systems workflow. Its draft errors, missing graphics, unavailable data identity, and incomplete final dummy list place real limits on exact numerical reproduction. Those limits do not undermine the central distinction between equilibrium relations, adjustment, common trends, and deterministic shifts; they do require explicit documentation before turning the exposition into a claimed replicated statistical model or a live relative-value strategy.
