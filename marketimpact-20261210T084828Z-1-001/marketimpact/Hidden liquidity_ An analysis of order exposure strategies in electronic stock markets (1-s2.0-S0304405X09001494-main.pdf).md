# Hidden liquidity: An analysis of order exposure strategies in electronic stock markets

Hendrik Bessembinder, Marios Panayides, and Kumar Venkataraman, *Journal of Financial Economics* 94 (2009), 361–383. DOI: 10.1016/j.jfineco.2009.02.001. Source: [1-s2.0-S0304405X09001494-main.pdf](../../Finance/1-s2.0-S0304405X09001494-main.pdf). The PDF has 23 pages, corresponding directly to printed pages 361–383.

## Why this matters

An execution algorithm cannot judge liquidity from visible depth alone. Iceberg orders both conceal reserve quantity and sacrifice queue priority; deciding how much to expose therefore trades off information leakage against execution delay. This study measures several sides of that tradeoff in the same market and asks whether outsiders can infer hidden liquidity from observable order characteristics.

Its principal contribution is not a calibrated optimal execution control law. It documents execution probabilities, duration, and implementation shortfall; models the joint exposure/aggressiveness decision; and evaluates forecasts of hidden order presence and size. The distinction between an order initiator's information and an outsider's information is essential. Results using total order size are informative about behavior, but cannot be deployed by another trader who sees only displayed size.

## Market mechanism and source data

The setting is Euronext-Paris in April 2003. Priority is price, exposure, then time. At a price, displayed quantity executes before hidden quantity, including displayed orders submitted after the iceberg. After a displayed slice is exhausted, the original disclosed quantity is replenished and placed behind displayed quantity at the same price. Orders must display at least ten shares. These are reserve/iceberg orders, rather than orders with zero visible quantity. A hidden quantity can retain price priority while losing priority at its own price.

The BDM exchange database identifies order time, side, total and displayed shares, type, limit, expiration, modifications, trades, and quotes. It does not directly report all intraday cancellation times. Cancellations can be identified by day-end, and some times inferred from quote changes not explained by executions or modifications. Reconstruction errors therefore need not accumulate across days, but within-day book and duration measurements can be imperfect. The exact reconstruction follows an earlier paper's appendix, rather than a full executable algorithm in this source.

The initial 1,109 listed securities are restricted to French common stocks traded continuously. Securities first appearing after December 2002, securities switching between continuous trading and call auctions, and those delisted during 2003 are excluded. This leaves 320 firms. Trading counts in January 2003 define five liquidity quintiles; 20 firms are randomly sampled from each, yielding 100. Regular-session arriving orders are analyzed; opening and closing auction orders are excluded from that analysis, although all orders are used to reconstruct the book. Random seed, final identifier list, exact quote/trade synchronization rules, and all invalid-record filters are not furnished.

Mean stock price is EUR 54 and median EUR 43. Mean capitalization is EUR 2,990 million versus median EUR 386 million. Monthly trades average 4,920 but have a median of 325, illustrating large liquidity variation. Each stock's statistic is generally calculated first, then averaged across firms. Thus the headline 18% of orders with hidden quantity and 44% of share volume hidden should not be confused with a raw pooled fraction dominated by the largest stocks. Conditional on an order having hidden size, an average 75% of its shares are hidden.

Hidden usage is concentrated in large orders: Table 1 gives 1%, 5%, 34%, 75%, and 76% of orders containing hidden size in the notional bins below EUR 1,000; 1,000–5,000; 5,000–50,000; 50,000–250,000; and above 250,000. Corresponding hidden fractions of volume are 1%, 4%, 35%, 69%, and 72%. The most liquid quintile hides 30% of volume versus roughly 43–53% across the other quintiles. This design captures illiquid stocks that a CAC-40-only sample would miss.

## Order aggressiveness and empirical hypotheses

The authors distinguish seven categories based on the pre-order book. Categories 1–4 demand liquidity. Category 1 can walk through prices until fully filled. Category 2 can walk, but its limit prevents full execution against displayed depth. Category 3 is priced at the opposite best quote with size exceeding displayed opposite depth. Category 4 is at the opposite best quote with size no larger than displayed depth. Categories 5–7 supply liquidity: inside the spread, at the same-side best quote, and behind that quote, respectively.

The classification describes expected execution against visible depth at arrival; it does not mechanically guarantee eventual recorded execution. Hidden depth can fully execute category 2 or 3 orders. For duration and cost regressions the paper also uses continuous price-distance measures. Do not substitute the seven-category code for those variables without checking the specification.

Two competing mechanisms motivate the tests. Display can attract reactive counterparties and gain queue priority, raising fill probability and reducing duration. Alternatively, a large visible order can reveal information, induce defensive liquidity withdrawal, or invite traders to step ahead. Hiding also reduces the free option granted to counterparties who can trade against a standing limit when favorable. More aggressive limits give that option greater value.

The paper interprets small subsequent adverse price movements for hidden orders as evidence of less informational urgency. This is an interpretation of observed selection, rather than direct identification of informed traders. Trader identity, private information, portfolio-manager objectives, parent orders, and urgency are not observed.

## Execution probability and time to completion

Table 2 reports full executions divided by submitted orders within exposure, size, and aggressiveness groups. Displayed versus hidden full-execution rates are 98% versus 84% for category 1, 85% versus 44% for category 3, 40% versus 26% for category 5, 40% versus 22% for category 6, and 18% versus 12% for category 7. Category 2 is 83% versus 72%, and category 4 is 62% versus 60%; those last two differences are not significant. These are descriptive comparisons, not randomized effects of switching an identical order's exposure.

For durations the paper estimates stock-specific, side-specific accelerated failure time models with a generalized gamma distribution, following Lo–MacKinlay–Zhang. In generic notation,

$
\log T_i=x_i'\beta+\sigma\varepsilon_i,
$

where the chosen generalized-gamma error law supplies the survival function and censored observations contribute survival rather than failure density. Conditional expected durations scale as $\exp((x_1-x_2)'\beta)$ when the distributional moment exists and the other parameters are fixed. The source identifies this family but does not fully specify its software parameterization, handling of modifications as new spells, censoring at cancellations/expiration, or all time units. These are necessary replication choices, especially given incomplete cancellation timestamps.

Controls are midpoint minus limit price, previous-trade buy indicator, same-side best displayed depth and its square, opposite-side best displayed depth, total order shares, trades in the previous hour, and the last-half-hour/last-hour trading-count ratio. The hidden indicator is the variable of interest. Price distance has a side-dependent interpretation: for buys a larger midpoint-minus-limit is less aggressive, while for sells it is more aggressive. Depth is normalized, but a complete implementation should reconcile its scaling with the appendix definitions.

Table 3's hidden coefficient is 1.8155 for buys, with corrected $t=2.33$, and 0.9678 for sells, with $t=2.02$. Exponentiating gives duration multipliers approximately 6.14 and 2.63 for otherwise similar hidden orders. These are ratios under the fitted AFT model, not a sixfold hazard reduction or an extra six hours. Total order size raises duration; opposite-side depth lowers it. The large duration multipliers have only moderate statistical precision and remain vulnerable to unobserved urgency and model misspecification.

## Cross-stock estimation and inference

All central regressions are estimated by stock rather than pooling all orders. The aggregation treats estimated coefficient $\hat b_i$ as noisy around stock-specific $b_i$, with $b_i$ normally distributed around a population mean. If $s_i^2$ is coefficient-estimation variance and $\hat\tau^2$ is maximum-likelihood between-stock variance, use

$
a_i=(s_i^2+\hat\tau^2)^{-1},\qquad
\hat b=\frac{\sum_i a_i\hat b_i}{\sum_i a_i},\qquad
\operatorname{Var}_0(\hat b)=\frac1{\sum_i a_i}.
$

Within-stock standard errors use GMM/Newey–West with a Bartlett kernel and maximum lag ten. Residuals from asynchronous order regressions are averaged into half-hour bins, then the average correlation across the 4,950 stock pairs is estimated as $\rho$. The reported correction inflates the aggregate standard error by $\sqrt{1+(N-1)\rho}$, with $N=100$.

This accommodates common residual variation approximately. It is not a general clustered covariance estimator for arbitrary heterogeneous weights and arbitrary correlation structures. Its inference relies on the assumed common-correlation approximation and the way asynchronous residuals are binned. An equal-weight aggregation reportedly gives similar findings, but detailed results are not included. Reproducing a reported aggregate coefficient requires the stock-level estimates and standard errors, rather than fitting one pooled regression.

## Implementation shortfall and selection

Let $s=+1$ for a buy and $-1$ for a sell, $m_0$ the arrival midpoint, $p_f$ the share-weighted fill price, $p_c$ the closing auction price on cancellation or expiration day, and $a$ the filled fraction. The per-share shortfall is

$
IS=a\,s(p_f-m_0)+(1-a)\,s(p_c-m_0).
$

The first component measures the price of execution relative to arrival; the second assigns an opportunity cost to nonexecution. Fully unfilled orders have zero execution-price component; fully filled orders have zero opportunity component. These conventions matter when interpreting unconditional component regressions. The source calls the first term price impact, although it is not a causal estimate of the order's effect on subsequent market prices.

Table 4 regresses shortfall and components on price aggressiveness, order size, buy indicator, hidden indicator, recent trading frequency, and preceding-hour return volatility. Components are examined both for all orders and conditional on nonzero execution or nonexecution. Costs are in EUR per share, not basis points. The hidden coefficient in total shortfall is −0.0231 with $t=-2.62$: about EUR 23.10 for 1,000 shares. A common notional benchmark cannot convert this to a universal basis-point saving because stock prices vary.

For unconditional execution-price cost the hidden coefficient is −0.0245, $t=-3.63$. Conditional on some execution, it is +0.0007, $t=0.63$, essentially no evidence of different fill prices. The apparent unconditional saving therefore reflects lower execution rates. Opportunity-cost coefficients are −0.0151, $t=-1.66$, for all orders and −0.0360, $t=-2.67$, conditional on incomplete execution. Hidden orders face less adverse subsequent movement despite their greater nonexecution risk.

This pattern fits patient, less information-sensitive traders choosing hidden exposure. It does **not** show that concealing an urgent informed order causally reduces its shortfall by EUR 0.0231 per share. The authors expressly leave trader self-selection outside their econometric model because motivation proxies are unavailable. The coefficients across component regressions need not add to the total coefficient, since weighting, conditioning, and cross-stock precision aggregation differ.

## Models for hidden presence and quantity

The exposure models focus on standing liquidity-supplying categories 5–7. A stock-specific logistic model estimates $p_i=\Pr(H_i>0\mid z_i)$ with log odds linear in covariates. A Tobit model represents normalized hidden shares as $h_i=\max(0,z_i'\theta+u_i)$, with the usual normal latent error. For a latent mean $\eta$ and standard deviation $\sigma$, the unconditional observed prediction is $\eta\Phi(\eta/\sigma)+\sigma\phi(\eta/\sigma)$. A latent-index prediction, positive-part prediction, and conditional-on-positive prediction are different; the source does not identify every prediction convention used in its tables.

Covariates include continuous aggressiveness; displayed or total shares; percentage spread; same- and opposite-side best displayed depths; prior-hour midpoint-return standard deviation; mean time between the last three same-side arrivals, reset daily; prior-hour trade count; hidden same-side size revealed by the latest trade; displayed depth at the submitted price; same-minus-opposite imbalance across the best five price levels; last trade size; prior-hour CAC-40 and industry volatility; and a last-trading-hour indicator.

Depth and spread are described in the main text as normalized by stock-specific monthly medians. Order/trade size are divided by average daily volume; the appendix specifies preceding 30 trading days for normalized hidden size and some detailed depth variables. Exact replication must reconcile these definitions, including same-price depth divided by average daily volume and imbalance's percentage denominator. Whole-month median normalization also uses future observations for early-April orders unless replaced with an in-sample or trailing estimate; the paper does not establish that all reported forecasts avoid this leakage.

Models using displayed size approximate the outsider information set. Total size is a diagnostic alternative available to the submitter/exchange. Table 5's logistic coefficient on displayed size is −0.3521, $t=-2.00$, whereas the total-size coefficient is +17.8051, $t=25.07$. A visibly large order is less likely to conceal more; an actually large order is more likely to do so. These statements are compatible. The displayed-size Tobit coefficient is positive, indicating a different quantity relationship from the presence relationship.

Wider spreads and longer arrival waiting times are associated with more hidden usage. Greater same-side depth is associated with less. Actual normalized coefficients cannot be compared without accounting for different variable scales. A reported one-standard-deviation total-size change raises the fitted probability by 0.891 at the evaluation point; this is not a universal linear probability slope or an effect valid across the support.

## Joint determination and identification limits

The authors also model price aggressiveness and exposure simultaneously using a two-stage procedure. Exposure excludes lagged aggressiveness, lagged displayed size, and opposite-side hidden liquidity revealed by the preceding trade. Aggressiveness excludes revealed same-side hidden size and displayed depth at the submitted limit. These exclusion restrictions identify the system under the paper's economic arguments.

The estimated aggressiveness effect on hidden presence rises from 3.3207 to 8.4067, with the latter $t=2.03$. The effect on hidden quantity becomes insignificant: 0.0236, $t=0.67$. Thus the presence and quantity conclusions differ after allowing for joint choice. Arrival waiting time also loses significance in the presence equation.

These are not experimentally validated instruments. Hidden liquidity on either side and lagged order decisions can plausibly share omitted information or urgency. The reported overidentification rejection rate is around 15% at a nominal 5% level, which warrants caution. Nonlinear logistic/Tobit models with generated first-stage regressors also require a precise estimation and standard-error procedure beyond the label “2SLS”; implementation details are incomplete. The authors use the ordinary exposure models for forecasts because contemporaneous aggressiveness is observed, not because their structural coefficients have been proven causal.

## Out-of-sample evaluation and what the numbers mean

Fit on the first 15 trading days of April and evaluate on the last five. For order $j$ in stock $i$, define

$
HScore_{ij}=\hat p_{ij}/\bar p_{i,train},\qquad
HSize_{ij}=\hat h_{ij}/\bar h_{i,train}.
$

A score of two means twice the stock's training-period base probability, not a probability of 200%. The cutoff one predicts hidden presence whenever the conditional probability exceeds the base rate. Quintile tables report distributions of actual hidden/nonhidden orders across score bins; they are not precision rates within each bin. Cross-stock medians need not add exactly to 100%.

With **total size**, 66% of hidden orders fall in the highest score quintile out of sample, versus 2% in the lowest. At cutoff one, median accuracy is 83%, sensitivity 82%, false-positive rate 14%, and false-negative rate 19%. These strong results use information unavailable to outsiders.

With **displayed size**, the corresponding highest/lowest quintile shares are 26% and 14%. Cutoff-one accuracy is 55%, sensitivity 61%, false-positive rate 46%, and false-negative rate 39%. This is informative detection but with frequent false alarms. The introductory statement that 78% of hidden orders exceed an average score is not the reported Table 7 outsider holdout sensitivity; use the detailed table's 61% for that particular decision rule. An always-nonhidden classifier achieves roughly 82% accuracy in the full descriptive sample but zero sensitivity. Its base rate is not exactly the stock-median standing-order evaluation base rate, so it is an illustration of class imbalance rather than a perfectly matched benchmark.

For size prediction using displayed inputs, actual normalized hidden quantity rises from 0.7 in the lowest predicted quintile to 1.6 in the highest out of sample. Predicted values are 0.5 and 2.2. This shows ranking information, but **does not establish lower squared error**. Highest-quintile model MSE is 27.6 versus 17.3 for the unconditional benchmark; lowest-quintile values are 6.6 versus 5.9. Only some middle bins improve. The narrative's favorable emphasis on high-quintile detection should therefore not be restated as superior MSE performance. With total size, highest-quintile actual ratio is 4.3 and MSE 6.1 versus 52.3, again illustrating the informational value of concealed total size.

A Rexel illustration varies the cutoff. Below about 0.5, false positives are high and false negatives low; above about two the reverse holds. No universal optimal cutoff is estimated. A routing algorithm's false-negative cost and a passive queue-seeking algorithm's false-positive cost differ. Profitability would require a specified action, execution model, latency, and probing cost, none of which is backtested here.

## Takeaways and limits of transfer

The robust economic lesson is to evaluate fill probability, duration, and opportunity cost jointly. Display gains queue priority and faster completion; hidden reserve can be attractive when waiting is tolerable. Measured shortfall differences also reveal selection by trader motive. The study does not separate how much faster execution comes from exchange priority versus attracting reactive counterparties.

A faithful reconstruction requires historical iceberg priority rules, the BDM order lifecycle, stock-level estimation, the 15/5-day split, and strict separation of observable and concealed covariates. One month in 2003 and five holdout days do not establish stability in modern fragmented markets. Excluding delistings and call-auction securities limits the population; imperfect cancellation timing affects book and survival analysis. No commission, financing, explicit risk penalty, or parent-order implementation policy is optimized. These boundaries leave the paper valuable as evidence on exposure mechanisms and hidden-depth inference, rather than a complete production execution specification.
