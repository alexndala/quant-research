# Mental Accounting, Loss Aversion, and Individual Stock Returns

Nicholas Barberis and Ming Huang (2001), *The Journal of Finance*, 56(4), 1247–1292. [Source PDF](<../../Finance/MentalAccountingLossAversion_BarberisHuang_2001.pdf>). References below use PDF pages; printed page numbers equal PDF page numbers plus 1246. This note covers the complete paper, including the equilibrium proofs in the appendix.

## Why this matters

The paper makes the unit of psychological accounting an asset-pricing primitive. Investors can evaluate gains and losses stock by stock or for their equity portfolio as a whole. The cash-flow environment and ordinary consumption preferences can remain the same, yet these two accounting systems generate different prices, individual-stock volatility, correlations, and cross-sectional return spreads. Individual accounting makes the history of a particular stock affect its discount rate. Portfolio accounting makes the relevant history common to every stock.

The contribution is an equilibrium mechanism linking experimental evidence about prior gains and losses to return anomalies. It is more specific than the claim that loss aversion raises the equity premium. A stock that has fallen makes its owners particularly sensitive to another loss. Its price must fall enough to offer a higher prospective return. A stock that has risen provides a cushion against subsequent losses and can command a higher valuation. That feedback amplifies cash-flow news and produces a value premium and long-horizon reversal without assuming mistaken beliefs about future dividends.

The quantitative evidence consists of calibrated simulations, not an estimated trading strategy or a causal test on investor accounts. A researcher can reproduce the economic experiment from the preferences, cash-flow processes, fixed-point pricing equations, and portfolio definitions below. Exact numerical reproduction still requires choices the paper does not publish, especially integration grids, convergence tolerances, and simulation initialization.

## Economic environment and the two accounting systems

There is a continuum of identical investors, a risk-free security in zero net supply, and risky stocks with one unit of each in aggregate supply. Investors consume their labor income plus stock dividends in equilibrium and hold the outstanding stock supply. Aggregate consumption is exogenous; labor income reconciles it with aggregate dividends. Consumption need not equal stock-market dividends, an important distinction from a pure dividend-tree economy.

Let $C_t$ be individual consumption, $\bar C_t$ aggregate consumption, $\rho$ time discounting, and $\gamma$ consumption-utility curvature. Let $S_{i,t}$ denote the dollar amount allocated to stock $i$, rather than the number of shares. Returns $R_{i,t+1}$ and $R_f$ are gross returns. With individual stock accounting, expected utility is equation (2), PDF page 9:

$
E\sum_{t=0}^{\infty}\left[\rho^t\frac{C_t^{1-\gamma}}{1-\gamma}+b_0\bar C_t^{-\gamma}\rho^{t+1}\sum_i v(X_{i,t+1},S_{i,t},z_{i,t})\right].
$

At $\gamma=1$, use the logarithmic limit for consumption utility. The gain/loss term has weight $b_0$. Its aggregate-consumption scaling keeps its importance from mechanically vanishing as the economy grows. An individual investor treats aggregate consumption as given when choosing consumption and holdings. The investment gain is measured relative to the opportunity cost of the risk-free security:

$
X_{i,t+1}=S_{i,t}(R_{i,t+1}-R_f).
$

The reference state is $z_{i,t}=Z_{i,t}/S_{i,t}$, where $Z_{i,t}$ is a historical benchmark. A value below one represents accumulated gains; a value above one represents accumulated losses. The model assumes serious performance evaluation once a year. Utility accrues on annual marked-to-market outcomes, including unrealized gains and losses. Selling is not necessary to trigger it.

Portfolio accounting replaces the sum of stock-specific gain utilities with a single term $v(X_{t+1},S_t,z_t)$, where $S_t$ is the total equity allocation and $X_{t+1}=S_t(R_{t+1}-R_f)$. This is broader framing, but still isolates equity performance from human capital and other wealth. It is not utility over total lifetime wealth alone.

Both economies use rational expectations. There are no erroneous dividend forecasts, heterogeneous signals, transaction costs, or equilibrium trading-volume predictions. The authors acknowledge that a mental account might correspond to an entire trading idea, including multiple legs, rather than literally one security identifier. That qualification matters when applying the mechanism to long–short positions.

## Gain/loss utility and memory

Define $\hat v(R,z)=v(S(R-R_f),S,z)/S$. The normalization removes position size from the pricing equation. For $z\leq1$, equations (5) and (23) imply

$
\hat v(R,z)=\begin{cases}R-R_f,&R\geq zR_f,\\\left(zR_f-R_f\right)+\lambda(R-zR_f),&R<zR_f.\end{cases}
$

For $z>1$, equations (6), (7), and (24) give

$
\hat v(R,z)=\begin{cases}R-R_f,&R\geq R_f,\\\left[\lambda+k(z-1)\right](R-R_f),&R<R_f.\end{cases}
$

Here $\lambda>1$ is baseline loss aversion and $k>0$ governs its increase after prior losses. When $z=1$, a gain has slope one and a loss has slope $\lambda$. Prior gains move the kink to a negative excess return: losses inside the existing cushion receive the gentler slope. Prior losses leave the kink at zero excess return but make the negative slope steeper. Figure 1, PDF page 12, displays these distinctions. This is piecewise linear loss aversion, not the full concave-gain/convex-loss value function sometimes associated with prospect theory.

Memory evolves according to equation (8):

$
z_{i,t+1}=\eta z_{i,t}\frac{\bar R_i}{R_{i,t+1}}+(1-\eta).
$

A good return reduces $z$ and enlarges the perceived cushion. A poor return raises $z$. The parameter $\eta$ governs persistence. The constant $\bar R_i$ is endogenous: it is chosen so that the stationary median of $z_i$ equals one. It is usually similar in magnitude to the average stock return, but should not simply be replaced by that mean. Under portfolio accounting, use the analogous aggregate state equation with $R_{t+1}$ and $\bar R$.

A strong simplifying assumption is that trading does not alter these state dynamics. Even complete liquidation does not reset the account in the model. The authors explicitly recognize this assumption. It allows a change in current holdings to have a linear effect on gain/loss utility without introducing the investor's future trading policy into the reference-state law. A replication that resets the reference point after a sale changes the model.

## Cash flows and equilibrium pricing

Consumption and dividend growth are jointly Gaussian in logs and independent across dates:

$
\log(C_{t+1}/C_t)=g_c+\sigma_c\xi_{t+1},\qquad \log(D_{i,t+1}/D_{i,t})=g_i+\sigma_i\varepsilon_{i,t+1}.
$

Both shocks have unit variance; their contemporaneous correlation is $\omega_{ci}$. Cross-stock correlations are specified below. Under individual accounting, seek a one-state Markov equilibrium with $P_{i,t}/D_{i,t}=f_i(z_{i,t})$. The total return is

$
R_{i,t+1}=\frac{1+f_i(z_{i,t+1})}{f_i(z_{i,t})}\exp(g_i+\sigma_i\varepsilon_{i,t+1}).
$

The unit term in the numerator is the next dividend. Omitting it produces a price return rather than the required total return. The risk-free Euler equation gives the constant gross rate

$
R_f=\rho^{-1}\exp(\gamma g_c-\tfrac12\gamma^2\sigma_c^2).
$

The stock Euler condition, equation (25), is

$
1=\rho E_t\left[R_{i,t+1}(C_{t+1}/C_t)^{-\gamma}\right]+b_0\rho E_t[\hat v(R_{i,t+1},z_{i,t})].
$

The second term is the normalized gain/loss payoff, not merely a derivative of the value function with respect to realized excess return. That distinction follows from perturbing the dollar allocation while holding the reference-state mechanism fixed. It is essential for reconstructing the authors' pricing equations.

Conditioning the consumption shock on $\varepsilon_i$ analytically yields equation (22), PDF page 16:

$
1=A_iE_t\left[\frac{1+f_i(z_{i,t+1})}{f_i(z_{i,t})}e^{(\sigma_i-\gamma\sigma_c\omega_{ci})\varepsilon_{i,t+1}}\right]+b_0\rho E_t\left[\hat v\left(\frac{1+f_i(z_{i,t+1})}{f_i(z_{i,t})}e^{g_i+\sigma_i\varepsilon_{i,t+1}},z_{i,t}\right)\right],
$

where $A_i=\rho\exp[g_i-\gamma g_c+\tfrac12\gamma^2\sigma_c^2(1-\omega_{ci}^2)]$. This reduces the necessary expectation to a univariate normal integral, with the next state determined jointly by the return and memory equations.

Portfolio accounting requires an additional distinction. Write the aggregate dividend growth as $g_p+\sigma_p\varepsilon_{t+1}$ and aggregate valuation as $f(z_t)$. First solve the aggregate version of the preceding Euler equation and state law. Individual stock prices then depend on the common $z_t$. Their Euler equation replaces $\hat v(R_i,z_i)$ with $\tilde v(R_i,R,z)$: the branch is selected by the aggregate portfolio return $R$, while the allocation perturbation concerns stock return $R_i$. Specifically, for $z\leq1$,

$
\tilde v(R_i,R,z)=\begin{cases}R_i-R_f,&R\geq zR_f,\\\left(zR_f-R_f\right)+\lambda(R_i-zR_f),&R<zR_f,\end{cases}
$

and for $z>1$, use $R_i-R_f$ if $R\geq R_f$, and $[\lambda+k(z-1)](R_i-R_f)$ otherwise. Thus each individual-stock condition is

$
1=\rho E_t[R_{i,t+1}(C_{t+1}/C_t)^{-\gamma}]+b_0\rho E_t[\tilde v(R_{i,t+1},R_{t+1},z_t)].
$

These primitive expectations, evaluated under the specified joint Gaussian distribution, are an alternative to coding the analytically integrated expression in equation (32). Aggregate and individual valuations must also satisfy equation (37): $f(z)=\sum_i[D_i/D]f_i(z)$. The homogeneous calibration is designed to make the individual and aggregate cash-flow specifications compatible in the large-stock limit. The paper cautions that its heterogeneous extension does not automatically deliver exact self-consistency.

The appendix establishes sufficiency of the Euler conditions as well as necessity. Concavity of consumption utility and linearity of the gain/loss term in the dollar holding bound the utility improvement from a feasible perturbation. Euler equations turn that bound into a telescoping wealth term. With bounded units of securities and a vanishing terminal term, the improvement is nonpositive. The imposed parameter condition is

$
\log\rho-\gamma g_c+g_i+\tfrac12(\gamma^2\sigma_c^2-2\gamma\omega_{ci}\sigma_c\sigma_i+\sigma_i^2)<0.
$

The detailed argument for the terminal term is described as available upon request. These optimality results apply within the stated admissibility and reference-state assumptions; they do not establish equilibrium uniqueness for arbitrary behavioral specifications.

## Calibration and solution procedure

Table I, PDF page 21, uses an annual period:

| Input | Value |
|---|---:|
| Consumption log-growth mean $g_c$ | 1.84% |
| Consumption log-growth standard deviation $\sigma_c$ | 3.79% |
| Individual dividend log-growth mean $g_i$ | **−0.91%** |
| Individual dividend log-growth standard deviation $\sigma_i$ | 25% |
| Aggregate dividend log-growth mean $g_p$ | 1.5% |
| Aggregate dividend log-growth standard deviation $\sigma_p$ | 12% |
| Consumption/aggregate-dividend shock correlation | 0.15 |
| Individual/aggregate-dividend shock correlation | 0.48 |
| Consumption/individual-dividend shock correlation | 0.072 |
| Cross-stock dividend-shock correlation | approximately 0.23 |
| $\gamma,\rho,\lambda,k,b_0,\eta$ | $1,0.98,2.25,3,0.45,0.9$ |

The negative individual log-growth mean is deliberate. It compensates for idiosyncratic lognormal variance when aggregating cash flows. It does not imply negative mean simple dividend growth. Innovations satisfy $\varepsilon_i=0.48\varepsilon+\sqrt{1-0.48^2}\hat\varepsilon_i$, with orthogonal, independent idiosyncratic standard normals. Accordingly, $\omega_{ci}=0.48(0.15)=0.072$ and cross-stock correlation is $0.48^2=0.2304$. The implied log drift is $g_i=g_p-\tfrac12\sigma_i^2(1-0.48^2)\approx-0.0091$.

Consumption inputs come from annual 1889–1985 data; aggregate dividend inputs use the CRSP NYSE series for 1925–1995. Individual dividend volatility uses a value-weighted Compustat sample requiring at least eleven consecutive years of dividends, introducing a mature dividend-payer selection. The consumption/dividend correlation is taken from prior work. The persistence parameter is chosen with valuation-ratio persistence in mind; the preference parameters are not all independently estimated from these return moments.

The numerical algorithm alternates pricing functions and transition functions (PDF pages 24–26). Given $f_i^{(j)}$, solve the return identity and memory equation simultaneously for $z'=h_i^{(j)}(z,\varepsilon)$. Hold that transition fixed while updating the pricing function. In equation (50), next-period valuation in the numerator uses $f_i^{(j)}(z')$, while current valuation in the denominator uses the new $f_i^{(j+1)}(z)$. The Euler equation is solved pointwise for that denominator. Recompute the transition and repeat until convergence. Adjust the reference-return constant to impose median state one. Under portfolio accounting solve the aggregate problem first, then the individual-stock pricing equations conditional on its transition.

A practical implementation needs an interpolation grid for $z$, normal quadrature, an inner root solver for $z'$, and an outer iteration for the valuation function and median normalization. Those are implementation requirements, not numerical settings reported by the paper. Grid endpoints, density, tail treatment, initial function, tolerance, random seed, initial state, and burn-in are not supplied. They should be disclosed and varied in any replication. Check Euler residuals throughout the populated state region, verify the median normalization, and test whether enlarging the state domain changes return moments. Figure 2 shows decreasing valuation functions under both accounting systems; their horizontal axes represent different states and should not be treated as the same economic variable.

## Simulation design and principal results

Generate 500 stocks over 10,000 annual periods with the calibrated joint shocks. Obtain states from the solved transition and total returns from dividends and valuations. Individual-stock statistics are calculated stock by stock and then averaged. The reported aggregate return is the equally weighted average of individual returns; it differs from the value-weighted aggregate claim used in the pricing construction.

Predictability is the $R^2$ from regressing four-year cumulative log returns on lagged dividend yield. For value, sort annually into price/dividend deciles and measure next-year returns; the premium is low-valuation minus high-valuation returns. For reversal, every three years sort on prior three-year returns, hold for the following three years, and calculate the difference in average annual returns between loser and winner deciles. These reversal formation/holding blocks do not overlap.

Table II, PDF page 27, reports:

| Statistic | Individual accounting | Portfolio accounting | No loss aversion |
|---|---:|---:|---:|
| Individual annual excess mean | 6.7% | 2.2% | 0.1% |
| Individual annual return standard deviation | 40.6% | 29.4% | 26.5% |
| Individual four-year predictability $R^2$ | 4.1% | 0.4% | 0% |
| Cross-stock return correlation | 0.23 | 0.34 | 0.23 |
| Aggregate annual excess mean | 6.7% | 2.2% | 0.1% |
| Aggregate annual standard deviation | 19.0% | 17.2% | 12.7% |
| Aggregate four-year predictability $R^2$ | 5.9% | 2.1% | 0% |
| Aggregate-return/consumption-growth correlation | 0.15 | 0.15 | 0.15 |
| Risk-free net rate | 3.86% | 3.86% | 3.86% |
| Value premium | 17.9% | — | — |
| Three-year reversal premium, annualized | 11.1% | 0% | 0% |

The no-loss-aversion benchmark sets $b_0=0$. Dashes in the homogeneous portfolio and benchmark value rows are not estimated zero premiums: identical firms have no cross-sectional valuation dispersion there. Reported return correlation is inferred through the aggregate/individual variance relationship under the symmetric large-universe structure. The simulation tables provide point estimates without Monte Carlo standard errors or confidence intervals.

The mechanism explains the volatility comparison. Positive dividend news raises the stock price, improves its psychological state, and lowers the discount rate, further raising the price. Negative news has the opposite reinforcing effect. Under individual accounting this additional variation is stock-specific. Under portfolio accounting common discount-rate variation raises return correlations and offers less compensation for idiosyncratic losses. The predicted 0.23 individual-accounting return correlation is too low relative to the empirical comparison discussed by the authors. Aggregate predictability is also too weak: its 5.9% $R^2$ is below the more-than-20% empirical benchmark they cite.

## Heterogeneous firms, common factors, and arbitrage risk

Table III introduces permanent cross-sectional cash-flow heterogeneity. Independently draw $\log(1+G_i)\sim N(0.0222,0.01^2)$ and $\sigma_i\sim N(0.25,0.05^2)$, then set $g_i=\log(1+G_i)-\tfrac12\sigma_i^2$. The authors solve pricing/transition functions at a small set of growth/volatility pairs and interpolate; the interpolation grid is unspecified. The source does not describe truncating the normal volatility distribution. Repeat the 500-stock, 10,000-year experiment and portfolio sorts. Individual accounting gives a 12.6% value premium and 8.2% reversal premium, versus zero for both under the other accounting systems. Low valuation can now reflect low dividend growth as well as a high discount rate, diluting the value signal. The portfolio-accounting extension is an approximation with a self-consistency qualification, not a general exact heterogeneous equilibrium.

To study apparent value-factor risk, revert to homogeneous cash-flow parameters and introduce an industry innovation:

$
\varepsilon_{i,t}=0.48\varepsilon_t+0.5\varepsilon_{s(i),t}+\sqrt{1-0.48^2-0.5^2}\hat\varepsilon_{i,t}.
$

All components are orthogonal standard normals and independent over time. Same-industry dividend correlation becomes 0.4804; cross-industry correlation remains 0.2304. Industry return histories align psychological states, making value classifications cluster and creating common value-stock return variation.

For Table IV, the paper splits simulated data into two equal subsamples: one supplies annual price/dividend quintile test portfolios, the other a low-minus-high price/dividend quartile factor. It does not explicitly identify the split dimension in the table description. A contemporaneous regression with disjoint stock halves is a coherent implementation, but should be labeled a reconstruction rather than an explicitly published instruction. The source does not provide split indices or seeds.

From lowest to highest valuation, annual mean net returns are 19.1%, 12.9%, 9.4%, 6.7%, and 4.7%. One-factor market-regression alphas are 7.3%, 1.7%, −1.2%, −3.3%, and −4.5%; market betas are 1.18, 1.09, 1.01, 0.92, and 0.81. Adding the constructed value factor reduces alphas to 2.2%, 0.1%, −0.1%, −0.1%, and −0.3%. Its loadings decline from 0.47 to 0.15, −0.05, −0.22, and −0.39; corresponding market betas become 1.03, 1.03, 1.02, 0.99, and 0.94. Thus a factor can explain the cross section even when the underlying mechanism is state-dependent loss aversion. This is not evidence that the added factor represents consumption risk.

Table V measures annual volatility of a strategy buying the lowest valuation decile and shorting the highest, rebalanced annually. With 100, 500, and 1,000 stocks, one-factor cash flows give 18.2%, 11.4%, and 9.7% strategy volatility. With five industry factors these become 23.2%, 19.2%, and 17.9%. Increasing stock count does not remove common industry exposure. Borrowing constraints, transaction costs, and a specific industry-neutral implementation are not modeled, so these are not realizable net Sharpe-ratio forecasts.

## Interpretation and limits

The model's distinctive implication is that expected return depends on the performance history of the relevant mental account. Its value and reversal signals arise from changing discount rates, rather than extrapolated earnings errors. It also predicts compensation for idiosyncratic dividend risk under individual accounting; the authors acknowledge that empirical support for that implication is weak. Neither framing extreme fits all moments. A mixture is suggested but not quantitatively solved.

The large value spreads come from a stylized annual equilibrium observed for 10,000 simulated years. That experiment isolates a mechanism; it does not establish parameter identification, finite-sample strategy reliability, or persistence after entry by sophisticated arbitrageurs. Their discussion of such entry is qualitative. Likewise, a shift from direct holdings to mutual funds is predicted to move behavior toward portfolio accounting, potentially raising valuations and weakening value spreads, but the paper does not provide a causal test of that prediction.

For replication, the decisive comparisons are controlled changes in accounting unit with identical cash-flow shocks, correct opportunity-cost gain measurement, the endogenous median-normalized reference state, and separate treatment of aggregate and stock-specific pricing. For practical research, the useful hypothesis is that framing changes discount-rate dynamics and the covariance structure of apparent anomalies. Testing that hypothesis requires observing or credibly identifying the account investors actually evaluate, rather than merely finding that prior losers subsequently outperform.
