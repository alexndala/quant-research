# Intertemporal Asset Pricing Without Consumption Data

John Y. Campbell. The repository wrapper cites *American Economic Review*83(3),487–512(1993), but the actual document is NBER Working Paper 3989, February 1992. This note follows that supplied working-paper version. [Source PDF](<../../Finance/ICAPM_Campbell_1993.pdf>). PDF pages 4–34 are printed manuscript pages 1–31; pages 39–42 contain numerical tables,43–44 figures, and 45–48 an unrelated NBER paper catalogue.

## Why this matters

Intertemporal asset pricing asks how an asset affects both current wealth and future investment opportunities. Consumption-based tests face measurement error, time aggregation and the fact that stockholders' consumption differs from aggregate consumption. Campbell derives a pricing relation that replaces observed consumption growth with the return on total invested wealth and news about its future returns.

The innovation is a tractable loglinear approximation to the intertemporal budget constraint, combined with recursive preferences that separate relative risk aversion from intertemporal substitution. Under conditional lognormality and constant second moments, consumption decisions depend strongly on the elasticity of substitution, while risk prices depend directly on risk aversion. A VAR makes the abstract news term operational and imposes restrictions on factor prices, rather than merely adding unrestricted predictive-state factors.

The paper also checks approximation accuracy numerically. It does not estimate a cross-sectional pricing model on portfolios or report a trading backtest. Its empirical inputs calibrate a stylized return process; its numerical results concern consumption-policy accuracy. Removing consumption data does not remove measurement risk: the model's market portfolio includes human capital and all other tradable wealth, not automatically a stock index.

## Environment and exact budget constraint

The representative investor is infinitely lived, chooses consumption and portfolio holdings, and can trade all wealth, including human capital. Let $W_t$ be wealth before current consumption, $C_t$ consumption, and $R_{m,t+1}$ the gross simple return on invested wealth. The exact budget equation is

$
W_{t+1}=R_{m,t+1}(W_t-C_t).
$

Labor income is not a separate inflow because its capitalized value is already included in wealth. This is a strong spanning assumption. It would be incorrect to omit labor wealth from both sides and regard the resulting stock-only equation as exact household accounting.

With lowercase letters denoting logarithms and $x_t=c_t-w_t$, the budget becomes

$
\Delta w_{t+1}=r_{m,t+1}+\log(1-e^{x_t}).
$

The nonlinear term makes a general closed-form consumption/portfolio solution difficult. Expand around the mean log consumption/wealth ratio $\bar x$. Define $\rho=1-e^{\bar x}$ and $k=\log(1-e^{\bar x})-(1-1/\rho)\bar x$. Then

$
\Delta w_{t+1}\approx r_{m,t+1}+k+(1-1/\rho)x_t.
$

The derivative is $-e^{\bar x}/(1-e^{\bar x})=1-1/\rho$. When the ratio is constant, $\rho$ is invested wealth divided by pre-consumption wealth. With a random ratio, Jensen's inequality means the linearization coefficient should not be identified mechanically with the arithmetic mean consumption share.

Use the identity $\Delta w_{t+1}=\Delta c_{t+1}+x_t-x_{t+1}$ and a discounted terminal condition eliminating $\rho^j x_{t+j}$ at infinity. Forward solution gives equations(2.8)–(2.9):

$
x_t=E_t\sum_{j=1}^{\infty}\rho^j(r_{m,t+j}-\Delta c_{t+j})+\frac{\rho k}{1-\rho}.
$

This relation is budget accounting plus approximation and transversality, not yet an optimality condition. The power starts at$j=1$, an important timing distinction from news formulas that include the current innovation at$j=0$.

## Preferences and the Euler equation

The investor has Epstein-Zin/Weil recursive utility. Use $\gamma$ for relative risk aversion, $\sigma$ for elasticity of intertemporal substitution and $\beta$ for time discounting, matching the paper's notation. Define $\theta=(1-\gamma)/(1-1/\sigma)$. The aggregator is

$
U_t=\left[(1-\beta)C_t^{1-1/\sigma}+\beta\{E_t(U_{t+1}^{1-\gamma})\}^{(1-1/\sigma)/(1-\gamma)}\right]^{1/(1-1/\sigma)}.
$

Expressions at unit parameter values are interpreted by limits. If $\gamma=1/\sigma$, then $\theta=1$ and preferences reduce to time-separable power utility. Both parameters equal to one give log utility. In general, risk aversion toward uncertain outcomes and willingness to substitute consumption between dates can differ.

For gross asset return $R_i$, equation(3.3) is

$
1=E_t\left[\beta^\theta(C_{t+1}/C_t)^{-\theta/\sigma}R_{m,t+1}^{\theta-1}R_{i,t+1}\right].
$

Assume the conditional joint distribution of log returns and consumption growth is normal and its second moments constant. Taking logs of expectations is then exact for the lognormal Euler relation; without lognormality the paper treats the same form as a second-order approximation. The budget linearization remains a separate approximation.

Write $V_{ij}=\operatorname{Cov}_t(r_i,r_j)$ and $V_{ic}=\operatorname{Cov}_t(r_i,\Delta c)$. Subtract the risk-free Euler equation to obtain

$
E_t r_i-r_{f,t+1}=-\tfrac 12 V_{ii}+\frac{\theta}{\sigma}V_{ic}+(1-\theta)V_{im}.
$

The own-variance term is the lognormal Jensen adjustment. This is an expected-log-return statement; interpreting it as an arithmetic risk premium requires the corresponding conversion. Constant covariance assumptions imply constant relative risk premia, even if common expected-return movements vary through time.

For the wealth portfolio, expected consumption growth is

$
E_t\Delta c_{t+1}=\mu_m+\sigma E_t r_{m,t+1},\qquad \mu_m=\sigma\log\beta+\frac 12\frac{\theta}{\sigma}\operatorname{Var}_t(\Delta c_{t+1}-\sigma r_{m,t+1}).
$

The constant intercept contains a precautionary-saving adjustment. Its sign depends on preference parameters through$\theta$; it cannot simply be discarded when deriving the level of consumption.

## Eliminating consumption: proof mechanism

Substitute the Euler growth relation into the forward budget equation. The log consumption/wealth ratio becomes

$
x_t=(1-\sigma)E_t\sum_{j=1}^{\infty}\rho^j r_{m,t+j}+\frac{\rho(k-\mu_m)}{1-\rho}.
$

When$\sigma<1$, higher future returns raise current consumption relative to wealth: the income effect dominates. When$\sigma>1$, the investor postpones consumption and the substitution effect dominates. Risk aversion has no direct coefficient in this expression, although it affects levels and potentially the linearization point.

At$\sigma=1$, the homoskedastic model has a constant consumption share$C_t/W_t=1-\beta$ and$\rho=\beta$. The budget approximation is then exact because the nonlinear term is constant. This does not imply myopic pricing unless risk aversion is also one. A singular coefficient in the original recursive-utility expression must be handled by its limiting solution, not by direct numerical substitution.

Define future-return news, excluding the currently realized return, as

$
h_{t+1}=(E_{t+1}-E_t)\sum_{j=1}^{\infty}\rho^j r_{m,t+1+j}.
$

Equation(3.11) gives the unexpected consumption response:

$
c_{t+1}-E_tc_{t+1}=r_{m,t+1}-E_tr_{m,t+1}+(1-\sigma)h_{t+1}.
$

A wealth-return surprise shifts consumption one for one because preferences are scale independent. A revision to future investment opportunities has an additional income/substitution effect. Therefore$V_{ic}=V_{im}+(1-\sigma)V_{ih}$, where$V_{ih}=\operatorname{Cov}_t(r_i,h)$.

Substitute this into the Euler pricing equation. The coefficient on market covariance is$\theta/\sigma+1-\theta=\gamma$, and the news coefficient is$\theta(1-\sigma)/\sigma=\gamma-1$. The central result is

$
E_t r_i-r_{f,t+1}=-\tfrac 12 V_{ii}+\gamma V_{im}+(\gamma-1)V_{ih}.
$

Intertemporal substitution cancels from these direct risk prices. It still shapes consumption and the approximation, and the result does not establish its irrelevance in every equilibrium or under unrestricted changing risk. The conclusion's prose reverses the news coefficient to$1-\gamma$; the displayed equation(3.15), its derivation and surrounding discussion use$\gamma-1$. The latter is the consistent sign for **upward** expected-return news.

For$\gamma>1$, an asset paying when future returns improve requires extra compensation because it fails to hedge deterioration in investment opportunities. For$\gamma<1$, the attraction of resources when they can be invested productively dominates. With$\gamma=1$, the news price vanishes. Constant investment opportunities also eliminate the extra term.

A third collapse occurs when the realized market return follows a univariate moving-average process and its news is perfectly spanned by the current innovation. If$A(\rho)=1+\sum_{j\geq 1}a_j\rho^j$, the covariance multiplier is$\gamma+(\gamma-1)[A(\rho)-1]$. Mean reversion lowers this multiplier for$\gamma>1$. Estimating risk aversion by dividing the equity premium by short-run market variance can then be misleading.

## Real bonds and a testable VAR

Section 3.3 considers a real consol paying a fixed unit of the consumption good forever. Loglinearizing its return and using constant risk premia implies that its return innovation is approximately minus news about future wealth returns. Its discount coefficient$\rho_b$ generally differs from$\rho$; treating them as close adds an approximation that is better when expected-return news decays quickly.

The resulting pricing expression replaces$V_{ih}$ with$-V_{ib}$ and assigns market covariance price$\gamma$ and real-consol covariance price$1-\gamma$. This is not a prescription to substitute a nominal Treasury bond without controlling inflation risk. The paper notes the absence of a directly observed real consol and turns to predictive state variables instead.

Let a demeaned state vector follow$z_{t+1}=Az_t+\varepsilon_{t+1}$, with the first state the wealth return and selector$e_1$. A higher-order VAR can be stacked in companion form. Then

$
h_{t+1}=\lambda'\varepsilon_{t+1},\qquad \lambda'=e_1'\rho A(I-\rho A)^{-1}.
$

The inverse requires a well-defined discounted long-run forecast operator. With$V_{ik}=\operatorname{Cov}_t(r_i,\varepsilon_k)$, the pricing restrictions are

$
E_t r_i-r_f+\tfrac 12 V_{ii}=\gamma V_{i 1}+(\gamma-1)\sum_{k=1}^{K}\lambda_kV_{ik}.
$

Thus the first innovation's price is$\gamma+(\gamma-1)\lambda_1$, and the other prices are$(\gamma-1)\lambda_k$. Predictors are relevant because they alter long-horizon expected wealth returns; high unconditional variance or macroeconomic prominence alone does not make a variable priced. The relation uses covariances with VAR innovations, not unscaled regression betas whose factor variances differ.

The paper recommends predictors such as dividend yields and interest rates based on prior forecasting evidence, but does not choose and estimate a final cross-sectional specification here. A researcher must supply the state set, lags, return-on-wealth proxy, estimation window, test assets and generated-regressor inference. Different observationally equivalent VAR normalizations should preserve the implied news factor when their covariance transformations are handled consistently.

## Changing variances and qualifications

With conditional second moments varying, the Euler growth intercept becomes$\mu_{m,t}$. The consumption innovation has an extra term:

$
c_{t+1}-E_tc_{t+1}=r_{m,t+1}-E_tr_{m,t+1}+(1-\sigma)h_{t+1}-(E_{t+1}-E_t)\sum_{j=1}^{\infty}\rho^j\mu_{m,t+j}.
$

Risk news affects precautionary saving as well as expected-return opportunities. Consequently, simply adding time subscripts to the homoskedastic pricing formula is not valid generally. Consumption has not been eliminated unless the new term can be expressed or shown irrelevant.

The paper identifies special cases, including unit risk aversion, orthogonality of an asset to future-intercept news, and an affine restriction$\mu_{m,t}=\mu_0+\psi E_t r_{m,t+1}$. Under that last restriction, the consumption-news coefficient becomes$1-\sigma-\psi$ and the expected-return-news price becomes$\gamma-1-\theta\psi/\sigma$. Equation(4.5) prints a minus sign inconsistent with equation(4.4); direct covariance of(4.4) gives a plus coefficient before$V_{ih}$. Equation(4.6)'s risk-price expression is consistent with that direct derivation.

The suggested affine covariance structure is$V_{xy,t}=V_{xy}^0+V_{xy}^1 E_t r_{m,t+1}$ for$x,y\in\{m,h\}$. It can generate an affine market mean/variance relation, but its slope includes the news-covariance structure and need not equal$\gamma$. Positivity of variances and a real-valued parameter solution impose restrictions; the paper notes tension between unrestricted normal expected returns and globally positive affine variances.

Section 4 also claims a straightforward unit-substitution extension. This should be treated cautiously: an infinite$\theta$ multiplied by a vanishing variance cannot be resolved merely by setting the variance to zero. The supplied *Bad Beta, Good Beta* draft explicitly flags a correction to Campbell's heteroskedastic unit-substitution claim. The safe reproducible result here is the homoskedastic formula and the stated restricted extension, while unrestricted stochastic-volatility pricing requires a separate derivation of volatility-adjusted news.

## Numerical experiment: design and implementation

Section 5 calibrates monthly returns, rather than estimating a stock-selection strategy. Write expected log market return as$x_t$ and realized return as$r_{m,t+1}=x_t+\epsilon_{1,t+1}$. Expected return follows a centered AR(1):$x_{t+1}-\bar x=\phi(x_t-\bar x)+\epsilon_{2,t+1}$. Centering makes explicit the nonzero mean used in calibration; the source's schematic equation suppresses that constant.

Parameters are$\phi=.8$, innovation standard deviations$.0563$ and$.0063$, and innovation correlation$-.8$. Calibration comes from CRSP value-weighted monthly stock data over 1927–1988 and Campbell's prior VAR estimates. Implied persistence is .79 over the full historical sample and .83 over 1952–1988; .8 is the benchmark, with a half-life just over three months. Expected-return standard deviation is$.0063/\sqrt{1-.8^2}=.0105$, while realized return volatility is around 5.7% monthly, implying predictive$R^2$ around 3%.

The mean market log return is 6.5% annually, and$\beta=.94^{1/12}$. The six substitution values are$.05,.50,1,2,3,4$; the six risk-aversion values are$0,.50,1,2,3,4$. The smallest substitution value is .05 because the numerical procedure becomes difficult nearer zero. These are 36 calibration cells, not a statistical sample with estimated confidence intervals.

Approximate policies use

$
c_t-w_t=\frac{(1-\sigma)\rho}{1-\rho\phi}x_t+\text{constant},
$

and consumption-growth innovations are$\epsilon_1+(1-\sigma)\rho\epsilon_2/(1-\rho\phi)$. Negative innovation correlation smooths consumption when$\sigma<1$ and amplifies its variation when$\sigma>1$.

For the numerical reference, the paper approximates the normal expected-return state by a nine-state Markov process using Gaussian quadrature and iterates the optimal consumption/wealth ratio and value function. It cites Campbell and Koo(1992) for full computational details. The supplied PDF does not report quadrature nodes, transition construction, numerical tolerances or all convergence safeguards.

A reconstruction can exploit homogeneity: write$V(W,s)=Wv(s)$, choose consumption share$q$, and solve the recursive Bellman equation using next-period wealth$R_m(1-q)W$. Integrate the joint return/state innovations with their stated correlation, rather than treating them independently. This describes the implied optimization problem; it does not claim to reproduce the authors' particular nine-state implementation without its missing details.

Two approximate policies are evaluated: one linearized around the exact numerical mean log consumption share, and one setting$\rho=\beta$ regardless of preferences. The first uses information from the reference solution and is therefore an accuracy benchmark; the second is more directly implementable. Compare welfare, mean consumption share, standard deviation of log consumption share and standard deviation of log consumption growth.

## Numerical results and limits of accuracy

Table 1 reports utility losses in wealth-equivalent percentage terms because the value function is homogeneous of degree one in wealth. Losses vanish at$\sigma=1$. Using the true linearization point, losses remain no larger than about .01% of wealth across the grid. Using$\rho=\beta$ can be much worse: at$\gamma=\sigma=4$, the loss is 1.21%. At$\gamma=4,\sigma=.05$, the approximate-policy evaluation fails to converge, a failure that should not be converted to zero loss.

Table 2's exact mean monthly consumption share spans .237% at$\sigma=4,\gamma=0$ to 1.05% at$\sigma=4,\gamma=4$. At unit substitution it is .514% across risk-aversion values, matching$1-.94^{1/12}$. At the high/high corner, mean-share error is .991% using the correct linearization point versus 37.6% using$\rho=\beta$. These are relative errors in the consumption share, not percentage points of wealth.

Table 3 shows zero variation in log consumption/wealth at unit substitution. Away from that point, the correct-point approximation's relative standard-deviation error is around .75–.80%; the fixed-$\beta$ error reaches 3.42% in the high/high corner. Table 4 shows monthly log consumption-growth volatility around .037 at very low substitution, .057 at unit substitution and .143–.147 at substitution four. Correct-point errors stay around half a percent or less; fixed-$\beta$ error reaches 2.29% in the high/high cell.

Figures 1–2 show why the local budget approximation deteriorates as consumption-share variation grows. They plot the exact nonlinear relation against its tangent approximation over plus/minus three standard deviations. The curves are very close for substitution two and visibly diverge for substitution four. This supports local accuracy under the chosen return process; it does not bound error for arbitrary persistence, volatility, borrowing constraints or preferences outside the grid.

## Completing the policy calculation from the stated model

The distinction between a conditional innovation and an unconditional growth rate matters for reproducing Tables 3–4. In the calibrated process, $x_t$ itself varies over time, so consumption growth includes the predictable term $\sigma x_t$ as well as the two innovation terms. A calculation that compares only conditional innovation volatility with the table's unconditional consumption-growth volatility omits variation in expected growth. Similarly, a constant consumption share at unit substitution means consumption growth tracks the wealth return; it does not mean consumption growth has zero variance.

Let $u_{t+1}=r_{m,t+1}-E_t r_{m,t+1}$ and retain $h_{t+1}$ for news. The homoskedastic consumption solution implies

$
\Delta c_{t+1}-\sigma r_{m,t+1}=\mu_m+(1-\sigma)(u_{t+1}+h_{t+1}).
$

Consequently its conditional variance is $(1-\sigma)^2\operatorname{Var}(u+h)$. Substituting into the intercept equation gives

$
\mu_m=\sigma\log\beta+\frac12\frac{\theta}{\sigma}(1-\sigma)^2\operatorname{Var}(u+h).
$

This equation is useful for constructing the approximate policy without observed consumption. It follows from the paper's equations rather than adding a new preference assumption. Compute the variance from return/news covariance, including their cross term; ignoring that term would remove the very mean-reversion channel the numerical example is intended to study.

For the two-innovation AR(1) calibration, $h=\rho\epsilon_2/(1-\rho\phi)$. Thus

$
\operatorname{Var}(u+h)=V_{11}+2\frac{\rho}{1-\rho\phi}V_{12}+\left(\frac{\rho}{1-\rho\phi}\right)^2V_{22},
$

with $V_{12}=-.8(.0563)(.0063)$. The negative cross term can be large. As an illustrative calculation using $\rho=\beta$, the news multiplier is about 4.9, its standard deviation is about .031 monthly, and the standard deviation of $u+h$ is about .037. These are approximate calculations from the stated calibration, not additional estimated data results. They explain why low-substitution consumption can be smoother than the .057 monthly wealth return while retaining substantial long-horizon investment-opportunity news.

The linearization point is endogenous to the policy. Taking expectations of the consumption-share equation and inserting the definition of $k$ yields the approximate consistency condition

$
\log\rho=\mu_m-(1-\sigma)\overline r_m.
$

Together with the variance formula, this gives a scalar fixed-point relation for an internally consistent approximate $\rho$, provided a feasible solution in $(0,1)$ exists. It is distinct from both the paper's oracle exercise using the exact numerical mean share and its shortcut setting $\rho=\beta$. A reconstruction should label which of these three choices it implements. Solving the approximate consistency relation is not evidence that the exact nonlinear policy has been recovered.

The exact numerical benchmark can also be expressed more operationally. For state $s$, let $v(s)$ be value per unit wealth and define the certainty-equivalent continuation wealth multiplier

$
A(s)=\left\{E_s[(R_m v(s'))^{1-\gamma}]\right\}^{1/(1-\gamma)}.
$

At a proposed continuation function, the within-state consumption-share solution is

$
q(s)=\frac{1}{1+[\beta/(1-\beta)]^\sigma A(s)^{\sigma-1}}.
$

Insert that share into the recursive aggregator to update $v(s)$ and iterate to a fixed point. Unit risk aversion and unit substitution require their logarithmic limiting expressions. This formulation derives from the stated homogeneous utility and exact budget constraint and makes clear which expectation the quadrature must approximate. The source's nine-state method still needs its original node and transition choices to reproduce the published table cells exactly.

For welfare evaluation, keep the exact optimal value function separate from the value generated by following an approximate rule. A policy can have a noticeable average-share error yet a small utility cost near a flat optimum. Conversely, a relatively small error in a consumption-growth standard deviation need not ensure accurate pricing of every asset covariance. The paper's four diagnostics are complementary rather than interchangeable certificates of model accuracy.

A final scope distinction concerns equilibrium. The numerical exercise takes a wealth-return process as exogenous and solves consumption conditional on that opportunity process. It does not endogenously produce the complete economy's return distribution from production, labor income and market clearing. The derived pricing relation is a necessary optimality restriction for assets held in equilibrium; constructing a full equilibrium with a proposed exogenous process requires additional consistency conditions. This is why the final section retains a role for explicit macroeconomic models and better measurement of human as well as physical capital.

## Research implications

The main reproducible theoretical result is the mapping from a loglinear budget constraint and recursive Euler equation to market covariance plus forecast-revision covariance. It clarifies both factor selection and risk-price restrictions. An empirically useful implementation must propagate uncertainty from the predictive model into news factors and pricing tests, because persistent-state estimation and the long-run inverse can amplify small specification errors.

The paper leaves human-capital measurement, complete numerical implementation and cross-sectional testing open. Its calibration validates one consumption approximation, not the empirical truth of its representative-investor assumptions. The formula is useful precisely when its conditions remain explicit: wealth must be measured, expected-return news must be identified, and changing risk cannot be ignored merely because consumption observations have disappeared from the final equation.
