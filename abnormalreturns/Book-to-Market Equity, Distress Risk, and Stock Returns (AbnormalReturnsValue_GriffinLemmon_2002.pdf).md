# Book-to-Market Equity, Distress Risk, and Stock Returns

**John M. Griffin, Michael L. Lemmon · 2002 · *Journal of Finance* 57(5), 2317–2336 · 20 pp. · Source file `Finance/AbnormalReturnsValue_GriffinLemmon_2002.pdf` ([PDF](../../Finance/AbnormalReturnsValue_GriffinLemmon_2002.pdf)) · Data: CRSP/Compustat nonfinancial NYSE/AMEX/NASDAQ stocks, July 1965–June 1996; Compustat announcement dates 1971–1996; IBES 1976/1981–1996**

*Earlier title: "Does Book-to-Market Equity Proxy for Distress Risk or Mispricing?" Printed page = PDF page + 2316.*

## Claim / contribution

- Cross-sorting on book-to-market (BE/ME) and Ohlson's O-score shows that the value premium is **more than twice as large among the most distressed firms**: 14.44% a year in the top O-score quintile against 3.25–5.49% in quintiles 1–3.
- The spread comes mostly from the **growth leg**. Expensive, distressed firms earn 6.36% a year, slightly below the risk-free rate. Cheap, distressed firms earn about what other value stocks earn. This squares Fama–French/Chen–Zhang (value stocks are fundamentally weak) with Dichev (1998) (distressed firms earn *low* returns): Dichev's anomaly is mostly high-O-score, low-BE/ME stocks.
- FF3 cannot explain it. The distressed-growth alpha is −0.73% / −0.87% per month (small/large, $t$ −3.73 / −4.42), and these firms have higher, not lower, loadings than other growth stocks. Their later profitability is the worst of any group and their delisting rate is the highest.
- The mispricing evidence is consistent with this. The value–growth gap in earnings-announcement returns is largest at high O-score, and the value premium is largest in small, low-analyst-coverage stocks (16.49% a year against −2.64% for large, high-coverage stocks).
- The proposed story is the **opposite of LSV extrapolation**. Investors pay growth multiples for firms in growth industries that have weak *current* earnings, as if they will catch up with their peers. They underweight current fundamentals and overweight growth options.

## Setup

- **Universe.** Nonfinancial NYSE/AMEX/NASDAQ stocks with nonnegative Compustat book equity, built as in Fama–French (1992). Each June, rank on the previous December's BE/ME, June market cap, and O-score from the previous December's accounting data. Annual **value-weighted buy-and-hold** returns are adjusted for delisting bias with Shumway (1997). Significance tests use the monthly return series.
- **Sorts.** Independent sorts give 3 BE/ME groups (30/70 percentiles) × 5 O-score quintiles × 2 size groups = 30 cells. **Breakpoints use all securities**, not NYSE, so "large" means above the all-stock median, mostly small and mid caps. NYSE size quintiles are used only in robustness checks and the analyst tests.
- **"Size-adjusted"** = simple average of the small-cell and large-cell statistics (returns, means or medians). It is not a regression residual.
- **O-score** (footnote 5; signs checked against the PDF):
$$
\begin{aligned}
O={}&-1.32-0.407\log TA+6.03\tfrac{TL}{TA}-1.43\tfrac{WC}{TA}+0.076\tfrac{CL}{CA}-1.72\,\mathbf 1\{TL>TA\}\\
&-2.37\tfrac{NI}{TA}-1.83\tfrac{FFO}{TL}+0.285\,\mathbf 1\{\text{loss in both of last 2 yrs}\}-0.521\tfrac{NI_t-NI_{t-1}}{|NI_t|+|NI_{t-1}|}.
\end{aligned}
$$
Table I reports "O-score probability", presumably the logistic transform $e^O/(1+e^O)$, which leaves rankings unchanged. The paper does not specify asset-size units or deflation for $\log TA$, which matters only when reproducing probability levels.
- **Factor model.** Monthly value-weighted excess returns, $r_t=\alpha+m\,MKT_t+s\,SMB_t+h\,HML_t+\varepsilon_t$, estimated over the full sample.

## Main results

**Table I: characteristics (size-adjusted medians, four corners).**

| | Low O, low BM | Low O, high BM | High O, low BM | High O, high BM |
|---|---:|---:|---:|---:|
| O-score probability | 0.001 | 0.001 | **0.194** | 0.087 |
| BE/ME | 0.341 | 1.424 | 0.267 | 1.651 |
| Prior 12m return (EW, %) | 24.7 | 8.9 | **36.1** | 0.8 |
| Prior 36m return (%) | 121.0 | 22.5 | 107.7 | −12.1 |
| Retained-earnings growth | 0.291 | 0.088 | −0.110 | −0.245 |
| Market cap ($m) | 202 | 103 | 51 | 51 |
| Market leverage (TL/ME) | 0.097 | 0.457 | 0.596 | 3.431 |
| ROA | 0.130 | 0.061 | −0.078 | −0.038 |
| Firms per year | 105 | 43 | 104 | 76 |

- The Spearman correlation of O-score with BE/ME is only **0.052**. The top O-score quintile holds *more* growth firms (104 a year) than value firms (76).
- Distressed growth firms have the highest default probability of any cell and the lowest BE/ME. Their low BE/ME is **not mainly a book-equity write-down**: they have the largest prior 12-month returns among growth stocks, and retained earnings fell less than for distressed value firms.

**Table II: annual size-adjusted VW buy-and-hold returns (%).**

| O-score | Low BM | Mid BM | High BM | H − L | $p$ |
|---|---:|---:|---:|---:|---:|
| Low | 13.28 | 15.76 | 17.15 | 3.87 | 0.068 |
| 2 | 15.58 | 17.33 | 18.83 | 3.25 | 0.022 |
| 3 | 13.05 | 17.38 | 18.54 | 5.49 | 0.000 |
| 4 | 11.61 | 16.80 | 22.23 | 10.62 | 0.000 |
| High | **6.36** | 15.98 | 20.80 | **14.44** | 0.000 |
| High − Low O | −6.92 ($p$ .001) | 0.22 (.963) | 3.65 (.088) | | |

- **By size.** Small firms: H−L spread 4.32% ($p$ .189) at low O-score and 13.56% (.000) at high O-score. Large firms: 3.42% (.205) and 15.33% (.000). Distressed growth earns 8.10% (small) and 4.62% (large). The growth-leg distress effect is −7.39% for small firms ($p$ .009) and −6.46% for large (.023). With NYSE size quintiles, distressed growth earns 8.2%, 7.1% and 4.2% in quintiles 1–3, so the effect is not confined to microcaps.
- **Interaction.** $(\mu_{HH}-\mu_{HL})-(\mu_{LH}-\mu_{LL})=14.44-3.87=10.57$ pp, which equals $3.65-(-6.92)$. About two-thirds of it comes from the growth leg. The paper gives no standard error for this contrast; a four-cell monthly long/short portfolio would supply one.

**Table III: FF3 on distressed growth vs. low-distress growth.**

| Portfolio | $\alpha$ (%/mo) | $t(\alpha)$ | $m$ | $s$ | $h$ | Adj. $R^2$ |
|---|---:|---:|---:|---:|---:|---:|
| Small, high O, low BM | −0.73 | −3.73 | 1.05 | 1.61 | 0.09 | 0.81 |
| Large, high O, low BM | −0.87 | −4.42 | 1.26 | 0.76 | −0.44 | 0.79 |
| Small, low O, low BM | 0.05 | 0.25 | 0.92 | 1.12 | −0.29 | 0.71 |
| Large, low O, low BM | 0.10 | 1.27 | 0.92 | −0.10 | −0.42 | 0.90 |
| Small, high O, high BM | 0.11 | 0.64 | 1.00 | 1.50 | 0.68 | 0.83 |
| Large, high O, high BM | −0.40 | −1.25 | 1.31 | 1.28 | 0.72 | 0.60 |

- Growth-portfolio alphas fall steadily with O-score and are significant in quintiles 4 and 5 (small quintile 4: −0.49, $t$ −2.98; large: −0.39, $t$ −2.64). The average −0.80% a month is the "−9.6% a year" pricing error (linear ×12). It is more than twice any intercept in FF (1993).
- With NYSE size quintiles (not tabulated), distressed-growth alphas are −0.78% ($t$ −4.51), −0.81% (−3.40) and −0.83% (−2.77) in quintiles 1–3. In quintiles 4–5 they are −0.66% and −1.01%, with low power because few firms fall there.
- Market and SMB loadings rise with O-score, and small distressed growth stocks even load *positively* on HML. Lower risk does not explain the low returns.

**Fundamentals and delistings.**
- **Figure 1 (ROA, 5 years either side of formation).** Among low-O-score firms, growth earns more than value throughout, as in Fama–French (1995). In the top O-score quintile the order **reverses**: distressed growth has lower ROA than distressed value both before and after formation. The expected improvement never shows up.
- **Delistings.** Performance delistings in the following year (CRSP codes 500, 520–584, which average about −30%) are 6.58% for distressed growth against 5.28% for distressed value. There is no difference in O-score quintile 4.

**Table IV: 3-day earnings-announcement abnormal returns, annualized (×4, July 1971–June 1996).** The benchmark is mid-BE/ME stocks in the same size decile and quarter.

| O-score | EW growth | EW value | EW H−L ($p$) | VW H−L ($p$) |
|---|---:|---:|---:|---:|
| Low | −1.27 | 0.87 | 2.14 (.000) | 0.16 (.861) |
| 3 | −0.85 | 1.38 | 2.23 (.000) | 0.14 (.793) |
| 4 | −1.07 | 1.63 | 2.70 (.000) | 1.23 (.068) |
| High | −1.12 | 2.27 | **3.39 (.000)** | 2.14 (.063) |

- The rising announcement spread comes from **value** stocks getting better news (high − low O: +1.40, $p$ .057). Growth announcement returns barely change with distress (+0.15, $p$ .782; VW −0.51, $p$ .589). In annual returns the gap is driven by the growth leg. **The two pieces of evidence point at different legs**, a tension the paper does not discuss.
- Value weighting erases the effect in O-score quintiles 1–3. At high O-score it is only marginal ($p$ .063).

**Analyst coverage (Table V, NYSE size quintiles × BM × residual coverage, July 1981–June 1996).** Residual coverage = analyst count minus the mean for the firm's NYSE size quintile.
- Coverage rates: low-O-score growth 60% vs. high-O-score growth 35%; for value firms, 65% vs. 52%. Distressed growth has the lowest residual coverage of any group.
- Value-minus-growth returns, low coverage, small → large: 16.49 ($p$ .000), 12.55, 7.74, 5.23, 5.97. High coverage: 8.86, 2.57, 4.97, 3.53, **−2.64** ($p$ .591). The small, low-coverage growth leg earns only 3.20% (value 19.69%). Mean analyst counts run from 0.00 (small, low coverage) to 29.74 (large, high coverage).
- In untabulated joint tests, both O-score and coverage keep incremental power. FF3 also leaves large negative alphas for low-coverage growth stocks.

**Table VI: what investors are paying for (size-adjusted medians).**

| | Low O, low BM | High O, low BM | High O, high BM |
|---|---:|---:|---:|
| Sales growth (%) | 20.5 | 15.7 | 2.8 |
| Sales / assets | 1.22 | **0.86** | 1.15 |
| ME / sales | 2.36 | **2.84** | 0.26 |
| Capex / assets | 0.062 | **0.079** | 0.055 |
| R&D / assets (missing = 0) | 0.017 | 0.015 | 0.000 |
| Industry sales growth (%) | 11.1 | 11.6 | 8.7 |
| Industry capex / assets | 0.061 | 0.075 | 0.072 |

Distressed growth firms sit in growth-type industries (FF-48 medians) and carry the **highest price/sales multiple** on the lowest asset turnover.

## Robustness / caveats

- **Robustness reported.** Altman Z-score (rank correlation with O 0.62): most-distressed growth 5.95%, value 17.87%. Results survive dropping firms with fewer than 5 years on CRSP (IPO effect), NYSE/AMEX vs. NASDAQ, 1965–79 vs. 1980–95 formation, and industry-adjusted BE/ME. Prior-return evidence rules out a negative-momentum explanation.
- **Market leverage is not the same thing.** In a leverage × BE/ME sort the value premium is *smallest* in the top-leverage group. O-score's non-price accounting content (profitability, losses, liquidity) carries the information.
- **Regimes.** At high O-score, value beats growth in 62.4% of months (55.6% at low O-score). Across four market-return regimes, low to high, the high-O spread is 22.99, 10.47, 24.47 and 4.05%, larger than at low O-score in each. The results are similar for GNP-growth signs. Regime cutoffs are not given.
- **Untabulated.** Many of these checks, the NYSE-quintile alphas, delisting rates, coverage rates and joint O-score/coverage tests are reported only in the text.
- **Sample definition.** Negative-book-equity firms, often the most distressed, are excluded, so the result is conditional on positive book equity. Dichev's sample includes them and covers 1981–1995.
- **Date inconsistencies.** Footnote 13 says the IBES tests use ranking years from 1976, but the Table V caption says 1981–1996. The Compustat fiscal-year/release-date lag is not addressed: December accounts are assumed public by June.

## Critique

- **The intro overstates some table facts.** It says distressed growth has "higher capital *and R&D* expenditures than any other group". Capex is highest (0.079), but R&D (0.015) is below low-distress growth (0.017). It also says their FF3 loadings are "higher in absolute magnitude than those of other low BE/ME firms". True for large firms, but small distressed growth has $m=1.05$ (below quintiles 2 and 4) and $|h|=0.09$ (smaller than the −0.29 at low O). The substantive point, that loadings are not *lower*, still stands.
- **Mechanism and test do not line up.** The story is that growth firms are *overpriced*, but the announcement evidence shows mostly positive surprises for distressed *value* firms. Distressed growth stocks do not suffer progressively worse announcement reactions. The value-weighted announcement spread is insignificant at conventional levels.
- **The economic footprint is small.** Distressed-growth cells have median market cap of about $51m, a size-adjusted average of all-stock-median-split cells. The equal small/large averaging overweights tiny names relative to market value. The NYSE-quintile checks help, but quintiles 4–5 are thin.
- **"Risk" is tested only against unconditional FF3 and accounting outcomes.** No conditional betas, SDF or default-state payoffs are estimated. Lower FF3 risk is ruled out, but other risks are not.
- **Data mining.** Many splits are explored. The authors acknowledge this and point to consistency across tests. The coverage result (Table V) uses a shorter 15-year window.
- **Delisting adjustment matters most in the cells of interest.** The Shumway correction (and how missing delisting returns are filled) directly affects the distressed portfolios, and the implementation is not detailed.

## Relevance for practice

- **Conditioning rule.** Do not treat "cheap" and "distressed" as the same thing, and do not treat high default scores as a source of premium. The actionable cell is **high O-score × low BE/ME**: poor returns, negative FF3 alpha, worst subsequent ROA, highest delisting rate. It works as a *negative screen* on the long side of value, quality or growth books. A short sleeve would face small caps, low coverage, borrow costs and recall risk, none of which the paper measures (no turnover, cost or capacity analysis).
- **Signal construction.** O-score's accounting composite adds information beyond market leverage. A modern version would use Campbell–Hilscher–Szilagyi-style failure probabilities or similar. Combine it with price/sales and capex intensity to flag "story stocks" in growth industries with weak current earnings.
- **Factor design.** The value premium is concentrated where information is poor (small, low coverage, distressed). HML-style factors built on NYSE breakpoints and value weights dilute exactly this region.
- **Related library items.** Titman–Xie–Wei (2004) on capital investments and returns (`Finance/AbnormalReturnsCapitalInvestments_TitmanXieWei_2004.pdf`) fits the high-capex, low-return profile of distressed growth. Zhang (2007) on the accrual anomaly (`Finance/AbnormalReturnsAccruals_Zhang_2007.pdf`). Background: Dichev (1998), Lakonishok–Shleifer–Vishny (1994), La Porta et al. (1997), Daniel–Titman (1997).
