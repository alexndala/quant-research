# Speed and crowding: converging dilemmas for quant investing

Joseph J. Mezrich and Yasushi Ishikawa, Nomura Global Quantitative Research, October 12, 2009. Source: [Dilemmas for Quants_Nomura.pdf](<../../Finance/Dilemmas for Quants_Nomura.pdf>), 11 pages, all read including disclosures. Exhibits 2–5 were inspected visually. Finance also contains this report under SpeedandCrowding_Nomura.pdf. The later November 2 report, *Speed and crowding – take 2*, uses a different daily-calendar experiment and is a separate work already summarized in the library.

## Why this matters

A factor-selection strategy can fail because its winning signals decay before execution, because calendar-related pressures temporarily reverse their returns, or for other reasons that imitate either pattern. The report proposes comparing rebalance calendars to diagnose the first two possibilities. Its distinctive contribution is the difference between a weekly refreshed factor-momentum portfolio and two monthly schedules, interpreted as speed and crowding indicators.

This framework makes rebalancing part of the empirical strategy definition. It does not directly identify holdings crowding or prove that high-frequency trading caused the observed deterioration. All reported portfolios exclude transaction costs, so a faster gross-return strategy is not automatically economically superior.

## Universe and the 22 factor returns

The stock universe is Russell 1000, using Nomura, Compustat, I/B/E/S, IDC, and Russell inputs. The strategy chooses among factor-return series rather than directly ranking individual stocks. Exhibit 1 identifies the following panel:

| Group | Characteristics shown |
|---|---|
| Momentum | One-month price momentum, low minus high; one-year price momentum |
| Growth | One-year dividend growth; five-year EPS growth; predicted long-term growth; up-to-down revisions |
| Value | Book/price; dividend yield; earnings/price; EBITDA/enterprise value; PEG, low minus high; predicted earnings/price |
| Quality and leverage | Accruals, low minus high; debt/equity, low minus high |
| Risk | Beta; default risk, safe minus risky; estimate dispersion, low minus high |
| Other | ROE; market capitalization, small minus large; capex/sales, low minus high; analyst coverage, low minus high; share buybacks |

The estimate-dispersion orientation in this October report is low minus high. The later daily-calendar report uses different wording; one should not assume the panels are identical without reconciling that difference. Several other row labels do not supply a complete orientation or accounting formula.

The source omits security-level breakpoints, constituent histories, weights, leverage normalization, sector or beta neutrality, publication lags, missing-data handling, delisting conventions, and daily factor construction. These are major barriers to exact replication. A factor-return file from another provider could be used for an extension, but would not be the original experiment merely because the characteristic names match.

## Selection rule and information timing

The basic rule ranks the 22 factors by average past performance, selects the best three, and earns their average subsequent return. The first experiment uses five years of history; the shorter diagnostic uses four weeks, called one-month momentum. With weekly factor returns $f_{j,t}$, a reconstructive notation for the short-history score is

$
m_{j,b}=\frac14\sum_{s=b-3}^{b}f_{j,s},\qquad A_b=\operatorname{Top3}_j m_{j,b},\qquad r_{t+1}=\frac13\sum_{j\in A_b}f_{j,t+1}.
$

The formula assumes arithmetic averaging consistent with the prose's average-return ranking and assigns performance only after the signal cutoff. The document does not provide code settling compounding versus arithmetic rankings, tie handling, holiday substitutions, or exact same-close execution assumptions. The five-year case likewise needs a precise observation-count or calendar-window rule.

Three schedules are compared. Weekly refresh selects new factors at every Friday close. The source's month-end schedule actually means the first Friday close in each calendar month, held until the next such rebalance. The avoiding-month-end schedule means the last Friday close, again held until its next monthly rebalance. Those exact labels matter: substituting the final exchange session of the month would change the experiment.

Each schedule must form its own trailing window at its own date. Holding rankings fixed while shifting execution would test a different question. Reusing a future monthly selection to credit an earlier week's return would introduce look-ahead. Because months contain varying numbers of Fridays, monthly positions can span four or five weeks. Fifth-week returns are excluded from some plotted weekly summaries because the authors regard the sample as small, but the treatment of those weeks in every aggregate is not fully specified.

## Five-year factor momentum and weekly decomposition

Exhibit 1 plots cumulative monthly returns from March 1984 through September 2009. Exhibit 2 examines subsequent weekly performance for selected factors over January 1989–March 2000, April 2000–July 2007, August 2007–February 2009, and March–September 2009. Its caption gives an underlying return span of January 6, 1989 through October 2, 2009. The source prose says four regimes while initially enumerating only three; the charts supply the missing crisis interval.

The reported long-history annualized average returns are about +13% before 2000, +4% from April 2000 to July 2007, and −13% during the crisis interval. For March–September 2009 there is an internal inconsistency: page 3 says −71%, while page 5 and the plotted lower panel indicate approximately −56%. A reproduction should preserve this discrepancy rather than report a false exact reconciliation.

The weekly pattern changes. Before 2000, the first week's annualized mean is about +30%, with smaller positive subsequent-week means. In April 2000–July 2007, the first week becomes approximately −32%, while later weeks remain broadly positive. The authors call this crowding. During August 2007–February 2009, the first week is about +35% and the fourth about −48%, motivating the need-for-speed interpretation. The final regime has negative results across the weeks, with severe early losses and a still worse fourth week than third.

These weekly bars are annualized conditional weekly means. They are not returns earned every week of a calendar year, and their sum should not be directly compared with a separately annualized monthly mean. Page 4 itself switches between describing the monthly measure as approximately an average and as a sum of annualized weekly bars. The precise annualization and aggregation algorithm is not supplied. The axis label Alpha does not establish these are intercepts from an explicit factor regression; the discussion describes average strategy returns.

## Four-week momentum and shifting the calendar

Exhibit 3 repeats the decomposition with trailing four-week rankings. The earliest regime begins in March 1984 rather than January 1989. During the crisis, the large first-week gain approximately offsets losses in the rest of the month, improving on the negative five-year-history result. In March–September 2009 the first week is strongly positive but the second is the worst week, producing a large negative monthly average.

The authors interpret the initial gain as rapid signal decay and the second-week loss as crowding. Those patterns are descriptions. They could also reflect factor-specific reversals, changes in market exposures, or calendar-related information, and the source does not measure the common holdings or trading flows needed to distinguish these explanations.

Exhibit 4 shifts the monthly rebalance from the first Friday to the last Friday. It reports positive annualized monthly returns in every regime, with plotted values approximately 12%, 18%, 8%, and 22%, respectively. These are approximate chart readings, not tabulated exact estimates. The authors say other schedules avoiding the first Friday lead to similar conclusions, but provide no complete calendar grid, uncertainty estimates, or selection-adjusted comparison.

This improvement is gross of costs. Changing the calendar also changes selected factors and holding-period endpoints, not just proximity to a crowd. The comparison therefore does not isolate pure market impact at unchanged desired positions.

## The proposed monitoring indicators

Let $C_W$, $C_F$, and $C_L$ denote cumulative strategy returns under weekly, first-Friday, and last-Friday refresh. Exhibit 5 defines

$
I_{crowding}=C_L-C_F,\qquad I_{speed}=C_W-C_L.
$

The labels in the figure are the controlling definitions. Some nearby prose misnumbers the compared scenarios, but its verbal description confirms these differences. The graph covers February 27, 1984 through October 2, 2009. It does not explicitly settle whether cumulative returns are compounded wealth returns or running sums of weekly returns; a faithful reconstruction needs that convention before matching levels.

The light line is comparatively flat before mid-1999, rises sharply during July 1999–January 2002, and rises again from the 2007 crisis period. The dark line rises before mid-1999, falls during the technology-bubble reversal, is broadly flat around 2003–mid-2007, and then rises rapidly from August 2007, accelerating after March 2009. The authors interpret the last period as concurrent crowding and faster decay.

A cumulative curve's slope is more locally informative than its level: an old spread persists in the level even if current conditions change. But neither spread is a separately identified structural parameter. Weekly updating can lock in a temporary reversal or benefit from changing exposures, and a last-Friday schedule can differ from a first-Friday schedule for reasons other than crowded trading. The source itself acknowledges that its speed indicator also responds to crowding.

There is no estimated diagnostic threshold, statistical change-point rule, rolling significance test, or policy mapping from indicator values to a chosen schedule. Consequently the historical recommendation to monitor and adapt is less specified than a deployable adaptive portfolio strategy.

## Design limitations and implications

The charts contain no confidence intervals, formal structural-break tests, data-snooping correction for calendar choices, or untouched evaluation period. Regime boundaries are selected around observed market events and performance changes. The final March–September 2009 interval is particularly short, so its extreme annualized averages need not represent stable expected returns.

Transaction costs, financing, borrow, turnover, capacity, and execution slippage are excluded. Refreshing factor selections more frequently can increase all-in costs and may exacerbate the very competition being diagnosed. The paper supplies no cost break-even estimate. Its proposed connection to high-frequency practitioners remains an interpretation because no high-frequency trading participation measure or causal design is used.

An implementation should first recover the original dated factor returns and their stock-level construction. Next reproduce each calendar with independently refreshed, lagged scores, the correct four-week or five-year history, actual holding lengths, and the source's cumulative/annualization conventions. Then compare factor exposures, turnover, and net outcomes, with uncertainty methods that respect serial dependence and a validation period reserved before choosing a preferred calendar.

The durable result is a monitoring experiment: apparently identical factor-momentum concepts can exhibit very different gross returns when signal history and refresh dates change. The October 2009 evidence supports treating timing as part of the model specification. It does not establish a timeless instruction to rebalance weekly or before month-end, nor prove that the two plotted spreads cleanly identify speed and crowding as separate economic causes.
