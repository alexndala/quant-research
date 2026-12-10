# Synchronizing Multivariate Financial Time Series

Francesco Audrino and Peter Bühlmann, revised manuscript, September 2003. [Source PDF](<../../Finance/SynchronizedReturns_AudrinBuhlmann2003.PDF>). All twenty-five pages were inspected, including Appendix A, Tables 1–4, and Figures 1–3. Page references below use PDF page numbers, which match the manuscript's numbering. The source filename misspells Audrino; the authors' names and title here follow the document itself.

## Why this matters

Daily returns from different exchanges are not measured over the same information interval. A Japanese closing price is already stale when New York closes. Treating the two local-close returns as synchronous can understate contemporaneous dependence and obscure lagged information relevant to global portfolio risk.

The paper combines a linear synchronization correction with a multivariate volatility model, estimates its parameters jointly, and tests forecasts on observed asynchronous returns. Its contribution is therefore both an interpretation of stale-price adjustment and a particular expanded return-dynamics model. It does not observe the true latent closing value of a closed market or prove that its estimated synchronized price is that value.

In the seven-index application, the model improves likelihood and several variance-forecast losses relative to ordinary CCC-GARCH and a direct univariate portfolio model. Some comparisons are statistically significant under particular tests; others are weak or have conflicting directions. Risk estimates are generally less conservative in this sample. Lower risk estimates alone are not evidence of better risk measurement, and the paper's tail-validation evidence is limited.

## Synchronization target and assumptions

Time is measured in New York days, with integer $t$ denoting 4 pm New York time. Market $j$ closes at $t-c_j$, with $0\leq c_j<1$. Let $S_{t,j}$ denote a conceptual continuous-time asset price, and $\mathcal F_t$ contain all recorded local-close prices available by time $t$. The synchronization target is the conditional expectation of the log price:

$
\log S^s_{t,j}=E[\log S_{t,j}\mid\mathcal F_t].
$

This is a predictor in log-price space. Exponentiating it generally does not give $E[S_{t,j}\mid\mathcal F_t]$ because of Jensen's inequality. For the New York market the price is observed at the synchronization instant, so its synchronized value equals the actual recorded price.

The key approximation in equation (2.2) equates the best predicted log price at the synchronization instant with the predicted log price at the next local close. In effect, the expected further movement to that close is treated as negligible given current information. This makes the synchronization algebra simple but is a modeling approximation, not an identity implied solely by asynchronous trading.

The derivation uses negative log returns in percentage points, $X_t=-100[\log S_t-\log S_{t-1}]$, indexed across the local closes. These are losses: a positive component means an asset price fell. An auxiliary autoregression assumes

$
E[X_t\mid\mathcal F_{t-1}]=AX_{t-1}.
$

Using the log-price approximation, subtracting consecutive prediction corrections, and replacing conditional means with the auxiliary AR(1) yields the central transformation, equation (2.7):

$
X^s_t=X_t+A(X_t-X_{t-1})=BX_t-AX_{t-1},\qquad B=I+A.
$

It uses current information already available by New York close and one lag, rather than an infinite reconstruction of unobserved innovations. The New York row of $A$ is fixed to zero. Setting every entry to zero nests the unsynchronized model.

The matrix is not populated directly from time-zone distances. The closing times motivate its interpretation, while its nonzero pattern and values are estimated statistically. Therefore it can capture predictive dynamics in addition to stale-price effects. Using such fitted dynamics to reconstruct a latent synchronous price does not independently identify a causal transmission of information between exchanges.

## Synchronous CCC-GARCH and the asynchronous representation

For the transformed returns, the source specifies

$
X^s_t=\mu^s_t+\Sigma^s_tZ_t,\qquad
H^s_t=\Sigma^s_t(\Sigma^s_t)'=D_tR^sD_t.
$

$R^s$ is a constant positive-definite correlation matrix and $D_t$ contains positive conditional standard deviations. Innovations are independent spherical random vectors with mean zero and identity covariance. Estimation uses a multivariate Student distribution with common degrees of freedom $\nu>2$, standardized to covariance identity rather than unit Student scale.

As printed in assumption A3, the variance recursion is

$
(\sigma^s_{t,i})^2=\alpha_{0i}+\alpha_{1i}(X^s_{t-1,i})^2
                       +\beta_i(\sigma^s_{t-1,i})^2,
\qquad \alpha_{0i},\alpha_{1i},\beta_i>0,
\quad \alpha_{1i}+\beta_i<1.
$

The lagged squared input here is the transformed return itself, not explicitly its centered innovation. This differs from the residual-squared recursion given later for the univariate comparator. A replication should implement the printed version or explicitly label an innovation-squared variant as a change; silently switching between the two can alter fitted values.

The synchronized conditional mean follows algebraically from the AR assumption:

$
\mu^s_t=(I+A)AX_{t-1}-AX_{t-1}=A^2X_{t-1}.
$

The superscript 2 denotes the matrix product $AA$, not transpose or elementwise squaring. If $B$ is invertible, Proposition 1 gives the observed-return representation

$
X_t=AX_{t-1}+B^{-1}\Sigma^s_tZ_t,
\qquad H_t=B^{-1}H^s_tB^{-\top}.
$

This is the representation needed to evaluate likelihoods and forecast observed local-close returns. Its conditional covariance is not simply $H^s_t$, and the synchronous conditional mean $A^2X_{t-1}$ should not be used as the observed-return mean.

One source claim needs qualification. After Proposition 1 the manuscript says the asynchronous representation still has constant conditional correlations. In general, a fixed nonsingular mixing matrix applied to $D_tR^sD_t$ does not preserve constant correlations when the diagonal variances move by different proportions. The valid identity is $H_t=B^{-1}D_tR^sD_tB^{-\top}$. Its correlation matrix can vary through time. Constancy would need additional restrictions, such as a suitable diagonal transformation or common volatility scaling. The model remains well defined without the incorrect general invariance claim.

The source imposes invertibility of $B$ and component GARCH inequalities. For a fully specified stationary joint process, one must also examine stability of the AR component and the coupled recursion induced by raw transformed-return squares. The standard univariate condition $\alpha_1+\beta<1$ alone does not establish every needed multivariate stationarity property under nonzero conditional means. The article does not provide a complete general stationarity theorem for the combined system.

## Estimating sparsity, covariance, and tail shape

Section 2.3 first estimates a full auxiliary $A$ by multivariate Yule–Walker equations. Using its convention $R(k)=E[X_{t-k}X_t']$, one has $R(1)=R(0)A'$, hence $A=R(1)'R(0)^{-1}$ when $R(0)$ is invertible. Centering and deterministic-mean handling are not described in enough detail to resolve all finite-sample conventions.

The authors obtain standard errors by a semiparametric model-based bootstrap. Fit provisional variance dynamics, construct standardized vector residuals, resample the complete residual vectors independently across time, and generate a new recursive return history under the estimated model. Re-estimate $A$ in each bootstrap sample and take the standard deviation of each entry across replications. Resampling whole vectors preserves their contemporaneous empirical dependence; separately shuffling each coordinate would implement a different bootstrap.

Set an entry to zero if $|\widehat A_{ij}|/\widehat{\mathrm{se}}(\widehat A_{ij})\leq1.96$, and force the New York row to zero regardless of significance. This determines the sparse structure. The retained coefficients are subsequently estimated within the likelihood, so the final matrix is not merely the thresholded initial Yule–Walker estimate. The paper does not state the number of bootstrap replications, initial-state treatment, random seed, or a multiple-testing correction across matrix entries.

For the likelihood, initially set $R^s=I$, then jointly optimize retained $A$ entries, variance parameters, and $\nu$. From the resulting standardized residuals $u_t=D_t^{-1}(X^s_t-\mu^s_t)$ form the empirical second-moment matrix $T^{-1}\sum_tu_tu_t'$. Use it as the correlation estimate and repeat likelihood optimization once. The printed estimator need not have diagonal exactly one in finite samples; a normalization or positive-definiteness treatment, if needed in implementation, is not fully documented.

A convenient internally consistent per-observation negative log likelihood, conditional on past observations, is

$
\ell_t=\frac M2\log[\pi(\nu-2)]
+\log\Gamma(\nu/2)-\log\Gamma((\nu+M)/2)
+\frac12\log|H^s_t|
+\frac{\nu+M}{2}\log\left(1+\frac{e_t'(H^s_t)^{-1}e_t}{\nu-2}\right)
-\log|\det B|,
\quad e_t=BX_t-AX_{t-1}-A^2X_{t-1}.
$

This rewrites equation (2.10) with covariance-normalized Student scaling. The final term is the transformation Jacobian and must be retained when estimating $A$. Omitting it optimizes a different density. All time-dependent terms should be summed over the same conditional observation set; the source mixes some $t=1$ and $t=2$ summation endpoints, leaving an initialization convention unresolved.

Optimization uses a quasi-Newton method. Initial values, parameter transformations, stopping tolerances, treatment of near-singular $B$, and convergence checks are not reported. For a reconstruction, constrain $\nu>2$, positive variances, and positive-definite correlation; record every additional stability constraint. Such engineering choices are necessary to make an implementation reliable but are not reported experimental inputs.

## Seven-index data and information timing

The training sample contains 1,000 common trading days, January 17, 1990–June 22, 1994. If any country has a holiday, that date is removed for all components. The series are DJIA, CAC40, DAX, Italian BCI General, Dutch CBS All-Share, UK FT-SE-A All-Share, and Nikkei 225, supplied by Olsen & Associates. The test sample is the next 500 retained observations, June 23, 1994–September 9, 1996.

Table 1 reports closes in New York time as Nikkei 2 am; CAC40, BCI, and CBS 11:30 am; FTAS noon; DAX 2 pm; DJIA 4 pm. These are the source's time conventions. It does not give a historical daylight-saving calendar, intraperiod closing-time changes, or a detailed timestamp audit. Dropping all cross-market holidays also means consecutive retained observations can span more than one ordinary trading day; exact return construction across such gaps needs to be recorded.

Although the derivation uses log returns, the empirical application uses negative simple returns in percentages:

$
X_{t,j}=-100\frac{S_{t,j}-S_{t-1,j}}{S_{t-1,j}}.
$

The same linear transformation is applied as an approximation for these returns. It facilitates exact aggregation of simple portfolio returns but does not convert the original log-price derivation into an exact identity for simple returns.

The source does not fully specify dividend adjustments, index vendor vintages, missing observations beyond holidays, price rebasing, or currency timestamp alignment. It says prices are translated into US dollars using daily exchange rates for the portfolio analysis; the sequence of this conversion relative to every multivariate fit is not fully explicit. These are material replication inputs because exchange-rate moves and index-level normalization change portfolio composition and covariance.

All reported predictive comparisons use observed asynchronous returns. Thus they compare well-defined observable quantities across models, but do not directly score errors against a latent synchronous-price truth. Estimated parameters are fitted on the training sample and one-step-ahead recursions use immediate observed lags in the test sample. The article does not describe a repeated rolling parameter refit during those 500 test days.

## Fitted synchronization and multivariate results

Equation (3.1) provides the fitted sparse matrix in DJIA, CAC40, DAX, BCI, CBS, FTAS, Nikkei order. Its first column below the forced-zero row is 0.2223, 0.3012, 0.2883, 0.2493, 0.1749, and 0.3168. These are large relative to most other retained entries and reflect the previous New York close's predictive relationship with subsequent foreign local closes. They are coefficients on loss returns, not direct contemporaneous correlations.

For exact reconstruction the remaining nonzero entries are: CAC40 receives DAX 0.0189, BCI 0.0212, and Nikkei −0.0663; DAX receives CAC40 0.0873, its own lag −0.0086, and Nikkei −0.0916; BCI receives CBS −0.0107, FTAS 0.0970, and Nikkei −0.0164; CBS receives DAX −0.0033 and Nikkei −0.0401; FTAS receives BCI 0.0073, its own lag 0.0412, and Nikkei −0.0507; Nikkei receives CAC40 0.0510. Every other entry is zero as printed. These rounded coefficients document the descriptive fit, not replacements for re-estimation in a genuine replication.

Table 2 shows DJIA/Nikkei contemporaneous correlation increasing from 0.18972 to 0.32770 after adjustment, DJIA/CAC40 from 0.26569 to 0.36616, and DJIA/DAX from 0.23928 to 0.38101. Some correlations decline: DAX/Nikkei falls from 0.32281 to 0.28068. Synchronization is not a rule that every pairwise correlation must increase, and unconditional correlation increases do not mechanically imply larger conditional portfolio risk forecasts.

| Model | Training AIC | Test negative log likelihood |
|---|---:|---:|
| Proposed synchronous CCC-GARCH | 19058.3 | 4235.9 |
| Burns–Engle–Mezrich synchronization | 19064.9 | 4247.2 |
| Ordinary asynchronous CCC-GARCH | 19137.9 | 4285.9 |

Lower scores are preferable. AIC is an in-sample penalized fit criterion estimating expected predictive quality; it is not itself a realized out-of-sample loss. The held-out log-likelihood gain over ordinary CCC-GARCH is 50.0 units across 500 multivariate observations, approximately 1.17% of that comparator's total. The score gain relative to BEM is 11.3 units. No independent validation sample is reported for selecting a model after examining these results.

Mean absolute correlation between observed return cross-products and predicted conditional covariances is 0.1325 for the proposed model, 0.1233 for BEM, and 0.1139 for ordinary CCC-GARCH. The cross-products are noisy covariance proxies, so these low correlations should not be read as direct correlations with observed true volatility.

## Portfolio construction and conditional forecasts

Section 3.3 defines portfolio value as $P_t=\sum_ja_jS_{t,j}$, with constant quantities $a_1=0.4$, $a_2=\cdots=a_6=0.08$, and $a_7=0.2$. These are coefficients on price levels, not constant portfolio wealth weights. Actual lagged value weights are

$
b_{t-1,j}=\frac{a_jS_{t-1,j}}{P_{t-1}},\qquad
\Delta_t=\sum_jb_{t-1,j}X_{t,j}.
$

They drift with relative prices. Interpreting $a$ as daily-rebalanced 40%/8%/20% weights would implement a different portfolio. The need for comparable index scaling is particularly important because the article does not give the underlying rebased price levels. The coefficients are described as roughly corresponding to market capitalization, but the resulting wealth weights cannot be inferred from the coefficients alone.

Under elliptical Student innovations, linear aggregation gives a univariate Student portfolio loss with

$
\mu_{t,P}=b_{t-1}'AX_{t-1},\qquad
\sigma^2_{t,P}=b_{t-1}'B^{-1}H^s_tB^{-\top}b_{t-1}.
$

For ordinary CCC-GARCH set $A=0$ and use its own fitted covariance. The direct univariate comparator is AR(1)-GARCH(1,1) with Student innovations; reported estimates are $\alpha_0=0.020$, $\alpha_1=0.049$, $\beta=0.917$, AR coefficient 0.154, and $\nu=5.659$. In that univariate model the ARCH input is the squared lagged residual after subtracting the AR mean.

The paper argues that aggregating assets before modeling discards useful information. That is plausible, but its suggestion that changing portfolio weights necessarily make univariate modeling inappropriate is too broad: the validity depends on how weights are generated and what information is conditioned on. The reported result concerns this portfolio and these comparators, not a theorem ruling out every univariate or holdings-aware model.

## Portfolio scores and inference

Table 3 reports the following test-sample totals:

| Model | Absolute variance-error loss | Squared variance-error loss | Portfolio negative log likelihood |
|---|---:|---:|---:|
| Proposed synchronous | 210.0009 | 227.6059 | 459.5995 |
| BEM synchronous | 211.6876 | 230.9892 | 461.8611 |
| Ordinary multivariate | 218.7766 | 241.4637 | 469.9058 |
| Direct univariate | 216.5164 | 234.3302 | 464.3049 |

The variance-error proxy is $\widehat\sigma_{t,P}^2-(\Delta_t-\widehat\mu_{t,P})^2$, with absolute or squared powers summed over days. Improvement against ordinary multivariate modeling is about 4.0% for absolute loss and 5.7% for squared loss. Against the univariate model it is about 3.0% and 2.9%. Raw squared return innovations are noisy variance targets, not directly observed conditional variances.

Appendix A compares daily loss differences $D_t=U_{t,1}-U_{t,2}$. A dependence-adjusted mean test uses $\sqrt T\bar D/\widehat\sigma_{D,\infty}$, estimating long-run variance from a smoothed periodogram at frequency zero. A sign test instead uses the fraction with $D_t\leq0$ and a dependence-adjusted indicator variance. The spectral smoothing bandwidth and window are not reported. The sign test concerns the probability of a negative difference, not equality of mean losses; robustness to large observations does not make these identical hypotheses.

For multivariate log scores, proposed versus ordinary has t-statistic −1.7822, one-sided p=0.037; versus BEM, −1.6923, p=0.045. The sign counterparts give p=0.044 and 0.426. Thus improvement over BEM is supported by the reported mean test but not the sign test.

At portfolio level, the proposed/ordinary t-test p-values are 0.082 for log score and 0.085 for squared variance loss, whereas sign-test p-values are 0.021 and 0.015. Proposed/univariate t-test p-values are 0.038 and 0.016; the sign test supports squared-loss improvement at p=0.039 but not log-score superiority. Its log-score sign statistic is actually negative, −0.5808. This matters when summarizing the prose's generally favorable interpretation.

Table 4 also prints −1.7456 with p=0.040 for the ordinary-versus-univariate log-score sign comparison. Under the appendix's stated convention a negative sign statistic favors the opposite direction from a positive one; the small quoted p-value must not be reported as evidence that ordinary multivariate modeling is superior. The tests are conditional on the fitted training model and do not account fully for all structure-selection and model-comparison uncertainty. No multiplicity adjustment is reported.

## VaR, expected shortfall, and what was validated

For portfolio losses $\Delta_t=\mu_{t,P}+\sigma_{t,P}Z_t$, with $Z=\sqrt{(\nu-2)/\nu}\,T_\nu$, let $k_q$ be the ordinary Student quantile and $f_\nu$ its density. Then

$
\operatorname{VaR}_{q,t}=\mu_{t,P}+\sigma_{t,P}\sqrt{\frac{\nu-2}{\nu}}k_q,
$

$
\operatorname{ES}_{q,t}=\mu_{t,P}+\sigma_{t,P}\sqrt{\frac{\nu-2}{\nu}}
\frac{\nu+k_q^2}{\nu-1}\frac{f_\nu(k_q)}{1-q}.
$

These are in percentage-loss units, not currency amounts or annualized volatility. The confidence levels discussed are 90%, 95%, and 99%. The common-degree-of-freedom elliptical assumption is essential to the simple aggregation; substituting independent marginal Student distributions does not generally produce the same portfolio law.

Figures 1–2 show direct univariate forecasts generally higher than either multivariate forecast. Proposed and ordinary multivariate paths are closer, with additional small movements in the proposed model. The figures illustrate different estimates, while the forecast scores provide the evidence for their comparative quality. The source's reference to alternative extreme-value tail modeling describes an extension, not an estimated robustness result in this application.

For expected-shortfall checking, the paper uses $(\Delta_t-\widehat{\operatorname{ES}}_{q,t})/\widehat\sigma_{t,P}$ on days exceeding the corresponding VaR. Under a correctly specified continuous location-scale model these tail residuals have conditional mean zero. Figure 3 presents boxplots for the selected tail observations, explicitly as a descriptive tool rather than a formal ES test. A negative median alone does not establish a negative mean; skewed tail residuals can have a negative median even under a correct model.

At 95% there are 22, 20, and 22 exceedances for proposed, ordinary, and univariate models, versus 25 expected in 500 days. At 90% the counts are 43, 40, and 41, versus 50 expected. Unconditional VaR coverage tests reject none of the models. The text refers to exceedance frequency near $q$ percent, but for a loss quantile at confidence $q$ the correct expected rate is $1-q$. Nonrejection does not prove accurate tails; the sample offers few extreme observations and the authors acknowledge low power.

The broad statement that the univariate model is too conservative is supported descriptively by higher forecasts and negative-looking tail residuals, but should be kept distinct from a formal statistically established ES bias. Nor does passing unconditional VaR coverage establish independence of violations, correct conditional coverage, or performance at more extreme horizons.

## Reimplementation priorities and limits

A faithful reconstruction starts with the historical seven-index and FX panel, a common-date rule, negative simple returns in percentage units, the auxiliary AR sparsity procedure, and the specified transformed-return variance recursion. Fit training-only parameters with the Student covariance normalization and Jacobian, then freeze parameters while updating lagged states through the 500-day test. Evaluate observable asynchronous losses and the drifting-value-weight portfolio. Report individual score totals and the direction of every comparison, rather than only whether any p-value is small.

The missing bootstrap count, optimizer settings, initial states, correlation normalization, price rebasing, FX timestamps, and spectral bandwidth prevent a bit-for-bit reconstruction from this PDF alone. Data-dependent sparsity and stability restrictions deserve explicit sensitivity checks. A production extension should address holidays and daylight-saving changes more carefully and compare alternative information sets, but those would be additional experiments.

The paper's useful result is that a parsimonious synchronization-motivated transformation can improve global risk forecasts relative to simply adding complexity to an asynchronous volatility model. Its limits are equally specific: one historical seven-index panel, one held-out interval, model-dependent latent values, incomplete numerical settings, and modest tail validation. Treat the transformation as a testable observation/dynamics model, not a guarantee that stale prices have been converted into known synchronous market values.
