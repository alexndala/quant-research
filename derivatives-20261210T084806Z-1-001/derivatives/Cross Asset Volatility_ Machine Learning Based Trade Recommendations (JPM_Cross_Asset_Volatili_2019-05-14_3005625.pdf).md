# Cross Asset Volatility: Machine Learning Based Trade Recommendations

Peng Cheng, Thomas J. Murphy, Ladislav Jankovic, and Marko Kolanovic, J.P. Morgan Global Quantitative & Derivatives Strategy, May 14, 2019. Source: [JPM_Cross_Asset_Volatili_2019-05-14_3005625.pdf](<../../Finance/JPM_Cross_Asset_Volatili_2019-05-14_3005625.pdf>), 11 pages. All pages were inspected, including model-reference footnotes, numerical dashboards, and disclosures. This is a dated application report: it summarizes model outputs and recommended positions, while referring to earlier research for the actual machine-learning and optimization specifications. None of its trade recommendations is a current recommendation in this note.

## Why this matters

A machine-learning forecast becomes useful only after it is mapped into an instrument, position, turnover policy, and measurable payoff. This report shows that operational mapping across FX volatility, index variance pairs, ETF options, gold volatility, and the VIX futures curve. It also illustrates a reproducibility limit: a table labeled predicted hit ratio and a plotted profit curve are not enough to rebuild the model generating them.

The most specific new observation is the response to the May 2019 volatility shock. The front VIX futures recommendation changes from short to long while deferred contracts remain short, with a deliberately gradual transition intended to limit turnover. Separate dashboards express relative richness as either a classification score, a predicted volatility level, or an expected selling P&L. These are different statistical objects and must not be compared as if they shared a single probability or return unit.

## FX-volatility features and outputs

Pages 2–3 rank one-month ATM implied volatility for nine G10 dollar pairs and thirteen emerging-market pairs, mostly using May 13 closes. The plotted feature space contains a trailing one-year implied-volatility percentile and a carry measure. The EM definitions are explicit: log carry is $\log(IV/EMA)$ and simple carry is $IV-EMA$. The report refers to an earlier paper for the exponentially weighted realized-volatility estimator. Its decay parameter, return sampling, annualization, holiday treatment, and calibration sample are absent here.

Green regions of the plotted classifier maps favor selling volatility, red regions buying. The dashboard defines Rich as a sell-volatility recommendation. It reports a short-vol SVM predicted hit ratio but does not specify its target outcome, holding horizon beyond the instrument tenor, kernel, regularization, feature scaling, calibration, training window, retraining frequency, or validation split. A score of one in a table is not a demonstrated probability-one payoff; empirical calibration and uncertainty are not supplied.

For G10 pairs, JPY has IV 7.08, percentile 0.78, carry 2.18 and predicted short-vol hit ratio 0.83. EUR has IV 5.15 and score 0.68. JPY, EUR, CAD, and NZD are labeled rich; AUD, CHF, SEK, GBP, and NOK cheap. This is not equivalent to ranking solely by the highest implied volatility: AUD's IV is 7.86 yet its predicted selling score is only 0.27.

For EM pairs, INR has IV 9.63, percentile 1.00, log carry 0.40, carry 3.19, and score 0.96. CNH has IV 6.38 and score 0.95. TRY has IV 22.00 but score 0.91, while BRL, ZAR, and CLP are labeled cheap with scores 0.32, 0.29, and 0.20. These examples show the intended multivariate classification. They do not establish realized hit rates, tail-loss severity, or positive expected net return from selling options.

A hit ratio alone is especially insufficient for short volatility: infrequent losses can be much larger than typical gains. Reproduction needs the exact option or swap payoff, hedge rule, execution price, notional scaling, and a loss-aware performance metric as well as classification accuracy. None is fully specified in this installment.

## One-year index variance pairs

Page 4 lists long/short equity-index one-year variance pairs using carry and a one-year percentile as displayed features. Decompression examples include long Nikkei/short S&P 500 and long DAX/short FTSE, with displayed predicted hit ratios of 1.00. Compression examples include long EEM/short DAX and long EEM/short HSI, with displayed scores near 0.05. The score orientation belongs to the model's decompression/compression classification; a low score is not automatically a low probability of profit for a trade taking the opposite side.

The report gives no complete variance-ratio formula, vega/variance-notional matching rule, currency conversion, maturities, settlement calendar, or transaction-cost assumptions. Equal contract counts would not necessarily produce balanced risk. Nor does a long/short label remove common equity, volatility, or jump exposure. The pair table is an output snapshot, not sufficient data to reconstruct realized pair P&L.

## ETF relative-value outputs and the TLT structure

Page 5 lists three-month implied volatility, RV Predicted, EWMA realized volatility, three-month underlying returns, and a relative-value rank. In this context RV is relative value; the predicted column should not be silently reclassified as a forecast of subsequent realized volatility. For example, MDY has displayed implied volatility 17.0 and predicted level 18.8, whereas SPY has 16.5 versus 15.5. The ranking is not just a sort of current implied levels. Exact regression inputs, residual normalization, universe definition, and rank construction are not supplied.

The cover describes TLT as having the cheapest implied volatility in the broader relative-value model, but the displayed equity/sector ETF tables do not contain a TLT row. The cover therefore supplies that conclusion without its underlying numeric model observation. It proposes a three-month 1-by-2 call ratio: sell one ATM call and buy two calls at 102.5% of reference spot, described as approximately premium-neutral at reference USD 125.7.

For the stated orientation, expiry payoff before premium is

$
\Pi(S_T)=-(S_T-K_1)^++2(S_T-K_2)^+,\qquad K_1=125.7,\quad K_2=1.025K_1=128.8425.
$

It is zero below $K_1$, falls to $-(K_2-K_1)=-3.1425$ per share at $K_2$, and becomes positive above $2K_2-K_1=131.985$. Thus approximately zero initial premium is not zero risk or a nonnegative expiry payoff. Contract multipliers, bid–ask prices, exercise features, and position management would alter implementation. These payoff calculations reconstruct the described structure; they are not a claim the historical indicative quote was executable or that the recommendation subsequently profited.

## Gold selling-P&L signal

Page 6 reports expected P&L from selling one-month gold ATM volatility, with positive numbers favoring selling and negative numbers favoring buying. Values increase from 1.11 on May 7 to 2.92 on May 13, with a sell label on each displayed date. The associated curve plots predictions, not realized strategy profits.

The units of these P&L numbers, option notional, delta hedging, settlement, and cost adjustment are not stated in this report. It is therefore incorrect to call 2.92 a 2.92% investment return, a dollar profit, or 2.92 volatility points without the referenced original method. The source also does not provide a realized forecast-error series or out-of-sample model comparison. Its cover's shift from neutral to rich is a dated model assessment, not independent evidence that gold volatility was fundamentally mispriced.

## VIX term-structure allocation

The model distributes exposure over the first five VIX futures. At the May 13 close, displayed weights are +0.74, −0.47, −0.17, −0.52, and −0.58. Their arithmetic sum is −1.00 and sum of absolute values 2.48. The weight unit and risk normalization are not specified, so those calculations do not establish dollar leverage, beta neutrality, or total portfolio volatility.

From the May 6 close to May 7, spot VIX rises from 15.44 to 19.32, about 25.1%. The source says the front-contract target changes from −0.93 to +0.18, then gradually to +0.74. Spot VIX is a state observation here, not the asset whose index change equals the futures portfolio return. Figure 13 gives dated futures-weight observations, enabling a limited check of output transitions but not the underlying objective.

The authors say the optimizer sacrifices some pointwise allocation accuracy to reduce turnover and improve after-cost performance, referring to an April 2019 research report. They do not print a cost function, penalty coefficient, forecast covariance, constraints, solver, or update equation here. It would be unjustified to invent a quadratic penalty or an L1 no-trade rule and label it the authors' method.

Figure 12 plots cumulative historical P&L from approximately 2013 through May 2019. It does not provide the full daily return data, unambiguous P&L normalization, training/evaluation boundaries, all cost inputs, or uncertainty measures. A rising plotted curve cannot resolve those omissions or establish future expected profitability.

## Reconstruction limits and takeaways

The cited method reports cover FX volatility on August 13 and September 13, 2018; variance-pair models on July 24, August 15, and October 2, 2018; ETF relative value on March 27, 2018; gold volatility on October 19, 2018; and VIX allocation on April 8, 2019. Those method documents are references rather than included appendices; they were not reconstructed or rerun in this note. The supplied report is complete as a historical signal dashboard but incomplete as a standalone algorithm specification.

The recoverable workflow is to build dated volatility/carry features, map forecasts into rich/cheap or relative-pair choices, and apply an explicit turnover-aware position policy. Recovering the actual model requires the original labels, estimator, data vintages, hyperparameters, calibration and validation windows, instruments, risk normalization, and costs. Predictions, realized profits, and executable trade payoffs must be logged separately.

The main practical insight is the variety of mappings from a volatility forecast to risk. A calibrated classification score cannot substitute for a tail-sensitive payoff analysis; an approximately zero-premium option ratio can lose money; and a front-long VIX curve position can remain short on other exposure definitions. This source shows those operational choices while leaving the central estimation and validation details in earlier research.
