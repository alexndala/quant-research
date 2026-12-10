# Can Individual Investors Beat the Market?

**Joshua D. Coval, David Hirshleifer, Tyler Shumway · 2021 (advance access, dated June 21, 2021; long-circulated working paper) · *Review of Asset Pricing Studies*, doi 10.1093/rapstu/raab017 · 41 pp. · Source file `Finance/RetailInvesting_2021.pdf` ([PDF](../../Finance/RetailInvesting_2021.pdf)) · Data: trades of 63,652 households (115,856 accounts) at a large US discount broker, Jan 1991–Nov 1996, merged with CRSP**

*Printed page = PDF page − 1. The evidence is early-1990s retail trading, not the 2020s.*

## Claim / contribution

- Retail stock-picking performance **persists**. Households in the top decile of first-half (1991–93) performance beat the bottom decile on their second-half trades, after four-factor or DGTW-style adjustment, at both a 5-day and a holding-period horizon.
- **Magnitudes.** 5-day top-minus-bottom spread 55–58 bp per trade. Holding-period spread 3.14% per position (holding period about 6 months, so "about 6% a year"). Top decile alone: 10.6–14.0 bp per 5 days, or 3.38% per position.
- **Mimicking is profitable on paper.** Long the new purchases of past winners and short those of past losers: 17.6% a year four-factor alpha at the short horizon (high turnover) and **7.5% a year** at the holding-period horizon (1994–96, roughly 128% a year turnover).
- **Losers persist too, and more strongly.** Most of the 5-day spread comes from the bottom deciles. The authors read this as noise traders who trade on the wrong side of mispricing, which argues against inside information as the sole source of skill. Results survive dropping the smallest third of CRSP stocks and dropping repeat purchases of the same stock.

## Setup

- **Sample.** The trades file only (126,488 accounts, of which 115,856 make at least one purchase), analysed at household level. Baseline filter: at least 25 trades in total, counting only accounts with at least 10 trades. This leaves **15,382 active households** and removes over 48,000. Persistence tests require **≥25 trades in the first half and impose no minimum in the second half**, which guards against selection on continued activity.
- **Table 1.** Full sample: mean 27.37 purchases (median 11), 15.18 firms (median 7), average trade \$8,551 (median \$4,721), holding period 380.5 days (median 301). Active households: 81.49 purchases (median 51), 42.27 firms, \$9,738 per trade, holding period 260.4 days (median 218.2).
- **5-day abnormal return** is measured from the **close of the trade day**, so the bid–ask spread and same-day impact are excluded.
  - *Four-factor version*: daily regressions of each stock's excess return on MKT, SMB, HML, MOM and one-day lags of each, re-estimated monthly on the calendar year ending that month. Abnormal return = intercept + residual.
  - *Characteristic version*: 75 benchmark portfolios = 5 size × 5 BE/ME (book equity lagged at least 60 days) × 3 momentum states. A stock is a "winner" ("loser") if it was in the top (bottom) 12-1 momentum decile in any of the past 3 months; the most recent state wins ties. The benchmark return is the cell's equal-weighted daily return.
- **Holding-period return** runs from purchase-day close to sale-day close, with open positions marked to market at the end of the period, minus the buy-and-hold return of the matched benchmark over the same dates.
- **Skill ranking statistic.** The one-sided $p$-value that a household's mean abnormal return is positive (a $t$-test). It rewards precision as well as mean return.
- **Complementary-image procedure** (Sec. 3.2, retrospective). Each trade $k$ of household $j$ is classified by the household's average on all *other* trades, past and future:
$$\hat r^{(-k)}_j=\frac{1}{n_j-1}\sum_{l\neq k} r_{j,l},\qquad \bar r_d=\frac{\sum_j\sum_k r_{j,k}\,\mathbf 1\{\hat r^{(-k)}_j\in \text{decile } d\}}{\sum_j\sum_k \mathbf 1\{\hat r^{(-k)}_j\in \text{decile } d\}} .$$
Under independence over time this is unbiased, but it is not executable.

## Main results

**Table 2: cross-half correlations of household performance (%, Pearson / rank; N = 2,640–3,190).**

| Measure | Raw 5d | 4-factor 5d | DGTW 5d | Market-timing 5d | Raw HP | Char-adj HP |
|---|---|---|---|---|---|---|
| Mean return | 5.9 / 6.7 | 4.3 / 7.3 | 4.9 / 7.3 | 0.7 / 1.6 | 17.1 / 26.1 | 6.8 / 9.1 |
| Mean / SD | 7.7 / 7.9 | 6.9 / 7.2 | 6.7 / 7.3 | 2.6 / 1.0 | 0.1 / 22.1 | 0.3 / 8.1 |
| $p$-value | 10.6 / 11.2 | 9.3 / 9.6 | 9.5 / 9.8 | 4.1 / 7.6 | 15.4 / 26.4 | 9.1 / 9.6 |

- Correlations are small (5–10%) but significant. Odd/even-quarter splits give similar values.
- Raw holding-period persistence mostly reflects style: 17.1% falls to 6.8% after characteristic adjustment.
- **Market timing** is weak in mean returns, but its $p$-value correlations (4.1 / 7.6, and 4.8 / 9.1 on odd/even quarters) are significant. "Selection, not timing" is the dominant reading, not a clean zero for timing.
- For holding periods, the Pearson correlation of mean/SD is about 0 while the rank correlation is 8–22%. Outliers dominate this ratio.

**Table 3 vs. Table 4: 5-day abnormal returns by skill decile (bp).**

| | Compl. image 4F | Compl. image DGTW | **Chronological 4F** | **Chronological DGTW** | Chron. ≥5 trades DGTW | Chron. no repeats DGTW |
|---|---:|---:|---:|---:|---:|---:|
| Decile 1 (low) | −144.6 | −136.3 | −47.5 | −41.1 | −29.8 | −25.6 |
| Decile 10 (high) | 126.5 | 117.7 | 10.6* | 14.0** | 10.3** | −0.7 |
| 10 − 1 | 271.1 | 254.6 | **58.0** | **55.1** | 40.2 | 25.2 |
| $t$ | 59.99 | 57.09 | 8.24 | 7.96 | 7.96 | 3.59 |

- **Complementary image.** The 255 bp per week spread ("≈130% a year") rests on treating trades as conditionally independent. With the ≥5-trade filter it falls to 119.2 bp, and with no repeat purchases to 90.6 bp.
- **Chronological** (Table 4: first-half $p$-value on the four-factor return, second-half trades). The raw spread is 54.6 bp ($t$ 7.41). Only the top decile is positive, and only marginally. Deciles 1–5 are negative, three of them at the 1% level. **The bottom decile's −41 to −48 bp is three to four times the top decile's +11 to +14 bp.** The paper's "55 bp/week ≈ 28% a year" is a naive ×52.
- **No repeat purchases.** Every chronological decile has a negative alpha, the top decile −2.1 / −0.7 bp. The relative ranking persists, but positive alpha for the best group disappears once employer-type and familiar stocks are removed. The authors attribute this to sampling noise.

**Table 5: buying vs. selling skill (quintiles, 5-day bp).** Sell skill means low returns after a sale.

| Sort by → evaluated on | Q1 | Q5 | Q5 − Q1 ($t$) |
|---|---:|---:|---:|
| Buy skill → buys | −37.6 | 6.4 | 44.0 (8.44) |
| Buy skill → sells | −11.2 | −10.6 | 0.7 (0.13) |
| Sell skill → buys | −17.7 | −0.9 | 16.8 (3.11) |
| Sell skill → sells | 1.1 | −18.7 | −19.8 (−3.65) |
| Buy − sell skill (≥40 trades) → buy − sell | −16.9 | 14.0 | 30.9 (8.22) |

The text says there is "no evidence for cross-transfer" and that "better selling performance is related to worse buying performance". **The table contradicts this.** Good sellers (Q5) have *better* subsequent buy alphas than bad sellers (−0.9 vs. −17.7 bp, +16.8, significant at 5%). Only buy skill fails to transfer to selling. The "smart bulls vs. smart bears" narrative is therefore half supported.

**Table 6: trade characteristics, top vs. bottom decile.**
- **Same-day return** −0.11% vs. −0.28% ($t$ 2.16), despite *wider* spreads, 1.99% vs. 1.80% ($t$ 9.32). Average same-day costs (about −28 bp) are far smaller than quoted spreads, which suggests some liquidity provision.
- **Days to nearest earnings announcement** 31.8 vs. 29.8 ($t$ 3.55). Winners buy further from announcements, which argues against PEAD.
- **Abnormal volume on the purchase day** 99% vs. 144% ($t$ −14.15). Losers trade with the crowd. The measure uses full-calendar-year average volume, so it is descriptive only.
- **Wealth proxies.** Median Jan-1991 portfolio value \$41,758 vs. \$39,500; median trade size \$8,979 vs. \$8,085. Both are non-monotone (decile 3 is \$22,925; decile 7 is \$52,212).
- Decile 8's same-day return of **+0.61%** is an outlier against roughly −0.26% everywhere else, possibly a sign typo.

**Table 7: holding-period returns, second half (per position, %).**

| Decile | Mkt-adj | Char-adj | Holding days | Buys 1990–93 | Buys 1994–96 |
|---|---:|---:|---:|---:|---:|
| 1 (low) | 0.712 | 0.238 | 225.8 | 77.2 | 115.0 |
| 9 | 3.402 | 1.475*** | 150.0 | 91.6 | 188.2 |
| 10 (high) | 6.045 | 3.379*** | 191.6 | 61.7 | 125.2 |
| 10 − 1 ($t$) | 5.333 (6.30) | 3.141 (4.17) | −34.3 | | |

- In contrast to the 5-day results, predictability here is on the **upside**. The bottom deciles are near zero, and only deciles 9–10 are significantly positive. This is the basis for "10–20% of investors earn genuine alpha".
- The text says deciles below the median average "−17 bp". From the table they average −13.5 bp. Minor.
- Long-horizon top-decile households also rank higher on 5-day performance: 6.6 vs. 5.5 average decile rank.
- Stock characteristics (size, BM, momentum quintile) barely differ across deciles.
- Middle deciles hold for only about 120–130 days, so the "≈6 months" annualization fits the extreme deciles only.

**Table 8: short-horizon mimic strategy** (rolling $p$-value ranking among households with ≥25 trades to date; top vs. bottom quintile; stocks bought in the last 5 days; smallest CRSP third excluded; days with ≥25 stocks per leg; 1,226 days). The weights are household-position counts:
$$r_{p,t}=\sum_j\sum_i \frac{I_{ijt}}{\sum_j\sum_i I_{ijt}}\,r_{it}.$$

| Annualized alpha (%) | High | Low | High − Low |
|---|---:|---:|---:|
| CAPM | 9.31 (2.01) | −9.02 (−1.57) | 18.33 (5.54) |
| 4-factor + lags | 16.13 (4.13) | −1.44 (−0.29) | **17.57 (5.24)** |

- The long/short has market beta −0.02, SMB 0.12 ($t$ 2.59) and MOM −0.13 ($t$ −3.10). Both legs load MKT about 1.4, HML 0.62 and SMB about −0.7.
- **Annualization flag.** The caption says intercepts are "multiplied by 552" (confirmed in the PDF). If 552 is a typo for 252, 17.57% stands. If 552 was actually used, the conventional figure is $17.57\times252/552\approx8.0\%$. The paper cannot resolve this, and Table 9 states no multiplier.

**Table 9: holding-period mimic strategy** (rank at end-1993 on 3-year characteristic-adjusted performance; follow new positions from Jan 3, 1994 until the household sells or the period ends; 757 daily observations).

| Annualized alpha (%) | High | Low | High − Low |
|---|---:|---:|---:|
| CAPM | 10.10 (2.61) | 3.08 (1.12) | 7.02 (3.29) |
| 4-factor + lags | 14.50 (5.05) | **7.01 (3.33)** | **7.48 (3.99)** |

- The long/short loads MKT 0.11 ($t$ 5.82) and **HML 0.31 ($t$ 13.32)**, so it is not factor-neutral.
- Even the *loser* portfolio has a significant 7% four-factor alpha. Household-weighted new purchases of active retail investors in mid/large caps beat the four-factor model in 1994–96 regardless of skill. Part of the "winner" alpha is a common retail or benchmark effect, and the clean skill estimate is the 7.5% spread.
- **Turnover.** 45,330 positions opened, 16,087 still open at the end, 29,243 sales, 9,966 average positions, about 101 trades per day. That is 1.01% of positions per day, reported as **0.51% daily (one-way), about 128% a year**, an upper bound because trades can net. The paper compares this with 2.44% a year in costs for the highest-turnover mutual-fund quintile (Chalmers–Edelen–Kadlec). The text uses 735 days and the table 757.

## Robustness / caveats

- **Inference.** The complementary-image $t$-statistics (50–60) assume independent trades. Overlapping 5-day windows, common stocks and common dates call for clustering or calendar-time aggregation; only Tables 8–9 provide the latter. With six years of data, the out-of-sample period is one three-year window (1994–96, a strong bull market).
- **Look-ahead in the risk adjustment.** Factor loadings use the calendar year *ending* in the trade month, so the benchmark (not the ranking) uses some future data. This is acceptable for skill inference, but a live version needs strictly past betas.
- **Survivorship.** No second-half activity requirement is imposed. The authors argue survivorship cannot create persistence but could inflate mimic-strategy magnitudes.
- **Inside information** is addressed only indirectly: excluding small caps, a no-repeat filter, and persistent losers. The no-repeat test removes the top decile's positive alpha, which weakens the claim that winners are not insiders.
- **Internal inconsistencies.**
  - Sample end: Table 1 says Dec 1996, the text Nov 1996, and Table 7 labels the formation period "1990–1993".
  - Table 3/4 captions say "average daily raw return" for 5-day returns.
  - Table 5 is in quintiles but labels the spread "10 − 1" and promises "simple and portfolio" $t$-statistics while showing one.
  - The conclusion's "bottom 10% lose 50 to 100 bp a week" matches neither Table 4 (41–48) nor Table 3 (136–145).
  - The intro says results control for "liquidity", but no liquidity factor is used; liquidity is handled only by the small-cap exclusion and the spread diagnostics.
  - The abstract's "top decile earns about 6% a year" is the top decile's own 3.38% per position, annualized. The intro's "about 6%" is the top-minus-bottom spread, 3.14%. The two are conflated.

## Critique

- The headline evidence is credible because it is **chronological and calendar-time** (Tables 4, 7, 9). The complementary-image numbers are not economic magnitudes and should not be quoted as such.
- What persists most reliably at short horizons is **bad** selection. The negative deciles and the 5-day results fit herding and attention-driven buying (high abnormal volume) more than positive skill. At long horizons it is the opposite: only the top two deciles show alpha. The paper's two horizons tell different stories about which tail carries the information.
- The 7.5% mimic alpha has HML exposure of 0.31 and a positive loser leg (7.0%). A benchmark that includes retail-flow or liquidity factors, or simply a 1994–96 large-cap growth/value regime effect, could absorb part of it. No 5-factor or liquidity-factor check is run.
- The $p$-value ranking blends mean and precision. Households with many trades are easier to classify, so "skill" partly reflects trade count, despite the paper's claim that the $p$-value is unaffected by the number of trades.

## Relevance for practice

- **Order-flow alpha.** Identity-tagged retail flow carries information. The strongest *short-horizon* signal is **fading persistent losers** (high abnormal volume, crowd-following buys). The strongest *holding-period* signal is **following persistent winners**. This is a design template for brokers, PFOF wholesalers or social-trading platforms that see account-level history (the paper cites Marketocracy, Covestor and similar sites). An outside investor cannot implement it.
- **Implementation.** Use rolling, strictly past rankings with minimum-history filters. Weight by household position counts, exclude microcaps, and hold for the mimicked household's own holding period to keep turnover near 100–130% a year. Expect gross alphas to be partly common retail and HML exposure. Re-check the annualization before sizing.
- **Investor advice.** The evidence does not say the typical household should trade. Only the top 10–20% show positive alpha. Losers persist, and in the authors' framing past performance is a proxy for financial naiveté. The authors' suggestion that trading at a loss can be rational learning is speculative.
- **Related library items.** "Day trading for a living?" (Chague–De-Losso–Giovannetti 2020, `Finance/retailinvesting_2020a.pdf`), on a cohort of Brazilian equity-futures day traders, the large majority of whom lose money, persistence notwithstanding. Cohen–Polk–Silli "Best Ideas" and Verbeek–Wang (2013) on copycat funds: mimicking disclosed conviction or holdings of skilled professionals. Background: Barber–Odean (2000), Kaniel–Saar–Titman (2008), Kelley–Tetlock (2013), Seru–Shumway–Stoffman (2010).
