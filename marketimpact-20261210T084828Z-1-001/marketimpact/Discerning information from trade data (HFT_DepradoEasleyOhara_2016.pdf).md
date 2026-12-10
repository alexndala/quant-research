# Discerning information from trade data

David Easley, Marcos López de Prado, and Maureen O'Hara, *Journal of Financial Economics* 120 (2016), 269–285. DOI: 10.1016/j.jfineco.2016.01.018. Source: [HFT_DepradoEasleyOhara_2016.pdf](../../Finance/HFT_DepradoEasleyOhara_2016.pdf), 17 pages. This note describes the source's model and tests; it does not equate its information proxies with observed private information.

## Why this matters

Trade direction and trading motivation are different latent objects. An informed buyer can repeatedly post higher passive bids and execute against aggressive sellers. Exchange aggressor flags would correctly call those executions seller-initiated, even though the informed investor is accumulating. Cancellation of offers can also move prices without an aggressive buy. This paper asks whether price-based bulk classification can capture pressure that a trade-by-trade aggressor classifier misses.

The useful contribution is to distinguish the classification target and evaluation metric. Tick rules generally identify aggressor side well, especially in low-noise data. Bulk volume classification, or BVC, compresses data and produces fractional volume allocations; its imbalance is positively associated with a high–low liquidity proxy in the studied E-mini sample. The latter result is evidence about a proxy, rather than direct verification of who is informed or a demonstrated forecasting strategy.

## Implementing the classifiers

For consecutive executions, the tick rule labels an uptick a buy and a downtick a sell. A zero tick carries the last nonzero direction. Volume is assigned entirely to the chosen side. Separate instruments and contract expirations must have separate state. The appendix initializes the first direction as buy and uses the first trade only to initialize price; this arbitrary initial condition affects early zero-tick sequences. Its illustrative SQL sorts instrument then time, but a real implementation must reset direction/price at instrument boundaries rather than compare one contract's last price with another's first.

Aggregate tick classification sums signed trade volumes within a bar. It therefore still requires every execution and its sequence. BVC instead uses bar volume $V_\tau$, last price $P_\tau$, and last price of the previous bar. It assigns

$
\hat V^B_\tau=V_\tau T_\nu\left(\frac{P_\tau-P_{\tau-1}}{s_{\Delta P}}\right),\qquad
\hat V^S_\tau=V_\tau-\hat V^B_\tau,
$

where $T_\nu$ is a Student-$t$ CDF, not its density or quantile. The empirical specification sets degrees of freedom $\nu=0.25$. Zero price change splits volume equally. The estimated absolute imbalance is

$
|\widehat{OI}_\tau|=\left|2\hat V^B_\tau/V_\tau-1\right|.
$

The scale $s_{\Delta P}$ is estimated separately by contract and bar type. The empirical text uses the standard deviation across the **entire sample**; the appendix describes it as volume-weighted. This difference matters for variable-volume time bars. Full-sample calibration is retrospective and is not a real-time specification. A live version would need a trailing or prior calibration window, whose length and update rule are not tested here.

A $t$ distribution with 0.25 degrees of freedom has no finite variance. There is no contradiction in using its CDF as a nonlinear mapping, but $s_{\Delta P}$ is an empirical price-change scale, not the standard deviation of that $t$ law. The procedure does not assert that observed increments literally follow a finite-variance standardized $t_{0.25}$ distribution. Small degrees of freedom keep moderate price moves closer to a 50/50 allocation.

Bars can use elapsed seconds or fixed contract volume. The comparison tests seconds 1, 2, 3, 5, 10, 20, 30, 40, 50, and 60. E-mini volume sizes range from 1,000 to 25,000 contracts, with intermediate values listed in Table 2; oil and gold use 1,000 through 10,000 in increments of 1,000. Treatment of a fill crossing a volume boundary, incomplete end bars, empty time intervals, session boundaries, and contract rolls is not fully specified. These choices affect endpoints, counts, and scale estimates.

The first bar begins with the second transaction so a previous price exists. Endpoint prices should remain actual transaction prices, not high/low or average prices substituted into the same formula. BVC assigns a fraction of a bar, not identities to each trade inside it.

## Bayesian benchmark and the noise example

Let an unobserved event be a buy with probability $p$ and sell otherwise. Conditional price-change densities are $d_B(\epsilon)$ and $d_S(\epsilon)$. The true posterior is

$
B(\epsilon)=\frac{p\,d_B(\epsilon)}{p\,d_B(\epsilon)+(1-p)d_S(\epsilon)}.
$

The tick rule approximates it with $\mathbf1_{\epsilon>0}$. The conceptual BVC approximation in the theoretical example is $F(\epsilon)$, the **unconditional increment CDF**. This is not Bayes' rule: a marginal CDF generally differs from a posterior class probability. The empirical $t$ mapping is yet another approximation to that conceptual rule.

For illustration, conditional buys are uniform on $[-a,b]$ and sells on $[-b,a]$, with $a+b=1$, $0\le a\le1/2$, and $p=1/2$. In the overlap $[-a,a]$, Bayes assigns probability one-half; outside it the class is known. As $a$ increases, observations become less informative.

The metric is expected absolute difference from the Bayesian probability, not actual binary misclassification rate or a proper probability-scoring loss. Integrating over the marginal increment density gives

$
E|T-B|=a,\qquad
E|F-B|=\frac{(1-2a)^2}{4}+a^2.
$

At $a=0$, tick has zero error and BVC error one-quarter. At $a=1/2$, tick error is one-half and BVC error one-quarter. Their error difference is $[8a(1-a)-1]/4$, changing sign at $a=(1-1/\sqrt2)/2\approx0.14645$. This is the source of the approximate 0.15 noise threshold. It is a property of this particular uniform example and loss, not a universal empirical threshold for choosing classifiers.

For large bars of conditionally independent observations, let $q>1/2$ be the probability the sign is correct given either latent class. If the latent buy fraction is $p$, aggregate tick converges to

$
pq+(1-p)(1-q)=(1-q)+(2q-1)p.
$

It shrinks extreme fractions toward one-half. Under the model, large imbalances are underestimated when buying is very likely and overestimated when buying is very unlikely. Conditional independence is a simplifying assumption, explicitly unlike autocorrelated execution flow.

BVC uses the sum of price changes. Its normalized average tends to a monotone function of $2p-1$, while a CDF transformation can cover a wider range than the noisy tick fraction. That does not imply exact calibration to $p$. If the cross-bar distribution of $p$ has CDF $G$, a marginal-CDF rank can approach $G(p)$, rather than $p$, unless additional distributional conditions hold. Both methods can therefore be monotone but systematically inaccurate. The paper also acknowledges that knowing class densities or sign-error rates could permit correction, outside the intended simple algorithms.

## Data and ground truth

The study purchases Level 3 exchange data with aggressor flags for three futures. E-mini S&P 500 data run November 7, 2010–November 6, 2011, with 128,579,415 trades, mean 4.50 contracts/fill, and about 52% one-contract trades. WTI crude data run November 28, 2010–November 27, 2011, with 78,630,179 trades, mean 1.9 contracts, and 83% single-contract fills. Gold data run November 28, 2010–December 20, 2011, with 27,960,542 trades and mean 1.6 contracts.

Book activity differs: best-bid/offer updates per fill average about 3.8 for E-mini, 17.91 for oil, and 40 for gold. These are suggestive indicators of data/book noise, not experimental manipulation of noise holding all economic conditions fixed. Contract values, volatility, trading activity, and book dynamics also differ.

For the E-mini, the data handler parses CME FAST version 2.19 messages. The paper describes combinations including tag 269=2 following tag 279=0, price tag 270, size 271, aggressor 5797, transmission time 52, and instrument 107. Multiple executions can share a record, expiration series are intermixed, incremental updates must remain in sequence, and records during exchange-closed periods must be removed. These are historical protocol details, not current API instructions.

Aggressor flags are the direct reference for signed execution volume. They do not reveal private-information status. Round-number fill-size patterns are interpreted as suggesting human input, but trader identity is not established from those patterns. The paper does not supply full raw data, cleaning code, instrument roll rules, duplicate/busted trade handling, or an untouched calibration/test split.

## Accuracy metrics must match the target

Individual tick accuracy is volume correctly assigned to the exchange-reported aggressor side divided by total classified volume. Reported rates are 86.43% E-mini, 67.18% oil, and 78.95% gold. The E-mini **trade-count** accuracy is separately 86.14%; it is not the same statistic.

For bulk outputs, the metric is

$
A_r=\frac{\sum_\tau[\min(\hat V^B_\tau,V^B_\tau)+\min(\hat V^S_\tau,V^S_\tau)]}{\sum_\tau V_\tau}
=1-\frac{\sum_\tau|\hat V^B_\tau-V^B_\tau|}{\sum_\tau V_\tau}.
$

The second identity follows because both estimated and actual sides sum to the same bar volume. Opposite trade-level errors can cancel. For equal-volume trades, actual BBSS versus estimated BSBS gives 50% individual accuracy but 100% aggregate accuracy. Comparing BVC bulk accuracy with individual tick accuracy therefore does not establish a superior trade-level classifier. Comparing both methods at the same bar size is the informative aggressor-side comparison.

Larger bars mechanically facilitate offsetting errors and often improve aggregate accuracy. That improvement trades away temporal resolution. Data compression is an operational benefit, not a statistical guarantee.

At one-second E-mini bars, aggregate tick accuracy is 87.01%, versus BVC 70.22%. At 60 seconds, 93.45% versus 90.32%. For 10,000-contract bars, 95.68% versus 93.08%; 57,929 endpoints replace the original tick sequence, reported as 99.95% compression. At 25,000 contracts rates are 97.13% versus 94.47%. Thus aggregate tick remains better for aggressor volume in these E-mini settings.

Oil differs. At 20 seconds aggregate tick is 77.23% and BVC 77.80%; at 60 seconds, 81.05% and 81.81%. For 10,000-contract bars, tick is 93.81% and BVC 91.15%, so the small BVC time-bar advantage does not extend to every specification. For gold, 60-second rates are 86.53% versus 83.16%, and 10,000-contract rates 94.75% versus 93.00%. The result supports context-dependent accuracy, not general BVC dominance. The source does not provide formal paired uncertainty intervals for all these accuracy differences.

## Liquidity-proxy experiment

The second test relates absolute imbalance to a Corwin–Schultz high–low spread estimate. Its rationale is that fundamental variance scales with interval length whereas a spread component behaves differently when combining intervals. The estimator compares individual and combined adjacent high–low ranges to remove a modeled fundamental-variance component. It measures broad liquidity/price-pressure effects, not just the quoted bid–ask spread, which is often one tick in E-mini.

The source cites Corwin–Schultz rather than reproducing its full estimator, including negative-estimate adjustments and implementation choices. Exact replication requires that external procedure and a defined overlapping-bar construction. The text calls these overlapping 10,000-volume bars; Table 5 says trade bars, while the classification table has many more 10,000-contract bars. The liquidity exercise has 8,283 observations. The additional filtering/grouping needed to reconcile those counts is not specified. Do not assume that Table 2's 57,929 bars are the same regression sample.

Mean estimated spread is 0.002324 of contract price, or 23.24 basis points, with standard deviation 0.001705. That is much larger than a one-tick quoted spread and should retain its broader range/liquidity interpretation. Mean absolute BVC imbalance is 0.03164 and tick imbalance 0.04142. Simple correlations with the spread proxy are +0.068 for BVC and −0.086 for aggregate tick: small unconditional correlations, with opposite signs. Decile plots rise most noticeably at high BVC imbalance and flatten or decline at high tick/aggressor imbalance.

The regression is contemporaneous,

$
S_\tau=\alpha_0+\alpha_1S_{\tau-1}+\gamma|\widehat{OI}_\tau|+e_\tau,
$

not a forecast of a future spread based only on information available before the bar. Standard errors use Newey–West with Bartlett weights and ten lags, from the stated integer rule $\lfloor4(n/100)^{2/9}\rfloor$ at $n=8,283$.

For tick imbalance, Table 6 reports $\gamma=-0.0016$, HAC $t=-2.7070$, lag coefficient 0.4364, adjusted $R^2=0.1918$. For BVC, $\gamma=0.0052$, $t=6.3219$, lag coefficient 0.4275, adjusted $R^2=0.1966$. Including both gives BVC coefficient 0.0076 ($t=8.0259$), tick −0.0043 ($t=-6.5390$), lag 0.4207, and adjusted $R^2=0.2010$.

A one-percentage-point increase in BVC absolute imbalance therefore corresponds to 0.52 basis points of spread in the single-imbalance regression, holding the lag fixed. This unit conversion is derived from the reported coefficient, not a separately estimated causal effect. The extra explanatory power over the tick-only specification is under one percentage point of adjusted $R^2$, despite statistically significant coefficients.

## What the proxy evidence establishes

The authors interpret the positive BVC relation as information-consistent and the negative aggressor/tick relation as evidence that aggressor flow misses important pressure from passive traders. That is a plausible mechanism, but the regression does not observe trader information, estimate a structural information fraction, or distinguish private news from public news and inventory effects.

Both BVC and the range estimator use prices from the same intervals. A positive association can arise from shared price inputs, volatility dynamics, jumps, and liquidity effects not fully removed by the range estimator. The analysis controls one lag and HAC sampling uncertainty; that does not identify which economic mechanism caused the contemporaneous association. The authors discuss the issue, but their empirical design does not eliminate it with independent informed-trader labels or an instrument.

Pure public-news jumps are an explicit failure mode: BVC can label much of a bar as buying after a positive jump regardless of actual aggressor flow. A tick rule can misclassify the first execution after that jump, but its error may be more localized. Conversely, persistent informed passive buying can change prices in a direction opposite the aggressor flag. Which target matters determines which error is relevant.

BVC is less sensitive to permutations of trades **inside a fixed bar** because it needs volume and endpoints. It is not universally immune to timestamp problems: changing bar membership, the chosen last execution, or contract order changes the price increment. The source's broad latency-robustness claims should be read within that boundary. The same applies to generalizing futures evidence to fragmented equities with heterogeneous activity.

## Reproduction workflow and limits

A reconstruction should first build instrument-separated clean executions and verify signed-volume totals. Apply tick rules with an explicit zero-tick policy; form identical bars for both bulk methods; calibrate price-change scales with a stated weighting convention; compute fractional BVC volumes and the same volume-weighted bulk error. Report a balanced-volume baseline, bar counts, and both trade and volume accuracy rather than switching metrics.

Then separately reconstruct the liquidity-regression sample, the Corwin–Schultz procedure, overlap stride, and dropped observations before estimating Table 6 with ten-lag HAC errors. The missing bar-count reconciliation, whole-sample scale choice, 0.25-degree calibration without an independent holdout, and detailed data cleaning prevent an exact match from the source alone. A real-time research extension should freeze calibration and test independent future observations; that extension is not reported in the paper.

The study does not provide a tradable return signal, transaction-cost model, or calibrated probability that a specific execution is informed. It is also not a direct validation of every VPIN application merely because BVC is used in that related literature. Its durable message is to choose a classification method and benchmark that match the research question: aggressor identity, aggregate execution imbalance, and underlying information are related but distinct quantities.
