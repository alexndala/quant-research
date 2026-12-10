# Hedge Funds: Theory and Performance

William N. Goetzmann and Stephen A. Ross, October 1,2000 working-paper/primer version. The source filename contains 2005, but the title page and copyright identify the supplied text as 2000. [Source PDF](<../../Finance/HedgeFundsReturns_GoetzmannRoss_2005.pdf>). Its 50 PDF pages comprise two introductory pages and 48 numbered pages. Table pointers below use PDF page numbers.

## Why this matters

The paper treats a hedge fund as a technology for separating manager skill from systematic asset-class exposure. Its ideal fund buys perceived mispricing and hedges the associated priced risks. The investor pays for expected alpha while accepting uncertainty about the valuation model and the time required for convergence. That framework makes manager evaluation a joint exercise in pricing, hedging, financing and performance measurement.

The empirical contribution contrasts this ideal with TASS fund returns and self-reported styles. Most categories have material systematic exposures; only relative value approaches the proposed market-neutral ideal. A generic cash-plus benchmark can therefore reward equity, size or bond risk as if it were skill. The paper also warns that survivor and backfill biases make historical means unreliable inputs to an allocator's optimizer.

This is a historical conceptual and descriptive study, not a reproducible security-level trading strategy or a new formal equilibrium theorem. It presents a framework, style taxonomy and index-level evidence through May 2000. The legal and organizational descriptions concern the authors'2000 setting; this note does not treat them as current regulatory guidance.

## Pricing framework and the role of a hedge

SectionsIII–IV build the argument using a security-market-line diagram. A one-factor expected-return relation can be written explicitly as

$
E(R_i)-R_f=\beta_i\lambda_M+\alpha_i,
$

where $\lambda_M=E(R_M)-R_f$. Fair pricing within the model sets $\alpha_i=0$. A perceived opportunity $A^*$ has expected return above the benchmark asset or synthetic portfolio $A$ with matching risk exposure. Long $A^*$ and short a properly sized $A$ isolate their expected-return difference.

More generally, the paper's logic is a factor model

$
r_{i,t}=\alpha_i+b_i'f_t+\epsilon_{i,t},
$

with excess returns $r_i$ and priced factor returns $f$. For portfolio weights $w$, factor exposure is $B'w$ and expected alpha is $w'\alpha$. A pure skill position aims at $B'w=0$ while retaining positive $w'\alpha$. These equations make explicit the verbal framework; the source does not solve a constrained optimizer for $w$.

Matching betas is a dollar-exposure calculation. The text illustrates shorting one share of the hedge for each share of the opportunity; that is exact only with compatible prices and risk units. In general, hedge quantity must offset price times beta or the relevant sensitivity vector. A market-beta hedge alone leaves any omitted factor exposures intact. Likewise, low net investment does not imply low gross exposure, low margin requirements or zero residual risk.

“Arbitrage in expectations” is the authors' central phrase. Positive expected profit is not guaranteed state by state. If a relevant risk factor is omitted, the apparent alpha may be a legitimate premium for bearing that risk. If the pricing model is correct, interim losses and uncertain convergence can still prevent the investor from realizing the expected payoff. The paper's use of APT is an organizing risk-adjustment argument, not a proof that any positive measured intercept is a true arbitrage.

Figure 1, PDF page 8, displays $A^*$ above the security market line at the same beta as $A$. As buying pressure raises the underpriced security's price, its future expected return falls toward the line. Figure 2, PDF page 18, illustrates that convergence in expected returns without specifying a deterministic path or date. The realized gain arises from price adjustment; the diagrams should not be mistaken for time-series estimates of convergence speed.

## Model risk, convergence risk and capital

Model risk is the possibility that the long and hedge positions are not economically equivalent in the relevant states. A two-factor world can make a one-factor alpha illusory: the high-return asset may simply load more on the unmodeled second factor. The peso example illustrates a rare-event premium that looks like persistent alpha before a devaluation is observed. A long record of small gains need not establish the absence of an economically large tail liability.

Convergence risk remains even with a correct relative valuation. A spread may widen before closing. Margin calls, loss limits or withdrawals can force liquidation near its worst point, so the ultimate convergence beneficiary may be a creditor or replacement investor. The paper uses LTCM as an illustration. It does not estimate a general probability of failure or calibrate a margin model.

Time itself matters. A fixed eventual price gap produces a lower annualized return when realization is delayed, and funding costs accumulate. Contractual cash-flow convergence, such as a maturity date, differs from an open-ended expectation that two related securities will eventually trade consistently. This distinction gives economic content to the paper's preference for examining actual mechanisms rather than relying on a historical spread chart.

The authors suggest viewing fund capital as collateral supporting long and short positions. That interpretation links capacity and liquidity to performance: more nominal alpha exposure is useful only if the balance sheet can withstand interim losses. “Self-financing” in the frictionless example does not eliminate the need for cash, collateral or financing arrangements in a real fund.

Manager specialization creates another tradeoff. Spreading a fund across more deals can reduce specific risk, but may push a niche specialist into weaker areas. Funds of funds can diversify across managers without requiring each manager to abandon its comparative advantage. This is a possible diversification mechanism, not a theorem that manager failures or crowded unwind losses are independent.

## Strategy taxonomy and the limits of labels

Relative-value equity funds hold long/short positions in related shares or factor-adjusted portfolios. Pairs trading is the simplest example: buy the relatively cheap member and short the relatively expensive member, closing on convergence. Quantitative statistical arbitrage can generalize this to many securities with model-based alphas and hedges. The primer does not specify a formation universe, distance measure, signal threshold or rebalance schedule for a new pairs backtest; its cited research supplies separate evidence.

Fixed-income relative value can involve bonds, swaps, interest-rate derivatives, foreign exchange and mortgage securities. Yield-curve and contingent-claim models help match cash flows and sensitivities. Credit-relative-value and distressed-debt strategies add default and legal-resolution risk. Mortgage strategies require assumptions about refinancing and prepayment behavior; convertible strategies require joint equity, credit and optionality treatment. The source contains an apparent security-name slip in its convertible discussion, so economic exposure should take precedence over that isolated label.

Derivative arbitrage can have a clearer convergence date when a contract matures and its payoff is replicated. The discussion invokes dynamic replication of puts and calls and index-futures/cash-basket trades. Exact redundancy requires the relevant frictionless model and trading assumptions. The article's broad statement that derivatives are almost perfectly hedgeable does not remove jumps, discrete hedging, volatility-model error or financing frictions.

Event-driven funds focus on merger completion, index changes, security issuance and other events. Merger arbitrage depends on completion probability, consideration and timing; stock deals may be hedged with the acquirer, while contingent terms can add option-like exposure. Antitrust analysis and industry knowledge can be sources of information. A discount to announced deal value is not itself proof of underpricing because failure and delay are risky.

Institutional-event trades exploit demand associated with index membership or preferences for newly issued on-the-run bonds. The source emphasizes that institutional constraints can produce a spread even among close substitutes. A persistent spread can also reflect transaction costs or liquidity services, limiting the amount available to an arbitrageur.

Tactical strategies differ from the pure market-neutral framework. Global macro, market timing and directional funds change exposure to markets through time. Their skill, if present, is conditional positioning rather than a permanently hedged cross-sectional alpha. An unconditional low beta can hide large offsetting positive and negative exposures. Static style labels and regressions can therefore fail to capture both risk and skill.

## Data, indices and sample design

The empirical section uses monthly **after-fee** returns from the commercial TASS database, with benchmark series from Ibbotson Associates. Indices equal-weight the funds present in each category at each date. Single-manager funds, funds of funds and their combined aggregate are examined separately, alongside strategy and style categories. Equal weighting targets the experience of an average observed manager, rather than the return on the average invested dollar.

The authors reject the assumption that observed assets under management represent the complete industry's capital distribution. Large funds and nonreporting funds can alter that distribution. They also emphasize that combining a relatively clean database with biased historical records need not improve inference merely by enlarging the sample.

Strategies overlap: a fund can call itself fundamental, market-neutral and relative-value simultaneously. Styles are less overlapping but still not guaranteed to be exclusive. Consequently strategy-row assets and counts cannot be added as though they partitioned the universe. Multiple category membership also induces dependence among index returns.

The intended performance split distinguishes an early backfilled era, an intermediate era before systematic retention of defunct funds, and a 1994–May 2000 period after the database began retaining a graveyard. Table 2 clearly covers February 1977–December 1988 with 143 months. Table 4 clearly covers January 1994–May 2000 with 77 months. **Table 3 is internally inconsistent:** its title says January 1989–January 1993, while every row reports 136 monthly observations, far more than a 49-month interval. The narrative elsewhere says 1989–1994. A 136-month interval would be compatible with January 1989–April 2000, but the source does not establish that as the actual sample. Do not silently relabel it as a known period.

After-fee monthly returns are themselves estimates when performance fees are assessed quarterly or annually. The paper notes that imputing fees monthly can distort measured means and variances. It does not provide fund-level fee schedules, high-water-mark calculations, raw inclusion lists or exact treatment of missing and terminal returns. These omissions prevent a bit-for-bit recreation of the indices from the PDF alone.

## Performance measures and necessary distinctions

The Sharpe ratio is average excess return over Treasury bills divided by excess-return volatility. It treats all variance as risk and does not distinguish compensation for factor exposure from skill. It is also susceptible to nonlinear payoff strategies that collect small premiums while bearing infrequent losses.

For Jensen alpha, estimate an excess-return regression on the S&P 500 excess return:

$
r_{p,t}=\alpha_p+\beta_p r_{M,t}+\epsilon_{p,t}.
$

A positive intercept is outperformance relative to this specified benchmark, not to every possible risk model. Timing, omitted factors and nonlinear exposures can alter its interpretation. The paper cites work showing that timing skill can be mismeasured by a static security-market-line regression.

The article uses “information ratio,” “appraisal ratio” and “alpha t-statistic” inconsistently. They should be distinguished:

$
AR=\frac{\widehat\alpha}{\widehat\sigma_\epsilon},\qquad t_\alpha=\frac{\widehat\alpha}{SE(\widehat\alpha)}.
$

The first is a return-to-residual-risk ratio per chosen time unit; the second measures statistical evidence and depends on sample length and the regression design. Under simple independent-error conditions they are related approximately by a square-root-of-sample-size factor, with further design adjustments. They are not numerically interchangeable. The final table columns report alpha t-statistics despite the paper's information-ratio terminology.

The table captions also say t-statistics are in percentage terms and require 200 for conventional rejection, while displayed values such as 4.02 and 6.50 are consistent with ordinary t units. Report the displayed numbers and flag the caption problem. A t-statistic is not a probability that alpha differs from zero, despite that wording in the narrative.

Scaling alpha by uncertainty can reduce the tendency to favor volatile survivors, but does not cure selection bias. Neither a large t-statistic nor a high appraisal ratio proves that a surviving fund would have been selected before its history was observed. The paper explicitly describes its correction as partial.

## Aggregate results and reporting conflicts

The most recent, least backfill-exposed panel is Table 4 on PDF page 48:

| Series | Annual geometric mean | Annual arithmetic mean | Annual volatility | Displayed Sharpe | Monthly alpha | Alpha t-statistic |
|---|---:|---:|---:|---:|---:|---:|
| S&P 500 total return |21.32%|22.51%|17.08%|1.03|0|0|
| TASS all-fund equal weight |13.73%|13.99%|7.77%|1.16|.30%|1.61|
| Single-manager funds |15.41%|15.66%|7.66%|1.40|.43%|2.39|
| Funds of funds |8.18%|8.57%|9.15%|.39|-.15%|-.63|

Treasury bills have an arithmetic annual return 4.96%. Thus the all-fund Sharpe computed from annual figures is approximately $(13.99-4.96)/7.77=1.16$, matching the table. Funds of funds produce much lower returns and slightly negative single-factor alpha; that alpha is not statistically distinguishable from zero using its displayed t-statistic.

The authors prefer funds of funds as a less survivor-distorted proxy because their realized portfolios cannot erase losses from managers who disappear. That rationale reduces one source of bias but does not make the fund-of-funds sample universally unbiased or eliminate its extra fees, selection and allocation effects. The claim that performance fell is also a comparison across changing market conditions, not a clean causal estimate of the effect of data bias.

The early Table 2 reports an all-fund arithmetic mean 30.91%, geometric mean 29.46% and volatility 19.87%. Table 3 reports 16.59%,16.34% and 7.59%, with its ambiguous time coverage. The paper argues that the decline toward 13.99% in Table 4 is consistent with reduced backfill and survivor bias, citing earlier estimates of roughly 2–3 percentage points annually. It also cites fund attrition as high as 20% in other research. Those are contextual estimates, not bias corrections estimated anew on each table here.

Sharpe units change across tables. Table 2's all-fund displayed .35 is consistent with a monthly ratio: $(30.91-8.63)/19.87$ is approximately 1.12 annually, or .32 after division by $\sqrt{12}$, with remaining differences from monthly calculation. Table 3 likewise displays .45 rather than an annual ratio near 1.50 from annual summary figures. Table 4's 1.16 is annual. Therefore do not compare the three displayed Sharpe columns directly as a stable series. The prose's claim that fund-of-funds Sharpe remains .31–.39 mixes conventions.

Table 1 reports 1,221 funds and assets of approximately\$136.632 billion in March 2000. The entries contain apparent errors: for example, December 1992 global-macro assets exceed the reported total assets. Category overlap explains why sums may exceed the total, but not why one subgroup alone would exceed it. Treat these figures as a historical database snapshot with unresolved transcription or tabulation problems, not a reliable current industry census.

## Style exposures and benchmark implications

Table 5 uses the longest common monthly interval for each pair. Equity-hedged US funds correlate .75 with the S&P 500; global-equity-hedged funds correlate .60; short sellers correlate -.74. Relative value correlates .39. Low beta and low correlation are different concepts: a low-volatility strategy can have a positive correlation but a small market beta. Different pairwise windows also mean the resulting correlation matrix need not represent one coherent common-sample covariance estimate for optimization.

Table 6 regresses returns on four factors: US equity premium, small-minus-large stock return, a long government/corporate bond return differential, and long-bond minus Treasury-bill return. It uses all available history for each index. The government-versus-corporate ordering of the default factor should be verified from the actual series, because the verbal description and economic interpretation do not uniquely establish its sign convention.

US-equity-hedged funds have market beta .68 with t 23.08 and small-stock beta .46 with t 15.05; adjusted $R^2$ is .78. The label “hedged” therefore conceals substantial equity and size risk. Relative value has much smaller market beta .09, t 4.10, and size beta .05, t 3.42, with adjusted $R^2$ .22. It is closest to the ideal, but its measured equity exposure is still statistically nonzero.

Directional fixed income loads .11 on equity, .24 on small stocks,1.75 on the default factor and .82 on the horizon factor, with respective t-statistics 2.09,4.96,4.22 and 5.94. Whatever the exact default-factor orientation, its positive horizon loading and multiple significant exposures argue for a bond-aware benchmark rather than cash alone. Global-equity-hedged funds have equity beta .75, size beta .29, default loading-1.49 and horizon loading-.51, illustrating why one market factor is incomplete.

Short sellers have equity beta-1.20 and size beta-.46. Their low average total returns can coexist with positive measured alpha because a negative-beta benchmark has a lower expected return when equity earns a positive premium. Global macro's market beta .39 does not establish a stable passive exposure: the model omits currencies, international factors and time-varying bets. The authors recognize these limitations.

All-history intercepts can be inflated by early selected data. The paper is more confident about betas than alphas, but it does not prove selection cannot bias beta estimates. Regime-dependent reporting, strategy changes and nonlinear payoffs can affect both. No robust standard-error procedure, state-dependent regression or multiple-testing adjustment is specified in this primer.

## Portfolio use and reconstruction priorities

A genuinely neutral fund can be considered an alpha overlay on an already chosen asset allocation. It adds residual variance and expected alpha rather than necessarily changing factor weights. Directional funds should instead be integrated with their estimated exposures and covariance with existing assets. Timing funds require scenarios or simulations that allow betas to vary; one unconditional correlation cannot describe every future state.

A quantitative reconstruction of this logic would decompose total holdings into factor exposures and residual components, align fee and return conventions, estimate covariance on comparable windows and stress funding needs during spread widening. Expected net alpha must be weighed against model uncertainty, capacity, costs and potential forced liquidation. These are implications of the authors' framework, not an optimization result reported in the paper.

To replicate the empirical tables, obtain the historical TASS vintage, including defunct funds and backfill flags; preserve self-reported category membership; reconstruct equal-weight indices month by month; use the original benchmark series; distinguish arithmetic annualization from compounded returns; and resolve the sample-date and Sharpe-unit conflicts before interpreting cross-period changes. The supplied document does not provide enough raw data or code to settle those conflicts by itself.

The lasting result is a disciplined question for manager evaluation: which component of return remains after correctly accounting for risks and financing, and can the investor remain invested long enough to realize it? The paper supplies useful historical evidence that many hedge-fund labels do not answer that question. Its strongest practical contribution is the separation of skill, systematic premiums, model error and convergence financing; its numerical tables require the qualifications above before reuse.
