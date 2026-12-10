# A New Variance Bound on the Stochastic Discount Factor

**Raymond Kan & Guofu Zhou · 2006 · *Journal of Business* 79(2), 941–961 · 21 pp. · Source file `Finance/StochasticDiscount_KanZhou_2006.pdf` ([PDF](../../Finance/StochasticDiscount_KanZhou_2006.pdf)) · Data: monthly 25 Fama–French size/BM portfolios and FF factors 1952/1–2002/12; NYSE VW index and per-capita consumption 1959/2–2002/12**

## Claim / contribution

If an SDF must be a function of a specified state vector, $m=m(x)$, its variance must exceed the Hansen–Jagannathan (HJ) bound times $1/\rho^2_{x,m_0}$. Here $\rho_{x,m_0}$ is the multiple correlation between $x$ and the payoff-spanned minimum-variance SDF $m_0$. Because consumption-type states correlate only weakly with returns, the bound is far tighter than HJ: in variance, about 25× for the textbook equity-premium calculation and at least 128× for consumption growth with the 25 FF portfolios. The Campbell–Cochrane habit model passes HJ but fails the new bound unless $\gamma\ge129$.

The key point is that **volatility alone is not enough**: a kernel must get its volatility from states that covary with returns. The bound sits between HJ (any SDF, law of one price only) and full Euler-equation tests (parametric $m$). It fixes the states but leaves the functional form free, and it is computed from moments of observables only.

## Setup

$N$ non-redundant risky gross returns $R$ with $\mu=E[R]$, $\Sigma=\operatorname{Var}(R)$ nonsingular, $\mu\not\propto\mathbf 1_N$. Unconditional pricing $E[mR]=\mathbf 1_N$ at a chosen mean $\mu_m=E[m]$ ($=1/R_f$ if a riskless asset exists). The "default" (minimum-variance) SDF and the HJ bound are

$$
m_0=\mu_m+(\mathbf 1_N-\mu_m\mu)'\Sigma^{-1}(R-\mu),\qquad
\operatorname{Var}(m)\ge V_0\equiv(\mathbf 1_N-\mu_m\mu)'\Sigma^{-1}(\mathbf 1_N-\mu_m\mu).
$$

Every valid $m$ with mean $\mu_m$ satisfies the covariance identity $\operatorname{Cov}(m,m_0)=V_0$ (eq. 9–10). Positivity of $m$ is not imposed.

## Main results

**Proposition 1.** Project $m_0=\alpha+\beta'x+\varepsilon_0$ and assume the stronger condition $E[\varepsilon_0\mid x]=0$ (the conditional mean of $m_0$ given $x$ is affine). Then $\varepsilon_0$ is orthogonal to *every* function $m(x)$, so $V_0=\operatorname{Cov}(\beta'x,m(x))$. Cauchy–Schwarz plus $\operatorname{Var}(m)\ge\Sigma_{xm}'\Sigma_{xx}^{-1}\Sigma_{xm}$ give

$$
\boxed{\operatorname{Var}[m(x)]\ \ge\ \frac{V_0}{\rho^2_{x,m_0}},\qquad \rho^2_{x,m_0}=\frac{\beta'\Sigma_{xx}\beta}{V_0}.}
$$

In standard deviations the multiplier is $1/\rho$, not $1/\rho^2$. Keep track of which one is meant, because the paper mixes them (see below).

- **Corollary 1:** joint ellipticity of $(x,R)$ (normal, multivariate-$t$, Kotz, normal mixtures) is sufficient for $E[\varepsilon_0\mid x]=0$. Only $(x,R)$ need be elliptical; $m(x)$ can be any nonlinear (e.g. strictly positive) function. The same applies to a transformation $y=g(x)$.
- **Corollary 2:** if instead $E[m_0\mid x]=f(x)$ is nonlinear, the bound is $V_0/\rho^2_{f(x),m_0}$, i.e. $V_0^2/\operatorname{Var}(E[m_0\mid x])$.
- **Corollary 3 (dependence on $\mu_m$):** with $a=\mu'\Sigma^{-1}\mu$, $b=\mu'\Sigma^{-1}\mathbf 1$, $c=\mathbf 1'\Sigma^{-1}\mathbf 1$, $M=\Sigma^{-1}\Sigma_{xR}'\Sigma_{xx}^{-1}\Sigma_{xR}\Sigma^{-1}$, and $a_1,b_1,c_1$ defined the same way with $M$ in place of $\Sigma^{-1}$:
$$
\operatorname{Var}[m(x)]\ge\frac{(a\mu_m^2-2b\mu_m+c)^2}{a_1\mu_m^2-2b_1\mu_m+c_1}.
$$
This is a quartic over a quadratic, not HJ's parabola. Two impossibility cases follow. (i) $\Sigma_{xR}=0$: no finite-variance $m(x)$ prices the assets. (ii) $K=1$: then $a_1c_1=b_1^2$ and the bound is infinite at $\mu_m=b_1/a_1$. With one state there is **always** some mean at which no function of it can be an SDF.
- **Proposition 2:** for $m=\delta u'(C_{t+1})/u'(C_t)$ depending on the consumption level as well as growth, the bound still holds if $(x,m_0)$ are elliptical conditional on $C_t$ with constant conditional mean and variance. The proof uses $\operatorname{Var}(m)\ge E[\operatorname{Var}(m\mid C_t)]$.

**Estimation.** The HJ numerator uses the Ferson–Siegel finite-sample correction, unbiased under normality:
$\hat\sigma_0^2(\mu_m)=\big(1-\tfrac{N+2}{T}\big)(\mathbf 1-\mu_m\hat\mu)'\hat\Sigma^{-1}(\mathbf 1-\mu_m\hat\mu)-\tfrac{N}{T}\mu_m^2$. The new bound is $\hat\sigma_0^2/\hat\rho^2$ (eq. 29).

**Figure 1** (25 FF portfolios, 1952–2002, variance scale). With $x=$ market excess return, the bound has a pole at $\mu_m=0.9901$ (≈1% monthly rate). Adding SMB and HML lowers it towards HJ, but over the plotted range it is still 34% to 646% above HJ.

**Equity premium / correlation puzzle.** Two assets (bill + market), postwar excess return ≈8%/yr, s.d. ≈16%/yr, $E[m]=0.99$, so HJ gives $\sigma(m)>0.5$. Since $m_0$ is linear in $R^e$, $\rho_{x,m_0}=\rho_{x,R^e}$. Cochrane's $\rho=0.2$ then gives $\sigma(m)\ge 5\times0.5=2.5$, i.e. 25× HJ in variance (eq. 39). This extends Cochrane's "correlation puzzle", there proved for linear $m$, to arbitrary nonlinear $m(x)$. Unlike the Cochrane–Hansen identity $\operatorname{Var}(m)=V_0/\rho^2_{m,m_0}$, it does not require knowing $m$. If the correlation is 30% (Ferson–Harvey find none above 30%), the variance bound is >10× HJ. For power utility $m=\delta e^{-\gamma x}$ the bound implies $\delta\ge\frac{1}{|\rho|}\sqrt{V_0/\operatorname{Var}(e^{-\gamma x})}$. At $|\rho|=0.3$ the investor must be 3.33× more patient than HJ requires.

**Figure 2** (25 FF portfolios, consumption-growth state). The largest $\hat\rho^2$ over the plotted means is 0.0078, so the variance bound is at least 128× HJ.

**Table 1: Campbell–Cochrane habit, monthly 1959/2–2002/12.** States: $x=(\Delta\ln C,\Delta\ln S)$. The surplus ratio $S$ is latent, so it is extracted with the CC square-root process:
$s_{t+1}=(1-\phi)\bar s+\phi s_t+\lambda(s_t)(\Delta c_{t+1}-g)$, with $\lambda(s)=\bar S^{-1}\sqrt{1-2(s-\bar s)}-1$ below $\bar s+\tfrac12(1-\bar S^2)$ and 0 above, and $\bar S=\sigma_c\sqrt{\gamma/(1-\phi)}$. Calibration: $\phi=0.989$ (0.87 annual); $\gamma\in[2,20]$; $g,\sigma_c$ are sample moments; $\delta$ is set so that $r_f=-\ln\delta+\gamma g-\tfrac{\gamma}{2}(1-\phi)=0.0783\%$/month (0.94% annual). All entries are **standard deviations**: $\hat\sigma_{m(x)}=\hat\sigma_0/\hat\rho$.

| $\gamma$ | $\sigma(m_{\text{CCAPM}})$ | $\sigma(m_{CC})$ | Mkt: HJ $\hat\sigma_0$ | Mkt: $\hat\rho$ | Mkt: new | FF25: HJ | FF25: $\hat\rho$ | FF25: new |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 2 | 0.0148 | 0.1358 | 0.1886 | 0.146 | 1.2931 | 0.4603 | 0.095 | 4.8279 |
| 4 | 0.0293 | 0.2072 | 0.1886 | 0.143 | 1.3182 | 0.4603 | 0.097 | 4.7664 |
| 10 | 0.0713 | 0.3563 | 0.1886 | 0.140 | 1.3456 | 0.4603 | 0.096 | 4.7880 |
| 16 | 0.1118 | 0.4819 | 0.1886 | 0.139 | 1.3557 | 0.4603 | 0.095 | 4.8510 |
| 20 | 0.1383 | 0.5638 | 0.1886 | 0.139 | 1.3590 | 0.4603 | 0.094 | 4.8941 |

What the table shows:
- Power-utility CCAPM fails HJ even at $\gamma=20$.
- At $\gamma=2$ the habit kernel is about 9.2× as volatile as the CCAPM kernel; it passes the market HJ bound for $\gamma\ge4$ and the FF25 HJ bound for $\gamma\ge16$.
- Because $\hat\rho\approx0.14$ (market) and $\approx0.095$ (FF25), the new bound is about 6–7× HJ in s.d. (≈1.3–1.36 market, 4.8–4.9 FF25), so the habit model fails it everywhere in the grid.
- Passing would require $\gamma\ge129$ (FF25).

## Robustness / caveats

- **The key assumption is $E[\varepsilon_0\mid x]=0$, not OLS orthogonality.** A linear $R^2$ near zero can come from a weak state *or* from a nonlinear $E[m_0\mid x]$. Worked counterexample (mine, not the paper's): $x\sim N(0,1)$, a single asset $R=0.9+0.1x^2$, $\mu_m=0.9$. Then $m_0=0.4+0.5x^2$ is a valid, positive SDF that is a function of $x$, yet $\operatorname{Cov}(x,m_0)=0$, so the linear $\rho=0$ would wrongly declare every $m(x)$ infeasible. Corollary 2 with $f(x)=E[m_0\mid x]=m_0$ gives the right bound, 0.5, which this $m$ attains. In practice, check residual-vs-state plots and nonlinear projections before trusting a small $\hat\rho$.
- The ellipticity justification is an approximation: Table 1 pairs log consumption and log surplus growth with gross returns. CC assume only that the two ratios are conditionally lognormal.
- **Bound depends on $\mu_m$ and on the test assets.** A different state vector gives a different bound; adding assets changes $m_0$ itself. With $K=1$ there is a mean where the bound is infinite by construction. Do not mistake that pole for a numerical failure, or present a value near it as a robust rejection.
- **Units.** Proposition 1 is in variance. Table 1 and "6–7× HJ" are standard-deviation ratios ($1/\hat\rho$); "25×", "128×" and "34–646%" are variance ratios. Mixing them over- or understates the improvement by a square.
- **No inference on the ratio.** Only the HJ numerator is bias-corrected; the paper reports no standard errors for $\hat\rho$ or the bound. My rough calculation: with $T\approx527$ months, $\hat\rho\approx0.1$ is within about two standard errors ($\approx1/\sqrt T\approx0.044$) of zero. Also, $m_0$ is formed with in-sample weights on 25 assets. So the "$\gamma\ge129$" figure is a point estimate with wide, unreported uncertainty.
- The measurement-error argument (noisy states inflate $\sigma(m)$, making HJ easier to pass, but lower $\rho$ and tighten the new bound) is an intuition, not a theorem. Noise can also break the conditional-mean assumption.
- The claim that the new bound must also beat the HJ no-arbitrage (positive-$m$) bound rests on HJ's empirical finding that the two are close, not on a proof.
- **Data inconsistency in the source:** the Figure 2 caption says *durable* consumption, 1959/2–2002/12; the text says *nondurable* per-capita Citibase consumption from February 1952. Table 1 uses 1959/2–2002/12. The habit series also needs an initial $s_0$/burn-in, which is not reported.

## Critique

- **Printed equality condition is wrong.** Proposition 1 states equality iff $m(x)=\alpha+\beta'x$. But that kernel has $\operatorname{Cov}(m,m_0)=\beta'\Sigma_{xx}\beta=\rho^2V_0\neq V_0$, so it is not a valid SDF unless $\rho^2=1$. Both Cauchy–Schwarz steps are tight only for
$$m^*(x)=\mu_m+\frac{\beta'(x-E[x])}{\rho^2_{x,m_0}},$$
which attains $V_0/\rho^2$. It is a valid SDF only if it also prices each asset individually; the aggregate covariance identity is necessary, not sufficient. The inequality itself is correct.
- The bound is only a **necessary** condition. Passing says nothing about pricing every asset, positivity, or conditional/managed-portfolio restrictions. Failing rejects the combination of states, functional class and auxiliary assumptions without saying which part failed.
- The empirical application tests one calibration of one habit model with model-extracted states. Stronger conclusions ("future models need return-correlated states") are well motivated but rest on low, imprecisely estimated correlations.
- Nice feature: the bound can be inverted for model design, e.g. to find the polynomial order in the market return that an SDF of that form needs.

## Relevance for practice

- **Factor/SDF diagnostics:** before building a macro-state pricing kernel (consumption, surplus, sentiment), compute $\hat\rho_{x,m_0}$ against the test assets. $\rho\approx0.1$ means the kernel needs ~10× HJ volatility in s.d. Return-based states (market, SMB, HML) start with $\rho$ close to 1 and pay a small penalty.
- **Macro-factor models:** a weakly return-correlated macro factor cannot explain cross-sectional premia through any nonlinear transformation, short of implausibly volatile marginal utility. That points to mimicking-portfolio or return-spanned factors.
- **Implementation checklist:** report the bound across $\mu_m$ and flag poles; state whether numbers are variances or s.d.; bias-correct the HJ numerator; bootstrap the whole ratio (estimated $m_0$ weights, generated states); test the conditional-mean assumption with nonlinear projections.
- The tool is a cheap screen that sits between HJ (too weak) and full GMM Euler tests (too specific). It is most useful as a second filter after a candidate kernel has passed HJ.
