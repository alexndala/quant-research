# Shape Invariant Modeling of Pricing Kernels and Risk Aversion

Maria Grith, Wolfgang Härdle, and Juhyun Park, *Journal of Financial Econometrics* 11(2), 2013, pp. 370–399; advance access November 18, 2012; DOI 10.1093/jjfinec/nbs019. [Source PDF](<../../Finance/StochasticDiscount_Grith_2013.pdf>). The thirty-page article contains the full estimation description, simulation designs, and DAX application. Printed page references are PDF page plus 369.

## Why this matters

Empirical pricing-kernel curves often have similar bumps but different peak locations, widths, and heights. Averaging them without alignment can blur those features, while ordinary linear factor decompositions can require many components to describe a simple horizontal shift. The paper uses a shape invariant model to summarize nonlinear curve variation with four parameters and a shared nonparametric reference shape.

Its contribution is statistical organization of estimated density ratios, together with corresponding kernel-slope and integrated-utility summaries. It does not provide an economic resolution of the pricing-kernel puzzle. The authors explicitly say their goal is to characterize the phenomenon and acknowledge that rigorous inference for their complete two-stage estimator remains outside the paper.

The method can be reconstructed as density estimation followed by curve registration. Economic interpretation requires additional assumptions: the physical density must describe investors’ relevant conditional beliefs, the state variable must correspond appropriately to wealth, and a representative-agent marginal-utility interpretation must be justified. An increasing estimated density ratio is not by itself proof that identifiable real investors became risk-loving.

## Pricing kernel, density scale, and risk-aversion interpretation

Let $p(u)$ be a physical density and $q(u)$ a risk-neutral density of the same terminal state and horizon. The source defines $K(u)=q(u)/p(u)$. The discounted stochastic discount factor for pricing a payoff is proportional to $e^{-r\tau}K$ under a deterministic rate; that state-independent factor does not change its log derivative.

With the relevant representative-agent interpretation and wealth coordinate $u$, absolute risk aversion is

$
A(u)=-\frac{d\log K(u)}{du}=\frac{p'(u)}{p(u)}-\frac{q'(u)}{q(u)}.
$

The density ratio is invariant under a common invertible coordinate transformation because Jacobians cancel. Its derivative is not invariant. The empirical plots use $z=1+\log(S_T/S_t)$, called a one-month continuously compounded return scale. This is neither gross simple return nor terminal wealth. A kernel log slope in $z$ units must be converted by the chain rule before being called absolute risk aversion per unit of terminal wealth; for $W=S_te^{z-1}$ the wealth derivative includes a factor $1/W$.

Sign changes survive an increasing coordinate transformation, but magnitudes and utility integration depend on the coordinate. Integrating a kernel with respect to return units produces a return-coordinate utility-like function. It is not automatically the same cardinal wealth-utility function obtained by integrating marginal utility with respect to wealth.

The initial ratio compares an option-implied conditional density with a density estimated from past returns. Conditional-versus-historical-distribution misspecification can itself affect the ratio’s shape. The paper reviews this economic ambiguity rather than claiming the statistical procedure identifies a unique preference mechanism.

## The four-parameter shared-shape model

For date or curve $t$, write

$
K_t(u)=\theta_{t1}g\left(\frac{u-\theta_{t3}}{\theta_{t2}}\right)+\theta_{t4},\qquad\theta_{t1}>0,\quad\theta_{t2}>0.
$

$g$ is an unknown reference curve. Parameter $\theta_1$ controls vertical scale, $\theta_2$ horizontal scale, $\theta_3$ horizontal location, and $\theta_4$ vertical offset. If the reference peak is at $u_0$, the curve peak is at $\theta_{t2}u_0+\theta_{t3}$. Positive $\theta_3$ shifts the curve right under this formula; the prose on p. 380 saying left has the sign reversed.

A larger horizontal scale widens the bump. A larger positive vertical scale makes its amplitude more pronounced, while a vertical offset changes the denominator of its log slope. The family cannot represent arbitrary changes in number of peaks, asymmetric warping, or qualitatively different tail shapes. It should be checked against landmarks and residual curves rather than imposed whenever several estimates look vaguely similar.

Location and scale normalization are necessary because transformations can be transferred between $g$ and every parameter vector. The main normalization sets across-curve means of $\theta_1$ and $\theta_2$ to one and means of $\theta_3$ and $\theta_4$ to zero. Alternatively, the source allows fixing the first curve as reference with $(1,1,0,0)$.

Normalization alone does not solve every identifiability problem. For a pure power shape $g(u)=u^{-\gamma}$, the product $\theta_1\theta_2^\gamma$ determines amplitude, so vertical and horizontal scales cannot be separately identified without further restrictions. Peaks and inflection points help distinguish location and width for the empirical bumpy curves. The reference curve’s ARA is also not the pointwise average of each curve’s ARA because log differentiation is nonlinear and registration changes the horizontal coordinate.

The fitted family is statistical. Unrestricted vertical offsets can make a fitted kernel negative, and the normalization across curves does not enforce $\int K_tp_t=1$. A production implementation must check positivity and density-ratio normalization if it intends to interpret the fit as a valid risk-neutral/physical density ratio. The source does not describe a full constrained-arbitrage projection of every fitted SIM curve.

## Derived kernel slopes and integrated functions

Set $v=(u-\theta_{t3})/\theta_{t2}$. Direct differentiation gives

$
A_t(u)=-\frac{(\theta_{t1}/\theta_{t2})g'(v)}{\theta_{t1}g(v)+\theta_{t4}}.
$

For positive kernel values, an increasing portion of $g$ gives negative kernel-based ARA. If $\theta_4=0$, $\theta_1$ cancels from the ratio. Pure amplitude variation therefore does not change the risk-aversion curve in that special case, even though the pricing-kernel curve looks taller. Vertical translation, in contrast, changes the denominator and can change log-slope magnitudes.

Let $G(v)=\int_0^vg(x)dx$. Up to the positive scaling and additive constant that accompany utility interpretation, the integrated curve is

$
U_t(u)=\theta_{t1}\theta_{t2}\left[G\left(\frac{u-\theta_{t3}}{\theta_{t2}}\right)-G\left(\frac{-\theta_{t3}}{\theta_{t2}}\right)\right]+\theta_{t4}u.
$

The vertical offset adds a linear term; the resulting utility family is not simply an affine registration of one common utility curve. For the power example with $\theta_2=1$, $A_t(u)=\gamma[(u-\theta_3)+(\theta_4/\theta_1)(u-\theta_3)^{\gamma+1}]^{-1}$ where the kernel is positive and the domain is valid.

These formulas permit reconstruction of the displayed comparative statics. They do not remove the wealth-versus-return coordinate qualification or establish an admissible representative-agent equilibrium for every parameter vector.

## First-stage physical-density estimation

At observation date $t$ and target horizon $\tau$, form historical log returns $r_k=\log(S_{t-k+1}/S_{t-\tau-k+1})$ over a chosen backward window. The source also maps them to hypothetical future levels $S_t\exp(r_k)$, but physical and risk-neutral densities are ultimately compared on the same log-return scale.

Use kernel density estimation,

$
\hat p_{h_p}(r)=\frac{1}{Jh_p}\sum_{k=1}^J\mathcal K\left(\frac{r_k-r}{h_p}\right).
$

The empirical analysis varies overlapping versus nonoverlapping historical horizon returns, two-, four-, and six-year windows, and empirical versus imposed equity-premium centering. The fixed-premium variant recenters at the date’s risk-free rate plus 8% per year, adjusted to the horizon. These choices produce twelve series of initial kernels. A historical-density window assumes local stability and is not a fitted dynamic conditional-return model.

A quartic kernel is used. Likelihood leave-one-out cross-validation is considered for $h_p$, but the authors find systematic oversmoothing and choose a smaller bandwidth, $h_p=0.05$, close to the maximum of individual optima under their common-bandwidth procedure. The manual adjustment should be retained in replication; it is not a wholly automatic CV-selected result.

The PDF does not list every selected option date, exact historical-return sampling endpoints, treatment of holidays, or complete numerical grid. These details matter especially for nonoverlapping samples, which are much smaller than overlapping daily-horizon samples.

## First-stage option-implied density

For European calls with strike $X$, horizon $\tau$, and deterministic rate $r$, Breeden–Litzenberger gives

$
q_S(X)=e^{r\tau}\frac{\partial^2C}{\partial X^2}.
$

The paper does not numerically differentiate noisy transaction prices directly. It models implied volatility $\sigma(m)$ as a smooth function of moneyness $m=X/F$, where $F=S_te^{(r-\delta)\tau}$. With normalized call $c(m)=e^{r\tau}C/F$, $q_S(X)=c''(m)/F$.

At each moneyness point fit a local cubic polynomial to implied volatilities using weighted least squares. The fitted polynomial coefficients give $\hat\sigma=\hat\beta_0$, $\hat\sigma'=\hat\beta_1$, and $\hat\sigma''=2\hat\beta_2$. These feed the derivatives of $c(m)=\Phi(d_1)-m\Phi(d_2)$, with $d_1=-\log(m)/(\sigma\sqrt\tau)+\sigma\sqrt\tau/2$ and $d_2=d_1-\sigma\sqrt\tau$.

For example, a compact implementation of the source’s chain-rule expression is

$
c''(m)=\phi(d_1)\{d_1''-d_1(d_1')^2\}-2\phi(d_2)d_2'+m\phi(d_2)\{d_2(d_2')^2-d_2''\}.
$

Here derivatives include the fitted volatility smile’s slope and curvature. Holding volatility constant while differentiating would recover a different, Black–Scholes density and discard the shape information being studied. Analytical or automatic differentiation can be checked against the printed formulas and finite differences on a smooth synthetic smile.

Transform the terminal-level density to log returns using $q_r(r)=q_S(S_te^r)S_te^r$, then compare with $\hat p(r)$. The shared shift from $r$ to $z=1+r$ has unit Jacobian. Build $\hat K=\hat q/\hat p$ only on a region with sufficient physical-density support; small denominators can magnify estimation error.

For the DAX data, implied underlying prices are reconstructed from futures closest in time to option trades, with dividend and tax adjustments referred to Fengler. The date’s median reconstructed underlying is used, strikes are adjusted to preserve relative moneyness, and call observations are checked against the displayed no-arbitrage price bounds. Rates are linearly interpolated from EURIBOR.

The source says it uses at-the-money and out-of-the-money calls and in-the-money puts to compute implied volatilities. That is the printed selection, even though a reader might expect a different put convention. Put-to-call conversion details, quote synchronization tolerances, volume filters, per-date sample counts, and a complete convexity/positive-density enforcement rule are not supplied.

Smile bandwidth sensitivity considers 0.05, 0.10, 0.15, and 0.20. A derivative-aware local-cubic CV criterion yields common $h_q=0.20$. Figure 5 shows derivatives more sensitive than implied-volatility levels, while the resulting densities are comparatively stable over this range. This is graphical sensitivity evidence, not a uniform statistical guarantee.

## Registration and estimation algorithm

The aligned representation is $K_t(\theta_{t2}u+\theta_{t3})=\theta_{t1}g(u)+\theta_{t4}$. Given initial curves, minimize for each $t$

$
\sum_j\left[\hat K_t(\theta_{t2}u_j+\theta_{t3})-\theta_{t1}\hat g(u_j)-\theta_{t4}\right]^2w(u_j),
$

with positive scale parameters and a common interior overlap domain. The weight excludes boundary regions where transformed curves do not share reliable support. Actual interval endpoints and numerical quadrature choices are not tabulated.

Initialization identifies a peak and a nearby inflection point using zero crossings of first and second finite differences with linear interpolation. If reference landmarks are $a_0,b_0$ and curve landmarks $a_t,b_t$, the affine relation gives $\theta_{t2}=(b_t-a_t)/(b_0-a_0)$ and $\theta_{t3}=a_t-\theta_{t2}a_0$. This is the executable form of Eq. (6). Conditional on location, scale, and reference shape, estimate vertical amplitude and offset by linear regression. These values initialize any further nonlinear optimization.

The stated iterative scheme alternates parameter fitting, normalization, and updating $g$ by the average aligned curves. The authors report that three or four iterations often suffice and sometimes good landmarks make further iteration unnecessary. They omit an additional curve-updating step used in the cited direct-observation algorithm because the pricing kernels are indirect first-stage estimates.

There is a consequential printed normalization error: the algorithm divides scale parameters by their sum, while the identifying condition requires their mean to be one. Dividing by the sum instead makes their mean $1/T$. More generally, changing the parameter coordinate system must transform the reference function consistently so fitted curves are preserved; independently recentering parameters without checking the implied curve is unsafe. An implementation should enforce the declared identifying constraints and verify reconstruction, or use the explicitly allowed fixed-reference normalization. The PDF does not provide code resolving this discrepancy.

The optimization tolerances, parameter bounds beyond positive scales, interpolation scheme between density grid points, convergence criterion, and exact landmark-selection rule when several extrema exist are absent. These are legitimate implementation choices to report, not source-specified constants.

## Simulation design and results

Each simulated dataset has fifty curves evaluated at fifty random-uniform grid points. The reference curve is the ratio of a mixture $0.3\,Gamma(0.2,1)+0.7\,N(0.91,0.3^2)$ to a $Gamma(0.8,1)$ density. The text does not fully specify the grid interval, boundary treatment, or number of Monte Carlo datasets, so the experiment is not uniquely reproducible from parameters alone.

Vertical and horizontal scales are lognormal with mean one and SD 0.33 and 0.28. Horizontal and vertical shifts are normal with mean zero and SD 0.27 and 0.35. Those are distributional means/SDs, not lognormal log-parameters. If independent parameter draws are used, that is a reconstruction choice; joint-dependence specifications are not fully laid out.

Four error designs are considered: IID Gaussian errors; AR(1) errors across ordered moneyness grid points; date-varying log-volatility; and both grid correlation and time-varying log-volatility. The latter two introduce dependent volatility, not automatically nonzero serial covariance of signed errors. Table 2 supplies three error-intensity parameter sets:

| Design | Low | Middle | High |
|---|---|---|---|
| IID error SD | 0.02 | 0.05 | 0.10 |
| Grid AR coefficient | 0.75 | 0.75 | 0.75 |
| Grid innovation SD | 0.02 | 0.03 | 0.09 |
| Time log-volatility $(\alpha,\beta,\sigma_v)$ | (−3.69, 0.75, 0.01) | (−2.99, 0.52, 0.02) | (−2.30, 0.53, 0.02) |
| Combined $(\alpha,\beta,\phi,\sigma_v)$ | (−2.41, 0.45, 0.75, 0.10) | (−1.89, 0.40, 0.45, 0.25) | (−1.39, 0.42, 0.45, 0.25) |

Log volatility follows $\log\sigma_t=\alpha+\beta\log\sigma_{t-1}+v_t$; in the combined design it governs the innovation SD of the grid AR process. Initial-volatility states and burn-in are not reported.

Three common smoothing choices use the maximum of standardized individual CV-optimal bandwidths, their average, or the minimizer of total CV. Each individual bandwidth is standardized by the empirical SD of its grid coordinates and later rescaled. The source calls these $h_1,h_2,h_3$.

For the middle error setting, Table 3’s curve MSEs multiplied by 10,000 are 1.2, 1.6, 1.5, and 1.5 for $h_1$ across the four error cases, versus 3.5, 2.0, 4.2, and 3.6 for separately smoothed nonparametric curves. Thus pooling and registration improve this simulated curve-fit metric. For $h_1$, parameter MSEs times 10,000 range from 31 to 84 across parameters/cases. These are parameter-scale-dependent errors, not directly comparable economic welfare measures.

The paper reports some deterioration for high error in the combined design but does not tabulate those results. It also says $h_1$ gives the best fit overall, although individual curve-MSE entries for $h_2$ or $h_3$ can be slightly lower. The simulation primarily tests the second-stage registration conditional on supplied curves; it does not reproduce all option-price, physical-density, and market-microstructure uncertainty in the empirical pipeline.

## Inference qualifications that matter for implementation

The authors discuss asymptotic normality from direct-observation shape-model literature, then explicitly state that rigorous comparable results for their ratio of separately smoothed density estimators remain unresolved. Smooth estimated grid values are not independent direct measurements of a true kernel; overlapping historical returns, common option smoothing, and estimation of $g$ induce dependence.

Several displayed rate and covariance arguments should not be copied as ready-made standard errors. Equating the quoted rates $N^{-2/9}$ for a second-derivative estimate and $n^{-2/5}$ for a density estimate with $N=nM$ gives $M\asymp n^{4/5}$, whereas p. 388 prints $n^{39/15}$. That arithmetic does not follow from the preceding rates. Whether option-density error dominates depends on relative sample sizes, smoothness, dependence, and bandwidths, not only on having more intraday option observations than daily returns.

The NLS covariance formula also uses an inverse average Jacobian cross-product multiplied by average squared residual without the usual explicit $1/n$ scaling for the parameter estimator. A scaling convention or correction is needed before using it for confidence bands. The paper mentions a sandwich adjustment for dependence but does not publish a complete two-stage variance estimator. Pointwise 95% bands in Figure 7 should therefore not be upgraded into a simultaneous confidence statement that all curves or risk-aversion regions have been identified with 95% coverage.

A full reconstruction should bootstrap or otherwise propagate both density-estimation stages and registration uncertainty under a declared dependence scheme, but such a procedure would be an extension requiring its own validation. It is not an algorithm demonstrated in this source.

## DAX application and economic correlations

The empirical application uses EUREX European DAX options on thirty-seven selected dates spanning June 2003–June 2006, with approximately one-month maturity. The source calls this “31 working days/23 trading days,” an internally awkward calendar description; the exact maturity convention should be checked from the options data. Thirty-seven dates do not constitute a daily thirty-seven-month panel of independent option curves.

Across twelve physical-density specifications, the estimated common curves show a bump, a negative kernel-based ARA region where the kernel rises, and a locally convex integrated curve. Figures 6–7 display four variants: overlapping and nonoverlapping two-year returns plus nonoverlapping four- and six-year returns with varying equity premium. Parameter magnitudes differ more than directions over time. These graphical robustness checks do not establish a unique economic explanation for nonmonotonicity.

For macro comparisons the curves are additionally standardized by their peak locations to separate width and amplitude from location effects. The analysis uses first differences of estimated parameters and economic variables. The text says unit-root tests failed to reject stationarity and then motivates differencing; that wording is inconsistent with the usual unit-root-null logic, and the actual tests and statistics are not reported.

Economic series are a German three-to-five-year corporate-minus-five-year-government credit spread, a thirty-year-government-minus-three-month-interbank yield slope, the three-month interbank rate, and the DAX performance index. The DAX is described as a consumption proxy, but is an asset-price index rather than measured consumption. With only thirty-seven observations, the authors explicitly decline structural simultaneous modeling.

Table 4 reports first-difference correlations: amplitude $\theta_1$ with DAX 0.38, vertical offset $\theta_4$ with DAX 0.62, offset with credit spread −0.37, horizontal scale $\theta_2$ with yield slope −0.39, and horizontal shift $\theta_3$ with yield slope −0.28. Their significance markers mean 5%, 1%, 5%, 5%, and 10%, respectively; the table unusually assigns one star to 1%, two to 5%, and three to 10%. No significant short-rate relationships are reported.

The prose also describes a negative $\theta_1$–credit-spread relation as significant, but Table 4’s −0.25 has no star. The more clearly supported spread association is with $\theta_4$. Parameter correlations include $\theta_1$–$\theta_2$ 0.55 and $\theta_1$–$\theta_4$ 0.78, emphasizing that registered shape components are not empirically independent.

The authors interpret the pattern as local risk-loving behavior being procyclical. Given the small sample, generated regressors, multiple correlations, endogenous asset prices, and uncertain preference identification, that is an exploratory interpretation rather than a causal business-cycle result. No predictive portfolio, out-of-sample risk forecast, or option-trading return is tested.

## Reimplementation boundary

The paper supplies a useful architecture: estimate same-horizon physical and risk-neutral densities, compare them on a common coordinate, identify reliable landmarks, fit a positive-scale affine curve family, normalize consistently, and derive log-slope and integrated summaries. Reproduction still requires the original date/contract sample, futures adjustment details, full density grids, support and positivity treatment, corrected normalization, numerical optimizer settings, and a defensible uncertainty calculation.

The strongest practical takeaway is to compare curve shapes after separating movement of a feature from change in its height or width. The strongest limitation is equally concrete: fitted density ratios and their derivatives are generated statistical objects. Their apparent common bump and macro correlations do not, without additional modeling and inference, identify a unique marginal-utility function or solve the pricing-kernel puzzle.
