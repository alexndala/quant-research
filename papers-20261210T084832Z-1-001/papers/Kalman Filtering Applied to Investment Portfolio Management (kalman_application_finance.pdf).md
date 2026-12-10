# Kalman Filtering Applied to Investment Portfolio Management

Alwyn J. Hoffman (2024), chapter in *Applications and Optimizations of Kalman Filter and Their Variants*. DOI: 10.5772/intechopen.1004788. [Source PDF](<../../Finance/kalman_application_finance.pdf>). The file has 23 PDF pages, including a publisher cover; chapter pages 1–22 correspond to PDF pages 2–23.

## Why this matters

A spread that appears stationary during formation can acquire a persistent component after a trade is opened. Trading every departure from its historical mean as a temporary mispricing then produces long holding periods and potentially severe losses. Partial cointegration addresses this problem by separating a transitory autoregressive component from a permanent random-walk component. A Kalman filter estimates those latent components from the observed spread. Trading uses the transitory estimate, while realized profit still depends on the full tradable portfolio.

This chapter is a synthesis, not the original invention of partial cointegration or a single newly estimated experiment. It combines Clegg and Krauss's partial-cointegration framework, Hoffman's Johannesburg Stock Exchange application, and Lu and coauthors' structural-break classifier and reinforcement-learning strategy. These are distinct studies, markets and horizons. Their performance numbers should not be presented as one jointly validated Kalman/CNN/RL trading system.

Its practical contribution is an organized route from spread estimation to latent-state extraction, trade thresholds, break detection and decision optimization. Its main limitation is incomplete experimental specification, compounded by several conflicts between prose and figures. The mathematical reconstruction below separates the reproducible core from source-reported performance and missing inputs.

## Baseline cointegration and positions

For a dependent price $y_t$ and a vector of explanatory prices $x_t$, equation (1) is

$
y_t=c_0+b'x_t+e_t.
$

Ordinary cointegration requires individual price series with suitable integration properties and a stationary residual $e_t$. This is different from correlation of returns. The chapter discusses Engle-Granger residual testing, Johansen multivariate testing and an ADF stationarity check. Passing a finite-sample test is evidence conditional on its specification, not a guarantee of future mean reversion. A stationary process also need not have the simple monotone pull toward zero suggested by informal language; the later AR(1) assumption supplies a particular dynamic structure.

A portfolio of one share of $y$ and $-b_j$ shares of each explanatory instrument has price $y_t-b'x_t=c_0+e_t$. Over a holding period with fixed coefficients, changes in its marked value equal changes in the residual. The intercept affects its level but not its price changes. Share weights, dollar weights and portfolio return weights must be kept separate. Regression coefficients do not automatically make this position dollar-neutral or beta-neutral.

Standardize the residual using formation or trailing estimates:

$
z_t=\frac{e_t-\mu_e}{\sigma_e}.
$

The baseline rule in equation (2) buys the residual portfolio at a sufficiently negative score and shorts it at a sufficiently positive score, closing at zero or another designated exit. The displayed example uses thresholds of -2 and +2. Given the above residual orientation, positive-spread convergence is profitable for a **short** residual position. Figure 1's accompanying text calls an upper-threshold position “long,” so the execution sign must be determined from the actual portfolio definition rather than copied from that label.

The chapter requires each candidate share to have a complete history over the formation period. It periodically extracts new relationships, tests their admissibility and retains the model while a trade is open. It lists stop losses and profit targets as alternative exits. It does not give a complete schedule for model refresh, tie handling among simultaneously eligible sets, test lag selection or allocation when histories are missing.

The statement that threshold-to-zero trading guarantees profit excludes failure to converge, costs and execution frictions. It is an accounting observation conditional on a successful exit of a fixed tradable spread, not a riskless-arbitrage theorem. Short financing, corporate actions and the capital needed to maintain positions also matter for an implementable return calculation.

## Partial cointegration as a state-space model

Equations (4)–(9), PDF page 9, decompose the observed spread into measurement noise, mean-reverting state and random walk:

$
e_t=y_t-c_0-b'x_t=m_t+w_t+v_t,
$

$
m_t=\rho m_{t-1}+\eta_t,\qquad w_t=w_{t-1}+\xi_t,
$

with $-1<\rho<1$, independent mean-zero Gaussian innovations $\eta_t\sim N(0,q_m)$ and $\xi_t\sim N(0,q_w)$. Here $q_m=\sigma_{mr}^2$ and $q_w=\sigma_{rw}^2$. The chapter's $\epsilon_{s,t}$ is represented by $v_t$; its measurement-noise variance is not fully calibrated in the empirical description.

A compact implementation, conditional on already observed prices and fixed regression coefficients, uses the two-dimensional hidden state $a_t=(m_t,w_t)'$:

$
a_t=Fa_{t-1}+u_t,\quad F=\begin{pmatrix}\rho&0\\0&1\end{pmatrix},\quad Q=\operatorname{diag}(q_m,q_w),\quad e_t=Ha_t+v_t,\quad H=(1,1).
$

This is a transparent re-expression of the chapter's state model. Its equation (17) instead includes explanatory price $x_t$ as an additional state and observes both $y_t$ and $x_t$, using the regression coefficient in the observation matrix. The two-state residual representation avoids treating an observed explanatory price as hidden. With a nonzero regression intercept, subtract it explicitly; the printed matrix display does not show an intercept state.

The Kalman recursion is

$
\widehat a_t^-=F\widehat a_{t-1}^+,\qquad P_t^-=FP_{t-1}^+F'+Q,
$

$
S_t=HP_t^-H'+R,\qquad K_t=P_t^-H'S_t^{-1},
$

$
\widehat a_t^+=\widehat a_t^-+K_t(e_t-H\widehat a_t^-),
$

$
P_t^+=(I-K_tH)P_t^-(I-K_tH)'+K_tRK_t'.
$

Here $R$ is observation-noise variance. The final expression is the Joseph covariance update, useful for numerical stability. The source gives these equations on PDF pages 9–10. A state mean is a vector; the equivalent expression is $(I-KH)\widehat a^-+Ke$, with matrix multiplication in that order. The source's alternative ordering is dimensionally awkward if read literally.

Higher gain gives more weight to the new measurement, but the gain in a statistically specified filter follows from $F,Q,R$ and state uncertainty. An independently tuned scalar “Kalman gain” is a trading-model modification, not automatically the minimum-variance gain of that same state-space model. This distinction is particularly relevant to Hoffman's empirical sensitivity exercise.

Section 5 starts the mean-reverting state at zero and assigns the initial spread to the random-walk state. It then filters observations forward. Initial covariance, diffuse-initialization treatment and warm-up length are not stated. Use filtered rather than full-sample smoothed states to construct live trading signals; smoothing would introduce future information unless used only for retrospective diagnostics.

## Parameter identification and degeneracies

For the simplified model with stationary $m_t$, independent innovations and no additional measurement noise, let $v_k=\operatorname{Var}(e_t-e_{t-k})$. Equation (23) can be simplified algebraically to

$
v_k=\frac{2 q_m(1-\rho^k)}{1-\rho^2}+kq_w.
$

This follows because the stationary variance of $m_t$ is $q_m/(1-\rho^2)$, its lag-$k$ covariance is that variance times $\rho^k$, and a $k$-period random-walk increment has variance $kq_w$. This derivation clarifies that $q_m$ is innovation variance, not the unconditional variance of the transitory level.

The chapter's equations (20)–(22) recover parameters from the first three variogram ordinates:

$
\rho=-\frac{v_1-2 v_2+v_3}{2 v_1-v_2},\qquad q_m=\frac 12\frac{\rho+1}{\rho-1}(v_2-2 v_1),\qquad q_w=\frac 12(v_2-2 q_m).
$

Estimated moments need not yield admissible parameters in finite samples. Check $|\rho|<1$, $q_m\geq 0$, $q_w\geq 0$ and the denominator before using this formula. If $q_m=0$, then $2 v_1-v_2=0$ even when no meaningful transitory persistence exists. Thus the text's suggestion that only $\rho=1$ produces a singularity is too strong. An additional independent measurement-noise component also changes the variogram moments, so the formula cannot be applied unchanged while freely estimating a nonzero $R$.

The reported measure of transitory variation is

$
R_{mr}^2=\frac{2 q_m}{2 q_m+(1+\rho)q_w}.
$

Under the simplified assumptions this is the fraction of one-step spread-increment variance due to the transitory state. It is not a stationary-level variance share of the complete spread, since the random-walk level has no fixed unconditional variance. The chapter sometimes moves between variation and price-fluctuation language; an implementation should retain the increment interpretation.

Equation (24) supplies a steady-state gain formula. Solving the Riccati recursion above is an alternative implementation of the stated filter structure, with the chosen observation-noise convention documented. Near-unit persistence, negligible transitory variance and a vanishing random-walk variance require separate numerical handling. A negative $\rho$ implies alternating transitory dynamics; it is stationary but should not be treated as the same economic signal as a slowly decaying positive-$\rho$ spread.

## Trading the hidden state and accounting for risk

Partial-cointegration trading replaces the total-residual signal with an estimate of $m_t$, commonly normalized by its estimated standard deviation. The entry and exit concept remains convergence of the transitory state. This can create opportunities even when $w_t$ has shifted the long-run spread level and the total residual no longer crosses zero.

Filtering does not create a tradable instrument containing only $m_t$. For fixed holdings proportional to the regression vector, gross profit over an interval is proportional to

$
\Delta e=\Delta m+\Delta w+\Delta v.
$

The random-walk component therefore remains a source of realized loss. Figure 2 explicitly illustrates a trade whose transitory convergence profit is reduced by an adverse permanent-state movement. Statements that filtering prevents indefinite losses should be read as a signal-selection motivation, not as a proven loss bound. Gaps, leverage, repeated entry and stop-loss execution can still cause substantial loss.

The chapter lists nine quantities for periodic tuning: entry multiplier, stop-loss multiplier, standard-deviation window, cointegration-formation window, test significance level, profit target, $\rho$, filter gain, and minimum ratio of transitory to random-walk standard deviation. It reports only selected preferred values. Jointly searching these choices creates considerable overfitting risk; a retrospective split-half similarity check is weaker than a fully specified rolling train/validation/test design.

For a reconstruction, freeze coefficients while the corresponding trade remains open, preserve the residual sign convention, calculate the latent state using information through the signal time, and debit both sides' trading costs when positions change. Capital allocation must use a documented gross exposure or committed-capital denominator. Dividing profit by a nearly zero long-minus-short net investment would create misleading returns. These are necessary implementation choices; the chapter does not supply all of them.

## Johannesburg experiment and numerical evidence

Section 5 reviews Hoffman (2021). It repeatedly extracts relationships within 18 JSE industry sectors and divides available funds equally among available sector-strategy trades, reallocating after trading periods. Figure captions describe 1996–2020. Entry costs are .2% of trade size and exit costs .2%, a stated .4% round-trip assumption; Figure 3 varies total trade cost from 0% to 1%. The exact interpretation of “trade size” for multiple legs is not supplied.

Table 1, PDF page 16, reports the following average annual returns. Minus signs lost in extracted text were checked against the rendered table:

| Market subset | Market | Ordinary cointegration | Partial cointegration |
|---|---:|---:|---:|
| All years | 4.96% | 3.81% | 22.32% |
| Lower-return half | -10.85% | 5.78% | 27.87% |
| Higher-return half | 19.71% | 1.84% | 17.15% |
| Bear years | -13.26% | 12.54% | 29.79% |
| Bull years | 17.82% | -1.84% | 17.05% |
| Sharpe ratio, overall | .15 | .09 | .87 |

Bear versus bull years are defined by market return below versus above a 2% risk-free reference, not by a peak-to-trough drawdown rule. The partial strategy's bear-year advantage is 43.05 percentage points using the table, rather than a multiplicative 43% relative improvement. These are retrospective regime summaries, not an available-at-entry classifier.

Exit counts in Table 2 are 459 for ordinary cointegration and 2,180 for partial cointegration. Partial-strategy exits comprise 527 profit targets,10 stop losses,7 unavailable-share cases and 1,636 error-signal exits. Ordinary-strategy counts are 395,34,13 and 17 respectively. Neither reports an exit labeled “no cointegration.” The counts support the claim of more frequent trading and a different exit mix; they do not by themselves establish causal risk reduction or comparable capital usage.

Visual inspection exposes a material calibration conflict. The text says optimal Kalman gain is .7, while Figure 4's plotted all-period curve peaks near .3 and is negative near .7. The chapter does not reconcile this. Do not encode .7 as a verified optimum. Figure 5 supports an entry multiplier around 1.25–1.3; exact optimizer resolution is not given. Figure 6's visible dates also differ from the 1996–2020 captioned range used elsewhere, preventing a clean reconciliation of the accumulated-return plot with the table from this file alone.

The experiment lacks a full point-in-time security list, price-vendor specification, corporate-action rules, precise training/holding windows, parameter-search grids, borrowing and financing costs, execution delay, capacity model and uncertainty estimates. Claims of “significantly” improved results are not accompanied here by a formal reported significance test. The chapter establishes reported historical performance, not an independently reproducible or capacity-adjusted alpha estimate.

## Mature-market comparison

The chapter separately summarizes Clegg and Krauss's S&P 500 study over 1990–2015. Reported annualized returns are 9.6% for the market,1.09% for ordinary cointegration after transaction costs and 12.34% for partial cointegration. Reported volatility is 8.24% for partial cointegration versus 14.99% for the market, and Sharpe ratios are 1.11 versus .43; ordinary cointegration's Sharpe is .37.

It divides this history into January 1990–March 2001, April 2001–August 2008, September 2008–December 2009 and January 2010–October 2015. Partial-strategy annualized return deteriorates from 22.3% in the first interval to 2.76% in the last, while the market is described as returning about 13% in both. This temporal erosion is central to interpreting the method. A successful full-sample average can conceal a weak recent regime. The stated explanation involving increased market efficiency is plausible interpretation, not an identified causal test.

These US numbers must retain their attribution to a separate paper; the source chapter does not reproduce its full eligibility, formation, cost or inference design. They cannot be combined mechanically with the JSE calibration to produce a validated international strategy.

## Break-aware classifier and reinforcement learning

Sections 6–7 summarize Lu and coauthors (2022). Their structural-break-aware pairs strategy first estimates break probability, then uses that probability in trading decisions. A continuous wavelet transform of the spread supplies a time/frequency representation using the Ricker wavelet. A CNN applies convolution, ReLU and max pooling; a parallel LSTM processes spread and prices. Concatenated features pass through fully connected layers to a scalar break probability, trained by binary cross-entropy with dropout.

This design distinguishes state estimation from regime prediction. A Kalman filter estimates current latent components conditional on a model; a classifier forecasts a label for relationship breakdown. Its probability needs an explicitly defined labeling horizon and calibration procedure. Those definitions, network depths, channel counts, wavelet scales, optimizer, learning rates and dropout values are absent from this chapter.

The reported data are tick observations for the top 150 TAIEX companies. The first 150 minutes of each day form pairs; trading continues until five minutes before close. Training/test shares are 75%/25%, with the last 20% of training reserved for validation. Thus the stated validation share is 15% of the total if the split is applied once, but the chapter does not fully explain chronological implementation or daily refitting. Exact calendar dates are not supplied.

Table 3 compares SWANet with the best reported alternative across statistical three-standard-deviation detection, ADF testing, Bayesian change-point detection and an LSTM approach. SWANet's missed detections are 21% versus 27.4%, false detections 5.1% versus 34.6%, true detection rate 47.3% versus 24.4%, and delay 17.3 versus 22.3 minutes. These measures have different denominators and tolerance rules, so they should not be forced to add to 100%. Increasing breakpoint tolerance from 20 to 70 minutes raises the reported true-detection rate to roughly 75%, illustrating sensitivity to evaluation definition.

The subsequent decision model is an MDP. Its state information includes spread, holdings, previous action, break probability and forced-close risk. Actions select entry, stop-loss and normal-exit boundaries, with trading volume also discussed. Rewards incorporate normalized-price changes, volume and transaction costs. The Bellman target is

$
y_t^{Q}=R_t+\gamma\max_{a'}Q(s_{t+1},a'),\qquad Q^*(s,a)=E[y_t^{Q}\mid s,a].
$

A fully connected Q-network minimizes squared temporal-difference error. For parameters $\theta$, the intended optimization step is $\theta\leftarrow\theta-\eta\nabla_\theta L(\theta)$. The chapter's equation (27) omits the gradient symbol; subtracting a scalar loss from every parameter is not gradient training. The narrative comparison to a Kalman innovation update is an analogy, not mathematical equivalence between probabilistic state estimation and Q-learning.

On the same Taiwanese setting, the augmented network reportedly improves performance by about 15% over 2.5 years relative to boundaries-only learning. The chapter does not make the 15% denominator precise. It also reports maximum drawdown falling from 16.9% to 2%, Sharpe rising from 1.01 to 4.30 and Sortino from 1.41 to 13.18. These are substantial historical claims requiring the original experiment's execution, costs and validation details; the chapter does not report confidence intervals, seed dispersion or independent retraining results.

## Checks before treating the results as investable

The distinction between innovation variance and state variance affects the entry rule quantitatively. Under the simple AR(1), the transitory state's unconditional standard deviation is $\sqrt{q_m/(1-\rho^2)}$. It differs from both $\sqrt{q_m}$ and the empirical standard deviation of the noisy total residual. Using the wrong scale changes the economic size of the entry threshold, even with the same stated multiplier. The chapter does not fully resolve which rolling implementation is used in every sensitivity chart, so a reproduction must state the denominator explicitly and retain it across model comparisons.

For positive persistence below one, the conditional mean of the transitory state after $h$ observations is $\rho^h m_t$. The corresponding half-life is $\log(1/2)/\log\rho$. This is a consequence of the specified AR(1), not a separately reported empirical result. It gives a useful diagnostic: a proposed trade whose expected convergence horizon exceeds the remaining holding window is unlike a trade with rapid expected convergence. A half-life does not bound the realized exit time, and permanent innovations continue accumulating while the position is open.

The same logic gives a simple reason why a transitory-only signal can lose money even when its estimate is accurate. Suppose a long residual position enters with $m_t<0$ and later closes near $m_{t+h}=0$. Its favorable transitory move is about $-m_t$. If the permanent state falls by more than that amount over the holding period, the combined security position loses before costs. Filtering changes the entry diagnosis; it does not hedge that permanent innovation. The chapter's example plot has precisely this two-component profit logic, although it does not supply a general stopping-time loss distribution.

A comparison against ordinary cointegration also needs matched exposure. More frequent exits and reentries can increase the fraction of time capital is invested, the number of active sectors and total turnover. Equal allocation among currently available trades changes per-trade capital when the opportunity count changes. Report daily gross long and short notionals, active capital, leverage and cash holdings to separate these effects from a genuinely improved signal. The supplied tables do not provide this decomposition.

Finally, a strategy labeled market-neutral should be checked against market returns and other relevant factors after holdings are formed. A regression spread or a near-zero net cash investment does not mathematically imply zero market beta. The chapter motivates low systematic risk but does not supply a complete factor-exposure regression for each reported variant. This missing diagnostic matters particularly when bear-year gains are used to argue that the strategy complements a long-only portfolio.

## What can be reconstructed from this source

The latent-state mechanism, moment equations, Kalman recursion and qualitative trade logic can be implemented from the chapter. A faithful reproduction of its headline returns cannot be completed from the supplied details alone. In particular, the Kalman-gain conflict and missing capital denominator materially affect output, rather than being cosmetic omissions.

A defensible implementation should separately validate ordinary cointegration, filtered partial cointegration, break detection and break-aware decision optimization. Keep their market universes and sample periods separate; record all parameter searches and use chronological held-out data. Treat smoothing leakage, unstable moment estimates, residual sign errors, unavailable short inventory and drift during convergence as distinct failure modes. These are methodological implications of the source, not additional experimental results claimed by its author.

The broad lesson is useful even when the performance claims remain provisional: an observed pricing relationship can contain both persistent and temporary movements. Better decomposition can improve signal interpretation, while realized risk remains attached to the actual securities traded. A model of the temporary component is therefore one part of a trading system, alongside execution accounting, regime uncertainty and a reproducible validation design.
