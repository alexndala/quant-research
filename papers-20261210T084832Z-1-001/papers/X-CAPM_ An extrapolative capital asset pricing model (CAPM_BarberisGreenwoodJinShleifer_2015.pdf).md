# X-CAPM: An extrapolative capital asset pricing model

Nicholas Barberis, Robin Greenwood, Lawrence Jin, and Andrei Shleifer. *Journal of Financial Economics* 115 (2015), 1–24. DOI: 10.1016/j.jfineco.2014.08.007. Source: [CAPM_BarberisGreenwoodJinShleifer_2015.pdf](../../Finance/CAPM_BarberisGreenwoodJinShleifer_2015.pdf). All 24 pages were read, including Appendices A–C. PDF and printed page numbers coincide. Equations below restate or algebraically reorganize the source; the numerical findings are calibrated model implications, not estimated causal treatment effects.

## Why this matters

Survey respondents expect high stock-market returns after recent gains, yet high valuations tend to precede low realized returns. A model matching only return predictability can miss this disagreement between stated beliefs and objective expected returns. X-CAPM generates both patterns in one consumption-and-portfolio equilibrium: some investors extrapolate recent price changes, while rational investors understand and trade against the resulting mispricing.

The innovative component is endogenous price feedback with infinitely lived, optimizing consumers. Extrapolators do not merely submit an exogenously specified noise demand. Their demands and consumption follow from preferences and subjective beliefs. Rational traders partially offset them but do not eliminate mispricing. This provides a tractable way to examine volatility, valuation predictability, consumption, and survey expectations jointly. It also produces clear failures: negative price-change autocorrelations even at short horizons, an insufficient equity premium, and too much consumption/return comovement. Those failures constrain applications to actual strategy design.

## Economy, beliefs, and units

There is a risk-free asset in perfectly elastic supply at a fixed interest rate $r$, and one risky asset in fixed per-capita share supply $Q$. Its dividend flow per share follows an arithmetic Brownian motion:

$
dD_t=g_Ddt+\sigma_Dd\omega_t.
$

The dividend is a level, not a growth rate. The stock price $P_t$ is endogenous. Arithmetic dividends, exponential utility, and an exogenous interest rate are deliberate tractability assumptions. They permit negative dividends, prices, consumption, or wealth on some paths; they are not a globally positive representative-agent endowment economy.

A fraction $\mu$ of investors is rational; the remaining $1-\mu$ extrapolates. Both have constant absolute risk aversion $\gamma$, discount rate $\delta$, and objective

$
\max_{C^i,N^i}E^i_0\int_0^\infty -\frac{e^{-\delta t-\gamma C^i_t}}{\gamma}\,dt,
\qquad i\in\{e,r\}.
$

Here $C^i$ is consumption flow, $W^i$ wealth, and $N^i$ the number of risky shares held, not a portfolio weight. Their budget equations are

$
dW^i_t=(rW^i_t-C^i_t+N^i_t(D_t-rP_t))dt+N^i_t\,dP_t.
$

The model does not impose short-sale, leverage, or wealth-nonnegativity constraints on these optimal share positions. Risky shares clear through $\mu N^r_t+(1-\mu)N^e_t=Q$.

Sentiment is an exponentially weighted history of price changes:

$
S_t=\beta\int_{-\infty}^{t}e^{-\beta(t-s)}dP_s,
\qquad dS_t=-\beta S_tdt+\beta dP_t,\quad \beta>0.
$

It is price changes, not percentage returns or dividend growth, that investors extrapolate. The continuous-time sentiment has units of price change per unit time. Extrapolators believe

$
dP_t=(\lambda_0+\lambda_1 S_t)dt+\sigma_Pd\omega^e_t,\qquad\lambda_1>0.
$

They know the true instantaneous price volatility, which is observable through quadratic variation, but have the wrong drift. Rational investors know the actual dividend process and the extrapolators' behavior. Under benchmark beliefs $\lambda_0=0,\lambda_1=1$, extrapolators think sentiment is a random walk; in equilibrium it is mean reverting. Their plans are time consistent under their subjective probability law. The error is their law of motion, not a failure to follow their own previously optimized plans.

Appendix A also addresses a subtle consistency requirement: extrapolators know the price equation relating prices, dividends, and sentiment. To retain their incorrect price drift, they must therefore have an incorrect perceived dividend drift. With the price coefficients defined below, it is

$
g_D^e(S)=(1-\beta B)r\lambda_0+[(1-\beta B)r\lambda_1+\beta Br]S.
$

Giving them the true dividend process and the equilibrium price identity simultaneously would allow inference of the correct price process and undo the intended belief distortion.

## Equilibrium and reproducible solution

Proposition 1 gives an affine price and exponential-quadratic value functions:

$
P_t=A+BS_t+\frac{D_t}{r},\qquad
J^i(W,S,t)=-\exp[-\delta t-r\gamma W+a^iS^2+b^iS+c^i].
$

Define $k=\beta/(1-\beta B)$ and $\sigma_P=\sigma_D/[(1-\beta B)r]$. The actual dynamics are

$
dP_t=\left[-\frac{\beta B}{1-\beta B}S_t+\frac{g_D}{(1-\beta B)r}\right]dt+\sigma_Pd\omega_t,
\qquad dS_t=-k(S_t-g_D/r)dt+\beta\sigma_Pd\omega_t.
$

The relevant equilibrium branch has $0<B<1/\beta$. Consequently positive sentiment raises the price level but lowers the true subsequent expected price change. Sentiment has stationary mean $g_D/r$ and variance $(\beta\sigma_P)^2/(2k)$. For the analytical moments the paper averages over this stationary distribution; the finite-path simulations instead start sentiment at its mean.

Write $g_P^e(S)=\lambda_0+\lambda_1S$ and $g_P^r(S)=-\beta BS/(1-\beta B)+g_D/[(1-\beta B)r]$. Optimal policies are

$
N^i(S)=\frac{g_P^i(S)-rA-rBS}{r\gamma\sigma_P^2}
       +\frac{\beta(2a^iS+b^i)}{r\gamma}
       =\eta_0^i+\eta_1^iS,
$

$
C^i(W,S)=rW-\frac{a^iS^2+b^iS+c^i+\log(r\gamma)}{\gamma}.
$

The first demand term is myopic expected-excess-payoff demand; the second hedges sentiment-related investment opportunities. Omitting it changes equilibrium, even with CARA utility.

Appendix A solves the unknown coefficients in three stages. An implementable compact version of the same system is as follows. Set $H=r+2\beta-2\beta Br$. Solve the scalar equation

$
0=(1-\mu)(\lambda_1-rB)-\mu B(k+r)
-\frac{(1-\mu)\beta(\lambda_1-rB)^2}{H}
-\frac{\mu\beta B^2(k+r)^2}{H}
$

on the admissible interval $0<B<1/\beta$. Then use Appendix A's expressions

$
a^e=-\frac{(1-\beta B)^2(\lambda_1-rB)^2r^2}{2\sigma_D^2H},\qquad
a^r=-\frac{B^2(1-\beta B)^2r^2(k+r)^2}{2\sigma_D^2H}.
$

The demand formula now determines both $\eta_1$ coefficients. The remaining linear stage solves for $A,b^e,b^r$, imposing the linear-in-$S$ coefficient of each type's Bellman equation and the intercept market-clearing condition. To avoid needing a separate long list of expanded coefficients, the following polynomial identity gives those equations directly.

Let $f_i(S)=a^iS^2+b^iS+c^i$, $h_i(S)=g_P^i(S)-rA-rBS$, and $\ell_i(S)=\beta[g_P^i(S)-S]$. Substitution of the optimal policies into each Bellman equation yields

$
0=r-\delta-r[f_i+\log(r\gamma)]-r\gamma N^i h_i
 +\tfrac12r^2\gamma^2\sigma_P^2(N^i)^2
 +f_i'\ell_i+\tfrac12\beta^2\sigma_P^2[f_i''+(f_i')^2]
 -\beta r\gamma\sigma_P^2f_i'N^i.
$

Equate the coefficients of $S^2,S,1$ to zero. This is an algebraic restatement of Equations A23–A30, not a new approximation. At the linear stage also require $\mu\eta_0^r+(1-\mu)\eta_0^e=Q$. Finally solve the two constant Bellman coefficients for $c^e,c^r$. Verify slope clearing $\mu\eta_1^r+(1-\mu)\eta_1^e=0$, all polynomial coefficients, and $1-\beta B>0$ numerically. Root tolerances and solver initialization are not reported by the authors and must be recorded in a reproduction.

For $0<\mu<1$, Corollary 2 supplies sufficient existence conditions $r>\beta(\lambda_1-2)$ and $2\beta>r$. If $\mu=0$, it additionally requires $\lambda_1<2$ and $r>\lambda_1\beta$. These are sufficient conditions for this branch, not necessity statements or a proof that nonlinear equilibria cannot exist. The proof uses continuity of the scalar equation, negative quadratic value coefficients, and a nonzero coefficient in the linear equation for $A$.

The fully rational benchmark $\mu=1$ should be implemented separately:

$
P_t=-\frac{\gamma\sigma_D^2Q}{r^2}+\frac{g_D}{r^2}+\frac{D_t}{r},
\qquad dP_t=\frac{g_D}{r}dt+\frac{\sigma_D}{r}d\omega_t.
$

The minus sign on the risk compensation term is essential. In this benchmark $P-D/r$ is constant, so regressions using its variance in the denominator are undefined, not zero-coefficient empirical tests.

## Parameters and the survey calibration

Table 2 sets annual time units: $r=0.025$, $D_0=10$, $g_D=0.05$, $\sigma_D=0.25$, $Q=5$, $W^e_0=W^r_0=5000$, $\gamma=0.1$, $\delta=0.015$, $\lambda_0=0$, and $\lambda_1=1$. Initial relative risk aversion measured from the value function is $r\gamma W=12.5$. The parameter grid is $\beta\in\{0.05,0.5,0.75\}$ and $\mu\in\{0.25,0.5,0.75,1\}$. The investor fractions are sensitivity scenarios, not an empirically identified population decomposition.

For $\mu=0.25,\beta=0.5$, Equation 28 reports rounded values $B=0.99$, $A=-117.04$, $\sigma_P=19.75$, $\eta_0^e=1.54$, $\eta_0^r=15.39$, $\eta_1^e=0.51$, and $\eta_1^r=-1.54$. Its value coefficients are $a^e=-0.00122$, $a^r=-0.00128$, $b^e=-0.00731$, $b^r=0.042$, $c^e=1.63$, and $c^r=-3.47$. Rounded coefficients need not clear exactly and should not substitute for solving the system.

Appendix C estimates extrapolation using 135 Gallup observations between October 1996 and November 2011, a monthly series with gaps. It uses rescaled expected 12-month percentage market returns from Greenwood–Shleifer, multiplied by the S&P 500 index at the surveyed month's end to obtain expected price changes. The rescaling itself requires that companion data construction; this article is not a self-contained raw-survey cleaning specification.

Its discrete sentiment uses 60 past quarterly S&P price changes, weighted by normalized $e^{-\beta l/4}$, $l=0,\ldots,59$. It estimates nonlinear least squares and reports Newey–West standard errors with six monthly lags. How quarterly histories align to each monthly survey observation, and the unit normalization between a weighted quarterly change and continuous annualized sentiment, must be made explicit in code; the text does not fully resolve those implementation choices.

For a future horizon $u$, the objective rational forecast conditional on sentiment $s$ is

$
E^r[P_{t+u}-P_t\mid S_t=s]=B(1-e^{-ku})(g_D/r-s)+g_Du/r.
$

Writing $m=\beta(1-\lambda_1)$, the extrapolators' forecast is

$
E^e[P_{t+u}-P_t\mid S_t=s]
=(\lambda_0+\lambda_1s)u
+\lambda_1(\beta\lambda_0-ms)\frac{mu+e^{-mu}-1}{m^2}.
$

Use a stable limiting formula near $m=0$; for $\lambda_1=1$ it is $(\lambda_0+s)u+\beta\lambda_0u^2/2$, and at benchmark $\lambda_0=0$ it is simply $su$. Treating instantaneous drift times one year as the general finite-horizon forecast omits the sentiment-evolution term.

The Appendix reports $\hat\beta=0.49$ for the instantaneous approximation, 0.44 for the full forecast, and 0.68 when $\lambda_1$ is fixed to one; corresponding $R^2$ values are 0.77, 0.74, and 0.75. Estimated $\lambda_1$ is 1.35 or 1.32 in the unrestricted cases, not exactly one. The chosen benchmark is a simplifying calibration. At $\beta=0.5$, an annual price change starting four years ago has about $e^{-1.5}=22\%$ of the weight of the most recent annual change: the spacing of these two annual intervals is three years, not four.

## Analytical implications and proof mechanisms

Because $P-D/r=A+BS$ is an affine Ornstein–Uhlenbeck process, its lag-$u$ autocorrelation is $e^{-ku}$. The coefficient in a regression of the future price change on current $D/r-P$ is $1-e^{-ku}$. The accounting identity decomposing initial valuation into subsequent price change, dividend change, and future valuation therefore has coefficients summing to one: unpredictable dividend changes contribute zero, and the remaining two coefficients are complements. This is an exact level-based identity; it should not be silently described as a log-return regression.

Set $\sigma_S=\beta\sigma_P$. Proposition 5 gives

$
\operatorname{Var}(P_{t+u}-P_t)
=\frac{B\sigma_S}{k}\left(B\sigma_S+\frac{2\sigma_D}{r}\right)(1-e^{-ku})
+\frac{\sigma_D^2}{r^2}u,
\qquad
\operatorname{SD}(P-D/r)=\frac{B\sigma_S}{\sqrt{2k}}.
$

These follow by expanding $\Delta P=B\Delta S+\Delta D/r$, using stationary OU variance, and retaining their common-shock covariance. Treating dividend and sentiment innovations as independent would give the wrong volatility. For disjoint intervals $(0,t_1)$ and $(t_2,t_3)$, the covariance is

$
-\frac{B\sigma_S}{2k}\left(B\sigma_S+\frac{2\sigma_D}{r}\right)
(e^{-kt_2}-e^{-kt_3})(e^{kt_1}-1),\qquad t_2\ge t_1.
$

It is negative at every nonzero horizon on the admissible branch. The contemporaneous positive cash-flow shock amplifies today's price, but its weight in extrapolative beliefs immediately starts declining. Thus the model generates reversal immediately, despite bullish subjective expectations. Delayed belief updating could change that outcome, but it is not the baseline solved model.

At $\beta=0.5$, Table 3's one-year valuation predictive coefficients are 0.438, 0.504, and 0.628 as $\mu$ declines from 0.75 to 0.5 to 0.25. Four-year coefficients are 0.900, 0.940, and 0.981. Annual price-change standard deviations in Table 5 are 10 in the rational benchmark and 11.17, 13.03, and 16.86 in those three mixed economies. These are price units, not annual percentage volatility. The 50/50 economy has about 30% more annual level volatility than the benchmark.

Rational demand slopes downward with sentiment while extrapolative demand slopes upward. Rational investors resist less aggressively than a static mispricing argument might imply: optimistic extrapolators continue supporting prices for a time. CARA demand is independent of wealth, so extrapolators' eventual relative impoverishment does not eliminate their price influence. This assumption bypasses the survival problem rather than solving it generally.

Consumption provides another observational-equivalence result. Optimistic extrapolators consume more, raising aggregate consumption when valuations are high. Consumption relative to its past can therefore predict low future price changes without habit utility. Propositions 7–9 obtain these moments by expressing aggregate wealth as a drift quadratic in $S$ plus the shared Brownian innovation, then expanding consumption covariances using Gaussian OU moments. Simulating the policies above also reproduces their objects without transcribing the lengthy covariance expansions.

The equity premium in Proposition 10 is a level payoff per unit time, $[(1-rB)g_D-r^2A]/r$, including dividend and subtracting financing. Its instantaneous Sharpe ratio divides by $\sigma_P$. At $\beta=0.5,\mu=0.25$, Table 9 gives level premium 4.88 and Sharpe 0.247, compared with 1.25 and 0.125 when all investors are rational. These level premiums must not be compared directly with percentage equity premiums from market data.

## Finite-path experiment and actual numerical fit

Section 5 evaluates ratio-based statistics by simulating 10,000 paths, 200 quarters per path, with $\Delta=1/4$ year. Initialize $D_0=10$, both wealth levels at 5000, and $S_0=g_D/r$. For each independent standard-normal draw $\epsilon_{n+1}$, the same shock enters dividends and sentiment:

$
D_{n+1}=D_n+g_D\Delta+\sigma_D\sqrt{\Delta}\epsilon_{n+1},
\qquad S_{n+1}=S_n-k(S_n-g_D/r)\Delta+\sigma_S\sqrt{\Delta}\epsilon_{n+1}.
$

Then recompute $P_{n+1}=A+BS_{n+1}+D_{n+1}/r$ and $N^i_{n+1}=\eta_0^i+\eta_1^iS_{n+1}$. Wealth uses beginning-period positions and consumption but end-period dividend flow:

$
W^i_{n+1}=W^i_n+(rW^i_n-C^i_n-rN^i_nP_n)\Delta
+N^i_n(P_{n+1}-P_n)+N^i_nD_{n+1}\Delta.
$

Finally update consumption with its policy. The source uses Euler sentiment, not exact OU transitions; replacing it by an exact OU draw while retaining Euler dividends requires matching their innovation covariance and changes the reported discretization. Discard any path where dividends, price, aggregate consumption, or aggregate wealth becomes negative; roughly 1% are rejected. Whether 10,000 denotes attempted or retained paths, the random seed, initialization history for lagged statistics, and all return-aggregation conventions are not fully specified. These omissions limit exact numeric matching.

Compute every statistic separately on each retained 50-year path and average the statistics, rather than pool all paths into one time series. The comparison is postwar U.S. data from 1947–2011, using CRSP value-weighted returns, Flow of Funds household wealth, and nondurable consumption available from 1952. This is an in-sample moment comparison, not an out-of-sample forecasting contest with transaction costs and portfolio baselines.

For surplus consumption, construct $SC_t=(C_t-X_t)/C_t$, where $X_t$ is the normalized exponentially weighted mean of the previous ten quarterly consumption levels with decay $\xi=0.95$. Ten is the smallest integer capturing more than 90% of the infinite exponential weight; $1-e^{-0.95(10/4)}\simeq0.907$. Use $\mu=0.25$ for Table 10's three-$\beta$ comparison.

At benchmark $\beta=0.5$, the annual log-excess-return regression on initial log dividend yield has coefficient 0.46 and mean $R^2=0.22$, versus empirical 0.11 and 0.08. Annual $P/D$ autocorrelation is 0.84 versus 0.94. Return volatility is 2.57 times its rational-economy value and $P/D$ volatility 4.85 times, but the data column provides no direct comparable benchmark multiple.

Quarterly log-excess-return autocorrelation is minus 0.09 at one quarter versus plus 0.11 empirically; at eight quarters it is minus 0.01 versus minus 0.02. Annual consumption-growth/return correlation is 0.54 versus 0.32. Surplus-consumption/valuation correlation is 0.32 versus 0.10, and surplus consumption predicts annual returns with coefficient minus 0.88 and $R^2=0.17$, versus minus 0.77 and 0.09. Log consumption/wealth predicts returns with coefficient 0.12 versus 0.33, with mean $R^2=0.15$ versus 0.05.

The annual percentage equity premium is only 1.62%, compared with 7.97% in the comparison data; annual Sharpe is 0.30 versus 0.44. Increasing extrapolators raises volatility and risk compensation, but does not solve the equity-premium puzzle. Changing $\beta$ changes persistence and short-lag reversals more than annual level volatility, because rational investors respond more aggressively when mispricing decays quickly.

## Limits and research use

The mechanism supports joint tests of valuations, realized returns, stated expectations, and consumption; it does not justify equating survey optimism with rational expected excess return. The survey fit identifies a plausible decay scale under the specified measurement model, while the fraction of extrapolators and much of the economy are calibrated.

The most consequential restrictions are constant absolute risk aversion, wealth-independent share demand, arithmetic dividends, a constant exogenous risk-free rate, one shared fundamental shock, unrestricted trading, and no learning away the belief error. The negative-path exclusions and quarterly Euler step also matter for simulated ratios. Neither statistical uncertainty bands for every moment discrepancy nor a fully identified structural estimation are supplied. The existence argument verifies an affine equilibrium branch and does not establish global uniqueness.

For implementation, solve the equilibrium before simulating, confirm both market-clearing identities and Bellman residuals, reproduce the rational benchmark, and verify the analytic OU moments against simulation under stationary initialization. Only then compare finite-start, rejected-path ratio statistics with Table 10. A deployed valuation strategy would additionally need observable state estimation, parameter stability checks, financing and turnover costs, and genuinely held-out validation; none is established by this theoretical calibration.
