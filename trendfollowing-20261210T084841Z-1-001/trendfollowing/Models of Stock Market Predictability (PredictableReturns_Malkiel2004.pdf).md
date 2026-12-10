# Models of Stock Market Predictability

Burton G. Malkiel, *The Journal of Financial Research* 27(4), Winter 2004, pp. 449–459. Source: [PredictableReturns_Malkiel2004.pdf](../../Finance/PredictableReturns_Malkiel2004.pdf). References identify printed pages and tables in this eleven-page PDF.

## Why this matters

A valuation variable can explain a substantial fraction of subsequent long-horizon returns without furnishing a useful trading rule. Malkiel compares these two propositions directly. His empirical exercise moves from valuation regressions to a recursively estimated stock–bond allocation rule, then compares the resulting wealth with buy-and-hold. The economically relevant question is whether the available forecast improves an executable decision after simple trading costs, not whether a full-sample chart looks persuasive.

The paper is partly a review of momentum, mean reversion and valuation evidence, and partly an original comparison of Campbell–Shiller and Federal Reserve-type valuation models. “Fed model” is a market label in this discussion, not evidence that the Federal Reserve officially endorses the model. The result is limited predictability with little demonstrated timing advantage, rather than a claim that returns are literally unpredictable.

## Valuation logic

The Gordon constant-growth formula provides the organizing identity. For current dividend $D$, constant growth $g$ and required return $r$, with $r>g$,

$
P=\frac{D(1+g)}{r-g},\qquad r=\frac{D(1+g)}{P}+g.
$

For earnings $E$, the corresponding earnings multiple is

$
\frac{P}{E}=\frac{D(1+g)/E}{r-g}.
$

These equations are valuation identities under strong constant-growth assumptions, not separately estimated forecasting laws. They explain why interest rates, profit expectations and payout policy can change the appropriate multiple. When $r-g$ is small, a modest change in either term causes a large change in $P/E$. Reversion to a single fixed historical multiple therefore need not be the correct benchmark across rate regimes.

The Campbell–Shiller specification uses price relative to the previous ten years' average reported earnings, commonly called CAPE. Its historical average is just over fifteen in the discussion. The reviewed evidence gives appreciable explanatory power for returns four or five years ahead. Malkiel questions the stronger implication that a high multiple relative to this unconditional historical benchmark reliably determines when an investor should leave stocks.

The Fed-type comparison instead relates the equity earnings yield to the ten-year Treasury yield. Extensions add a price–cost ratio, intended to proxy the environment for corporate profit margins, and replace nominal bond yields with real yields. The paper uses PPI finished-goods prices relative to raw and intermediate goods as the price–cost measure. The real-rate version uses expected inflation from Philadelphia Federal Reserve data. Exact series identifiers, vintage conventions and the precise real-yield conversion are not specified sufficiently for a mechanically identical rebuild.

## Estimated objects and sample

The valuation-regression sample is January 1970 through December 2003. Earnings combine trailing twelve-month earnings and expected earnings for the next twelve months from IBES, following material supplied by Sharpe. The required expectations data do not extend through the much longer historical CAPE sample. The author explicitly cautions that Depression and wartime rate regimes might not support the same valuation relation.

A crucial implementation detail is that the fitted dependent variable is **earnings yield $E/P$**. Figures show actual and predicted price–earnings multiples by inversion. Regressing $P/E$ directly on bond yields is a different statistical model, with different residuals and potentially different timing decisions.

The three regression figures, printed pp. 453–456, give the following rounded labels:

| Model | Reported rate coefficient | Price–cost coefficient | Intercept | In-sample $R^2$ |
|---|---:|---:|---:|---:|
| Nominal ten-year rate | 0.010 | — | 0.002 | 0.66 |
| Nominal rate plus price–cost | 0.01 | −0.43 | 0.46 | 0.78 |
| Real rate plus price–cost | 0.25 | −0.77 | 0.86 | 0.66 |

These are the coefficients as printed in the figures, not a ready-to-run implementation. The document does not make all percentage-versus-decimal scaling conventions explicit, and the rounded figure labels are not a substitute for full precision. A replication must first reconcile units against the underlying series and fitted earnings-yield paths. In particular, the coefficient on a percentage-point rate cannot be applied unchanged to a decimal rate.

The high in-sample fit measures comovement of valuation levels. It does not establish independent residuals, correctly estimated standard errors or out-of-sample return forecasting. Malkiel notes substantial serial correlation. The figures do not supply an autocorrelation-corrected inference exercise.

## Return-prediction comparisons

Tables 1 and 2 separate predicting total equity returns from predicting stock returns relative to bonds. Here the excess-return comparison is equities minus the return from holding ten-year Treasury bonds. It is not necessarily excess over a short-term risk-free cash return.

Table 1 reports that dividend yield explains 8.9% of four-year nominal returns and 1.9% of four-year equity-over-bond returns. The Campbell–Shiller multiple explains 23.2% and 11.1%, respectively. Valuation variables can therefore look more useful for nominal equity returns than for the stock–bond allocation decision.

Table 2 studies deviations from Fed-type predicted valuations:

| Predictor | Four-year nominal $R^2$ | Four-year stock–bond $R^2$ | Five-year nominal $R^2$ | Five-year stock–bond $R^2$ |
|---|---:|---:|---:|---:|
| Basic Fed residual | 0.493 | 0.400 | 0.468 | 0.370 |
| Nominal expanded residual | 0.365 | 0.298 | 0.535 | 0.450 |
| Real expanded residual | 0.220 | 0.150 | 0.471 | 0.363 |

These results do not give one uniformly dominant model: the nominal expanded version improves the five-year fit but has a lower four-year fit than the basic model. Nor does an $R^2$ quantify attainable profit. Forecast magnitude, portfolio choices, forecast uncertainty and the return on the alternative asset all intervene.

The long-horizon observations overlap. Four-year or five-year returns formed from adjacent months share most of their constituent returns. The paper does not report a complete overlapping-observation inference procedure, coefficient uncertainty or a resampling-based test of the model rankings. The table should be treated as descriptive predictive fit, with substantial dependence in its observations.

## Recursive stock–bond timing experiment

Table 3 and its footnote on printed p. 458 give the trading test. The investment interval is January 1983 through December 2003. The first model is estimated through December 1982 for the January 1983 decision. It is then updated through the first quarter of 1983 for the April 1983 decision, and similarly thereafter. This is an expanding-history, quarterly decision sequence, rather than a fit to the complete 1970–2003 sample followed by historical trades.

The rule is binary. Hold stocks unless they appear sufficiently overvalued; when overvaluation is at least one standard deviation above the relevant predicted valuation, hold ten-year Treasury bonds instead. For the Campbell–Shiller mean-reversion model, the comparison is with the average historical multiple. For the regression models, the benchmark is the contemporaneous model prediction. Returning to stocks when the overvaluation condition ceases is the natural interpretation of the stated rule, but exact boundary and implementation conventions are not tabulated.

Several details remain incompletely specified. The paper does not fully define the standard deviation used for the threshold, its estimation window, whether it is calculated in multiple or residual space in every variant, the exact return series or the rebalancing execution price. It describes costs of 0.1% in buying and selling stock and bond exchange-traded funds when switching. That wording does not completely settle whether a replicated stock-to-bond switch should charge 0.1% once, on each leg, or through an equivalent round-trip convention. A reproduction should document its choice and sensitivity rather than pretend that the convention is explicit.

The expanding estimation exercise is an attempt to respect the decision-time information set. Nevertheless, the manuscript does not document a complete archive of contemporaneously available earnings forecasts and revised macroeconomic inputs. Recursive regression timing by itself does not prove that every underlying data vintage was available without revision.

## Trading results

The table starts each strategy with \$100 in January 1983:

| Allocation model | Ending wealth, dollars | Reported Sharpe ratio |
|---|---:|---:|
| Campbell–Shiller timing | 948 | 0.15 |
| Basic Fed timing | 1,316 | 0.17 |
| Expanded nominal Fed timing | 1,379 | 0.17 |
| Expanded real Fed timing | 1,113 | 0.18 |
| All S&P 500 stocks | 1,326 | 0.13 |
| All Treasury bonds | 490 | Not reported |

The best terminal wealth is the expanded nominal model's \$1,379, versus \$1,326 for stocks throughout: only about 4.0% more terminal wealth over the entire experiment, not a four-percentage-point annual return gain. The basic Fed rule ends slightly below all stocks despite its stronger four-year return-prediction fit. Campbell–Shiller timing ends about 28.5% below the stock benchmark. The real expanded rule has the highest reported Sharpe ratio among the timing rules but considerably less terminal wealth.

The source does not explain the return frequency, annualization and complete risk-free-rate convention underlying the Sharpe figures. They should not be relabeled annualized ratios without verification. Nor does Table 3 give standard errors, turnover, exposure fractions, drawdowns or a test of the terminal-wealth differences. The modest best-case advantage cannot be asserted to be statistically reliable.

These outcomes are economically consistent: a valuation forecast can be directionally informative yet leave an investor exposed to opportunity cost while waiting for correction. A stock–bond switch also substitutes one risky asset for another. The relevant forecast is relative performance over the rule's holding interval, not just whether stocks have an unusually high multiple.

## Interpretation and boundaries

The paper's conclusion is that some serial dependence and long-horizon valuation predictability coexist with an absence of demonstrated dependable excess returns from these timing rules. That is a narrower and better supported conclusion than perfect market efficiency. It is also narrower than a general rejection of valuation-based allocation: only particular models, thresholds and a particular historical window are tested.

An experienced researcher can reconstruct the broad pipeline: assemble contemporaneous earnings and rate data, estimate earnings-yield valuation equations recursively, invert predictions consistently, define overvaluation and its scale, make quarterly binary allocations, charge switching costs, and compare complete wealth and risk paths with stocks and bonds. Exact numerical replication remains blocked by data-series, vintage, threshold and cost conventions omitted from the source. The appropriate practical lesson is to evaluate forecasting models through the decision they are intended to improve, while preserving uncertainty about both estimation and implementation.
