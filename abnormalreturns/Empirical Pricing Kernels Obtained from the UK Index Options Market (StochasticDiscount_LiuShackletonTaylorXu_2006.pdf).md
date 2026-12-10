# Empirical Pricing Kernels Obtained from the UK Index Options Market

Xiaoquan Liu, Mark B. Shackleton, Stephen J. Taylor, and Xinzhong Xu. Working paper dated October 16, 2006, Lancaster University Management School 2006/049. Source: [StochasticDiscount_LiuShackletonTaylorXu_2006.pdf](<../../Finance/StochasticDiscount_LiuShackletonTaylorXu_2006.pdf>), 17 pages. All pages, equations, the option-count table, and both figures were read; density formulas and exhibits were verified visually. Printed manuscript page equals PDF page minus two. This note concerns the supplied working-paper version, not an inferred later publication.

## Why this matters

Index options encode state prices, while the historical index process supplies an estimated probability distribution of future states. Their ratio can reveal which terminal outcomes receive particularly high valuation weight. A downward-sloping kernel is compatible with a risk-averse representative investor when terminal index level adequately represents the investor's wealth state; a locally increasing kernel is harder to interpret that way.

The paper's contribution is to compare three option-implied density estimators against the same rolling physical-density model for the U.K., and then average the resulting kernel estimates across 126 expiries. It reports a broadly decreasing profile, with a nearly flat central region, rather than the pronounced U.S. hump documented in earlier cited work. This is a descriptive comparison conditional on estimated densities. It is not a formal rejection of pricing-kernel puzzles, a direct observation of preferences, or a trading-profitability study.

## Pricing identity and normalization

For a terminal index level $x$, let $q_i(x)$ be the risk-neutral density for expiry $i$, and $p_i(x)$ the estimated physical density using information available at its quotation date. With deterministic discounting over the horizon, the empirical state-dependent stochastic discount factor is

$
M_i(x)=e^{-r_iT_i}\frac{q_i(x)}{p_i(x)}.
$

Where both densities are positive and normalized, $E_{p_i}[M_i]=e^{-r_iT_i}$. A European payoff $h(x)$ is then priced by $\int M_i(x)h(x)p_i(x)dx$. This is a density-ratio representation at a given date and horizon. The fitted ratio need not identify the complete economy-wide discount factor if other wealth or investment-opportunity states matter.

Under a one-dimensional representative-agent model in which consumption or wealth increases with the terminal index, positive decreasing marginal utility implies a decreasing kernel. Conversely, a fitted increase can arise from density misspecification, omitted state variables, measurement error, or market imperfections; it need not uniquely identify risk-seeking investors. The article's economic interpretation should be read under that maintained state representation.

## Option observations and expiry alignment

The sample comprises 126 consecutive monthly expiries from July 1993 to December 2003. FTSE 100 futures and European index options are from LIFFE. Their shared expiry time is 10:30 on the third Friday, permitting the expiring futures level to serve as the option underlying. Settlement observations are selected four weeks before maturity, producing nonoverlapping monthly horizons.

Futures trade with quarterly expiries, whereas options expire monthly. For the eight nonquarterly months each year, the authors synthesize the relevant forward using

$
F=e^{rT}[S-PV(\text{dividends})].
$

They obtain constituent dividend payments from DataStream and approximate expected future dividends with realized payments. This uses ex post dividend information, a material limitation for a genuinely real-time reconstruction. It may improve historical forward alignment, but does not reproduce an investor's actual contemporaneous dividend forecast.

Interest rates are DataStream London Eurocurrency rates, selected as accessible to AA corporate borrowers rather than Treasury-bill rates. They are treated as discount inputs. This choice is economically distinct from a perfectly default-free financing assumption and can affect fitted forward and density levels. A scalar discount-factor change at a fixed date does not itself change a density-ratio slope, but rate changes can also affect the option calibration.

Calls and puts at a common strike have nearly identical implied volatilities according to the authors. They average those implied volatilities and convert the average back to a European call price. This is an average in volatility space, not an average of call and parity-transformed put prices. Reproduce that nonlinear conversion in the stated order.

Strikes are spaced by 50 index points. Table 1 contains 4,721 observations, about 37.47 per expiry, described rounded as 37. Moneyness is strike divided by futures price minus one. There are 19 observations at or below minus 20%, 392 between minus 20% and minus 10%, 849 between minus 10% and minus 3%, 702 within minus 3% to plus 3%, 731 from plus 3% to plus 10%, 818 from plus 10% to plus 20%, 572 from plus 20% to plus 30%, 303 from plus 30% to plus 40%, and 335 above plus 40%. These tail counts matter because extrapolated density tails and weakly priced deep options can influence the kernel.

The source does not provide bid–ask filters, minimum-price screens, stale-settlement handling, exact intraday synchronization, contract identifiers, day-count convention, or a complete calendar adjustment for four-week dates. Settlement data are not necessarily simultaneously executable prices. Those omissions preclude exact replication from formulas alone.

## Risk-neutral estimator one: two lognormal components

Use a mixture $q(x)=wg_{LN}(x;F_1,\sigma_1,T)+(1-w)g_{LN}(x;F_2,\sigma_2,T)$, with $0\le w\le1$ and positive component means and volatilities. The correct component density is

$
g_{LN}(x;F,\sigma,T)=\frac{1}{x\sigma\sqrt{2\pi T}}
\exp\left[-\frac12\left(\frac{\log x-\log F+\sigma^2T/2}{\sigma\sqrt T}\right)^2\right].
$

Equation 2 in the printed working paper omits the square in the exponent. The unsquared expression is not a lognormal density and is not generally integrable. The formula above is a mathematical correction consistent with the stated model and Black option formula, not a silent transcription of that error.

Impose the risk-neutral forward constraint $wF_1+(1-w)F_2=F$. Call values are the same weighted mixture of Black prices. With $d_1=[\log(F/K)+\sigma^2T/2]/(\sigma\sqrt T)$ and $d_2=d_1-\sigma\sqrt T$, each component call is $e^{-rT}[F\Phi(d_1)-K\Phi(d_2)]$. Fit the constrained parameters by mean squared error in observed call-price levels, not implied-volatility errors or percentage prices.

Component labels are interchangeable. A practical optimizer should impose an ordering or otherwise detect equivalent solutions, respect the forward constraint, and use multiple starts. The source gives no initial values, optimization algorithm, tolerances, bounds beyond positivity, or fitted parameter series. A degenerate mixture can also have weakly identified components even while fitting the call curve well.

## Risk-neutral estimator two: GB2

For positive $a,b,p,q$, the generalized beta of the second kind has density

$
g(x)=\frac{ax^{ap-1}}{b^{ap}B(p,q)[1+(x/b)^a]^{p+q}},\quad x>0.
$

Its moment formula is $E[x^k]=b^kB(p+k/a,q-k/a)/B(p,q)$ when $q>k/a$. The forward constraint therefore requires $q>1/a$ and

$
F=\frac{bB(p+1/a,q-1/a)}{B(p,q)}.
$

Eliminating $b$ through this equation reduces the calibration dimension and enforces the mean. Positivity of parameters alone does not ensure a finite forward; the moment condition must be checked. The right-tail index is governed by $aq$, so higher moments may fail even when the mean exists.

Set $y(K)=(K/b)^a/[1+(K/b)^a]$. The call formula is

$
C(K)=e^{-rT}\{F[1-I_{y(K)}(p+1/a,q-1/a)]
-K[1-I_{y(K)}(p,q)]\},
$

where $I$ is the regularized incomplete beta CDF. Fit mean squared call-price error using the same observations as for the mixture. Accurate upper-tail beta functions help avoid subtractive cancellation. The paper does not report fitted tail indices or empirical moment-existence diagnostics, so no numerical tail-risk conclusion should be invented from the GB2 family alone.

## Risk-neutral estimator three: volatility spline

Map strikes to option delta using one at-the-money Black volatility $\sigma_A$:

$
\Delta(K)=e^{-rT}\Phi\left(\frac{\log(F/K)+\sigma_A^2T/2}{\sigma_A\sqrt T}\right).
$

Fit implied volatility as a function of delta, with cubic pieces between knots, linear tails, and continuity through second derivatives. The delta mapping uses the fixed at-the-money volatility rather than recomputing delta from each trial spline volatility. Replacing it with that latter convention changes the fit.

The objective combines vega-weighted squared volatility residuals and integrated squared curvature, weighted by $\eta$ and $1-\eta$. Weights are proportional to $\exp(-d_1(K)^2/2)/\sqrt{2\pi}$. This proportionality is appropriate within a common expiry because other Black-vega factors are shared. Obtain call prices from the fitted volatility curve and recover the density by $q(K)=e^{rT}\partial^2 C/\partial K^2$.

The smoothing parameter $\eta$ is said to be subjective, but its actual value is absent. Exact knot placement, numerical derivative scheme, tail range, and handling of duplicate deltas are likewise unreported. Smooth implied volatility does not automatically guarantee a positive normalized risk-neutral density or a convex decreasing call curve. A reconstruction should inspect those properties; the PDF does not describe an explicit arbitrage-constrained projection.

## Rolling physical-density estimation

At each monthly quotation date, estimate the preceding ten years of daily index returns using GJR-GARCH(1,1)-MA(1)-in-mean. Let $e_t=r_t-\mu_t$ and $D_t=\mathbf1(e_t\le0)$. The model is

$
h_t=\omega+\beta h_{t-1}+(\alpha_1+\alpha_2D_{t-1})e_{t-1}^2,
\qquad\mu_t=\xi+\lambda\sqrt{h_{t-1}}+\Theta e_{t-1}.
$

The in-mean term uses lagged conditional variance, and the mean includes a moving-average residual term. This is not an AR(1) in returns or a symmetric GARCH substituted for convenience. Seven parameters are estimated by Gaussian quasi-likelihood. Consistency under nonnormality requires correctly specified conditional moments and regularity; merely choosing quasi-likelihood does not guarantee validity under arbitrary misspecification.

Simulate 100,000 terminal index levels over the four-week option horizon using parameters estimated up to that date. Smooth those levels by a Gaussian kernel,

$
\widehat p_i(x)=\frac{1}{MH_i}\sum_{m=1}^{M}\phi((x-S^{(m)}_{T,i})/H_i),
\qquad H_i=0.9\psi_iM^{-1/5},\quad M=100,000,
$

where $\psi_i$ is the standard deviation of the simulated terminal levels. Thus the reported bandwidth is $0.09\psi_i$. The fifth root applies to the simulation count; it is not $\sqrt{5M}$. A Gaussian smoothing kernel does not by itself imply that the simulated return innovations are Gaussian.

The PDF does not state whether simulation uses normal innovations or resampled fitted residuals, the initial conditional states, daily return definition and compounding convention, exact number of trading days, positivity/stationarity constraints, or simulation seeds. Gaussian quasi-likelihood estimation is not enough to infer those missing choices. They materially affect tail densities and hence the ratio where the physical density is small.

## Averaging and results

For each method, evaluate its monthly density ratio at common normalized terminal levels $y=x/F_i$. The displayed curve is the pointwise geometric average across expiries:

$
G(y)=\exp\left[\frac1{126}\sum_i\log\frac{q_i(yF_i)}{\widehat p_i(yF_i)}\right].
$

The main text defines the discounted kernel, while Figure 2 plots the undiscounted ratio. This is a level-normalization distinction. If densities are transformed consistently from $x$ to $y$, their Jacobian factors cancel in each ratio. The pointwise geometric average is not a pooled unconditional pricing kernel and need not satisfy an expectation-one normalization under any single physical density.

Figure 1's March 21, 1997 example shows nearly coincident mixture and GB2 risk-neutral densities, with the spline differing somewhat in the left tail. The physical density is less negatively skewed and has a more extended favorable-outcome side. No fitted parameter table or formal goodness-of-fit comparison is supplied; visual similarity is the reported evidence.

Figure 2 covers $x/F$ from 0.9 to 1.1. All three average ratios decrease sharply on the downside, are nearly flat around 0.98–1.05, and fall again farther right. There is a small central upward movement visible in the curves, so “broadly downward sloping” is more accurate than strict monotonicity. The left edge is around three to three-and-a-half and the central/right region below one, based on visual readings, not tabulated estimates.

The authors contrast this with stronger humps in prior U.S. studies, whose sample periods and methods differ. They also cite another FTSE-based study finding an increasing segment around 1.03–1.05. The present paper does not run a harmonized country comparison, estimate confidence bands for slope, or test representative-agent rationality formally. Averaging can conceal month-specific increases, and geometric averaging does not prove that fitting errors cancel without bias.

## Reconstruction and limitations

A faithful reconstruction needs the monthly option slices and parity-based volatility averaging, dated synthetic forwards, the three constrained risk-neutral estimators, and rolling ten-year physical-model fits. Match the option-count distribution and forward moments; check mixture normalization, the corrected lognormal exponent, GB2 moment existence, spline positivity, and KDE mass. Compute density ratios on a stable grid with numerical safeguards for very small denominators and report sensitivity to bandwidth, tail trimming, and smoothing.

Realized dividends, sparse far-downside observations, settlement synchronization, omitted simulation choices, and missing spline settings prevent exact recovery of all displayed curves from this PDF alone. Raw data, fitted coefficients, and author code were not supplied. The source contains no investment portfolio, transaction-cost model, validation window, or realized trading return to reproduce.

The substantive finding is that this U.K. sample and estimation combination yields a much milder average pricing-kernel irregularity than several earlier U.S. estimates. It supports investigating methodology, conditioning information, and sample composition before interpreting a density-ratio hump as a direct preference anomaly. It does not establish a universal monotone kernel or a complete recovery of investor utility.
