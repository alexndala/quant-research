# Financial Markets and the Real Economy

John H. Cochrane, *Handbook of the Equity Risk Premium*, edited by Rajnish Mehra, Chapter 7, Elsevier, 2008. The library copy is a September 2007 proof. Its Cochrane appendix extends to printed p. 326 and Lars Peter Hansen's commentary occupies pp. 327–330. Bibliographic metadata for the published Cochrane chapter gives pp. 237–325. The NBER, *Foundations and Trends in Finance* and Edward Elgar appearances belong to the same research lineage. [Local proof](../../Finance/AssetPricing_Cochrane_2007.pdf) · [Published chapter](https://doi.org/10.1016/B978-044450899-7.50014-2) · [Author's version history](https://www.johnhcochrane.com/research-all/financial-markets-and-the-real-economy)

## Why this matters

A factor regression can establish that two investment strategies bear a common return exposure and that the exposure commands a premium. It takes a model of when investors value additional wealth to explain why that common exposure is priced. Cochrane organizes empirical asset pricing around the difference. He asks a macroeconomic model to explain the size, variation and economic source of the premia that portfolio models typically take as given. A plausible mechanism must address both the size of the discount-factor fluctuations across states and the comparatively small fluctuations of average discounting through time.

This is a way to design tests. For aggregate stocks, explain return predictability together with the weak dividend-growth predictability that it offsets in the present-value identity. For the cross section, find a mechanism for the premia of a few economically material exposures and then verify that it also reproduces their return comovement. For a household model, check that the concentration and timing of consumption risk are large enough to explain a portfolio Sharpe ratio. These restrictions separate economic explanations that have comparable fitted alphas but different implications for risk, consumption and investment.

## A pricing equation and two uses of a factor model

At date $t$, an asset with payoff $X_{t+1}$ has price $P_t=E_t[m_{t+1}X_{t+1}]$. With gross real risk-free return $R^f_t=1/E_t[m_{t+1}]$ and a zero-cost return difference $R^e_{t+1}$, the exact one-period decomposition is

$
P_t=\frac{E_t X_{t+1}}{R^f_t}
+\operatorname{Cov}_t(m_{t+1},X_{t+1}),
\qquad
E_tR^e_{t+1}=-R^f_t\,\operatorname{Cov}_t(m_{t+1},R^e_{t+1}).
$

The chapter often uses a short-interval approximation with $R^f_t$ near one. A high premium corresponds to a negative covariance with marginal value of wealth. Economic risk is specific to the value of the losses in different states. A volatile security can be valuable precisely because it delivers wealth in states in which investors value it most.

Let $R$ be a vector of gross test returns, and project $m$ onto their linear span using a no-intercept population regression $m=b^\top R+u$. The condition $E[Ru]=0$ yields $E[(b^\top R)R]=E[mR]=\mathbf1$. This traded payoff has the same pricing implications on the span as the original $m$. It can provide a cleaner observed proxy for the same covariance restrictions. The projection does not establish that its time series equals investors' marginal utility growth or prices arbitrary outside payoffs. The sample analogue of the moment equation gives $b=\widehat{E[RR^\top]}^{-1}\mathbf1$ when invertible, exposing the mechanical potential for a favorable in-sample fit if the test assets also define the factor. Determining whether risk is macroeconomic requires restrictions that can be assessed with economic quantities or test assets outside the span used to choose the factors. See pp. 239–244.

## Time variation, cash flows, and the cross section

Cochrane's Table 1 regresses annual U.S. value-weighted NYSE excess returns and later dividends relative to current dividends on the dividend-price ratio over 1927–2005. The one-year excess-return slope is 4.0 with $t=2.7$ and $R^2=0.08$. A one-point increase in dividend yield predicts a four-point increase in the next year's excess return in this sample. The five-year cumulative excess-return slope is 20.6 with $t=2.6$ and $R^2=0.22$. Dividend growth has $R^2=0.0001$ at one year and 0.02 at five. The standard errors use a GMM Hansen–Hodrick treatment of overlapping forecasts. Higher measured long-horizon predictability is partly a mechanical implication of persistent predictors. If $x_{t+1}=\phi x_t+u_{t+1}$ and $r_{t+1}=b x_t+e_{t+1}$, then the slope for the sum of the next $k$ log returns is $b\sum_{j=0}^{k-1}\phi^j$. Each horizon uses overlapping realizations of many of the same shocks.

The Campbell–Shiller log-linearized return identity provides a joint restriction. For log prices $p$, log dividends $d$, real log returns $r$ and persistence constant $\rho$ around 0.96, its forward iteration is

$
p_t-d_t \simeq k_0+
E_t\sum_{j=1}^{J}\rho^{j-1}(\Delta d_{t+j}-r_{t+j})
+\rho^J E_t(p_{t+J}-d_{t+J}).
$

Under a vanishing terminal term, valuation variation must show up in discounted expected dividend growth, returns, or their covariance. A high price-dividend ratio can reflect low required returns even with ordinary cash-flow growth. This makes the joint finding on valuation ratios and future dividends important evidence beyond the $t$ statistic on an isolated return forecast. Highly persistent predictors and the mechanical connection between price innovations and dividend yields can bias predictive slopes and ordinary test statistics. An out-of-sample forecast contest also asks a different question from the in-sample present-value decomposition: noisy estimates of a nonconstant conditional mean can lose to the historical mean in forecast error. Reproducing Table 1 should keep the exact return and dividend definitions, vintage, overlap convention and inferential method fixed while checking the joint restrictions. Interpret additional variables in that system. The consumption-to-wealth ratio may forecast returns and cash flows in the same direction with offsetting effects on today's ratio. See pp. 244–251.

Similar predictive regressions use yield spreads on bonds and unusual interest differentials on currencies. The expectations-hypothesis implication concerns how the spread forecasts changes in the short rate or exchange rate as well as the return. A high $R^2$ of a future level on a current level can mostly reflect persistence. In testing risk premia, estimate yield changes and long-bond excess returns on the same formation-date spread. In currency returns, the chapter emphasizes changes relative to a country's usual interest differential. A comparison of permanently high-rate and low-rate countries can capture inflation differences and expected depreciation instead.

Fama and French's 25 size and book-to-market portfolios, July 1963–December 1993, illustrate a separate source of variation. Small growth and small value earn 0.31% and 1.08% per month in excess of bills, yet their fitted market loadings in the three-factor model are 1.03 and 0.94. The associated HML loadings are −0.27 and +0.63. The three-factor time-series $R^2$ are 0.93 and 0.96, and small growth retains a significant monthly alpha of −0.45%. An own-variance fit can be high while a model misses economically meaningful mean return differences. Conversely, a statistically significant pricing error may be small economically when residual variance is very small. Read the means, beta spreads, alphas and joint test together. The small number of common return directions in the 25 portfolios also reduces the independent evidence for a model with many freely chosen factors. Momentum is a useful outside test because the past-winner portfolio loads like growth in the value direction yet earns high average returns in the studies summarized. See Figures 1–2 and pp. 251–257, 286–290.

## The equity premium as a diagnostic

For time-additive power utility with risk aversion $\gamma$ and discount factor $\beta$, the pricing kernel is $m_{t+1}=\beta(C_{t+1}/C_t)^{-\gamma}$. With a first-order expansion and short horizon, $E[R^e]\simeq\gamma\operatorname{Cov}(R^e,\Delta\log C)$. The more general Hansen–Jagannathan inequality from the exact pricing relation is

$
\frac{\sigma(m)}{E(m)}\geq \frac{|E(R^e)|}{\sigma(R^e)} .
$

The postwar figures of 8% average equity premium and 16% annual volatility imply a lower bound of about 0.5 on relative SDF volatility. Annual aggregate nondurable/services consumption growth of 1.5% volatility gives a linearized minimum $\gamma$ of about 33 even with perfect consumption–return correlation. At a correlation of 0.2, the implied value is approximately 165. At 0.41, it is about 80. These are representative moments from the chapter rather than a joint estimate with a single frequency and data definition.

For arithmetic consumption growth $\Delta C/C$ with expected growth $g_t$ and variance $\sigma^2_{g,t}$, the chapter gives the continuous-time or small-change approximation

$
r^f_t\simeq\delta+\gamma g_t-\tfrac12\gamma(\gamma+1)\sigma^2_{g,t},
\qquad \delta=-\log\beta.
$

The related expression for conditionally normal **log** consumption growth is $r^f_t=\delta+\gamma E_t[\Delta\log C]-\gamma^2 V_t[\Delta\log C]/2$. At $\gamma=33$, $g_t=1\%$, and $\sigma_{g,t}=1.5\%$, the first approximation yields roughly 20% with zero impatience, coupling a high equity premium to an implausible rate in the simple model. One can observe economically material Sharpe ratios in spreads between stock portfolios as well as between stocks and bills. Replacing the bill return alone cannot remove the general covariance requirement. Cochrane notes that the historical arithmetic premium is estimated with substantial sampling uncertainty: 20% annual volatility over 50 independent years would give a standard error of about 2.8 percentage points. The 8% historical estimate is a benchmark for the diagnostic rather than a forward estimate. See pp. 257–267.

Hansen–Singleton's generalized method of moments test varies what information enters:

$
E\left[z_t\{\beta(C_{t+1}/C_t)^{-\gamma}R^i_{t+1}-1\}\right]=0.
$

Stack instruments available at $t$ with stock and bill returns, compute the sample moment vector, and minimize its weighted quadratic form. For the published illustration reproduced in Table 4, unconditional nondurable consumption and the two returns give $\widehat\gamma=30.58$, $\widehat\beta=1.001$. With nondurables and services the analogous estimates are 58.25 and 1.088. Both have wide sampling errors. With four lags of returns and consumption instruments, the estimates are approximately 0.205 and 0.209 for the respective measures, with overidentification statistics 170.25 and 366.22 on 24 degrees of freedom. The conditional moments favor small $\gamma$ while the unconditional premium requires much larger $\gamma$. The test failure arises from imposing the same parameter on different moments. A useful replication reports the mean moment residual by asset/instrument alongside the parameter and test statistic. See pp. 267–270.

## Ways to produce a more informative marginal value of wealth

**Habits and consumption composition.** With external habit $X_t$ and surplus consumption ratio $S_t=(C_t-X_t)/C_t$, the Campbell–Cochrane kernel is

$
m_{t+1}=\beta(C_{t+1}/C_t)^{-\gamma}(S_{t+1}/S_t)^{-\gamma}.
$

The model assigns high marginal utility when consumption falls close to a slow-moving habit. Its nonlinear law of motion is designed so the precautionary-savings effect offsets the incentive to borrow in low-surplus states and prevents large variation in the risk-free rate. Use exogenous aggregate consumption to simulate the habit process, solve for the price of a stream of dividends and compare both conditional return forecasts and valuation-ratio movements. Holding the dividend law fixed makes it possible to separate forecast variation arising from price discounts. The chapter warns that approximating the original nonlinear habit process by a simple stationary additive factor can remove the contribution to long-horizon SDF dispersion. Composition models give expenditure shares a similar role. In Yogo's durables model, unit-specific marginal utility depends on durable and nondurable consumption. Including the intratemporal condition relating the composition to relative prices constrains the new elasticities. The reported example estimates $\gamma=191$, intertemporal substitution elasticity 0.024 and durables/nondurables substitution between 0.54 and 0.79. An empirically successful fit to the 25 portfolios can require a very large preference coefficient. See pp. 270–281.

**Recursive utility and long-run news.** Epstein–Zin separates relative risk aversion $\gamma$ and inverse intertemporal elasticity $\rho$. With continuation utility $U_{t+1}$ and its time-$t$ certainty equivalent $Q_t=(E_t U_{t+1}^{1-\gamma})^{1/(1-\gamma)}$, Appendix A's derivation yields

$
m_{t+1}=\beta(C_{t+1}/C_t)^{-\rho}
\left(\frac{U_{t+1}}{Q_t}\right)^{\rho-\gamma}.
$

The appendix starts from the first-order condition for a marginal share purchase, then uses homogeneity of indirect utility in wealth and the budget constraint to obtain an equivalent formulation. Set $\theta=(1-\gamma)/(1-\rho)$. The result is $m_{t+1}=[\beta(C_{t+1}/C_t)^{-\rho}]^\theta(1/R^W_{t+1})^{1-\theta}$ where $R^W$ is the full wealth portfolio, including claims to future nontraded income in principle. Stock market returns are a measurable proxy whose use imposes an additional spanning assumption. When $\rho=1$ and log consumption is conditionally Gaussian and homoskedastic, the appendix derives the log-kernel innovation from consumption news:

$
(E_{t+1}-E_t)\log m_{t+1}
=-\gamma(E_{t+1}-E_t)\Delta\log C_{t+1}
+(1-\gamma)(E_{t+1}-E_t)\sum_{j\geq1}\beta^j\Delta\log C_{t+1+j}.
$

Evaluate the second term with a specified forecast model on consumption and predictor data. Its economically relevant part is the revision in consumption growth beyond the contemporaneous surprise. Persistent but small variations in expected growth and changes in its conditional variance can give substantial pricing effects under recursive utility. The data are weak at distinguishing persistence from near-white-noise consumption growth. Cochrane notes that HML and SMB forecast at most 3.39% of one-year aggregate consumption variation in the cited calculations, with $R^2$ of 1.23% at three years and 0.15% close to four years, partly including contemporaneous growth. Trend specifications can materially change the implied cross-sectional estimates of long-run cash-flow risk. Use timing variants as separate moment tests, including the Q4-to-Q4 consumption beta model illustrated in Figure 3 with cross-sectional $R^2=0.73$, versus 0.80 for three factors on the same returns. The earlier prose and appendix differ on the description of homoskedasticity. Equation (22) and the appendix's limiting derivation use homoskedasticity. If conditional variance changes, continuation-value news generally contains a variance component as well. See pp. 272–285 and 323–326.

**Conditional models and statistical interpretation.** Lettau–Ludvigson model conditional consumption risk exposure with the $cay_t$ consumption-to-wealth residual. In a linear SDF, allowing the coefficient on growth to vary with $cay_t$ yields unconditional regressors that include consumption growth and its product with $cay_t$. A varying intercept gives an additional $cay_t$ term. More generally the empirical scaled factors can be written $f_{t+1}$, $z_t$ and $z_tf_{t+1}$. Estimate factor loadings on identical months, then ask whether their priced spread explains the dispersion of mean test returns. Report a meaningful diagnostic for the smallest-to-largest cross-sectional beta spread as well as the fitted mean return pattern. High $R^2$ on strongly correlated portfolios can be obtained with large coefficients and weakly identified economic exposure. A covariance-normalized pricing error norm, such as a Hansen–Jagannathan distance using the return second-moment matrix, complements separate raw errors and the observed versus fitted plot. Tests using different horizon observations or instruments should state which measurements identify the preference parameters. See pp. 286–290.

## Production, human capital, and heterogeneous consumers

Cochrane's production-based route uses a firm's first-order condition to measure the stochastic return to shifting a unit of investment from one date to another. Under the model's scaling assumptions the marginal investment return equals the return to owning the firm. Adjustment costs make installed-capital value respond to investment intensity. The implication that investment relative to capital predicts lower returns gives a quantity-based counterpart to valuation-based predictability. Interest-sensitive investment plans can react more promptly than expenditure data. A single standard technology trades off output across dates and leaves the distribution across states fixed conditional on the chosen capital. Pricing general contingent claims from production alone therefore needs enough technologies to span states, or an explicit feasible technology for shifting output across states. Equations (23)–(24) develop the latter as a CES restriction on choices of state-specific shocks; inference from output then depends on identifying the underlying technological shock separately. See pp. 290–294.

General equilibrium models require prices, future prices and risk covariances to adjust jointly. Mehra–Prescott can generate a negative premium when consumption growth is positively autocorrelated and high $\gamma$ makes good future consumption news lower the price dividend ratio on a consumption claim. The point can be seen algebraically: $P_t/C_t=E_t\sum_{j\geq1}\beta^j(C_{t+j}/C_t)^{1-\gamma}$. With $\gamma>1$, high anticipated consumption growth reduces the valuation ratio holding current consumption fixed. A covariance taken as an exogenous input in a moment calculation can therefore change sign as parameters change in equilibrium. Production models using habits, adjustment costs, separate investment goods sectors and irreversibility aim to match aggregate output moments and the equity premium at once. Tallarini's example separates risk preferences that change Sharpe ratios with little quantity response from intertemporal substitution that changes the paths of savings and consumption. The implications for welfare can still change sharply. Cross-sectional production models additionally need low-price value firms, plausible size distributions and a source of shared value growth exposure that market beta alone does not capture. See pp. 294–301.

Labor income is important when it predicts the value of nontraded wealth. An aggregate wage-growth series is a flow, and its value as a proxy for human capital depends on the expected future earnings path and the discount rate applied to it. A VAR permits labor cash-flow news and discount-rate changes to be distinguished, although assuming the same discount-rate news as stocks can make much of the estimated human-capital news redundant. In the study reprinted in Figure 5, the market plus labor-income growth gives cross-sectional $R^2=0.58$ on the 25 portfolios and the scaled market and labor variables give 0.77 in the richer specification, against 0.80 for the return factors. Some models obtain more improvement from a labor-share conditioning state than from an additional labor shock. Privately held business income is another source of investor outside wealth. See pp. 302–307.

An incomplete-markets model can generate a stochastic common effect from idiosyncratic shocks. Suppose individual log growth equals aggregate log growth plus $\eta_i s-\tfrac12s^2$ with $\eta_i$ standard normal conditional on aggregate states. The mean correction makes average multiplicative growth consistent with the aggregate normalization. The conditional average of individual power-utility kernels then becomes

$
\overline m_{t+1}=\beta(C_{t+1}/C_t)^{-\gamma}
\exp\{\tfrac{1}{2}\gamma(\gamma+1)s_{t+1}^2\}.
$

For this additional term to account for a large stock premium, cross-sectional consumption dispersion must unexpectedly increase in states where the high-premium asset performs poorly. At $\gamma=1$, a linearized bound implies a sampling-time standard deviation of the cross-sectional variance itself of order 0.5 if the extra term is to do most of the work. That is a much stronger requirement than saying that households bear substantial personal risk. The chapter compares household studies that find little additional premium at modest $\gamma$ with a single-moment estimate showing more success from averaging individual kernels instead of applying utility to mean consumption. Short panels and reporting error in individual consumption ratios multiplied through a steep utility function can produce unstable nonlinear moments. A replication must define the household sample, stockholding status, consumption items and scaling, then test portfolio spreads simultaneously rather than selecting the most favorable moment. See pp. 307–314.

## Reading the evidence as a research design

Table 1 is the chapter's own historical forecast illustration. Many other exhibits summarize primary studies with different datasets, frequencies and parameters. Reproducing those exhibits exactly needs their underlying return panels, portfolio construction dates, data vintage, instruments, and estimation choices. Cochrane's chapter states the economic restrictions and reports their results, with incomplete data and tuning details for many replications. Hansen's bound-in comment distinguishes Shiller's earlier marginal-distribution bounds, Hansen–Jagannathan tests that use the joint return distribution, and GMM studies exploiting the joint distribution of consumption, returns and instruments. It also highlights continuation-value derivatives around unit intertemporal elasticity and distinct risk exposures of tangible and intangible capital. These comments help identify what evidence is supplied by each statistical design.

An independent comparison can use three panels of results: equity and bill moments with the magnitude of consumption risk, a return/cash-flow forecasting system that checks the valuation identity, and a cross-section of payoffs that retain meaningful distinct exposures. Alongside calibrated runs, preserve pricing errors by instrument and asset, realized risk-free volatility, and estimates of the relevant economic elasticities. A quantitative mechanism has to survive plausible variation in its consumption, investment or labor-income inputs. The chapter's historical claims should be checked in the original sample before asking whether they carry forward to another country, frequency or line of business.
