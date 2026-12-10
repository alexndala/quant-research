# Efficient Tests of Stock Return Predictability

John Y. Campbell and Motohiro Yogo, September 20, 2005 draft; first draft June 26, 2002. This note follows the 56-page manuscript in the library, including Appendices A–B, five tables, and five figures. PDF and manuscript page numbers coincide. Its results should not be silently relabeled as estimates from a later publication or a subsequently extended dataset.

[Source PDF](<../../Finance/PredictableReturns_Campbell_2005.pdf>)

## Why this matters

A predictive stock-return regression can have an apparently significant $t$ statistic even when returns are not predictable. The problem is especially severe when the predictor is persistent and innovations to the predictor are strongly correlated with return innovations. Valuation ratios share a price denominator with returns, creating precisely that combination. A conventional normal critical value can therefore mistake a finite-sample distortion for evidence of expected-return variation.

The paper contributes three connected tools: a pretest for whether conventional inference is sufficiently reliable; an efficient statistic that removes correlated return noise when predictor persistence is specified; and a feasible Bonferroni procedure that accounts for uncertainty about persistence. It also explains why different robust tests can reach different empirical conclusions without one of them necessarily being incorrectly implemented.

The economic conclusion is conditional. In this historical sample, smoothed earnings-price ratios have stronger robust evidence of predictability than dividend-price ratios; post-1952 short-rate and yield-spread evidence is strongest at monthly and quarterly frequencies. These are in-sample statistical findings. The paper supplies no turnover, transaction costs, portfolio allocation rule, out-of-sample performance, or contemporary equity-premium forecast.

## The statistical problem and its assumptions

The basic model is

$
r_t=\alpha+\beta x_{t-1}+u_t,\qquad
x_t=\gamma+\rho x_{t-1}+e_t,
$

where $r_t$ is excess log return and $x_{t-1}$ is a predetermined scalar predictor. Test $H_0:\beta=\beta_0$, usually zero, against a specified one-sided alternative. The exposition initially assumes independent Gaussian innovation vectors with known covariance

$
\Sigma=\begin{pmatrix}\sigma_u^2&\sigma_{ue}\\
\sigma_{ue}&\sigma_e^2\end{pmatrix},\qquad
\delta=\frac{\sigma_{ue}}{\sigma_u\sigma_e}.
$

The initial predictor $x_0$ is fixed and known. The authors take $\delta<0$ without loss of generality for the theoretical discussion: reversing the predictor's sign reverses both its slope and innovation correlation. For a left-sided economic alternative, the rejection inequality must be reversed appropriately; a right-tailed valuation-ratio test should not be copied directly onto a short-rate hypothesis.

Let $\widetilde x_{t-1}=x_{t-1}-\overline x_{-1}$, $S_{xx}=\sum_t\widetilde x_{t-1}^2$, and let $\widehat\beta$ denote the OLS slope. The conventional statistic is

$
t(\beta_0)=\frac{\widehat\beta-\beta_0}{\sigma_u/\sqrt{S_{xx}}}.
$

With a fixed stationary $|\rho|<1$, first-order asymptotics gives a normal limit. But that approximation can be poor near one, and it is not uniformly reliable merely because a unit-root test rejects exactly $\rho=1$.

The paper uses local-to-unity asymptotics, $\rho=1+c/T$, allowing $c<0$, $c=0$, and modestly explosive $c>0$. This keeps the degree of persistence relevant as sample size grows. The slope and persistence estimates converge at rate $T$ in this framework, and local alternatives are $\beta=\beta_0+b/T$, not the usual $1/\sqrt T$ alternatives.

Let $J_c$ solve $dJ_c(s)=cJ_c(s)ds+dW_e(s)$ on $[0,1]$, with $J_c(0)=0$. Demean it to obtain $J_c^\mu$ and define

$
\kappa_c=\left(\int_0^1(J_c^\mu(s))^2ds\right)^{1/2},\qquad
\tau_c=\int_0^1J_c^\mu(s)dW_e(s).
$

Under the null, equation (11) gives

$
t(\beta_0)\Rightarrow\delta\frac{\tau_c}{\kappa_c}
+\sqrt{1-\delta^2}\,Z,
$

with $Z$ independent standard normal. The nuisance-dependent first term is nonnormal. For negative $\delta$, its asymmetry shifts the right-tail rejection behavior. When $\delta=0$, the usual normal limit returns; as persistence becomes sufficiently lower, the standard approximation also improves. Persistence and innovation correlation must be considered jointly.

## The efficient Q statistic: construction and optimality

If $\rho$ were known, define $a=\sigma_{ue}/\sigma_e^2$. Subtract the component of return noise explained by the predictor innovation:

$
r_t^*(\rho)=r_t-a(x_t-\rho x_{t-1}).
$

Because $x_t-\rho x_{t-1}=\gamma+e_t$, its unknown constant is absorbed by the regression intercept. The remaining innovation variance is $\sigma_u^2(1-\delta^2)$. The resulting statistic, equation (9), is

$
Q(\beta_0,\rho)=\frac{\sum_t\widetilde x_{t-1}
[r_t-\beta_0x_{t-1}-a(x_t-\rho x_{t-1})]}
{\sigma_u\sqrt{1-\delta^2}\sqrt{S_{xx}}}.
$

An equivalent expression is

$
Q(\beta_0,\rho)=\frac{(\widehat\beta-\beta_0)-a(\widehat\rho-\rho)}
{\sigma_u\sqrt{1-\delta^2}/\sqrt{S_{xx}}}.
$

This makes the bias correction visible: the error in the estimated predictor root translates into an adjustment to the predictive slope. Simply replacing the unknown root by its OLS estimate removes that correction and does not resolve the inference problem.

The Neyman–Pearson argument initially produces a likelihood ratio involving both $\sum x_{t-1}r_t^*$ and $\sum x_{t-1}^2$, with alternative-dependent weights, so there is no unrestricted uniformly most powerful test. Conditioning on the latter ancillary statistic removes the competing term. With unknown intercepts, restricting to additive-shift-invariant tests gives a Q-test that is uniformly most powerful conditional on that ancillary statistic when $\rho$ is known under the Gaussian setup.

That qualification is central: the feasible procedure with unknown persistence is not claimed to be globally UMP. Nor is every “Q-test” valid over the same parameter space. Under $\delta<0$, fixing $\rho=1$ gives a conservative right-tailed sup-bound test if $\rho\le1$, but permits over-rejection if the true root is explosive. A theoretical preference for eventual mean reversion is different from a demonstrated restriction on a finite-sample AR approximation.

## A pretest for conventional inference

For a nominal 5% right-tailed test using 1.645, Section 3.2 computes regions in $(c,\delta)$ where actual asymptotic size exceeds 7.5%. Thus the tolerated distortion is 2.5 percentage points. For example, at $\delta=-0.95$, the problematic interval is $c\in(-79.318,8.326)$; at $\delta=-0.90$, it is $(-69.788,7.977)$.

Construct a confidence interval for $c$ by inverting a unit-root statistic, estimate the innovation correlation, and select the appropriate Table 1 row. Reject the null that size distortion is excessive only when the entire confidence interval lies strictly outside the problematic region. Rejecting a unit root without this comparison is insufficient. The pretest's asymptotic size is its confidence-interval error probability, under the maintained assumptions and consistency of nuisance estimates.

The authors use DF-GLS rather than ordinary ADF inversion because a more powerful unit-root statistic can give tighter confidence belts. They warn against applying this near-unit-root procedure indiscriminately to variables that would not ordinarily be considered for a unit-root test.

Table 1's caption contains a visible sign error: it says size is below 7.5% for all $c$ when $\delta\le-0.125$. Its own rows and Figure 2 show the safe small-correlation direction is toward zero, that is, in the negative-correlation convention $\delta\ge-0.125$. Following the printed inequality would reverse an important conclusion. This correction follows from the table and the theoretical normal limit at zero correlation.

The pretest is a diagnostic for a stated size tolerance. It does not establish that a selected predictor has economic value or that model selection across many predictors has been controlled. The paper does not develop a multiple-predictor discovery procedure incorporating every prior search decision.

## Feasible Bonferroni confidence intervals

First construct a confidence set $C_\rho$ for persistence. For each candidate $\rho\in C_\rho$, construct a conditional interval for $\beta$ by inverting Q. With ordinary error budgets $\alpha_1$ and $\alpha_2$, take

$
C_\beta=\bigcup_{\rho\in C_\rho(\alpha_1)}C_{\beta|\rho}(\alpha_2).
$

The union has at least $1-\alpha_1-\alpha_2$ coverage without requiring independence of the two inference steps. In the simple AR(1) version, its center and conditional standard error are

$
\widetilde\beta(\rho)=\widehat\beta-a(\widehat\rho-\rho),\qquad
s_Q=\frac{\sigma_u\sqrt{1-\delta^2}}{\sqrt{S_{xx}}}.
$

For $\delta<0$, the center declines linearly with $\rho$. If $C_\rho=[\rho_L,\rho_U]$, an equal-tailed conditional interval therefore yields union endpoints

$
\left[\widetilde\beta(\rho_U)-z_{1-\alpha_2/2}s_Q,
\ \widetilde\beta(\rho_L)+z_{1-\alpha_2/2}s_Q\right].
$

This is computationally convenient: the extremes occur at endpoints, while a graph over $\rho$ shows exactly which persistence assumptions support predictability. Nuisance variances and covariance are replaced by consistent estimates in actual applications.

A plain Bonferroni union can be conservative. The refinement numerically chooses asymmetric lower- and upper-tail errors for the persistence interval to control each slope-interval tail uniformly over a grid of $c$. Table 2 calibrates a 90% two-sided slope interval, corresponding to two 5% one-sided tests, with conditional slope error $\alpha_2=0.10$. Calibration uses $c\in[-50,5]$. For example, $\delta=-0.95$ gives persistence tail errors 0.055 and 0.100; $\delta=-0.75$ gives 0.065 and 0.190. These are refined calibrated errors, not an ordinary choice satisfying $\alpha_1+\alpha_2=0.10$.

The calibration guarantees the reported asymptotic size on the numerical grid, subject to simulation accuracy and maintained model conditions. It is not an exact finite-sample guarantee for every persistence process or a proof of uniform validity over arbitrarily explosive roots. The paper itself shows residual conservatism in some regions and small-sample over-rejection in others.

The separate companion note, *Implementing the econometric methods in “Efficient tests of stock return predictability”*, contains DF-GLS confidence-belt lookup tables and a step-by-step nuisance-estimation recipe. It is referenced but not included in this PDF, and a filename search of the local Finance library found no separate matching guide. Therefore, the supplied source alone does not contain every numerical lookup needed to reproduce the exact published refined intervals. An implementation must obtain those tables or regenerate and validate the simulated confidence belts; ordinary unit-root critical values cannot substitute for them.

## Higher-order dynamics and robustness assumptions

Appendix A writes

$
x_t=\gamma+\rho x_{t-1}+v_t,\qquad b(L)v_t=e_t,
$

where $b(0)=1$, $b(1)\ne0$, and the short-run component is stationary. This gives the augmented regression

$
\Delta x_t=\tau+\theta x_{t-1}+\sum_{j=1}^{p-1}\psi_j\Delta x_{t-j}+e_t,
\qquad\theta=(\rho-1)b(1).
$

The innovation vector is a martingale difference sequence with constant unconditional covariance and finite fourth moments, and $E[x_0^2]<\infty$. Conditional heteroskedasticity is permitted within those restrictions. Arbitrary structural breaks, infinite fourth moments, and unrestricted changes in unconditional variance are outside the stated robustness result.

Let $\omega=\sigma_e/b(1)$ be the long-run scale and $\sigma_v^2=E[v_t^2]$. Define $a_p=\sigma_{ue}/(\sigma_e\omega)$. The corrected statistic is

$
Q_p(\beta_0,\rho)=\frac{
\sum_t\widetilde x_{t-1}[r_t-\beta_0x_{t-1}-a_p(x_t-\rho x_{t-1})]
+\frac T2a_p(\omega^2-\sigma_v^2)}
{\sigma_u\sqrt{1-\delta^2}\sqrt{S_{xx}}}.
$

The slope center is its numerator with the $\beta_0$ term omitted, divided by $S_{xx}$. Both the long-run scaling and additive correction are necessary when short-run dynamics are present. Applying the AR(1) formula after selecting $p>1$ is not the appendix's procedure. When $b(1)=1$ and $\omega^2=\sigma_v^2=\sigma_e^2$, the simpler statistic is recovered.

The proof uses joint weak convergence of predictor sums and predictor-innovation products. Short-run serial dependence adds the $\tfrac12(\omega^2-\sigma_v^2)$ term to a sample-product limit. Subtracting the corresponding bias term cancels that nuisance component, while removing innovation correlation leaves a normal standardized component. Appendix B extends these limits to local alternatives and obtains power expressions as expectations over the limiting predictor process.

## Simulation design and what the numerical evidence establishes

Local power curves are approximated by 20,000 Gaussian AR(1) realizations with $T=500$, $\rho=1+c/T$, predictor innovation variance one, and zero predictor drift. Simulated demeaned second moments approximate $\kappa_c$ and innovation products approximate $\tau_c$. The displayed power comparisons use $c=-2,-20$ and $\delta=-0.95,-0.75$, with both innovation variances normalized to one.

For known persistence with $c=-2$ and $\delta=-0.95$, the conventional correctly calibrated t-test reaches 50% power at local slope parameter $b=4.8$, compared with $b=1.8$ for Q. Because slopes scale as $1/T$, their sample-size comparison is 4.8/1.8, approximately 2.7, rather than its square. The t-test asymptotically needs about 170% more observations in this comparison. For feasible Bonferroni procedures, the analogous ratio is 1.24, or 24% more observations for Bonferroni t than Bonferroni Q.

The power gain has several sources. At $c=-2,\delta=-0.95$, changing ADF to DF-GLS contributes a sample-size ratio 1.03, while changing t to Q contributes 1.20. At $c=-20$, the respective contributions are 1.07 and 1.03. Refinement of the Bonferroni union is especially important for Q: the unrefined/refined sample-size ratios are 1.62 at $c=-2$ and 1.55 at $c=-20$. These are specific local asymptotic comparisons, not universal reductions in data requirements.

Finite-sample size uses 10,000 replications for each combination of $T=50,100,250$, $c=0,-2,-20$, and $\delta=-0.95,-0.75$. Set $\beta=0$, both intercepts zero, innovation variances one, and $x_0=0$. Draw bivariate Gaussian innovations, generate the predictor and returns, and test the positive alternative at nominal 5%.

| Design | Conventional t rejection | Bonferroni t | Bonferroni Q | Sup-bound Q |
|---|---:|---:|---:|---:|
| $T=250,c=0,\delta=-0.95$ | 41.1% | 5.1% | 5.1% | 5.1% |
| $T=250,c=-2,\delta=-0.95$ | 27.2% | 4.1% | 4.6% | 0.1% |
| $T=100,c=-2,\delta=-0.95$ | 28.3% | 4.7% | 6.4% | 0.2% |
| $T=50,c=-20,\delta=-0.95$ | 9.6% | 4.8% | 11.7% | 0.0% |

The conventional t-test can badly over-reject. Refined Q is much improved, but at $T=50$ its size can exceed twice nominal. For the studied cases with $T\ge100$, its maximum rejection is 6.4%. Sup-bound Q becomes extremely conservative away from the unit root, explaining its weak power.

Additional experiments use Student t innovations with five degrees of freedom and alternative initial conditions, including stationary draws and $x_0=\pm2$ for $c=-20$. Results are described as broadly similar or more conservative, but full tables are not provided. The text calls the t distribution's excess kurtosis nine; for five degrees of freedom, total kurtosis is nine and excess kurtosis six. This terminology error should not alter the stated degrees of freedom used to reproduce the experiment. Random seeds, numerical grid spacing, and every confidence-belt interpolation setting are not reported.

## Historical data and exact evaluation specifications

The annual S&P series uses Shiller data before 1926 and Global Financial Data afterward, with underlying data from 1871–2002. The analyzed long sample starts in 1880 because the smoothed-earnings construction needs earlier history. CRSP NYSE/AMEX value-weighted returns are examined at annual, quarterly, and monthly frequencies for 1926–2002, through 1994, and from 1952 onward.

Dividend-price is trailing-year dividends divided by current price. Earnings-price uses a trailing ten-year average of earnings divided by price. Because CRSP earnings are unavailable, the S&P earnings-price ratio predicts the CRSP return series too. Earnings are quarterly from 1935 and annual before then; the authors assign each quarterly or annual value to months within that period rather than interpolate monthly earnings. This construction is not accompanied by a full historical earnings-release lag protocol, so real-time trading availability should not be presumed.

Excess returns use one-month bills for monthly data, three-month bills for quarterly data, and quarterly rollover of three-month bills for annual data. Earlier S&P risk-free data are extended using commercial paper rates. In the post-1952 sample the additional predictors are the three-month bill rate and Moody's Aaa corporate yield minus the one-month bill rate. Returns and predictors are expressed in logs following the authors' convention. The source does not fully specify yield compounding and raw-data transformation details for independently rebuilding every interest-rate series.

BIC selects predictor AR order from one through a maximum of four for annual, six for quarterly, and eight for monthly data. Most selected orders are one; the long-sample S&P dividend-price series selects three, full-sample monthly CRSP dividend-price selects two, and post-1952 quarterly short rate selects four. Automatic imposition of AR(1) would therefore modify some findings.

Table 4 reports 123 annual S&P observations and 77 annual, 305 quarterly, and 913 monthly CRSP observations for the full analyses. Post-1952 counts are 51, 204, and 612. Counts should be reproduced directly, not inferred by multiplying the number of calendar years by frequency.

## Empirical findings and their conditional interpretation

Table 4's quarterly full-sample dividend-price root interval is [0.957,1.007] with innovation correlation -0.942; smoothed earnings-price has [0.939,1.000] and correlation -0.986. Strongly negative correlation makes persistence-related size distortion material. By contrast, post-1952 quarterly short-rate and yield-spread correlations are -0.095 and -0.100, small enough that the pretest supports conventional inference despite persistent levels.

Table 5 reports slopes normalized by $\sigma_e/\sigma_u$. These numbers are unitless normalized coefficients, not return percentages or direct portfolio profit forecasts. For a negative slope, its absolute magnitude is the relevant standard-deviation scale comparison; a standard deviation itself cannot be negative.

Selected full-sample 90% refined Bonferroni Q intervals are:

| Return series and predictor | OLS normalized slope | Conventional t | Q interval |
|---|---:|---:|---|
| Annual S&P dividend-price | 0.093 | 1.967 | [-0.033, 0.114] |
| Annual S&P earnings-price | 0.131 | 2.762 | [0.042, 0.224] |
| Annual CRSP dividend-price | 0.125 | 2.534 | [0.014, 0.188] |
| Annual CRSP earnings-price | 0.169 | 2.770 | [0.042, 0.277] |
| Quarterly CRSP dividend-price | 0.034 | 2.060 | [-0.009, 0.044] |
| Quarterly CRSP earnings-price | 0.049 | 2.908 | [0.010, 0.066] |
| Monthly CRSP dividend-price | 0.009 | 1.706 | [-0.005, 0.010] |
| Monthly CRSP earnings-price | 0.014 | 2.662 | [0.002, 0.018] |

Earnings-price excludes zero across these frequencies; dividend-price does so only for annual CRSP, not annual S&P or quarterly/monthly CRSP. The Bonferroni t intervals contain zero in every full-sample row, illustrating the empirical importance of power rather than a contradiction in the data.

For 1952–2002, quarterly dividend-price and earnings-price Q intervals are [-0.010,0.030] and [-0.012,0.042]; monthly intervals are [-0.004,0.010] and [-0.004,0.012]. None excludes zero. If persistence is restricted to at most one, the dividend-price lower bounds become positive: 0.020 annually, 0.005 quarterly, and 0.001 monthly. That conclusion depends on the additional nonexplosiveness restriction, which the data's persistence confidence intervals do not impose themselves.

Post-1952 short-rate Q intervals are [-0.084,-0.004] quarterly and [-0.030,-0.006] monthly. Yield-spread intervals are [0.006,0.158] and [0.020,0.072]. Annual intervals include zero for both, consistent with low precision and the small annual sample. Thus a blanket statement that interest rates predict at every sampling frequency would overstate the table.

Excluding observations after 1994 generally strengthens evidence, especially for earnings-price, as valuation ratios subsequently drift to historically low levels while returns remain high. The authors interpret changing sample moments through persistence-aware asymptotics rather than treating eight additional annual observations as negligible by default. This does not establish a permanent economic mechanism or stable coefficient beyond the studied period.

Figures 4–5 make the role of nuisance assumptions visible: quarterly full-sample dividend-price supports rejection only below roughly $\rho=0.988$, while post-1952 quarterly dividend-price supports it below about 1.004. The union interval nevertheless includes zero whenever the supported persistence range extends into nonrejection regions. Selecting only the favorable portion afterward would invalidate the intended robust inference.

## Implementation takeaways and limits

A reconstruction should archive the exact series, sample endpoints, return convention, earnings smoothing, predictor timing, selected AR orders, estimated covariance quantities, DF-GLS statistic, persistence confidence belts, and slope intervals. Keep the simple AR(1) formula distinct from the higher-order correction. Verify that Q approaches the conventional statistic as innovation correlation approaches zero, that the correction vanishes when no short-run dynamics remain, and that negative-correlation slope bounds move in the correct direction as persistence changes.

Use the supplied tables to validate a regenerated procedure before interpreting new data. The Monte Carlo design provides useful size checks, including a deliberately difficult $T=50$ case. Do not substitute a generic normal interval around an OLS point estimate: the robust interval can be asymmetric around that estimate, and the OLS estimate can even lie outside it.

The method's contribution is efficient inference under a specified persistent-regressor model. It does not solve real-time data availability, broad predictor data mining, structural breaks, multiple simultaneous predictors, portfolio implementation, or stability in later decades. The practical lesson is to expose which persistence values and distributional assumptions sustain a predictability claim, rather than report significance without its nuisance-parameter dependence.
