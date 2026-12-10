# Speed and crowding – take 2: What a difference a day makes

Joseph J. Mezrich and Yasushi Ishikawa, Nomura Securities International, Global Quantitative Research, November 2, 2009. Source: [SpeedandCrowding2_Nomura.pdf](<../../Finance/SpeedandCrowding2_Nomura.pdf>), eight pages. All pages were read, including the factor-definition appendix and disclosures. Pages 3, 4, and 6 were inspected visually. This is a historical practitioner diagnostic, not evidence about current market conditions or a fully specified costed strategy.

## Why this matters

Rebalancing the same broad factor strategy one or two trading days earlier can change both its selected factors and the returns it earns. A backtest using a single month-end convention can therefore conceal an economically important timing dependency. The report measures this dependency rather than assuming that an apparent deterioration in factor performance must eventually mean-revert.

The contribution is a daily-frequency comparison of five rebalance calendars and an event-time view of subsequent factor returns. It extends a separate October 12, 2009 weekly-data report. The authors interpret an advantage to early trading as evidence consistent with crowding and a penalty to late trading as evidence consistent with fast alpha decay. These are proposed interpretations of return patterns. The study does not directly measure crowded holdings, trading flows, or the causal effect of competition.

## Underlying factor panel

The stock universe is Russell 1000. Sources are Nomura, Compustat, I/B/E/S, IDC, and Russell. The strategy ranks 22 factor return series, not 1,000 individual stocks directly. Its factor-momentum selection is therefore one layer above security-level signal construction. A reproduction needs both the factor-return engine and the factor-selection rule; the appendix supplies characteristic definitions but leaves important details of the former unspecified.

The full set is:

| Characteristic | Definition in the appendix and stated direction |
|---|---|
| One-month price momentum | Local-currency stock return minus local-currency country capitalization-weighted return; low minus high |
| One-year price momentum | Twelve-month stock return minus one-month stock return |
| One-year dividend growth | One-year dividends-per-share growth |
| Five-year EPS growth | Five-year earnings-per-share growth |
| Predicted long-term growth | I/B/E/S mean long-term growth estimate |
| Up-to-down revisions | FY1 up estimates minus down estimates, divided by FY1 estimates |
| Book/price | Book value divided by total market capitalization |
| Dividend yield | Total dividends divided by total market capitalization |
| Earnings/price | Net income divided by total market capitalization |
| EBITDA/enterprise value | EBITDA divided by market capitalization plus long- and current-term debt, preferred stock, and minority interest, minus cash and equivalents |
| PEG | Earnings/price multiplied by I/B/E/S median long-term growth; low minus high |
| Predicted earnings/price | Fiscal-year-weighted combination of FY1, FY2, FY3 median estimates divided by price |
| Accruals | Total net operating accruals divided by total assets; low minus high |
| Debt/equity | Total debt divided by common equity; low minus high |
| Beta | Sixty-month beta to the regional index, Russell 1000 for the U.S. |
| Default risk | Merton-type default probability; safe minus risky |
| Estimate dispersion | Standard deviation divided by mean of FY1 earnings estimates; high minus low |
| Return on equity | Income before preferred dividends minus preferred-dividend requirement, divided by average common equity |
| Market capitalization | Market value in USD; small minus large |
| Capital expenditure/sales | Capital expenditures divided by net sales; low minus high |
| Analyst coverage | FY estimate count divided by log market capitalization in USD; low minus high |
| Share buyback | Twelve-month change in shares outstanding |

Do not infer unstated long-short orientation for every row from its category. For example, the buyback row gives share-count change without an explicit sign. The debt/equity row is confusingly placed under an ROE category; the formula and the separate profitability ROE row distinguish the actual characteristics. The one-year momentum definition is a difference of reported returns, not an explicitly specified compounded month-2-through-month-12 formula.

The source does not give security-sort breakpoints, cross-sectional weighting, normalization to common risk, long/short capital conventions, sector neutrality, factor-return regression choices, point-in-time constituent handling, accounting publication lags, earnings-estimate vintages, missing-data rules, or delisting treatment. Consequently, the appendix identifies the economic inputs but cannot reproduce every underlying daily factor payoff exactly. Filling these gaps with a modern vendor factor library would constitute a new implementation.

## Selection and calendar experiment

At each rebalance date, compute each factor's average daily return over the preceding 21 trading days. Rank the 22 factors, select the top three, and hold an equally averaged exposure to those factor returns until the next rebalance. The prose describes average returns; it does not specify that ranking uses a compounded 21-day return. For a literal reconstruction use the trailing arithmetic mean and label any alternative.

With factor daily returns $f_{j,t}$, define a reconstructive version of the stated rule as

$
m_{j,b}=\frac1{21}\sum_{s=b-20}^{b}f_{j,s},\qquad
A_b=\operatorname{Top3}_{j\in\{1,\ldots,22\}}m_{j,b},\qquad
r_{t+1}=\frac13\sum_{j\in A_b}f_{j,t+1}.
$

Here $b$ is the signal cutoff and the portfolio starts earning subsequent returns. The exact relationship between closing-price signal formation and same-close execution is not specified in the report, so this equation expresses a feasible next-return convention rather than asserting an identified execution timestamp. A same-day signal and same-day return would introduce look-ahead.

Run five calendars: two business days before month-end, one day before, month-end, one day after, and two days after. Recompute the trailing ranking at each calendar's own rebalance date. Holding intervals average about 21 trading days, but they are not forced to exactly 21 because calendar months differ. The 21-day formation window and calendar-driven holding interval are distinct inputs.

For each shifted strategy, compare its cumulative return with the month-end strategy. Exhibit 1 covers February 27, 1987–October 30, 2009. The report calls the result a spread of cumulative daily returns; it does not provide a precise recursion distinguishing summed daily differences, differences of separately compounded wealth, or other normalization. Those quantities can diverge materially across a long sample. The chart should therefore not be reverse-engineered into an exact CAGR without original data and code.

Moving the rebalance date changes two things: which trailing observations determine the top-three selection and when the selected factors are held. Thus the experiment does not isolate execution timing holding signals fixed. A decomposition into frozen-signal execution shifts and refreshed-signal selection shifts would be a useful extension, but is not performed here.

## Reported timing patterns

Exhibit 1 shows relatively small calendar differences before the technology bubble. Around April 1999, earlier rebalancing begins to outperform month-end, while delayed rebalancing underperforms. During 2003 through mid-2007 the early advantage declines, but the penalty to delayed rebalancing persists. After summer 2007 the early advantage reappears; after the financial crisis intensifies, the two-day-late line falls especially sharply.

Approximate chart endpoints in October 2009 are plus 75 percentage points for two days early, plus 25 for one day early, minus 95 for one day late, and minus 185 for two days late, relative to the cumulative month-end measure. These are visual readings, not published table estimates. The source supplies neither endpoint precision nor uncertainty bands. They must not be reported as exact annual returns, annual alphas, or independent causal estimates of crowding cost.

The authors' interpretation separates two phenomena. If early trading earns more than month-end trading, avoiding concentrated month-end activity may help. If late trading loses even when early trading has no advantage, the usable return may decay quickly irrespective of concentrated month-end flows. That separation is suggestive because the early and late lines need not move symmetrically. However, factor exposures and selections also change with the calendar, and different data-release dates can produce the same pattern.

The report labels 2003–mid-2007 a favorable period for factor investing, when moving with other quantitative investors may even have helped. It does not estimate a structural model explaining why this happens. The reversal of the early-calendar advantage is itself evidence against assuming a stationary benefit from permanently trading two days earlier.

## Event-time return profile

Exhibit 2 keeps the month-end rebalance convention and examines average daily factor-momentum returns around it, from business day minus three through day twenty. It divides the sample into four regimes: January 1987–March 1999, April 1999–January 2003, February 2003–October 2008, and November 2008–October 2009. The prose on page 5 incorrectly writes February 2008 for the third regime and a sidebar elsewhere gives March 1993 instead of March 1999. The chart labels resolve the intended intervals. The event-time exhibit's caption begins February 2, 1987, which also differs from Exhibit 1's February 27 starting date.

Bars are annualized daily mean returns. They are not cumulative event-window profits. The red line is Tukey's 3R smoother: repeatedly apply a running median of length three until convergence. An implementation must specify endpoint treatment and convergence behavior; these are not supplied. Median smoothing changes a visual trend without supplying a confidence interval or a formal estimate of a decay parameter.

The early regime has a relatively slow decay after month-end. During the technology-bubble regime, returns immediately before month-end are negative and returns rebound later; the authors view this as consistent with crowding. In the last regime, positive returns are concentrated much more tightly near the turn of the month and decay quickly. Its vertical scale extends to hundreds of percent annualized, unlike the earlier panels. This scale magnifies small daily returns by annualization and reflects a short, volatile subsample; it is not a claim of earning several hundred percent over a full year.

For scale, an annualized arithmetic daily mean of 400% would correspond to about 1.59% per trading day if 252 days were used. The report does not state its exact annualization factor, so this is a units illustration, not an inferred observation. The sharp negative late-month bar in the final panel is likewise a conditional event-day average across a small number of months, not an independently observed steady return opportunity.

Returns plotted before the rebalance date require special care. They may belong to the preceding month's active holdings or to an event-time study of a portfolio selected later. The caption and prose do not fully settle this. A replication should not credit returns to factors chosen using a later trailing window. If the pre-event bars are retrospective attributes of newly chosen factors, they are descriptive and unavailable as real-time strategy P&L.

## What is and is not established

The report supplies historical descriptive evidence that factor-momentum results depend on the rebalance calendar and that this dependence changes over time. It does not show a formal breakpoint test, confidence intervals for differences, a bootstrap across months, correction for examining multiple offsets, or a separate untouched validation period. Regimes are motivated by the observed return paths and major market events, rather than selected without viewing the outcomes.

The term crowding is not directly measured. Holdings overlap, dealer balance sheets, common manager flows, borrow utilization, order participation, and realized execution impact are absent. The authors also invoke faster technology and high-frequency trading as possible explanations for greater urgency, but do not identify their causal contribution. Daily-versus-monthly calendar effects do not establish that microsecond execution is necessary.

Transaction costs are explicitly excluded from both exhibits. Rebalancing earlier can move the strategy toward lower liquidity, alter turnover, or concentrate trading in correlated names. The return spread therefore is not a net advantage. Borrow availability, financing, leverage, and portfolio capacity are also unmodeled. Without factor-return definitions and turnover, a researcher cannot infer a breakeven implementation cost from the chart alone.

## Reconstruction priorities and takeaways

First build point-in-time Russell 1000 factor returns with explicit data lags and documented capital conventions. Then reproduce the 21-day arithmetic ranking, top-three averaging, and five business-day calendars. Align each signal to its first executable return, preserve calendar-dependent holding lengths, and calculate both cumulative-sum and compounded-wealth versions until original definitions are resolved. Check the plotted endpoint ordering and the chart-labeled regime dates before examining economic explanations.

Separate three diagnostics in any extension: calendar timing with selections frozen, refreshed rankings with execution fixed, and the combined strategy shown here. Assess sampling error using methods appropriate for serial dependence and overlapping rolling signal histories, and reserve later data before tuning a preferred offset. Add realized turnover and financing/impact assumptions to determine whether a gross timing advantage survives implementation. These are proposed replication improvements, not claims that the original report performed them.

The durable insight is that a rebalance date is part of the strategy specification and can interact with signal decay. The November 2009 recommendation to trade early is conditional on its historical evidence. The report is more valuable as a design for monitoring temporal fragility than as a timeless instruction to advance every factor portfolio by two days.
