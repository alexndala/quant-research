# Short Arbitrage, Return Asymmetry, and the Accrual Anomaly

David Hirshleifer, Siew Hong Teoh, and Jeff Jiewei Yu, *Review of Financial Studies* 24(7), 2011, pp. 2429–2461. DOI: 10.1093/rfs/hhr012; advance publication April 11, 2011. [Source PDF](<../../Finance/shortinterest_HirshleiferTeohYu.pdf>). An earlier title was “Do Short Sellers Arbitrage Accounting-based Stock Market Anomalies?” The supplied article has 33 PDF pages. It studies June 1988–December 2009, not current short-selling rules or current accrual-strategy performance.

## Why this matters

A profitable short-side anomaly can persist even when informed investors recognize it. Short interest measures the positions they manage to establish; it does not directly measure unconstrained demand to short. If obtaining and retaining borrowed shares is difficult, the most overpriced stocks may exhibit both limited short interest and large subsequent underperformance. An analysis that treats low short interest as lack of information can therefore mistake a binding trading constraint for investor ignorance.

The article tests two linked propositions. First, short sellers target high operating-accrual firms, whose earnings contain a relatively large noncash component and whose subsequent characteristic-adjusted returns are low. Second, borrowing constraints reduce how effectively that trading eliminates the short side of the accrual anomaly. Its main innovation is to study the **asymmetry between the long and short sides**, relate that asymmetry to institutional ownership as a proxy for lendable shares, and separately examine short-position levels, changes, and timing.

The findings favor informed short selling with limited corrective effectiveness. They do not identify a riskless arbitrage, observe each seller's motivation, directly measure historical borrow supply or fees, or establish a clean causal effect from an exogenous lending-supply experiment. The authors use the word “instrument” for institutional ownership, but their reported specifications are proxy regressions and interactions, not a conventional excluded-instrument two-stage least-squares design.

## Economic hypotheses and measurement targets

Operating accruals are defined from the statement of cash flows:

$
ACC_{iy}=\frac{IB_{iy}-OANCF_{iy}}{(AT_{iy}+AT_{i,y-1})/2}.
$

The numerator is earnings before extraordinary items minus operating cash flow; average total assets scale it. Using cash-flow statements avoids balance-sheet accrual errors associated with corporate transactions. High accruals need not mean fraud or discretionary manipulation. The trading screen is a broad operating-accrual measure, not an estimated discretionary-accrual residual.

The mispricing interpretation is that investors overestimate the persistence of the accrual component of earnings. High-accrual firms become relatively overpriced and subsequently underperform; low-accrual firms become relatively underpriced and outperform. The paper draws on earlier evidence for this mechanism rather than directly estimating investors' beliefs or earnings-persistence errors.

If informed investors exploit the anomaly, high accruals should predict higher short interest after accounting information becomes available, particularly where shares are easier to borrow. If short arbitrage is harder than long arbitrage, the absolute underperformance of the high-accrual portfolio can exceed the outperformance of the low-accrual portfolio. More severe borrowing constraints should be associated with greater asymmetry.

These are joint hypotheses. Return asymmetry could also reflect asymmetric initial misperceptions, unmodeled risk, or benchmark problems. Institutional ownership may proxy for lending supply but also information quality, investor sophistication, liquidity, or firm selection. The empirical strategy combines several patterns to sharpen the interpretation; it does not make those alternatives logically impossible.

## Data, universe, and timing

The data combine COMPUSTAT annual accounting items, CRSP monthly and daily returns and shares, NYSE and NASDAQ monthly short-interest files, Thomson institutional holdings from 13F, and I/B/E/S analyst following. Financial firms with SIC 6000–6999 and ADRs are excluded. AMEX firms are absent because the authors lack their short-interest data. ADRs are specifically removed because some recorded short positions exceeded shares outstanding in the matched CRSP observations.

The return-analysis starting panel has 1,036,370 firm-month observations from June 1988 through December 2009 with prior fiscal-year accrual data. The short-interest analysis reduces this to a maximum 91,121 firm-years: 62,113 NASDAQ and 29,008 NYSE. Different control requirements reduce particular regression samples. The authors report NASDAQ short-interest data missing for February and July 1990; the article does not supply an imputation rule, so these should not silently be filled with zero.

For a fiscal year ending in month $t$, annual accruals are matched to returns in months $t+5$ through $t+16$. The four-month reporting lag is intended to permit public receipt of the 10-K. Each calendar month, eligible firms are sorted into accrual deciles using their latest accounting signal under that rule. Because fiscal year ends differ, rankings can change even when a particular firm's annual accrual number has not changed. These are not December-only portfolios held with fixed membership for a year.

For short-interest tests, retain one observation per firm-year: short interest in the fifth month after fiscal year end. This avoids repeating an annual signal against twelve overlapping monthly position observations. Annual accrual deciles are used for these tests, while the return tests rebalance deciles monthly. A faithful replication must keep these two sampling schemes separate.

Short interest is the outstanding short position, not daily short-sale volume:

$
SI_{iy}=100\frac{\text{shares short in month }t+5}{\text{shares outstanding on the short-interest settlement date}}.
$

The settlement date is the fifteenth or preceding business day. The denominator is matched to that date using CRSP daily shares, avoiding stock-split mismatches from an end-of-month denominator. The historical reporting process and settlement lags are described in Section 2; those descriptions should not be applied as current operational rules. The test is about positions after public accounting information, not a strategy that assumes the same short-interest report was publicly tradable on its measurement date.

Matching fiscal-year information with a fixed four-month lag is a convention rather than actual filing-date validation for every issuer. Restated accounting databases may also differ from point-in-time data. The article does not provide a full identifier-cleaning log, point-in-time data archive, ranking tie rule, all missing-value decisions, or complete code. It describes ticker corrections that improved NYSE–CRSP matching but does not publish the complete mapping.

## Characteristic-adjusted returns and asymmetry

Return benchmarks use a Daniel–Grinblatt–Titman–Wermers-style sequential sort. Each month, sort into five size groups, then five book-to-market groups within each size group, then five momentum groups within each of those 25 groups. Momentum uses prior monthly returns with the most recent month skipped; the stated short-interest control window is months −12 through −2. Stocks are equally weighted within each of the 125 benchmark portfolios.

For each stock, subtract its matching benchmark's return from its raw return. Average these stock-level abnormal returns equally within each accrual decile. This implementation uses equal-weight benchmark returns; substituting a different weighting convention from another DGTW implementation would change the experiment. Return tests adjust delisting-related survivorship bias following Shumway and Beaver–McNichols–Price. The exact delisting-return replacement schedule is delegated to those references rather than fully printed.

Let $R_{L,m}$ and $R_{H,m}$ be monthly abnormal returns of the lowest and highest accrual deciles. The long–short spread and two asymmetry measures are

$
H_m=R_{L,m}-R_{H,m},\qquad A_{1,m}=-(R_{H,m}+R_{L,m}),
$

$
A_{2,m}=\frac{-(R_{H,m}+R_{L,m})}{|R_{H,m}|+|R_{L,m}|}.
$

When the low portfolio is positive and the high portfolio negative, positive $A_1$ means short-side underperformance has the greater magnitude. The formula alone does not always compare absolute values if both legs have the same sign. $A_2$ lies between −1 and one when its denominator is nonzero, but the article does not state what to do in the zero-denominator case.

Compute the measures **each month**, then average across 259 months and test their time-series means. In particular, the reported mean $A_2$ is not the ratio computed from full-sample mean leg returns. This explains why the published normalized asymmetry cannot be reconstructed by dividing the displayed mean $A_1$ by the sum of displayed absolute mean returns. Table 2's caption specifies this order explicitly.

The paper uses time-series portfolio-return tests for Table 2. It does not provide all standard-error implementation details there. In later Fama–MacBeth tests it explicitly uses Newey–West adjustment, but does not report the lag length. These distinctions should be preserved rather than assigning the same HAC specification to every table.

## Main return findings

Table 2 supplies the following monthly gross characteristic-adjusted results. Return and absolute-asymmetry entries are basis points per month; normalized asymmetry is unitless. Parentheses contain reported $t$ statistics.

| Statistic | Full sample | NYSE | NASDAQ |
|---|---:|---:|---:|
| Low-accrual return | 8 (0.46) | 21 (1.68) | 3 (0.16) |
| High-accrual return | −50 (−6.37) | −22 (−2.50) | −53 (−5.79) |
| Low minus high | 58 (3.44) | 43 (2.72) | 56 (3.04) |
| Absolute asymmetry $A_1$ | 42 (2.11) | 1 (0.04) | 50 (2.30) |
| Relative asymmetry $A_2$ | 0.228 (4.68) | 0.028 (0.55) | 0.194 (3.97) |

The full-sample spread can exceed both exchange-specific spreads because pooled deciles differ in composition from deciles formed separately within exchanges. It is not the weighted average of the two separate long–short strategies. The average stock count per month is 4,001 overall, 1,303 on NYSE, and 2,698 on NASDAQ.

The anomaly is concentrated on the short side in NASDAQ: the low-accrual mean is essentially zero, while the high-accrual portfolio underperforms. NYSE has much more symmetric extreme-decile returns. This does not identify the exchange's trading mechanism as the cause. NASDAQ firms are smaller, more volatile, less liquid, and less institutionally owned; the article explicitly discusses selection into venues. Historical short-sale rules could even make shorting institutionally easier on NASDAQ conditional on other attributes.

The introduction cites 80 versus 25 basis points for short-side exchange comparisons, while the main Table 2 and results discussion give 53 versus 22. This note uses the actual main-table estimates for the stated full sample. The article also contains an apparent sign error saying illiquidity is negatively associated with asymmetry even as its displayed coefficient is positive. These inconsistencies should not propagate into a replication.

The returns are not borrow-fee-adjusted trading profits. The short-leg signal that looks most attractive may be the least borrowable. There is no portfolio-level cost, turnover, locate, recall, margin, or capacity simulation. A monthly abnormal spread cannot be multiplied into a claim of an implementable net alpha without those inputs.

## Institutional ownership and controls

Institutional ownership $IO$ is institution-held shares from 13F divided by CRSP shares, adjusted for corporate events using cumulative adjustment factors. The most recent quarter-end holding is matched to the firm-month; depending on the month, it is dated the same month or one or two months earlier. This is a holdings-date convention, not an explicit lag for public 13F filing availability. For an executable signal based on published holdings, that distinction would require a separate point-in-time treatment.

The firm-level residual ownership measure follows Nagel: clip ownership below 0.0001 or above 0.9999, calculate $\log[IO/(1-IO)]$, regress it quarterly on log size and squared log size, and retain residuals. This measure is distinct from the pair-level residual construction in the asymmetry table, whose caption describes residualizing log average pair ownership on pair-level size and squared size.

Other controls are long-term plus current debt divided by assets; a negative-net-income indicator; market-model residual standard deviation from daily returns over a one-year window ending one month before the position month; Amihud illiquidity over the same window; size one month before the position report; fiscal-year-end book equity divided by market equity; past momentum; analyst count at fiscal year end; and an NYSE indicator in the position regressions. Table 7 defines transformed controls as $\log(1+Size)$, $\log(1+Illiquidity)$, and $\log(1+AF)$.

The logarithm of ownership is described simply as a log transformation. The handling of zero ownership for that variable is not explicit, unlike the clipped-logit residual measure. The table coefficients are unusually sensitive to this transformation's exact scale, so a replication should verify the original specification or report the unresolved zero/offset convention. Do not silently choose $\log(1+IO)$ and present it as documented.

Descriptively, mean and median short interest are 2.20% and 0.52%. Mean institutional ownership is 54% for NYSE versus 29% for NASDAQ; median market capitalization is 951 versus 69 million dollars. These differences motivate controls and caution against treating venue comparisons as natural experiments.

## Pair-level tests of return asymmetry

Each month, separately rank high- and low-accrual-decile firms by institutional ownership. Pair firms at corresponding relative ownership ranks, one from each extreme decile. Measure asymmetry from the pair's abnormal returns; average firm characteristics within the pair for regressors. Table 3 uses 102,552 pair observations. Its caption does not fully describe tie handling or how unmatched counts are treated when control availability differs.

The three ownership specifications use log average pair ownership, an indicator that average ownership is below 5%, and residual pair ownership after size adjustment. Controls include liquidity, leverage, loss status, residual volatility, analyst following, size, and book-to-market. Cross-sectional coefficients are averaged over months using a Fama–MacBeth procedure with Newey–West standard errors.

For absolute asymmetry, the ownership coefficients are −0.0641 ($t=-4.72$), +0.0094 on low ownership ($t=2.73$), and −0.0600 on residual ownership ($t=-4.61$). The low-ownership coefficient corresponds, under the monthly interpretation in the results text, to 94 additional basis points of monthly asymmetry; the authors quote 11.28% as a simple twelve-times annualization, not a compounded portfolio return.

There is a source ambiguity: the surrounding text defines monthly pair returns and interprets the coefficient per month, while Table 3's caption says “cumulative annual abnormal return.” An exact reproduction must resolve that discrepancy. The monthly interpretation is consistent with the stated 259-month Fama–MacBeth procedure, but the note does not invent an unreported annual compounding rule.

Log illiquidity has coefficient +0.0032 ($t=2.01$) in the first absolute-asymmetry model, consistent with worse liquidity accompanying a stronger residual short-side anomaly. Relative-asymmetry ownership coefficients are −0.2649, +0.0336, and −0.2640 with $t$ statistics −5.55, 3.85, and −5.54. Illiquidity is insignificant for the relative measure. Thus the ownership result is more consistent across asymmetry definitions than the liquidity result. Low adjusted explanatory power, about 2%, also indicates that the regressions are not comprehensive models of pair returns.

## Short-interest levels, extreme ranks, and changes

Table 4 averages annual decile means over 22 years. High versus low accrual decile short interest is 2.75% versus 2.12% overall, a 0.63-percentage-point difference ($t=6.21$). NASDAQ has 2.48% versus 1.82%, a 0.66-point difference ($t=6.38$). NYSE has 3.59% versus 3.19%, a 0.40-point difference ($t=1.59$), which is not conventionally significant in a two-sided 5% test. The authors discuss its approximately 5.6% one-sided significance. The nearby text contains inconsistent low-decile numbers; the table controls the comparison.

A large fraction of the increase is concentrated between deciles nine and ten, rather than a smooth monotonic pattern over all accrual ranks. Fixed costs of identifying and establishing positions provide one interpretation: the most overvalued firms offer enough expected benefit to justify those costs. That interpretation motivates the high-accrual indicator in later regressions.

Accrual dispersion is greater on NASDAQ: extreme-decile accrual spread is 0.67 versus 0.31 on NYSE. Consequently a larger short-interest spread does not imply greater sensitivity per unit of accrual. The short-interest-spread/accrual-spread ratios are 0.99 for NASDAQ and 1.29 for NYSE in Table 4; the corresponding return ratios are 0.84 and 1.39. These ratios use displayed portfolio contrasts, not causal marginal derivatives.

Table 5 compares high-accrual firms with all other accrual deciles within ownership extremes. In the highest ownership decile, short interest is 8.490% versus 5.065%, a 3.425-point difference. In the lowest ownership decile, the printed values are 0.492% versus 0.453%, a positive 0.039-point difference. The difference in differences is 3.386 points. The table marks the small low-ownership difference significant, whereas the preceding prose calls it negative and insignificant. This is a material text/table conflict; the large high-ownership contrast and difference in differences are the clearer evidence.

Annual position changes help remove time-invariant firm characteristics. Among 33,073 upward-rank-transition observations, entering the top accrual decile is associated with a mean short-interest increase of 0.510 percentage points, versus 0.245 for upward moves that remain within deciles one through nine. The difference is 0.265 points ($t=4.70$, Satterthwaite unequal-variance comparison).

In the highest ownership decile, these changes are 2.262 versus 0.953 points, a 1.309-point difference ($t=3.50$). In the lowest ownership decile, they are 0.010 versus −0.007, a 0.017-point insignificant difference. The text again prints a conflicting sign for the 0.010 entry; Table 6 is used here. Conditioning on ownership sharpens the pattern, but changes in other firm attributes can still accompany the accrual-rank transition.

## Timing and multivariate evidence

Figure 1 plots 5,044 firm-years entering the highest accrual decile, with large position jumps among high-ownership firms and nearly flat low-ownership paths. Figure 2 uses 4,671 such observations with a fourth-quarter earnings-announcement date. Short interest rises around the announcement month and peaks around month +5. The mean and median delay from fiscal year end to that announcement are 2.33 and two months.

This timing is consistent with trading after accounting news and less consistent with the specific story in which an earlier peak in short selling induces firms to raise accruals defensively. It does not rule out anticipation, other private information, or all forms of reverse causality. The monthly graph averages positions across events and cannot date each investor's information acquisition or trade initiation precisely.

Table 7 estimates short-interest levels using a highest-accrual-decile dummy, controls, year effects, and ownership interactions. Panel A clusters standard errors by firm and month. The base high-accrual coefficient is 0.9598 percentage points ($t=10.18$), substantial relative to the sample mean 2.20%. With the log-ownership interaction, the interaction coefficient is +3.1036 ($t=6.15$). With the low-ownership indicator, the high-accrual main effect is 1.0992 and the interaction −1.0647, implying a much smaller incremental association in the low-ownership group. The low-residual-ownership interaction is −0.6257 ($t=-4.81$). The regression sample is 90,567 firm-years.

Panel B's annual cross-sectional Fama–MacBeth estimates with Newey–West adjustment support the same interaction signs. The article's inference methods therefore explicitly address dependence more carefully than a pooled independent-observation $t$ test. Nevertheless, the exact HAC lag and all implementation choices are not reported. Omitting stocks priced below five dollars reportedly leaves conclusions intact, but the corresponding estimates are not printed.

Table 8 regresses annual changes in short interest on changes in the high-accrual indicator and controls, without ownership interactions. The high-accrual-change coefficient is 0.1406 percentage points ($t=2.51$), based on 78,330 observations with firm/month clustered inference. This is a separate conditional estimate from the univariate 0.510 increase upon entry. Differencing removes fixed components, not time-varying omitted variables. The authors omit interaction changes because differencing a product retains level terms and would not serve the same pure-changes design.

## Evolution, limitations, and replication priorities

Figure 3 compares four five-year windows from 1990–94 to 2005–09. Absolute high-accrual underperformance declines from roughly 78 to 15 basis points per month; high-accrual short interest rises from 1.36% to 5.26%; institutional ownership rises from 18% to 49%; and top-decile accruals decline from around 0.20 to 0.12. The authors suggest learning, more lending supply, growing hedge-fund activity, and reduced incentives to raise accruals as possible contributors. The trends do not isolate their separate causal effects.

A reproduction should first reconcile accounting and position dates, verify date-matched shares, implement the monthly versus annual sorts separately, recreate the 125 equal-weight benchmarks, and compute monthly normalized asymmetry before averaging. It should retain the table/prose discrepancies rather than choose convenient versions silently. Point-in-time ownership availability, the pair-return horizon, ownership log transformation, delisting details, and HAC lags are the main unresolved implementation inputs.

The strongest inference is that short sellers do respond to the accrual signal and do so more where the ownership proxy suggests borrowing is easier. Persistent downside asymmetry alongside those responses is consistent with constrained correction rather than simple neglect of public accounting information. Institutional ownership's multiple economic roles, benchmark limitations, and the absence of directly observed lending terms prevent a fully isolated causal interpretation. For implementation, the lesson is to evaluate expected alpha together with borrow availability and the durability of that availability; the paper does not show that the gross anomaly survives those costs in a deployable portfolio.
