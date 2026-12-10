# By Force of Habit: A Consumption-Based Explanation of Aggregate Stock Market Behavior

John Y. Campbell and John H. Cochrane (1999), *Journal of Political Economy* 107(2), pp. 205–251. The local PDF contains the published article. The separately cited technical appendix is attached to the authors' May 1998 manuscript; the appendix uses its own equation numbering. [Source PDF](<../../Finance/By Force of Habit- A Consumption Based Explanation.pdf>) · [Author's manuscript and appendix](https://www.johnhcochrane.com/s/habit-jjl2.pdf)

## Why this matters

The model explains how constant expected consumption and dividend growth can coexist with time-varying equity risk premia, return volatility and valuation ratios. The authors add a slow-moving external habit to standard power utility. An adverse consumption shock near that habit has a large marginal-utility effect precisely when risky returns are weak. The same mechanism raises expected stock returns and reduces asset values in those states. Their choice of how habit responds to consumption makes these equity dynamics compatible with a constant real short rate in the baseline.

The contribution is a structural source for the expected-return variation that appears as a residual in aggregate valuation decompositions. A simulated market with this pricing kernel can exhibit high unconditional equity premia, negative long-run return autocorrelation, a pronounced response of volatility to price declines, and modest contemporaneous annual consumption-return correlation. This combination does not require forecastability of one-period consumption growth. Some findings are calibration targets and some are independent consequences. The test is whether one calibrated state variable produces a coherent set of conditional relationships and untargeted moments, and how well it tracks market valuations when fed observed consumption.

## Preferences, endowment and habit

Let $C_t$ be real consumption, $X_t$ the habit level, $\delta$ the time discount factor, and $\gamma$ the power parameter. The agent values consumption in excess of the habit, with expected utility $E_0\sum_{t=0}^\infty\delta^t(C_t-X_t)^{1-\gamma}/(1-\gamma)$ for $\gamma\ne1$. In the identical-agent equilibrium, individual consumption equals per capita consumption $C_t$. Habit depends on **aggregate** consumption history. For the individual's first-order condition treat $X_t$ as external, so marginal utility is $(C_t-X_t)^{-\gamma}$. The distinction matters even though the two consumption paths coincide in equilibrium.

Define the surplus consumption ratio $S_t=(C_t-X_t)/C_t$ and $s_t=\log S_t$. Then marginal utility is $(S_t C_t)^{-\gamma}$ and local curvature with respect to consumption holding the habit fixed is $\gamma/S_t$. The endowment gives consumption growth $\Delta c_{t+1}=g+v_{t+1}$ with shocks independent over time, $v_{t+1}\sim N(0,\sigma^2)$. Equations (2)–(4) specify the state transition

$
s_{t+1}=\bar s+\phi(s_t-\bar s)+\lambda(s_t)v_{t+1},\qquad
X_t=(1-e^{s_t})C_t.
$

Here $\bar s$ is a deterministic steady-state reference and $\phi$ governs persistence. Heteroskedasticity in the state arises from $\lambda(s)$, even though the driving shock has constant variance. When $S_t$ is low, the same shock causes a larger change in marginal utility through $S_{t+1}$. Low surplus refers to consumption close to recent habit, not necessarily to a low absolute consumption level. A law for $s_t$ is a law for habit once $C_t$ is given. Near $\bar s$ the implied log habit behaves approximately like a smooth geometric average of past log consumption. Nonlinearity allows continued adjustment away from the steady state and keeps $C_t-X_t$ positive by construction. A constant real interest rate also allows a closure with linear production technology in this setup. The production extension does not establish that an arbitrary concave economy preserves the same consumption path.

## Pricing kernel and constant-rate restriction

The Euler equation $E_t[M_{t+1}R_{t+1}]=1$ gives

$
M_{t+1}=\delta
 \left(\frac{S_{t+1} C_{t+1}}{S_t C_t}\right)^{-\gamma}
 =\delta\exp\left\{-\gamma\left[g+(1-\phi)(\bar s-s_t)+(1+\lambda(s_t))v_{t+1}\right]\right\}.
$

A linear function of a Gaussian shock in $\log M$ gives closed-form conditional moments. The log risk-free rate is

$
r^f_t=-\log\delta+\gamma g-\gamma(1-\phi)(s_t-\bar s)
      -\frac{\gamma^2\sigma^2}{2}(1+\lambda(s_t))^2 .
$

The slope of the conditional mean–standard deviation frontier is bounded by $\sigma_t(M)/E_t(M)=[\exp\{\gamma^2\sigma^2(1+\lambda(s_t))^2\}-1]^{1/2}$. This follows by applying Cauchy–Schwarz to the pricing equation for excess returns. A Sharpe ratio near that bound means the asset return closely spans priced marginal utility shocks at that state. Fixing the conditional mean of the SDF via a constant rate leaves substantial scope for its conditional dispersion to move.

At low $s$, predictable mean reversion in consumption relative to habit raises the desire to borrow against better future conditions. The precautionary response to elevated future marginal-utility risk works in the other direction. The authors choose the sensitivity so that these terms cancel in the baseline and habit is locally predetermined. Set $\bar S=e^{\bar s}$ and

$
\begin{aligned}
\bar S&=\sigma\sqrt{\frac{\gamma}{1-\phi}},&
s_{\max}&=\bar s+\frac{1-\bar S^2}{2},\\
\lambda(s)&=
\begin{cases}
\bar S^{-1}\sqrt{1-2(s-\bar s)}-1,&s\le s_{\max},\\
0,&s>s_{\max}.
\end{cases}
\end{aligned}
$

Equation (13) gives $\partial\log X_{t+1}/\partial \log C_{t+1}=1-\lambda(s_t)/(e^{-s_{t+1}}-1)$ when differentiating along aggregate consumption histories. For the local steady-state conditions replace $s_{t+1}$ by $s_t$. Setting the derivative and its derivative in $s$ to zero at $\bar s$ gives $\lambda(\bar s)=1/\bar S-1$ and $\lambda'(\bar s)=-1/\bar S^2$. Combined with the rate restriction these yield equations (9)–(12). On the branch where the square-root expression applies, substitution gives $r^f=-\log\delta+\gamma g-\gamma(1-\phi)/2$. The continuous-time state stays in the admissible region below the upper boundary. With discrete normal shocks the piecewise equation supplies a zero-sensitivity branch if a draw exceeds it. An implementation should report the observed frequency of that region, treat upper extrapolation explicitly, and test numerical or boundary sensitivity instead of silently clipping all large draws.

A rate-varying extension sets $r^f_t=r_0-B(s_t-\bar s)$ and relaxes the sensitivity construction accordingly, with $\bar S=\sigma\sqrt{\gamma/(1-\phi-B/\gamma)}$ when the denominator is positive. The published calibration sets $B=0$. All real zero-coupon maturities are then priced at the same constant real rate per period and there is no real term premium in the baseline. The extension in section II.C motivates a term structure and bond return predictability, which should not be attributed directly to the constant-rate numerical case.

## Solve for asset prices and return moments

For a claim paying $Y_t$, let the ex-dividend price ratio be $F_Y(s_t)=P_t/Y_t$. Equation (17) for $Y=C$ and equation (19) for $Y=D$ follow from

$
F_Y(s_t)=E_t\left[M_{t+1}\frac{Y_{t+1}}{Y_t}
                                (1+F_Y(s_{t+1}))\right],
\qquad
R_{Y,t+1}=\frac{Y_{t+1}}{Y_t}\frac{1+F_Y(s_{t+1})}{F_Y(s_t)} .
$

The benchmark consumption claim uses $\log(C_{t+1}/C_t)=g+v_{t+1}$. For the stock dividend claim, the authors set $\log(D_{t+1}/D_t)=g+w_{t+1}$, with Gaussian $w$ and $\operatorname{corr}(w,v)=\rho$. Shocks are independent across months. The appendix integrates out the component of $w$ independent of $v$. With dividend innovation standard deviation $\sigma_w$, the dividend recursion uses conditional growth factor

$
E[e^{g+w}\mid v]=\exp\left\{g+\frac{\rho\sigma_w}{\sigma}v
                            +\frac{1}{2}(1-\rho^2)\sigma_w^2\right\}.
$

Consequently both prices can be solved by one-dimensional integration on the $s$ grid. The dividend claim's exposure $\rho\sigma_w/\sigma$ is about 1.49 using the printed monthly-period calibration converted from annualized quantities. It is of order unity even with a correlation of 0.2. The independent shock mainly adds noise to dividend returns; changes in the state drive similar valuation dynamics for both claims. The paper also considers a cointegrated variant with the log dividend-consumption ratio i.i.d. and finds similar solutions. The main dividend specification by itself does not keep dividends and consumption cointegrated indefinitely.

A numerical reconstruction can use grid points in $s$, interpolate the continuation value, and replace the Gaussian expectation by quadrature with weights summing to one. Define $K_Y$ as the positive pricing operator on that grid, with weights the quadrature probability times $M$ times conditional cash-flow growth. Iterate $F_Y^{(n+1)}=K_Y(1+F_Y^{(n)})$ starting at zero, or solve $(I-K_Y)F_Y=K_Y\mathbf{1}$ when the discretized pricing operator has spectral radius below one. The first method approximates a dividend strip sequence and helps select the finite-payoff solution. Inspect the pricing residual, convergence, and results when enlarging the low-surplus tail grid and tightening interpolation and quadrature. A calculation that excludes low-surplus states can understate premia and long-horizon SDF dispersion. The article and appendix describe a grid and numerical integration without specifying every knot, number of nodes, stopping tolerance or boundary interpolation convention. The linear solve and proposed convergence diagnostics are reconstruction options.

Compute conditional return moments from the ratio and the same transition. The dividend claim's second moment needs $E[e^{2(g+w)}\mid v]$ rather than the square of its conditional mean cash-flow multiplier. This preserves the unpriced independent dividend shock in volatility. Figures 3–6 show higher price ratios in good states, much higher expected returns and greater volatility in low-surplus states, and sharply higher conditional Sharpe ratios there. The consumption claim lies near the conditional frontier because its return is close to a monotone near-linear function of the sole shock across the main range. Identical shock dimensionality does not impose a Pearson correlation of exactly one for nonlinear functions. The dividend claim's extra noise lowers its Sharpe ratio despite similar expected returns.

## Calibrate and evaluate the time series

Use monthly frequency in the model. Table 1 sets $12g=0.0189$, $\sqrt{12}\sigma=0.0150$, $12r^f=0.0094$, $\phi^{12}=0.87$, $\gamma=2$, $\sqrt{12}\sigma_w=0.112$, and $\rho=0.2$. The implied $\delta^{12}$ is about 0.89, $\bar S$ about 0.057, and $S_{\max}$ about 0.094. Convert annualized persistence by taking the twelfth root, rather than dividing it by 12. The instantaneous growth innovation volatility of 1.50% annualized is consistent with a smaller observed annual growth volatility when consumption levels are averaged within years. The value 0.94% for the log rate agrees with Table 1 and the discussion on p. 241. Table 2 prints 0.094 in its rate row, apparently a decimal-place inconsistency with those descriptions.

The paper calibrates to postwar 1947–1995 consumption of nondurables and services per capita, CRSP value-weighted NYSE returns, and three-month Treasury bills. Match average log consumption growth and the annual aggregated growth variability, bill returns, first-order annual valuation persistence, and the consumption claim's log excess-return Sharpe ratio. Dividend growth variability comes from CRSP and its correlation with consumption is a separate modeling choice rather than a precisely estimated cross-moment. The longer historical comparison uses S&P and commercial paper returns from 1871–1993, and per capita consumption from 1889–1992. Those years produce higher observed consumption volatility, a lower equity Sharpe ratio and a higher short rate. The authors report a recalibration around $\gamma=0.7$ for the long sample's Sharpe ratio of 0.22; it is different from the postwar calibration. Replication requires matching consumption deflators, bill return timing, dividend conventions and historical data vintages, which are not supplied as a complete dataset in the article.

Simulate 500,000 months for the population-type numbers in section III.B. Draw joint normal innovations with the stated covariance, update consumption and state, evaluate prices, then calculate payoffs and returns. Average monthly consumption levels within each year before computing annual growth; compound monthly gross returns for annual returns; take the price ratio at year end in the annual price-to-payout convention. For the consumption claim make the index scaling used to convert one month of flow to annual flow explicit. Report a burn-in or stationary initialization and an RNG seed in a reconstruction; the paper does not specify them. Compute descriptive autocorrelations and lagged cross-correlations from the annual samples with the same dating of returns, ratios, and consumption. Apply finite-sample uncertainty checks by drawing historical-length sequences from the simulated economy. The aggregate tables in the source deliberately give sample moments without full sampling-error estimates.

In Table 2 the consumption claim's log excess return averages 6.64% annually with 15.2% volatility; postwar observations give 6.69% and 15.7%. These two levels are separate checks on a calibration to their ratio. The dividend claim has 6.52% mean and 20.0% volatility, so its log Sharpe ratio is 0.33 versus 0.43 for the consumption claim. It is less accurate to say both volatility levels match the data. The geometric mean price-dividend ratios are 18.3 for consumption, 18.7 for dividends and 24.7 in the postwar sample. Log ratio standard deviations are 0.27, 0.29 and 0.26. The mechanism matches the scale of price variation better than the mean valuation multiple. Annual valuation persistence is fitted at the first lag, while later persistence and the serial pattern of returns are comparisons. The simulated state produces mildly negative return autocorrelation, and absolute returns after price declines are elevated over a longer interval than suggested by some of the empirical autocorrelations.

Regress the sum of the next $k$ annual log excess returns on the end-of-year log price-dividend ratio. Table 5 compares $k=1,2,3,5,7$, with slopes printed multiplied by ten. In the consumption simulation $R^2$ rises from 0.13 at one year to 0.55 at seven, compared with 0.18 and 0.65 in postwar data, 0.08 and 0.30 for the dividend claim, and 0.04 and 0.23 for the long historical sample. The simulated consumption claim slopes are $-0.20$ at one year and $-0.94$ at seven. The same persistent state raises expected returns over several years when the ratio is low. Dependent-variable overlap and the persistence of the predictor make naive multi-year regression inference unreliable. These are descriptive model comparisons. The paper does not evaluate a live valuation-timing strategy with estimated inputs, transaction costs, and rolling holdouts.

For equation (21), split variance of the log price-dividend ratio into discounted covariance sums with future dividend growth and negative future log returns, truncating the sum at 15 years. Discount with the price share $(P/D)/(1+P/D)$ at the expansion ratio. Table 6 reports return versus dividend shares of 100%/1% for consumption and 99%/2% for the dividend claim. These are approximate because of linearization, truncation and simulation. The postwar shares are 137%/$-33\%$ and the long sample 101%/$-10\%$. A negative cash-flow share is possible because these are covariances, not nonnegative fractions of separate component variances. The model makes expected dividend growth constant, so its discounted covariance contribution is zero in population. It therefore illustrates that valuation variability and weak cash-flow forecastability are not inconsistent with rational pricing.

Time aggregation is central in Table 7. The simulated contemporaneous correlation of consumption-claim returns with monthly consumption growth is 0.93 unconditionally and drops to 0.47 at annual frequency. Annual consumption measured as averages of levels combines earlier and later monthly innovations, creating a positive correlation of returns with the next year's consumption growth and a negative one with prior growth. The data's next-year correlations are 0.37 postwar and 0.49 long sample, but its contemporaneous annual correlation is smaller than in the consumption-claim simulation. At annual frequency the authors report a correlation magnitude of about 0.45 between the SDF and time-averaged consumption growth, versus 0.99 with the consumption-claim return. A market-return proxy consequently approximates their SDF better than a simple power specification using observed annual consumption growth, even in artificial data generated by preferences.

For the historical experiment, feed actual consumption innovations into the habit recursion, beginning at $\bar s$, and map the implied state to the solved valuation ratio. Figures 8–9 compare the historical and model-implied ratios. The plotted valuation path uses consumption as the driving asset-price input after calibration. Calibration itself used equity moments, and the prewar and postwar calculations use different parameters. The model traces several booms and downturns, exaggerates the valuation drop during the Depression, and predicts a particularly poor trajectory in the early 1990s when observed price-dividend multiples rise while implied ones fall. This is a historical reconstruction with visible failures. It does not establish point-in-time forecast accuracy.

## Tail implication and microeconomic limits

The continuous-time appendix derives the stationary density for $s$ using diffusion drift $\mu(s)=(1-\phi)(\bar s-s)$ and diffusion coefficient $a(s)=\sigma\lambda(s)$. It is proportional to $a(s)^{-2}\exp(2\int^s\mu(u)/a(u)^2\,du)$ on the interior with appropriate boundary behavior. The lower-tail leading terms are $\log q(s)\sim-\gamma|s|-2\gamma\bar S\sqrt{2|s|}$ up to lower-order terms in the log density. The tail decays sufficiently quickly for finite log-state moments and a finite mean of $S^{-\gamma}$, but too slowly for a finite second moment of $S^{-\gamma}$ in that calculation. This is a property of the stress states and the nonlinear utility transform. The multi-period SDF telescopes to $\delta^k[(S_{t+k}C_{t+k})/(S_t C_t)]^{-\gamma}$. Unlike a bounded risk-aversion adjustment, the marginal utility contribution from rare low-surplus states need not saturate at finite variance as the horizon increases. A finite Monte Carlo simulation can look stable while severely underrepresenting the extreme utility states.

At the steady value the local consumption curvature $\gamma/\bar S$ is about 35. The paper's coefficient of risk aversion to a small idiosyncratic wealth gamble is a different object, $-W V_{WW}/V_W$ holding aggregate state fixed. Its appendix derives a priced-flow expression using a contingent-claims budget constraint. Differentiating the household condition with respect to wealth implies consumption responses proportional to the inverse curvature across dates and states. If $Q(Y)$ is the claim value of dated flows including current flows in the utility budget convention, risk aversion is $Q(C)/Q(CS/\gamma)$. Around the steady state this wealth measure is about 80, rises in bad states, and remains high near the upper bound. High microeconomic risk aversion is thus still a demanding implication. The model makes the sensitivity of the equilibrium rate to trend $g$ depend on the power parameter of two, not the much larger local curvature, which addresses a separate macroeconomic failure of the simple power model.

The appendix's aggregation examples keep marginal utility growth proportional across agents. Reference groups may differ in consumption levels but grow together and share the same surplus ratio. A second construction chooses individual endowments so each has a fixed multiple of aggregate marginal utility when evaluated at common habit. These special complete-markets cases permit heterogeneity in levels; they do not derive the representative preference from arbitrary cross-sectional shocks. With internal habit a consumption choice changes subsequent habits. The appendix differentiates the nonlinear state transition, propagates derivatives forward, and reduces the discounted continuation terms to a recursion. Its one-state approximation treats nearby current and lagged surplus values as close. Figure 10 shows positive internal marginal utility and approximate proportionality to the external version near the reference state. Evaluating the same external-habit calibration with internal habit produces higher, varying short rates and weaker excess-return predictability. The linear internal-habit example in the appendix preserves ratios of marginal utilities only under its special constant-rate and linear-transition setup.

The useful implementation comparison is between a fitted price process and a priced economy that commits to a shock law, consumption state and Euler equation before predicting prices. Start with direct checks that the kernel prices the short bond, the numerical return and price functions satisfy the Euler equation at all grid states, and the solved conditional premia increase as surplus falls. Then reproduce the annual moments and historical valuation path with consistent time aggregation. The informative failures are the lower average valuation, excess volatility for the dividend claim, unstable extreme-tail moments, and periods where realized valuations move against the consumption-implied state. They show where a single external habit state ceases to explain the joint data.
