# Asset Pricing with Observable Stochastic Discount Factors

Peter Smith and Michael Wickens, *Journal of Economic Surveys* 16(3), 2002, pp. 397–446. [Local PDF](../../Finance/StochasticDiscount_SmithWickens_2002.pdf) · [DOI](https://doi.org/10.1111/1467-6419.00173)

## Why this matters

An expected return can be predictable because compensation for bearing risk changes. Smith and Wickens ask a stricter question than whether lagged variables forecast excess returns. Can the changing compensation be recovered from the conditional covariance of the return with observed macroeconomic shocks under a common pricing kernel? Their multivariate GARCH-in-mean proposal estimates the covariance dynamics and imposes the associated Euler equation on the conditional mean. The paper then shows how the same restriction applies to bond holding returns, currency carry, and equities. Its sterling–dollar evidence gives an instructive result. Output and money covariances have some explanatory power, but the forward premium retains predictive value and consumption-based specifications imply negative risk aversion.

## Euler equations and the interpretation of the covariance

For a risky payoff $X_{t+1}$, price $P_t$, gross return $R=X/P_t$, and positive stochastic discount factor $M$, $1=E_t[MR]$. A conditional safe gross return $R_f$ gives $E_t[M]=R_f^{-1}$. Therefore

$
E_t[R-R_f]=-R_f\operatorname{Cov}_t(M,R).
$

Conditional covariation measures how the asset pays when marginal value is high. A hedge paying in those states can have a negative expected excess return. Conditional Cauchy–Schwarz gives $|E_t[R-R_f]|/\sigma_t(R)\leq \sigma_t(M)/E_t[M]$ when return volatility is nonzero. The scaled SDF covariance is a Sharpe ratio times a sign, and its correlation interpretation also requires division by the SDF's conditional volatility. Positive SDF values can exceed one in particular states even with a positive safe interest rate. Those results follow directly from the pricing equation and qualify the bounded-discount and nonnegative-premium language early in the article.

For jointly conditionally Gaussian $(m,r)$ with $m=\log M$, $r=\log R$, $r_f=\log R_f$, use $\log E_t[e^{m+r}]=0$ and subtract the safe-asset version. If $m=a_t+b'z_{t+1}$,

$
E_t[r-r_f]+\tfrac12\operatorname{Var}_t(r)
=-\operatorname{Cov}_t(m,r)=-b'\operatorname{Cov}_t(z,r).
$

This is exact under the conditional Gaussian assumption. The variance term converts mean log return to log mean gross return. An exact conditional equivalent measure satisfies $dQ/dP=R_f M$ for the step. The resulting expectation of $R$ is $R_f$. In a Gaussian vector the exponential tilt shifts means with covariance and preserves covariance. With general distributions, changing the measure is more than a location shift.

The excess-return relation cancels the current intercept of $m$. To fit the safe rate too, the condition is $a_t=-r_f-b'E_t[z]-b'\operatorname{Var}_t(z)b/2$. This distinguishes a normalized pricing kernel fitted to risky excess returns from a model that fixes the intercept structurally and jointly explains the safe rate. For power utility in real units, $m=\log\beta-\gamma\Delta\log C$. For nominal payoffs subtract inflation $\Delta\log P_{\mathrm{CPI}}$ from that kernel to convert nominal payoffs into consumption units. A market-based kernel uses market wealth exposure as a separate maintained assumption. Habit or recursive specifications add conditional variation and state dependence. Section 2 contrasts statistical return factors and affine state variables with this direct pricing-kernel restriction. [PDF pp. 3–14](../../Finance/StochasticDiscount_SmithWickens_2002.pdf#page=3)

## Fit a multivariate GARCH-in-mean system

Let $y_{t+1}=(x_{1,t+1},\ldots,x_{J,t+1},z_{t+1}')'$ with $x_j=r_j-r_f$. For conditional covariance $H_{t+1}=\operatorname{Var}_t(y_{t+1})$, fit a joint mean model for the factors, typically with lagged factors or returns. Under the priced model, impose the following conditional mean for each asset:

$
\mu_{j,t+1}=-\tfrac12 H_{jj,t+1}-H_{jz,t+1}b .
$

This fixes the log-return own-variance coefficient and uses the same vector of SDF coefficients across assets priced by the same kernel. It excludes other direct lag effects in those return equations. If further predictors aid estimation of the conditional covariance, they can be included in the joint model without granting them separate coefficients in the pricing equation. For instance, conditional income growth can affect volatility even if its SDF loading is constrained to zero. With a fixed $b$, a changing risk premium requires changing relevant covariances. Factor volatility need not be the only driver, since return volatility or conditional correlation can vary.

Start with a constant conditional correlation matrix $C$ and $H_{t+1}=D_{t+1} C D_{t+1}$, where $D$ is diagonal in conditional standard deviations. For each component set $h_{i,t+1}=\omega_i+\alpha_i\varepsilon_{it}^2+\beta_i h_{it}$. Enforce $\omega_i>0$, nonnegative persistence coefficients, and positive definiteness of $C$. If assuming a finite stationary marginal variance then require $\alpha_i+\beta_i<1$, initialize $h_i$ at $\omega_i/(1-\alpha_i-\beta_i)$, and test sensitivity to initialization. Compute the mean for date $t+1$ from $H_{t+1}$, form the innovation after observing $y_{t+1}$, and only then update $H_{t+2}$. Minimize the negative Gaussian log-likelihood with time contributions $(\log|H|+\varepsilon'H^{-1}\varepsilon)/2$. For a quasi-likelihood interpretation use a robust sandwich, and check standardized residuals and their products for remaining dependence. A positive intercept in the variance process does not guarantee identification of $b$. Inspect the singular values and temporal variation of the stacked asset covariance regressors.

The paper compares unrestricted vech, covariance-targeting BEKK-style and constant-correlation formulations. Its three-series, one-lag illustration counts 78 coefficients in unrestricted vech, 27 under its unrestricted covariance-targeting form, 18 under its triangular/symmetric restrictions, and 12 under constant correlation. For the targeted matrix specification with target $\overline H$, rewrite the intercept as $\overline H-A'\overline H A-B'\overline H B$ and enforce that it is positive definite for a positive-definite recursion. The model for $\operatorname{Cov}(z,r)$ can be more consequential than a choice among mean-equation lags, especially for weak quarterly macro heteroskedasticity. Report each component of the premium and its uncertainty, the full joint likelihood, and the trace of condition numbers across dates. Compare the restricted mean to a nested specification with an intercept, predicted forward spread, lagged excess return, or relaxed mean restrictions. Use robust Wald or likelihood-based inference appropriate to the distribution and boundary conditions. A forecasting VAR can model the conditional mean. Its coefficients alone do not determine whether a specified kernel generates that mean.

The survey’s alternatives estimate latent Gaussian states by filtering, fit an auxiliary likelihood for efficient method of moments (EMM), or use Euler moments directly. For EMM estimate an auxiliary model on observed data, evaluate its score at that fixed estimate on repeated synthetic data from the structural model, and choose structural parameters to make the average simulated score small. For direct GMM an appropriate gross-return residual is $MR-1$, or $M(R-R_f)$ for an excess-return restriction, multiplied by predetermined instruments. Efficient weights use the inverse long-run moment covariance. The source's displayed equation (39) places $M$ outside its subtraction from gross return. The pricing equation in (2) and the later consumption application (79) imply $MR-1$ for the gross-return test. [PDF pp. 15–21 and 41](../../Finance/StochasticDiscount_SmithWickens_2002.pdf#page=15)

## Term structure and inflation compensation

A zero-coupon bond with $n$ periods remaining has log price $p_{n,t}$, log yield $-p_{n,t}/n$, and one-step log holding return $h_{n,t+1}=p_{n-1,t+1}-p_{n,t}$. The term premium is the negative conditional covariance of this holding return with $m$, measured after the Jensen adjustment. For arbitrary maturities implement the recursion
$
p_{n,t}=\log E_t[e^{m_{t+1}+p_{n-1,t+1}}],\qquad p_{0,t}=0 .
$
This aligns the number of periods to maturity at both endpoints of the holding interval. Estimate all chosen maturity returns against one set of nominal factors, such as consumption growth, inflation, and observable short-rate innovations. Convert any quoted yields to a common compounding convention before constructing returns.

For an affine illustration, set $m_{t+1}=-z_t-\lambda e_{t+1}$, $z_{t+1}=\mu(1-\varphi)+\varphi z_t+e_{t+1}$, and $e_{t+1}\mid t\sim N(0,v(z_t))$. If $p_{n,t}=-(A_n+B_n z_t)$ and $v(z)=v_0+v_1z$, matching constant and state coefficients gives
$
A_n=A_{n-1}+B_{n-1}\mu(1-\varphi)
-\tfrac12(\lambda+B_{n-1})^2v_0,\qquad
B_n=1+\varphi B_{n-1}-\tfrac12(\lambda+B_{n-1})^2v_1 .
$
Start at $A_0=B_0=0$. With constant $v$, the Jensen and covariance components for a given maturity are constant. With square-root state-dependent variance, both vary with the state. A discrete Gaussian square-root approximation can yield a negative simulated state. Use an admissible transition law for full-path pricing or explicitly handle its boundary approximation. The recursion follows from the displayed kernel, which also determines its signs, and should be checked by reproducing the one-period price $p_{1,t}=-z_t+\lambda^2v(z_t)/2$.

The survey describes three-factor term structures with multiple sources of rate, central-tendency, and volatility movements. It cites Dai and Singleton's EMM estimation on weekly April 1987–August 1996 U.S. dollar swap data using short LIBOR and two swap maturities, and Ang and Piazzesi's estimate that macro factors explain about 30% of forecast variance at the middle of their yield curve. A nominal minus an indexed yield includes expected inflation, risk compensation, and Jensen terms. The reviewed Remolona–Wickens–Gong model gives UK inflation risk compensation around one percentage point during the 1990s, where indexation also carries an eight-month lag. These are estimates from the cited studies. The article sketches a bond GARCH-in-mean design but gives no fitted term-structure results for it. [PDF pp. 21–32](../../Finance/StochasticDiscount_SmithWickens_2002.pdf#page=21)

## Sterling–dollar forward premium

Let $s_t$ be the log domestic price of foreign currency and $i_t,i_t^*$ the log gross deposit rates. Covered interest parity gives $f_t-s_t=i_t-i_t^*$ and $x_{t+1}=i_t^*+\Delta s_{t+1}-i_t=\Delta s_{t+1}-(f_t-s_t)$. The regression of $x$ on the forward spread has zero slope under the log unbiasedness null. The depreciation-on-spread slope is one plus this excess-return slope. Under rational expectations, a systematic slope can come from $\operatorname{Cov}(E_t[x],f_t-s_t)/\operatorname{Var}(f_t-s_t)$. A slope near minus two requires the standard deviation of $E_t[x]$ to be at least twice that of the forward spread by Cauchy–Schwarz. The model-based $E_t[x]$ includes both currency covariance compensation and $-\operatorname{Var}_t(\Delta s)/2$.

The domestic SDF gives $E_t[x]+\operatorname{Var}_t(x)/2=-\operatorname{Cov}_t(m,x)$. The foreign expression follows by applying its Euler equation to $-x$, yielding $E_t[x]-\operatorname{Var}_t(x)/2=-\operatorname{Cov}_t(m^*,x)$. Their average eliminates the Jensen term if both equations are maintained. Jointly they imply $\operatorname{Var}_t(x)=\operatorname{Cov}_t(m^*-m,x)$. With complete markets, conversion of the unique pricing kernel gives $m^*=m+\Delta s$. The covariance restriction is weaker and can be evaluated even with imperfectly observed factor proxies. Quote inversion changes the sign of $x$ and must also switch which kernel is domestic.

The empirical example uses monthly January 1975–December 1997 data. Real retail sales proxy for consumption, industrial production for output, and the U.S. monetary base and UK M0 proxy for money. ARCH effects are reported for each variable. The authors compare a dollar investor holding sterling assets, a sterling investor holding dollar assets, and their combined specification, estimated using constant-correlation GARCH-in-mean. The consumption-only fits imply relative risk aversion of $-289$ and $-283$ for the single-country specifications and $-410$ for the U.S. coefficient in the combined model. The proposed monetary mechanism expects positive coefficients on U.S. money and negative on U.S. output in the paper's payoff and parameter conventions, with the reverse signs for the UK factors. The UK coefficients have the expected signs and are significant in its single-investor model. The joint coefficients retain predicted signs, although UK money is not significant. In the more general mean model the output covariances are stronger, while the lagged excess return and forward spread retain significance. Exact source series identifiers, release lags, sample revisions, and full estimation tables are not supplied in this survey. A modern replication should lock observable data releases and report conditional mean, Jensen and covariance pieces separately. [PDF pp. 32–40](../../Finance/StochasticDiscount_SmithWickens_2002.pdf#page=32)

## Equity evidence and scope of a replication

For equity, use the dividend-inclusive return and separate real and nominal units. Legacy power-utility consumption fits require implausibly large curvature. Ratio habit with a predetermined habit growth component does little for its conditional covariance with equity in the simple lognormal relation. An external surplus-consumption state that reacts to current consumption can make the covariance sizable. Recursive preferences introduce the wealth return as a separate driver and require an economically credible wealth proxy. The survey reports a preliminary observable-factor equity specification with a positive and significant but implausibly large consumption coefficient. Conditioning on more variables and including an output covariance reduces the estimate, with that covariance statistically significant. The article provides the design and direction of the estimates, leaving their numerical re-creation to the underlying studies and original data.

A replication should compare fitted means from the constrained covariance model and the flexible alternative over a common sample. Validate one-step volatility forecasts, check whether fitted premiums survive a change in factor proxies or covariance parametrization, and inspect each implied SDF loading and its effect on other assets. Hold the safe-rate and inflation definitions fixed and report sensitivity to genuinely observable macro announcement dates. Estimated premia remain conditional on the joint return and factor process, even when the pricing restrictions fit. [PDF pp. 40–46](../../Finance/StochasticDiscount_SmithWickens_2002.pdf#page=40)
