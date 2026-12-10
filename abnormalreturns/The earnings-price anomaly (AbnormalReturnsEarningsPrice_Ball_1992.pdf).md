# The earnings-price anomaly

Ray Ball, *Journal of Accounting and Economics* 15 (1992), 319–345. Source: [AbnormalReturnsEarningsPrice_Ball_1992.pdf](../../Finance/AbnormalReturnsEarningsPrice_Ball_1992.pdf), 27 pages. Printed pages equal PDF page plus 318. This is an analytical review, not a new estimation exercise. Numerical findings below are those Ball reports from the cited studies, not independently reproduced results.

## Why this matters

A financial variable can predict an estimated abnormal return for two very different reasons: it identifies mispricing, or it identifies an error in the benchmark used to define abnormality. Ball argues that these possibilities must be separated before interpreting accounting-based trading results. Forecasting next year's earnings is not by itself evidence that a return strategy captures ignored information about those earnings.

The review's distinctive judgment is asymmetric. Broad financial-statement forecasting strategies appear especially vulnerable to expected-return proxy effects. The seasonal pattern of returns after quarterly earnings announcements is harder to explain that way, leaving a serious dispute between information-processing costs and inefficient response. Ball does not conclude that every accounting anomaly has the same mechanism or that any unexplained estimated alpha proves inefficiency.

## The measurement problem

An observed anomaly is a conditional relation between public accounting information and estimated future abnormal returns. A useful reconstruction of the argument writes

$
\widehat{AR}_{t+1}=AR^{true}_{t+1}
+(\widehat r_{t+1}-r^{executable}_{t+1})
+(E_t[r^{executable}_{t+1}]-\widehat E_t[r_{t+1}]).
$

The first term is abnormality relative to the appropriate economic benchmark; the other terms represent execution/return measurement and expected-return-model errors. This equation is an explanatory decomposition, not an estimated model introduced in the article. If accounting information correlates with either error, a portfolio formed on that information can have predictable estimated alpha without identifying a pure trading profit.

The relevant null therefore combines a theory of competitive information use, an asset-pricing model, parameter estimates, and implementation conventions. Larger samples can narrow sampling uncertainty while leaving systematic error untouched. A hundred thousand announcements do not make a misspecified expected-return control unbiased.

Ball organizes explanations into market inefficiency; compensation for acquiring/processing information; errors in measured investor returns, including quotation and taxation effects; and errors in normal-return estimates. These mechanisms are not mutually exclusive. Their explanatory value depends on matching the sign, magnitude, timing, and persistence of the evidence, rather than merely being conceivable.

## Public information can still be costly to use

The initial earnings studies emphasized simple widely disseminated data such as whether annual EPS rose or fell. For such variables, reproducing and processing the number seemed approximately costless. Later designs use standardized unexpected earnings, earnings autocorrelation models, future announcement calendars, multiple accounting ratios, and dynamic trading rules. The information remains public, but using it is not the same operation.

The review separates the firm's cost of producing accounts from the investor's cost of acquiring and processing the released information. It also emphasizes heterogeneous investor beliefs and costs. Knowing an earnings pattern is not enough: an investor needs a view about whether other investors already know it and whether it is already incorporated in price. The costs of that inference are not measured in the reviewed studies.

A competitive return to costly research can coexist with competitive markets. Whether it is called “efficient” depends partly on the definition: a zero-information-cost efficiency model excludes such compensation, whereas a cost-efficient-information-use model need not. This is an economic distinction, not permission to label every apparent alpha an unmeasured research cost. The amount of cost must ultimately be plausible relative to invested capital and the observed return pattern.

## Return and benchmark errors

CRSP transaction prices or quote midpoints are estimates of prices available to an information-based strategy. A last trade at the bid versus ask can alter measured short-interval returns without a corresponding executable gain. The review cites an average NYSE/AMEX spread of 2.8%, and 4.7% for Nasdaq-NMS in a separate study. These are historical cited averages, not current trading-cost estimates or error bounds applying identically to every security and interval.

Systematic changes in where trades occur within the spread can matter more than independent random pricing noise. Taxes can also affect pre-tax expected returns through dividends, capital gains, volatility, and ownership clientele. The relevant issue is correlation of these effects with the earnings variable. The review does not estimate a comprehensive after-tax implementation model.

The CAPM controls used in much of the literature have several limitations in Ball's argument. A stock index is an incomplete market-wealth proxy; expected-return determinants and risks can change with earnings, price, and leverage; aggregate earnings news can change investment opportunities and required returns; and short-window distributions differ around announcements. Ball's discussion of a simple CAPM should not be read as a theorem that every CAPM formulation requires continuous Gaussian returns. His point is the empirical benchmark's limited ability to identify normal returns in these settings.

Changes in market-wide earnings may simultaneously increase expected cash flows and alter demand for capital. A partial-equilibrium stock-return regression does not provide a complete, time-dated general-equilibrium prediction of that response. Removing a market component of earnings or constructing genuinely beta-neutral comparisons can reduce this particular exposure, but does not automatically solve all pricing-model uncertainty.

## Why size is a useful control here

Ball advocates size as an additional expected-return proxy rather than treating every size-related return as market failure. Potential mechanisms include information-processing costs relative to capitalization, tax clientele, illiquidity, omitted components of market wealth, nontrading errors in measured betas, and endogenous changes in leverage after past returns. He reviews evidence that betas estimated at longer return intervals behave differently from short-interval estimates.

Size itself is not a structural explanation. It is a practical control that may absorb several omitted determinants. The review's strong presumption that the size effect reflects expected returns is an interpretive stance in 1992, not proof that conditioning on size identifies true economic alpha in every future application. A careful replication should compare benchmarks and explain what each control can remove.

If an accounting predictor's apparent alpha vanishes with adequate size control, Ball argues that the result may mostly rediscover a known return pattern. The remaining research question becomes why size proxies for returns, rather than whether a newly selected accounting combination reveals ignored future earnings.

## Quarterly earnings drift: design and reported facts

Ball reviews Bernard–Thomas and related work using about 100,000 quarterly announcements over 1974–1986. Each calendar quarter, equal-weighted long positions in the top earnings-performance decile are compared with short positions in the bottom decile. Earnings performance uses standardized unexpected earnings rather than simply raw EPS levels. The review describes seasonal differencing and an autocorrelation-based expectation, but does not supply every estimation window, scaling denominator, database filter, and trading-date rule necessary to reproduce the original studies exactly.

Reported mean abnormal long–short return is 4.19% over the 60 trading days after announcement. It is positive in 46 of 50 calendar quarters. The first five trading days contribute 0.70%, about one-sixth of the 60-day effect. Returns continue to about 7.74% by day 180, after which little additional drift occurs in the reviewed evidence. Drift is stronger among smaller firms. Ball also reports a substantial increment around trading days 61–80, emphasizing event timing rather than a constant daily alpha assumption.

Most diagnostic is the pattern around the following four quarterly announcements. Reported abnormal returns are +1.32%, +0.70%, +0.04%, and −0.66%, with $t$ statistics +14.63, +8.46, +0.45, and −7.86. These are announcement-window results reported in the review, not the whole-quarter returns and not percentages to be added indiscriminately to the full 180-day statistic.

The sign sequence resembles the positive, positive, near-zero, negative autocorrelation pattern in seasonally differenced quarterly earnings. The proposed inefficient-expectations model is that prices act partly as though quarterly earnings follow a seasonal random walk, missing persistence in changes across neighboring quarters and later reversal. This is more specific than a generic assertion that “markets react slowly.” It predicts where and in which direction subsequent earnings news should surprise investors.

For reconstruction, one must preserve the current information set and avoid using revised EPS or a future-known announcement date as if available at formation. The review praises original efforts to avoid hindsight and notes evidence from sources beyond Compustat, but does not provide their complete code or a newly harmonized dataset. Its role is to assess their designs, not replace their source specifications.

## Annual financial-statement forecasting: a different experiment

Ou–Penman uses accounting information to predict the sign of one-year-ahead EPS change with a logistic model. Variables are selected for earnings-prediction ability from 68 candidate measures. Across two estimation subperiods, 16 and 18 variables are used, with six shared, producing 28 distinct selected variables. Examples include ROA, ROE, changes in ROE, debt/equity, dividend changes, inventories, and asset growth.

Write a generic reconstruction as $Pr_i=\operatorname{logit}^{-1}(a+z_i'b)$. The review does not furnish the complete coefficient vectors, transforms, standardization, selection algorithm, or subperiod-specific training dates. Those must come from the original studies before implementing their exact strategy. Out-of-sample financial-statement observations are fed through coefficients estimated earlier; one must not interpret “fitted to subsequent values” as permission to reestimate coefficients using test earnings.

The reported rule takes long positions in 45.3% of firms with the highest predicted probability and shorts the lowest 10.8%, with weights producing zero net investment. The unequal selection fractions and pooling of ranks across time/cross section matter. Dollar neutrality does not imply beta neutrality: the review later emphasizes positive market exposure and variation in long/short frequency.

Out-of-sample results over 1973–1983 average 8.3% abnormal return in the first year, 6.2% in the second, and 6.3% in the third. The first year includes realization/announcement of the predicted earnings. The three figures sum to 20.8%; they are not a compounded annual growth rate, and a zero-investment long–short return still needs a capital/notional convention to be an investor return.

The review treats these results separately from quarterly drift. Forecasting a one-year earnings sign is only a proposed channel to returns, not an identification of ignored fundamental information.

## The horizon mismatch is central

Ball's strongest objection is that later replications find similar abnormal returns continuing at an almost constant rate for at least six years after prediction. A signal explicitly about next year's earnings should lose that specific informational advantage as those earnings become public and other information arrives. Persistent six-year returns are more naturally consistent with a characteristic proxying expected returns, unless an alternative underreaction model explains why its horizon is so much longer.

The selected accounting ratios and their changes can proxy leverage, profitability, investment, risk, and changes in required returns. Selecting many such variables for forecast power increases the chance of finding a combination related to benchmark errors. It is not necessary for the earnings forecast to be spurious for its investment interpretation to fail.

Ball also cites several discriminating results. A direct accounting-variable model for future returns performs better than the two-stage earnings-forecast channel, weakening the claim that ignored earnings implications are the operative mechanism. Size outperforms the $Pr$ measure in one replication. With a more precise size control and beta adjustment, $Pr$ loses apparent return-prediction power. Analysts' earnings forecasts and $Pr$ agree about the sign of next-year earnings changes 78% of the time, making it difficult to claim the accounting information was wholly undiscovered for years.

The review also notes inability to replicate the Ou–Penman result beyond 1983 or on OTC stocks in one study. These are reported robustness failures in that literature, not a comprehensive modern reassessment. They motivate separating earnings-prediction accuracy, return-prediction accuracy, and persistence after normal-return controls.

## How the alternative explanations fare

Endogenous beta changes can explain some sign patterns, but Ball argues their required magnitude is implausible for the quarterly anomaly. With the cited 3.6% annual market risk premium, explaining the day-1–180 effects would require roughly 1.3 beta underestimation for long stocks and 3.0 overestimation for shorts under the calculations he reviews. A single beta-bias story also struggles with concentrated later announcement windows and the fourth-quarter sign reversal. These figures are diagnostic approximations rather than new beta estimates in this paper.

Transaction costs are more plausible relative to small short-window returns than to a 7.74% cumulative estimate. Ball also disputes treating costs mechanically as a residual price-bias explanation after trading has occurred. That argument is a theoretical position; it does not demonstrate that real-world spreads, borrow constraints, impact, risk, and capital requirements leave all drift exploitable. Executable profitability and statistical abnormality remain distinct questions.

For liquidity/quotation effects, the review cites a maximum 0.11%-of-price increase in post-announcement spreads for large earnings-news observations and no detected change in bid/ask execution frequency conditional on news. These findings weaken those specific explanations. Other announcement-timing effects remain possible: 35% of announcements in a cited sample occur while the market is closed, and news can correlate with weekday or time-of-day. Such effects could matter disproportionately in a three-day announcement window even if too small to explain nine months of drift.

Repeated findings and consistent signs make purely overstated standard errors less persuasive to Ball. But replication does not logically remove common specification bias, and portfolio formation can amplify correlations between a sorting variable and benchmark errors. The review explicitly discusses this selection problem. Uncorrelated CAPM residuals and the chosen index are not a test that the chosen index is the correct market portfolio; fitted orthogonality can be mechanical, with more caution needed when transporting it to out-of-sample residuals.

Information-processing costs can reproduce gradual adjustment and later-announcement concentration. The difficult question is magnitude. A seasonal earnings pattern seems easy to articulate, yet deciding whether it is already priced can be costly. Ball presents arguments on both sides and does not estimate these costs. For the broad annual-ratio strategy, very long persistence and overlap with analyst information make this explanation less convincing to him.

## Economic scale and annualization

The review warns against comparing an annualized short-window rate with a one-time spread or information cost. Compounding a 4.19% quarterly figure gives about 18% annually, but that does not mean the same independent opportunity can be reinvested continuously without overlap, costs, or capacity limits. A small five-day return can look enormous after annualization while remaining comparable to a one-time implementation cost.

Ball also constructs deliberately crude market-capitalization thought experiments. The quarterly strategy's cumulative profit scale is approximated as 7.74% times 10% of NYSE/AMEX market capitalization per quarterly cohort. Without reinvestment, about thirteen cohorts reach 10% of market value and roughly 34 years reach the whole market's value. The annual-ratio strategy is described as generating roughly market-capitalization-sized profits within about eight years under similarly generous assumptions.

The footnote is crucial: these are not implementable strategies. They assume positions on the scale of all outstanding shares, preserve equal-weighted anomaly estimates while discussing marketwide dollars, ignore impact and borrow supply, and do not compound. The exercise asks whether the proposed economic story is plausible at its implied scale. It does not establish feasible capacity or a guaranteed arbitrage.

## What can be reproduced from this review

A reader can reconstruct the logic of the competing hypotheses, the two broad strategy designs, the diagnostic event-time patterns, and the reasons particular controls change interpretation. Exact numerical replication requires the cited original papers for sample eligibility, accounting vintages, surprise models, reporting lags, benchmark portfolios, event calendars, overlap treatment, inference, and capital conventions. Ball supplies no new full dataset, coefficient table, optimization objective, or source code to fill those gaps.

A disciplined follow-up would test an explicitly stated earnings-expectations mechanism against its predicted sign and horizon, then compare it with conditional expected-return and measurement-error alternatives using the same information timing. That is an implication of the review's method, not an experiment Ball reports. His concluding distinction remains useful: broad accounting-ratio anomalies plausibly reflect normal-return proxy errors, while the seasonal quarterly drift poses a stronger unresolved information-response question. The historical evidence supports neither automatic acceptance of every alpha nor an unfalsifiable claim that any anomaly must be an efficient compensation.
