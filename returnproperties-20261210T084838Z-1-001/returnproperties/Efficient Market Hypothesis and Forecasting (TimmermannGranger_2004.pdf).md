# Efficient Market Hypothesis and Forecasting

Allan Timmermann and Clive W. J. Granger, *International Journal of Forecasting* 20, 2004, pp. 15–27, DOI 10.1016/S0169-2070(03)00012-8. Source: [TimmermannGranger_2004.pdf](../../Finance/TimmermannGranger_2004.pdf).

## Why this matters

A model found with hindsight can forecast historical returns without providing a strategy that an investor could have selected and traded at the time. The authors make model discovery, available technology and learning part of the market-efficiency question. Their main contribution is a definition of efficiency relative to information, forecasting models and search procedures, together with a research framework for evaluating temporary predictability.

This is a conceptual and methodological article. It reviews empirical examples but does not provide a new complete forecasting competition, fitted trading rule or numerical backtest. Its practical value is to specify what a credible forecasting experiment must reconstruct and why a full-sample regression is insufficient.

## Five components of an efficiency experiment

The opening framework requires five objects: the forecasting models and estimators available at each date; the procedure used to select or combine them; the real-time information set and ideally its acquisition cost; an economic model of risk compensation; and trading costs, execution technology and holding constraints. A result conditional on only one of these is incomplete as a market-efficiency test.

“Model” is deliberately broad. It includes functional form, predictors, estimation method and sample window, such as expanding, rolling or exponentially discounted histories. Search technology is separate: a collection of good models does not establish that an investor knew which one to use. Searching across different selection algorithms adds another layer of model uncertainty.

The weak, semi-strong and strong forms differ in information scope: past prices and related market variables; all public information; and public plus private information. The paper discusses the difficulty of measuring private information and its costs. These classifications specify the test's conditioning set, not a hierarchy of guaranteed investment profits.

## Pricing restriction and joint hypotheses

Let $P_t$ be the asset price, $D_{t+1}$ its next cash distribution, $m_{t+1}$ an SDF, and $\mathcal I_t$ the information set. In the frictionless pricing framework,

$
P_t=E[m_{t+1}(P_{t+1}+D_{t+1})\mid\mathcal I_t].
$

For excess return $R_{t+1}$ relative to the risk-free return, the corresponding moment is

$
E[m_{t+1}R_{t+1}\mid\mathcal I_t]=0,
$

and therefore

$
E[R_{t+1}\mid\mathcal I_t]= -\frac{\operatorname{Cov}(m_{t+1},R_{t+1}\mid\mathcal I_t)}{E[m_{t+1}\mid\mathcal I_t]}.
$

Expected excess returns may vary predictably because risk compensation varies. Predicting those returns does not alone reject efficiency. Since the pricing kernel is not directly observed, an empirical rejection is joint with assumptions about risk premia and the model used to adjust them.

The paper emphasizes that efficiency is not synonymous with iid price increments. Conditional heteroskedasticity rejects a strict iid random walk but need not create economic profits. Discounted cumulative gains may be martingales under a risk-neutral measure while physical-measure returns remain predictable. Dividends, interest rates, probability-measure changes and required integrability must be handled consistently before turning that statement into a test on observed prices.

For an SDF-adjusted return $R^*_{t+1}=m_{t+1}R_{t+1}$, efficiency gives orthogonality to suitable functions of available information. This resembles forecast optimality: for a loss $L$ and forecast error $e$, an optimum satisfies a conditional first-order restriction involving $L'$. With quadratic loss it becomes $E[e_{t+1}z_t]=0$ for available instruments $z_t$. Unknown loss in forecast evaluation and unknown risk compensation in efficiency testing create analogous joint-hypothesis problems.

These are similarities, not an identity between squared-error accuracy and investment value. A smaller forecast MSE can coexist with lower utility or profits after the forecast is mapped into trades.

## Costs, constraints and economic profit

An expected 2% outperformance is not exploitable if the relevant purchase cost is 3%. Those numbers are an illustration in Section 2.3, not an empirical estimate of actual trading costs. Short-sale constraints may similarly prevent exploitation of an overpriced asset. Market impact makes capacity finite, defeating the inference that any positive expected return can be scaled into an unlimited money machine.

The paper denotes a profit mapping that depends on predicted returns, costs and feasible trades. Its schematic equality should not be read as requiring every admissible strategy to have exactly zero expected net profit. A nonpositive-best-profit or utility-comparison formulation is the economically relevant restriction when abstaining is feasible and costs create no-trade regions.

Costs and trading technologies change historically. A long-sample test therefore needs date-appropriate spreads, commissions, impact and constraints, rather than a single modern friction estimate retroactively imposed on all observations. Information acquisition and computation can be costs too. The article does not estimate those terms; it explains why omitting them changes the hypothesis being tested.

## Model availability and local efficiency

Let $M_t$ be the set of forecasting procedures available at date $t$, $S_t$ the available search technologies, and $\hat\theta_t$ parameters estimated only from information through $t$. A trading forecast is generated by a selected $m_{i,t}(z_t;\hat\theta_t)$, with $z_t\in\mathcal I_t$.

The proposed efficiency notion asks whether signals from models in $M_t$, selected by procedures in $S_t$, can earn economic profits. A modern technique that fits data from decades before it was invented does not demonstrate that contemporary investors could have used it. The paper allows a temporary innovation advantage before competitors adopt the method. It distinguishes efficiency at using existing methods from the harder question of whether the market was efficient at inventing them.

A locally profitable interval must be identifiable before its start using the allowed selection technology. Merely locating the favorable interval after seeing returns is not enough. The authors discuss bounding the duration of such opportunities or the magnitude of profits once costs and impact are considered. They do not estimate a universal permissible duration or profit bound; those remain part of the test specification.

For a set of candidate net economic gains $G_i$, the multiple-model null has the form

$
H_0:\max_{i\in M}E[G_i]\le0.
$

A valid comparison must account for having searched the full candidate universe, not use a single-model critical value after picking the best historical outcome. The article points to bootstrap-based data-snooping tests in Sullivan–Timmermann–White. It does not supply a complete bootstrap implementation, block length or all finite-sample critical values in this paper. Unrecorded discarded models remain a limitation because the effective search universe can exceed the reported one.

## Learning changes the forecasting target

Forecasts affect trades, and trades affect prices. If enough investors buy assets a model identifies as underpriced, current prices rise and prospective returns fall. A genuine opportunity can therefore weaken after discovery. Alternatively, an apparent anomaly can disappear because it was always sampling noise. The same out-of-sample failure is consistent with either mechanism; it cannot by itself identify which explanation is correct.

Recursive learning adds a second issue. Historical prices depend on the model and estimates investors held then; later prices depend on updated estimates. A return constructed from those prices can exhibit full-sample serial correlation even when there was no forecastable profit under investors' contemporaneous beliefs. Conditioning historical returns on the final-sample model uses a different information set from the one available at each trade.

Section 4 expresses prices schematically as $P_t=g(m_t(\hat\theta_t,z_t))$. The model choice and parameter updates can induce changing conditional return laws even if some underlying cash-flow process is stationary. This is a mechanism for endogenous nonstationarity, not a fitted structural model with estimated learning speeds in the article.

The empirical discussion cites disappearing UK small-cap premiums, weaker international stock-return forecasts around 1990, and technical-rule performance deteriorating after 1986. These are findings from other papers. The temporal association with discovery is consistent with learning but does not independently prove that publication caused the decline. The article presents no new event study separating capital adoption from data mining or changing risk premia.

## Forecasting approaches proposed

The authors favor adaptive searches capable of detecting temporary opportunities over reliance on one stable specification. They discuss random searches across models and assets, or comprehensive application of models to all available returns. Candidate families include nearest neighbors, genetic algorithms, neural networks and time-varying linear specifications. These are research directions, not validated recipes with fixed hyperparameters.

The central tradeoff is detection delay. Financial return signals are noisy and low-$R^2$, favoring long estimation windows. Opportunities that decay through learning favor short windows and rapid adaptation. A search only works if its evidence accumulates before its economic edge disappears. More computational search also produces more false discoveries, so adaptation does not remove the need for multiplicity control.

For window selection, the paper contrasts conventional five-year rolling histories, geometrically discounted histories and break-based windows. It describes reverse-ordered CUSUM monitoring to locate the most recent break, then fit mostly or entirely on post-break data. Using some pre-break observations can sometimes reduce variance enough to help. Exact break-test thresholds, minimum windows and discount parameters are not specified here; their cited original studies are needed for a numerical replication.

“Thick modeling” combines outputs from statistically similar models rather than selecting one thin winner. The authors suggest bootstrap calibration and cite favorable monthly allocation evidence elsewhere. They do not provide final combination weights or a universal aggregation rule. A reproduction of this proposal should treat combination and window choices as part of the recursively selected model, not tune them on the final evaluation period.

## Predictive densities and derivatives

Efficiency tests involving options cannot stop at the conditional mean of the underlying. For strike $K$, a call's model value is

$
C_t=E[m_{t+1}(P_{t+1}-K)^+\mid\mathcal I_t].
$

The nonlinear payoff depends on the joint conditional distribution of price and SDF. Knowledge of expected underlying return alone is insufficient. Predictable volatility is fully compatible with efficient option prices if those prices already reflect the best available volatility forecast. An alleged pricing opportunity must compare executable option prices, the model's risk-adjusted value and costs, not merely show that realized volatility is forecastable.

The same logic extends to skewness, kurtosis and other density features. The paper advocates studying density forecasts but does not implement or backtest a particular density model. Its statements about the state of the literature refer to the article's 2004 context.

## Reproducible research implication

There is no single dataset, sample split, final estimator or reported strategy Sharpe to recreate. The reproducible contribution is a research design: freeze date-specific information and available model families; record the search procedure; estimate and select recursively; translate forecasts into feasible positions; charge appropriate costs; evaluate economic gains under an explicit risk model; and calibrate inference for the search and dependence actually present.

The article's conclusion is compatible with temporary predictive gains and competition-driven decay. It does not establish that all adaptive strategies work, nor that every failed validation was once genuine alpha. Its most useful discipline is to evaluate the complete real-time discovery-and-trading process, rather than a historically successful model selected after its favorable period is known.
