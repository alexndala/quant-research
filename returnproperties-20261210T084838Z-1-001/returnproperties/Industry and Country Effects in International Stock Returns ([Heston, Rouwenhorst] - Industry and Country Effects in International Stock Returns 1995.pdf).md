# Industry and Country Effects in International Stock Returns

**Steven L. Heston, K. Geert Rouwenhorst · 1995 · *Journal of Portfolio Management* 21(3), Spring 1995, pp. 53–58 · Source file `Finance/[Heston, Rouwenhorst] - Industry and Country Effects in International Stock Returns 1995.pdf` · Data: monthly DM total returns of 829 MSCI constituents, 12 European countries, 7 FT-Actuaries industries, 1978–1992**

*Extraction note: the PDF is a scan; this summary is based on a full OCR of all six pages. It is a short practitioner version of Heston–Rouwenhorst (JFE 1994, "Does Industrial Structure Explain the Benefits of International Diversification?"). Figures that appear only in the JFE paper (variance decompositions, correlations, value-weighted results) are not in this PDF and are not reported here.*

## Claim / contribution

- In a two-stage international process, managers either allocate to industries first or to countries first. The paper gives a simple model to measure which effect is larger.
- Finding: country effects are larger than industry effects, even within integrated Europe. This gives three reasons to focus on geographic rather than industrial composition:
  1. Geographic tilts produce larger and more variable tracking errors than industry tilts.
  2. Stocks in the same country but different industries are closer substitutes than stocks in the same industry but different countries.
  3. The benefits of international diversification come mostly from geographic, not industrial, diversification.

## Setup

**Data.** All 829 firms that were in the MSCI country indices of 12 European countries, 1978–1992, monthly total returns converted to Deutschmarks (FT exchange rates). Country = MSCI classification. Firms dropped from MSCI but still listed stay in the sample. Seven FT-Actuaries industries.

Exhibit 1 (firm counts): UK 189, France 115, Germany 91, Italy 85, Switzerland 73, Sweden 55, Spain 52, Norway 40, Belgium 38, Denmark 35, Netherlands 32, Austria 24. By industry: Consumer goods & services 231, Finance/insurance/real estate 189, Basic industries 186, Capital goods 123, Utilities 47, Transportation & storage 30, Energy 23. Several cells are empty (e.g., Sweden has no energy, transport or utilities firms).

**Model.** For stock $i$ in industry $j$ and country $k$:
$$R_{it} = \alpha_t + \beta_{jt} + \gamma_{kt} + e_{it}.$$
Each month, a cross-sectional OLS regression on dummies:
$$R_i = \alpha + \sum_{j=1}^{7}\beta_j I_{ij} + \sum_{k=1}^{12}\gamma_k C_{ik} + e_i .$$
The dummies are perfectly collinear (each set sums to one). The paper resolves this by measuring effects relative to the European equally weighted (EW) index, so $\hat\alpha$ is the EW European return. The implied constraints (stated explicitly only in the JFE companion) are $\sum_j n_j\beta_j = 0$ and $\sum_k m_k\gamma_k = 0$, with $n_j, m_k$ the firm counts.

**Interpretation.** $\beta_j$ is the excess return over the EW European index of a portfolio long industry $j$ with the same country mix as the index: a pure industry bet. $\gamma_k$ is the excess return of an industrially diversified position in country $k$: a pure country bet. Weights depend only on known classifications, so these are returns on feasible strategies.

**Country index decomposition** (Eq. 3), for the EW index of country $k$ with $n_k$ stocks:
$$R^{EW}_k = \alpha + \frac{1}{n_k}\sum_{i\in k}\sum_{j=1}^{7}\beta_j I_{ij} + \gamma_k .$$
Common factor + industry-mix effect + pure country effect.

## Main results

**Exhibit 2. Industry and country effects, 1978–1992 (% per year).**

| Industry | Mean | Std | | Country | Mean | Std |
|---|---|---|---|---|---|---|
| Basic industries | −0.36 | 4.03 | | Austria | −5.05 | 20.29 |
| Capital goods | −3.20 | 4.74 | | Belgium | 0.79 | 12.37 |
| Consumer goods | 1.50 | 3.01 | | Denmark | −1.63 | 16.96 |
| Energy | 3.00 | 14.56 | | France | 2.98 | 15.07 |
| Finance | −0.64 | 3.86 | | Germany | −3.41 | 11.29 |
| Transportation | 0.40 | 8.41 | | Italy | 3.29 | 20.52 |
| Utilities | 1.32 | 10.51 | | Netherlands | −0.26 | 13.67 |
| | | | | Norway | −5.27 | 20.55 |
| | | | | Spain | −0.15 | 23.17 |
| | | | | Sweden | 4.96 | 20.23 |
| | | | | Switzerland | −5.85 | 11.24 |
| | | | | United Kingdom | 2.39 | 13.12 |
| **Avg. absolute value** | **1.49** | **7.02** | | **Avg. absolute value** | **3.00** | **16.54** |

- Average |mean| of country effects is about 2× that of industry effects (3.00 vs 1.49).
- Average volatility of country effects is about 2.4× that of industry effects (16.54 vs 7.02).
- Except energy (14.56), every industry volatility is below every country volatility (lowest country: Switzerland 11.24; highest non-energy industry: utilities 10.51).

**Tracking error example.** Benchmark = EW Europe. UK and Finance each have 189 stocks, so a 10% tilt to either is "equally diversified" by count.
- 10% UK tilt (industry mix held): active return $0.10\times 2.39 = 0.239\%$/yr, TE $0.10\times 13.12 = 1.31\%$/yr.
- 10% Finance tilt (country mix held): active return ≈ −0.06%/yr, TE ≈ 0.39%/yr.
- So the country tilt has about 3.4× the tracking error.

**Substitutability.** Same-country stocks share $\alpha+\gamma_k$; same-industry stocks share $\alpha+\beta_j$. Since $\mathrm{Var}(\gamma)>\mathrm{Var}(\beta)$ on average, within-country correlations exceed within-industry correlations.

**Explaining country performance (Exhibit 3, graphical only).** Mean–std plots of: (A) raw EW country indices, (B) common factor + country effect, (C) common factor + industry-mix effect, (D) the common factor. Going D→C moves points very little; D→B reproduces most of A. Cross-country differences in mean and volatility are mainly due to country effects. Example: Spain benefits from its industry mix (more utilities, which had a positive effect; fewer capital goods, which had a negative one), and $\gamma_{\text{Spain}}$ measures performance beyond that.

**Diversification (Exhibit 4, Solnik-style).** Portfolio variance as % of average stock variance, as the number of stocks grows:

| Strategy | Asymptotic variance (% of avg. stock variance) |
|---|---|
| Across industries, within one country | 38% |
| Within one industry, across countries | 20% |
| Across both industries and countries | 18% |

All three use the same securities, so mean returns are equal and the vertical gaps measure differences in diversifiable risk. Geographic diversification removes most of the diversifiable risk. Adding industry diversification on top gains only 2 points.

The authors note the result is surprising because European countries are integrated and industrially diverse. They conjecture country effects would be even larger with the US, Japan or emerging markets.

## Robustness / extensions

- Endnote 2: conclusions are "qualitatively similar" with a value-weighted European benchmark. Details are deferred to the JFE 1994 paper; no VW numbers are given here.
- The framework is described as in the spirit of Grinold, Rudd and Stefek (1989). Exhibit 4 follows Solnik (1974).
- No subperiod analysis, no significance tests, no currency decomposition in this article.

## Limitations and critique

*(Points below are my critique unless attributed to the paper.)*

- **Means are not significant.** With 15 years and country-effect volatility of 11–23%/yr, the standard error of a mean country effect is roughly $\sigma/\sqrt{15}\approx 3$–$6\%$/yr. None of the Exhibit 2 means is distinguishable from zero. The "average absolute mean twice as large" comparison is mostly a volatility comparison in disguise. The volatility result is the robust one.
- **Currency is inside the country effect.** Returns are in DM, so $\gamma_k$ includes the DM exchange rate of country $k$. The article does not separate FX from local-market effects. Hedged or local-currency returns would likely shrink country effects (the JFE paper reportedly addresses FX; not verifiable from this PDF).
- **Coarse industries.** Seven broad sectors (e.g., "consumer goods and services" with 231 firms) average away much industry variation. Finer classifications would raise industry volatility. Country vs industry comparisons depend on the granularity of each grid (12 countries vs 7 industries here).
- **Thin cells.** Energy has 23 firms, transport 30, with many empty country×industry cells. Industry effects such as energy (14.56% vol) may be driven by a few large firms. Equal weighting mitigates this but over-weights small firms relative to investable benchmarks.
- **"Equally diversified" tilt comparison is loose.** Equal stock counts (189 each) do not make the UK and Finance tilts comparable in risk budget; the comparison is illustrative, a single pair.
- **Model restrictions.** Unit loadings, no country×industry interaction, no style factors (size, value). Multinationals get the same loading on their home country as domestic firms.
- **Sample period and region.** Europe 1978–1992, before EMU and the late-1990s globalization. Later work (e.g., Cavaglia, Brightman and Aked 2000) finds industry effects catching up with or overtaking country effects in developed markets. The result is a regime-specific fact, not a constant.
- **Exhibit 3 has no numbers.** The country-performance decomposition is argued from charts only.
- **Minor inconsistency:** Exhibit 2 header reads "monthly returns expressed in % per year"; values are annualized monthly statistics.

## Practical relevance for a quant PM

- The dummy regression with sum-to-zero constraints is the core country+industry block of global risk models (factor returns $f_w + f_{c(n)} + f_{i(n)}$). Pure factor portfolios $\alpha+\gamma_k$ and $\alpha+\beta_j$ are the natural active building blocks: country bets that are industry-neutral and vice versa.
- Factor-return volatility translates directly into tracking error: active TE ≈ tilt size × $\sigma(\gamma_k)$ or $\sigma(\beta_j)$. Use estimated pure-factor vols to set risk budgets across country and industry bets.
- With equal forecasting skill, larger factor volatility means larger active return per unit tilt, but also larger risk. What matters is IC and breadth on each dimension, not the raw volatility ranking alone.
- For diversification and hedging: in this regime, hedging a stock with same-country peers removes more risk than hedging with same-industry foreign peers.
- Do not freeze the 1995 ranking. Re-estimate pure country and industry factor volatilities (or the cap-weighted mean absolute deviation of effects) on a rolling basis for your universe, in local or hedged currency, with a modern industry classification.
