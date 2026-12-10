# The Role of Country and Industry Effects in Explaining Global Stock Returns

**Terry Marsh (UC Berkeley Haas), Paul Pfleiderer (Stanford GSB) · 1997 · unpublished mimeo (first draft June 15, 1997; revised Sept 16, 1997) · Source file `Finance/[Marsh, Pfleiderer] - Role of Country and Industry Effects in Explaining Global Stock Returns 1997.pdf` · Data: 2,839 stocks continuously in the Dow Jones Global Index (DJGI), 239 daily local-currency returns, July 10, 1996 – July 9, 1997; 29 countries, 68 industries / 9 market segments; second sample from the MSCI World Index (38 industries, 22 countries).**

## Claim / contribution

- Prior work (Heston–Rouwenhorst 1994, "HR"; Roll 1992) forces every stock to have unit exposure to its country and industry factor. The authors let loadings vary by stock.
- Target is the variance of **individual stock** returns, not of country indices.
- Headline: industry explains **20–30%** of the variance fitted by country + industry factors, and **about 7%** of the variance fitted by global + country + industry factors. HR's "<1%" is attributed mainly to measuring at the index level, where industry effects diversify away.
- Finer industry classifications do **not** explain more: DJGI 9 segments ≥ DJGI 68 industries; MSCI 38 industries > DJGI 68.
- Measuring returns in a common currency raises the country share by "about 15%".

## Setup

**Model 1 (HR / Roll, unit exposures):**
$$R_{ijkt}=A_i+G_t+I_{jt}+C_{kt}+e_{ijkt}.$$

**Model 2 (heterogeneous exposures):**
$$R_{ijkt}=A_i+a_iG_t+b_{ij}I_{jt}+c_{ik}C_{kt}+e_{ijkt},$$
with $b_{ij}=0$ unless stock $i$ is in industry $j$, and $c_{ik}=0$ unless $i$ is in country $k$. Motivation: e.g. two otherwise identical firms with different leverage must have different factor sensitivities.

- **Identification:** $\operatorname{Var}(I_j)=\operatorname{Var}(C_k)=1$. Orthogonality of factors is *not* imposed. In simulations, the model is estimated better without the (over-identifying) identity-covariance restriction even when it is true. Estimated factors are close to orthogonal anyway: average country–industry factor correlation 5.4% (8.6% across global, country and industry factors when a global factor is included).
- **Estimation:** ML is infeasible for 2,500–2,800 stocks. Alternating least squares: given loadings, solve cross-sectionally for factors; rescale to unit variance; given factors, regress each stock's time series to get loadings; iterate to a fixed point (described as a contraction mapping). Simulations show consistency. Initial-step IV estimates using portfolio returns as instruments improve the estimator "substantially".
- **Variance share:** for each stock, $V^C_i=c_{ik}^2/(b_{ij}^2+c_{ik}^2)$; averaged equally within a country or industry. This is unambiguous only under orthogonality, which holds approximately.
- **Global factor (Section 5):** $R_{ijkt}=b_{ig}g_t+b_{ij}I_{jt}+c_{ik}C_{kt}+e_{ijkt}$, with $b_{ig}$ unrestricted for all stocks.

## Main results

### Two-factor model (country + industry), DJGI 68 industries

| Table | Grouping | Country share of fitted variance | Industry share |
|---|---|---|---|
| 1 | by country (avg of 29) | 77.72% | **22.28%** |
| 2 | by industry (avg) | ~70% | ~30% |
| 4 | by country, 9 segments | 70.39% | **29.61%** |
| 5 | by segment, 9 segments | ~65% | ~35% |
| 6 | by country, MSCI 38 / 22 countries | 62.84% | **37.16%** |

**By country (Table 1).** Highest country share: Italy 93.27%, Switzerland 93.00%, Netherlands 89.34%. Lowest: Ireland 30.70%, South Africa 52.51%, Canada 59.75%, UK 62.45%, US 64.97%. The industry share (≈22%) is close to King's (1966) estimate for US stocks.

**Ireland.** Only 11 stocks, 6 of them London-domiciled. Four multinationals (CRH, Jefferson Smurfit, Allied Irish Banks, Bank of Ireland) are ~half of market cap. With only country and industry factors, global industry factors absorb their variance. Adding a global factor cuts Ireland's industry share to 6.83%. Contrast: Ireland's Independent Newspapers has a 2.28% country share; New Zealand's locally focused Independent Newspapers has 81.21% (Table 3).

**By industry (Table 2).** Low country share (industry matters): S&Ls (US only) 32.44%, Health Care Providers 35.37%, Precious Metals 35.51%, Oil Majors 42.68%, Oilfield Equipment 43.15%, Pipelines 48.04%, Semiconductors 53.49%, Water Utilities 54.79%, Industrial Technology 55.82%. High country share: Lodging 93.98%, Conglomerates 93.02%, Consumer & Household Products 89.84%, Railroads 85.58%, Pharmaceuticals 85.34%. Three proposed drivers: (i) how local the industry is (single-country industries mechanically get low country share); (ii) volatility of the global industry factor; (iii) homogeneity of the classification (Conglomerates vs Precious Metals).

**Precious Metals, two-way (Table 3, Figs 1–2).** Country share: Australia 79.37%, Canada 12.65%, South Africa 32.04%, US 14.14%. Germany (Degussa), Japan (Sumitomo Kinzoku Kozan) and the UK (Johnson Matthey) are ~97–99% country, but these firms are not really precious-metals businesses. Australia has 7 PM stocks, the US 6, Canada and South Africa 14 each; counts and caps are comparable. US stocks' loadings on the PM factor are on average ~2.5× the Australian ones; Australian stocks load more on their country factor. A "resource-country" explanation (≈30% of Australian stocks are resource-related) is not supported by the factor correlation: corr(Australia, PM) = 7.4% in the two-factor model (44% once a global factor is added). The point: unit exposures (Model 1) are badly wrong here.

### Classification sensitivity (Section 4)

- Coarser DJGI segments explain *more*: industry share 29.61% (9) vs 22.28% (68). Cross-country correlation of the two sets of country shares: 77% (rank 70%).
- This is not just the segment factor acting as a global factor. With a global factor, industry share of country + industry is 10.54% (9) vs 9.40% (68). Of the three-factor fitted variance it is 5.45% (9) vs 6.68% (68), because the global factor explains a bit more with 9 segments.
- Conclusion: more classes do not add explanatory power; classifications are noisy (multi-product firms, different technologies within an industry, lagging definitions such as Internet/software/hardware lumped together).
- **MSCI (Tables 6–7).** Industry share 37.16% vs 22.28% for DJGI 68. Proposed reasons: (a) six of the seven DJGI-only countries (Indonesia, Mexico, Philippines, South Korea, Taiwan, Thailand) are emerging markets with high country shares; South Africa (low country share) partly offsets; (b) MSCI builds its index to represent its industries (target: 60% of stocks per industry). MSCI Gold Mines (Table 7): the industry factor explains 91.91% of fitted variance in Australia (country 8.09%) vs >99% in Canada and the US. This repeats the DJGI Australia pattern, but much weaker, since MSCI gold is more homogeneous than DJGI Precious Metals. Energy Equipment, Non-Ferrous Metals, Forest Products & Paper and Energy Sources are also industry-dominated under MSCI.

### Adding a global factor (Section 5, Tables 8–9)

Averages across countries (Table 8): country/(C+I) **90.60%** (so industry 9.40% of C+I); country/(C+I+G) **58.98%**; industry/(C+I+G) **6.68%**. The implied global share is ≈34%.

- **Countries where industry still matters (industry/(C+I+G)):** South Korea 26.77%, Canada 20.81%, US 20.24%, Thailand 15.06%, Austria 11.79%. Lowest: Netherlands 1.02%, Australia 1.07%, Spain 1.72%, Hong Kong 1.91%.
- **Global industries lose industry share.** Largest drop: Media, whose industry share of C+I falls 27.33 pp, from 33.93% to 6.60% (17 countries have Media stocks). Also large drops: Industrial Technology, Semiconductors, Forest Products, Building Materials, Retail, Textiles, Electronic Components, Precious Metals, Steel, Chemicals.
- **Local industries gain relative industry share:** Electric Utilities, US S&Ls, Pipelines, Plantations, Security Brokers, Software, Health Care Providers, Secondary Oil. Examples from Table 9 (industry/(C+I+G)): S&Ls 67.00%, Health Care Providers 58.85%, Oilfield Equipment 50.92%, Pipelines 46.06%, Precious Metals 37.52%, Electric Utilities 36.35%.

### Reconciling with Heston–Rouwenhorst (Section 6)

- HR run period-by-period cross-sectional regressions on dummies with $\sum_j n_jI_{jt}=0$ and $\sum_k m_kC_{kt}=0$. The intercept is then the equal-weighted world return; $a_t+I_{jt}$ is a "pure industry" portfolio.
- Roll (1992) models country index returns as $r_{kt}=\sum_{j=1}^7 W_{jk}I_{jt}+\varepsilon_{kt}$ (capitalization weights $W_{jk}$). Value-weighting Model 2 within a country recovers Roll's model if $b_{ij}=1$ and the intercept is absorbed into the industry factor.
- **Model 1 on DJGI data:** ratio of time-series variance of fitted industry effects to that of country effects, averaged, **16.96%**. Compare 22.8% from Model 2 (the text's figure; Table 1 gives 22.28%). A ratio based on time-averaged effects gives 38% (37% with medians); the authors prefer the variance ratio.
- **Aggregation arithmetic.** With orthogonal factors, $N$ equal-size industries and perfect within-industry correlation, the country share of a country index's variance is
$$\frac{\sigma_C^2}{\sigma_C^2+\sigma_I^2/N}.$$
With $N=7$ and their estimates this is **99.3%**. With 20% inter-industry correlation, industry's index share rises only to about 4%. HR's <1% is relevant to someone holding country index funds, not to a stock picker.
- **Why Model 1 under-states industry.** Treating Model-1 factors as given, second-step time-series regressions give a cross-sectional SD of industry loadings of **0.963** vs **0.457** for country loadings. Industry exposures are more heterogeneous, so the unit-loading restriction hurts industry measurement more and makes country look more dominant.

### Currency (Section 7)

Common-currency (USD or DEM) returns raise the country share by "about 15%". This contradicts HR's claim that currency cannot explain large country effects. The authors argue HR's index-level industry share was already ~0, so currency had nothing left to erode.

## Robustness / extensions

- Alternative classification (9 segments, MSCI 38) and an added global factor, as above.
- Simulation evidence on estimator consistency and on not imposing orthogonality (results not shown).
- A $T^2$ test of $b_{ij}=1$ within industries is announced but not done (the draft contains the placeholder "[Use bootstrap covariance matrix of $b_{ij}$ …]").

## Limitations and critique

**Inconsistencies in the manuscript**
- *Abstract vs body on currency.* The abstract says common currency "decreases the return variation attributable to industry factors by about 15%". The body says the country share "increases by about 15%". It is unclear whether this is relative or in percentage points. Section 7 is one sentence ("We get about 15%. (Table).") and no table is given.
- *Abstract vs results on MSCI.* The abstract says MSCI explains "slightly more" than DJGI 68; the numbers are 37.16% vs 22.28%.
- *22.8% vs 22.28%.* Section 6 compares 16.96% with "22.8%"; Table 1 implies 22.28%.
- *Section 4 direction.* The text says Canada, New Zealand, South Africa, UK and US are where the industry share "goes down the most" moving to 9 segments. Tables 1 vs 4 show the opposite: their country shares fall, so industry share *rises* (e.g. Canada 59.75→39.34, US 64.97→48.91). The largest move, Denmark (87.50→34.53), is not mentioned. Thailand moves the other way (67.86→81.16).
- *"Uniformly".* Section 5 says the global factor "uniformly" raises the country share of C+I. South Korea is an exception (74.17% in Table 1 vs 68.72% in Table 8).
- *Notation.* The global loading is $a_i$ in Model 2, $b_{ig}$ in eq. (2), and the country loading is written $b_{ik}$ under Tables 8–9 and $c_{ij}$ in the text. Eq. (2) drops the intercept $A_i$.
- *Footnote 6.* Market caps are labelled "$US million" but values such as Newmont 274,102 are implausible in millions; probably thousands.
- Reference list has an unfinished citation (King 1966, pages "??").

**Methodological (own critique)**
- One year of daily data (1996–97). There are no standard errors and no subsample stability checks.
- The balanced panel (continuous DJGI membership) induces survivorship.
- Daily local returns across time zones are asynchronous. This likely biases down global/industry co-movement across regions and raises country shares. It is not addressed.
- Equal-weighted averages of stock-level shares are dominated by small stocks. Cap-weighted results are not reported.
- $V^C$ ignores the factor correlation it does not impose, and ignores idiosyncratic variance. It is a share of *fitted* variance, not of total variance, so "7%" says nothing about the absolute size of industry risk.
- Under unit-variance normalisation, the 99.3% example implies $\sigma_I^2/\sigma_C^2\approx0.05$. The two-factor stock-level share of 22% would imply ≈0.29, which gives ~96% country / ~4% industry at the index level. Which "estimates of $\sigma_C^2,\sigma_I^2$" were used is not stated.
- The sample period predates the late-1990s rise in industry effects (later documented by other authors), so the numbers are period-specific.

## Practical relevance for a quant PM

- For stock-level risk models, industry factors matter. Do not use HR's index-level "<1%" to drop them. In the US and Canada, industry is >20% of three-factor fitted variance.
- Estimate stock-specific loadings on country and industry factors. Unit exposures misallocate risk (e.g. Australian vs US gold miners, ~2.5× loading gap).
- Include an explicit global/market factor before reading industry shares. Otherwise global variance is labelled as industry in global sectors (Media).
- More granular classification is not automatically better. Judge a classification by explained variance (preferably out of sample), not by number of leaves.
- Watch small markets dominated by multinationals (Ireland). Their "country" exposure is weak and their risk is global/industry.
- Keep the estimation currency consistent with the mandate. Common-currency returns inflate country factors because FX is common to all stocks in a country.
- Index allocators and stock pickers face different decompositions. The same factor structure gives ~1% industry share at the index level and ~17–30% at the stock level.
