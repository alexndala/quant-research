# Managing market risk: Today and tomorrow

Amit Mehta, Max Neukirchen, Sonja Pfetsch, and Thomas Poppensieker, McKinsey Working Papers on Risk, no. 32, May 2012. [Source PDF](<../../Finance/RiskManagement_McKinsey_2012.pdf>). All 24 PDF pages were inspected, including the full historical-simulation appendix. PDF page 3 is printed page 1. Regulatory references describe the paper's 2011–2012 setting and should not be interpreted as current requirements.

## Why this matters

Risk-model performance depends on more than the choice of a statistical distribution. Scenario generation, valuation accuracy, data quality, portfolio definitions, reporting timing, and governance can all create gaps between a reported risk number and the risk actually being taken. A sophisticated model cannot repair a missing exposure or inconsistent price history automatically.

The paper contributes two kinds of evidence. A small-bank survey documents how institutions trade off computational cost, transparency, and sophistication. A separate appendix compares equal-weighted, time-weighted, and volatility-scaled historical simulation across market phases. Its practical argument is that responsiveness and stability conflict: a model that quickly raises risk in a crisis can also reduce it too rapidly during a temporary calm.

The appendix is a useful experimental outline but is not fully reproducible from the paper alone. The exact volatility estimator, weighting parameter, return transformations, and portfolio specifications are not provided. The authors explicitly describe pragmatic simplifications and present the exercise as a basis for further analysis.

## Evidence design and sample limitations

McKinsey and Solum Financial Partners conducted detailed interviews at thirteen large European and North American banks: nine of the fifteen largest European banks by assets, two of the ten largest North American banks, and two regional banks. The paper also draws on Pillar 3 information from nine additional banks. Several exhibits instead report eighteen institutions, while the economic-capital exhibit reports seventeen. The source does not give a complete inclusion and response map linking every statistic to one denominator.

Percentages are deliberately rounded because the samples are small. They are descriptions of respondents and public disclosures, not precise population estimates. Some narrative percentages and charts are inconsistent; these should remain visible rather than be reconciled by inventing observations.

A separate risk-IT project with the Institute of International Finance involved more than forty banks. Its findings supplement the market-risk survey in the systems discussion. It is not the same sample as the thirteen interviews or the eighteen-institution chart.

The paper's motivating observations include banks reporting more than thirty daily VaR exceptions during 2007–2008 when a small number would normally have been expected, and pre-crisis risk estimates failing to represent important exposures. These examples motivate investigation; the paper does not provide the bank-level exception panel or a controlled analysis of bank failures.

## VaR mechanics and distinct modeling choices

Let $L_{t+1}$ be a positive portfolio loss over the next day, conditional on information at $t$. A VaR forecast at confidence $q$ is a loss quantile, $v_t=F^{-1}_{L_{t+1}\mid\mathcal F_t}(q)$. An exception occurs when realized loss exceeds the preceding forecast. VaR is not the worst possible loss and does not describe the severity of losses beyond its threshold.

Scenario generation and valuation are separate decisions. Historical simulation reuses past joint risk-factor changes. Monte Carlo generates changes from an estimated or assumed joint process. Either can feed a full revaluation engine or an approximation based on sensitivities. It would be incorrect to equate historical simulation with linear valuation, or Monte Carlo with full valuation.

For a position value $V(x)$ and risk-factor shock $\Delta x$, a sensitivity approximation is

$
\Delta V\approx\nabla V(x)^\top\Delta x+\frac12\Delta x^\top\nabla^2V(x)\Delta x.
$

This Taylor expression makes explicit the delta–gamma approach described in the paper. It can work well for small shocks and smooth exposures, but complex products, discontinuities, or large moves may need full repricing. Full repricing is only as good as its pricing models and input data; it does not validate the assumed scenario distribution.

Monte Carlo permits deliberate changes to dependence and distributional assumptions, but does not automatically capture unmodeled tail risks. Historical simulation avoids choosing an explicit parametric distribution yet assumes the historical scenario set is useful for the future. The introduction loosely associates VaR with normality, but normality is not intrinsic to a quantile risk measure, and the paper itself discusses nonparametric historical approaches.

## Surveyed simulation and valuation practice

Exhibit 1, based on eighteen institutions in 2011, reports approximately 75% using historical simulation as their principal approach, 15% Monte Carlo, and 10% a hybrid. The joint chart allocates 35% to historical simulation with hybrid valuation and 40% to historical simulation with full revaluation. Monte Carlo's displayed 15% uses sensitivities; the two hybrid-simulation entries are 5% each with sensitivities and full revaluation.

The chart's valuation convention labels a firm hybrid when sensitivities are used at least 30% of the time, full revaluation when their use is below 30%, and sensitivities when used exclusively. These categories therefore are not perfectly literal all-or-nothing descriptions of every position.

Reported VaR runtimes range from two to fifteen hours and can lengthen under stress. That matters operationally: a risk estimate arriving after decisions have changed may not support effective steering even if it is more accurate for the old snapshot.

Exhibit 2 splits historical lookbacks into one through five years. Equal-weighted shares are 40%, 20%, 5%, 10%, and 5%; time-weighted entries are 10% at two years and 5% at three years. These rounded chart entries differ from nearby prose describing multiyear equal and weighted shares, and from appendix summaries using 72% historical simulation and 85% equal weighting. The document does not provide a clean reconciliation. Use each statistic with its source context rather than treating all percentages as one exact frequency table.

A longer window can retain stress events and stabilize a forecast, while a shorter or weighted window reacts more quickly. However, longer history does not mathematically guarantee higher VaR in every dataset: adding observations can change empirical tail ranks in either direction. The paper's statement that longer history is more conservative describes its examples and practitioner intuition, not a monotonicity theorem.

## Economic capital, horizons, and stress scenarios

The survey describes market-risk economic-capital models aimed at very high one-year confidence levels, typically 99.95–99.97%, with a broader displayed range of 99.91–99.99%. These are quantile levels, not confidence intervals for an estimated parameter. A 99.95% annual quantile has nominal annual exceedance probability 0.05%, sometimes described as one in two thousand; this is not a prediction of a fixed two-thousand-year recurrence schedule.

The narrative says 85% use VaR and shareholder-value-at-risk-based calculations rather than a separate economic-capital model, then calls 8% “the remainder.” That arithmetic is inconsistent. The reader cannot infer the missing category or correct percentage from the PDF. Exhibit 3's seventeen-institution comparison also should not be forced to match the eighteen-institution simulation sample.

Liquidity horizons are another major design choice. Some banks scale a short-horizon VaR using a single liquidation horizon; the authors prefer greater specificity by risk factor where feasible. The square-root-of-time rule requires appropriate assumptions about increments and exposure stability. It is not generally justified for nonlinear portfolios, serial dependence, jumps, or changing liquidity solely because one-day VaR is known.

The current-practices box reports 62% extrapolating one-day to ten-day VaR, predominantly with square-root-of-ten scaling, and about 40% separately calculating a ten-day measure. These are rounded and potentially overlapping practices, not mutually exclusive categories that should sum exactly to one hundred. Around half run multiple VaR versions for regulation and internal management.

Stressed VaR and coherent stress scenarios complement ordinary VaR. Historical crises and hypothetical events can expose different vulnerabilities, including interaction of market, credit, and liquidity risks. The source does not assign a calibrated probability to every stress scenario. Stress testing is constrained by scenario imagination and recency bias, but can also function as rehearsal for decisions rather than merely an additional capital number.

## Appendix experiment: three historical-simulation variants

The authors investigate approximately twenty risk drivers across asset classes. Examples include EURO STOXX 50 equities, the ten-year German Bund, and the euro/dollar exchange rate. The displayed equity comparison runs from December 2004 to December 2011. All three prototype approaches use one year of history so that window length is held fixed in this exercise.

A consistent reconstruction starts from a daily panel of synchronized risk-factor changes and a portfolio or index exposure. For each forecast date, form scenarios using only data already observed, calculate losses, and take the chosen empirical loss quantile. Equal weighting gives each observation in the window the same probability. Time weighting gives more mass to recent observations, but the paper does not specify its decay rule or half-life.

For volatility scaling, the intended rule rescales an old innovation to current volatility. In explanatory notation, a historical return $r_s$ contributes

$
\widetilde r_{s\mid t}=r_s\frac{\widehat\sigma_t}{\widehat\sigma_s}.
$

The prose initially describes a ratio in an ambiguous order, but its numerical explanation makes the direction clear: an old low-volatility return is enlarged when current volatility is higher, and reduced when it is lower. The paper's prototype uses simplified inputs, including implied volatilities. Its footnote calling the method a GARCH model should not be taken to mean that a specific GARCH recursion and fitted parameters have been supplied.

Unlimited scaling permits both upward and downward adjustments. Limited scaling only enlarges shocks; a compact reconstruction would use $r_s\max(1,\widehat\sigma_t/\widehat\sigma_s)$. This formula expresses the described rule and is not a new fitted specification. Time weighting can be combined with limited scaling to retain responsiveness while avoiding some rapid reductions after stress.

For multiple risk factors, independent rescaling can change the implied covariance structure and must be done coherently with the scenario model. The source does not specify how it preserves or changes cross-factor dependence. Nor does it disclose the full set of twenty drivers, price vendors for every series, missing-data rules, daily cutoffs, holiday alignment, return units, or portfolio rebalancing.

The comparison distinguishes normal markets, a transition into crisis, sustained crisis, and a transition back toward normal conditions. These regimes are interpretive evaluation phases, not a published real-time regime-classification algorithm. Their exact date boundaries are not given in a tabulated reproducible form.

## Evaluation criteria and their limitations

The authors define accuracy as the absolute difference between daily VaR and realized daily P&L, normalized by the long-run mean VaR of the equal-weighted model, then averaged within the evaluation period. Stability is the absolute day-to-day change in VaR, normalized by the same baseline mean and averaged. Exceptions count realized losses beyond the preceding day's forecast.

With positive losses and a consistent sign convention, explanatory formulas for the first two diagnostics are

$
A_m=\frac1T\sum_t\frac{|v_{m,t-1}-L_t|}{\overline v_{\mathrm{eq}}},\qquad
S_m=\frac1{T-1}\sum_t\frac{|v_{m,t}-v_{m,t-1}|}{\overline v_{\mathrm{eq}}}.
$

The original text alternates P&L and loss terminology. A reproduction must fix that sign convention before calculating an absolute gap. The source does not publish numerical diagnostic values for every asset and phase, only qualitative assessments and an illustrative path plot.

Crucially, proximity to each day's realized loss is not a proper standalone scoring rule for a high quantile. A correctly calibrated 99% VaR will normally exceed most daily losses. Minimizing an ordinary absolute-error distance instead targets a median-type criterion rather than the 99th percentile. Thus the paper's accuracy measure reflects responsiveness and a particular managerial preference; it cannot by itself prove correct tail calibration.

Exception counts also need context. Too few may signal conservatism, too many undercoverage, and clustering can reveal dynamics missed by an unconditional count. The paper does not report full coverage tests, independence tests, quantile loss scores, parameter uncertainty, or multiple-comparison adjustment. It should not be credited with statistical inference that is absent.

## Appendix results: read the figure rather than generalize the prose

Visual inspection of Exhibit 4 gives thirty-one exceptions for equal weighting, thirty-four for time weighting, and nineteen for volatility scaling over the displayed EURO STOXX 50 period. The extraction order of labels can be misleading; these counts follow the actual panels. In this displayed example, time weighting does not reduce the total count relative to equal weighting. Broad prose suggesting that weighting improves exception performance needs that qualification.

The normal period is relatively benign for all approaches. Entering crisis, equal weighting is slow to respond to rising volatility. Time weighting improves reaction but still requires multiple high-volatility observations. Volatility scaling moves immediately, reducing transition exceptions but causing larger day-to-day changes.

During sustained stress, downward scaling in temporary calm intervals can lower the forecast before renewed losses arrive. After the crisis, equal weighting remains elevated while severe observations stay in the window; it may later drop sharply when one leaves. Time weighting adjusts down more gradually, while volatility scaling follows declining conditions quickly but may overreact to short-lived changes.

Exhibit 5 marks strengths and weaknesses qualitatively. It favors time weighting for post-crisis behavior and volatility scaling for pre-crisis responsiveness, while highlighting volatility scaling's instability. There is no method dominating all three objectives in all phases. These are prototype findings, not an estimated guarantee for every bank trading book.

The authors say other asset-class results are similar, but do not publish their full paths or test statistics. One cannot verify the breadth of that claim from the displayed equity example alone. Nor does nineteen exceptions prove accurate 99% coverage without the exact number of test days and forecast construction.

## Capital consequences are model dependent

In the historical regime described, regulatory capital depends on VaR and stressed-VaR summaries and a multiplier affected by backtesting exceptions. A conservative model can increase the base risk number while reducing the multiplier; an aggressive model can do the opposite. The authors argue that method choice affects both components and can lower capital as a side benefit of improved modeling.

This is a 2012 account, not current regulatory advice. The PDF does not provide a complete capital formula, institution-specific approvals, or a numerical capital comparison for the three prototype methods. Selecting a method to minimize reported capital without maintaining genuine coverage would defeat the stated risk-management objective.

Lehman is mentioned as having relatively favorable pre-crisis exception performance while still failing. The point is diagnostic humility: a narrow VaR backtest cannot establish whole-institution resilience, funding adequacy, or solvency.

## Data integration, reconciliation, and governance

The systems discussion is unusually material to model validity. Front office, finance, and risk can use different book hierarchies, cutoffs, price data, and valuation conventions. Their differences can appear to be statistical model failure when they actually reflect mismatched exposures or data.

The authors propose common data definitions, trusted repositories where feasible, or a coordinated data architecture and metadata layer when one warehouse is impractical. About half of surveyed banks use location-specific cutoffs; others use one global cutoff. Neither is universally correct, but the choice must be explicit when positions and market data are aggregated.

For missing data, the survey reports approximately 60% carrying the previous observation forward and 40% using more elaborate backfilling. Carry-forward creates artificial zero changes and may omit the timing of a jump when trading resumes. Proxy and backfilled series can impose false correlations. The source does not supply a universal acceptable-gap threshold or prove that algorithmic backfilling is always superior.

Data-domain owners, automated validation, reconciliation teams, and penalties for missing fields are examples of accountability mechanisms. They do not substitute for reviewing whether a conservative replacement actually represents the underlying risk. The discussion reports data brittleness as at least as important as raw computational burden.

Risk appetite and desk limits require iterative agreement between management and trading businesses. VaR limits need supplements for omitted liquidity, basis, concentration, and other risks. A breach should be classified: a data error or booking problem requires correction, whereas an actual excess position requires escalation, authorization, reduction, or other action. Treating every technical breach as economic risk, or every economic breach as a data issue, undermines control.

The paper favors front-office ownership of pricing development with independent valuation and risk sign-off, risk ownership of simulation and aggregation, and independent risk reporting with close business engagement. Ninety percent of full-revaluation users reportedly share front-office pricing models and architecture. The recommendation is consistent valuation plus independent challenge, rather than duplicate inconsistent models or unquestioned reuse.

## What can be reconstructed

The paper supports reconstructing the experimental architecture: a fixed one-year historical window, equal versus recent weighting, current-volatility rescaling with limited and unlimited versions, a lagged exception test, and separate responsiveness and stability diagnostics across market phases. A precise implementation still needs a confidence level for the prototype, weighted-quantile convention, volatility series and lags, time-decay parameter, daily portfolio definition, and phase dates.

The survey cannot be reconstructed exactly without bank-level responses and denominator definitions. Several rounded or inconsistent percentages preclude reverse-engineering precise counts. The appendix similarly does not provide enough inputs for exact replication of its thirty-one, thirty-four, and nineteen exceptions.

The practical takeaway is to evaluate risk numbers as part of a complete decision system. Faster statistical reaction can improve crisis warnings and still destabilize limits; longer history can retain stress information and still lag regime changes; full revaluation can improve exposure measurement and still rely on poor scenarios. Good data, explicit timing, credible backtesting, and independent governance determine whether those trade-offs become useful risk decisions.
