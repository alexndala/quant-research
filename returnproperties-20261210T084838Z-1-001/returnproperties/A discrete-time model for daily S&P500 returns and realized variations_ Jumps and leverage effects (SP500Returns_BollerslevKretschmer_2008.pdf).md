# A discrete-time model for daily S&P500 returns and realized variations: Jumps and leverage effects

Tim Bollerslev, Uta Kretschmer, Christian Pigorsch, and George Tauchen, *Journal of Econometrics* 150 (2009), pp. 151–166, DOI 10.1016/j.jeconom.2008.12.001. Source: [SP500Returns_BollerslevKretschmer_2008.pdf](<../../Finance/SP500Returns_BollerslevKretschmer_2008.pdf>). All 16 pages were inspected, including the equation systems, parameter tables, residual diagnostics, and simulation figures. The filename reflects the prepublication year; the inspected journal article is dated 2009.

## Why this matters

Total realized variance mixes persistent continuous variation with much less persistent jump variation. A single volatility equation can obscure which component responds to negative returns. This paper jointly models daily returns, log bipower variation, and a log relative-jump measure, then adds nonlinear contemporaneous shock dependence. Its central finding is that the familiar negative return–volatility asymmetry operates primarily through the continuous component rather than the jump component.

The model is also designed as an easily simulated auxiliary likelihood for estimating richer continuous-time systems. Its usefulness rests on a detailed empirical fit, not on a claim that its discrete-time equations uniquely identify an underlying diffusion or jump process. Forecast superiority, option pricing, and structural risk-premium estimation are proposed applications rather than completed tests here.

## Data and nonparametric measurements

The sample uses CME S&P500 index-futures transaction data from January 1, 1985 through December 31, 2004, producing 5,040 daily observations. Prices nearest each five-minute mark are selected for the most actively traded contract. Overnight returns are excluded. The daily return is therefore the intraday session's log return, not a close-to-close return including overnight risk. Return magnitudes in the reported tables use percentage units.

For five-minute log returns $r_{t,j}$, define

$
RV_t=\sum_{j=1}^{M_t}r_{t,j}^2,\qquad BV_t=\frac{\pi}{2}\sum_{j=2}^{M_t}|r_{t,j}||r_{t,j-1}|,\qquad J_t=\log RV_t-\log BV_t.
$

Under the paper's semimartingale assumptions and increasingly fine frictionless sampling, realized variance converges to integrated variance plus squared jumps, whereas bipower variation estimates integrated variance. Five-minute sampling trades measurement precision against microstructure contamination. It does not eliminate finite-sample error or make $BV_t$ an observed latent variance.

The jump measure is logarithmic relative variation, not a signed jump return, a jump count, or a binary jump indicator. Its small negative observations, caused when finite-sample $BV_t>RV_t$, are retained. No significance threshold truncates the series. This choice preserves measurement fluctuations but means the modeled $J_t$ cannot be interpreted literally as a nonnegative structural jump intensity.

Table 1 reports mean $J_t=0.0678$ and standard deviation 0.1263. Daily returns have standard deviation 1.0946%, skewness approximately −2.1655, and excess kurtosis 96.2483. Returns standardized by $\sqrt{RV_t}$ are much closer to Gaussian: standard deviation 1.0027, skewness 0.0503, and excess kurtosis −0.1497. Logs of the variation measures are persistent and roughly, but not exactly, normal. The relative-jump series is much less persistent and strongly right-skewed.

The source does not give a full trading-session calendar, contract-roll algorithm, nearest-price tie rule, treatment of bad ticks or missing intervals, or executable data-cleaning code. These are required to recreate the exact five-minute sample. Different return units shift log-variance levels and intercepts; one cannot insert decimal returns into the published percentage-unit parameterization unchanged.

## Baseline equations and lag selection

Write $b_t=\log BV_t$, $z_t=r_t/\sqrt{RV_t}$, and $d_t=1\{r_t<0\}$. Weekly and monthly log variation are averages of the previous five and 22 daily logs, respectively. Operationally define $\bar b_{k,t-1}=k^{-1}\sum_{j=1}^k b_{t-j}$; this removes an indexing ambiguity in the printed multiperiod notation.

The baseline log-bipower equation is HAR with asymmetric lagged-return effects:

$
b_t=B_t+\sqrt{h_t}u_t,
$

$
B_t=\alpha_0+\alpha_d b_{t-1}+\alpha_w\bar b_{5,t-1}+\alpha_m\bar b_{22,t-1}
+\theta_1|z_{t-1}|+\theta_2d_{t-1}+\theta_3|z_{t-1}|d_{t-1}.
$

The selected volatility-of-log-volatility specification is GARCH(1,1), without an additional level term:

$
h_t=\omega+a_h(b_{t-1}-B_{t-1})^2+\beta_hh_{t-1}.
$

The relative-jump location uses lags one and five:

$
J_t=D_t+\nu_t,\qquad
D_t=\delta_0+\delta_1J_{t-1}+\delta_5J_{t-5}
+\psi_1|z_{t-1}|+\psi_2d_{t-1}+\psi_3|z_{t-1}|d_{t-1}.
$

The return equation retains lags two and three:

$
r_t=R_t+\sqrt{RV_t}\epsilon_t,\qquad R_t=\gamma_0+\gamma_2r_{t-2}+\gamma_3r_{t-3}.
$

Schwarz BIC guides lag selection. The same selected lags are retained in the joint specifications. The PDF does not report the entire search grid, optimizer tolerances, or initialization rules. A risk-premium/GARCH-in-mean term and more flexible return-error distributions were explored but did not improve the preferred fit. Their rejection here does not establish the absence of an economic variance premium.

## Innovation distributions and joint dependence

Return shocks satisfy $\epsilon_t\sim N(0,1)$. Bipower shocks are a mixture: $N(0,1)$ with probability $1-p_u$, and $N(\mu_u,\sigma_u^2)$ with probability $p_u$. Relative-jump shocks mix a zero-mean normal-inverse-Gaussian distribution, NIG$_0(\alpha_N,\beta_N,\delta_N)$, with a positive inverse-Gaussian distribution IG$(\lambda_G,\mu_G)$, with probability $p_\nu$ for the latter. The all-real-line component accommodates measurement fluctuations and small jumps; the positive component captures a larger right tail.

For implementation, enforce $\alpha_N>|\beta_N|$, $\delta_N>0$, positive IG parameters, valid mixture probabilities, and positive GARCH scales. NIG$_0$ means the usual NIG location is chosen to offset its mean, namely $-\delta_N\beta_N/\sqrt{\alpha_N^2-\beta_N^2}$. Software libraries use different parameter conventions, so transform explicitly rather than copy the three numbers into arbitrary argument positions.

Separate equation estimates reveal residual correlations of −0.1847 between bipower and jump shocks, −0.2008 between bipower and return shocks, and only 0.0283 between jump and return shocks. Nonlinear scatter and probability-integral-transform plots show dependence beyond those correlations.

The joint model replaces the residuals by

$
b_t=B_t+\sqrt{h_t}\{u_t+g(\epsilon_t)\},\qquad
J_t=D_t+\nu_t+m(u_t)+k(\epsilon_t),
$

$
g(x)=g_1x+g_2x^2,\qquad m(x)=m_1x+m_2x^2,\qquad k(x)=k_1x+k_2x^2.
$

The transformed $\epsilon,u,\nu$ are assumed mutually independent and serially independent. Polynomial constants are fixed at zero for identification. Pairwise uncorrelated residuals alone would not establish this stronger independence assumption; the paper additionally uses PIT and nonlinear diagnostics.

The daily likelihood for observed $(b_t,J_t,r_t)$ is

$
f_t=\frac{f_\epsilon(\epsilon_t)f_u(u_t)f_\nu(\nu_t)}{\sqrt{h_t}\sqrt{RV_t}},\qquad RV_t=\exp(b_t+J_t),
$

where $\epsilon_t=(r_t-R_t)/\sqrt{RV_t}$, $u_t=(b_t-B_t)/\sqrt{h_t}-g(\epsilon_t)$, and $\nu_t=J_t-D_t-m(u_t)-k(\epsilon_t)$. The Jacobian factor is essential. The residual transformations allow full-information maximum likelihood despite contemporaneous nonlinear links. Multiple starting values are used; source code and the complete starting-value grid are unavailable.

## Preferred parameters and interpretation

Table 4 is the preferred restricted model. It sets $\theta_2=\psi_2=\psi_3=k_2=0$. The following values are enough to reconstruct the reported rounded parameterization:

| Block | Parameter values |
|---|---|
| Bipower location | $\alpha_0=-0.2351$, $\alpha_d=0.2510$, $\alpha_w=0.4476$, $\alpha_m=0.2298$ |
| Lagged asymmetry | $\theta_1=0.0489$, $\theta_3=0.1596$ |
| Contemporaneous return link | $g_1=-0.2493$, $g_2=0.1406$ |
| GARCH scale | $\omega=0.0247$, $a_h=0.0419$, $\beta_h=0.7728$ |
| Normal mixture | $p_u=0.1628$, $\mu_u=0.6149$, $\sigma_u=1.9374$ |
| Jump location | $\delta_0=0.0668$, $\delta_1=0.0426$, $\delta_5=0.0497$, $\psi_1=-0.0136$ |
| Other shock links | $m_1=-0.0200$, $m_2=0.0013$, $k_1=0.0045$ |
| Jump mixture | $p_\nu=0.0198$, $\alpha_N=41.0467$, $\beta_N=25.6054$, $\delta_N=0.2390$, $\lambda_G=0.3007$, $\mu_G=0.3264$ |
| Return location | $\gamma_0=0.0572$, $\gamma_2=-0.0323$, $\gamma_3=-0.0430$ |

For a standardized lagged return of magnitude one, the bipower location increases by 0.0489 after a positive return and by 0.2085 after a negative return. These are log-bipower effects, not percentage-point changes in annualized volatility. The relative-jump response is symmetric and slightly negative, −0.0136 per unit magnitude. Its lag coefficients are small relative to the persistent HAR combination, whose three coefficients sum to 0.9284.

The contemporaneous bipower link has negative linear and positive quadratic terms, producing stronger volatility effects for negative return shocks. The restricted model's $\theta_3$ standard error is 0.0126 and $g_2$ standard error 0.0127. The IG component is much less tightly determined: $p_\nu$ has standard error 0.0236, larger than its estimate, and $\mu_G$ has standard error 0.5295. A fitted rare-event component should not be treated as precisely identified jump-tail physics.

Unrestricted joint log likelihood is −5230.37; restricted likelihood is −5233.67. The four restrictions give reported LR statistic 6.619, so the simpler system is preferred. The source reports LR 597.67 for allowing contemporaneous dependence against the relevant joint restricted-dependence model. This is a likelihood improvement within the estimated family, not an out-of-sample performance statistic. Final residual correlations shrink to −0.0221, −0.0096, and −0.0046.

## Moment and simulation cautions

The printed mixture is not mean zero: $E[u]=p_u\mu_u$. Likewise $E[g(\epsilon)]=g_2$. Thus $B_t$ is a location predictor rather than literally $E[b_t\mid\mathcal F_{t-1}]$ without adding the shock mean. The positive IG mixture also has a nonzero mean. Centering innovations in a reproduction without adjusting intercepts changes the model.

Relatedly, the printed stationarity discussion uses simplified innovation-variance expressions that omit these nonzero means. For the stated GARCH recursion, the relevant second moment is $E[(u+g(\epsilon))^2]$, not just the variance of a presumed centered shock. With independent standard-normal $\epsilon$,

$
E[(u+g(\epsilon))^2]=(1-p_u)+p_u(\sigma_u^2+\mu_u^2)+g_1^2+3g_2^2+2g_2p_u\mu_u.
$

A direct second-moment check uses $a_hE[(u+g)^2]+\beta_h<1$. The rounded preferred values satisfy it. This check does not establish every exponential moment needed for finite unconditional levels of $BV$ or $RV$; a nonlinear log-volatility model can have additional tail-moment restrictions.

Simulation proceeds by drawing independent $\epsilon,u,\nu$, calculating $b_t$ and $J_t$ from their lagged predictors and shock links, setting $RV_t=\exp(b_t+J_t)$, and then calculating $r_t$. Update the GARCH scale using the actual location residual $b_t-B_t$, including $g$. The paper generates 105,040 days per replication, discards the first 100,000, and repeats 25,000 times, retaining 5,040 days each time. Seeds and initial states are not provided.

These are model-implied sampling intervals at fitted parameters. They do not include parameter uncertainty or constitute holdout validation. Table 5 shows a major return-tail discrepancy: observed excess kurtosis 96.2483 exceeds the simulated 95% interval of 3.2207–37.8147; return skewness −2.1648 is below −1.8996. The text understates additional misses: log-$RV$ skewness 0.5948 exceeds 0.5765, and its excess kurtosis 1.7981 exceeds 1.2418. Log-$BV$ excess kurtosis 1.4807 also exceeds 1.2464. Some jump quantiles fall outside their bands, including the 1% quantile −0.1517 versus an upper bound of −0.1548 and the 25% quantile −0.0143 versus −0.0147. Thus the prose claim that all reported quantiles lie inside is not literally supported by the table.

The model also understates some long-lag persistence in log variation, although standard-deviation-form autocorrelations fit better. Extending HAR horizons is suggested, not completed. No comparable out-of-sample GARCH/HAR forecast competition or option-pricing test is reported.

## Replication use and boundaries

Reconstruction requires the exact intraday measurements, a clear NIG/IG parameter conversion, lagged-state initialization, full likelihood including its Jacobian, and multistart estimation. Verify the published rounded simulation before attempting new forecasts. Preserve negative $J_t$, avoid accidentally including overnight risk, and distinguish conditional location from conditional expectation. Missing data-cleaning code and unrounded estimates prevent an assertion of exact numerical reproducibility from the PDF alone.

The durable result is the separation of persistent continuous volatility, less persistent relative jumps, and asymmetric shock dependence. It is useful as a structured empirical model and auxiliary score generator. Its strong in-sample fit should be read alongside extreme-tail misses, finite-sample measurement error, identification conventions, and the absence of completed forecast or pricing validation.
