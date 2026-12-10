# Trading with Concave Price Impact and Impact Decay

Natascha Hey, Trading Day—SQA & CQA, June 10, 2024; École polytechnique and Capital Fund Management. [Source PDF](<../../Finance/Execution_Natasha.pdf>). This is a 44-page slide deck with a duplicated slide, numbered 1–43. Its title page identifies Hey as presenter. Slide 2 connects the presentation to work with Jean-Philippe Bouchaud, Iacopo Mastromatteo, Johannes Muhle-Karbe, and Kevin Webster; it does not provide a complete standalone bibliography or proof appendix for those manuscripts. References below use physical PDF pages, which exceed displayed slide numbers by one after the duplicate on PDF p. 39.

## Why this matters

A price-impact model is used to choose trades, not merely to fit observed price changes. Two parameter values with similar statistical fit can induce very different position sizes and therefore very different realized profits. This presentation links a concave transient-impact model to a tractable signal-trading rule, calibrates its concavity and decay using proprietary futures metaorders, and evaluates the economic cost of using the wrong parameters.

The central insight is that optimal willingness to move the price depends jointly on signal strength, signal decay, impact decay, and changing liquidity. A trader should not apply a fixed transaction-cost allowance to every strategy. A persistent macro signal and a quickly fading news signal justify different fractions of forecast alpha being absorbed by impact. With several decay timescales, even a constant signal can generate a changing optimal impact path because temporary and persistent states must be managed together.

This is endogenous order sizing for a risk-neutral statistical-arbitrage objective. It is not the usual problem of executing a fixed parent quantity by a deadline with a prescribed inventory-risk penalty. The slides do not impose a target final position, budget, leverage cap, transaction fee, spread, or maximum participation rate. Those differences matter when transferring the formulas to an execution engine.

## Contribution and evidentiary status

The presentation combines four components: an extension of the Alfonsi–Fruth–Schied impact-state approach to concavity and changing liquidity; empirical parameter fitting on known metaorders; policy evaluation under impact-model misspecification; and an extension to multiple decay timescales. A final cross-impact section presents exploratory energy-futures evidence rather than a complete multivariate trading solution.

The state dynamics, objective, single-timescale policy, empirical sample size, fitted parameters, and several illustrative basis-point calculations are explicit. The slides do not supply a complete theorem with all admissibility and terminal conditions, a full stochastic-control derivation, the multi-timescale multiplier boundary-value problem, code, proprietary observations, parameter confidence intervals, or a documented out-of-sample live-trading experiment. This note distinguishes a reconstruction of the visible mathematics from procedures the source does not report.

## Impact state, signal, and objective

Let $Q_t$ denote cumulative signed executed quantity. Buying increases $Q_t$; selling decreases it. The nonlinear transient-impact model on PDF p. 14 is

$
I_t=h(J_t),\qquad h(x)=\operatorname{sign}(x)|x|^c,
$

$
dJ_t=-\frac{J_t}{\tau}\,dt+\lambda_t\,dQ_t,\qquad J_0=0.
$

Here $J_t$ is a latent signed order-flow state, $I_t$ is the associated price impact, $c$ is the power-law exponent, $\tau>0$ is the decay time, and $\lambda_t>0$ is the volume-to-state push factor. The empirically emphasized value $c=1/2$ gives square-root impact; $c=1$ gives a linear-impact special case. Between executions the state decays exponentially. Executions push that state in their signed direction, and the odd power function converts it into price displacement.

The presentation motivates concavity with metaorder impact conditional on order size relative to average daily volume, approximately proportional to $(|Q|/\mathrm{ADV})^c$. This static empirical scaling should not be confused with the dynamic state equation: identical total quantity executed over different durations can create different state paths because earlier pressure decays while later trades are still arriving.

The signal is a conditional expected future fundamental-price change over a forecast horizon $h>0$:

$
\alpha_t=E[S_{t+h}-S_t\mid\mathcal F_t].
$

The source contrasts a constant signal with an Ornstein–Uhlenbeck-style signal,

$
d\alpha_t=-\frac{\alpha_t}{\theta}\,dt+\sigma\,dW_t,
$

where $\theta$ is the signal's mean-reversion timescale. The price impact represents a change caused by the trader; alpha is intended to represent price movement independent of that trading. Confounding the two during estimation would lead the optimizer to treat its own price pressure as information.

The displayed risk-neutral objective, PDF p. 17, is

$
\max_Q E[Y_T]
=\max_Q E\left[\int_0^T(\alpha_t-I_t)\,dQ_t\right].
$

The slides call this portfolio profit and loss. It is a model-specific signal-capture objective, not a complete marked-to-market accounting identity for every possible execution convention. In particular, jump execution prices, terminal liquidation, financing, inventory limits, and cash-account conventions are not fully specified. The interior solution below should be interpreted within this formulation rather than asserted to solve a more general portfolio problem.

## Single-timescale solution and a reconstructible derivation

Parameterize liquidity by $\lambda_t=e^{\gamma_t}$. Inverting the state equation gives

$
dQ_t=e^{-\gamma_t}\left(dJ_t+\tau^{-1}J_t\,dt\right).
$

This expresses the control in impact-state coordinates. Instead of directly optimizing a path of cumulative volume, choose an impact-state path and recover the necessary trades. For differentiable deterministic signal and liquidity paths, the slide's interior optimal impact is

$
I_t^*=\frac{\tau^{-1}+\dot\gamma_t}{(1+c)\tau^{-1}+\dot\gamma_t}\alpha_t
-\frac{\dot\alpha_t}{(1+c)\tau^{-1}+\dot\gamma_t}.
$

The formula is equation (5) on PDF p. 17. Its denominator must be positive for the intended concave optimization. Dot notation here means time derivative. A Brownian signal does not possess an ordinary time derivative; applying the formula to stochastic alpha requires the relevant conditional drift formulation and admissibility argument. The slides use the OU example but do not give the full stochastic derivation.

The following derivation reconstructs the interior calculation and exposes the boundary qualification. Define the primitive

$
H(J)=\int_0^J h(x)\,dx=\frac{|J|^{1+c}}{1+c}.
$

Substitute the expression for $dQ$ into the objective and integrate the terms involving $dJ$ by parts. For continuous finite-variation paths, the result is the boundary expression $[e^{-\gamma_t}(\alpha_tJ_t-H(J_t))]_0^T$ plus

$
\int_0^T e^{-\gamma_t}\left[
\left((\tau^{-1}+\dot\gamma_t)\alpha_t-\dot\alpha_t\right)J_t
-\left(\tau^{-1}+\frac{\dot\gamma_t}{1+c}\right)|J_t|^{1+c}
\right]dt.
$

When boundary contributions are fixed or otherwise handled consistently, differentiation of this integrand with respect to $J_t$ gives the displayed optimal-impact rule. This calculation is a transparent reconstruction, not an additional theorem quoted from the slides. A freely chosen endpoint can make the boundary term control-dependent, and jumps require an explicit block-trade cost convention. Neither can be dropped without justification.

For $c>0$, the penalty in the integrand is strictly convex in the state when its coefficient is positive. The presentation's no-price-manipulation condition, PDF p. 21, is

$
\tau\dot\gamma_t>-(1+c).
$

It ensures positivity of the denominator and the interior penalty coefficient. The accompanying explanation warns that sharply changing liquidity can allow a trader to move prices in a low-liquidity period and unwind in a high-liquidity period at a profit. The deck does not prove a general absence-of-manipulation theorem for arbitrary discontinuous strategies, terminal conventions, and multiasset models, so the condition should remain attached to the visible single-state setup.

Once $I_t^*$ is known, the corresponding state in the PDF p. 14 convention is

$
J_t^*=\operatorname{sign}(I_t^*)|I_t^*|^{1/c},
$

and its implied trading increments follow from the inverse state equation. This distinction between an impact target, an impact state, and an executed quantity is essential. The table of optimal impact levels is not a table of target positions or participation rates.

## Numerical illustrations: alpha decay and changing liquidity

With constant alpha and constant liquidity, the interior rule reduces to

$
I^*=\frac{\alpha}{1+c}.
$

For square-root impact, the optimal displacement is two-thirds of alpha; for linear impact, one-half. The macro-strategy example has a 60-basis-point signal and a 40-basis-point impact target. This is a model-implied optimal price displacement, not a statement that a 40-basis-point average execution fee is acceptable or that net strategy return is exactly 20 basis points.

For mean-reverting alpha with conditional drift $-\alpha_t/\theta$ and constant liquidity, the square-root illustration uses

$
I_t^*=\frac23\alpha_t\left(1+\frac{\tau}{\theta}\right).
$

A 90-basis-point news signal with $\tau/\theta=1/5$ gives an initial impact target of 72 basis points. Faster signal decay increases urgency relative to a persistent signal, while faster impact decay makes maintaining an impact state require more ongoing trading. The ratio of timescales, not just alpha magnitude, therefore determines the willingness to move prices.

PDF p. 20 changes the example to $\alpha=90$ basis points and $\tau/\theta=1/15$. Constant liquidity gives 64 basis points. The displayed examples give 72 basis points when liquidity deteriorates and 60 when it improves. The slide does not state the complete $\gamma_t$ paths behind those last two numbers, so those paths cannot be reproduced uniquely from the table. In the model $\gamma$ controls the cost of pushing the state; a larger value corresponds to more price pressure for a given trade. Changes in this parameter also affect the value of trading sooner rather than later.

These examples illustrate the interior rule. They do not quantify realized transaction-cost savings, utility gains after risk aversion, or performance for an executable constrained portfolio. They also do not prescribe a hard universal cap of two-thirds of alpha: the formula itself changes with signal drift, liquidity drift, and the impact model.

## Empirical calibration on known metaorders

PDF p. 23 reports a proprietary Capital Fund Management futures dataset with approximately $1.9\times10^5$ metaorders from 2012–2022. Order sizes relative to average daily volume span roughly 0.01%–10%, as described in the deck. Example records contain product, date, start and end times, start and end prices, a volatility scale $\sigma$, signed order quantity $Q$, volume scale $V$, and a count $N$. The slides do not provide a complete instrument list, exact sample endpoints, contract-roll convention, metaorder-identification algorithm, exclusions, overlapping-order treatment, or the definition of $N$.

The calibration normalizes order size by $V$ and assumes uniform execution over each metaorder's recorded interval. A reconstruction can define normalized rate

$
q_j=\frac{Q_j/V_j}{T_j^{\mathrm{end}}-T_j^{\mathrm{start}}}
$

while that order is active, preserving its sign. The slide labels this quantity $Q_t$, although it is a rate rather than cumulative volume; the distinction must be repaired when implementing the state dynamics. In the empirical convention, the state evolves as $dJ=-J\,dt/\tau+dQ^{\mathrm{normalized}}$ and a scale coefficient is estimated outside the nonlinear transform.

For a constant signed rate $q$ over a time step $\Delta$, this equation can be propagated exactly as

$
J_{t+\Delta}=e^{-\Delta/\tau}J_t+\tau q(1-e^{-\Delta/\tau}).
$

This exact update is derived from the displayed state equation; it is not a numerical discretization specified by the source. It prevents a simulation step size from silently altering the estimated decay time. Between orders, set $q=0$. Aggregation of concurrent orders and the scope over which the state is carried remain choices requiring information absent from the deck.

Observed price change is normalized by $\sigma$. For a candidate pair $(c,\tau)$, the model fits a scale coefficient multiplying $h(J^{\mathrm{end}})-h(J^{\mathrm{start}})$, then compares $R^2(c,\tau)$. PDF p. 26 reports $\hat c=0.5$, $\hat\tau=0.3$ days, and an estimated outer prefactor of about 1.5. The empirical outer prefactor is not automatically the same numerical object as the state push factor in the theoretical equation: moving a scale through a power function changes it by a power of $c$.

The displayed statistical-fit surface is normalized by its maximum. A ratio of $R^2$ values is not a p-value, likelihood ratio, or confidence level despite the slide's “significance ratio” terminology. Neither standard errors nor a full fitting grid, objective weighting, intercept convention, cross-validation split, or noise model is supplied. Absolute fit is low in the later two-timescale plot, around 0.023–0.029 on its displayed scale; explaining a small fraction of individual price changes can still identify an average effect, but precision cannot be inferred from that statement alone.

## Public tape versus identified parent orders

Aggregate public order flow conditions price changes on signed volume over a chosen interval. PDF pp. 27–29 emphasize that this object can have a sigmoidal shape rather than the square-root shape of known metaorders. Extreme imbalance need not produce a proportionately large move: prices can remain pinned while liquidity is replenished, and informed changes in expected order signs can matter more than raw imbalance.

The empirical plots compare short, 30-second bins with much longer, three-hour bins. The table reports $(c,\tau,\lambda)=(0.5,0.3\text{ days},1.5)$ for metaorders and approximately $(0.5,0.5\text{ days},1.1)$ for public market tape. These values are calibration outputs in the deck's normalization, not universal futures constants. The source does not fully describe trade signing, bin construction, tape universe, treatment of simultaneous flow, or how the public-flow estimator separates endogenous liquidity response from impact.

The methodological implication is that one should not replace a labeled-parent-order impact curve with an unconditional tape-imbalance curve without checking what conditional object is being estimated. A lower fitted coefficient on public data can reflect aggregation, cancellation of opposite flow, or liquidity adaptation, rather than a reduction in the impact of a particular institutional order.

## Economic cost of misspecification

The proposed test first computes a trading policy under candidate parameters $(c,\tau)$, then evaluates that policy under a designated true model with $c^*=0.5$ and $\tau^*=0.3$ days. The true-model designation is a calibration assumption for the exercise. It does not establish that the fitted values are the physical truth.

For constant liquidity, the candidate impact target has the form $(\alpha_t-\tau\dot\alpha_t)/(1+c)$. The policy must then be mapped back into quantities using the scale fitted for that candidate model. PDF p. 30 uses a convention with a prefactor in the impact function and includes a corresponding inverse-scale factor in the state mapping. An implementation must use one internally consistent convention rather than combine that expression with the earlier unit-prefactor state without transformation.

The statistical comparison plots $R^2(c)/R^2(\hat c)$ or $R^2(\tau)/R^2(\hat\tau)$. The economic comparison plots the candidate policy's true-model expected objective divided by the true-parameter policy's objective. The concavity-fit profile is roughly symmetric near $0.5$, but the profit profile is sharply asymmetric. Underestimating the exponent can produce excessively aggressive trading and negative objective values in the plotted example; overestimating it sacrifices opportunity more gradually.

The decay exercise is also asymmetric. The fitted objective deteriorates much more slowly over some parameter ranges than the policy's profit does. In the plot, using a shorter decay time than the calibrated value leaves the profit ratio relatively flat; choosing a much longer time can sharply damage it. The qualitative phrase “underestimate impact decay” on the conclusion slide is ambiguous between a decay rate and a decay time. The figure's parameter is $\tau$, so the reproducible interpretation is to examine the conservative side in terms of the plotted time parameter rather than infer an opposite recommendation about $1/\tau$.

No exact profit-ratio table, alpha-process calibration, simulation seed, number of draws, or fully specified uncertainty model behind the shaded one- and three-standard-deviation regions is given. Consequently, the direction of asymmetry is supported by the figure, while precise loss probabilities or robust parameter buffers cannot be reconstructed from the deck. The practical lesson is to measure parameter error in policy-value units as well as regression-fit units.

## Multiple timescales and cross-impact outlook

The extension replaces the single state with $N$ states driven by the same trading control:

$
I_t=\sum_{n=1}^N w_n h_n(J_t^n),\qquad
dJ_t^n=-\frac{J_t^n}{\tau_n}\,dt+\lambda\,dQ_t.
$

The states cannot be chosen independently: each must imply the same $dQ_t$. The slides enforce this with Lagrange multipliers and show an optimal-impact expression involving weighted signal derivatives and multiplier derivatives. For the linear case $c=1$, the multiplier solves a second-order linear ordinary differential equation. Its coefficients and boundary conditions are not supplied. The objective decomposition printed as a weighted sum of individual-state objectives also needs weights summing to one to preserve the alpha term as written; that normalization is not explicitly stated.

A two-timescale fit reports a short time of approximately 0.3 days and a long time of approximately 65 days. The latter is described as permanent on the trading horizon, and the slow component contributes about one-third of impact in the illustration. A 65-day exponential is not literally permanent at infinite horizons. The figures show smoother entry and exit behavior than the one-timescale solution because rapid transient buildup interacts with the slower state. They do not provide a complete ready-to-code constrained optimizer.

The final evidence concerns energy-futures return correlations across maturities and cross-impact conditioned on trading another product. The cross-impact normalization uses signed quantity in one instrument relative to the square root of the two instruments' volume scales. Curves differ when the two products are traded in the same direction, opposite directions, or without a simultaneous trade. These are exploratory empirical relationships. Correlation alone does not identify causal cross-impact, and the deck supplies no fully estimated multivariate decay kernel or globally manipulation-free multiasset solution.

## Research use and limitations

The single-timescale interior policy and a uniform-rate state calibration can be reconstructed from the slides, with terminal conditions, scaling, and data filters made explicit. Exact empirical replication requires proprietary metaorders and additional documentation. The stochastic and multi-timescale control problems require details beyond the displayed formulas.

The strongest transferable result is a workflow: estimate the economically relevant impact object, preserve the distinction between states and executed quantities, derive the policy under explicit admissibility conditions, and evaluate misspecification by realized policy value under alternative models. Statistical goodness of fit alone does not control the cost of an optimizer exploiting an incorrect nonlinear impact curve.
