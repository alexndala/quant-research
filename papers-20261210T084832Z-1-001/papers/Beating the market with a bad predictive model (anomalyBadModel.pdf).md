# Beating the market with a bad predictive model

Ondřej Hubáček and Gustav Šír, *International Journal of Forecasting* 39 (2023), 691–719; copyright/publication processing 2022. DOI 10.1016/j.ijforecast.2022.02.001. [Source PDF](<../../Finance/anomalyBadModel.pdf>). Printed page 691 is PDF page 1. Core results are in sections 3–4, NBA experiments in section 5, and simulations in Appendix A.1.

## Why this matters

Prediction accuracy and decision value are different objectives. A forecast can have larger squared error than a market quote yet still identify the profitable side of a trade. The paper makes that distinction explicit by studying the joint distribution of true values, market prices, and a trader's estimates, then proposes training a predictor to disagree with the market in useful ways.

Its central contribution is a residual-decorrelation perspective: when a model is less accurate than the market and shares its errors, reducing that shared error can improve trading decisions even if conventional predictive performance deteriorates. The authors illustrate the idea analytically and obtain positive average round-level returns in an NBA betting experiment. The work does not show that arbitrary noise is valuable, that information is unnecessary for exploiting an actually efficient market, or that worse probability calibration is always desirable.

## Joint market model and the trading objective

Each opportunity has a latent true value $R$, market-maker estimate $M$, and trader estimate $T$, with joint distribution $P(R,M,T)$. In a stock example these are monetary values; in a two-outcome betting market they are probabilities for a selected outcome. The maker quotes prices first; the taker can choose a side or abstain. That sequencing gives the taker an option the maker does not have.

For idealized zero-spread stock trading, buy when $T>M$ and sell when $T<M$. Conditional true unit returns are $(R-M)/M$ for buying and $(M-R)/M$ for selling. For a binary bet with fair decimal odds $1/M$, the corresponding expected returns are $R/M-1$ for the selected outcome and $(1-R)/(1-M)-1$ for its complement. Actual offered odds include a margin and must replace these fair prices in implementation.

Only the side chosen depends on $T$ under a fixed-stake rule. The magnitude of true expected unit profit depends on $R$ and $M$, not on how far $T$ overshoots. For example, $R=10$, $M=9$, and $T=15$ yields a profitable buy despite the trader's much larger valuation error. Likewise $R=0.6$, $M=0.5$, $T=0.9$ gives actual expected betting ROI 20%, although the model predicts 80%. This is a statement about direction and conservative sizing, not a guarantee that investing according to the exaggerated forecast is safe.

Among the six possible strict orderings of $(R,M,T)$, four imply a correct trading direction. Under IID continuous uniform draws, each ordering has probability 1/6, giving a 2/3 correct-direction frequency. That combinatorial example does not give a distribution-free 2:1 advantage in real markets. Expected profits depend on magnitudes, spreads, selection, and the actual joint distribution. Copying the market exactly gives no signal, even though its forecasting quality equals the maker's.

The paper's “essential profitability” condition identifies the existence of correctly sided opportunities. Existence is necessary for a strategy to profit but is not sufficient for an indiscriminate portfolio to have positive aggregate returns: wrong-sided opportunities can dominate. Nor does a positive arithmetic mean return ensure positive compounded growth at an arbitrary stake size.

## Decorrelation theorem and its boundaries

The authors focus on conditionally unbiased estimates, $E[M\mid R=r]=E[T\mid R=r]=r$, and define decorrelation as decreasing $\operatorname{Corr}(T,M\mid R=r)$, including movement below zero. The conditional formulation holds true value fixed and studies forecast errors, not merely raw correlation between price levels across different assets.

Theorem 4.1 proves an endpoint result. At correlation −1 and fixed $r$, the estimates lie on a negative-slope line through $(r,r)$. Apart from ties, they lie on opposite sides of the truth: either $T<r<M$ or $M<r<T$. Every chosen side is then correct, so changing the trader estimate cannot improve fixed-unit profit at the same market quote. The proof relies on perfect negative conditional correlation and unbiasedness; it is not a constructive method for learning such a predictor without observing $r$.

The paper explicitly acknowledges that it does **not** prove universal monotonic improvement as correlation falls between endpoints. Elliptical examples and simulations support that pattern in important inferior-model settings. If the trader has lower conditional error variance than the maker, intermediate decorrelation can hurt; with a less biased trader, reducing correlation can be severely counterproductive. Biased examples also break universal endpoint optimality. These qualifications are more precise than the conclusion's broad wording about decreasing correlation generally improving profitability.

The interpretation of unbiasedness needs care. $E[M\mid R]=R$ is not the same condition as probabilistic calibration $E[Y\mid M]=M$ for observed Bernoulli outcomes $Y$. Historical outcome bins and smoothed reliability curves cannot establish the first condition for every unobserved true probability. The paper's empirical calibration argument supports approximate pricing quality but cannot directly verify its conditional theorem assumptions.

There are also notation errors to avoid. Equation (43) equates covariance with a conditional variance; under $M=R+e$ and $E[e\mid R]=0$, the correct identity is $\operatorname{Cov}(M,R)=\operatorname{Var}(R)$, whereas $E[\operatorname{Var}(M\mid R)]$ is residual error variance. These are different quantities. The mechanism should be reconstructed in terms of residual errors rather than that printed equality.

## Kelly identity and the importance of the strategy class

In an ideal complete $n$-outcome betting market with no margin and a fully invested allocation, let true probabilities be $r_i$, quoted probabilities $m_i$, and forecast probabilities $t_i$. Maximizing expected logarithmic wealth under the **forecast** gives $f_i=t_i$. Evaluated under the truth,

$
g=\sum_i r_i\log\frac{t_i}{m_i}
=D_{KL}(r\Vert m)-D_{KL}(r\Vert t).
$

Thus that particular “bet the forecast probabilities” policy grows only if its KL divergence from truth is lower than the market's. The argument is specific to complete outcomes, full allocation, fair prices, and the stated probability model. It does not establish that every Kelly problem with cash, constraints, selective bets, or robust probability estimates has exactly the same formula.

The authors illustrate with true probabilities $(0.5,0.5)$, market probabilities $(0.3,0.7)$, and trader probabilities $(0.7,0.3)$. Both forecasts have equal KL distance from truth, so fully investing the trader probabilities gives zero expected log growth. A small fixed stake on the first outcome earns true expected ROI $0.5/0.3-1\approx66.7\%$.

Half-sizing both forecast allocations and retaining half in cash instead produces outcome wealth factors $0.5+0.35/0.3$ and $0.5+0.15/0.7$, giving

$
g=\tfrac12\log(0.5+0.35/0.3)+\tfrac12\log(0.5+0.15/0.7)\approx0.087.
$

This shows improvement over misspecified full-Kelly sizing, not a violation of the true-probability Kelly optimum. A correctly specified optimizer would use the true distribution and could choose a better allocation. The source occasionally reverses KL arguments in prose and prints cross-entropy without its minus sign. For implementation use $CE(r,t)=-\sum_i r_i\log t_i=H(r)+D_{KL}(r\Vert t)$.

## Proposed training losses

The theoretical squared-error modification is

$
L_{theory}=\frac1N\sum_i[(t_i-r_i)^2+\gamma(t_i-r_i)(m_i-r_i)],\qquad\gamma>0.
$

Under unbiased residuals the additional average product penalizes shared estimation error. It is not a normalized correlation penalty: scaling and bias affect its value. Completing the square shows that pointwise unrestricted optimization targets $r_i-\gamma(m_i-r_i)/2$, explicitly pushing against the market error. At prediction time $r_i$ is unknown, so learning must find stable features carrying that relation.

For sports outcomes, true probabilities are never directly observed. The practical loss instead uses binary realized label $y_i$:

$
L_{bet}=\frac1N\sum_i[(t_i-y_i)^2-\gamma(t_i-m_i)^2].
$

This is equation (61), and it is **not** algebraically the same as the residual-product loss. The paper acknowledges it as an intuitive surrogate rather than a formally optimal profit objective. For $\gamma<1$, holding features fixed and letting $p=E[Y\mid\text{features}]$, an unrestricted interior optimum is $t=(p-\gamma m)/(1-\gamma)$. This derived expression clarifies the extrapolation away from market probabilities; probability bounds and model capacity can force a boundary solution. At $\gamma=1$, the quadratic coefficient vanishes. A practical implementation must enforce a valid output domain, otherwise the objective may not have a finite unconstrained minimum.

The tested grid is $\gamma=0,0.2,0.4,0.6,0.8,1.0$. Stronger disagreement sacrifices accuracy and can eventually destroy profits. The paper does not provide a theorem selecting the optimal trade-off for a given strategy, and choosing the best value from final evaluation results introduces model-selection concerns.

## NBA data and model architecture

The experiment uses official NBA player box scores for seasons 2000–2014. Features aggregate player statistics for home and away teams from preceding games in the current season and preceding seasons. Inputs are two matrices, with players in rows and features in columns. A convolutional-network variant learns player-to-team aggregation, followed by fully connected layers predicting the home-win probability.

A detailed network specification is delegated to Hubáček's 2017 thesis: the article does not list all layer widths, convolution shapes, activation functions, optimizer settings, learning rates, regularization, epochs, player-ordering rules, roster handling, or feature normalizations. The authors say only the decorrelation parameter is varied while other settings are fixed. Exact network reproduction therefore requires that external specification; inventing a plausible CNN is not a replication of the reported architecture.

Both versions—with and without odds as an input feature—are evaluated. Adding odds should improve conventional prediction but can also make model errors more aligned with market errors. For 2010–2014, odds are Pinnacle closing odds. Earlier seasons use an aggregate of bookmakers. Reported approximate margins are 2.5% for Pinnacle and 4.5% for earlier bookmakers, with a later footnote giving Pinnacle around 2%. Precise de-vigging from the two offered odds into $m_i$, quote timestamps, and historical provider selection are not fully specified.

Closing odds are explicitly acknowledged as technically unavailable for placing a bet at that exact closing instant. The authors argue nearby quotes differ little and earlier odds may be easier to beat, but do not provide an executable earlier-quote backtest. Preserve this limitation: a closing-line historical return is not proof of attainable fills at the assumed price and stake.

Training follows chronology. The first evaluated season is 2006, trained on 2000–2005. The window expands to evaluate 2014 using 2000–2013. Across evaluated seasons 2006–2014 there are 9,093 games. Ten independently initialized/retrained full pipelines are run per setting. The article does not describe a separate nested chronological validation set used to choose $\gamma$ before the final evaluation.

## Portfolio sizing and accounting

Opportunities are grouped into rounds of approximately 15 contemporaneously available games. Each round starts with the same unit budget. Returns are then averaged **additively**, independently across rounds; wealth is not compounded from the prior round. This distinction is essential when interpreting “Kelly” results or annualizing the percentages.

Three sizing policies are compared:

- Uniform: equal stakes on opportunities with positive model-estimated expected returns.
- Sharpe: maximize estimated expected round profit divided by its standard deviation using sequential quadratic programming.
- qKelly: maximize the second-order approximation to expected logarithmic growth, used because full joint log optimization is computationally expensive.

For stake fraction $f_i$, decimal odds $o_i$, and win indicator $Y_i$, the correct net payoff is $w_i=f_i(o_iY_i-1)$. Hence $E[w_i]=f_i(o_ip_i-1)$ and $\operatorname{Var}(w_i)=f_i^2o_i^2p_i(1-p_i)$. The printed winning-payoff expression in equation (60), and an intermediate line of (62), have inconsistent parentheses; their final expected-return and variance formulas correspond to this corrected stake-scaled payoff.

The covariance model assumes different matches are independent and excludes simultaneous bets on both mutually exclusive outcomes of the same game. The model substitutes its predicted probability for $p_i$. Exact cash bounds, per-bet limits, SQP initialization/tolerances, and the construction of real NBA “rounds” with irregular scheduling are not fully specified. They must be recovered from the original implementation or documented as reconstruction choices.

For qKelly, $\log(1+w)\approx w-w^2/2$. The quadratic objective uses the **second moment** $E[w^2]$, which equals variance plus squared mean. Equating this exactly with mean minus half variance omits that squared-mean term; the correspondence to Markowitz is approximate. Neither the approximation nor fractional sizing supplies a universal drawdown constraint.

## Reported real-data results

Tables 3–4 report percentages of the round budget and predictive accuracy. Selected results retain the stated plus/minus quantities; the paper does not clearly identify them as standard deviations versus standard errors, and they should not be reinterpreted as market-history confidence intervals.

| Odds as feature | $\gamma$ | Sharpe return | qKelly return | Uniform return | Accuracy |
|---|---:|---:|---:|---:|---:|
| No | 0.0 | 0.38 ± 0.10 | 0.22 ± 0.11 | −5.12 ± 0.11 | 67.62 ± 0.03 |
| No | 0.4 | 1.74 ± 0.14 | 2.33 ± 0.30 | −1.73 ± 0.18 | 67.15 ± 0.10 |
| No | 0.8 | 1.10 ± 0.29 | −0.84 ± 1.24 | −0.39 ± 0.22 | 64.93 ± 0.35 |
| No | 1.0 | −1.92 ± 0.81 | −11.73 ± 2.74 | −2.59 ± 0.57 | 61.30 ± 0.48 |
| Yes | 0.0 | −0.12 ± 0.24 | −0.09 ± 0.16 | −3.83 ± 0.22 | 68.80 ± 0.06 |
| Yes | 0.4 | 1.49 ± 0.10 | 1.58 ± 0.28 | −1.30 ± 0.12 | 67.48 ± 0.10 |
| Yes | 0.6 | 1.02 ± 0.20 | 2.33 ± 0.70 | −1.15 ± 0.22 | 66.55 ± 0.10 |
| Yes | 1.0 | −1.22 ± 0.51 | −9.93 ± 1.68 | −2.25 ± 0.30 | 61.77 ± 0.44 |

Bookmaker favorite-prediction accuracy is reported around 69 ± 2.5 across seasons. Models including odds have raw Pearson correlation with bookmaker probabilities around 0.95, versus around 0.87 without them. These are raw estimate correlations, not direct observations of the theoretical conditional residual correlation given latent truth. The article does not supply a complete conditional-correlation-by-$\gamma$ table.

Moderate decorrelation improves the optimized sizing policies while accuracy declines. Uniform staking improves but remains negative for every tabulated setting. Thus the real experiment does not demonstrate that uniform betting becomes profitable, even though the analytical discussion uses fixed stakes to explain the mechanism. Strong decorrelation at $\gamma=1$ harms every policy. Nearly all games are reportedly bet upon, so the primary improvement is not simply selecting a tiny high-confidence subset.

Ten retraining runs share the same historical outcomes. Small dispersion across those runs measures algorithmic sensitivity, not independent evidence across ten market histories. The PDF does not report a serially robust hypothesis test, season-block bootstrap, multiple-hyperparameter correction, or a fully independent final holdout market. Its claim of statistically significant positive returns should be read with that inferential limitation.

## Appendix simulation

Appendix A.1 samples $(R,T,M)$ from a multivariate beta distribution. All means equal 0.5; market and trader marginal variances equal 0.054, estimated from bookmaker data, while true-probability variance is set to 0.08 to reflect a cited approximately 75% prediction ceiling. Pairwise correlations range over 0.85, 0.90, and 0.95. The table varies $\operatorname{Corr}(T,R)$ and $\operatorname{Corr}(T,M)$, averaging over the three $\operatorname{Corr}(R,M)$ values.

Each simulated round has 30 opportunities, fair odds $1/M$, and independent Bernoulli outcomes generated from $R$. Apply uniform and Sharpe sizing, reset the budget each round, and repeat 10,000 rounds. The article does not specify the exact multivariate-beta construction or seed; matching marginal moments and correlations does not uniquely determine a joint distribution, so that is a material missing input.

At $\operatorname{Corr}(T,R)=0.85$, reducing $\operatorname{Corr}(T,M)$ from 0.95 to 0.85 raises average Sharpe-policy profit from −1.73% to 11.15% and uniform profit from −5.46% to 3.14%, while accuracy remains about 70.1%. At trader-truth correlation 0.95, corresponding Sharpe returns are 20.79% and 25.30%. These are artificial fair-odds examples with no bookmaker margin, not magnitudes expected from the NBA experiment. Figure 9 separately illustrates conditional geometries around fixed true probabilities and positive, zero, or negative conditional correlation.

## Interpretation and implementation limits

The actionable research idea is to evaluate forecasts through the decisions they induce against prevailing prices, not only through aggregate accuracy. A model that is globally worse can still add conditional information relative to a misspecified market estimator. This does not contradict informational efficiency: genuine conditional mispricing or market-model misspecification remains necessary after costs.

A reproduction should retain separate prediction and decision metrics, implement the actual practical loss rather than its theoretical cousin, enforce probability bounds, nest hyperparameter selection chronologically, and evaluate attainable pre-close quotes. It should also distinguish round-budget returns from compounded wealth, assess dependence and market-history uncertainty, include stake limits and execution restrictions, and report failures as $\gamma$ rises. The paper offers no stock-market empirical test, capacity estimate, or guarantee that the method transfers unchanged from sports odds to equity forecasts. Its broad title is supported by a specific decision-theoretic mechanism and betting evidence, with those boundaries.
