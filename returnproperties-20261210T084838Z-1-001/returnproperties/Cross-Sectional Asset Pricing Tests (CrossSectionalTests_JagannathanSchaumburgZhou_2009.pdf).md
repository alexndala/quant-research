# Cross-Sectional Asset Pricing Tests

Ravi Jagannathan, Ernst Schaumburg, and Guofu Zhou, *Annual Review of Financial Economics* 2 (2010), pp. 49–74. The year in the local filename precedes publication. The article surveys econometric tests and empirical applications. [Local PDF](../../Finance/CrossSectionalTests_JagannathanSchaumburgZhou_2009.pdf) · [DOI](https://doi.org/10.1146/annurev-financial-120209-133954)

## Why this matters

An asset-pricing test can reject a model because the factor fails to span an attainable investment opportunity, because prices of risk are too weakly identified, or because the model cannot price a particular set of payoffs at their observed prices. Those are different questions. This review makes the choices explicit by working through the stochastic discount factor (SDF), time-series alpha, and cross-sectional beta approaches. Its most useful practical lesson is to choose the payoffs, factor-trading status, pricing-error units, and inference regime together. A strategy can have a precisely estimated nonzero alpha even though a two-pass regression with unconstrained prices of risk achieves close in-sample fit. The difference can come from estimating prices of risk that violate trading restrictions on the factors themselves.

Table 1 gives a scale check. Over 1927–2008 the continuously compounded real mean returns on the market, small growth, and small value were 5.86%, 4.90%, and 10.63%, against 0.72% for bills. Small growth and small value had similar market betas, 1.28 and 1.33, and annual volatilities of 29.9% and 28.7%. A beta spread of 0.05 times the 5.14-point market-bill difference gives an illustrative 0.26-percentage-point return spread, compared with the observed 5.73 points. These real log-return summaries give an order-of-magnitude check. A CAPM test should use matched simple excess returns with standard errors and matched timing. The table sources are CRSP for bills, Kenneth French’s portfolio data, and CPI for deflation. It also reports mean dividend growth of 0.11% for small growth versus 7.40% for small value, evidence that the portfolios differ materially in their cash-flow processes. [PDF p. 2, Table 1](../../Finance/CrossSectionalTests_JagannathanSchaumburgZhou_2009.pdf#page=2)

## One pricing relation in three forms

Write $p_{i,t-1}$ for a traded payoff’s date-$t-1$ price, $x_{it}$ for its date-$t$ cash flow, $R_{it}=x_{it}/p_{i,t-1}$ for the gross return on a positive-price claim, and $r_{it}=R_{it}-R_{f,t-1}$ for its excess return. The risk-free gross return, when observed, is known at $t-1$. The SDF price relation and an associated covariance restriction are

$
p_{i,t-1}=E_{t-1}[m_t x_{it}],\qquad
E_{t-1}[r_{it}]
=-\frac{\operatorname{Cov}_{t-1}(m_t,r_{it})}{E_{t-1}[m_t]} .
$

The payoff relation also accommodates zero-cost spreads such as excess returns directly. Market completeness would identify a unique SDF up to probability-zero states. With fewer traded claims than states the observable pricing equations identify only its projection onto the traded payoff span. The projection has minimal second moment among all solutions. Its own gross return, formed by dividing the projected payoff by its price, is a global minimum-second-moment return. Because it is proportional to the priced component of $m_t$, replacing the SDF covariance with the covariance against that return gives a one-beta pricing equation. The benchmark’s mean excess return can be negative. Its economic role depends on the sign and magnitude of its covariance with the SDF, so distinguishing it from a maximum-Sharpe portfolio matters. Tests using a stock-index proxy for the aggregate market test the efficiency of the index within the available payoff span. Total wealth may include human capital and other claims.

For $m_t=d_0-d_1'f_t$, with factor mean $\mu_f$, covariance $\Sigma_f$, and $a=E[m_t]=d_0-d_1'\mu_f$, the exact unconditional mapping with gross returns is

$
B_i=\Sigma_f^{-1}\operatorname{Cov}(f_t,R_{it}),\qquad
E[R_{it}]=a^{-1}+B_i'\lambda,\qquad
\lambda=\frac{\Sigma_f d_1}{a}.
$

An observed risk-free asset imposes $E[m_t R_{f,t-1}]=1$. A constant risk-free rate gives $a^{-1}=R_f$. With a varying predictable rate and a valid conditional kernel, $1/E[m_t]=1/E[1/R_{f,t-1}]$, so an unconditional gross-return intercept generally differs from the arithmetic average risk-free rate. With excess returns the stated linear SDF directly implies $E[r_{it}]=B_i'\lambda$. A free intercept in a second-pass excess-return regression therefore changes the maintained restriction. If a factor is itself a traded excess return, inserting it into the model gives a unit loading on itself and zero loading on the others. Its own premium must equal its mean. Processing factor and asset returns in the same units and alignment is essential for that restriction. Nontraded surprises can receive prices estimated in the cross section. [PDF pp. 3–8 and 17](../../Finance/CrossSectionalTests_JagannathanSchaumburgZhou_2009.pdf#page=3)

## SDF GMM and pricing-distance geometry

Choose a vector $z_{t-1}$ available before returns are realized. Stack instruments within each test asset into $u_t(\theta)=(R_t m_t(\theta)-\mathbf{1})\otimes z_{t-1}$. The exact conditional Euler equation implies $E[u_t]=0$. A short set of instruments checks only the managed payoff directions it spans. Using known weights to produce managed portfolios is equivalent to multiplying the Euler equation by the weights. Avoid instrument components that are deterministically redundant with each other or with the original payoffs.

Compute $g_T=T^{-1}\sum_t u_t$ and minimize $g_T'Wg_T$. For $m_t=x_t'\theta$, set $X_T=T^{-1}\sum_t(R_t\otimes z_{t-1})x_t'$ and $b_T=\mathbf{1}\otimes\bar z$. Then $g_T=X_T\theta-b_T$, and the estimate solves $(X_T'WX_T)\hat\theta=X_T'Wb_T$. Use linear solves and inspect singular values. A small derivative singular value means little information about the associated parameter combination, even if the normal equations are numerically solvable.

Starting with an identity or predetermined scale weight, estimate the long-run covariance of the moment sequence at the preliminary estimate:

$
\widehat S=\widehat C_0+
\sum_{j=1}^{L}\left(1-\frac{j}{L+1}\right)
(\widehat C_j+\widehat C_j'),\qquad
\widehat C_j=T^{-1}\sum_{t=j+1}^{T}(u_t-\bar u)(u_{t-j}-\bar u)' .
$

Refit with $W=\widehat S^{-1}$ for two-step efficient GMM. Report the HAC kernel, bandwidth, sample alignment, and effective moment rank. The covariance of $\sqrt T(\hat\theta-\theta)$ under correct specification is $(D'WD)^{-1}D'WSWD(D'WD)^{-1}$, where $D$ is the moment Jacobian and $W$ denotes the limiting weight. Divide by $T$ for coefficient standard errors. If the system has $l$ independent moments and $k$ strongly identified parameters, the efficient $J=Tg_T'\widehat S^{-1}g_T$ converges under the null to $\chi^2_{l-k}$. For a fixed nonoptimal weight, the fitted moment covariance is $P S P'$, with $P=I-D(D'WD)^{-1}D'W$. Its pseudoinverse gives a Wald-type statistic when rank is stable. The printed Newey–West autocovariance on p. 54 omits $1/T$. The projection covariance on p. 59 needs the transpose on the right-hand projection, and its nonzero-eigenvalue count is determined by the resulting covariance rank.

An efficient $J$ answers whether discrepancies are large relative to their estimated sampling variation. A noisy $m_t$ can produce relatively large pricing errors with a modest $J$. For model comparisons at fixed payoffs use a common economic metric. Let $x$ now denote the $N$-vector of test payoffs, $p$ their price vector, $U=E[xx']$, $y$ the proposed SDF, and $e=p-E[xy]$. For any candidate correction $v$ with $E[xv]=e$, its projection on $x$ is $x'U^{-1}e$. Orthogonal residual corrections increase the required squared norm. The unconstrained Hansen–Jagannathan (HJ) distance and maximizing payoff direction are therefore

$
\delta^2=e'U^{-1}e,\qquad
\sup_{w'Uw=1}|w'e|=\delta,\qquad
w^*=\frac{U^{-1}e}{\sqrt{e'U^{-1}e}} .
$

Here $w'Uw$ is the portfolio payoff’s second moment, including its mean. The maximizing direction is defined when $\delta>0$. The relevant GMM weight is the **inverse** payoff second-moment matrix. To fit $y=x_f'\theta$, where $x_f=(1,f')'$, replace $X_T$ by the average of $x x_f'$ and $b_T$ by the common price vector. This gives the closed-form fit in equations (49)–(53). Inverting $U$ is equivalent to working in independent payoff directions and is invariant to invertible re-expression of the same span. Penalizing $y$ for distance to a nonnegative pricing kernel is a further constrained problem. Under correct pricing and a fixed HJ weight, inference for the minimized distance uses a weighted sum of chi-squares whose weights reflect the residual moment covariance in the economic metric. The review refers to simulated critical values. A researcher can compute them by drawing independent normals, squaring them, and weighting their squares by the corresponding eigenvalues. Report the squared distance or its square root consistently. [PDF pp. 5–7 and 15](../../Finance/CrossSectionalTests_JagannathanSchaumburgZhou_2009.pdf#page=5)

## Joint alpha tests with traded factors

When all $K$ factors are traded excess returns and borrowing and lending use the same observed rate, run $r_t=\alpha+B f_t+\varepsilon_t$ with an intercept and common sample dates. Use the residual second-moment estimate $\widehat\Sigma=T^{-1}\sum_t\hat\varepsilon_t\hat\varepsilon_t'$ and factor covariance $\widehat\Omega=T^{-1}\sum_t(f_t-\bar f)(f_t-\bar f)'$. The Gibbons–Ross–Shanken (GRS) statistic for $N$ test assets is

$
F_{\mathrm{GRS}}=\frac{T-N-K}{N}
\frac{\hat\alpha'\widehat\Sigma^{-1}\hat\alpha}
     {1+\bar f'\widehat\Omega^{-1}\bar f}.
$

The review gives the exact $F_{N,T-N-K}$ null under independently and identically distributed Gaussian errors with the standard factor regression conditions and full ranks. Other covariance divisors require algebraic changes in the formula. Factors used as both reference portfolios and test returns give zero residuals and can make $\widehat\Sigma$ singular. Separate redundant directions before a test. A large asset count can use up the residual degrees of freedom sharply, so portfolio aggregation affects both power and the economic hypothesis. With one reference portfolio, the ratio inside GRS is $(1+\widehat{\mathrm{SR}}_{\mathrm{full}}^2)/(1+\widehat{\mathrm{SR}}_f^2)-1$. Orthogonalize the test excess returns against the factor. The optimal incremental squared Sharpe ratio in the resulting residual payoff basis is $\hat\alpha'\widehat\Sigma^{-1}\hat\alpha$. This relation shows directly why a mere count of individually significant alphas is an inadequate substitute for the multivariate test.

When no risk-free borrowing and lending benchmark is imposed, estimate regressions of raw asset returns on raw reference returns. A zero-beta rate $g$ imposes $\alpha=g(\mathbf{1}_N-B\mathbf{1}_K)$. For a candidate $g$, subtract it from both asset and factor returns to obtain ordinary joint zero-alpha restrictions. Define $a(g)=\hat\alpha-g(\mathbf{1}_N-\hat B\mathbf{1}_K)$ and evaluate

$
Q(g)=\frac{T\,a(g)'\widehat\Sigma^{-1}a(g)}
{1+(\bar f-g\mathbf{1}_K)'\widehat\Omega^{-1}(\bar f-g\mathbf{1}_K)} .
$

Profile by minimizing this ratio of quadratics. Compare stationary roots, any economically motivated endpoints, and the infinite-$g$ limit in an unrestricted search. The likelihood ratio is $T\log(1+\min_gQ(g)/T)$. Estimating $g$ changes the distribution. The review notes that the exact null with one factor has a nuisance parameter. Applying ordinary GRS critical values after profiling is invalid.

With conditional heteroskedasticity or serial dependence, fit the same OLS coefficients and form stacked regression moments $\hat\varepsilon_t\otimes(1,f_t')'$. HAC and the moment Jacobian yield the covariance of the full coefficient vector; extract the intercept block $V_\alpha$ on the $\sqrt T$ scale and evaluate $T\hat\alpha'V_\alpha^{-1}\hat\alpha$. Restricting the intercepts to zero, refitting the slopes by efficient GMM, and evaluating a restricted $J$ is another test with $N$ restrictions under the null. Both large-sample alternatives depend on rank, dependence, and identifying assumptions. A wide gap between Gaussian GRS and HAC conclusions is informative about the inferential regime. [PDF pp. 8–12](../../Finance/CrossSectionalTests_JagannathanSchaumburgZhou_2009.pdf#page=8)

## Two-pass estimation and the effect of misspecification

A nontraded factor's risk premium has to be learned from the cross section. Estimate $B$ by time-series regressions. Put $X=[\mathbf{1},B]$, or drop the constant when theoretically fixed in excess-return units. With fixed first-pass estimates and weight $W$, the time average of the period-by-period cross-sectional coefficients equals the projection of average returns:

$
A_W=(X'WX)^{-1}X'W,\qquad
\hat\gamma=\widehat A_Wbar R,\qquad
\hat\gamma_t=\widehat A_WR_t .
$

OLS uses $I$, GLS uses the inverse first-pass residual covariance, and WLS uses the inverse diagonal. Vanishing beta dispersion or near collinearity with the intercept can make the second pass weakly identified even with precisely estimated betas. Diagnose this by residualizing loading columns on the intercept and examining singular values in the $W$ metric. Restricting the time-series fit to information available when an implementable strategy is formed differs from a full-sample pricing test. A rolling first pass changes dependence and inference, even when it is warranted for an out-of-sample trading design.

Under correct pricing, iid observations and the usual regression conditions, set $S_f=\operatorname{Var}(f)$, $c=\gamma_f'S_f^{-1}\gamma_f$, and $\Omega_W=A_W\Sigma A_W'$. The Shanken covariance of the $\sqrt T$ estimate is $(1+c)\Omega_W+\operatorname{diag}(0,S_f)$ when there is an intercept. The uncorrected Fama–MacBeth time-series variance converges to $\Omega_W+\operatorname{diag}(0,S_f)$. The extra term $c\Omega_W$ reflects estimation of the betas. The simplest generalization for serial dependence under correct pricing is to form the influence series

$
A_W\left[
R_t-\mu_R-\varepsilon_t(f_t-\mu_f)'S_f^{-1}\gamma_f
\right]
$

and estimate its HAC covariance. This follows by differentiating $\mu_R=X\gamma$ as an estimating relation. Avoid treating beta estimates as known even when the sample $\hat\gamma_t$ series is nearly white.

Under misspecification the population object is $\gamma_W=A_W\mu_R$. Define $\eta_W=\mu_R-X\gamma_W$, so $X'W\eta_W=0$. Differentiating the normal equation shows where extra covariance terms come from:

$
d\gamma_W
=A_W(d\mu_R-dX\,\gamma_W)
+(X'WX)^{-1}\big[(dX)'W\eta_W+X'(dW)\eta_W\big].
$

This expression is an implementation route. Build a joint moment vector for return and factor means, return–factor cross moments and factor covariances, derive $\hat B$ and the chosen estimate of $W$ from those moments, and propagate their full HAC covariance by the Jacobian of the map. If using residual-based GLS or WLS, include return second moments and the weight derivative. For a block bootstrap keep the dates and asset cross sections together and refit both passes each draw. Under the null the $\eta_W$ terms vanish. Away from the null OLS, diagonal WLS, and full GLS can target different $\gamma_W$. An invertible remix of all payoff directions preserves the GLS objective if the residual covariance and intercept-price vector transform with the returns. It can change the ordinary Euclidean OLS objective and thus its pseudo-true coefficients. State the weighting choice whenever interpreting a premium in a rejected model.

For comparison with fitted discount-factor distances, §2.4.3 gives a joint GLS test of $\eta=0$ based on $Q_c=T\hat\eta'\widehat\Sigma^{-1}\hat\eta/(1+\hat c)$. With the review’s normal model and full ranks, $(T-N+1)Q_c/[T(N-K-1)]$ is approximately $F_{N-K-1,T-N+1}$. The section also describes an OLS versus GLS coefficient-difference test. Compute the actual rank of the coefficient-difference covariance before using its nominal degrees of freedom. An OLS and a GLS estimate may have coinciding components or nearly identical weights. For an unconstrained intercept and factor weights, a high cross-sectional $R^2$ can coexist with a zero-beta rate or traded-factor price of risk far from the economic restriction. Zero investment and unit-price claims require the corresponding price vector throughout. [PDF pp. 12–17](../../Finance/CrossSectionalTests_JagannathanSchaumburgZhou_2009.pdf#page=12)

## What the empirical discussion establishes

The CAPM evidence in §3 separates an early beta-sorted design from later characteristic-sorted managed portfolios. The early design estimates historical betas, sorts securities into portfolios intended to preserve beta dispersion, and rebalances so noisy individual betas average out. Black, Jensen, and Scholes found a positive but too flat security market line, with a higher intercept than the lending rate; Fama and MacBeth found the CAPM difficult to reject in their setup. Size, book-to-market, earnings and cash-flow yields, past returns, earnings surprises, and liquidity give test directions where alpha can be more prominent. The Fama–French size and value factors improve fit on related portfolios but their construction and explanatory role leave open whether the exposures measure risk or reflect prices that differ systematically with characteristics. This is why an empirical specification benefits from adding test assets whose returns are not mechanically dominated by the same portfolios used as factors.

For a conditional market model with known short rate, $E[r_{it}\mid\mathcal I_{t-1}]=\beta_{i,t-1}\lambda_{t-1}$. The unconditional expected return is $E[\beta_i]E[\lambda]+\operatorname{Cov}(\beta_i,\lambda)$. A $K=1$ unconditional regression with the market mean and a single beta omits the covariance term and can also use a beta unequal to the mean conditional beta. A direct diagnostic is to estimate conditional betas and premiums on identical information and ask whether their centered product can account for the characteristic-sorted spread. Cauchy–Schwarz bounds the covariance by the product of their standard deviations. The review describes evidence that value betas covary with high-premium states, and countervailing evidence that plausible conditional variation has insufficient magnitude. It also discusses empirical sensitivity to nonsynchronous prices, to parameter uncertainty, and to the distinction between stock wealth and aggregate wealth.

Real-options models explain why primitive project costs of capital and the beta of a firm that can expand, wait, or abandon need not coincide. A consumption model adds structure by specifying the SDF itself. The time-additive representative-investor Euler equation implies the **realized** marginal-utility ratio $m_t=\beta,u'(c_t)/u'(c_{t-1})$. Equation (68) prints a conditional expectation in its numerator. Averaging the numerator before multiplying by returns would remove the conditional covariance responsible for risk premia. Use the realized ratio derived from equation (67). With CRRA and smooth measured consumption growth, the SDF has little dispersion at moderate risk aversion. Varying consumption aggregation, habits, and persistent shocks to consumption growth or its volatility are substantively different ways of changing volatility and covariances of the SDF. The review summarizes these approaches and does not report a new large-sample horse race among them. [PDF pp. 18–21](../../Finance/CrossSectionalTests_JagannathanSchaumburgZhou_2009.pdf#page=18)

## Replication decisions

Fix asset, factor, and instrument definitions before estimation. For traded-factor attribution, retain common test dates, record residual rank and exact covariance divisors, and report GRS and a robust joint alpha test alongside individual alphas. For nontraded factors, report residualized beta dispersion, point estimates for the risk premia with generated-beta inference, the allowed zero-beta restriction, and joint pricing errors. For comparing models, hold the price vector, payoff span, horizon, and evaluation sample fixed, and report the common HJ distance separately from each model's optimized $J$. An implementation should retain the worst-priced HJ payoff weights, since two models with similar distances may fail in different portfolios.

As code checks, an exactly redundant payoff should disappear when reduced to its common span, and the HJ distance should survive a well-conditioned invertible payoff transformation. A simulated excess-return panel with $r=Bf+\varepsilon$ and independent Gaussian errors can check the GRS null. Adding a deterministic alpha of known residual covariance should increase test power and the ex post frontier Sharpe ratio. For two-pass inference, first simulate true pricing and match the Shanken correction, then add a mean-return component orthogonal to the true loading span under one weight. Compare the changed pseudo-true premium under another weight and validate the misspecified standard error by repeated samples. None of the paper's methods supplies an empirical factor or instrument selection correction. A search over payoff sorts and factor definitions needs separate holdout evaluation or properly defined multiple-testing inference.
