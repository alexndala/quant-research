# A Frequency Decomposition of Approximation Errors in Stochastic Discount Factor Models

Timothy Cogley, *International Economic Review* 42(2), May 2001, pp. 473–503. [Source PDF](<../../Finance/StochasticDiscount_Cogley_2001.pdf>). The 32-page supplied file includes the archive cover and the complete article, figures, data appendix, and references. This note uses journal page numbers.

## Why this matters

A consumption-based pricing model can fail at quarterly frequencies yet still be useful for business-cycle or long-run welfare analysis. That defense requires evidence about where the failure occurs. Cogley develops a frequency-domain extension of the Hansen-Jagannathan approximation-error bound: the smallest correction needed to make a candidate discount factor match observable pricing restrictions is decomposed by frequency.

The innovation is the diagnostic, not a new preference model. It combines minimum-variance SDF corrections with martingale restrictions on innovations, which impose a cross-spectral constraint at every frequency. The application compares power utility, a restricted recursive-utility specification, external habit, and internal habit on the same postwar data and common steady-state risk-aversion scale.

The main finding is conditional. At steady-state relative risk aversion below five, errors explain at least 95% of the required covariance at every frequency band. At high risk aversion, some models fit low frequencies substantially better while continuing to fail at high frequencies. Simply appealing to small transitory frictions does not explain away the low-frequency failure of low-risk-aversion calibrations.

## Observable restrictions and the innovation premium

Let $R_{j,t+1}$ be an asset's gross nominal return and $\Delta_{t+1}$ a nominal SDF. In frictionless markets,

$
E_t[\Delta_{t+1}R_{j,t+1}]=1.
$

For the nominally riskless return $R_{f,t+1}$ known at $t$, the bill price is $B_{f,t}=1/R_{f,t+1}$ and $E_t\Delta_{t+1}=B_{f,t}$. This observable conditional mean is why the analysis uses nominal discount factors rather than real ones. A real SDF $m_{t+1}$ converts to nominal units as $\Delta_{t+1}=m_{t+1}P_t/P_{t+1}$.

Write the stock excess return as $R_{x,t+1}=R_{s,t+1}-R_{f,t+1}$. Its pricing condition yields

$
E[R_x]=-\frac{\operatorname{Cov}(\Delta,R_x)}{E[B_f]}.
$

The covariance separates exactly into predictable and innovation components:

$
\operatorname{Cov}(\Delta_{t+1},R_{x,t+1})=
\operatorname{Cov}(B_{f,t},E_tR_{x,t+1})+
\operatorname{Cov}(\varepsilon_{\Delta,t+1},\varepsilon_{x,t+1}),
$

where $\varepsilon_{\Delta,t+1}=\Delta_{t+1}-B_{f,t}$ and $\varepsilon_{x,t+1}=R_{x,t+1}-E_tR_{x,t+1}$. The first term equals $\operatorname{Cov}(B_{f,t},R_{x,t+1})$, since return innovations are orthogonal to information at $t$.

Both terms can therefore be identified without observing the market SDF: infer the total covariance from the equity premium and mean bill price, estimate the predictable term directly, and take the residual. Table 1 reports annualized covariance values of −0.0722 total, 0.0004 predictable, and −0.0726 innovation. The predictable correction is only four basis points per year. The frequency analysis subsequently targets the innovation premium, approximately the ordinary equity premium in these data. This is an empirically supported approximation, not an identity setting predictable excess returns to zero.

The Cauchy-Schwarz lower bound applies to SDF innovations too:

$
\sigma_{\varepsilon_\Delta}\geq
\frac{|\operatorname{Cov}(\varepsilon_\Delta,\varepsilon_x)|}{\sigma_{\varepsilon_x}}
\geq
\frac{|\operatorname{Cov}(\varepsilon_\Delta,\varepsilon_x)|}{\sigma_{R_x}}.
$

The reported lower bounds on standard deviations are 0.233 for innovations and 0.230 for the unconditional SDF, not variances of those sizes. Units and quarterly versus annual transformations must be kept consistent when reproducing these quantities. The annualized summary numbers should not simply be substituted as though they were raw quarterly observations.

An unconditional mean premium is not intrinsically a zero-frequency phenomenon. It is determined by an unconditional covariance, and that covariance integrates comovements across the entire frequency domain. This distinction motivates examining the spectrum rather than identifying a long-run mean with exclusively long-run risk.

## Minimum correction in the time domain

Let $M_t$ be a model SDF and $u_t$ its error, so that $M_t-u_t$ is a fitted discount factor. The risk-free condition fixes the error's mean:

$
E[u_t]=E[M_t]-E[B_{f,t-1}].
$

For a vector $R_{x,t}$ of excess returns, the excess-return conditions imply

$
V_{uR}\equiv\operatorname{Cov}(u_t,R_{x,t})=
E[B_f]E[R_x']+\operatorname{Cov}(M_t,R_{x,t}).
$

Minimize $\operatorname{Var}(u)$ subject to this covariance and a positive semidefinite joint covariance matrix. If $V_{RR}=\operatorname{Var}(R_x)$ is nonsingular, the solution is

$
u_t-Eu=V_{uR}V_{RR}^{-1}(R_{x,t}-ER_x),\qquad
\operatorname{Var}(u)=V_{uR}V_{RR}^{-1}V_{uR}'.
$

The Schur complement proves the bound: the residual variance after projecting $u$ on returns must be nonnegative. The minimum sets that residual variance to zero. Adding correction variation orthogonal to all test returns would increase error without improving pricing. Adding nonredundant test assets weakly raises the minimum because it adds covariance restrictions.

This is a minimum required correction for the chosen restrictions, not recovery of the actual unique economic SDF. Completeness is not needed for the empirical bound. The optimization also does not impose statewise positivity of the corrected process or every possible conditional Euler restriction. Meeting these moments is weaker than constructing a fully valid equilibrium pricing kernel.

## Frequency-domain construction

For covariance-stationary processes, use the convention

$
g_{ab}(\omega)=\frac{1}{2\pi}\sum_{k=-\infty}^{\infty}\operatorname{Cov}(a_t,b_{t-k})e^{-i\omega k},\qquad
\operatorname{Var}(u)=\int_{-\pi}^{\pi}g_{uu}(\omega)\,d\omega.
$

True innovations are martingale differences. Their cross-covariance vanishes at every nonzero lead and lag, so their cross-spectrum is constant:

$
g_{\varepsilon_x,\varepsilon_\Delta}(\omega)=V_{x\Delta}/(2\pi),\qquad
V_{x\Delta}=\operatorname{Cov}(\varepsilon_x,\varepsilon_\Delta).
$

Substituting $\varepsilon_{\Delta,t}=M_t-B_{f,t-1}-u_t$ gives the central restriction, equation (3.10):

$
g_{\varepsilon_x,u}(\omega)=g_{\varepsilon_x,M-B_f}(\omega)-V_{x\Delta}/(2\pi).
$

Unlike a restriction on the integrated covariance alone, this fixes the correction's cross-spectrum at every frequency. It is the substantive additional structure enabling the decomposition. Merely splitting an unconditional Hansen-Jagannathan distance into arbitrary bands would not produce this result.

At each frequency minimize $g_{uu}(\omega)$ subject to this cross-spectrum and positive semidefiniteness of the joint spectral matrix. The spectral Schur complement gives

$
g_{uu}^{\min}(\omega)=g_{u,\varepsilon_x}(\omega)
 g_{\varepsilon_x,\varepsilon_x}(\omega)^{-1}
 g_{\varepsilon_x,u}(\omega).
$

For the single stock excess return used empirically, this reduces to equation (3.13):

$
g_{uu}^{\min}(\omega)=
\frac{|g_{M-B_f,\varepsilon_x}(\omega)-V_{\Delta x}/(2\pi)|^2}
{g_{\varepsilon_x\varepsilon_x}(\omega)}.
$

The modulus is essential because cross-spectra can be complex. At the minimum, error and return innovations have unit coherence, though their frequency-dependent phase need not be zero. The correction's spectral increment is

$
dZ_u(\omega)=
\frac{g_{M-B_f,\varepsilon_x}(\omega)-V_{\Delta x}/(2\pi)}
{g_{\varepsilon_x\varepsilon_x}(\omega)}dZ_{\varepsilon_x}(\omega).
$

An inverse Fourier transform recovers error realizations; integrating the minimized spectrum recovers the variance. The frequency-by-frequency optimization is separable because distinct Cramer spectral increments are orthogonal. This is an ex post diagnostic and may imply a two-sided filter; it is not automatically a causal forecasting or trading rule.

## Measures of fit

For a symmetric frequency band $B$, equation (3.14) defines

$
V(B)=\frac{\int_Bg_{uu}(\omega)\,d\omega}
{\int_Bg_{M-u,M-u}(\omega)\,d\omega}.
$

Equation (3.15) defines

$
C(B)=-\frac{\int_Bg_{u,\varepsilon_x}(\omega)\,d\omega}
{\int_Bg_{\varepsilon_\Delta,\varepsilon_x}(\omega)\,d\omega}.
$

Small values mean little correction is needed relative to fitted volatility or required pricing covariance; values near one mean that the correction provides nearly everything. These are motivated by residual-share diagnostics but are not ordinary regression $R^2$ statistics with a guaranteed zero-to-one range. In particular, $C(B)>1$ occurs when the original model covaries with returns in the wrong direction and the correction must undo that covariance as well as supply the required one.

The bands are periods of at least two years, one to two years, and at most one year. With quarterly observations, corresponding positive-frequency cutoffs are $\pi/4$ and $\pi/2$ radians per quarter. Mirror negative frequencies must be included consistently. The figures plot quarters per cycle, a reciprocal frequency axis: long cycles lie toward the low-frequency end.

## Four model SDFs and calibration

All candidates represent infinitely lived agents in frictionless markets. Let $C_t$ be real per capita consumption and $\beta=1.03^{-0.25}$ the quarterly subjective discount factor.

**Power utility.** The nominal SDF is $M_{t+1}=\beta(C_{t+1}/C_t)^{-\alpha}P_t/P_{t+1}$. Relative risk aversion and inverse intertemporal elasticity both equal $\alpha$, varied from one to forty.

**Generalized recursive utility.** The application uses the constant-expected-consumption-growth simplification, under which the SDF is the same consumption-growth power multiplied by a different constant $\beta^*$. In the paper's notation,

$
\beta^*=\beta\left[E(C_{t+1}/C_t)^{1-\alpha}\right]^{(\alpha-\rho)/(1-\alpha)}.
$

Here $\alpha$ controls risk aversion and $\rho$ controls intertemporal substitution; the limiting case needs appropriate continuous interpretation. The latter parameter is chosen to match the average bill price subject to $\rho>0$. The constraint binds and $\rho=0.001$ is used. This is a restricted implementation of Epstein-Zin utility, not a test of every recursive-utility economy.

Constant expected consumption growth is statistically rejected: its first-order autocorrelation is 0.193 with standard error 0.073; a bivariate forecasting VAR gives joint predictability $p=0.017$. Yet the regression $R^2$ is only 0.10, adjusted $R^2$ 0.06, and consumption growth correlates 0.948 with innovations in its Beveridge-Nelson trend. These numbers motivate an approximation, not an exact assumption satisfied by the data.

**Campbell-Cochrane external habit.** Let $S_t=(C_t-X_t)/C_t$ and $s_t=\log S_t$. Then

$
M_{t+1}=\beta(S_{t+1}/S_t)^{-\alpha}(C_{t+1}/C_t)^{-\alpha}P_t/P_{t+1},
$

with log-surplus law

$
s_{t+1}=(1-\phi)\bar s+\phi s_t+\lambda(s_t)(\Delta\log C_{t+1}-\mu_c).
$

The benchmark sensitivity is $\lambda(s)=S_0^{-1}\sqrt{1-2(s-\bar s)}-1$ for $s\leq s_{\max}$ and zero otherwise, with $s_{\max}=\bar s+(1-S_0^2)/2$. Set $\alpha=1$ and vary $\phi$ over $[0.95,1)$, producing steady-state risk aversion $\alpha/S_0$ from approximately 1.5 to forty. A version allowing a varying real risk-free rate gives similar results. The article does not supply a complete implementation grid, initialization protocol, and all numerical surplus calibrations; those must be recovered from the referenced specification or documented separately.

**Boldrin-Christiano-Fisher internal habit.** Habit follows $X_t=hX_{t-1}+bC_{t-1}$, with $b=0.4$ and $h$ chosen so the steady-state surplus ratio is 0.4. Current consumption changes future habit, so marginal utility includes the discounted future effect:

$
MU_t=(C_t-X_t)^{-\alpha}-(b/h)E_t\sum_{j=1}^{\infty}(\beta h)^j(C_{t+j}-X_{t+j})^{-\alpha}.
$

Define

$
H_t=1-(b/h)\sum_{j=1}^{\infty}(\beta h)^j
(S_{t+j}/S_t)^{-\alpha}(C_{t+j}/C_t)^{-\alpha}.
$

The external-habit SDF expression is then multiplied by $E_{t+1}H_{t+1}/E_tH_t$. Cogley estimates these conditional expectations by projecting $H_t$ on the return-forecasting information set. The required infinite-sum truncation and endpoint treatment are not specified completely. Curvature ranges from one to thirty, yielding steady-state risk aversion a little above one to about forty. Parameterizations producing negative SDF realizations are excluded. Comparing models at equal curvature would therefore be misleading; the figures compare equal steady-state relative risk aversion.

## Empirical implementation

The common sample is quarterly 1948–1994. Consumption is seasonally adjusted real expenditure on nondurables and services divided by civilian noninstitutional population aged sixteen and older. Population is constructed by flow-averaging monthly observations. The implicit consumption deflator is nominal divided by real nondurable-and-services expenditure.

Stock returns are CRSP value-weighted NYSE returns with and without dividends. The appendix explicitly says monthly returns are summed to obtain quarterly returns, and their difference measures the dividend yield. A literal replication must preserve that convention; silently replacing it with compounded gross returns changes the experiment. Bond yields are the McCulloch-Kwan series, point-sampled at the beginning of each quarter, with three-month yields for the risk-free rate and six-month and ten-year yields for predictors. The series are extended from 1991 through 1994 using FAME observations.

Return innovations are residuals from a single quarterly excess-return forecasting equation adapted from Campbell-Ammer. Predictors include lagged excess returns, the dividend-price ratio, ex post real rates, the one- versus two-period bill spread, changes in short nominal rates, and the short rate relative to its one-year moving average. There is one quarterly lag. The regression is estimated over the sample, not presented as a recursive out-of-sample forecast. Adding consumption growth or surplus ratios did not improve the one-quarter projection materially.

For each model and parameter setting, construct $M_t$, subtract the lagged bill price, estimate its cross-spectrum with return innovations by Bartlett-window smoothing of the cross-periodogram, substitute the observable constant innovation covariance into the target cross-spectrum, and compute the minimized spectrum and band statistics. The article does not report the Bartlett bandwidth or a full finite-sample spectral implementation, so exact numerical reproduction requires further choices. Finite-sample regression residuals also only approximate innovations relative to the full information set; the population martingale argument should not be mistaken for an exact empirical fact about every omitted predictor.

## Findings and limitations

Across all frequencies, minimum-correction standard deviations are at least about 0.24, approximately three times quarterly excess-return volatility (Figure 4.2). Error-return correlations remain close to one. At low risk aversion, both covariance and volatility correction shares are close to one. Even near risk aversion forty, the all-frequency volatility share remains above one-half.

At risk aversion below five, covariance correction shares exceed 95% in all three bands. There is essentially no low-frequency refuge for these calibrations. At high frequencies, covariance errors stay near 100% for power and recursive utility and exceed 100% for habit models because the uncorrected covariance has the wrong sign.

The low-frequency results differ. For external habit and recursive utility, the covariance correction share falls to roughly 75% at steady-state risk aversion twenty and roughly 50% at forty. Their low-frequency volatility correction share is about one-half at twenty and approximately 15–25% at forty (Figures 4.3–4.4). High-frequency volatility shares remain around 80% even at forty. These are approximate graphical and textual estimates, not precise parameter estimates with reported confidence intervals.

Figures 4.5–4.6 separate absolute and relative error. Increasing risk aversion lowers absolute error at low frequencies but can raise it at high frequencies, especially under habit. Normalized errors may nevertheless fall at high frequencies because total fitted-SDF variance rises faster. Better relative fit must not be reported as a reduction in absolute error everywhere.

No sampling uncertainty bands, held-out model evaluation, trading strategy, or transaction-cost analysis are supplied. The main economic interpretation is a diagnostic rejection of a narrow repair: small frictions that chiefly distort high frequencies are unlikely by themselves to rescue low-risk-aversion consumption models whose failures span the entire spectrum. The evidence does not rule out every friction, heterogeneous-agent mechanism, data revision, or richer preference model. For macroeconomic use, it supports distinguishing a model's ability to reproduce slow risk covariation from its unconditional pricing performance, while requiring explicit disclosure of the high risk aversion that generates the better fit.
