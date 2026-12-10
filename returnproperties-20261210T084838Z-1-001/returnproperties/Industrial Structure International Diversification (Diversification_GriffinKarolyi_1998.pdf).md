# Another Look at the Role of the Industrial Structure of Markets for International Diversification Strategies

**John M. Griffin (Arizona State) & G. Andrew Karolyi (Ivey, Western Ontario) · working-paper version September 1997 (file dated 1998) · Source file `Finance/Diversification_GriffinKarolyi_1998.pdf` · Dow Jones World Stock Index: 25 countries, 66 industries (9 sectors), >2,400 stocks, weekly Wednesday-to-Wednesday returns Jan 1992–Apr 1995; Datastream sample of 577 stocks, Jan 1993–Apr 1995**

*Note: the PDF contains text through Table 2 only. Tables 3–4 and Figures 1a–1b are missing; their numbers below come from the paper's text.*

## Claim / contribution

- Re-examines Roll (1992) vs Heston–Rouwenhorst (1994): how much of the gain from international diversification comes from countries having different industry mixes?
- Confirms Heston–Rouwenhorst: industrial composition explains **less than 4%** of the variance of country index returns in excess of the world market.
- Finer industries (66 instead of 9) raise pure industry variance about 3.4×, but country effects still dominate about 4:1.
- New finding: **traded-goods industries** have larger pure industry effects (about 85% of index variance) than non-traded industries (about 70%).
- For investors tilted toward tradables, ignoring industry structure can impair diversification.

## Setup

**Background.**
- Roll (1992): daily data on 24 country indices (1988–1991); industry factors explain about 40% and FX about 23% of index volatility.
- Heston–Rouwenhorst (1994): Roll's industry factors contain country effects because no country dummies are used. With monthly returns on 7 industries × 12 European countries (1978–1992), industrial composition explains <1% of the differences in national index volatility.

**Data.**
- Dow Jones World Stock Index from 31 Dec 1991, value-weighted country×industry indices.
- Firms are assigned to industries by line of business, revenue-weighted for multi-line firms, with consistent rules worldwide. Indices are screened for investability.
- Coverage (Table 1): the US is in 64 industries (713 firms) and Japan in 54 (514). Norway, Finland, Ireland and Mexico are in fewer than 10 industries. More than half of the 66 industries cover at least 9 countries.
- Some industries are thin: Savings & Loans (1 country); Health Care, Pipelines, Plantations (2); Semiconductors, Cosmetics, Railroads, Advertising (3).
- Traded-goods industries follow Bodnar–Gentry (1993), 26 of 66: e.g. Food, Chemicals, Paper, Steel, Oil, Textiles, Autos, Pharma, Computers, Semiconductors, Coal, Mining, Tobacco.

**Why weekly.** Non-synchronous trading hours bias daily cross-market comovement downward. The authors say daily data "may tend to only capture around half of the industry specific variation". Weekly returns are a partial fix.

**Model (eq. 1), estimated by WLS each week** across the country×industry index cross-section:
$$R_{ic}=\alpha+\sum_{j=1}^{66}\beta_j I_{ij}+\sum_{k=1}^{25}\gamma_k C_{ik}+e_{ic},\qquad \sum_j w_j\beta_j=0,\ \ \sum_k v_k\gamma_k=0,$$
where $w_j,v_k$ are world value weights (Kennedy 1986).
- Under these constraints $\hat\alpha$ is the value-weighted world market return, $\hat\beta_j$ is the pure industry effect and $\hat\gamma_k$ is the pure country effect.
- Running WLS on condensed index data is claimed to equal WLS on the individual stocks, because all regressor dispersion is between groups (Kmenta; Haitovsky). The proof is "available on request".

**Decompositions.**
$$R_{c}=\hat\alpha+\sum_i x_{c,i}\hat\beta_i+\hat\gamma_c,\qquad R_{j}=\hat\alpha+\sum_k \phi_{k,j}\hat\gamma_k+\hat\beta_j,$$
where $x_{c,i}$ is the cap share of industry $i$ in country $c$ and $\phi_{k,j}$ is the cap share of country $k$ in industry $j$. Time-series variances of the "pure" and "cumulative" components are compared. The table ratios divide by the variance of the index return in excess of the world market.

## Main results

**Table 2 (9 sectors, USD weekly, %²/week).**

| Country | Pure country var | Cum. industry var | Industry ratio |
|---|---|---|---|
| US | 1.508 | 0.010 | 0.01 |
| Netherlands | 1.990 | 0.137 | 0.07 |
| UK | 2.301 | 0.017 | 0.01 |
| Japan | 5.875 | 0.017 | 0.00 |
| Switzerland | 3.158 | 0.182 | 0.06 |
| Italy | 15.732 | 0.157 | 0.01 |
| Finland | 17.944 | 0.110 | 0.01 |
| Thailand | 19.358 | 0.208 | 0.01 |
| Mexico | 30.877 | 0.075 | 0.00 |
| **Mean (median), 25 countries** | **8.042 (5.780)** | **0.087 (0.075)** | **0.02 (0.01)** |

- The pure-country ratio averages 1.01, so country excess returns are almost entirely pure country effect.
- Mexico's country variance is about 20× the US.
- The 2% industry share compares with 7.1% in Heston–Rouwenhorst (value-weighted).

| Sector | Cum. country var (ratio) | Pure industry var (ratio) |
|---|---|---|
| Basic | 0.029 (0.05) | 0.556 (0.93) |
| Independent | 1.006 (0.63) | 0.658 (0.41) |
| Cyclical | 0.046 (0.20) | 0.261 (1.14) |
| Energy | 0.458 (0.24) | 1.614 (0.86) |
| Finance | 0.177 (0.18) | 0.741 (0.75) |
| Industrial | 0.273 (0.67) | 0.231 (0.56) |
| Non-cyclical | 0.226 (0.23) | 0.674 (0.69) |
| Technology | 0.095 (0.09) | 0.869 (0.87) |
| Utilities | 0.166 (0.22) | 0.732 (0.96) |
| **Mean (median)** | **0.275 (0.177); 0.28 (0.22)** | **0.704 (0.674); 0.80 (0.86)** |

Mean pure-country to pure-industry variance is 8.042/0.704 ≈ **12:1**. The authors attribute the gap vs Heston–Rouwenhorst to emerging and Asian markets (Mexico, Thailand, Hong Kong, Malaysia).

**Table 3 (66 industries; from text).**
- Pure country variance about 8.02.
- Cumulative industry variance for country indices about 0.187, roughly 4% of country excess variance.
- Pure industry variance 2.416 vs cumulative country 1.019 for industry indices.
- Country:industry ratio about **4:1**.
- Pure industry share is below 40% for Real Estate, Overseas Trading, Conglomerates, Plantations and Factory Equipment. It is close to 100% for Autos, Computers, Electric Utilities, Office Equipment and Semiconductors.
- Some high ratios (Health Care, Pipelines, S&Ls: ≤3 countries) are attributed to estimation error and poor firm diversification.

**Local currency (unreported).** Industry-effect variances are nearly unchanged. Country effects are smaller. The industry share of country indices stays around 4%. The authors read USD returns as an unhedged investor and local returns as one hedged against nominal FX. Both still contain a currency premium (Dumas–Solnik).

**Table 4: traded vs non-traded (from text).**

| | Traded | Non-traded |
|---|---|---|
| Pure industry var, mean (median) | 2.764 (1.988), ≈85% of total | 2.189 (1.596), ≈70% |
| Cum. country var, mean (median) | 0.751 (0.727), ≈15% | 1.194 (0.849), ≈30% |
| Pooled F-statistics | 1.59 (cum. country), 0.79 (pure industry) | |

- Of the five highest pure-industry ratios (>99%), all are traded except Electric Utilities.
- Of the five lowest (<45%), all are non-traded except Factory Equipment.

**Diversification limits (Section 5, Figures 1a–1b).** The authors take one stock per country×industry cell with full Datastream history: 577 stocks, Jan 1993–Apr 1995. Average weekly local-currency variance is 21.67 %². Each limit is the average pairwise covariance as a fraction of average stock variance.

| Strategy | 9 sectors | 66 industries |
|---|---|---|
| Across industries, within one country | 21.9% | 21.75% |
| Across countries, within one industry | 8.4% | 8.14% |
| Unrestricted (different country and industry) | 7.06% | 7.11% |

- Cross-country diversification within an industry gets close to the global floor.
- Cross-industry diversification within a country does not.
- For comparison, Solnik (1974) found that US investors could diversify down to about 27% of average stock risk domestically and about 11% internationally.
- Unreported, G-6 traded-goods industries: the within-industry cross-country limit is **10.9%** vs a 6.4% global limit within those industries. For non-traded industries, same-industry and different-industry cross-country covariances are almost equal.

## Robustness / extensions

- Industry granularity: 9 vs 66 groups gives the same qualitative conclusion.
- Currency: USD vs local currency gives the same conclusion (unreported).
- Traded/non-traded and G-6/emerging splits of the diversification limits are unreported. The authors note these splits interact, since emerging markets have a higher share of traded-goods industries (fn. 12), and call these findings "preliminary".

## Limitations and critique

- **Short sample.** About 3.3 years (about 170 weekly cross-sections). Variance estimates for thin industries are noisy, and time variation in integration cannot be studied, as the authors note.
- **Ratio definition is inconsistent.** The text defines the share as pure variance over (pure + cumulative). The table ratios divide by excess-return variance and exceed 1 (Cyclical 1.14, Germany 1.08). Pure and cumulative ratios also do not sum to 1 (Industrial 0.67 + 0.56 = 1.23). So the two components covary, and "share of variance" is not a clean decomposition. *(Own observation from Table 2.)*
- **F-tests.** The text says F = 1.59 and F = 0.79 "strongly reject" equal variances, but gives no degrees of freedom or p-values. An F of 0.79 that strongly rejects is hard to interpret without them. *(Own critique.)*
- **Classification inconsistency.** The introduction lists factory equipment as a non-traded example. Table 1 marks Factory Equipment (T), and Section 4.C treats it as the traded exception.
- **Date inconsistency.** Roll's sample is given as April 1988–March 1991 in the introduction and March 1988–April 1991 in footnote 4.
- **Daily robustness missing.** The authors say they evaluate sensitivity to daily returns, but no daily results are reported.
- **Design caveat.** Index-level WLS with cap weights lets the US and Japan dominate the industry factors. The equivalence proof with stock-level WLS is not shown.
- **Different samples.** The diversification analysis uses local currency and a different, survivor-conditioned sample (577 stocks with full history, one per cell) from the USD decomposition. It reports averages only, with no standard errors.
- **Traded/non-traded mapping** comes from Bodnar–Gentry and ignores financial linkages; banks are classed non-traded.
- The paper itself flags that the cross-sectional differences in industry effects partly reflect estimation error and poor diversification in thin cells.

## Practical relevance for a quant PM

- In early-1990s global equities, country factors were first-order. A global risk model needs country factors even with 60+ industries. Industry dummies cannot proxy for countries.
- Domestic industry tilts do not replicate foreign exposure: the industry mix explains about 2–4% of a country's excess variance.
- EM country factors are an order of magnitude larger than US/UK (Mexico 30.9 vs US 1.5 %²/week). Do not assume one common country-factor volatility.
- Industry risk matters most in tradables: energy, autos, semis, computers, pharma, metals. A resource-tilted "international" book (e.g. oil ADRs, global resources funds) diversifies less than its country count suggests: about 10.9% vs 6.4% in G-6 traded goods.
- Use cap-weighted sum-to-zero constraints so that the intercept is the world market and country and industry effects read as pure excess returns. This is the standard Heston–Rouwenhorst setup still used in global factor models.
- Treat the numbers as a 1992–95 calibration point. Later work found industry effects rising (late 1990s). The method and the tradability split are the durable parts.
