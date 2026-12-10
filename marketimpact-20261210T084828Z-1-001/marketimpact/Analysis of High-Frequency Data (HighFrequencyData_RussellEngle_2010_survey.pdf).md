# Analysis of High-Frequency Data

Jeffrey R. Russell and Robert F. Engle (2010), chapter 7, pages 383–426 in the supplied Elsevier handbook chapter. [Source PDF](<../../Finance/HighFrequencyData_RussellEngle_2010_survey.pdf>). PDF page 1 is printed page 383; both estimation appendices appear on PDF page 41.

## Why this matters

Transaction records arrive when trading occurs, rather than on a clock chosen by the econometrician. Durations can reveal information, price changes fall on a discrete grid, and bid/ask effects dominate at very short horizons. Converting everything to a regular grid can hide informative timing, distort volatility and create apparent lead-lag relationships without true economic price discovery.

The chapter's contribution is a unified marked-point-process framework for choosing among duration models, transaction-time mark models and calendar-time analysis. It reviews ACD, trade/quote VARs, irregular-time GARCH and discrete-price methods, supplies Airgas illustrations and estimation appendices, and proves a simple nonsynchronous-observation bias result. Most individual estimators originate in earlier cited papers; this is a methodological synthesis rather than one newly proposed trading strategy.

For a quantitative researcher, the useful question is the estimand: next-trade price, time to the next trade, price after five minutes, time to a threshold crossing, or permanent impact of an order. These require different conditional distributions. Choosing a convenient sampling grid before defining the question can change what is being estimated.

## Data example and preprocessing implications

The chapter illustrates US Airgas stock over March 1–December 31,2001, after deleting overnight and opening transactions. It examines transaction prices, prevailing quote midpoints, trade sizes and durations. The example contains 32,365 duration observations in the dispersion calculation. The data illustrate a historical, recently decimalized market; they do not describe present-day exchange architecture or timestamp resolution.

About 52% of transaction-price changes are zero, over 70% are zero or plus/minus one cent, and over 90% lie between minus and plus five cents. Sample kurtosis is 66. A continuous Gaussian return model cannot reproduce this mass at a few tick outcomes merely by matching variance. Transaction returns have pronounced negative first autocorrelation from bid/ask bounce; midpoint changes also exhibit dependence. Squared changes, durations and log volume display persistent clustering.

Time-of-day variation matters as well. Trading activity and volatility tend to be high near the open and close; durations have an inverted-U pattern. The Airgas example uses piecewise linear splines for deterministic duration and squared-midpoint-change patterns. Generic ACD discussion also describes cubic splines. The exact knots, outlier filters, handling of corrections and treatment of same-timestamp trades are not fully stated.

A replication must distinguish a genuine zero price change from a zero elapsed duration. Prices can remain unchanged at positive intervals, while coarse timestamps can give several trades the same recorded time. The point-process setup assumes strictly increasing event times, and later volatility normalization divides by the square root of duration. A policy for ties or zero durations is therefore necessary; the chapter does not provide a universally applicable one. The raw file and cleaning decisions are required for exact reconstruction of its appendices.

## Marked point-process framework

Let$t_i$ be event times, $x_i=t_i-t_{i-1}$ durations, $y_i$ a vector of marks such as price, signed volume and spread, and $N(t)$ the number of events by calendar time$t$. The complete object is a conditional law for the next event and its marks given observed history$\mathcal H_t$:

$
f(t_{N(t)+1},y_{N(t)+1}\mid\mathcal H_t).
$

Marginalizing over marks gives a waiting-time model; marginalizing over event time gives a next-event mark model. Conditioning on a known duration is different from integrating over future durations. Multistep forecasts of either component generally require the other component's dynamics unless relevant exogeneity restrictions hold.

A fixed-horizon mark distribution, such as the price after five minutes, sums over a random number of intervening events. It rarely has a simple closed form. A first-passage question instead asks when a mark crosses a threshold. Selecting only such crossing events thins the original point process. This is useful for price-based and volume-based durations.

For a simple point process, conditional intensity is the limiting event probability per unit time given history. Its likelihood on an observation window has the event-log-intensity terms and integrated-intensity subtraction:

$
\ell=\sum_{i:t_i\leq T}\log\lambda(t_i\mid\mathcal H_{t_i^-})-\int_{t_0}^{T}\lambda(s\mid\mathcal H_{s^-})\,ds.
$

A duration-density likelihood over completed spells is an alternative representation. If observation stops before the next event, its terminal survival contribution must match the chosen window convention. Ignoring that distinction can change short-window estimation.

A homogeneous Poisson process has constant intensity and independent exponential waits, which fails to explain observed duration clustering. History dependence does not by itself imply a linear Hawkes model with a positive excitation kernel: the chapter uses “self-exciting” broadly. The particular conditional-intensity specification must be stated rather than inferred from that generic label.

## ACD conditional durations, likelihood and constraints

The autoregressive conditional duration model is

$
x_i=\psi_i\epsilon_i,\qquad E(\epsilon_i)=1,\qquad\psi_i=\omega+\sum_{j=1}^{p}\alpha_jx_{i-j}+\sum_{j=1}^{q}\beta_j\psi_{i-j}.
$

With deterministic seasonality$\phi_i$, use$x_i=\phi_i\psi_i\epsilon_i$ and fit the recursion to diurnally adjusted durations. Here$\phi_i\psi_i$ is the expected raw duration, while$\psi_i$ measures stochastic activity relative to time-of-day norms. Estimating$\phi$ first and the ACD second is convenient but less efficient than joint maximum likelihood under the same correctly specified structure.

If$\lambda_0(u)=p_\epsilon(u)/S_\epsilon(u)$ is the baseline hazard, intensity within the next spell is

$
\lambda(t\mid\mathcal H)=\frac 1{\phi_i\psi_i}\lambda_0\!\left(\frac{t-t_{i-1}}{\phi_i\psi_i}\right),\qquad t_{i-1}<t\leq t_i.
$

Using a next-spell index avoids the chapter's shifting$N(t)$ subscripts. Exponential errors give constant within-spell intensity$1/(\phi_i\psi_i)$ while intensity still changes across spells with history. Unit-mean Weibull errors of shape$\gamma$ give hazard proportional to elapsed time raised to$\gamma-1$, with scale adjusted by$\Gamma(1+1/\gamma)$. Ordinary Weibull hazards are monotone increasing, decreasing or constant; the source's statement that Weibull permits a hump-shaped hazard is incorrect. More flexible gamma-family or Burr formulations can supply additional shapes.

For ACD(1,1), positive$\omega$ and nonnegative$\alpha,\beta$ ensure a nonnegative conditional mean, while$\alpha+\beta<1$ gives the familiar finite unconditional mean$\omega/(1-\alpha-\beta)$ under the model's moment conditions. Higher-order models can admit negative individual coefficients subject to stronger nonnegativity restrictions on the implied infinite representation. A negative third-lag coefficient should not be rejected automatically by imposing first-order constraints on a different model.

The source's ARMA analogy can be derived without copying its misprinted signs. Let$\eta_i=x_i-\psi_i$. Then

$
x_i=\omega+\sum_j(\alpha_j+\beta_j)x_{i-j}-\sum_j\beta_j\eta_{i-j}+\eta_i,
$

with zero coefficients inserted beyond each lag order. Persistence is related to the combined lag polynomial. The chapter's displayed ARMA form omits the beta contribution to the autoregressive coefficients and prints a positive moving-average sign; the expression above follows directly from its defining recursion.

## QMLE and diagnostics

For exponential errors, the criterion is

$
\ell(\theta)=-\sum_i\left[\log\psi_i+\frac{x_i}{\psi_i}\right]
$

on adjusted durations, up to constants. The EACD(1,1) corollary assumes the conditional mean is correctly specified, standardized durations are stationary and nondegenerate with bounded conditional second moments, a contraction condition involving$E\log(\beta+\alpha\epsilon)$ holds, and the true parameter is interior. Under the stated regularity conditions the estimator is consistent and asymptotically normal even if the exponential density is false, using robust covariance estimates.

This robustness is about conditional-mean parameters, not a guarantee that exponential tail or intensity forecasts are correct. The chapter maps estimation to zero-mean Gaussian GARCH software using the square root of duration as the dependent series; the Gaussian log likelihood has the same parameter-dependent criterion up to scale. Software defaults for mean, positivity and standard errors must still be checked.

Standardized durations should show no residual dependence under the full specification. Inspect autocorrelations, Ljung-Box statistics, nonlinear transforms and regressions on bins of lagged durations. A model can remove linear dependence while missing duration-distribution shape. Semiparametric estimation therefore combines exponential QMLE with a nonparametric estimate of standardized-duration density or hazard.

Integrated-intensity residuals$u_i=\int_{t_{i-1}}^{t_i}\lambda(s)ds$ should be unit exponential under a correctly specified full intensity model. Their mean, variance, dependence and empirical survivor function are diagnostics. For EACD they reduce to scaled durations. The source's excess-dispersion test is$\sqrt n(\widehat{\operatorname{Var}}u-1)/\sqrt 8$, with a standard-normal limit under its assumptions. It tests variance, not whether the residual standard deviation is one under an arbitrary distribution.

Nonlinear alternatives include threshold ACD, with separate parameters for short, middle and long previous durations and a grid search over thresholds, and log-mean/Nelson-form ACD, which models$\log\psi_i$ and directly ensures positivity. The latter is especially useful when adding market covariates whose coefficients need not be positive. Box-Cox and asymmetric-duration models extend the response further; the review refers their full estimation details to primary papers.

## Airgas duration estimates and price-based thinning

AppendixA's title says EACD(3,3), but its equation and coefficient list specify **ACD(3,2)**. The estimates are$\omega=.004244$, $\alpha=(.070261,.038710,-.055966)$ and$\beta=(.835806,.107894)$. Robust standard errors are .000855,.007157,.012901,.008640,.125428 and .118311 in that order. Their lag-coefficient sum is .996705, not above .999 as the narrative states. It is nevertheless very persistent.

The residual Ljung-Box statistic for 15 lags is 12.15 with reported p-value 67%, while the standardized-duration variance is 1.41. With$n=32,365$, the dispersion statistic is approximately 26.07, strongly rejecting the unit-exponential variance implication. Figure 7.9's nearest-neighbor hazard estimate declines sharply initially and is broadly decreasing with some local variation. Thus a well-fitting conditional mean does not validate an exponential distribution.

Price durations record time until price changes by a fixed threshold from its last crossing reference, while volume durations record time to accumulated volume. Under a specified diffusion, first-passage theory can connect expected crossing time to volatility. The chapter does not claim the inverse-duration interpretation is exact for every discrete noisy price process.

VNET accumulates buyer-signed minus seller-signed volume over a price duration, using Lee-Ready trade classification. It measures net volume absorbed before a given price move. The reviewed evidence associates lower depth with high trade rates, high volatility and high volume, while VNET rises less than proportionally with total volume. These are attributed findings from the cited liquidity study, not a fresh Airgas regression table in this chapter.

## Trade/quote VARs and price impact

A transaction-time model defines$\Delta m_i$ as a quote-midpoint change and$w_i$ as signed trade size or direction. Hasbrouck's recursive structure is

$
\Delta m_i=\sum_{j=1}^{J}a_j\Delta m_{i-j}+\sum_{j=0}^{J}b_jw_{i-j}+v_{1 i},\qquad w_i=\sum_{j=1}^{J}c_j\Delta m_{i-j}+\sum_{j=1}^{J}d_jw_{i-j}+v_{2 i}.
$

Contemporaneous order flow enters the price equation, creating a structural ordering assumption. Quote improvements can also induce trades, so causality is not established merely by the contemporaneous coefficient. The chapter's Airgas illustration uses a direction indicator$+1/-1$ rather than signed volume and fits five lags. AppendixB provides both equations' coefficients.

The price-equation contemporaneous direction coefficient is .014230, standard error .000430; the first lag of midpoint change is-.262310, standard error .005734. Lagged direction coefficients are .000891,-.000175,-.000533,.000176 and-.001295. The trade equation includes first-lag direction persistence .298146. These parameters need to be interpreted jointly through the recursive VAR, rather than summing only the price equation's direction coefficients.

Convert the system to a moving-average representation and accumulate the response to an unexpected buy. Figure 7.10 rises concavely and approaches roughly .011 price units over several transactions. The horizon is a **number of trades**, not seconds. A different shock normalization or the difference between a buy and a sell can change response scale; match the chapter's convention before comparing magnitudes.

Dufour-Engle adds durations and time-of-day indicators to impact coefficients, for example$b_j=\gamma_j+\sum_k\delta_kD_{k,i-j}+\eta_j\log x_{i-j}$. Their reviewed 18-stock evidence generally finds shorter durations associated with greater impact, and trades near the open often more informative. Conditional estimation can hold observed durations fixed, but dynamic impulse responses require a joint model, for which ACD supplies future durations. Feeding actual future durations into a simulated response would change the forecasting experiment.

## Volatility per trade versus per unit time

For a return$r_i$ observed over duration$x_i$, define per-trade variance$h_i=\operatorname{Var}_{i-1}(r_i\mid x_i)$. The per-unit-time normalization is

$
\sigma_i^2=\operatorname{Var}_{i-1}(r_i/\sqrt{x_i}\mid x_i),\qquad h_i=x_i\sigma_i^2.
$

UHF-GARCH models an ARMA-filtered normalized-return innovation$e_i$ with$\sigma_i^2=\omega+\alpha e_{i-1}^2+\beta\sigma_{i-1}^2$. The reviewed extension adds inverse realized duration, realized/expected duration, inverse expected duration and a smoothed long-run variance measure. Positivity and parameter constraints must be enforced on the resulting conditional variance; arbitrary regressors do not automatically preserve them.

The model updates in transaction time despite expressing variance per unit calendar time. A five-minute forecast still needs a distribution for future events and marks. Separate ACD and GARCH estimation requires the specified exogeneity structure and can lose efficiency. The alternative weak-GARCH/time-deformation approach uses aggregation theory and GMM, but fixed-interval aggregation formulas require care when the actual duration is random or endogenous.

## Discrete-price models and corrections to printed formulas

Structural models posit an efficient price random walk and an observed transaction price formed by adding a signed market-making cost and rounding to tick size$d$:

$
P_t^e=P_{t-1}^e+v_t,\qquad P_t=\operatorname{round}(P_t^e+c_tQ_t,d).
$

Without rounding, constant cost and independent equally likely$Q_t=\pm 1$, transaction-change variance is efficient innovation variance plus$2 c^2$, and first covariance is$-c^2$. Bid/ask bounce can therefore inflate high-frequency variance and generate apparent reversal. Rounding adds further errors and potentially dependent terms; the residual must be defined consistently with the rounded argument. The source's rounding-error definition and decomposition are not fully consistent if copied literally.

Hasbrouck's quote model replaces transaction prices with an ask ceiling of$P^e+c^a$ and bid floor of$P^e-c^b$. Latent efficient-price volatility and exposure costs vary through time. Estimation requires nonlinear/non-Gaussian state-space filtering or MCMC. The printed cost autoregression on PDF page 32 repeats the current cost on its own right-hand side; the intended autoregressive interpretation requires a lagged cost. The review does not give a complete numerical estimation recipe for this model.

Reduced-form alternatives avoid identifying an efficient price. Ordered probit maps a latent normal change into tick categories. With increasing cutpoints, a category probability is

$
\pi_{ij}=\Phi((c_j-\mu_i)/\sigma_i)-\Phi((c_{j-1}-\mu_i)/\sigma_i).
$

Equation(2.31) prints the CDF subtraction in the opposite order, which would make probabilities negative under increasing thresholds. Identification of latent scale and threshold ordering is required in a fitted model. Mean and variance can depend on trade history and duration.

The ACM-ACD model factorizes the joint density as a duration density times the mark probability conditional on that duration and history. Multinomial log odds follow autoregressive dynamics with lagged state innovations and durations, and the softmax link guarantees positive probabilities summing to one. Lagged price changes and squared changes can feed back into log expected duration. The printed lagged innovation must be indexed consistently with its lagged predicted probability; otherwise it ceases to be a forecast innovation.

An alternative activity/direction/magnitude model writes$\Delta P_i=Z_iD_iM_i$, with a zero/nonzero indicator, conditional direction and positive integer magnitude. Sequential estimation simplifies computation and accommodates many possible magnitudes, but restricts feedback among component models. It is a modeling choice rather than a generally equivalent reparameterization of a fully interactive multinomial process.

## Calendar conversion and the nonsynchronous-observation theorem

Previous-tick sampling carries the last observed price forward to each clock endpoint. Linear interpolation instead uses a later observation and thus future information. For$t_i\leq t<t_{i+1}$, the ordinary interpolation weight on the later price is$(t-t_i)/(t_{i+1}-t_i)$. The chapter's equation(2.36) attaches that weight to the earlier price, reversing the endpoint convention. Correct the weights before implementing its conceptual interpolation discussion.

Telescoping sums of returns preserve the total endpoint price change under aligned previous-tick sampling. They do not preserve numerical sample means when the numbers of observations differ. If at most one event occurs per interval, zero padding also preserves the sum of squared returns. With multiple events, cross products enter each aggregated squared return. Their expectation vanishes under suitable martingale assumptions but not generally with microstructure dependence. Interpolation smooths returns, reduces measured variance in the illustrated setting and induces adjacent-return dependence through shared future endpoints.

For the bivariate theorem, suppose a continuously observed benchmark has martingale-difference returns$z_t$ and an asset has latent return$\beta z_t+\epsilon_t$, with independent finite-variance innovations. The asset is observed only when independent Bernoulli indicator$d_t$ equals one, with probability$\pi$. Previous-tick observed returns are zero on nonobservation dates and collect latent movements since the previous observation when trading resumes.

Contemporaneous calendar-time OLS converges to$\pi\beta$, because only a fraction$\pi$ of current benchmark shocks enter a current observed asset return. Older shocks are released later. For a regression including current and lagged benchmark returns, consistent zero-based lag indexing gives

$
\operatorname{plim}\widehat\beta_j=\pi(1-\pi)^j\beta,\quad j=0,1,\ldots,\qquad \sum_{j=0}^{K}\operatorname{plim}\widehat\beta_j=\beta[1-(1-\pi)^{K+1}].
$

The source's theorem uses a shifted exponent inconsistent with its contemporaneous coefficient; the expression above follows its proof and sums to$\beta$ as$K$ grows. The expansion also requires products of all intervening nonobservation indicators, not isolated individual indicators. Apparent predictive lags arise entirely from observation timing under this model. They need not indicate that one market discovers information before another.

## Reproduction scope and takeaways

The Airgas appendices support checks of duration recursion and a five-lag direction/quote VAR, but exact source data, spline knots, trade-sign alignment, cleaning rules, optimization starts and impulse-shock normalization remain missing. Full implementations of the reviewed structural and discrete-state models require their primary papers. The chapter provides a map of compatible likelihoods and conditioning choices, not one universal plug-in estimator.

An implementation should retain event timestamps, specify whether durations are informative, use consistent units and price definitions, test residual mean and distribution separately, and compare calendar-time results with timing-aware alternatives. The strongest original caution is constructive: meaningful-looking beta attenuation, volatility changes and lead-lag discovery can be generated by data conversion itself. Modeling the observation process is therefore part of economic identification, rather than merely preliminary data cleaning.
