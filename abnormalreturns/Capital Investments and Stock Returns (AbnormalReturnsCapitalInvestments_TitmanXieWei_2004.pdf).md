# Capital Investments and Stock Returns

**Sheridan Titman, K. C. John Wei, Feixue Xie · 2004 · Journal of Financial and Quantitative Analysis 39(4), December, 677–700 · 24 pp. · Source file `Finance/AbnormalReturnsCapitalInvestments_TitmanXieWei_2004.pdf` ([PDF](../../Finance/AbnormalReturnsCapitalInvestments_TitmanXieWei_2004.pdf)) · Data: CRSP/Compustat NYSE/AMEX/Nasdaq non-financials, accounting 1969–1995, monthly returns July 1973–June 1996 (23 annual cohorts, ~1,635 firms/yr)**

*The PDF has a JSTOR cover page, so PDF page = printed page − 675. There is no appendix. The filename orders the authors Xie–Wei; the published order is Titman, Wei, Xie.*

## Claim / contribution

- Firms that raise capital expenditure intensity the most relative to their own recent history underperform characteristic benchmarks for about **five years**. A low-minus-high spread earns **0.168%/month** after size/BM/momentum matching ($t=2.91$) and **0.192%** after a further Carhart adjustment ($t=3.25$).
- The interpretation is **investor underreaction to empire building** (Jensen 1986). Supporting evidence:
  - About a quarter of the first-year spread arrives in earnings-announcement windows.
  - The effect is stronger for firms with more **discretion** (high cash flow, low leverage).
  - It **vanishes and reverses** in the 1984–89 hostile-takeover years.
- The effect is not long-run reversal (De Bondt–Thaler) or the equity-issuance anomaly (Loughran–Ritter) in disguise.
- It is one of the founding papers of the **investment anomaly**, the "CMA"-type effect later rationalized by q-theory. The authors themselves list cost-of-capital and productivity-shock explanations as unresolved alternatives.

## Setup

**Signal (Eq. 1).** $CE_{s}=CAPX_s/SALE_s$ (Compustat item 128 over sales). At June of year $t$:
$$CI_{t-1}=\frac{CE_{t-1}}{(CE_{t-2}+CE_{t-3}+CE_{t-4})/3}-1 .$$
- Zero means unchanged intensity. The denominator is a mean of three ratios.
- CI rises with higher capex **or** lower sales, so it is not pure capex growth or asset growth.
- Robustness claimed but **untabulated**: the difference instead of the ratio, $CE_{t-1}$ alone, a 5-year base, undeflated capex, and assets as deflator ("basically insensitive").
- No rule is given for zero or near-zero denominators or winsorization.

**Sample.**
- Requirements: CRSP prices for Dec $t-1$ and June $t$; book equity for $t-1$; sales ≥ \$10m; BE ≥ 0; two years on Compustat; four years of history for CI.
- The firm count falls from 2,560 firms/yr (58,880 firm-years) to 1,902 after the history requirement, 1,725 after excluding missing returns, and 1,635 after the sales/BE filters.
- **Firms with any missing monthly return in the holding year are dropped.** This is a look-ahead filter that likely removes delistings, and no delisting-return policy is stated.
- Fiscal year $t-1$ accounting is matched to returns from July $t$ to June $t+1$.

**Portfolios.**
- CI quintiles are formed each June and held for 12 months, value-weighted.
- **CI-spread** $=\tfrac12(R_1+R_2)-\tfrac12(R_4+R_5)$, i.e. \$1 long the two lowest quintiles and \$1 short the two highest; the middle quintile is dropped.

**Adjustments.**
1. **DGTW characteristic benchmark** (Eq. 2): $R^{CH}_{it}=R_{it}-R_{h(i),t}$. The 125 VW benchmark portfolios come from NYSE size quintiles (June), then BM quintiles within size, then prior-year-return quintiles (through May) within those.
2. **Carhart regression of the already adjusted return** (Eq. 3):
$$AR_{pt}=\alpha_p+\beta_H HML_t+\beta_S SMB_t+\beta_M(R_{Mt}-R_{ft})+\beta_P PR1YR_t+\varepsilon_{pt}.$$
   - PR1YR is top-50% minus bottom-50% prior-year return, skipping the formation month.
   - The tables call $\alpha$ the "FF alpha" even though it is a four-factor intercept.
   - Because OLS is linear, $\hat\alpha(AR_p)=\hat\alpha(R_p)-\hat\alpha(B_p)$: it is the raw portfolio's alpha relative to its benchmark's alpha, not the raw four-factor alpha.
3. **Event returns:** three-day market-adjusted returns around quarterly Compustat announcement dates, equal-weighted, summed over four quarters (Chopra–Lakonishok–Ritter design).

The "takeover years" are formation years 1984–1989, i.e. return months July 1984–June 1990, motivated by Holmström–Kaplan (2001).

## Main results

**Table 1–2: characteristic-adjusted CI quintiles (monthly %).**

| CI quintile | Mean (all) | α (all) | Mean non-takeover | α non-takeover | Mean takeover | α takeover |
|---|---:|---:|---:|---:|---:|---:|
| Lowest | 0.042 | −0.012 | 0.132* | 0.063 | −0.213** | −0.231** |
| 2 | 0.083** | 0.119** | 0.110** | 0.161** | 0.006 | 0.032 |
| 3 | 0.055 | 0.058 | 0.079* | 0.078* | −0.011 | −0.027 |
| 4 | −0.083** | −0.103** | −0.133** | −0.164** | 0.058 | 0.051 |
| Highest | −0.127** | −0.173** | −0.180** | −0.237** | 0.023 | −0.001 |
| **CI-spread** | **0.168** ($t$ 2.91) | **0.192** ($t$ 3.25) | **0.277** | **0.312** ($t$ 4.42) | −0.144 | −0.124 |

- Means decrease monotonically except for the lowest quintile.
- Equality across quintiles is rejected: Wilks' Λ $F=2.08$ ($p=0.026$) on means and 4.68 ($p=0.001$) on alphas. Kruskal–Wallis gives 14.29 and 24.97.
- The non-takeover minus takeover difference in the spread is 0.421 (mean) and 0.436 (α), both significant.
- **Asymmetry:** high investors lose 0.105%/month against the benchmark, while low investors gain 0.062%.
- The median spread is 0.119%, below the mean.
- The printed "Std Dev" column (0.009 for the spread) must be in decimal units. The $t$-stat implies a monthly s.d. of about 0.96%, and hence an **annualized Sharpe of roughly 0.6 for the characteristic-adjusted spread** (own calculation: $2.91/\sqrt{23}$).

**Persistence (Table 1B).** Annual compounded spread returns:

| Year after formation | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---:|---:|---:|---:|---:|---:|
| Spread return % ($t$) | 2.02 (2.86) | 2.26 (2.88) | 1.91 (2.46) | 1.85 (2.10) | 1.64 (1.81) | 1.05 (n.s.) |

- The five-year "cumulative" figure is 8.10% ($t=2.55$). It is the **sum** of the annual returns, not compounded: for the 1973 cohort, $-0.95+9.22+2.65+5.79+8.60=25.31$ against 25.32 printed.
- Later years use fewer cohorts.
- First-year spreads are positive in 15 of 17 non-takeover cohorts and negative in all six 1984–89 cohorts. Positives run every year 1974–80, 1981 is negative, and all years from 1990 on are positive.

**Earnings announcements (Table 3; equal-weighted, market-adjusted).**

| Year | Event spread | Annual spread | Ratio | Non-takeover event (ratio) | Takeover event |
|---|---:|---:|---:|---:|---:|
| 1 | 0.792** | 3.330** | 23.8% | 1.099** (22.0%) | −0.079 |
| 2 | 0.542** | 3.450** | 15.7% | 0.856* (16.5%) | −0.295 |
| 3 | 0.460** | 3.225** | 14.3% | 0.834** (16.1%) | −0.475 |
| 4 | 0.358 | 3.056** | 11.7% | 0.808** (16.2%) | −0.693 |
| 5 | 0.334 | 2.671** | 12.5% | 0.769** (16.6%) | −0.608 |

- About 24% of the first-year return accrues in about 12 trading days. The authors compare this with La Porta et al. (1997), where the figure for value/glamour is 25–30%.
- All five quintiles have *positive* event returns in year 1 (1.941 down to 0.751). The finding is relatively worse news for high investors, not negative news.
- Daily DGTW benchmarks were unavailable. Footnote 5 says monthly market-adjusted and benchmark-adjusted patterns look "virtually identical", with larger magnitudes for the market-adjusted ones.

**Discretion: cash flow (Table 4) and leverage (Table 5).**
- CF is operating income before depreciation minus interest, taxes, and preferred and common dividends, divided by total assets.
- DA is labelled debt-to-assets but is actually **LTD/(LTD + market equity)**.
- Firms are split at the median and CI quintiles are formed within each half.

| Spread (monthly %) | Mean | α | α non-takeover |
|---|---:|---:|---:|
| Low CF | 0.078 | 0.059 | 0.164* |
| High CF | 0.227** | 0.256** | 0.368** |
| High − low CF | 0.149 (n.s.) | **0.197*** | 0.204* |
| Low DA | 0.225** | 0.286** | 0.417** |
| High DA | 0.099 | 0.080 | 0.187** |
| High − low DA | −0.126 (n.s.) | **−0.206*** | −0.231* |

The direct difference tests are significant only at 10%, and only after the factor adjustment. The weaker "significant in one group, not the other" comparison drives the narrative.

**Fama–MacBeth (Table 6).**
- Model: $R_{it}=\lambda_0+\lambda_1CI+\lambda_2CI\times D^{CF}+\lambda_3CI\times D^{DA}$.
- The dependent variable is the characteristic-adjusted return **multiplied by the firm's market-value share within its CI rank × 1,000**, with the top and bottom 1.5% trimmed.

| Model | $\lambda_1$ | $\lambda_2$ (×DCF) | $\lambda_3$ (×DDA) |
|---|---:|---:|---:|
| 1, all years | −0.79 (−2.80) | −0.76 (−2.19) | |
| 2, all years | −0.61 (−2.16) | | 0.49 (1.64) |
| 3, all years | −0.95 (−2.76) | −0.73 (−2.04) | 0.38 (1.25) |
| 3, non-takeover | −1.25 (−2.85) | −0.81 (−1.79) | 0.46 (1.20) |
| 3, takeover | −0.07 (−0.18) | −0.49 (−1.03) | 0.17 (0.37) |

Footnote 7: with 2% trimming, all slopes are significant with the predicted signs.

**Reversal and issuance controls.**
- **Past five-year returns** rise with CI, from 81.5% to 114.5%, 132.9%, 145.6% and 153.8%.
  - In 5×5 independent sorts (Table 7), the average CI-spread is 0.159%** for all years, 0.285%** for non-takeover years and −0.179% for takeover years.
  - The average PR-spread is 0.093 / 0.152 / −0.063, all insignificant.
  - The authors argue the contrarian effect is more likely caused by the investment effect than the reverse, because the contrarian effect also turns negative in 1984–89.
  - Three-year and sequential sorts are said to give the same result (untabulated).
- **Excluding firms that issued equity in years −5 to −1** (Table 8): spread 0.186% ($t=3.34$) and α 0.208% ($t=3.43$); non-takeover 0.299 / 0.336; takeover −0.133 / −0.126.
  - Five-year persistence for this sample: 2.49, 2.67, 2.15, 2.26, 1.71% (cumulative 9.91%, $t=3.00$).
  - Issuers do invest more: mean CI is 0.071 VW and 0.170 EW for issuers, against 0.014 VW and 0.091 EW for non-issuers.

## Robustness / caveats

- **Look-ahead in the sample.** Dropping firms with missing holding-year returns conditions on survival. This probably biases the high-CI short leg's returns *upward* if failing over-investors are removed, but the direction is not tested.
- **Untabulated robustness** covers alternative CI definitions, three-year past returns, sequential sorts, and medians for Table 4.
- **Table inconsistencies** (checked against the PDF):
  - Table 7's stated averages do not match the printed cells. The all-years row spreads average 0.205, not 0.159, and the non-takeover ones 0.343, not 0.285.
  - The lowest-CI PR-spread prints as 0.068, while the cells imply about 0.199 (all years) and 0.217 (non-takeover). The other columns reconcile, so this looks like a misprint.
  - Table 7's caption gives the holding period as "July of year $t$ to June of year $t-1$".
  - Table 1's s.d. units are inconsistent with the other columns.
  - The text refers to takeover years as both "1984–1990" and "1984–1989".
- **Non-comparable benchmarks.** The event study is equal-weighted and market-adjusted, while the main tests are value-weighted and DGTW-adjusted. The 24% ratio therefore cannot be mapped onto the 0.168% spread.
- **No costs.** No costs, borrow fees or delisting returns are included, and the factor-adjusted figure is a residual statistic, not a tradable return.

## Critique

- **The takeover story is weaker than presented.** In 1984–89 the reversal comes mostly from the **low-CI quintile collapsing**: the lowest quintile goes from 0.132 to −0.213** (difference 0.345**). The highest quintile moves only from −0.180 to +0.023, and that difference is insignificant. If disciplined empire builders had driven the reversal, the high-CI leg should have rallied. The split is also chosen ex post after inspecting the year-by-year pattern, and there is no firm-level takeover exposure. Credit conditions, the 1987 crash and the LBO wave all coincide with it.
- **The discretion evidence is marginal.** The key difference tests are significant at 10% only after the factor adjustment, and the FM significance depends on the trimming choice (1.5% vs 2%). The FM regressions omit standalone DCF/DDA terms, which forces a common intercept at CI = 0, and use an unusual weighted dependent variable.
- **The earnings-announcement test only partly separates mispricing from risk.** Announcement days also concentrate cash-flow risk. A risk-based q-theory story (high investment ⇒ low discount rate), which the authors concede in the conclusion (Lamont 2000; Li–Vassalou–Xing), is not ruled out. The later literature (Cooper–Gulen–Schill asset growth; Hou–Xue–Zhang) largely re-reads this effect as an investment factor.
- CI mixes capex and sales shocks. A sales collapse at constant capex is classified as "over-investment", and the paper never separates the two channels.

## Relevance for practice

- **Signal.** Capex/sales relative to its trailing three-year mean, formed with a June lag, sorted into quintiles, with a 2×2 low-minus-high spread. Expect a slow-decaying signal (horizon ≥ 3 years, so annual rebalancing and low turnover), concentrated on the **short side**. Modern equivalents are asset growth, investment-to-assets and the CMA factor, so check orthogonality before adding it.
- **Conditioning.** Tilt the short leg toward high-free-cash-flow, low-leverage over-investors, and expect the effect to weaken when governance and M&A discipline are strong.
- **Implementation checks.** Use point-in-time eligibility without dropping missing-return firms, include delisting returns, require a cap on extreme ratios, and measure value-weighted returns net of the DGTW hedge.
- **Related in vault:** [[Accruals, Investment, and the Accrual Anomaly (AbnormalReturnsAccruals_Zhang_2007.pdf)]], which links the accrual anomaly to investment and growth.
