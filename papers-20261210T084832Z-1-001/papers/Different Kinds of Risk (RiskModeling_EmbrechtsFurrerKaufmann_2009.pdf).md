# Different Kinds of Risk

Paul Embrechts, Hansjörg Furrer and Roger Kaufmann. [Source PDF](<../../Finance/RiskModeling_EmbrechtsFurrerKaufmann_2009.pdf>). The supplied 22-page manuscript has no explicit publication date on its title page; “2009” is part of the library filename. Its discussion of proposed regulatory schedules and references through 2006 should be read in that historical context. Page numbers below match the manuscript. No empirical appendix or portfolio dataset is included.

## Why this matters

The paper compares market, credit, operational and insurance risks using a common loss-distribution framework, then shows why a common framework does not justify identical distributional assumptions. Its most useful contributions are explicit counterexamples to automatic diversification, exact conditions for time scaling, and a reconstructible variance-covariance life-insurance model with expert-specified dependence.

A central warning is that a sophisticated capital calculation can fail at the level of basic mathematics. Correlation requires finite second moments; expected shortfall may be infinite; a VaR quantile can increase more than proportionally when risks are pooled. Changing the reporting statistic cannot cure an unsuitable infinite-mean model. The review is a methodological synthesis rather than a newly estimated empirical study, and the regulatory examples are not current legal requirements.

## Loss convention and risk measures

The authors use positive loss $X$ and a risk functional $\rho(X)$. Their coherence conditions are cash translation $\rho(X+c)=\rho(X)+c$, positive homogeneity, monotonicity and subadditivity. With this sign convention an extra deterministic loss increases capital; adding available cash would reduce the net loss. Confusing loss with terminal wealth reverses the translation sign.

VaR is the lower quantile

$
\operatorname{VaR}_\alpha(X)=\inf\{x:F_X(x)\geq\alpha\}.
$

It describes a terminal horizon loss, not the worst drawdown or funding need along the path. Fixing the portfolio through the horizon is a separate modeling assumption shared by many one-period risk measures. VaR also says nothing about the magnitude of losses beyond its cutoff.

For continuous distributions expected shortfall is the conditional mean above that quantile. The more general definition is

$
\operatorname{ES}_\alpha(X)=\frac1{1-\alpha}\int_\alpha^1
\operatorname{VaR}_u(X)\,du.
$

This handles probability mass at the threshold. The paper explicitly notes that its simple conditional-expectation definition needs modification for noncontinuous risks. Finite expected shortfall also requires an integrable upper tail; coherence does not imply that every heavy-tailed model produces a finite capital number.

## Exact heavy-tail counterexample

Example 1 takes independent $X_1,X_2$ with $F_X(x)=1-x^{-1/2}$ for $x\geq1$. Each has infinite mean and $\operatorname{VaR}_\alpha(X)=(1-\alpha)^{-2}$. The sum has, for $x\geq2$,

$
F_{X_1+X_2}(x)=1-\frac{2\sqrt{x-1}}{x}
<1-\sqrt{2/x}=F_{2X}(x).
$

The square root covers $x-1$ and is then divided by $x$; the rendered formula on p. 5 resolves an ambiguous extraction. The inequality follows from $4(x-1)>2x$ for $x>2$. Thus the independent sum has a higher quantile than twice the individual risk: VaR is strictly superadditive at nontrivial probability levels here. Dependence has not been introduced to manufacture the failure—independence is enough.

At 95%, each VaR is 400, so two stand-alone VaRs sum to 800. Solving the sum quantile gives $x=2[1+\sqrt{1-q^2}]/q^2$, $q=1-\alpha$, approximately 1,599. This is an arithmetic illustration derived from the displayed CDF, not a numerical table in the paper. Switching to expected shortfall gives infinity and does not provide a useful finite alternative without reconsidering the tail model.

Example 2 contrasts jointly normal risks. Their summed standard deviation is no greater than $\sigma_1+\sigma_2$, and the standard normal quantile is nonnegative for $\alpha\geq0.5$. Hence their VaR is subadditive over that range. The proof uses a joint normal model, not merely normal marginals, and the nonnegative quantile is essential. Analogous results extend to appropriate linear portfolios from one jointly elliptical family; correlation alone does not specify arbitrary non-elliptical dependence.

## Mapping positions and correcting a sign

Portfolio value is modeled as $V(t;Z_t)$ for risk-factor vector $Z_t$. For horizon $h$, loss is $L=-[V(t+h)-V(t)]$. With changes $\Delta Z=Z_{t+h}-Z_t$, a first-order approximation is therefore

$
L\approx-\nabla_ZV(t;Z_t)'\Delta Z-\partial_tV(t;Z_t)h.
$

If explicit time effects are suppressed, the remaining term still has a minus sign. Printed Equation (3), p. 7, writes $+\nabla V'\Delta Z$ despite the preceding positive-loss definition. That is a sign error, not a different convention consistently adopted throughout the source. The corrected expression above follows directly from its definition. A model that omits a factor leaves a blind spot regardless of the precision of its later quantile calculation.

The three market-risk engines are linear-normal analytical aggregation, historical simulation and Monte Carlo simulation. Historical scenarios preserve the observed joint factor moves when applied as whole vectors, but their empirical dependence is still an assumption about the future. Saying that no explicit dependence distribution is fitted does not mean dependence is irrelevant. Monte Carlo requires a fitted or otherwise specified joint process, and full revaluation can handle nonlinear mappings that a delta approximation cannot.

The manuscript distinguishes unconditional long-run distributions from forecasts conditional on recent information, such as GARCH volatility. A stationary unconditional model need not be adequate immediately after a shock. Conversely, a short-run conditional forecast is not automatically the right year-ahead solvency distribution. The horizon and conditioning set must be explicit before comparing risk numbers.

## Structural and intensity-based credit models

The structural example specifies firm assets by

$
dA_t=A_t(\mu\,dt+\sigma\,dW_t).
$

Default occurs only at maturity $T$ when assets fall below deterministic barrier $x$. Its probability is

$
P(A_T\leq x)=\Phi\left(\frac{\log(x/A_0)-(\mu-\sigma^2/2)T}
{\sigma\sqrt T}\right).
$

This is a terminal-barrier probability, not a first-passage probability. It requires asset value and asset volatility, which are not generally observed directly. The model's measure and drift must match the task: physical default forecasting and risk-neutral debt pricing are different exercises. No firm-level calibration or estimation routine is supplied here.

The reduced-form discussion assumes a risk-neutral default intensity $\lambda_t$. In the Cox-style setting, pre-default survival is an appropriate conditional expectation of $\exp[-\int_t^T\lambda_u\,du]$. The zero-recovery bond value discounts using $r_u+\lambda_u$. Under recovery of market value with fractional loss $\ell_u$, the effective discount rate is $r_u+\lambda_u\ell_u$ under the stated technical conditions. These formulas should not be generalized to every filtration or recovery convention without checking the intensity construction and conditioning on survival.

Recovery of face value and recovery of pre-default market value are not interchangeable. The article describes the latter as a fraction of the claim value immediately before default. Dependence among rates, intensity and losses remains inside the expectation; replacing each by an independent average can change the bond price. Portfolio credit risk also includes migration, not merely default. The source's historical regulatory discussion uses that distinction when assessing which models cover the required risk categories.

## Time scaling: conditions and exact formulas

For iid zero-mean Gaussian daily log losses with variance $\sigma^2$, the $n$-day sum is Gaussian with variance $n\sigma^2$, and VaR scales exactly as $\sqrt n$. Independence alone gives additive variances only with finite second moments and the appropriate common variance; it does not make the quantile scale in that way for arbitrary distributions.

If daily return mean is $\mu$, daily loss mean is $-\mu$, and

$
\operatorname{VaR}^{(n)}_\alpha=
\sqrt n\operatorname{VaR}^{(1)}_\alpha-(n-\sqrt n)\mu.
$

A positive return drift reduces the longer-horizon positive-loss quantile. The correction cannot be dropped merely because the one-day mean is small when extrapolating to a long horizon. This is a log-loss calculation; converting to a simple-return or dollar loss requires the appropriate nonlinear transformation and current portfolio mapping.

For a stationary Gaussian AR(1) loss process $L_t=\lambda L_{t-1}+\epsilon_t$, $|\lambda|<1$, with iid innovations of variance $\sigma_\epsilon^2$, daily variance is $\gamma_0=\sigma_\epsilon^2/(1-\lambda^2)$. The aggregate variance can be written transparently as

$
\operatorname{Var}\left(\sum_{t=1}^nL_t\right)
=\gamma_0\left[n+2\sum_{k=1}^{n-1}(n-k)\lambda^k\right].
$

Consequently the VaR multiplier at a fixed nonzero Gaussian quantile is

$
\sqrt{\frac{1+\lambda}{1-\lambda}
\left[n-\frac{2\lambda(1-\lambda^n)}{1-\lambda^2}\right]}.
$

This is Equation (5). It reduces to $\sqrt n$ at zero autocorrelation and to one at $n=1$. Positive autocorrelation generally increases aggregate variance relative to the iid benchmark. For $n=10$, $\lambda=0.2$, the multiplier is about 3.79 rather than 3.16, an illustrative calculation from the formula. This is an unconditional stationary result, not a conditional forecast given today's observed loss.

For GARCH, jumps and more complicated dynamics, scaling can depend on confidence level as well as horizon. The authors cite evidence that square-root scaling can approximate some moderate quantiles, while warning against extrapolation toward arbitrarily extreme levels. That is not an error bound valid for every fitted model. Changing 95% to 99% and one day to ten days simultaneously needs a model of both tail shape and temporal aggregation; there is no universal scalar conversion.

## Operational risk and infinite moments

The historical operational-risk discussion distinguishes volume-based proxies from a loss-distribution approach targeting a one-year 99.9% VaR. The source describes summing eight business-line stand-alone VaRs and potentially allowing dependence-based reductions. It then challenges the presumption that pooling must lower capital.

A cited analysis suggests infinite-mean severity models in six of eight lines. This is a fitted-model conclusion from another study, not proof that real-world losses have an infinite economic mean. With such fitted tails, however, ordinary correlation is not defined and expected shortfall is infinite. A finite sample correlation can still be numerically calculated, but it lacks the population interpretation being assumed. Model diagnostics and uncertainty about the tail index are therefore essential before using a correlation-based diversification credit.

The paper does not provide raw operational-loss observations, frequency parameters, severity thresholds or a complete calibration. Its point is methodological: a convenient capital aggregation formula cannot be justified by naming a risk category if the assumed marginal distributions violate the mathematics behind that formula.

## Life-insurance model: inputs and implementation

Reserve risk is separated into stochastic claims variation, parameter changes such as longevity improvement, and model inadequacy such as missed policyholder options. Increasing portfolio size may diversify idiosyncratic claims noise; it does not eliminate a common mortality improvement or systematic behavioral change. The discussion of guaranteed annuity options illustrates how interest rates and longevity can make previously neglected promises valuable.

The parametric life model takes best-estimate liability value $L(Z)$, with no prudence margin, and linearizes liability changes:

$
\Delta L=b'X,\qquad X\sim N(0,\Sigma),\qquad
\operatorname{Var}(\Delta L)=b'\Sigma b.
$

A larger liability is a loss to surplus, so this positive derivative convention differs from the asset-value sign correction above. Sensitivities are approximated by $b_k\approx[L(Z+\varepsilon e_k)-L(Z)]/\varepsilon$. The example step is $\varepsilon=0.1$, but factor units and the meaning of that perturbation must be declared. A single absolute step is not suitable for every mortality rate and behavioral proportion.

The six named factors, R1–R6, are mortality, longevity, disability, recovery, surrender/lapse and annuity take-up. Longevity is illustrated by $q(x,t)=q(x,t_0)\exp[-\lambda_x(t-t_0)]$. The liability engine projects cash flows and discounts on the current risk-free curve. Contract data, mortality bases and behavioral cash-flow formulas are not supplied, so liability sensitivities cannot be independently reproduced numerically from this paper alone.

The covariance is $\Sigma=DRD$, where $D$ contains shock standard deviations. Both dependence and scale are expert opinion, not time-series estimates. Table 2 uses individual and group business, each with six factors. Its full 12-by-12 matrix is represented compactly as

$
R=\begin{pmatrix}B&B\\B&B\end{pmatrix},\qquad
B=\begin{pmatrix}
1&0&0&0&0&0\\0&1&0&0&0&0\\0&0&1&0&0&0\\
0&0&0&1&0&0\\0&0&0&0&1&0.75\\0&0&0&0&0.75&1
\end{pmatrix}.
$

Corresponding individual/group factor shocks are perfectly correlated, so the matrix is singular. This is positive semidefinite, not necessarily an error; a sampler should use an eigenvalue factorization or six shared shocks rather than demand a full-rank Cholesky factor. The lapse/take-up correlation is 0.75 within and across business types; other cross-factor entries are zero.

Table 3 is inconsistent with the six-factor listing: it adds an undefined R7 and gives seven scale entries per business type. Individual entries are 5, 10, 10, 10, 25, 0, 10 percent; group entries are 5, 10, 20, 10, 25, 0, 10. R6 is shown with zero scale despite being a named factor. A reproducer must retain this discrepancy and seek the intended specification rather than silently inventing an R7 or moving the final 10 into R6. Exact replication of the full life-model capital is blocked by that ambiguity as well as missing liabilities.

The stated risk measure is 99% expected shortfall. For a zero-mean normal loss with standard deviation $s$, its analytical value is $s\phi(z_{0.99})/0.01\approx2.6652s$, while 99% VaR is about $2.3263s$. These multipliers implement the specified model; the paper does not provide a numerical insurance portfolio on which to calculate a final amount.

## Non-life losses and aggregate capital

The non-life framework uses accident year rather than reporting year. Current-year claims are separated into frequent small claims with an aggregate gamma distribution and large claims following a compound Poisson model with Pareto severities. Previously incurred but unsettled claims contribute reserve risk: payments during the year plus ending provisions minus starting provisions. That one-year reserve result is modeled with a shifted lognormal law.

The construction first convolves small and large current-year claims under independence, then convolves current-year and reserve risk under another independence assumption. Neither is an empirical finding established in this manuscript. Catastrophes, inflation or common reserving practice could create dependence requiring a different construction. Gamma shape/scale, Poisson frequency, Pareto threshold/index, lognormal parameters, shifts and calibration data are not supplied.

Diversification benefit is defined as $D_\rho=\sum_i\rho(X_i)-\rho(\sum_iX_i)$. It may be negative for VaR. Beyond infinite-mean examples, the authors give a highly skewed finite-loss example: a 97% probability of EUR 100,000 and a 3% chance of EUR 10 million or more. Individual 95% VaR is EUR 100,000, while independent pooling creates a greater than 5% chance of at least one large event, so the pooled quantile exceeds EUR 10 million. If both risks always move together, VaR is additive. Thus independence need not minimize a quantile, and comonotonicity need not maximize every VaR for given marginals.

The manuscript's statement that independence implies zero correlation assumes correlation exists. Its earlier infinite-moment discussion shows why that qualification matters. Dependence bounds can be calculated in principle, but useful capital numbers still require defensible information about joint tails and marginal uncertainty.

## Reproduction priorities and limits

The exact Pareto counterexample, Gaussian AR scaling and specified correlation matrix are suitable analytical verification targets. The life and non-life architectures can be implemented only after supplying explicit contract, severity, frequency, valuation and shock-unit inputs. Numerical source inconsistencies should be resolved before claiming a regulatory-model reproduction.

The paper's strongest lesson is to check the loss convention, moment existence, horizon and dependence model before interpreting an aggregation benefit. A single capital number can summarize a chosen model, but cannot establish that missing risks are absent or that a tail extrapolation is empirically secure. Qualitative controls and understanding of the institution remain necessary where data or a coherent probabilistic specification are insufficient.
