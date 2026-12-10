# The Intramonth Momentum Cycle

Daniel Nathan, Matti Suominen, and Joni Tasa. Working paper, **March 31, 2026 version in the library**, SSRN 6426026. The source basename contains 2025, but its title page dates the actual document to 2026.

Source: [AbnormalReturnsMomentum_Nathan_2025.pdf](<../../Finance/AbnormalReturnsMomentum_Nathan_2025.pdf>). All 59 pages, including its embedded appendix, tables, and figures, were read. Supplement: the authors' [Internet Appendix](https://danielrnathan.com/assets/pdf/The_Intramonth_Momentum_Cycle_Appendix.pdf), retrieved November 15, 2026; all 90 pages were read. The downloaded supplement is a **substantially later revision**, with different table numbering, some changed samples, and additional analyses. Main-paper numbers below refer to the local March draft unless explicitly identified as later-appendix results. The supplement is preserved with this batch's inspection records. It must not be treated as an exact contemporaneous appendix to the March PDF.

## Why this matters

A momentum strategy can have very different expected returns and tail risks at different positions in the trading month. The paper asks whether the winner-minus-loser premium is concentrated around predictable cash-management needs rather than arriving smoothly as information diffuses. Its central empirical innovation is to locate a six-day pre-month-end return concentration, identify the loser leg as the main contributor, connect it to selling and fund-flow pressure, and test a settlement-boundary timing prediction.

For replication, the distinction between a calendar pattern and a causal contribution is essential. A high return in six days is not automatically the return caused by cash demand. The later appendix explicitly recognizes that calendar means alone do not identify the counterfactual return absent selling. Likewise, profitable historical timing does not establish a net implementable strategy after shorting, transaction costs, financing, and calendar-specific execution impact.

The March draft sometimes presents the evidence as resolving momentum's origin and excluding behavioral or risk explanations. The estimates support a meaningful liquidity-related component, but that stronger exclusivity claim is not identified. Selling choices can themselves reflect behavior or information; required returns can vary across the calendar; and the post-settlement sample contains only 19 months. The later supplement materially qualifies the original broad claim that essentially the entire premium occurs in the window.

## Calendar, signal, and portfolio construction

Let $\tau_m$ be the last trading day of month $m$. The PreTOM window is the six trading days $[\tau_m-9,\tau_m-4]$, counting backward from that month-end. The March paper calls month-start the first three trading days after the previous month-end, $[\tau_{m-1}+1,\tau_{m-1}+3]$. Positive and negative indices refer to adjacent turns of the month, not calendar-day offsets. The later supplement uses four days for its crash-analysis month-start window; those results are not numerically interchangeable.

At the start of each holding month, assign stocks to momentum deciles using NYSE breakpoints and hold the decile labels fixed throughout the month. The intended 12–2 formation signal is

$
M_{i,m}=\prod_{s=m-12}^{m-2}(1+r_{i,s})-1,
$

which skips the immediately preceding month. Some March prose says “−12 through −1, skipping the most recent month”; the explicit international construction and later data appendix resolve that shorthand as −12 through −2 relative to the holding month. Do not include the skipped month merely because the shorthand endpoint says −1.

D1 is the bottom-decile loser portfolio and D10 the top-decile winner portfolio. Daily value weights use the previous day's market capitalization within each date–decile cell:

$
w_{i,d}^{(q)}=\frac{\operatorname{MCAP}_{i,d-1}}
{\sum_{j\in q(d)}\operatorname{MCAP}_{j,d-1}},\qquad
WML_d=R_{10,d}-R_{1,d}.
$

Fixed labels do not imply frozen market-value weights. The paper also reports equal-weighted versions. Winner and loser market-adjusted returns subtract the same daily market return; that subtraction cancels from WML.

The wealth illustration compounds $1+WML_d$ on window days and uses zero return on all other days. The complementary illustration does the reverse. Thus the full-sample product equals the product of the two disjoint-window wealth factors when all use precisely the same daily series. This is a conventional long–short return index with implicit capital and rebalancing conventions, not an audited cash-financed portfolio account. “Cash otherwise” means zero in the plotted construction, not an added Treasury-bill carry.

## US data and the reproducible panel

The March sample is 1980–2025, with 53,324,145 stock-days for the baseline regression. CRSP supplies daily stock returns, capitalization, momentum assignments, and quotes; Kenneth French's library supplies the market excess return and risk-free return. WRDS Intraday Indicators derived from TAQ supply seller- and buyer-initiated volume for 2003–2022. Morningstar daily fund flows matched to CRSP mutual-fund holdings cover 2010–2023 and approximately 30% of matched mutual-fund total net assets.

The later appendix IA.1 provides implementation details absent from the March text and confirms the same baseline stock-day count. It uses CRSP CIZ daily data downloaded in March 2026, starting December 29, 1978 to build the first valid 1980 momentum signals. Its security filters are ShareType `NS`, SecurityType `EQTY`, SecuritySubType `COM`, USIncFlg `Y`, IssuerType `ACOR` or `CORP`, PrimaryExch `N`, `A`, or `Q`, ConditionalType `RW`, and TradingStatusFlg `A`. These are CIZ fields; they should not be blindly replaced by unavailable legacy share-code variables.

Expand each security's observations onto the CRSP trading calendar between its first and last observed dates. A formation window is invalid if it contains a calendar-added empty row or a missing-return indication. The supplement permits an absent or `NA` DlyRetMissFlg and excludes flags `MV`, `NS`, `NT`, `RA`, `GP`, `MP`, `DG`, `DM`, and `DP`. Require valid momentum and nonmissing lagged capitalization. The resulting panel has 22,744 securities, January 2, 1980–December 31, 2025. Match French's NYSE prior-return breakpoints to the month immediately preceding the holding month.

The quote spread is

$
BAS_{i,d}=\frac{Ask_{i,d}-Bid_{i,d}}{(Ask_{i,d}+Bid_{i,d})/2}.
$

It is a fraction, not an already multiplied percentage. March Table 2 has 46,559,900 observations with usable spreads; the later supplement reports 46,560,017. Small count discrepancies are version differences, not a reason to alter the source's reported table counts. French's market series has its own universe screens and is not exactly a value-weighted index of this paper's eligible stocks.

The later TAQ merge is by PERMNO–date, with coverage September 10, 2003–October 27, 2022 and 17,861,276 usable stock-days. Trade direction uses Lee–Ready. The March paper calls TAQ on-exchange coverage only, but does not fully specify venue inclusion in the delivered WRDS indicators; treat that coverage assertion as a source statement requiring dataset verification, not as a guaranteed description of all consolidated TAQ records.

The later appendix retains extreme reported daily returns in baseline results. Of 3,771 observations with absolute return above 100%, 2,678 are losers. They have very little value weight but full equal weight, helping explain why weighting matters. Winsorizing at 0.1/99.9 percentiles or dropping stock-months with such observations leaves the later value-weighted loser-window coefficient near −7 bps/day. This is a robustness check; it does not make questionable corporate-action returns economically meaningful.

## Baseline panel model and numerical estimates

The main regression is

$
r_{i,d}-r_{f,d}=\alpha_i+\delta_d+\beta_1L_{i,d}
+\beta_2L_{i,d}P_d+\varepsilon_{i,d},
$

where $L$ indicates D1 and $P$ indicates PreTOM. Firm effects absorb fixed stock characteristics, date effects absorb common daily shocks, and the standalone window dummy is collinear with date effects. Standard errors are two-way clustered by stock and date. Value-weighted regressions use lagged capitalization normalized within decile–date cells. The loser coefficient is relative to the comparison stocks after fixed effects; it is not the unconditional loser portfolio's mean return.

March Table 1 gives $\beta_2=-7.151$ bps/day, standard error 2.322, in the value-weighted regression. Its equal-weighted counterpart is −2.550, standard error 1.376. Six times the value-weighted estimate is approximately −42.9 bps per month, an additive approximation to the differential during six days, not an exactly compounded return or a causal estimate of all monthly momentum profits. Appendix Table A4's winner-window estimate is +1.55, standard error 2.03, and is not significant.

At the portfolio level, March Figure 2 reports loser-minus-market returns around −9.5 bps/day in PreTOM, t=−4.44, versus −2.2 outside it, t=−1.45. Those are levels; the panel interaction is a conditional window difference. The wealth path grows an initial \$1 to about \$18.8 in the window and \$2.4 outside it. The text reports full WML wealth \$45.06, while Figure 1 labels it \$44.5. The difference is unresolved in the PDF. The near identity between the products is a useful replication check, but compounded wealth factors should not be added or treated as arithmetic shares of the premium.

Table 3 splits at July 2002. The value-weighted interaction is −5.762, standard error 2.497, in the first half and −8.503, standard error 3.858, in the second. Significance in both periods supports persistence. The difference between the two coefficients is not itself tested, so their point estimates alone do not establish a statistically significant strengthening.

## Liquidity and direct selling evidence

March Table 2 adds loser–spread and loser–window–spread interactions. The latter is +30.411, standard error 11.842, equal weighted and +58.771, standard error 25.117, value weighted. The corresponding zero-spread window coefficients are −5.118 and −8.836 bps/day. A positive spread interaction means the negative window effect becomes less negative at wider quoted spreads.

Units matter. If BAS is 0.01, a one-percentage-point spread change contributes only $30.411\times0.01=0.304$ bps/day in the equal-weighted specification. Calling 30.4 a 30.4-bps effect of a one-percentage-point spread change would exaggerate the economic magnitude one hundredfold. Current-day spreads can also respond to trading pressure; this is an association rather than an exogenous liquidity treatment. The later appendix IA.22 uses prior-month spreads, requiring at least ten valid prior-month quote days, and confirms the equal-weighted pattern, while its value-weighted interaction is less precise.

Define net selling pressure and sell share as

$
NSP_{i,d}=\frac{V^{sell}_{i,d}-V^{buy}_{i,d}}{V^{total}_{i,d}},\qquad
SS_{i,d}=\frac{V^{sell}_{i,d}}{V^{total}_{i,d}}.
$

March Table 6 repeats the fixed-effect design with these outcomes. Loser × PreTOM is +0.0020, standard error 0.0008, for net selling pressure and +0.0010, standard error 0.0004, for sell share. These are 0.2 and 0.1 percentage points of volume, respectively. The loser main effect on net selling is 0.0122, making the increment about 16% of that coefficient.

TAQ trade direction does not identify beneficial owners or prove that the seller is an institution meeting a payment obligation. Classification error can attenuate an imbalance under suitable assumptions, but systematic classification error or sample selection need not do so. The paper's lower-bound interpretation is conditional on that measurement-error story.

## Fund-flow pressure and why losers may be selected

The March flow calculation allocates each fund's daily dollar flow proportionally to its prior-quarter stock holdings and normalizes the resulting stock demand by previous-day capitalization. In notation,

$
FP_{i,d}=\frac{\sum_f Flow_{f,d}\,a_{f,i,q-1}}
{\operatorname{MCAP}_{i,d-1}},
$

where $a$ is the prior-quarter fund allocation fraction. It is predicted pro-rata demand, not observed execution. Figure 6 sums flow pressure over PreTOM and multiplies by 100,000. Its loser value −9.9 therefore corresponds to about −0.99 bps of capitalization over the window, while +0.5 for winners is about +0.05 bps. These are not daily stock returns or percentages of trading volume.

That figure restricts to the largest capitalization tercile, determined at the previous year's final November trading day, positive daily volume, price above \$1, and US incorporation. Its sample is consequently narrower than the 53-million-observation stock panel. The mechanism evidence depends on matching roughly 30% of fund assets, so full-industry representativeness is not established.

Three channels could select losers for liquidation. They may pay little dividend cash, carry harvestable tax losses, or be salient disappointing positions. March Table 8 shows 88.4% of loser stock-months are nonpayers versus 72.0% for winners. Among quarterly payers, the reported loser-window effects are −6.28 bps/day in the recent-payment month, t=−1.32, −10.56 one month later, t=−1.98, and −7.74 in the third month, t=−1.57. This pattern is compatible with a cash buffer but does not directly measure investor cash balances or establish a significant difference between every pair.

Table 8's payment-month description is inconsistent: the text means the payment month or a payment expected before month-end, while the caption also mentions the immediately following month, overlapping its “one month after” category. Panel C alternately describes D1/D10 quarterly payers and all quarterly payers. Exact payment-cycle coding and the 6.2-million-observation TAQ sample cannot be uniquely reconstructed from that table alone.

The freshness test standardizes the recent three-month return within D1 each month and reverses its sign, so larger values mean more recent losses. Fresh losers have a PreTOM effect −3.30 bps/day versus +1.24 for stale losers, with equality rejected at p=0.008. The continuous coefficient is −1.77 per standard deviation after spread controls, t=−2.38. Their average long-horizon formation returns, −56.3% and −45.2%, are not literally identical, so the freshness comparison does not completely hold formation-loss magnitude constant.

December is offered as tax-timing evidence. The reported PreTOM loser excess return is near zero in December, while Appendix Figure A4's market-adjusted December loser return remains negative. The benchmark distinction matters: the graph does not show a universal disappearance of relative underperformance. The December freshness interaction is +3.77, p=0.107; an insignificant total December effect does not prove a statistically significant disappearance relative to other months. The tax-displacement and behavioral-salience explanations remain interpretations.

## Settlement experiment: specification and uncertainty

The mechanism predicts a later last selling day when the settlement cycle shortens. The March draft emphasizes the May 28, 2024 US move from T+2 to T+1 and the removal, in its account, of a mismatch with fund-redemption cash timing. This is a market-infrastructure experiment, not a randomized assignment of individual funds. Identification requires that no other contemporaneous change differentially affects loser returns at the compared calendar positions.

Its portfolio regression uses loser-minus-market return $y_d$, indicators $D_{-4}$ and $D_{-3}$, a post-reform indicator $Z$, and early-month controls:

$
y_d=\alpha+\beta_1D_{-4,d}+\beta_2D_{-3,d}+\beta_3Z_d
+\beta_4D_{-4,d}Z_d+\beta_5D_{-3,d}Z_d+\epsilon_d.
$

The predicted signs are $\beta_4>0$, $\beta_5<0$, and a positive boundary contrast $\beta_4-\beta_5$. With the pre-period restricted to the September 2017–May 2024 T+2 era, March Table 7 gives +65.65 bps/day, standard error 32.12, on the old boundary; −18.24, standard error 31.74, on the later day; and +83.89, standard error 37.79, for their difference. Only the first coefficient and the contrast are individually significant at 5%. With the full historical baseline the contrast is +84.72, standard error 30.24.

The stock-level triple difference interacts loser status with each day and post status, uses firm and date effects and value weights, and clusters by date. March Table 7C reports +161.45 and −43.51 bps/day for the two interactions, and +204.96, standard error 80.58, for their contrast, on 4,915,026 observations. The full lower-order interaction structure is not printed; it is needed to replicate a saturated triple difference. Date effects absorb common day and post indicators, but loser interactions with those terms generally remain necessary.

The March PDF inconsistently names the control group. Section 3 says T−2, Section 5 and the table heading say early-month days +5 through +8, while the table note combines both descriptions. Its 1,656 full-sample observations equal three times 552 months, consistent with some aggregation rather than six separate daily rows per month. The PDF does not supply the exact control aggregation. Table A2 also uses a different two-day design, so its +69.45 real contrast should not be presented as identical to Table 7's +84.72. Its placebo coefficients +6.63, −0.39, and −1.89 are statistically insignificant; they are not exactly zero as the prose suggests.

The later appendix IA.3 supplies a clearer paired-month construction: form each month's T−4 minus T−3 return and regress that spread on post status, excluding May 2024 and starting post status in June. It has 532 pre and 19 post months and reports +85.93, t=2.55 with heteroskedasticity-robust inference. A common early-month control cancels from this boundary contrast. This resolves how to estimate the relative shift cleanly, but does not retroactively establish the March table's exact cell construction.

The later event study uses May-anchored twelve-month bins, reference May 2023–April 2024, a deep-pre bin before May 2016, and month-clustered errors. The joint pre-bin test gives p=0.64. Post-bin estimates are about +121.3 and +111.1 bps, but the second is imprecise, p=0.11. None of 305 historical pseudo-reforms with a nineteen-month post period has as extreme a point estimate; their shorter and unequal pre-periods make this an empirical calibration, not an exact randomization p-value.

The later appendix also revises the 2017 comparison to the then-relevant T−5/T−4 boundary, finding +13.08 bps and p=0.604, and adds Europe's October 2014 T+3-to-T+2 event. The pooled thirteen-market loser contrast is +17.65, standard error 8.82, p=0.046 with country and month effects and month clustering. Two-way country/month inference gives p=0.067. These are corroborating but modestly precise later results, not the March draft's original null-placebo specification. No design here proves that liquidity demand explains the whole level of momentum returns.

## Tail risk, reversals, and a more careful contribution estimate

The March crash threshold is daily VW WML below −200 bps. It compares PreTOM with non-month-start days and month-start with non-PreTOM days, so denominators differ. It reports PreTOM's 30.9% crash share against 33.3% calendar share, z=−1.27, p=0.20. That does not establish absence of tail risk; it says this particular share is not unusually high under the test.

The draft's COVID arithmetic is internally inconsistent: the introduction assigns −9,515 bps to month-start, while the body assigns −6,090 to month-start and describes it as 64% of the total loss. These are cumulative basis-point descriptions and should not be converted into a reliable compounded drawdown without the underlying daily series. Table 4's post-window loser interaction, +3.356 with standard error 2.708, is also not significant. A positive average rebound need not recover the same selling-induced losses.

The later supplement changes crash month-start to four days and uses a more explicit denominator. At −200 bps it reports 35.3% of crashes versus 26.7% of eligible days, z=4.68, and a whole-month bootstrap t=4.20 based on 5,000 resamples. Resampling months preserves within-month clustering but not multi-month episode dependence. Its one-sided trimming raises PreTOM mean WML from 10.2 to 17.2 bps/day after removing the worst 1%; this cannot by itself rule out dependence on extreme positive days. Two-sided and episode-exclusion checks address a different question.

More importantly, later appendix IA.2 explains that calendar-window means do not point-identify the causal return attributable to selling. Write window return as its ordinary calendar component plus pressure $p_m$, and later returns as their own ordinary components minus fractions of that pressure. Three observed calendar means cannot identify all ordinary components, mean pressure, and reversal fractions. Choosing a different ordinary-day benchmark does not eliminate that underidentification.

Its revised accounting reports 96.7 bps of full-month WML, 60.9 in the six window days and 35.8 in fifteen remaining days: a **63% raw share**, not essentially all. Relative to the remaining-days daily rate, abnormal window WML is 46.6 bps/month, or 48% of the full-month premium. Month-bootstrap intervals are wide: 33%–150% for the raw share and 7%–170% for the abnormal share. Since 2002 the rest-of-month estimate is negative, but full-month mean WML is statistically indistinguishable from zero; the appendix appropriately declines to report a stable percentage share for that subperiod.

The later within-cohort recovery design relates both window and subsequent returns to the same incremental selling signal, controlling for predetermined characteristics and monthly loser-cohort effects. Full recovery is a linear restriction $\beta_{TOM}+\beta_{PreTOM}=0$, tested with their covariance retained. Its cap-weighted estimates are −131.6 bps for the window and +8.7 for the following seven days per within-cohort standard deviation of selling. Full recovery is rejected, and the 95% recovery-share interval is −11% to +24%. This is an association between differential selling and relative returns, not a structural recovery rate absent exogeneity of the selling signal. The supplement explicitly acknowledges continued selling, measurement error, and shared-price microstructure problems in alternative return-on-return regressions.

## International evidence, sensitivity, and implementation limits

March Table 10 uses 19 developed markets, excluding Japan and Canada, mostly 1990–2025. Within-country deciles use above-median-size stocks to set breakpoints, with regional pooling for thin markets. It reports loser PreTOM-minus-rest returns −4.47 bps/day, t=−4.60, winners +0.74, t=0.78, and WML +5.25, t=4.27, clustering pooled errors by country-month. Its introduction's −4.2 differs from the table. The statement that Japan shows no effect is not established by that table because Japan is excluded.

The later appendix IA.6 changes the international implementation: retain one primary issue per issuer, assign country by trading venue, convert prices to dollars before constructing split- and dividend-adjusted returns, require common stocks, positive capitalization, returns in [−0.99,10], at least fifteen trading days per signal month, and all eleven formation months. It uses own-country panel market benchmarks, not French regional benchmarks, and country-month portfolios weighted by prior month-end capitalization. Small European and Asia-Pacific breakpoint groups are pooled, with at least twenty above-median stocks required. The panel runs 1991–February 2026, with Hong Kong and Switzerland from 1993; incomplete final months are dropped.

Under that revised construction and month clustering across countries, pooled loser difference is −3.18 bps/day, t=−2.24, versus +2.09 for winners, t=1.56. Countries differ substantially. These revised estimates support a loser-related calendar effect while showing that its size and precision depend on benchmark construction and cross-market dependence assumptions. They should not be combined with March's country-month-clustered t-statistics.

March's claim that the six-day trough is unique is too strong. The later window-sensitivity table shows several neighboring six-day blocks earning roughly 9–11 bps/day; [T−8,T−3] has higher full-sample mean than the designated window. An 1980–2000 training search selects a different six-day block that has a weaker 2001–2025 contrast, t=1.09, whereas the paper window has t=2.02 in that later sample. This supplies useful sensitivity evidence but does not remove all calendar-window selection risk.

The March paper claims robustness across holding periods and net of transaction costs but leaves an unresolved “Table ??” reference. The retrieved later appendix no longer contains the promised transaction-cost decomposition. Therefore neither a reproducible cost schedule nor a verified net Sharpe ratio follows from the inspected sources. A live implementation needs explicit signal availability, entry/exit prices, spreads, commissions, short availability and borrow fees, financing, turnover from both calendar entry/exit and monthly reconstitution, corporate-action handling, and capacity assumptions. The paper does not provide all of these inputs.

The strongest practical conclusion is to decompose factor returns and execution demand by calendar position, then test whether a mechanically predicted timing change appears under an external infrastructure event. The fixed March window also appears much weaker in the nineteen months after T+1, reinforcing the danger of treating a historical calendar rule as permanent. The evidence supports market plumbing as a substantial contributor to momentum; it leaves the exact causal share, net tradability, and exclusivity relative to other explanations unresolved.
