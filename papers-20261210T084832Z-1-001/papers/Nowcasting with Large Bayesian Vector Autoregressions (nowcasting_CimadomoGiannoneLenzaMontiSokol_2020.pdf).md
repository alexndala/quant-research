# Nowcasting with Large Bayesian Vector Autoregressions

Jacopo Cimadomo, Domenico Giannone, Michele Lenza, Francesca Monti, and Andrej Sokol, manuscript dated May 31, 2020. [Source PDF](<../../Finance/nowcasting_CimadomoGiannoneLenzaMontiSokol_2020.pdf>). The complete twenty-seven-page manuscript contains methodology, the release-calendar table, five figures, and references. No supplementary appendix or runnable code is included in this file. Page pointers refer to PDF/manuscript pages, which coincide.

## Why this matters

A macroeconomic forecast must be updated when new data arrive, even though GDP is quarterly, many indicators are monthly, publication dates differ, and the most recent observations are missing or revised. A standard balanced quarterly VAR discards information that arrives before a quarter is complete. The paper compares three ways of incorporating that information while retaining Bayesian VAR shrinkage and conditional scenario analysis.

Its empirical result is that three mixed-frequency BVAR implementations produce GDP nowcasts broadly comparable to the New York Fed’s dynamic-factor nowcasts over 2005–2018Q1, with improvements as information accumulates. The methods also support joint predictive distributions, impulse responses, and conditional policy-rate paths. This is a forecasting-method comparison and a set of illustrative policy applications, not a test of trading profitability or an identified estimate of optimal monetary policy.

The innovative component is the comparison and operational integration of state-space, blocked, and cube-root approaches under broadly aligned priors and real-time information sets. Bayesian shrinkage, simulation smoothing, blocking, and low-to-high-frequency mappings each have earlier antecedents cited in the source. The manuscript does not claim to invent all those components.

## Common Bayesian VAR foundation

For a vector of $N$ variables, the underlying VAR is

$
X_t=A_0+\sum_{s=1}^{p}A_sX_{t-s}+e_t,\qquad e_t\sim N(0,\Sigma).
$

Equation (1) prints an unlagged $A_1X_t$ term; the subsequent discussion and lagged VAR construction make clear that the intended first term is $A_1X_{t-1}$. The models have constant coefficients and Gaussian, time-invariant innovation covariance. The source does not introduce stochastic volatility or an explicit pandemic regime.

The innovation prior is inverse Wishart with diagonal scale $\Psi$ and $d=N+2$ degrees of freedom. Under the source’s parameterization, $\mathbb E\Sigma=\Psi/(d-N-1)=\Psi$. Diagonal scale entries are univariate autoregression residual variances. The intercept has a flat prior. Minnesota means set the first own lag to one and other coefficients to zero, except that PMI and the uncertainty index are centered as stationary variables with zero first-lag means.

Lag variances decay as $1/s^2$. The global scale $\lambda$ controls shrinkage. A sum-of-coefficients prior, imposed with dummy observations, encourages own-lag sums of one and cross-lag sums of zero, with tightness $\mu$. Both $\lambda$ and $\mu$ are drawn from posterior distributions rather than fixed by a single empirical-Bayes choice. Diffuse hyperpriors and the detailed sampler are delegated to Giannone, Lenza, and Primiceri (2015); their numerical forms are not reproduced here.

There is an indexing inconsistency in printed Eq. (3). It gives a conditional coefficient covariance proportional to $\lambda^2\Sigma_{ih}/(s^2\Psi_{ii})$ for matching regressor indices and lags, whereas the surrounding explanation uses $\Sigma_{ii}/\Psi_{jj}$. Under the usual natural-conjugate row covariance, the consistent regressor-scaled expression is

$
\operatorname{Cov}[(A_s)_{ij},(A_s)_{hj}\mid\Sigma]=\frac{\lambda^2\Sigma_{ih}}{s^2\Psi_{jj}}.
$

This is an explicit correction based on covariance symmetry and the stated matrix-normal structure, not a verbatim reproduction of Eq. (3). With the printed $\Psi_{ii}$ denominator, swapping $i$ and $h$ can change the supposed covariance. A reproduction should check the authors’ implementation rather than copy that index mechanically.

Posterior hyperparameter uncertainty is included conditional on the chosen model. The stronger introductory claim that forecasts reflect all uncertainty should be read with care: lag lengths, variable list, frequency representation, and several other modeling choices are fixed and are not integrated over.

## Approach 1: latent monthly variables, SS-BVAR

The state-space BVAR operates at monthly frequency on the eighteen-variable system with seventeen monthly lags. Quarterly variables have latent monthly counterparts, observed only at the quarter-end month. Ragged-edge and internal missing observations are handled through the measurement system and a Kalman simulation smoother.

Estimation begins with spline interpolation of quarterly data to construct a preliminary complete monthly panel. This panel supplies initial conditions and prior scaling, rather than permanently filling every missing value. Initial states have means equal to the first seventeen monthly observations in that preliminary panel. Their prior variance is zero for observed entries and $\Psi_{ii}$ for interpolated entries.

Starting at prior-mean parameters, the sampler repeats three blocks: draw a complete monthly dataset conditional on parameters with the Durbin–Koopman simulation smoother; draw $\lambda$ and $\mu$ conditional on completed data; then draw VAR coefficients and covariance conditional on hyperparameters and completed data. Missing observations are consequently integrated through posterior draws rather than treated as known spline values throughout estimation.

The manuscript does not provide a complete measurement matrix for quarterly flow aggregation, spline boundary rules, chain lengths, burn-in, thinning, convergence diagnostics, or the precise univariate AR specification used for scaling. GDP and investment are flows, so whether the latent monthly concept is a quarterly-equivalent observation or a monthly flow sum/average is substantive. A replication must state its temporal-aggregation definition; the brief statement that quarterly observations are missing in the first two months is not a complete measurement equation for every economic quantity.

The seventeen-month lag choice is intended to align the information span with the other approaches’ five quarterly lags. With eighteen variables, there are 5,508 lag coefficients before intercepts and covariance parameters, a calculation from the stated dimensions. Shrinkage is therefore central rather than optional given the roughly 1986-onward estimation history.

## Approach 2: blocking monthly observations into quarterly variables

B-BVAR treats each monthly indicator as three quarterly variables, corresponding to first-, second-, and third-month values. A vector containing $Q$ quarterly series and $M$ monthly series has dimension $Q+3M$. In the stated dataset $Q=4$ and $M=14$, giving 46 quarterly variables. The model uses five quarterly lags, or 10,580 lag coefficients before intercepts, again calculated from the source dimensions.

This representation avoids estimating a complete history of latent monthly GDP during parameter estimation. The balanced historical blocked system can be treated as a conventional quarterly VAR. Within a current quarter, observations arrive for different month-specific entries and conditional forecasting still uses Kalman filtering and simulation smoothing. Blocking does not eliminate the need to condition on missing current observations.

The coefficient and covariance priors follow the shared specification. In addition, B-BVAR uses a dummy-initial-observation prior intended to accommodate cointegration, with its tightness set to one. The manuscript explicitly states this additional prior for B-BVAR, so the approaches’ priors are aligned only to the extent possible, not literally identical.

Blocking is less parsimonious in the number of series but permits distinct relationships for different months within a quarter. The same monthly indicator can have different coefficients depending on its within-quarter position. This flexibility is not evidence that every additional coefficient is estimated precisely; the prior controls a much larger parameter space. The article does not publish a block-by-block posterior coefficient table or a sensitivity study of lag selection.

## Approach 3: recovering a monthly representation from a quarterly VAR

CR-BVAR first estimates an eighteen-variable quarterly VAR with five lags and the same quarterly prior choices as B-BVAR. In companion form, $Y_q=\Phi Y_{q-1}+\nu_q$, where $\Phi$ has dimension $90\times90$ and $\Omega=\operatorname{Var}(\nu_q)$ contains the quarterly innovation covariance in its leading block.

The proposal seeks a monthly transition $B$ satisfying $B^3=\Phi$. For a diagonalizable $\Phi=VDV^{-1}$, construct a cube root through eigenvalue roots and recombine. Real eigenvalues receive their real cube roots. Complex-conjugate pairs must be given conjugate roots so the resulting transition remains real. With $k$ conjugate pairs, the manuscript describes $3^k$ possible real mappings and selects the least oscillatory roots, those with smallest arguments. Checking the Kalman likelihood is offered as a more expensive alternative; the authors say it selected the same roots in cases they tried.

Monthly input variables are transformed into quarterly-equivalent concepts before estimation and filtering. In this dataset that means three-month moving averages of monthly variables, taken before logs where logs are used. The mapping is exact as a change of sampling frequency for appropriate stock variables. For flows, the authors acknowledge a noninvertible moving-average component in growth rates and thus misspecification from imposing a pure autoregressive representation.

The covariance mapping requires particular care. Iterating a genuine monthly state equation $Y_m=BY_{m-1}+\eta_m$ with independent innovations and covariance $Q_m$ necessarily gives

$
\Omega=Q_m+BQ_mB'+B^2Q_m(B^2)'.
$

The source instead gives a reduced leading-block formula in Eq. (14), $\operatorname{vec}(\Sigma_{\epsilon,m})=(I+A\otimes A)^{-1}\operatorname{vec}(\Sigma_\epsilon)$, with $A=B_{11}^2-B_{11}(\sum_{i=2}^{p}B_{i1})^{-1}\sum_{i=2}^{p}(B^2)_{i1}$. The block-square notation must refer to blocks of $B^2$ consistently with its derivation; it is not safe to replace them with elementwise squares. The manuscript does not supply the full derivation of this reduction.

There is a further consistency concern if its monthly innovation covariance is interpreted literally as having nonzero entries only in the leading block, as in its displayed Eq. (8). For a standard quarterly companion matrix with $p>1$, lower state coordinates shift deterministically at quarter boundaries. With a positive-semidefinite monthly covariance, the three terms in the general identity above are all positive semidefinite; lower quarterly innovation variance can be zero only if the corresponding lower rows of $BQ_m^{1/2}$ and $B^2Q_m^{1/2}$ vanish. A generic cube root does not satisfy that restriction. Thus a reader should not assume the displayed monthly covariance sparsity and an arbitrary real cube root automatically define a valid stochastic embedding of the quarterly companion system.

This is a validation requirement and a limitation of the printed specification, not an independently reproduced failure of the authors’ unpublished code. Before using CR-BVAR, verify $B^3=\Phi$, realness, stability where required, symmetry and positive semidefiniteness of the recovered covariance, and the full three-step covariance identity in the state representation actually used. If the method reinterprets latent lag states as filtered quantities rather than literal historical values, that interpretation and its measurement equation must be made explicit. The paper does not resolve all these implementation questions.

The source describes a computational shortcut for diagonalizable $A=P\Lambda P^{-1}$: factor the inverse of $I+A\otimes A$ using $P\otimes P$ and the diagonal $I+\Lambda\otimes\Lambda$. This reduces the cost of solving an $N^2$ covariance system. It does not ensure a valid covariance or a unique root by itself.

## Data universe, transformations, and real-time availability

All three methods use eighteen U.S. series with histories available from October 1986 in each reconstructed vintage. Table 1 identifies the inputs and indicative release delays relative to reference-period end:

| Series | Frequency | Model scale | Source identifier | Indicative delay |
|---|---|---|---|---:|
| Economic policy uncertainty | Monthly | Level | USEPUINDXM | 3 days |
| Manufacturing PMI | Monthly | Level | NAPM, subsequently Haver | 3 days |
| Payroll employment | Monthly | Log | PAYEMS | 7 days |
| Unemployment rate | Monthly | Level | UNRATE | 7 days |
| Average weekly hours | Monthly | Log | AWHNONAG | 7 days |
| Industrial production | Monthly | Log | INDPRO | 17 days |
| CPI | Monthly | Log | CPIAUSL | 18 days |
| Business loans | Monthly | Log | BUSLOANS | 26 days |
| Housing starts | Monthly | Log | HOUST | 27 days |
| Real GDP | Quarterly | Log | GDPC1 | 28 days |
| Investment | Quarterly | Log after deflation | FPI | 28 days |
| GDP deflator | Quarterly | Log | GDPDEF | 28 days |
| Compensation per hour | Quarterly | Log after deflation | COMPNFB | 28 days |
| Consumption | Monthly | Log after deflation | PCE | 30 days |
| PCE price index | Monthly | Log | PCEPI | 30 days |
| Real disposable income | Monthly | Log | DSPIC96 | 30 days |
| Fed funds rate | Monthly | Level | FEDFUNDS | 0 days |
| Baa–10-year Treasury spread | Monthly | Level | BAA10YM | 0 days |

Higher-frequency observations are averaged monthly. Investment and compensation are deflated by the GDP deflator, and consumption by its own price index. The prose sometimes says compensation per employee, whereas Table 1 specifies compensation per hour and COMPNFB. Exact replication should follow and verify the actual underlying series, not silently treat these distinct concepts as interchangeable.

Release timing is staggered: uncertainty and PMI arrive early, labor reports on the first Friday, production and prices midmonth, and expenditure/GDP information later. Table 1’s delays are indicative and based on the 2017 calendar. The evaluation claims reconstructed exact Friday information sets from early 2005 through 2018Q1. Those must use actual historical release dates and revisions, not apply the 2017 delay table mechanically to every year. The source does not include the full vintage database or explain every revision source and holiday convention.

## Forecast evaluation design

At each Friday vintage the models produce a predictive distribution for current-quarter real GDP growth. Point nowcasts are predictive medians. Evaluation covers 2005–2018Q1. Week 1 contains the quarter’s first Friday; week 14 contains the following quarter’s first Friday and therefore serves both as a late nowcast for the old quarter and the first nowcast for the next. January 7, 2005 and April 1, 2005 illustrate the convention.

Benchmarks are historical New York Fed Staff DFM nowcasts, a quarterly-only BVAR corresponding to CR-BVAR’s initial quarterly estimation, and a univariate GDP AR(2). The New York Fed nowcasts are taken from its historical website, rather than rerunning an identical dataset and estimation procedure under a new DFM. This is a comparison with that operational forecast history, not a controlled experiment isolating only the model class while holding every input constant.

Point accuracy is summarized by RMSE separately for each week of a quarter. Density accuracy uses mean log predictive density evaluated at the realized GDP outcome. The log score is $N_h^{-1}\sum_t\log p(y_{t+h}\mid\mathcal I_t,M)$; larger, less negative values are better. Historical New York Fed density nowcasts were unavailable, so that model is omitted from density-score comparisons.

The manuscript does not clearly identify the GDP evaluation vintage—first release versus later revised value—or provide numerical weekly error tables, exact growth annualization, posterior density-evaluation code, forecast-origin re-estimation schedule, estimation-window rule, or MCMC draw counts. Histories begin in 1986, but the text does not fully specify every rolling-versus-expanding sample choice. These missing details prevent exact reconstruction of the published score curves from the PDF alone.

## Accuracy results and their numerical precision

Figure 1 is the primary comparison; its values are graphical rather than tabulated. At the first weeks, RMSEs are approximately 2.4–2.7 in the figure’s GDP-growth units. By week 14 the mixed-frequency models are roughly 1.5–1.8, versus around 1.9 for the quarterly BVAR and 2.3 for AR(2). These are visual approximations, not exact estimates. The manuscript does not clearly print a unit/annualization label beyond GDP growth, so it would be inappropriate to claim more numerical precision.

B-BVAR and CR-BVAR generally improve as releases accumulate and are broadly comparable with the New York Fed line. SS-BVAR has a marked deterioration around week 5, attributed to 2009Q1 and 2009Q2. This is an episode-specific failure mode, not a uniformly smoother or superior result. Quarterly benchmarks become relatively uninformative by the middle of the second month because they cannot condition on incomplete within-quarter monthly information in the same way.

Average log scores start around −2.4 to −2.6 and improve toward approximately −1.8 to −2.1 for the mixed-frequency models late in the quarter. B-BVAR appears strongest at the final dates, while SS-BVAR shows a sharp early-quarter dip. The quarterly BVAR’s improvement at week 14 reflects availability of full-quarter financial and survey observations. The paper reports neither formal predictive-accuracy tests nor confidence intervals for RMSE or score differences, so “comparable” is a descriptive result, not a demonstrated statistical equivalence or strict ranking.

## The three policy illustrations

The 2020 exercise extends beyond the main evaluation sample. Figure 2 shows sequential 2020Q1 GDP nowcasts and B-BVAR predictive distributions through the preliminary GDP release on April 29. Forecasts fall sharply when March information starts arriving in early April. The preliminary release is below the central forecast, though inside the displayed plausible range. The fan uses percentile shading covering 99% around the median, while the lower panel attributes revisions to existing-data revisions and new real, nominal, and financial releases. The source does not print all release-specific surprises or the complete news-decomposition formula.

Figure 3 compares joint annual GDP-growth and PCE-inflation distributions at January 31, April 10, and May 22, 2020. The May 22 GDP median is about −5.3% for 2020, with most PCE-inflation probability in negative territory and substantially greater dispersion. These are forecasts made at those historical dates, not realized 2020 outcomes or evidence that the Gaussian model was calibrated correctly through the pandemic.

Figure 4 gives generalized impulse responses to a one-standard-deviation GDP innovation. B-BVAR has 68% posterior credible intervals; CR-BVAR and SS-BVAR median responses are rescaled to the same impact GDP response. Consumption, investment, and real compensation rise, unemployment falls for about twelve quarters, price indices rise, and the policy rate tightens for about three years. Loans increase persistently while credit spreads and uncertainty fall briefly. Responses are displayed quarterly out to roughly forty quarters.

These generalized responses equal a recursively identified perturbation with GDP ordered first, or a covariance-weighted combination of underlying shocks. They are not an identified pure exogenous GDP demand shock. Inflationary comovement suggests an important demand component, but does not establish a unique causal decomposition. The manuscript itself explains the response as a mixture of historical structural drivers.

Finally, the 2008 policy exercise forecasts the 2008Q4 fed funds rate using each of 52 weekly vintages during 2008. Observations of the policy rate in 2008Q4 are deliberately treated as missing even when they become available. Other contemporary data condition the counterfactual distribution. Thus the experiment asks what rate is compatible with the model’s historical policy relations and current information, rather than simply forecasting an observed series using its own latest values.

Figure 5 shows the mixed-frequency distribution shifting toward low or negative rates earlier than the quarterly BVAR. It is more responsive and more variable across releases. Negative mass is unconstrained model output; it is not an observed policy rate, an independently estimated shadow-rate term structure, or a welfare-optimal recommendation. The historical rule and constant-parameter structure remain assumptions. No exact numerical crossing dates or credible probabilities are tabulated.

## Reproducibility limits and operational takeaway

The paper gives enough information to reconstruct the broad three-model architecture, eighteen-series universe, lag choices, weekly evaluation convention, and illustrative conditioning exercises. Exact reproduction still requires the historical vintage panel, frequency measurement equations, hyperpriors and sampler details from cited work, validated cube-root covariance treatment, evaluation-vintage choice, and numerical forecast outputs.

A disciplined implementation should preserve each Friday’s actual information set, distinguish missing releases from genuine zero values, keep interpolation initialization separate from posterior imputation, and check all covariance matrices before filtering. For CR-BVAR, test both transition and covariance aggregation identities. For all approaches, report convergence diagnostics and runtime: the paper motivates rapid updates but supplies no timing benchmarks proving a specific deployment latency.

The practical contribution is that a shrinkage VAR can be used for incoming-data monitoring and conditional scenarios within one probabilistic framework. Its success here is evidence about historical nowcast accuracy with a specified information flow. It does not remove uncertainty about data revisions, prior choice, structural identification, model breaks, or the validity of every printed low-to-high-frequency mapping.
