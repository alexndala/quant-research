# Explaining Cointegration Analysis: Part I

David F. Hendry and Katarina Juselius, September 10, 1999 manuscript version. The supplied PDF is a 29-page explanatory paper; this note follows that version's equations, simulations, and gasoline-price example rather than importing the system analysis developed in Part II.

Source: [Cointegration_HendryJuselius1.pdf](<../../Finance/Cointegration_HendryJuselius1.pdf>). Page references match the PDF's printed numbering. All text, equations, figures, and references were inspected.

## Why this matters

A high-fit regression between two persistent price series can be statistically misleading, while differencing both series indiscriminately can discard useful long-run information. Cointegration provides a third possibility: model short-run changes together with a stationary combination of levels. The paper explains how that combination enters an equilibrium-correction model and why residual diagnostics matter more than an impressive levels-regression $R^2$.

For a researcher implementing relative-value or forecasting models, the useful distinction is between a persistent spread and an invalid regression. A genuine cointegrating error can be strongly autocorrelated. That does not license treating it as independent noise, nor does a unit-root rejection by itself establish a well-specified predictive model. The gasoline example demonstrates a large reduction in residual variance after adding dynamics while retaining nearly the same long-run relative-price relationship.

The paper is primarily pedagogical. Its contribution is an integrated explanation of nonstationarity, spurious regression, equilibrium correction, testing, and empirical diagnostics, rather than a new trading strategy or a newly identified economic anomaly. It does not report portfolio returns, transaction costs, or an executable gasoline arbitrage.

## Processes, notation, and the role of deterministic terms

Lower-case variables generally denote logs. Start with a deterministic trend plus autoregressive deviation:

$
y_t=y_0+\beta t+u_t,\qquad u_t=\rho u_{t-1}+\varepsilon_t,
$

with independent innovations of mean zero and variance $\sigma_\varepsilon^2$, normal in the basic demonstrations. For $|\rho|<1$, a properly initialized stationary deviation has variance $\sigma_\varepsilon^2/(1-\rho^2)$ and moving-average representation $u_t=\sum_{j\ge0}\rho^j\varepsilon_{t-j}$. Shocks decay. At $\rho=1$, differences are stationary but level shocks are permanent; with a finite initial condition, $u_t=u_0+\sum_{j=1}^t\varepsilon_j$. This is the basic $I(1)$ case.

Applying the lag polynomial to the trend regression gives

$
y_t=\rho y_{t-1}+\beta(1-\rho)t+\rho\beta+(1-\rho)y_0+\varepsilon_t.
$

This identity explains why an intercept changes interpretation across specifications. At a unit root, the trend coefficient in this dynamic levels equation vanishes while the intercept becomes the growth drift: $\Delta y_t=\beta+\varepsilon_t$. With no drift it becomes a pure random walk. With $|\rho|<1$ and nonzero $\beta$, the process is trend stationary, not level stationary; its deterministic trend slope is the dynamic trend coefficient divided by $1-\rho$.

Weak stationarity requires a finite constant mean, finite constant variance, and autocovariances depending only on lag. A mean break, changing innovation variance, or parameter shift can violate stationarity without being a unit root. The authors focus on stochastic-trend nonstationarity while repeatedly warning that differencing and cointegration do not repair every other source of instability.

For a random walk starting at fixed $y_0$, $E[y_t\mid y_0]=y_0$ and $\operatorname{Var}(y_t\mid y_0)=t\sigma_\varepsilon^2$. For $t>s$, the unambiguous covariance formula is $\operatorname{Cov}(y_t,y_s)=s\sigma_\varepsilon^2$, and correlation is $\sqrt{s/t}$. At lag $k$, correlation is $\sqrt{1-k/t}$. This clarifies the source's mixed time-index notation around equations 15–16.

A Gaussian random walk is Gaussian at any fixed date conditional on its start. What need not look normal is a histogram pooling observations across dates with different variances and strong dependence. The source's discussion that an accumulated series is not approximately normal should be read in that pooled empirical-distribution sense, not as a denial of the fixed-date Gaussian distribution.

Figures 1–3 use macroeconomic money, output, rates, and inflation to motivate persistence and changing distributions. One illustrative U.S. monthly 20-year bond-rate autoregression over January 1950–December 1993 has lag coefficient 0.994 and reported standard error 0.004. That near-unit estimate motivates a robust approximation, not a proof that every interest rate must be a literal unbounded random walk. The asset-pricing intuition about unpredictability of rates is likewise heuristic; risk premia and term structure are not fully modeled.

## What makes a regression spurious

Consider independent random walks

$
\Delta x_t=\nu_t,\qquad\Delta y_t=\varepsilon_t,\qquad x_0=y_0=0,
$

with innovations independent across the two series and time. Estimate the static regression $y_t=b_0+b_1x_t+e_t$ by OLS. There is no true relation, but both levels exhibit persistent wandering. The residual is not the independent stationary error assumed by the conventional standard-error formula.

OLS still returns a coefficient, an $R^2$, and a t-statistic. In the symmetric independent simulation the coefficient is centered at zero, yet its uncertainty is badly represented by the usual regression formula. Large positive and negative apparent relations occur. The test statistic grows in magnitude with sample size rather than settling to a conventional Student distribution. High in-sample fit and conventional significance cannot establish economic connectedness.

The paper's simulation reports that at $T=100$ a two-sided 5% critical magnitude is about 14.8 rather than two for this specific spurious setup. This is an illustration of distortion, not a replacement universal critical value for all persistent regressions. Different deterministic terms, dependence, and dynamics change the experiment.

Figure 4 uses 10,000 Monte Carlo replications with $T=50$ to contrast independent white-noise levels, unrelated integrated levels, correctly modeled stationary dynamics, and a cointegrated relation. The independent white-noise regression behaves close to its conventional reference distribution; the unrelated-levels regression has an extremely dispersed t-statistic; including appropriate dynamics restores much more sensible behavior in the examples. The cointegrated example's test distribution is not centered at zero because the underlying adjustment effect is nonzero.

To reproduce the core spurious experiment, generate independent Gaussian innovations, cumulate once from zero, regress one level on an intercept and the other level, store the conventional slope t-statistic, and repeat. For the white-noise baseline, omit cumulation. The historical discussion also contrasts double cumulation, which produces more extreme nonsense correlations. The PDF does not supply the random seed, all innovation scales, initialization choices for every panel, or the full parameterization of the stationary and cointegrated comparison cases. Those should be declared in a fresh replication, not invented as reported inputs.

Figures 5 and 6 contrast autoregressive coefficient distributions for true coefficients one and 0.5 at $T=25,100,400,1000$. Unit-root coefficient estimates converge at rate $T$, while ordinary stationary cases have the familiar square-root-$T$ scale. This explains why near-identical point estimates can require different asymptotic inference. The limiting unit-root law is nonnormal even though the coefficient estimate concentrates quickly.

## From an ADL equation to equilibrium correction

The basic autoregressive distributed-lag model is

$
y_t=b_0+b_1y_{t-1}+b_2x_t+b_3x_{t-1}+\varepsilon_t.
$

Provided $1-b_1\ne0$, define $\lambda=1-b_1$ and long-run slope $\theta=(b_2+b_3)/(1-b_1)$. A convenient reparameterization is

$
\Delta y_t=\alpha_0+b_2\Delta x_t-\lambda(y_{t-1}-\theta x_{t-1}-\theta_0)+\varepsilon_t,
$

with $\alpha_0+\lambda\theta_0=b_0$. Short-run response $b_2$ need not equal long-run slope $\theta$. The intercept and equilibrium mean are not independently identified from this identity without a normalization or drift convention.

If $x$ and $y$ are $I(1)$ and $y-\theta x-\theta_0$ is $I(0)$, they are cointegrated. The lagged equilibrium error can explain current changes without adding a stochastic trend to the differenced equation. If $y$ was high relative to its long-run relationship, a positive $\lambda$ makes the subsequent change lower. The paper calls this equilibrium correction, distinguishing a moving economic equilibrium from the idea of correcting a simple measurement error.

Writing $u_t=y_t-\theta x_t-\theta_0$ gives

$
u_t=(1-\lambda)u_{t-1}+\alpha_0+(b_2-\theta)\Delta x_t+\varepsilon_t.
$

Stationarity needs stability, not just a nonzero adjustment coefficient. In this simplified AR(1) representation it requires $|1-\lambda|<1$, or $0<\lambda<2$, with stationary forcing terms. The source sometimes compresses this to “nonzero adjustment”; that shorthand presumes stable admissible dynamics. Higher-order models require the corresponding root conditions. A positive coefficient on a positively defined disequilibrium can instead be explosive.

Cointegration alone is not causal identification. It establishes a stable reduced-order combination of persistent series under the model assumptions. A conditional equation also requires appropriate exogeneity for its parameter interpretation. If both variables adjust to disequilibrium, a bivariate system may be necessary; Part I deliberately leaves full-system methods to Part II.

## Unit-root and cointegration tests

A Dickey–Fuller test evaluates a unit coefficient in an autoregression. In difference form, the correct equation is

$
\Delta y_t=\gamma y_{t-1}+\text{deterministic terms}+\sum_{j=1}^m\psi_j\Delta y_{t-j}+\varepsilon_t,\qquad\gamma=\rho-1.
$

The null is $\gamma=0$, and a stable mean-reverting alternative has $\gamma<0$. The source prints $(1-\rho)$ with a positive sign in its residual DF/ADF equations, which is inconsistent with subtracting $u_{t-1}$ from $u_t=\rho u_{t-1}+\varepsilon_t$. This note uses the corrected sign. A consistent alternative notation would put a minus sign before $(1-\rho)$.

ADF augmentation adds lagged differences to whiten innovations. Choosing too few leaves residual dependence; choosing too many spends degrees of freedom and can weaken power. The article does not specify a universal maximum lag or automated selection criterion. It emphasizes inspecting residuals rather than accepting a mechanical software default.

The unit-root t-statistic does not have the ordinary Student distribution. Its critical values depend on intercept/trend treatment, initial conditions, and the tested setting. A deterministic trend in the data and one included in the regression are distinct specification choices. Including generous deterministic terms can protect size in some settings but cost power; it is not a solution to arbitrary breaks or every nonstationary process.

Engle–Granger testing first estimates a levels relationship, then tests its fitted residual for a unit root. Residual-based critical values must account for estimating the cointegrating vector; they are not automatically the same as an ordinary univariate ADF table. The dynamic residual model also embodies restrictions inherited from a static equation with common-factor errors. The article argues that such restrictions can reduce power if the data's short-run responses do not share the assumed common factor.

An alternative tests the adjustment term directly in a conditional dynamic equation without imposing those common-factor restrictions. The paper discusses Kremers–Ericsson–Dolado and Kiviet–Phillips procedures and reports a unit-root/cointegration statistic from that approach in the example. Its null law is still nonstandard, and depends on the precise implementation. The source does not provide enough computational detail to recreate the invariant statistic from a generic t-test alone.

Weak exogeneity is material: if $x$ adjusts to the same equilibrium error, conditioning only on its current change can be a poor approach to detecting cointegration. The paper reports no significant equilibrium-error effect in the gasoline-$B$ equation, supporting that aspect of weak exogeneity for the example. It does not imply strict exogeneity or that contemporaneous $B$ is known at the prior week's forecast origin.

## Gasoline empirical design and reproducibility boundaries

The illustration uses weekly gasoline prices at two locations, labeled A and B, over 1987–1998. The reported estimation period is week 24 of 1987 through week 29 of 1998. Both series enter in natural logs. The article does not identify the locations, precise price product, currency/tax basis, raw data vendor, missing-week policy, or data file. Thus the equations and diagnostics can be reconstructed conceptually, but exact numerical replication requires obtaining the underlying series.

Figures 7 and 8 compare log levels with first differences, empirical densities, and correlograms. The levels are persistent; differences are much less autocorrelated and fluctuate around approximately zero. The rendered copy has obscured portions of the density panels in Figure 8, so this note relies on the reported textual description and visible time-series/correlogram portions rather than reading quantitative density values from that figure.

The empirical models assume zero mean growth in both log prices, excluding a deterministic trend from the long-run relation. The paper compares a static equation, a two-lag conditional levels equation, and its equivalent equilibrium-correction form. Forecast plots cover approximately the last two years; recursive parameter graphs are discussed from 1993 onward. The exact initial recursive sample, all forecast re-estimation details, and whether contemporaneous B is supplied as an observed conditioning value are not fully documented. These should not be presented as a rigorously specified unconditional out-of-sample trading exercise.

## Static fit: apparently impressive, diagnostically inadequate

Equation 42 reports

$
p_{A,t}=0.018+1.01p_{B,t}+u_t.
$

The intercept and slope conventional t-statistics are 2.2 and 67.4. Reported $R^2=0.89$, residual standard error is 0.050 log units, and Durbin–Watson is only 0.18. A residual DF statistic of −8.21 rejects a unit root, showing why strong residual autocorrelation need not mean noncointegration. A stationary error can still be far from independent noise.

Other diagnostics strongly reject the static model's assumptions: AR lags 1–7 gives $F(7,569)=524.6$; ARCH(7) gives $F(7,562)=213.2$; and the normality test gives $\chi^2(2)=22.9$. All displayed p-values round to zero. The normality test uses skewness and kurtosis, while ARCH checks predictable squared-residual variation; neither is the same as a unit-root test.

Figure 9 shows a persistent residual correlogram. Figure 10's static predictions display sustained under- and overprediction, notably around late 1997 and early 1998. Its nominal 95% intervals inherit the model's invalid homoscedastic-white-noise assumptions, a qualification explicitly noted by the authors. Recursive coefficient paths can appear fairly smooth while still drifting relative to their early confidence bands. Stable-looking slopes do not cure omitted dynamics.

## Dynamic model and its equivalent stationary representation

Equation 43 adds two lags of both prices:

$
p_{A,t}=0.001+1.33p_{A,t-1}-0.46p_{A,t-2}+0.91p_{B,t}-1.12p_{B,t-1}+0.34p_{B,t-2}+\varepsilon_t.
$

The respective displayed t-statistics are 0.3, 36.1, 12.5, 23.9, 14.8, and 6.4, with signs carried by the coefficient estimates. Residual standard error falls to 0.018, reported levels $R^2$ rises to 0.99, and DW becomes 2.03. The ratio 0.050/0.018 is about 2.78; the prose describes an approximately 2.5-fold precision gain. These are residual standard-error comparisons, not an independently reported forecast-return improvement.

AR(1–7) now gives $F(7,563)=1.44$, $p=0.19$, so residual serial correlation is no longer rejected. ARCH remains strongly significant, $F(7,556)=10.6$, and normality becomes more strongly rejected, $\chi^2(2)=79.8$. Removing serial dependence does not make the innovation distribution Gaussian or constant variance. Figure 12 exposes outliers more clearly after the residual scale falls. The authors suggest greater variance before roughly 1992, possibly associated with the Gulf War, but do not estimate a complete structural-break or volatility model.

The derived long-run relation is $p_A=0.008+0.99p_B$, with t-statistics 0.3 and 22.8, and reported cointegration statistic $t_{ur}=8.25$ in the paper's own sign convention. A slope near one implies a roughly stationary log price ratio, not equality of gasoline prices in levels. The intercept is not statistically distinguished from zero under the dynamic model's reported inference.

The rounded levels coefficients imply long-run slope $(0.91-1.12+0.34)/(1-1.33+0.46)=1.00$, close to the reported 0.99 based on unrounded estimates. Similarly, the rounded intercept ratio is approximately 0.0077. These small differences are rounding effects, not separate estimates to force into exact equality.

Equation 45 is

$
\Delta p_{A,t}=0.46\Delta p_{A,t-1}+0.91\Delta p_{B,t}-0.34\Delta p_{B,t-1}-0.13ecm_{t-1}+\varepsilon_t,
$

with the equilibrium error mean adjusted. Its t-statistics are 12.5, 24.3, 6.5, and 8.3. Residual standard error is again 0.018; reported $R^2$ is 0.69 and DW 2.05. An exact algebraic reparameterization should preserve residuals and DW, while the printed equations report 2.03 versus 2.05 and slightly different t-statistics. Original unrounded estimates or software output are needed to resolve those reporting differences; they should not be declared numerically identical without qualification.

The negative adjustment coefficient means approximately 13% of the lagged relative-price discrepancy is corrected per week, conditional on the other terms. It is not by itself a full impulse-response half-life: lagged own changes and the behavior of B also matter. Using $\log(0.5)/\log(0.87)$ as a half-life would be a simplified single-coefficient approximation, not the paper's estimated system response.

## How to evaluate the result and rebuild the analysis

The lower differenced-equation $R^2$ does not mean the model has worsened. Levels and differences have different total variation, even when the equations give the same residual sequence. The source's discussion prints residual-sum-of-squares divided by total-sum-of-squares as $R^2$; the conventional definition is **one minus** that ratio. The substantive warning remains valid: $R^2$ values across transformed dependent variables are not directly comparable evidence of forecast quality.

A reproduction should proceed from exact weekly alignment and log transformation to plots of levels, differences, and residual dependence. Estimate the static equation as a diagnostic baseline; apply a residual unit-root test with the appropriate estimated-residual reference distribution. Then estimate the two-lag conditional dynamic equation, derive its long-run coefficients from unrounded estimates, and reparameterize to differences plus the lagged equilibrium error. Verify equality of residuals numerically in one's own implementation.

Apply serial-correlation, ARCH, normality, and recursive stability diagnostics separately. Specify deterministic terms, lag choices, initialization, exogeneity tests, and forecast conditioning before calculating intervals. The paper's forecast improvement is conditional on a model still showing heteroscedasticity, heavy tails, and some parameter instability. Those limitations require robust inference or further modeling rather than a claim that cointegration has solved all nonstationarity.

The central takeaway is a modeling discipline: use dynamic specification to separate persistent equilibrium errors from innovations, retain stationary long-run combinations when justified, and match test distributions to the integration problem. Cointegration can recover useful equilibrium information from nonstationary levels; it neither supplies causality nor guarantees an economically tradable, stable spread without additional evidence.
