# Better than the original? The relative success of copycat funds

**Marno Verbeek, Yu Wang · 2013 · *Journal of Banking & Finance* 37, 3454–3471 (DOI 10.1016/j.jbankfin.2013.04.024) · 18 pp. · Source file `Finance/BestIdeas_VerbeekWang_2013.pdf` ([PDF](../../Finance/BestIdeas_VerbeekWang_2013.pdf)) · Data: CRSP survivor-bias-free MFDB + Thomson CDA/Spectrum S12 holdings + CRSP stock files, linked via MFLINKS; 3,046 active US domestic equity funds, Jan 1985–Dec 2008**

*Page references are journal pages (PDF page = journal page − 3453).*

## Claim / contribution

- Build a hypothetical **copycat** for every active fund. It buys the fund's last disclosed stock holdings 60 days after the snapshot date, holds the share counts fixed, and rebalances at the next disclosure. It charges modeled trading costs plus a 20 bp/yr expense ratio.
- **On average copycats roughly match their targets net of all costs.** Net copycat minus net fund is +0.02%/month ($t=1.67$). The match comes from fees, not from better stock returns. After its own trading costs and before expenses, the copycat *loses* 0.07%/month to the fund's gross return.
- **Big cross-sectional dispersion.** Copying funds with *representative* disclosures (low tracking error vs a DGTW holdings benchmark), past *losers*, *low* Return Gap or *low* Active Share beats the target. Copying past winners, high Return Gap or high-tracking-error funds loses to the target.
- **2004 SEC rule (mandatory quarterly disclosure, 60-day lag).** After 2004 the copycat–target gap becomes much less volatile and disclosures become more representative. The average gain is significant only among funds that existed both before and after the rule.
- Policy reading: disclosure lets free-riders get the fund's research without paying its fees. The paper does not observe actual copycat flows or measure any harm to incumbent shareholders.

## Setup

**Sample (Appendix A).** Objective-code screens on Lipper/Wiesenberger/Strategic Insight codes, with missing codes allowed. The TFN objective must be aggressive growth, growth, growth & income, unclassified or missing. Funds must average 80–105% in common stocks. Index funds are dropped by name keywords (INDEX, INDX, S&P, ISHARES, MSCI, …) plus a manual pass that also removes sector, international, tax-managed, balanced and similar funds. Pre-inception observations, funds with TNA < \$5m and funds with fewer than 10 stocks are excluded. MFLINKS links about 92% of the target universe. For multi-class funds the class with the longest valid history over the whole sample is kept (ties go to the lowest CRSP ID). More than 90% of sample funds have several share classes. This is an ex-post choice and not point-in-time. Table 1: mean TNA \$875.7m (median \$107.5m), expense ratio 1.30% (median 1.20%), turnover 91.6% (median 67%), 95.06% in stocks, age 12.6 yrs (median 7.75). Holdings tilt small (size quintile score 2.23), growth (B/M score 2.71) and momentum (score 3.11).

**Copycat gross return.** Let $N^j_{i,t-s}$ be split-adjusted shares from the most recent snapshot usable at $t$:
$$\tilde w^j_{i,t-1}=\frac{N^j_{i,t-s}P_{i,t-1}}{\sum_k N^j_{k,t-s}P_{k,t-1}},\qquad GR^j_t=\sum_i\tilde w^j_{i,t-1}R_{i,t}.$$
Weights drift with prices between disclosures (buy-and-hold, not monthly rebalancing to the reported weights). The snapshot date is RDATE. Public availability is *assumed* to be RDATE + 60 days for every fund. Actual filing dates are not used. Non-stock sleeves follow the fund's CRSP asset mix: bonds and preferreds earn the Lehman Aggregate, and cash and other assets earn T-bills.

**Trading costs** follow the Keim–Madhavan fit as re-estimated by Wermers (2000) and Kacperczyk–Sialm–Zheng (2008). Costs are in % of trade value:
$$C^B=1.098+0.336D^{Nasdaq}+0.092\,Trsize-0.084\ln(mcap)+13.807/P,$$
$$C^S=0.979+0.058D^{Nasdaq}+0.214\,Trsize-0.059\ln(mcap)+6.537/P,$$
where $Trsize$ is the trade's dollar value divided by market cap and mcap is in \$000s. Trades are the changes between consecutive snapshots. The copycat is assumed to have the **same AUM as the target**. Costs are divided by beginning stock-portfolio value, winsorized at 1%, and spread evenly over the months since the previous disclosure. Footnote 8: copycats at 25–100% of target size change trading costs only in the second decimal place. **Expenses:** 20 bp/yr, the 2002 Vanguard Total Stock Market Index fund ratio, following Frank et al. (2004).

**Fund gross return** is net return plus expense ratio/12. This figure is still *after* the fund's own trading costs, so "gross" means different things for the fund and the copycat. Net returns exclude loads, which favors the fund.

**Representativeness ("tracking error").** Each held stock is mapped at the snapshot to one of 125 DGTW portfolios (size × FF48-industry-adjusted B/M × momentum, formed each June). At disclosure date $t$ (= snapshot + 2 months):
$$TE^j_t=\sigma\Big(\tilde R^j_{t-s}-\sum_i\tilde w^j_{i,t-2}\tilde R^{b_i}_{t-s}\Big),\quad s=0,\dots,4,$$
which covers the 3 months before and 2 months after the snapshot. It is a 5-observation standard deviation, so it is noisy. It mixes interim trading, window dressing and pumping, within-style stock selection and market volatility. Cross-sectional kurtosis is about 10.

**Sorts.** At the end of Feb/May/Aug/Nov, funds are ranked into deciles and held 3 months. Constituent copycats still update on new disclosures. Decile series are equal-weighted and reported as raw means and Carhart alphas. Plain $t$-statistics are used; the paper gives no HAC details.

## Main results

**Average performance (Tables 2–3; annual figures compounded from equal-weighted monthly means).**

| | % per year |
|---|---:|
| CRSP VW market | 11.35 |
| Fund net / expense ratio | 10.33 / 1.26 |
| Copycat gross / trading cost / net | 11.44 / 0.64 / 10.52 |

| Copycat − fund (% per month) | Diff. | $t$ |
|---|---:|---:|
| Copycat gross vs fund gross | −0.010 | −1.19 |
| Copycat after TC vs fund gross | −0.070 | −5.54 |
| Copycat after 20 bp vs fund net (ignoring TC) | +0.073 | 6.15 |
| Copycat net vs fund net | +0.020 | 1.67 |

- Stale holdings reproduce the fund's gross return before copycat costs, which implies that the average fund's interim trading roughly pays for its own execution. Footnote 14: Fama–French three-factor and Carhart risk adjustment gives "very similar" results (not shown).
- **Seasonality (Fig. 1).** The four months around the turn of the year show significantly positive copycat outperformance; most other months are insignificant or negative. Tracking error is highest for first-quarter disclosures, consistent with Q1 window dressing (Moskowitz), and lowest for November disclosures.

**Disclosure frequency (Table 4).** Quarterly vs semi-annual copying (weights up to 8 months old): gross 11.44% vs 11.34%, a difference of 0.11 ($t=2.39$), mostly earned in month 4. Trading costs are 0.64% vs 0.54%, a difference of 0.10 ($t=21.48$). After trading costs both earn **10.74%**, a difference of 0.01 ($t=0.13$). Fresher information is worth about what it costs to trade on. Annual updating is significantly worse than semi-annual (footnote 15).

**2004 rule (Table 5; % per month, s.d. in parentheses).**

| Sample | Net diff. before → after | Change ($t$) | TE before → after (change, $t$) |
|---|---|---:|---|
| All funds | 0.01 (0.22) → 0.04 (0.07) | 0.02 (1.26) | 1.83 → 1.21 (−0.62, −12.07) |
| 1,601 survivors through 2004 | −0.02 (0.19) → 0.04 (0.08) | 0.05 (3.37) | 1.74 → 1.18 (−0.55, −11.25) |
| 241 prior frequent reporters (≥3.5 reports/yr) | −0.03 (0.25) → 0.03 (0.12) | 0.06 (2.74) | 1.65 → 1.17 (−0.48, −9.46) |

Levene tests reject equal variances everywhere ($F$ 13–39). Fig. 2 shows the TE decline starting around 2001, about 1% in 2004–07, and surviving orthogonalization to market volatility. The most volatile relative-performance periods (1988, 1991–93, 2000–03) coincide with low representativeness.

**Determinants of TE (Table 6; panel with time effects, fund-clustered $z$).** Spec 1: past 12-month Carhart alpha 0.09 (5.20), turnover 0.02 (2.61), expense ratio 0.03 (3.78), log TNA 0.05 (1.46), fund age −0.08 (−3.20), new money growth −0.02 (−80.94), market volatility 0.08 (17.65), Active Share 0.14 (2.25), Return Gap 0.04 (2.16); $R^2$ 23.15%. Spec 2 adds past alpha², 3.80 (1.99). Better recent performers, high-turnover, high-fee, young and outflow funds disclose less representative holdings.

**Cross-section (Tables 7–10; % per month, $t$ in parentheses; D1 = lowest characteristic).**

| Sort | Copycat net − fund net, D1 | D10 | D10−D1 | Carhart D10−D1 |
|---|---|---|---|---|
| Tracking error (T7) | +0.05 (5.46) | −0.03 (−0.72) | −0.08 (−2.40) | −0.07 (−1.89) |
| Past 12-m market-adj. return (T8) | +0.09 (3.23) | −0.11 (−3.79) | −0.20 (−5.21) | −0.23 (−5.54) |
| Past Return Gap (T9) | +0.11 (4.21) | −0.16 (−5.15) | −0.27 (−7.11) | −0.21 (−5.95) |
| Active Share, 1990–2006 (T10) | +0.07 (4.90) | −0.03 (−0.91) | −0.09 (−2.72) | −0.13 (−3.54) |

- **Tracking error.** Copycat trading cost rises from 0.03% (D1) to 0.12% (D10)/month, tracking the funds' net turnover. Copycat D1 earns 0.99%/month net, above every decile's fund net return (max 0.98). But its Carhart alpha is −0.01 ($t=-0.30$). The high-TE funds themselves have a net Carhart alpha of −0.23 ($t=-2.22$). Fig. 3: the 2004 improvement is concentrated in D10.
- **Past performance.** Funds show persistence: D10−D1 net 0.56 ($t=2.18$). Their copycats show 0.36 ($t=1.36$). Under Carhart, the funds' spread collapses to 0.03 ($t=0.20$), so the persistence is momentum. The winner copycat earns 1.02%/month raw ("beats 9 of 10 fund deciles"), but its net Carhart alpha is −0.17 ($t=-1.82$), against −0.04 for the winner funds themselves. Copycat trading costs and fund expense ratios are similar in size and both U-shaped across deciles. Sorting on past Carhart alpha gives "very similar" results.
- **Return Gap.** High-gap funds earn the most net (1.09 vs 0.94; D10−D1 0.14, $t=1.97$), but that value comes from interim trades the copycat cannot see. Low-gap funds destroy value between snapshots, so copying them helps.
- **Active Share.** The relative loss is largest in deciles 8–9 (−0.08, −0.05), not 10. The high-minus-low copycat net Carhart alpha is −0.22 ($t=-2.12$).

## Robustness / caveats

- **Timing is assumed, not observed.** A uniform RDATE + 60 days is used for all funds. Before 2004, many quarterly snapshots in Thomson came from voluntary reports to CDA, shareholders or Morningstar, and it is not shown that individuals could get them at 60 days. The pre-2004 frequent-reporter comparisons therefore rest on generous availability.
- **Costs.** A 1991–93 institutional cost model is applied over 1985–2008 at full target AUM. Costs are amortized over the interval, not charged at execution. There is no floor, flows are ignored, and taxes are not modeled. The 20 bp expense ratio is a best case for a bespoke fund-sized replicator. Higher fees shift every net comparison one-for-one, as the authors note.
- **Inference.** Plain $t$-tests on equal-weighted decile series, many sorts, and no multiple-testing control. Several headline spreads are only marginal under Carhart (TE: $t=-1.89$).
- **Reproducibility gaps.** No reusable list of manual exclusions; delisting handling unstated; $Trsize$ scaling (fraction vs %) not pinned down; no filing dates.

## Critique

- **Abstract overstates.** (i) "Relative success increased significantly after 2004" holds only for the survivor subsamples. The full-sample change is 0.02 ($t=1.26$). (ii) "Significantly better than the vast majority of mutual funds" is a raw-return ranking. No copycat portfolio in Tables 7–10 has a significantly positive net Carhart alpha, and the winner copycat's is −0.17. (iii) Copycats on average (10.52%) trail the VW market (11.35%) by more than a 20 bp index fund would. Matching an active fund is a low bar.
- **The variance drop after 2004 is partly mechanical.** The s.d. is that of an *equal-weighted cross-fund average*. The fund count grows from 300 (1985) to about 1,600–1,700 (2001–07), so idiosyncratic copycat–fund noise averages out more. Levene tests do not address this. The survivor panel helps but does not fix composition over time.
- **TE is close to a turnover/volatility proxy.** Its regressors (turnover, market volatility, Return Gap) overlap mechanically with its construction. The D1–D10 relative-return spread is driven by copycat trading costs (0.03 → 0.12) more than by information loss: the gross differences are flat and insignificant across deciles.
- **Table 6 oddities.** Adding past alpha² *lowers* $R^2$ (23.15% → 21.79%), which is impossible for nested OLS on the same sample. So either the samples differ or a within-$R^2$ is reported. A $z$ of −80.94 on a −0.02 coefficient is implausible. The text reads fund age as "more experienced managers tend to manipulate", the opposite of the negative coefficient.
- **Text/table mismatches.** The Return Gap is defined as fund minus holdings return in §5.2, but the Table 6/9 captions define it the other way round. The results (high-gap funds earn more, copycats lag them) fit the §5.2 sign. The text quotes three-factor numbers ("0.09% per year" for high-gap funds; −0.26% for high Active Share) that are not in the Carhart tables.
- **Insight on turn-of-year gains.** Copying stale September holdings around December–February plausibly captures the January rebound of stocks that funds sold for tax-loss or window-dressing reasons in Q4. This fits the Q1 TE spike. The paper does not test it.

## Relevance for practice

- **Holdings-based replication.** Stale 13F/N-PORT holdings capture most of an average fund's gross return, so the value of active management that disclosure leaks is roughly the fee. To beat the *target*, copy low-turnover, low-TE, low-Return-Gap funds. To beat the *market* you need a separate alpha signal. The paper's copycats deliver none after Carhart, and winner-copying is a cheap momentum tilt (Wermers 2003).
- **Signal construction.** Use actual filing dates. Model costs at your own scale, not the target's. Benchmark against Carhart/DGTW, not against fund net returns. Expect quarterly updating to pay only about its own trading cost.
- **Allocators.** High Return Gap and high Active Share funds are the ones whose value is *not* replicable from disclosures, which is the case for paying their fees. Low-gap, high-expense funds are the easiest to replace.
- **Related.** Frank, Poterba, Shackelford & Shoven (2004), copycats of 20 high-expense funds. Kacperczyk–Sialm–Zheng (2008), Return Gap. Cremers–Petajisto (2009), Active Share. Parida–Teo (2011), the 2004 rule hurt past winners. [[Best Ideas (BestIdeas_CohenPolkSilli_2010.pdf)]]: copying only top-conviction positions rather than the whole portfolio.
