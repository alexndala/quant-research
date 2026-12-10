# Country versus Region Effects in International Stock Returns

**Robin Brooks (IMF), Marco Del Negro (FRB Atlanta) · 2004 (WP 2002-20b, Aug 2004 revision) · Federal Reserve Bank of Atlanta Working Paper · Source file `Finance/[Brooks, Del Negro] - Country versus Region Effects in Internatinal Stock Returns 2002.pdf` · monthly USD total returns, 9,679 stocks, 42 developed and emerging markets, 40 Datastream Level-4 industries, Jan 1985–Apr 2003**

A short note (8 pages of text, one table, two figures). JEL G11, G15.

## Claim / contribution

- The Heston–Rouwenhorst (HR, 1994) "pure country effects" are not atomic. They contain a large common regional component.
- The paper splits each HR country effect exactly into a **region effect** and a **within-region country effect**.
- Headline: about **half** (52%) of the return variation that HR attributes to country effects is region effects. The rest is within-region country heterogeneity.
- Investor reading: diversifying across countries within one region (e.g., a Dutch investor staying inside Europe) gives about half the risk reduction of diversifying globally across regions.
- The result is similar in developed and emerging markets.

## Setup

**Model.** Each month, a market-cap-weighted cross-sectional dummy regression with five components: a common factor $\alpha$, global industry effects $\beta_j$, region effects $\lambda_s$, within-region country effects $\pi_{k_s}$, and a firm residual $e_i$:

$$R_i=\alpha+\sum_{j=1}^{J}\beta_j I_{ij}+\sum_{s=1}^{S}\lambda_s M_{is}+\sum_{s=1}^{S}\sum_{k_s=1}^{K_s}\pi_{k_s}C_{ik_s}+e_i \tag{1}$$

$I_{ij}$, $M_{is}$, $C_{ik_s}$ are industry, region and (within-region) country dummies. Identification restrictions, with $w$ the cap shares:

$$\sum_j w_j\beta_j=0 \;(2),\qquad \sum_s w_s\lambda_s=0 \;(3),\qquad \sum_{k_s=1}^{K_s} w^s_{k_s}\pi_{k_s}=0 \text{ for each } s \;(4).$$

**Nesting property (as stated by the authors).** Under (2)–(4), model (1) extracts the same variation as HR. The region effect $\lambda_s$ equals the cap-weighted mean of the HR country effects $\gamma_k$ in region $s$, and $\pi_k=\gamma_k-\lambda_{s(k)}$. So the decomposition is an exact re-parameterization of the HR country block.

*My note:* this means one can run plain HR and then compute $\lambda_s=\sum_{k\in s}(w_k/w_s)\gamma_k$ and $\pi_k=\gamma_k-\lambda_{s(k)}$. Because $\sum_{k\in s}w_k\pi_k=0$, the region and within-region components are orthogonal in the cap-weighted cross-section, so their explained variances add.

**Regions.** Six MSCI-based regions (footnote 2), developed vs emerging within Americas, Asia, Europe:

| Region | Countries |
|---|---|
| Developed Americas (2) | US, Canada |
| Emerging Americas (6) | Argentina, Brazil, Chile, Colombia, Mexico, Peru |
| Developed Asia (5) | Australia, Hong Kong, Japan, New Zealand, Singapore |
| Emerging Asia (8) | Malaysia, South Korea, Thailand, Philippines, Taiwan, India, Indonesia, China |
| Developed Europe (17) | UK, France, Germany, Italy, Austria, Belgium, Denmark, Ireland, Netherlands, Norway, Spain, Sweden, Switzerland, Finland, Greece, Portugal, Luxembourg |
| Emerging Europe (4) | South Africa, Turkey, Poland, Czech Republic |

**Data.** Monthly USD total returns, 9,679 stocks, 42 markets, Jan 1985–Apr 2003. Descriptive statistics and representativeness are deferred to the companion paper (Brooks–Del Negro, *JEF*, "The Rise in Comovement across National Stock Markets: Market Integration or IT Bubble?").

**Metrics.**
1. Median pairwise correlations of HR country effects, world vs within region (Table 1A), from Sep 1993, when all countries are in the panel.
2. $R^2$ lines (Figure 1, 2-year lagged moving averages): full HR; HR country effects only (industry coefficients set to zero, not re-estimated); region effects only from model (1) (within-region country and industry set to zero).
3. The **$R^2$ ratio** $=R^2(\text{region only})/R^2(\text{region + within-region})$, averaged over full sample, first two years, last two years (Table 1B). Monthly variance via the delta method. Test of change: $t=(x_2-x_1)/\sqrt{\operatorname{Var}(x_1)+\operatorname{Var}(x_2)}\sim N(0,1)$.
4. HR-style diversification curves (Figure 2): average variance of value-weighted portfolios with 1–40 stocks, as % of average single-stock variance.

## Main results

**Region structure inside HR country effects (Table 1, Panel A; median correlations, %).**

| | All markets | Mature | Emerging |
|---|---:|---:|---:|
| World | 6.79 | 12.86 | 12.38 |
| Europe | 21.61 | 25.29 | 16.70 |
| Asia | 15.42 | 19.76 | 17.84 |
| Americas | 20.16 | 39.36 | 30.94 |

- World median 6.8% vs 15.4–39.4% within regions (text says "16.7 to 39.4"; the table's Asia/all-markets cell is 15.42, so the text range picks the subgroup cells).
- Developed Americas has only two markets, so 39.36% is just the US–Canada correlation.

**Region share of the country block (Table 1, Panel B; $R^2$ ratio, %).**

| Specification | 1985.1–2003.4 | 1985.1–1986.12 | last 2 years | p-value of change (%) |
|---|---:|---:|---:|---:|
| All markets | **52.30** | 58.95 | 45.85 | **1.14** |
| Excl. Developed Americas | 47.61 | 53.86 | 42.38 | 3.23 |
| Mature markets | 51.23 | 56.53 | 49.36 | 23.84 |
| Emerging markets | 48.16 | 78.77 | 35.58 | 14.92 |
| USD returns, equal weight | 35.53 | 41.02 | 35.21 | 22.08 |
| Local-currency returns, equal weight | 31.14 | 30.10 | 33.27 | 54.63 |

- Cap-weighted, all markets: 52% on average, falling from 59% to 46% (p ≈ 1%). The shift is toward within-region country shocks.
- Not a US artifact: excluding Developed Americas gives 48%.
- Mature (51%) and emerging (48%) are similar. Neither shows a significant decline; the EM drop (79%→36%) is large but p ≈ 15%.
- Equal weighting lowers the share to 36% (USD) and 31% (local currency). Region effects remain material.

**Time path (Figure 1).**
- The well-documented decline in HR country-effect $R^2$ (L'Her et al. 2002) is driven largely by the decline in region effects.
- Region effects alone explain 15% of return variation in the first two years and 5.52% in the last two years.

**Diversification (Figure 2; full sample, value-weighted).**

| Portfolio | Variance as % of average stock |
|---|---:|
| Within country (across industries) | ≈ 20 |
| Within region (across countries and industries) | ≈ 15 |
| Global | ≈ 10 |

The within-region line sits about halfway between within-country and global. Country→region and region→global each remove about 5 points of variance. The authors read this as visual confirmation that region and within-region country effects matter about equally. Footnote 3: the figure uses full-sample variances, so it shows the time-average split, not the late-sample one.

## Robustness / extensions

- Excluding Developed Americas (US dominance): 47.6% vs 52.3%.
- Mature vs emerging subsamples: 51.2% vs 48.2%.
- Equal weighting (USD): 35.5%. Equal weighting with local-currency returns: 31.1%, with no time trend (p = 55%).
- Background (footnote 1): Cavaglia, Brightman and Aked (2000) find industry effects overtook country effects. The companion JEF paper argues much of that rise may be temporary and driven by IT-bubble sectors. This paper does not revisit the country-vs-industry race.

## Limitations and critique

**Inconsistencies in the manuscript.**
- The data end in April 2003, but Table 1A is labeled "1993.9–2004.4" and the text says correlations run "to April 2004". The last column of Table 1B is labeled "2001.5–2004.4", yet the full-sample column ends at 2003.4. Most likely 2003.4 is meant (a 24-month window from 2001.5 ends at 2003.4).
- The text gives the within-region correlation range as 16.7–39.4%, while Table 1A has 15.42% for Asia/all markets.
- Notation: restriction (3) has upper index "s" in the typeset sum where $S$ is meant; the reference is spelled "Green (1993)" (Greene).

**My critique.**
- Inference is thin. The t-test treats the two 2-year averages as independent and uses delta-method monthly variances. It does not say how serial correlation of monthly $R^2$ ratios within each window is handled. The p-values are likely optimistic.
- The paper reports no standard errors for the full-sample ratios. It gives no Figure 1 numbers beyond the 15% and 5.52% endpoints, and no sensitivity to the region taxonomy (e.g., South Africa in "Emerging Europe", Japan dominating Developed Asia, ex-Japan runs).
- Emerging-market countries enter the panel at different dates (the full panel exists only from Sep 1993). Early-sample EM ratios (78.8%) rest on few markets, so composition and integration effects are mixed together.
- The ratio is a share of the country block only. The paper does not report how large the country block is relative to industry effects in each subsample. So "half of country" can mean very different absolute amounts of risk.
- This is variance attribution only. There are no return premia, no forecasting, no economic drivers of region effects (trade, monetary union, common risk appetite), and no optimized portfolios.
- The sample ends in 2003. EMU deepening, the GFC and China's index inclusion are out of sample, so the 50/50 split is a period-specific calibration. The nesting itself holds in any sample.
- Monthly frequency only. The split may differ at daily or quarterly horizons.

## Practical relevance for a quant PM

- **Risk-model design.** A country-only factor layer mixes regional and idiosyncratic country risk. A region layer with within-region country factors constrained to be cap-weighted mean-zero (restriction (4)) is an exact re-parameterization. It costs nothing in fit and makes active risk easier to read.
- **Attribution of country bets.** Over this sample, about half of a typical country bet's variance is regional. A long-periphery/short-core Europe overlay that is not region-neutral is partly a Europe-wide bet. Split overlay P&L and risk into $\lambda$ (region) and $\pi$ (within-region) parts, and budget them separately.
- **Allocation.** In this sample, staying within one region captures roughly half of the variance reduction available from going global. Adding another market in the same region diversifies less than adding a market in another region.
- **Time variation.** The region share and region $R^2$ fell sharply into the early 2000s. Covariances estimated on 1980s data would overstate how much regional diversification is worth later. Re-estimate the ratio on your own universe with rolling windows.
- **Weighting choice matters.** Cap-weighted results (52%) are the relevant ones for benchmark-like books. Equal-weighted results (31–36%) are closer to the typical small stock.
- **Emerging markets.** Do not model EM as purely country-specific. The regional share is about as large as in developed markets.
