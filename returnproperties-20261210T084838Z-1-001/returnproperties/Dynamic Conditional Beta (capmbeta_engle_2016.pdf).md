# Dynamic Conditional Beta

Robert F. Engle (2016), *Journal of Financial Econometrics* 14(4), 643–667; DOI 10.1093/jjfinec/nbw006. The supplied article was accepted July 1 and published online August 29, 2016. [Source PDF](<../../Finance/capmbeta_engle_2016.pdf>). Page pointers below use the printed journal pagination; PDF page 1 is journal page 643. The appendix contains sector beta plots rather than a separate estimation algorithm.

## Why this matters

A regression coefficient can change because the covariance between its dependent variable and regressors changes, because regressor variances change, or both. Engle estimates this evolution through a conditional covariance model. This gives beta a direct forecasting interpretation and connects regression, factor exposure and hedging within one system. It avoids specifying an unrelated random walk for each coefficient, but transfers the specification problem to conditional means, variances and correlations.

The empirical contribution is an estimable framework for deciding whether a constant loading, a covariance-implied dynamic loading, or their combination describes returns better. Two examples are particularly useful: three-factor exposures of US industry portfolios and market exposures of financial firms trading in different time zones. These are exposure and likelihood exercises. The paper does not establish a profitable trading strategy or a prospective improvement in hedging performance after costs.

## Conditional regression from a joint model

Write $z_t=(y_t,x_t')'$, with scalar dependent variable $y_t$ and $k$ regressors $x_t$. The starting assumption is a joint conditional Gaussian distribution given information $\mathcal F_{t-1}$:

$
z_t\mid\mathcal F_{t-1}\sim N(\mu_t,H_t),\qquad
H_t=\begin{pmatrix}H_{yy,t}&H_{yx,t}\\H_{xy,t}&H_{xx,t}\end{pmatrix}.
$

All moments are forecasts formed before observing time-$t$ innovations. The conditional regression follows by Gaussian conditioning:

$
y_t=\mu_{y,t}+\beta_t'(x_t-\mu_{x,t})+w_t,\qquad
\beta_t=H_{xx,t}^{-1}H_{xy,t},
$

$
E[w_t\mid x_t,\mathcal F_{t-1}]=0,\qquad
h_{w,t}=H_{yy,t}-H_{yx,t}H_{xx,t}^{-1}H_{xy,t}.
$

These are Equations (1)–(3), pp. 644–645. A numerical implementation should solve the linear system $H_{xx,t}\beta_t=H_{xy,t}$ instead of explicitly inverting an ill-conditioned matrix. The residual variance is a Schur complement; a positive definite joint covariance implies it is positive. Singular or nearly collinear factors require an explicit specification change or regularization, whose economic consequences should be recorded.

For one regressor the coefficient reduces to $\rho_{xy,t}\sqrt{h_{y,t}/h_{x,t}}$. A correlation change alone need not cause beta to move in the same direction if relative volatility changes. With multiple regressors each coefficient is a partial exposure; separate univariate covariance-to-variance ratios generally do not equal the multifactor coefficient.

The covariance formula also defines the best conditional linear projection without Gaussianity when second moments exist. Interpreting it as the full conditional expectation requires additional structure. Elliptical distributions can preserve the linear conditional mean, but their conditional variance need not equal the Gaussian Schur complement unchanged: Student distributions, for example, introduce an observed-regressor-dependent scale. Thus the projection identity is more general than the complete Gaussian likelihood.

## Likelihood, estimation and uncertainty

Let $\theta$ collect fixed parameters in the mean and covariance dynamics. Up to a constant, the joint Gaussian log likelihood is

$
\ell(\theta)=-\frac12\sum_t\left\{\log|H_t(\theta)|+
[z_t-\mu_t(\theta)]'H_t(\theta)^{-1}[z_t-\mu_t(\theta)]\right\}.
$

Estimated DCBs are the plug-in quantities $\hat\beta_t=\beta_t(\hat\theta)$. A time-varying beta is not independently estimated at every date; a fixed collection of volatility and correlation parameters generates the entire path recursively. This distinction matters for parameter counting in information criteria and for uncertainty bands.

The paper invokes standard quasi-maximum-likelihood regularity conditions: identification of a unique interior optimum, differentiability, suitable uniform laws of large numbers and score central-limit behavior, and a nonsingular limiting information matrix. Under a correctly specified conditional mean and covariance, Gaussian quasi-likelihood can remain consistent under non-Gaussian innovations, with robust covariance estimation. Gaussian standard errors are not automatically robust to arbitrary conditional misspecification.

For a particular date, the delta method maps uncertainty in $\hat\theta$ into uncertainty in the estimated exposure. If $G_t=\partial\beta_t/\partial\theta'$, the approximation is $G_t\operatorname{Var}(\hat\theta)G_t'$. A sandwich covariance is appropriate under the relevant quasi-likelihood conditions. This is parameter uncertainty in a specified dynamic model, not an extra independent random beta shock. Pointwise bands also do not constitute a simultaneous confidence band for the entire historical path.

The likelihood can be factored into the density of $x_t$ and the conditional density of $y_t$ given $x_t$. The latter contributes $-\tfrac12\sum_t[\log h_{w,t}+w_t^2/h_{w,t}]$. This is useful computationally, but does not generally make the regressors weakly exogenous for every parameter governing beta. Their marginal distribution contains information about $H_{xx,t}$ and potentially shared covariance parameters. Comparisons that cancel the regressor likelihood require the same marginal specification and estimates in both models.

## Constant and partly constant coefficients

A constant coefficient vector $b$ imposes $H_{xy,t}=H_{xx,t}b$ for every date. A regression with fixed betas and GARCH residual variance is therefore a meaningful alternative to a dynamic covariance-implied regression, not merely an OLS regression with different standard errors. If the regressor and residual parameters separate, the conditional regression likelihood can be optimized independently of the regressor marginal likelihood. Heteroskedastic likelihood weighting still distinguishes this from unweighted OLS.

Section 2.3 partitions $x$ into a dynamic and a constant-coefficient block. With

$
H_{xx,t}^{-1}=\begin{pmatrix}H_t^{11}&H_t^{12}\\H_t^{21}&H_t^{22}\end{pmatrix},
$

the constant second block satisfies $b_2=H_t^{21}H_{x_1y,t}+H_t^{22}H_{x_2y,t}$. Consequently the dimensionally consistent reconstruction is

$
H_{x_2y,t}=(H_t^{22})^{-1}b_2-(H_t^{22})^{-1}H_t^{21}H_{x_1y,t}.
$

The printed Equation (17), p. 648, has the opposite sign arrangement and uses $H^{12}$ where this block multiplication requires $H^{21}$. The expression above is an algebraic correction derived from the preceding partition, not a reported alternative estimator. It should be checked explicitly when implementing the mixed-constraint likelihood.

The article motivates non-nested testing by noting that a chosen unrestricted covariance family and a chosen fixed-beta regression family need not nest. This is specification-dependent. Heteroskedasticity itself does not logically exclude constant beta: $H_t=a_t\Sigma$ with changing positive scalar $a_t$ preserves $H_{xx,t}^{-1}H_{xy,t}$. A variance test alone therefore cannot establish that two general model families are disjoint.

## Model comparison and artificial nesting

Section 3 offers penalized likelihood selection, a Vuong-type comparison of closeness to the data-generating process, and artificial nesting. For Gaussian conditional densities $f$ and $g$, use the observation-level difference

$
m_t=-\frac12\left[\log(h_{f,t}/h_{g,t})+
 e_{f,t}^2-e_{g,t}^2\right],\qquad e_{j,t}=u_{j,t}/\sqrt{h_{j,t}}.
$

The sign follows the visually checked Equation (31), p. 651; losing the minus sign reverses the decision. A positive mean favors $f$. Estimate its uncertainty with a heteroskedasticity and autocorrelation consistent standard error, since the likelihood differences can be serially dependent. The statistic is the mean divided by its estimated standard error, equivalently the intercept t-statistic in a regression of $m_t$ on a constant. If using an unnormalized sum, the corresponding normalization is division by $\sqrt{T}$ times the long-run standard deviation.

Information criteria must use consistent likelihood units. In raw log-likelihood units AIC subtracts the parameter count; BIC subtracts half the parameter count times $\log T$. In the conventional $-2\ell$ representation the penalties double. Equation (32) prints a particular penalty allocation; replication should disclose that convention rather than mix it with an independently computed standard BIC. Penalties become negligible relative to a strictly nonzero population log-likelihood advantage as the sample grows, but not for all equal-fit or overlapping-model cases.

The preferred artificial nesting is

$
y_t=x_t'\zeta+(x_t\odot\hat\beta_t)'\nu+
\sqrt{h_{e,t}}\epsilon_t.
$

Each factor enters both directly and multiplied by its estimated time-varying loading. Under $\nu=0$ the model has fixed coefficients. Under $\zeta=0$ it uses only the scaled dynamic component; reproducing the original unscaled DCB would additionally set $\nu$ to a vector of ones. Estimating both components allows shrinkage or recalibration of the covariance-implied exposure rather than forcing it to enter unchanged.

Generated regressors create an inference qualification. The paper shows that the cross-derivative condition needed to ignore first-stage uncertainty holds under the fixed-beta null because the dynamic-component coefficients are zero. Under the dynamic alternative the cross term is generally nonzero. Engle explicitly says that the needed adjustment under the alternative has not been worked out here (p. 652). The reported significance of the fixed component in a model already containing dynamic components should therefore not receive the same unqualified interpretation as a test against the fixed-beta null. Consistency and a valid unadjusted t-test are distinct claims.

## Industry portfolios: data and reconstruction

Section 5 uses daily returns for Kenneth French's 12 industry portfolios over 1963–2011, with market excess return, HML and SMB. For each industry $j$ the comparison concerns

$
r_{j,t}-r_{f,t}=\alpha_j+\beta_{j,m,t}(r_{m,t}-r_{f,t})+
\beta_{j,h,t}HML_t+\beta_{j,s,t}SMB_t+\varepsilon_{j,t}.
$

The four specifications are constant-beta OLS with robust standard errors; constant-beta regression with GJR-GARCH residuals; pure DCB; and nested DCB with GJR-GARCH residuals. OLS is not the only constant-beta baseline. Daily data and the three-factor conditioning are essential: a quarterly rolling regression would not reconstruct this experiment.

For DCB the author estimates GJR-GARCH marginal variances and a trivariate DCC model for the factors once. The same factor covariance forecasts are used for all industries. Pairwise correlations between the industry return and each factor follow DCC using the dynamic parameters estimated from the factor system. Unconstrained industry-specific alternatives sometimes produced persistence greater than one; the Schwarz criterion uniformly preferred the restricted covariance construction. This pooling is a material modeling choice, not just an implementation convenience.

A standard notation for the described recursions is

$
h_{i,t}=\omega_i+a_i r_{i,t-1}^2+c_i r_{i,t-1}^2
\mathbf1_{\{r_{i,t-1}<0\}}+b_i h_{i,t-1},
$

$
Q_t=(1-a-b)\bar Q+a\epsilon_{t-1}\epsilon_{t-1}'+bQ_{t-1},\qquad
R_{ij,t}=Q_{ij,t}/\sqrt{Q_{ii,t}Q_{jj,t}}.
$

The mean treatment must match the modeled return innovations; the paper's later financial-firm equation writes these using returns directly. Combine $R_t$ and marginal standard deviations to construct $H_t$, solve for the three betas, then estimate the nested regression and its residual variance. Verify positive definiteness after assembling pairwise components. Separate pairwise fits do not by themselves guarantee a valid larger correlation matrix.

The article gives the data source, date span, factor set and variance/correlation families, but not a complete executable specification. It does not report every industry's estimated GJR/DCC parameters, initialization and backcast settings, optimizer tolerances, missing-date handling, full daily sample counts or the exact HAC bandwidth. The tables report EViews estimation. Data vintages and those software choices must be supplied and documented by a reproducer. This is a full-sample comparison; there is no train/validation/test split, transaction-cost model or investment rebalancing rule.

## Industry findings and interpretation

Table 1 reports lower Schwarz criteria for DCB for all 12 industries; the table uses a negative-log-likelihood convention, so smaller is better. For Business Equipment the values are 1.597089 versus 1.706647, and for Money 0.716225 versus 0.875159. The positive Vuong statistics range from 3.333880 for Chemicals to 15.94370 for Nondurables; all favor DCB at conventional thresholds. They demonstrate improved likelihood within these specified families, not a universal ranking of every possible beta estimator.

Table 2 shows very strong dynamic-component t-statistics: market DCB t-statistics range from 21.9 to 52.6, HML from 26.9 to 46.8, and SMB from 9.16 to 45.4. Almost all fixed components are also individually significant; exceptions include Durables' SMB at 1.05 and Energy's HML at 0.55. Several fixed HML and SMB coefficients are negative—the signs are clear in the rendered table although extraction drops them. The author notes that dynamic scaling coefficients are usually below one, consistent with useful shrinkage of raw DCBs. Exact scaling estimates for the industries are not tabulated.

The asset-pricing result is more qualified. Table 3 gives nested-model alpha t-statistics of −2.81 for Durables, −3.06 for Manufacturing, −2.76 for Money and −3.23 for Utilities, while Health is +3.83. Thus dynamic exposures do not eliminate all industry pricing errors. Constant-beta GARCH has eight individually significant alphas versus five in the nested specification at an approximate two-sided 5% threshold. These counts are not a joint cross-industry alpha test and are not multiplicity-adjusted.

Figures 1–3 and Appendix Figures A.1–A.2 plot quarterly averages of approximately 12,000 daily loadings. Business Equipment's HML loading becomes strongly negative during the 1990s, reaching around −2. Energy switches between growth-like and value-like behavior. Money becomes more growth-like before the crisis, then more value-like as its equity declines; its market loading rises less dramatically in the three-factor model than it would in a single-factor model. These are conditional style descriptions. A changing beta may reflect business composition, leverage, prices or covariance estimation; the plots do not separately identify a structural cause.

## International firms, asynchronous prices and systemic risk

Section 6 adds a second difficulty: foreign markets close before the New York global-market ETF. The foreign firm's close-to-close return overlaps both current and previous New York returns. A contemporaneous-only beta can therefore understate exposure without any exploitable lagged market inefficiency.

The working regression includes both $R_{m,t}$ and $R_{m,t-1}$. Since the latter is already known at $t-1$, Engle conditions the joint moment model on $\mathcal F_{t-2}$ rather than incorrectly assigning a nonzero conditional variance to an already known regressor. With zero means for exposition,

$
\begin{pmatrix}b_{i,t}\\c_{i,t}\end{pmatrix}
=\operatorname{Var}_{t-2}\begin{pmatrix}R_{m,t}\\R_{m,t-1}\end{pmatrix}^{-1}
\operatorname{Cov}_{t-2}\left(\begin{pmatrix}R_{m,t}\\R_{m,t-1}\end{pmatrix},R_{i,t}\right).
$

If global returns are serially independent, the factor covariance matrix is diagonal and each coefficient simplifies to a covariance/variance ratio. For implementation the author approximates these two-period moments using lagged one-period volatility and DCC estimates. The lagged correlation is estimated from pairs $(R_{i,t},R_{m,t-1})$ and then itself lagged one day. DCC nonconvergence triggers fixed correlation-dynamics parameters $(0.01,0.98)$. These approximations and fallback are explicit in Equations (49)–(50), not exact identities.

The nested model is

$
R_{i,t}=(\phi_1b_{i,t}+\phi_2)R_{m,t}
 +(\phi_3c_{i,t}+\phi_4)R_{m,t-1}+u_t.
$

The residual has an MA(1) component together with GJR-GARCH heteroskedasticity. Non-synchronous observations can induce moving-average structure even if local-time efficient returns are martingale differences. The reported two-day exposure is $\beta^*_{i,t}=\phi_1b_{i,t}+\phi_2+\phi_3c_{i,t}+\phi_4$. Summing all four terms is appropriate to the paper's persistent market stress interpretation; it is not the instantaneous response to a single isolated one-day shock with the other lag held fixed.

SRISK asks how much capital a financial firm would need under a crisis. Here a crisis is a 40% global equity decline over six months and the capitalization criterion is 8% of the specified asset measure. The paper refers the full capital-shortfall simulation method to Brownlees and Engle. It does not provide enough simulation, balance-sheet and debt-evolution detail to reproduce all SRISK values from this article alone. Beta is an input to that larger calculation, not SRISK itself.

## Financial-firm sample and numerical evidence

Table 4 averages 1,068 individually estimated models as of February 23, 2015, with data beginning in 2000 or when available. The global benchmark is the ACWI ETF. Average GJR coefficients are $a=0.082251$, $c=0.055865$, $b=0.867158$ and $\omega=2.5\times10^{-5}$. The table averages reported standard errors as well; these are not standard errors of the cross-sectional mean. For symmetric innovations a rough persistence calculation from the averaged coefficients is $a+c/2+b=0.9773415$. This arithmetic is illustrative and does not establish stationarity for every individual fit.

Average contemporaneous DCC parameters are 0.013313 and 0.972083, while lagged DCC averages are 0.009681 and 0.970297. In the nested regression the mean contemporaneous constant contribution is 0.240926 and the mean coefficient multiplying the contemporaneous DCB is 0.457231. Their significance frequencies are 77.06% and 72.19%. The lagged constant averages 0.136385 and its DCB multiplier 0.374818, with frequencies 59.55% and 52.06%. A multiplier is not itself the complete beta, and multiplying separate cross-sectional averages need not reproduce the average fitted exposure.

Table 5 reports rejection frequencies in the order current constant, current DCB, lagged constant, lagged DCB:

| Region | Current constant | Current DCB | Lagged constant | Lagged DCB |
|---|---:|---:|---:|---:|
| Asia | 0.680 | 0.433 | 0.673 | 0.578 |
| Europe | 0.763 | 0.950 | 0.661 | 0.537 |
| Americas | 0.950 | 0.904 | 0.352 | 0.377 |
| Africa | 0.739 | 0.739 | 0.608 | 0.652 |

These use one-tailed 5% tests with coefficient/standard error exceeding 1.64. They are not two-sided 5% tests. Regional firm counts, multiple-testing corrections and a complete generated-regressor adjustment under dynamic alternatives are not provided. The time-zone pattern is nevertheless consistent with the mechanism: lagged effects matter less for the Americas, while Asia shows more lagged than contemporaneous DCB significance.

Figures 5–8 show BNP Paribas, Deutsche Bank, Crédit Agricole and Barclays. BNP's beta averages near 1.5 but approaches 3 in the European sovereign crisis; Deutsche Bank rises above 2.5; Crédit Agricole reaches roughly 3.5. The financial crisis and sovereign crisis have different beta signatures across banks. These illustrative selections are among the highest-SRISK European firms, so they are not an unbiased sample of bank exposure changes.

## Replication priorities and limits

A faithful reproduction should first validate the conditional covariance-to-beta mapping on simulated positive definite matrices, then fit the published families using the historical daily French data. Preserve return units and mean conventions, shared factor dynamics, initialization and convergence diagnostics. Reproduce likelihood and alpha tables before drawing portfolio conclusions. The international exercise additionally needs synchronized calendars, exact local closing times, FX and listing conventions, the ACWI return definition, MA initialization and the specified fallback rule. Several of these operational details are absent and require explicit research choices.

For a new prospective experiment, refit parameters using only the expanding or rolling sample available at each date, forecast the covariance, and compare exposure or hedge errors out of sample against fixed-beta, rolling and other dynamic alternatives. That is a proposed extension, not a reported result. The original evidence supports economically substantial changes in conditional exposures and better in-sample likelihoods. Its practical lesson is to estimate beta together with the moments that define it, while retaining constant components, inference qualifications and timing information rather than treating a smooth historical curve as a directly observed risk parameter.
