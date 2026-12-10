# Forecast Combinations

Allan Timmermann. Chapter 4, *Handbook of Economic Forecasting*, volume 1, edited by Graham Elliott, Clive W. J. Granger, and Allan Timmermann, 2006, pp. 135–196. DOI: 10.1016/S1574-0706(05)01004-9. Source: [original PDF](<../../Finance/CombiningForecasting_Timmerman_2006.pdf>). The original basename is preserved. Printed pages equal PDF pages plus 134. This note covers the full chapter, including its theoretical examples and G7 forecasting illustration. It is a synthesis of methods and prior evidence, not the original source of every method reviewed.

## Why this matters

The forecast with the lowest individual error need not be the only useful forecast. Another forecast can hedge its mistakes, supply information in rare states, or adapt differently to structural change. Conversely, the mathematically optimal combination can perform poorly when its many covariance terms must be estimated from little data. Forecast combination is therefore both an information problem and an estimation-risk problem.

The chapter's principal contribution is to connect the familiar two-forecast diversification calculation to general loss functions, nonstationarity, shrinkage, clustering, and probabilistic forecasts. The empirical section shows that simple combinations often beat a rule selecting the historically best individual model. Its conclusion is conditional: useful combination depends on error covariance, relative forecast quality, sample length, instability, and the user's loss. Equal weighting is a demanding benchmark, not a universally optimal answer.

## Define the decision and the information available

At origin $t$, let $\widehat y_{t+h,t}$ be an $N$-vector of forecasts of scalar outcome $y_{t+h}$. The user's information includes those forecasts, their available histories, realized outcomes through $t$, and any additional permitted state variables. Choose a mapping $C$ and parameters $\omega$ to minimize

$
E\!\left[L\!\left(y_{t+h}-C(\widehat y_{t+h,t};\omega)\right)\mid\mathcal F_t\right].
$

Optimality is relative to the specified mapping class and loss function. Squared loss targets a conditional mean; absolute or quantile loss targets other features. Under general nonlinear loss, higher moments can matter. A consensus point forecast cannot generally preserve all information relevant to every decision maker.

There are two distinct reductions of information. Each forecaster first compresses its raw information into a forecast. The user then compresses the forecast panel into a combination. If all underlying raw variables and a correctly specified population model were available, pooling raw information could be more informative. In practice private information may be unavailable, and estimating a huge “super model” can have much greater variance than combining a smaller set of forecasts. The chapter explicitly treats this bias–variance trade-off rather than assuming that forecast pooling recovers the full information union.

A forecaster's loss also affects what is reported. An intentionally biased forecast under asymmetric loss can be optimal for that forecaster. The combination user should not label every nonzero mean error irrational without considering objectives. If biases vary with uncertainty, a constant intercept alone may not correct them.

## Population linear combinations under squared loss

For an affine forecast $a+w'\widehat y$, population least squares gives

$
w^*=\Sigma_{\widehat y\widehat y}^{-1}\sigma_{\widehat y y},\qquad a^*=\mu_y-(w^*)'\mu_{\widehat y},
$

assuming an invertible forecast covariance. Without an intercept, use second moments rather than centered covariances: $w^*=E[\widehat y\widehat y']^{-1}E[\widehat yy]$. These are different optimization problems. With jointly Gaussian target and forecasts, the affine conditional mean is optimal among all squared-loss forecasts based on the forecast vector. Outside that setting it is the best affine projection, not necessarily the best nonlinear predictor.

A particularly useful restricted problem assumes unbiased member forecasts and imposes $\mathbf1'w=1$, with no intercept. Let $e=\mathbf1 y-\widehat y$, so the combination error is $e_c=w'e$. If $\Sigma_e=E[ee']$ is positive definite, minimize $w'\Sigma_ew$ subject to the sum constraint to obtain

$
w^*=\frac{\Sigma_e^{-1}\mathbf1}{\mathbf1'\Sigma_e^{-1}\mathbf1},\qquad \operatorname{var}(e_c^*)=\frac1{\mathbf1'\Sigma_e^{-1}\mathbf1}.
$

The proof is a Lagrange-multiplier calculation: $\Sigma_ew$ must be proportional to the all-ones vector; the budget constraint determines the multiplier. This is the minimum-variance-portfolio problem for forecast errors. It does not require weights to be nonnegative. If forecasts are biased, their second moment includes squared bias and should not be confused with centered covariance. Affine bias correction, a second-moment objective, or explicit modeling of conditional bias is then necessary.

For two unbiased forecasts, variances $\sigma_1^2,\sigma_2^2$, and covariance $\sigma_{12}=\rho\sigma_1\sigma_2$, the weight on forecast one is

$
w^*=\frac{\sigma_2^2-\sigma_{12}}{\sigma_1^2+\sigma_2^2-2\sigma_{12}},
$

and minimized variance is

$
\sigma_c^{2*}=\frac{\sigma_1^2\sigma_2^2(1-\rho^2)}{\sigma_1^2+\sigma_2^2-2\rho\sigma_1\sigma_2}.
$

The denominator is $\operatorname{var}(e_1-e_2)$; singular identical-error cases require separate treatment rather than literal division by zero. The feasible set contains each individual forecast, so the population optimum cannot be worse than the better member. This fact says nothing about estimated weights' future performance.

A negative weight can hedge common errors. Suppose forecast one is noisier, $\sigma_1>\sigma_2$. Its optimal weight becomes negative when $\rho>\sigma_2/\sigma_1$. At exactly that correlation, the better second forecast encompasses the first for this restricted problem. Correlation approaching one does not necessarily eliminate gains when error scales differ and unrestricted weights can subtract their common component. Thus the simple slogan “lower correlation always means a larger gain” is incomplete; Figure 1 displays the nonmonotonic surface.

Inverse-variance weights, $w_1=\sigma_2^2/(\sigma_1^2+\sigma_2^2)$, ignore covariance. They coincide with the optimum when errors are uncorrelated, and also in the symmetric equal-variance two-member case. Equal weights have variance $(\sigma_1^2+\sigma_2^2+2\rho\sigma_1\sigma_2)/4$. With two equal-variance errors, equal weighting is optimal regardless of admissible correlation. For many forecasts, equal variance and identical pairwise correlation are sufficient for equal-weight optimality. More generally constant row sums of a positive-definite error covariance imply it. These are population symmetry conditions, not empirical guarantees that every panel is exchangeable.

Bias can overwhelm diversification. If the first forecast is unbiased and the second has mean error $\mu_2$, both with variance $\sigma^2$, a sum-to-one combination without intercept is worse than the first whenever

$
(\mu_2/\sigma)^2>\frac{2w(1-\rho)}{1-w},\qquad 0<w<1.
$

This example explains why blindly combining forecasts based only on centered variances can be harmful. If covariance is perfect, adding a biased member has no variance-diversification benefit to compensate for its bias.

## Asymmetric loss and rare-state value

The chapter analyzes linex loss, equivalent up to an additive constant to $L(e)=\exp(ae)-ae-1$. Positive $a$ penalizes positive errors, hence underprediction, more heavily. Under a Gaussian conditional distribution $y\mid\widehat y$ with mean $m$ and variance $v$, minimizing expected linex loss gives

$
\widehat y^{\rm linex}=m+\frac a2v.
$

This follows by setting $E[\exp(a(y-\widehat y))\mid\widehat y]=1$. With a jointly Gaussian target/forecast vector and constant conditional residual variance, the optimal affine slopes remain the MSE slopes and the intercept gains $av/2$. A nonzero optimal bias is then a response to loss, not necessarily misspecification.

The slope invariance extends to certain elliptically symmetric settings and losses expressible through error mean and variance, under the cited regularity conditions. It is not a general result for arbitrary non-Gaussian distributions. If regimes have different covariance structures, loss asymmetry can change slopes as well as the intercept, and a forecast irrelevant under MSE can become useful for a tail-sensitive decision.

Section 2.5 demonstrates this with a two-Gaussian mixture. Both regime target means and forecast means are one. Target standard deviations are 3 in state one and 1 in state two. Forecast covariance is $0.8\sigma_{y1}^2I$ in state one and $0.5\sigma_{y2}^2I$ in state two. Correlations with the target are $(0.9,0.2)$ in the first state and $(0,0.8)$ in the second. For mixture probability $p$, define $m_s=\mu_{ys}-a_0-w'\mu_{\widehat ys}$ and $v_s=\sigma_{ys}^2+w'\Sigma_{\widehat ys}w-2w'\sigma_{\widehat yys}$. Minimize $\sum_s p_s[\exp(am_s+a^2v_s/2)-am_s]$ numerically over intercept and slopes.

Table 1 reports that at $p=0.05$, forecast one's slope is 0.346 under $a=1$, versus 0.081 under $a=0.1$; forecast two's slopes are 0.324 and 0.365. These do not sum to one because the optimization includes an intercept and unrestricted slopes. The interpretation is that a forecast useful mainly in a rare high-variance regime can receive substantial weight under asymmetric loss. The example is a numerical population optimization, not an empirical forecast backtest.

Two differently biased forecasts can also reveal a mean. If both share the same conditional mean/variance model but linex coefficients $a_1>0>a_2$, then $w=-a_2/(a_1-a_2)$ cancels their opposing variance-dependent shifts. This is an exact result under the stated common-model assumptions; it is not proof that averaging arbitrary biases removes them.

## Breaks, encompassing, and the estimation problem

Combining can hedge instability when models adapt at different speeds or omit different shifting variables. An average can be more stable than its individually unstable members if their failures do not coincide. Yet changing cross-model correlations can destabilize the combination even if individual forecast accuracy is stable. The chapter presents both possibilities rather than equating all structural change with a reason to average.

A stylized switching-factor example gives an equal-weight advantage over the best single projected model for a range of relative factor variances. In its symmetric state-probability/noise-ratio case, the reported condition reduces to $1/3<\sigma_{f2}^2/\sigma_{f1}^2<3$. This is an illustration under that design, not a universal break-robustness theorem. Some displayed error moments suppress factor-covariance terms despite a preceding general correlated-factor statement; applying the simplified condition outside its maintained moment restrictions requires rederiving it from the joint model.

Encompassing asks whether one forecast adds information conditional on another, not merely which has a smaller unconditional MSE. Regress realized outcomes on a constant and both forecasts. The restriction $(a,w_1,w_2)=(0,1,0)$ makes forecast one a correctly calibrated encompassing forecast in that affine specification. A low-powered failure to reject does not establish truth, and a population nonzero incremental coefficient may still be too costly to estimate in a short sample. Nested forecasting models, generated regressors, and overlapping horizons complicate inference.

The chapter distinguishes OLS with an intercept, OLS without one, and least squares constrained to sum-to-one weights. An intercept corrects a constant average bias. The sum constraint preserves unbiasedness under unbiased members and can prevent a persistent target level from leaking into combination errors through $(1-\mathbf1'w)y$. Convex weights additionally restrict the combination to the range of member point forecasts. All restrictions can reduce estimation variance while excluding a genuinely useful population extrapolation or hedge.

In every adaptive implementation, estimate performance using **realized** historical forecast errors. At origin $t$, an $h$-period forecast made at $s$ is scorable only if $s+h\le t$. Members themselves must be real historical or recursively reconstructed forecasts; fitted residuals from a model trained on the full future sample are not equivalent. This information cutoff is essential to reproducing any historical combination policy.

## Operational weight rules, trimming, and clustering

Relative-performance rules use $w_i\propto MSE_i^{-\kappa}$. $\kappa=0$ gives equal weights; $\kappa=1$ inverse MSE; larger powers concentrate more heavily on observed winners. They avoid estimating off-diagonal error moments but do not exploit hedge relationships. Ranks provide another restriction: Eq. (38) uses inverse historical error rank, $w_i=R_i^{-1}/\sum_jR_j^{-1}$. Despite the “triangular” label, the formula is reciprocal rank, not linear rank spacing.

The median is robust to extreme forecast values. Performance trimming is different: retain models judged better on historical errors, then combine their current predictions. Cross-sectional trimming of extreme current forecasts and historical-quality trimming answer different questions and need separate implementation rules. A historically weak forecast can be a useful hedge; trimming it trades possible information loss for lower estimation risk and less contamination by very poor members.

The chapter also discusses signed spread combinations that overweight a fraction of historically good models and give negative weights to poor ones. Their total weights can sum to one, but they amplify exposure to estimation mistakes and may leave the member forecast range. The bottom-rank inequality printed in Eq. (39) overlaps its other cases; the prose's intended bottom tail should be used only after explicitly repairing the rule. There is no reason to interpret that typographical overlap as an implementable allocation.

Clustering first pools similar models, then estimates a smaller number of group weights. A factor model provides the motivation: if forecasts share group-specific signals and mostly idiosyncratic noise, averaging within groups loses little signal while reducing noise. The reviewed implementation applies K-means to historical MSE, orders clusters by performance, and either averages only the best group, estimates least-squares weights across group averages, or shrinks those weights toward equal group weights. Correlation-based grouping is another possibility. Similar MSE does not ensure identical error dependence, so the factor motivation is stronger than a guarantee about any MSE-based clustering result.

The pairwise-odds method is another reviewed alternative, but one qualification matters: a positive reciprocal matrix of pairwise odds is rank one only if comparisons are multiplicatively consistent. Reciprocity alone does not imply the chapter's claimed rank-one matrix or eigenvalue exactly $N$. An implementation using a principal eigenvector must specify how inconsistent comparisons are handled rather than assume the stated special structure automatically holds.

## Time variation and nonlinear combination

Rolling-window inverse-MSE weights discard older errors; rolling covariance weights also estimate cross-error dependence. An adaptive version smooths new weights, $w_t=\alpha w_{t-1}+(1-\alpha)\widetilde w_t$. Large $\alpha$ slows changes. Exponential weighting retains all past errors but discounts old ones. The chapter writes weights proportional to $\lambda^\tau$ with $\lambda\ge1$, so larger $\lambda$ emphasizes recent dates. Equivalently, normalized weights can be written $\delta^{t-\tau}$ with $0<\delta\le1$ and $\delta=1/\lambda$. Confusing the two conventions reverses the intended adaptation.

Short windows and strong discounting increase parameter variance. They need sufficiently large genuine instability to justify forgetting information. A time-varying-parameter model instead puts an explicit transition law on weights, typically a random walk, and estimates them using a Kalman filter. Its state-innovation covariance controls adaptability and is itself difficult to estimate. Overlapping $h$-step errors invalidate a naive iid observation-noise specification unless accounted for.

Threshold rules choose different combination regressions using state information available at the origin, such as the sign of an already realized error. Regime-switching methods model the joint distribution of target and forecasts as a mixture driven by a Markov state. Conditional on a state the projection is affine; filtered state probabilities generate time-varying combinations. The mixture covariance must include both within-state covariance and between-state mean differences. Using only a probability-weighted within-state covariance can omit a substantial part of uncertainty.

Nonlinear combinations can add transformations of forecasts while remaining linear in coefficients, or use nonlinear parameterizations such as neural networks. The reviewed neural-network example nests the linear combination and adds up to three logistic units, using standardized forecast inputs. Its cited volatility application combines a moving-average variance forecast and GARCH(1,1). The chapter reports favorable evidence for that application, but does not provide all data, fitting, and validation choices needed to reproduce it from this file alone. Added flexibility must be evaluated against the same small-sample and instability risks that motivate combining in the first place.

## Shrinkage of weights and covariance

With design matrix $H$ of historical member forecasts, a Gaussian regression prior centered on $w_0$ and with prior precision proportional to $gH'H$ yields

$
\overline w=w_0+\frac{\widehat w_{OLS}-w_0}{1+g}.
$

Larger $g$ gives stronger shrinkage. The chapter's precision-based $g$ convention differs from reciprocal conventions used elsewhere. A prior matrix appearing in a quadratic exponent is a precision, even where surrounding prose ambiguously labels it as a covariance. Keeping these roles consistent is necessary to implement the displayed posterior mean.

A simpler sample-size rule uses $w=\psi\widehat w_{OLS}+(1-\psi)\mathbf1/N$, with

$
\psi=\max\left\{0,1-\frac{\kappa N}{T-h-N-1}\right\},\qquad T>h+N+1,
$

and examples $\kappa=1/4,1/2,1$. More models relative to history imply more equal-weight shrinkage. This is not a general optimality theorem or a usable formula when its sample-size condition fails. Empirical-Bayes alternatives estimate prior dispersion from the observed coefficients; negative raw dispersion estimates require an explicit admissible-bound rule rather than pretending the estimated shrinkage factor is automatically a probability.

Covariance shrinkage uses a different lever. A single-factor error model gives $\Sigma_{ef}=\sigma_f^2\beta\beta'+D_\epsilon$, with diagonal idiosyncratic covariance. It replaces $N(N+1)/2$ unrestricted covariance terms with roughly $2N+1$ parameters. Blend the structured estimate and sample covariance before computing weights. The chapter gives an asymptotic Frobenius-risk shrinkage intensity proportional to $(\pi-\rho)/(T\gamma)$, where $\pi$ summarizes sample-covariance variance, $\rho$ its covariance with the target estimate, and $\gamma$ target misspecification. This balances estimation noise against structural bias; it does not make the single-factor target true.

The cited intensity estimators assume iid errors, an assumption the chapter itself flags as doubtful for overlapping or dynamic forecasts. Appropriate long-run covariance treatment or a suitable resampling scheme is needed outside that setting. Shrinking weights directly and shrinking the covariance matrix need not produce the same forecast.

Bounds such as $0\le w_i\le\overline w$ also regularize. With objective $w'\widehat\Sigma w/2$, KKT multipliers for lower/upper bounds yield an equivalent first-order system involving the adjusted symmetric matrix $\widehat\Sigma+(\delta\mathbf1'+\mathbf1\delta')-(\lambda\mathbf1'+\mathbf1\lambda')$. This explains the covariance-shrinkage interpretation of binding bounds. It should not be generalized to an unconditional assertion that every such adjusted matrix is positive semidefinite without the conditions of the underlying result. Constraints can improve estimated portfolios while sacrificing a feasible population hedge.

Trimming and equal-weight shrinkage can conflict: trimming assigns zero to poor models, whereas shrinkage toward the all-model mean restores weight to them. Trimming first and shrinking within a defensible retained pool can address both problems, but the retained set and shrinkage tuning must be selected without seeing future evaluation outcomes.

## Density, Bayesian, quantile, and interval forecasts

For densities, validity imposes conditions absent from unrestricted point-forecast regression. A linear opinion pool is $f_c(y)=\sum_iw_if_i(y)$ with nonnegative weights summing to one. It is a valid mixture and carries both within-model and between-model uncertainty. With component means $\mu_i$ and variances $v_i$, its variance is $\sum_iw_i[v_i+(\mu_i-\mu_c)^2]$. This mixture variance is not the variance of a weighted average of jointly observed random forecast errors.

A logarithmic pool is proportional to $\prod_if_i(y)^{w_i}$, normalized by its integral when finite. It emphasizes overlapping support. The chapter's broad statement that this pool is unimodal and less dispersed is not unconditional: such properties need restrictions on component shapes and dispersion definitions. For example, log-concave components with nonnegative exponents retain log-concavity; arbitrary component densities do not guarantee unimodality. Zero density in a positively weighted component can also eliminate support from the pool.

Bayesian model averaging mixes model-specific **parameter-integrated predictive densities** using posterior model probabilities. Its weights are evidence-based model probabilities, not the inverse-covariance hedging weights of the point-forecast problem. Proper model/parameter priors and likelihoods are part of the method. Treating an unintegrated joint density over outcomes and parameters as a predictive density would leave an extra unperformed integration.

A different Bayesian signal model treats member forecasts as noisy measurements of the same future outcome with known error covariance $\Sigma$. Under the Gaussian, unbiased, flat-location formulation, the combined mean is $\mathbf1'\Sigma^{-1}\widehat y/(\mathbf1'\Sigma^{-1}\mathbf1)$ and conditional variance $(\mathbf1'\Sigma^{-1}\mathbf1)^{-1}$. The source's p. 178 expression has inconsistent inverses; the normalized mean and reciprocal-precision variance here are the algebraically consistent form. Unknown covariance and bias with conjugate priors lead to heavier-tailed predictive distributions. Exact prior parameterization matters and should be checked before implementing the chapter's compressed Student-t formulas.

For an $\alpha$-quantile, fit combination weights under check loss $\rho_\alpha(e)=(\alpha-1\{e<0\})e$. The loss is continuous and piecewise linear, but nondifferentiable at zero; the prose's claim that it is not continuous is inaccurate. Averaging same-level quantile forecasts and estimating a quantile-regression combination are different rules. Neither equals taking the same quantile of a linear density mixture in general.

Interval averaging requires aligned endpoint quantiles. The example averages two asymmetric approximately 97% normal intervals with tail cutoffs 2.58 and 1.96, producing a symmetric cutoff about 2.27 and coverage around 97.7%. Coverage changes because corresponding endpoints do not estimate the same quantile. The source's normal-mean scale is also printed as $\sigma/T$ where a standard-error interpretation would ordinarily use $\sigma/\sqrt T$; the quantile-alignment point is independent of that scale notation. Validity and calibration must be checked for the combined probabilistic object, not inferred solely from valid members.

## Reconstructing the G7 experiment

Section 7.6 uses quarterly G7 data for Canada, France, Germany, Italy, Japan, the UK, and the US. Raw coverage is 1959Q1–1999Q4, with shorter histories for some variables. Up to 43 original series per country cover returns/rates/spreads, activity, prices/wages, and monetary aggregates. Seasonal, outlier, and stochastic-trend transformations produce 46–71 series per country. Exact series definitions and transformation rules are deferred to Stock–Watson and Aiolfi–Timmermann source studies; they are not fully reproduced here.

For each target and alternative predictor, a direct bivariate autoregressive forecasting equation has target and predictor lags plus intercept. BIC recursively chooses one to four predictor lags and zero to four target lags. All parameters are estimated recursively with expanding data windows. Average candidate-model counts range from 36 in France to 67 in the US. Horizons are 1, 2, 4, and 8 quarters; evaluation is reported for 1970Q1–1999Q4.

At each origin rank models using their available historical forecast performance. The “previous best,” PB, chooses the historically lowest-error member, not the member retrospectively best over the final test sample. TMB25, TMB50, and TMB75 take equal means of the best 25%, 50%, and 75% of models. The other combinations use all-model mean, median, reciprocal-rank weights, and inverse accumulated MSE. The DMSFE label uses $\lambda=1$ here, so it introduces **no exponential discounting** despite its name.

Report MSFE ratios relative to PB, then the table-specific averages across targets or countries. This normalization is different from comparing against an AR or unconditional-mean benchmark. Exact replication also requires the seed period for measuring historical performance, eligible forecast histories, tie/rounding rules, target-horizon transformations, and origin-versus-realization dating at sample endpoints. The chapter does not state all of these in sufficient detail. Do not infer that 1970Q1 is necessarily both the first origin and first realized target date for every horizon.

## Results, heterogeneity, and inference limits

Table 3's all-variable/all-country averages are:

| Horizon, quarters | Best 25% mean | All-model mean | Median | Inverse MSE |
|---|---:|---:|---:|---:|
| 1 | 0.91 | 0.92 | 0.94 | 0.92 |
| 2 | 0.89 | 0.89 | 0.91 | 0.90 |
| 4 | 0.88 | 0.88 | 0.90 | 0.89 |
| 8 | 0.87 | 0.88 | 0.90 | 0.88 |

Thus the best-quarter trimmed mean improves average MSFE by roughly 9–13% over dynamic winner selection. These are average squared-error ratios, not annual returns or guaranteed improvements for each target. Country-average TMB25 ratios at one quarter range from 0.88 US to 0.93 Japan/France; at eight quarters they include 0.85 US/Japan, 0.86 Canada, and 0.90 Germany/France. Aggressive trimming is often favorable, but differences can be tiny at the reported two-decimal precision.

The economic-activity group has TMB25 ratios 0.89, 0.86, 0.85, and 0.87 across horizons, generally stronger than monetary-aggregate results of 0.91, 0.89, 0.90, and 0.90. US activity is especially favorable: 0.77 at two quarters and 0.80 at four, versus all-model means 0.82 and 0.84. France activity also benefits, with 0.75 at two quarters.

There are clear counterexamples to universal dominance. Japanese activity at four quarters has TMB25 0.99, all-model mean 1.05, and inverse-MSE 1.06. French monetary aggregates at four quarters have TMB25 1.06 and all-model mean 1.09; every listed combination is worse than PB there. US one-quarter monetary-aggregate median is 1.03. Broad favorable averages should not erase these failures.

The chapter supplies no comprehensive confidence intervals or significance tests for the tabulated differences. Targets, countries, and overlapping horizon errors are dependent, so an average over them does not create that many independent replications. The review's wider findings—simple rules are difficult to beat, trimming and shrinkage often help, modest adaptation can help—are empirical tendencies with explicit counterexamples. They do not establish that a particular percentage trim, window, or shrinkage factor is universally best.

A rigorous reimplementation should preserve dated member forecasts, realized-error availability, horizon-specific ranking histories, and exact normalization before reproducing these averages. Then compare equal means, trimmed means, inverse-MSE, constrained regression, and shrinkage using an untouched future period and dependence-aware uncertainty. For probabilistic forecasts use the relevant scoring rule and calibration checks. Forecast diversity is valuable only when it survives the cost of estimating and executing the combination rule; that is the chapter's central practical test.
