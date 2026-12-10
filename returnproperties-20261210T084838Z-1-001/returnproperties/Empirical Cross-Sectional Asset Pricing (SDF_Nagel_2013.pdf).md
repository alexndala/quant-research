# Empirical Cross-Sectional Asset Pricing

Stefan Nagel, *Annual Review of Financial Economics* 5 (2013), pp. 167–199. [Local PDF](../../Finance/SDF_Nagel_2013.pdf) · [DOI](https://doi.org/10.1146/annurev-financial-110112-121009)

## Why this matters

A factor model can reproduce the average returns of 25 size and book-to-market portfolios because those portfolios share three underlying return directions. A model with three unrelated but correlated proxies can fit those same directions without identifying what investors are paid to bear. Conversely, a real-time predictor can earn a premium when evaluated under the objective data-generating distribution even when an investor using a reasonable learning rule sees no expected excess return. Nagel derives both results. They explain why factor attribution, model validation, and identification of preferences or beliefs require different evidence. The review also gives a quantitative diagnostic for proposed explanations of value through time-varying market betas and premiums.

## Pricing restrictions and what a characteristic predicts

Let $R_{t+1}$ be a vector of gross returns, $M_{t+1}$ the stochastic discount factor (SDF), $J_t$ the investors' information, and $A_t\subseteq J_t$ the information available to the econometrician. Under rational expectations the conditional distribution includes the true law of the economy. The maintained restrictions are

$
E[M_{t+1}R_{t+1}\mid J_t]=\mathbf{1},\qquad
E[(M_{t+1}R_{t+1}-\mathbf{1})\otimes Z_t]=0
$

for $A_t$-measurable instruments $Z_t$. A vector of portfolio weights can instead contract the pricing errors into a portfolio’s moment. A monthly sort on book-to-market, profitability, or momentum therefore tests a limited collection of managed-payoff moments. It can establish that a specified kernel misses an economically important spread even when an unconditional intercept test on the individual securities has little power. Claims that a factor measures priced risk depend on restrictions on the kernel, its underlying conditional distribution, or both. [PDF pp. 2–4](../../Finance/SDF_Nagel_2013.pdf#page=2)

The survey separates mechanical forecast relations from explanations for why investors choose the discount rates they do. With clean surplus and no net issuance or repurchases, book equity satisfies $D_t=Y_t-(B_t-B_{t-1})$. Let $y_t=\log(1+Y_t/B_{t-1})$ be log return on equity and $r_t$ the log stock return. Log-linearization and a stationary book-to-market ratio yield, up to an intercept and approximation error,

$
\log(B_t/P_t)\simeq E_t\sum_{j\ge0}\rho^j(r_{t+j}-y_{t+j}),
\qquad 0<\rho<1.
$

Holding expected profitability fixed, a higher book-to-market ratio corresponds to higher discount rates. At fixed book-to-market, higher expected profitability also corresponds to higher discount rates. Sorting only on value mixes both components. A replication should lag all accounting inputs to availability, distinguish expected profitability from realized current ROE, and account for changes in per-share book value from issuance or repurchases. Accruals, net operating assets, and gross profits are potential predictors of expected profitability with different persistence. Parallel production arguments link high investment to high expected marginal profitability and low discount rates, holding other terms fixed. This motivates joint tests of profitability, investment, and financing, without telling us why firms face different discount rates.

The predictive evidence includes 3–12 month formation and holding horizons for momentum, earnings announcement drift over subsequent months, and reversal at multiyear horizons. Low market capitalization, high book-to-market, low investment, and low net issuance are examples of historically high-return characteristics. Idiosyncratic volatility yields an opposite sign to a simple underdiversification story, with short-term reversal among the measurement issues. The characteristic signals differ in seasonality, with size and value more concentrated in January than momentum and profitability. Report common-sample and signal-specific results, plus January and other-month estimates, so changing samples do not masquerade as differences in economics. Timing and the conventions used for portfolio formation matter, particularly when comparing one-month reversals with intermediate momentum. [PDF pp. 5–7](../../Finance/SDF_Nagel_2013.pdf#page=5)

## Deriving factor prices and bounding conditional explanations

The log Epstein–Zin–Weil kernel is

$
m_{t+1}=\vartheta\log\delta-\frac{\vartheta}{\psi}\Delta c_{t+1}
 +(\vartheta-1)r_{w,t+1},\qquad
\vartheta=\frac{1-\gamma}{1-1/\psi},
$

where $\gamma$ is risk aversion, $\psi$ is intertemporal substitution elasticity and $r_w$ is the log return on total wealth. The power-utility special case yields $m=\log\delta-\gamma\Delta c$. Conditional lognormality makes the beta model exact for an affine log kernel $m=a_t-b_t'f_{t+1}$. Define $\Omega_t=\operatorname{Var}_t(f)$ and $c_{it}=\operatorname{Cov}_t(f,r_i)$. Expansion of $\log E_t[e^{m+r_i}]=0$ gives

$
E_t[r_i]+\tfrac12\operatorname{Var}_t(r_i)
=-\log E_t[e^m]+c_{it}'b_t .
$

The intercept is the conditional log safe rate when there is a risk-free claim. If the factors are log returns on traded assets, apply this identity to the factors as test assets to recover

$
\lambda_t=\Omega_t b_t=E_t[f_{t+1}]-\mathbf{1}r_t^f+
 \tfrac12\operatorname{diag}(\Omega_t).
$

The half-variance terms are Jensen adjustments, and the equation is for logs of conditionally expected gross returns. A linear kernel in simple returns has its own exact covariance formula, while a first-order linearization of the exponential kernel is approximate. With a nontraded factor a mimicking portfolio can preserve pricing on the original span. This is a projection result, and extending the test span can change the projection and what it prices. [PDF pp. 7–10](../../Finance/SDF_Nagel_2013.pdf#page=7)

With one factor, applying the law of total covariance to the prior beta equation yields a mean-return term $E[b_t]\operatorname{Cov}(r_i,f-E_t[f])$ and an extra term $\operatorname{Cov}(b_t,c_{it})$. Thus beta variation or premium variation on its own is insufficient. A conditional factor specification with affine state dependence produces the level factor and the state-times-factor interaction. Fitting their coefficients to unconditional mean returns can imply conditional prices of risk that are far more volatile than direct time-series estimates.

Nagel illustrates the constraint with a value-minus-growth portfolio. Assign all variability in the market premium to its price-of-risk coefficient and keep factor variance fixed. Then the missing term equals $\operatorname{Cov}(\beta_{it},\lambda_t)$. With a 0.30 standard deviation for the spread’s beta and 0.50% monthly standard deviation for the premium, even perfect correlation produces at most 0.15% monthly, versus an observed premium around 0.50%. These are plausible-scale inputs discussed in the paper, and the resulting bound depends on those inputs and the constant-variance interpretation. Estimate short-window intercepts and slopes from daily data, for example over quarters, then test whether the mean conditional alpha can be zero. Use a consistent monthly scale for comparing premia, avoid market-closure mismatches, and check estimation uncertainty in conditional covariances. Where factors are nontraded, choose deliberate instruments and check whether their conditional moment implications agree with the fitted prices of risk. [PDF pp. 10–14](../../Finance/SDF_Nagel_2013.pdf#page=10)

## Why unrelated proxies can fit the same cross section

Write the test returns as $r_t=Bp_t+\varepsilon_t$, with $\mu_r=B\mu_p$, $E[\varepsilon_t]=0$, and $E[\varepsilon_t\tilde f_t']=0$. The $K$ underlying factors $p_t$ drive test-asset comovement. Regressing on $J$ proposed factors $\tilde f_t$ yields

$
\widetilde B=B H,\qquad
H=\operatorname{Cov}(p_t,\tilde f_t)\operatorname{Var}(\tilde f_t)^{-1}.
$

When $H$ has row rank $K$, solve $H\lambda=\mu_p$ to get $\widetilde B\lambda=\mu_r$. For $J=K$ this requires an invertible cross-loading matrix. Pairwise nonzero correlations alone are insufficient, so a replication should calculate its singular values. The original 25 portfolios have time-series $R^2$ often over 90% against the Fama–French factors. Most of the mean-return variation therefore lives in a test span that many fitted three-factor models can approximate. Small pricing errors can mean low power, even when a specification test has the right asymptotic size.

Re-estimate the model with assets that add independent pricing directions, such as industry portfolios or portfolios formed on characteristics with little alignment to the original sorts. Fit prices of risk without these new assets first to see whether the improvement comes through prediction or re-estimation. Put the traded factors' own mean restrictions into the model. In simple-excess-return units their premia equal their means. In log units use the appropriate Jensen correction. A valid rotation of a correctly dimensioned traded factor system changes the risk-premium vector but should preserve fitted returns if the factor-pricing constraint is carried through. For each conditional model report the fitted premium’s time-series variation and evaluate conditional moments held out from estimation. For a simulation, generate $p_t$, set $r_t=Bp_t+\varepsilon_t$, and let $\tilde f_t=Cp_t+u_t$ with full-rank $C$ and independent errors. A two-pass fit can price despite large proxy noise. Then introduce an extra test payoff with a priced component outside $B$ and compare rejection and prediction results. [PDF pp. 12–14](../../Finance/SDF_Nagel_2013.pdf#page=12)

## Economic kernels, frictions, and beliefs

The ICAPM construction substitutes the intertemporal budget identity into the Epstein–Zin kernel. In the review’s convention, discount-rate news is the upward revision in discounted expected future wealth returns, and cash-flow news is the current wealth return surprise plus that discount-rate news. The centered homoskedastic kernel is $-\gamma N_{\rm cf}+N_{\rm dr}$. A persistent increase in expected future returns raises the marginal value of wealth today through changed opportunities. For an estimated VAR $x_{t+1}=A x_t+u_{t+1}$ with a selector $e_r$ for the wealth return, the news about future returns beginning at $t+2$ is $e_r'\rho A(I-\rho A)^{-1}u_{t+1}$. This geometric sum requires spectral radius of $\rho A$ below one. An extension includes revisions to expected conditional risk. Impose the relative risk prices from the model, propagate VAR-estimation uncertainty, and check that the unrestricted forecast dynamics do not imply investment behavior inconsistent with the maintained wealth portfolio. Evidence reviewed finds growth stocks' market loading linked more to discount-rate news and value stocks more exposed to cash-flow news in the post-1963 sample.

Long-run-risk approaches substitute out the wealth return instead. With correlated persistent shocks to future consumption and a separate volatility state, their kernel prices discounted news about future consumption growth and risk in addition to current consumption surprises. A small persistent component can be difficult to estimate and large enough to affect the SDF. Compare estimates across forecasting specifications and report uncertainty in persistence. Production evidence gives economic mechanisms for different exposure, and a production-only model with a reduced-form SDF does not identify the origin of that SDF. Disaster models require moments beyond a lognormal approximation. Liquidity extensions add a factor $L_t/L_{t+1}$ to a consumption kernel, raising the marginal valuation of payoffs in low-liquidity states. Evidence based on stockholders' consumption, market liquidity reversals, or broker-dealer leverage concerns distinct shocks and measures, so test each proxy's timing and fit on its stated interpretation. A leverage constraint can also lift the zero-beta intercept and flatten the security market line. [PDF pp. 15–21](../../Finance/SDF_Nagel_2013.pdf#page=15)

If investors act under subjective measure $Q$ and the data follow $P$, let $L_t=dQ/dP|_{\mathcal F_t}$ for equivalent measures. Then

$
E_t^Q[M_{t+1}R_{t+1}]=1
\quad\Longrightarrow\quad
E_t^P[(L_{t+1}/L_t)M_{t+1}R_{t+1}]=1.
$

Thus a fitted aggregate factor can reflect distorted beliefs, marginal utility, or their joint movements. In a two-agent economy, a sophisticated arbitrageur can satisfy an objective Euler equation and still require compensation for trading against investors who move prices. The survey reviews sentiment measures based on analyst forecast dispersion, breadth of ownership, style flows, and aggregate sentiment proxies. Low institutional ownership, low liquidity, and high idiosyncratic volatility can proxy for limits to arbitrage, though they can also share omitted exposures. Examples of sharper tests are to compare long and short legs, separately estimate interactions with borrow availability and sentiment, and study when forecast errors resolve around earnings releases. Lag the sentiment and ownership data to their actual publication dates. The survey finds some results vary with the particular proxy and emphasizes links between slow information diffusion and return predictability. [PDF pp. 21–24](../../Finance/SDF_Nagel_2013.pdf#page=21)

## Learning and the meaning of an out-of-sample result

The review recreates a Lewellen–Shanken learning example. Let dividends $D_1,\ldots,D_t$ be iid with fixed but unknown true mean $\mu$ and variance $\sigma^2$. A risk-neutral investor with a diffuse prior estimates $\mu$ by $\bar D_t$, giving $P_t=\bar D_t/(R_f-1)$ with constant gross $R_f>1$. The update $\bar D_{t+1}=\bar D_t+(D_{t+1}-\bar D_t)/(t+1)$ implies the excess dollar payoff

$
X_{t+1}=D_{t+1}+P_{t+1}-R_fP_t
=k_t(D_{t+1}-\bar D_t),\qquad
k_t=1+\frac{1}{(t+1)(R_f-1)} .
$

The investor's subjective conditional mean payoff is zero. Under the objective law, the tradable rule holding $\bar D_t$ shares earns $E[X_{t+1}\bar D_t]=-k_t\,\sigma^2/t$. Independence of the next dividend and the sample mean gives $E[D_{t+1}\bar D_t]=\mu^2$, while $E[\bar D_t^2]=\mu^2+\sigma^2/t$. Simulation can reproduce the result using repeated dividend paths at fixed $\mu$ and tracking the payoff at the same learning age $t$. It is an expectation over repeated learning histories. A time-series test in one market history has changing $t$ and dependence through overlapping prior data.

A true post-publication forecast is evidence against a purely accidental in-sample relation when specification, vintages, and costs are preserved. An expanding-window exercise using a historical sample can still be selected after researchers have seen its results. Nagel reports two distinct estimates of decay from the then-current literature. McLean and Pontiff’s 2012 version studied 82 published characteristics and estimated around 35% average post-publication decay. Lewellen’s 2013 version used 15 characteristics, expanding training windows, and next-month forecasts, and found around 20–30% weaker predictability relative to in-sample estimates. These are results from the versions reviewed and their respective decay definitions. International and historical backfills support several value, momentum, issuance, growth, and volatility findings, with weaker international support for accruals. Use genuine release dates, compare publication cohorts on like liquidity and valuation scales, and separate trading costs from gross return decay. Learning, prior selection, changing trading costs, and changes in competition can all affect these comparisons. [PDF pp. 25–28](../../Finance/SDF_Nagel_2013.pdf#page=25)
