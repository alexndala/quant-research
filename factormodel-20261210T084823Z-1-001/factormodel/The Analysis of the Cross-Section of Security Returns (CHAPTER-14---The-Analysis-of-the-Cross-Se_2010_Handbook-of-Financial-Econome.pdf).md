# The Analysis of the Cross-Section of Security Returns

Ravi Jagannathan, Georgios Skoulakis, and Zhenyu Wang, *Handbook of Financial Econometrics*, Vol. 2, *Applications*, Chapter 14, 2010, pp. 73–134. Printed p. 73 is PDF page 1. Citations here follow the published chapter, which is also in the library as an earlier preliminary manuscript. [Library PDF](../../Finance/FinancialEconometricsHandbook2/CHAPTER-14---The-Analysis-of-the-Cross-Se_2010_Handbook-of-Financial-Econome.pdf), [chapter DOI](https://doi.org/10.1016/B978-0-444-53548-1.50004-0).

## Why this matters

A factor's beta measures exposure to a source of return variation. Its price of risk measures how much expected return the cross section pays for that exposure. The two are estimated from different dimensions of the same data, and their sampling errors are related. Treating estimated betas as fixed can produce misleading risk-premium standard errors. Treating current firm characteristics as fixed at their long-run levels can change the estimand as well. This chapter's main contribution is to show where each problem enters the cross-sectional regression and how the corrections depend on the test assets, factor tradability, and which sample dimension grows.

The methods answer distinct questions relevant to model selection and portfolio diagnostics. A test of a characteristic coefficient can point to a particular direction of misspecification, a joint alpha test asks whether a benchmark prices the whole chosen cross section, and the Hansen–Jagannathan distance measures the largest economically normalized pricing error. A factor can explain covariance well and still fail one or several of these tests. The chapter surveys methods and related empirical results. It supplies mathematical derivations and implementation examples, without a new common cross-sectional dataset or head-to-head numerical experiment.

## Pricing restriction and factor construction

Let $R_t$ be the $N$-vector of gross returns in the chapter's cross-sectional regression treatment, and $f_t$ the $K$-vector of observed factors. Write $\mu_R=E[R_t]$, $\mu_f=E[f_t]$, and $\Sigma_f=\operatorname{Var}(f_t)$. The time-series projection determines
$
B=E[(R_t-\mu_R)(f_t-\mu_f)']\Sigma_f^{-1},
\qquad
R_t=\mu_R+B(f_t-\mu_f)+u_t.
$
By construction $E[u_t]=0$ and $E[u_t f_t']=0$. A linear beta-pricing model additionally imposes $\mu_R=a_0\mathbf 1+B\lambda$. In the chapter's motivating equilibrium argument, the marginal investor's discount factor is a function of the same factors that drive the conditional mean of asset returns and $E[u_t\mid f_t]=0$. Pricing gross returns by $E[m_tR_t]=\mathbf 1$ then gives $a_0=1/E[m_t]$ and $\lambda=-\operatorname{Cov}(f_t,m_t)/E[m_t]$. The argument is stronger than the existence of a time-series regression. A fully invested factor-mimicking portfolio with exposure one to factor $j$ and zero to the others has expected return $a_0+\lambda_j$. If returns are excess returns and there is a common risk-free lending and borrowing rate, work with the appropriate zero-intercept pricing restriction. (Pp. 74–80, Eqs. 2.1–2.7 and 3.1–3.7.)

The chapter compares three sources of factors. Economic models motivate market returns, consumption or labor-income innovations, and variables corresponding to changes in investment opportunities. Factor analysis and principal components identify a common covariance subspace from returns. If $N$ is large relative to $T$, the leading eigenvectors of the $T\times T$ Gram matrix $R'R/N$ avoid an $N\times N$ eigendecomposition and recover time-series factors up to an invertible transformation under a pervasive approximate factor structure. Finally, characteristic-spread portfolios such as SMB and HML seek to capture omitted common exposures by taking differences between high and low characteristic groups while controlling other exposures. With factor rotation $f_t^*=P^{-1}f_t$, loadings transform as $B^*=BP$ and risk prices as $\lambda^*=P^{-1}\lambda$, preserving $B\lambda$. Covariance fit alone does not uniquely determine factor names or economic interpretations. Estimating the factor space from the same returns also makes the construction part of the test design. (Pp. 77–80.)

The economic examples motivating the chapter include average annualized returns of 13.0% for large stocks, 18.9% for small stocks, and 5.6% for long bonds over 1926–99, cited from prior research. These motivate a model for cross-sectional means. They are not estimates from the chapter's own test. Grouping stocks into portfolios can reduce idiosyncratic variation and beta noise, and it can also destroy test power by eliminating relevant differences in exposures or by averaging positive and negative pricing errors. Sorting specifically to exaggerate a known anomaly can affect nominal inference. The choice of test assets belongs with the choice of model, objective and inference assumptions. (Pp. 74–76.)

## Two-pass cross-sectional regression and its sampling error

With $X=[\mathbf 1,B]$, $c=(a_0,\lambda')'$, and positive definite cross-sectional weight matrix $Q$, define $D=(X'QX)^{-1}X'Q$. Require full column rank, which entails dispersion in betas beyond the intercept. Estimate each asset's beta by time-series OLS on an intercept and $f_t$, and let $\widehat X=[\mathbf 1,\widehat B]$. Run at each date
$
\widehat c_t=(\widehat X'\widehat Q\widehat X)^{-1}\widehat X'\widehat Q R_t.
$
Use $Q=I$ for OLS or estimate a suitable covariance-based weight for feasible GLS. With identical $\widehat X$ and $\widehat Q$ at each date, the average of the $\widehat c_t$ is exactly the same as a single regression of $\overline R$ on $\widehat X$. Under the correctly specified pricing relation, stationarity, ergodicity, convergence of sample moments and consistent $\widehat Q$, $\widehat c\to c$ with $N$ fixed and $T\to\infty$. Feasible weights need not be optimal to achieve consistency. In population, if the pricing equation is only approximate, $Q$ helps define the projection of average returns and can change the estimand. (Pp. 80–85, Proposition 1 and Theorem 1.)

To see the effect of generated regressors, subtract the pricing equations:
$
\widehat c-c
=\widehat D\{(\overline R-\mu_R)-(\widehat B-B)\lambda\}.
$
The first-pass beta error to first order is the sample mean of $u_t(f_t-\mu_f)'\Sigma_f^{-1}$. Hence the time contribution to $\sqrt{T}(\widehat c-c)$ is the projection of
$
h_t=R_t-\mu_R-u_t(f_t-\mu_f)'\Sigma_f^{-1}\lambda.
$
Estimate $h_t$ by plugging in full-sample means, residuals, factor covariance and the second-pass estimate. Estimate its long-run covariance, or directly that of $\widehat D\widehat h_t$, using a HAC estimator appropriate to the return sampling. Divide by $T$ for the covariance of $\widehat c$. This implements the chapter's joint central limit theorem for the return-mean and beta-estimation contributions. The covariance terms may have either sign, which is why a generic multiplicative correction is unsupported under conditional heteroskedasticity.

The ordinary time-series covariance of the $\widehat c_t$ converges to $D\Sigma_R D'$. Applying HAC to those $\widehat c_t$ accounts for serial dependence in $R_t$, but their shared fixed first-pass estimate still hides beta uncertainty. The long-run covariance of $h_t$ includes both the variance of beta estimation and twice its covariance with the return innovation, with the relevant transpose. Omitted covariance terms can yield upward or downward variance bias. When conditionally on the entire factor sequence $u_t$ has zero mean, constant covariance $\Sigma_u$, and no serial dependence, the chapter shows that the cross terms cancel. The corrected asymptotic covariance becomes
$
\Sigma_c=
\begin{pmatrix}0&0\\0&\mathcal L_f\end{pmatrix}
+(1+\lambda'\Sigma_f^{-1}\lambda)D\Sigma_uD',
$
where $\mathcal L_f$ is the long-run covariance of the factors and the upper-left zero corresponds to the intercept. The factor mean always has its own sampling variation. Under serial independence, conventional Fama–MacBeth inference misses the positive semidefinite inflation of the residual term. The scalar multiplier applies to the residual contribution, with the factor covariance added separately. (Pp. 83–90, Theorems 1–2 and Proposition 2.)

A reproducible implementation can fit the OLS or GLS projections with matrix solves and report rank and singular values of the exposure design. When the number of portfolios is large, a full residual covariance or long-run covariance can be ill-conditioned. The chapter suggests reducing the test-asset universe or imposing covariance structure, such as blocks. The GLS weight changes estimation precision under correct specification, and under misspecification can emphasize asset groups with low residual variance. Record the weighting explicitly. The result for fixed full-sample betas cannot simply be applied to rolling first-pass estimates and a changing panel, which generate a different time series of regression operators and additional estimation structure.

## Firm characteristics and changing designs

With fixed $N\times M$ characteristic matrix $Z$, enlarge the model to $\mu_R=a_0\mathbf 1+Za+B\lambda$. The same estimator and influence construction apply using the enlarged $X=[\mathbf 1,Z,B]$. Under the risk-only model, $a=0$. A significant coefficient indicates a direction in which observed exposures fail to fit average returns. With omitted or wrong factors, if the true design uses $\widetilde B$ in place of $B$, the probability limit using $B$ is
$
c+(X'QX)^{-1}X'Q(\widetilde B-B)\lambda.
$
Thus a characteristic can proxy for omitted exposures, and a spurious factor or even a correctly observed factor in a partly incorrect model can inherit part of the omitted risk price. Test power depends on how much of the omitted component projects onto available characteristics and their variation conditional on betas. A joint alpha test explores errors outside specific directions and can reject when chosen characteristic tests have little power. (Pp. 90–94, Theorems 3–5.)

Let $Z_t$ be observed before the return $R_t$ and put $X_t=[\mathbf 1,Z_t,B]$. Suppose the target is the unconditional restriction $\mu_R=E[X_t]c$. If each month uses a different design, the date-specific projection operator is $D_t=(X_t'QX_t)^{-1}X_t'Q$. Averaging estimates based on actual $Z_t$ has probability limit
$
c+E[D_t(R_t-X_t c)].
$
With a uniform rank condition, bounded characteristics as in Assumption C for the GLS argument, and ergodicity, this follows by replacing the estimated operator in the time average by $D_t$ and applying a law of large numbers. Even under the null $a=0$, the transformed innovation can have a nonzero expectation because $D_t$ and $R_t-\mu_R$ can co-move. Predetermination of $Z_t$ gives measurability at the beginning of the return period. The unconditional model alone gives no restriction that the conditional expected innovation is zero. (Pp. 94–96, Proposition 4.)

A traded-factor shortcut uses $R_t^e-\widehat B f_t^e$ as the dependent variable when every factor is a traded excess return. The risk prices are constrained to $E[f_t^e]$ because the model prices the factors themselves with identity beta rows. Time-series risk adjustment allows tests of the mean of each resulting series against zero, and a second pass can test characteristic directions. If that pass uses changing $Z_t$, the same projection problem remains even when beta-estimation error vanishes. Its remaining bias is $E[D_t e_t]$ for $X_t=[\mathbf 1,Z_t]$ and $e_t=u_t^e-(Z_t-E[Z_t])a$. (Pp. 97–99, Proposition 5.)

The chapter's consistency remedy for the unconditional target is to use $\overline Z$ at every date. With rank for $[\mathbf 1,E[Z_t],B]$, the limiting operator is constant, so premultiplying the long-run mean restriction establishes consistency. The influence contribution becomes
$
R_t-\mu_R-(Z_t-E[Z_t])a-u_t(f_t-\mu_f)'\Sigma_f^{-1}\lambda.
$
Use the same joint long-run covariance logic as above with the new term for estimating the long-run characteristics. Under the null $a=0$, that term disappears but the design still includes average characteristics. A characteristic average over the whole research sample is suited to estimating this unconditional relation. It would use future information if presented as a contemporaneously available trading characteristic. With listings and delistings, the balanced design assumption must be revisited before assigning these averages to all stocks. (Pp. 99–101, Proposition 6 and Theorem 6.)

## A large cross section with a short time history

With $T$ fixed, averaging across infinitely many assets can diversify residual noise and leaves the realized common factor shock in place. The target is the intercept and ex-post factor prices $(a_0,\lambda+\overline f-\mu_f)$, since $\overline R=X(a_0,(\lambda+\overline f-\mu_f)')'+\overline u$. The chapter's assumptions require cross-sectional laws of large numbers for residuals, residual-by-beta products and cross-date residual products, a convergent average specific variance, and nondegenerate limiting centered beta dispersion. One or more common modes left in the residuals can invalidate these conditions. (Pp. 101–104, Assumptions F–G.)

Write $\widehat B=B+\xi$ for the first-pass fit. At fixed $T$, its error survives in the sample cross-sectional Gram matrix $\widehat X'\widehat X$ even as $N$ increases. Under the chapter's assumptions the extra block per asset is $\overline{\sigma_u^2}\widehat\Sigma_f^{-1}/T$. Estimate the average specific variance through the trace of the unbiased time-series residual covariance $\widehat\Sigma_u=(T-K-1)^{-1}\sum_t\widehat u_t\widehat u_t'$. With $P=[0_{K\times1},I_K]$, the corrected estimate is
$
\widehat c_{\mathrm{ex\,post}}
=\left(\widehat X'\widehat X-
\frac{\operatorname{tr}(\widehat\Sigma_u)}{T}P'\widehat\Sigma_f^{-1}P\right)^{-1}
\widehat X'\overline R,
$
using the $1/T$ factor covariance. The correction operates only on the beta Gram block. The displayed formula and derivation on p. 106 use a zero first column in the selection matrix, while the prose under Theorem 7 on p. 108 appears to print a column of ones. The block expression on p. 106 establishes the zero-column implementation. Estimate the residual covariance trace through the sum of squared residuals and skip forming a dense matrix if that is all the algorithm needs. Check that the corrected block is well-conditioned, since subtracting estimated noise can leave it nearly singular on a finite or weakly spread cross section. The result establishes consistency for the realized factor prices, with calendar-time uncertainty about the ex-ante prices still present. (Pp. 102–108, Eqs. 3.97–3.108.)

## Likelihood and joint alpha tests

If $u_t$ are independent and multivariate normal with a constant covariance conditional on factors, the cross-sectional model can be fit by maximum likelihood. In the gross-return representation, write $R_t=\alpha+Bf_t+u_t$ and impose $\alpha=a_0\mathbf 1+B(\lambda-\mu_f)$. In the unconstrained fit compute OLS with free intercepts and form the maximum likelihood residual covariance with divisor $T$. In the constrained fit, maximize the profiled likelihood using $R_t=a_0\mathbf 1+B(f_t+\lambda-\mu_f)+u_t$. It is sufficient to minimize the log determinant of the fitted residual covariance after profiling the Gaussian covariance. A practical implementation alternates fitting $B$ conditional on the zero-beta intercept and the factor shift, and updating those common intercept parameters by GLS given $B$, with the residual covariance updated at each iteration. Compare $T[\log|\widehat\Sigma_{u,c}|-\log|\widehat\Sigma_{u,u}|]$ with $\chi^2_{N-K-1}$ for all nontraded factors under regularity conditions. This counts the reduction from $N$ free intercepts to $K+1$ common pricing parameters. The chapter gives the Jobson–Korkie alternative multiplier $T-N/2-K-1$ as a finite-sample approximation. For traded gross-return factors, impose the price as factor mean minus the zero-beta return. Mean–variance spanning without a risk-free instrument adds $B\mathbf 1=\mathbf 1$ and zero intercepts, a stronger hypothesis. (Pp. 108–111, Eqs. 4.1–4.8.)

With a common risk-free rate and all factors traded, use excess returns. The pricing restriction is $\alpha=0$ in the multivariate return-on-factor regression. If both the sample factor covariance and fitted residual covariance use divisor $T$, the exact Gaussian Gibbons–Ross–Shanken statistic is
$
F_{\mathrm{GRS}}=\frac{T-N-K}{N}
\frac{\widehat\alpha'\widehat\Sigma_u^{-1}\widehat\alpha}
{1+\overline f'\widehat\Sigma_f^{-1}\overline f}
\ \sim\ F_{N,T-N-K}.
$
The denominator comes from the variance of the OLS intercept conditional on realized factors, whose scalar design multiplier is $(1+\overline f'\widehat\Sigma_f^{-1}\overline f)/T$. That also locates an apparently missing inverse in the chapter's printed Eq. 4.8. If the residual covariance instead uses $T-K-1$, adjust the leading prefactor accordingly. The quadratic form combines pricing errors with the inverse residual covariance, so a group of correlated errors is weighted differently from the sum of squared individual $t$-statistics. Gaussian independence and nonsingular covariance are substantive. Heavy tails conditional on factor realizations or serial dependence can invalidate the exact reference distribution. [Original Gibbons–Ross–Shanken paper](https://doi.org/10.2307/1913625).

## GMM for beta and discount-factor representations

Let $g_t(\theta)$ be $m$ moments for $d$ parameters and $S$ their long-run covariance at the true parameter. Efficient GMM minimizes $\overline g_T(\theta)'\widehat S^{-1}\overline g_T(\theta)$. With full-rank mean Jacobian $J_g$ and regularity conditions, the asymptotic covariance of $\sqrt{T}(\widehat\theta-\theta_0)$ is $(J_g'S^{-1}J_g)^{-1}$. For a correctly specified overidentified model and an efficient weight, the minimized objective times $T$ has a $\chi^2_{m-d}$ limit. A practical sequence is to start with a fixed positive definite weight, use those parameters and data to estimate a HAC $S$, then reestimate using its inverse. Centering and bandwidth should be consistent with the chosen asymptotic covariance. Large moment stacks with moderate $T$ can have unstable $\widehat S$, and the chapter cites evidence of finite-sample overrejection even with modest portfolio counts. (Pp. 111–114, Eqs. 5.1–5.10.)

For the beta representation let $R_t$ denote excess returns and $\delta$ the risk-price vector. Use the stacked moments
$
E\left[
\begin{pmatrix}
a_t\\
\operatorname{vec}(a_t f_t')\\
f_t-\mu_f
\end{pmatrix}
\right]=0,\qquad
a_t=R_t-B(\delta-\mu_f+f_t).
$
The factor mean equations matter because $\delta$ and $\mu_f$ both enter as shifts. With nontraded factors there are $N+NK+K$ equations and $K+NK+K$ unknowns, giving $N-K$ overidentifying restrictions. For all traded factors $\delta=\mu_f$ and the pricing moment is $E[R_t-Bf_t]=0$. The restricted GMM system can test $N$ overidentifying restrictions. Alternatively include an unrestricted intercept vector and fit the exactly identified system using ordinary OLS moment estimates and a robust Wald test on $\alpha$. The exactly identified GMM objective has no specification-test degrees of freedom. One can also report asset-level pricing errors $\overline R-\widehat B\widehat\delta$ with a covariance that accounts for estimated coefficients in the same moments. (Pp. 114–117, Eqs. 5.11–5.32.)

An equivalent unconditional SDF representation follows by noting $E[R_t(f_t-\mu_f)']=B\Sigma_f$. With $b=\Sigma_f^{-1}\delta$,
$
E[R_t\{1-b'(f_t-\mu_f)\}]=E[R_t]-B\delta=0.
$
If $1+b'\mu_f\ne0$, normalize the constant coefficient to one and use $m_t=1-\ell'f_t$ where $\ell=b/(1+b'\mu_f)$. For a fixed weight $W$, set $L=T^{-1}\sum_t R_tf_t'$ and solve $\widehat\ell=(L'WL)^{-1}L'W\overline R$. Excess-return moments fix no overall scale, so the normalization is material for parameterization. General extensions can use gross-return moments with the appropriate right-hand side and risk-free normalization. A linear SDF fitted to return moments is only constrained by those payoffs and can take values incompatible with a strictly positive global discount factor. (Pp. 117–120, Eqs. 5.33–5.41.)

A conditional model imposes $E_{t-1}[R_t m_t]=0$. For instruments available at $t-1$, let $H(z_{t-1})$ be a matrix of payoff weights, and estimate moment restrictions for managed returns $\widetilde R_t=H(z_{t-1})R_t$. Use a constant and scaled returns or self-financing portfolio strategies to select informative directions. An unrestricted conditional restriction implies every such moment, but a finite choice of $H$ tests only a finite set. Same-date factor observations may enter $m_t$, while the portfolio scaling instruments must be predetermined. Econometric power can improve with useful variation and decline if instruments primarily inflate the moment dimension. (Pp. 118–121.)

The $J$-statistic weights errors by a model-specific inverse long-run covariance, so smaller $J$ need not imply smaller economic errors across models. The Hansen–Jagannathan distance uses $G=E[\widetilde R_t\widetilde R_t']$ common to the chosen payoffs. If $g=E[\widetilde R_t m_t]$, the maximum absolute error over portfolio weight vectors $w$ with $w'Gw=1$ is $\sqrt{g'G^{-1}g}$. To see this, apply Cauchy–Schwarz to $w'G^{1/2}G^{-1/2}g$ and use $w$ proportional to $G^{-1}g$ for equality. The minimizing SDF parameters under this distance generally differ from efficient GMM. For testing zero minimized distance, estimate the covariance of the optimized pricing moments using the residual-maker $P_G=I-J_g(J_g'G^{-1}J_g)^{-1}J_g'G^{-1}$. The nonzero eigenvalues of $G^{-1/2}P_GSP_G'G^{-1/2}$ weight independent $\chi^2_1$ variables in the limit of the squared sample distance times $T$. A standard $J$-test reference distribution is justified only for its own efficient metric. (Pp. 120–121, Eqs. 5.42–5.47.)

## Conditional specifications

With conditional exposures $B_{t-1}$ and risk prices $\delta_{t-1}$, the mean restriction is $E_{t-1}R_t=B_{t-1}\delta_{t-1}$. Averaging adds $E[(B_{t-1}-E[B_{t-1}])(\delta_{t-1}-E[\delta_{t-1}])]$ to $E[B_{t-1}]E[\delta_{t-1}]$. A varying price of risk that co-moves with beta matters even if both have well-behaved unconditional averages. Table 14.1 organizes ways to make the conditional model testable.

| Design | Additional structure and moments |
|---|---|
| 1. Unconditional augmented factors | Model $\delta_{t-1}$ with observable predictors and add that premium proxy to the unconditional SDF's factor list. For a traded factor, estimate its conditional mean through auxiliary forecast moments. |
| 2. Conditional centered SDF | Model $\mu_{t-1}=E_{t-1}f_t$ and $b_{t-1}=\Omega_{t-1}^{-1}\delta_{t-1}$. Stack forecast residuals and pricing errors for $m_t=1-b_{t-1}'(f_t-\mu_{t-1})$. With traded factors one can also impose $\Omega_{t-1}b_{t-1}=\mu_{t-1}$. |
| 3. Conditional scaled-factor SDF | Parameterize $\ell_{t-1}=b_{t-1}/(1+b_{t-1}'\mu_{t-1})$ directly in $m_t=1-\ell_{t-1}'f_t$. A linear function of instruments adds factor-by-instrument products. |
| 4. Traded factors and explicit return forecasts | Model factor mean $h_f$, asset means $h_R$, and beta $h_B$, then impose $h_R=h_B h_f$ along with forecast restrictions. Check coherence of the chosen functions. |
| 5. One traded factor and no separate beta dynamics | Let $u_t=f_t-h_f(z_{t-1})$. Stack factor and asset forecast errors with $u_t^2 h_R(z_{t-1})-R_tu_th_f(z_{t-1})$ and instrument them with dated variables. The last term substitutes the scalar covariance formula for conditional beta. |

The covariance in these cases is $\Omega_{t-1}=\operatorname{Var}_{t-1}(f_t)$. In design 2, the minus sign on $b_{t-1}'f_t$ follows directly from $E_{t-1}[R_t]-E_{t-1}[R_t(f_t-\mu_{t-1})']b_{t-1}=0$. Eq. 5.60 has this sign and the next display and accompanying SDF definition appear to switch it. The centered expression in the table is algebraically consistent with the pricing restriction. In designs 4–5, imposing asset and factor forecasting equations makes the test a joint test of the forecasting restrictions and pricing relation. A single predictor driving scalar proportional-return and factor-mean forecasts can cancel out of $h_R=h_B h_f$, eliminating separate identification of time variation in beta in the one-factor case. Multiple predictors and factors require rank and compatibility checks. The chapter discusses parameter-stability tests as a check when a flexible model passes the main GMM test, and cites empirical rejections of some linear conditional specifications. (Pp. 122–129, Eqs. 5.48–5.79 and Table 14.1.)

For a reproducible application, choose the test assets and return convention first. Then specify exactly which factors are traded, whether the test concerns unconditional risk prices or a conditional law, and which restrictions identify each parameter. Sample-aligned fixed-design two-pass regression with the corrected influence score provides one benchmark. For traded factors a joint alpha test and for general factors a beta or SDF GMM test provide additional restrictions. Report observed portfolio pricing errors and the weight metric alongside the aggregate statistic. The chapter does not provide universal values for bandwidths, covariance regularization, portfolio sorts, or instrument sets. Those choices govern both what the test can detect and whether its reference distribution is credible in the sample at hand.
