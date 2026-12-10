# On the Increasing Importance of Industry Factors: Implications for Global Portfolio Management

**Stefano Cavaglia, Christopher Brightman, Michael Aked (Brinson Partners) · manuscript dated March 21, 2000 · accepted at *Financial Analysts Journal* · Source file `Finance/[Cavaglia, Brightman, Aked] - On the Increasing Importance of Industry Factors 2000.pdf` · Data: weekly local excess returns of FT/S&P country–industry total-return indices (36 industries × 21 MSCI developed countries, 380–425 portfolios), Dec 1985–Nov 1999**

## Claim / contribution

- Earlier studies (Lessard; Solnik 1974; Grinold–Rudd–Stefek 1989; Heston–Rouwenhorst 1994/95; Griffin–Karolyi 1998; Rouwenhorst 1999) found country factors dominate industry factors.
- Re-estimating the Heston–Rouwenhorst dummy model on a global developed universe with 36 industries, the authors find industry factors have grown in importance and, since early 1997, dominate country factors.
- Over the last five years of the sample, diversifying across global industries reduces risk slightly more than diversifying across countries. Diversifying across both is best.
- Implications: home-biased benchmarks carry costly unintended industry bets; active managers need global industry allocation; stock selection should compare stocks within global industries across countries.

**Motivation cited.** Falling trade barriers (GATT), trading blocs (EC, NAFTA, ASEAN), EMU policy coordination. Foreign sales of MSCI World constituents rose from 24% (1988) to 31% (1998) of total sales. Intra-sector deals rose from 51% (1989–93) to 64% (1994–99Q1) of cross-border M&A. Freiman (1998): European market correlations roughly tripled from the mid-1970s to 1996.

**Literature review numbers.** R² of industry-only models: 5% (Beckers et al. 1996) to 40% (Roll 1992, likely biased up because world and industry factors are not separated). Marginal industry R² after countries: 4% to 15%. Fraction of periods with significant industry factors: 9% to 71%. Median country/industry volatility ratio in Heston–Rouwenhorst and Griffin–Karolyi: 2.5 to 3.4. Rouwenhorst (1999): country effects about twice industry effects in Europe, with no change in 1993–98. The authors argue sequential (country first, then industry) estimation biases marginal industry R² down. Example: Nokia, about 70% of Finnish market cap, looks like a "country" stock if countries are fitted first.

## Setup

**Data.** 21 MSCI World developed countries. FT/S&P 36-industry national total-return indices. Weekly Wednesday-to-Wednesday local returns, 1986-01-01 to 1999-11-03, in excess of local one-month Eurodeposit rates (DRIFACS). Local excess returns are equivalent to currency-hedged returns for any developed-market investor (interest differential = forward discount; Singer–Karnosky 1995). The finer 36-industry grid splits, e.g., Rouwenhorst's "consumer goods and services" into autos, health and personal care, and software.

**Tables 1–2 (annualized; mean = geometric).** Selected local excess returns (mean / s.d.):
- Countries: US 10.6 / 15.3 (40.9% of cap), Japan 0.6 / 20.6 (28.3%), UK 6.1 / 15.8 (10.1%), Germany 3.9 / 19.3, France 8.3 / 19.8, Finland 16.3 / 25.8, Sweden 11.9 / 22.4, Netherlands 10.5 / 16.6, Hong Kong 10.7 / 28.6, New Zealand −4.0 / 20.4.
- Industries: Business services/computer software 16.5 / 21.5, Health/personal care 11.8 / 15.6, Oil 7.8 / 14.6, Electronics 8.6 / 22.1, Commercial banks 4.7 / 19.7 (12.4% of cap), Utilities 8.8 / 12.7 (10.4%), Precious metals −3.7 / 23.7, Heavy engineering/shipbuilding −0.6 / 23.9.

**Model.** For security (here: country–industry portfolio) $i$ in industry $j$, country $k$, with 0/1 loadings:
$$R_i(t) = A(t) + \beta_j(t)\,S_{ij} + \gamma_k(t)\,C_{ik} + \varepsilon_i(t).$$
Each week, WLS with cap weights, subject to
$$\sum_j W_j(t-1)\,\beta_j(t)=0, \qquad \sum_k V_k(t-1)\,\gamma_k(t)=0,$$
with $W_j, V_k$ the world cap weights of industry $j$ and country $k$. Then $\hat A$ is the cap-weighted world return. $\hat A+\hat\beta_j$ is a geographically diversified industry portfolio; $\hat A+\hat\gamma_k$ is an industrially diversified country portfolio. Estimated with 35 industry and 20 country dummies, the rest recovered algebraically. Using industry-level indices instead of stocks gives the same point estimates (Griffin–Karolyi 1998).

**Country return decomposition.**
$$R_k(t) = \hat A(t) + \sum_j Z_{kj}(t-1)\,\hat\beta_j(t) + \hat\gamma_k(t), \qquad \sum_j Z_{kj}=1,$$
with $Z_{kj}$ the cap weight of industry $j$ in country $k$.

**Measures.**
- Mean absolute deviation (Rouwenhorst 1999): $\mathrm{MAD}_I(t)=\sum_j W_j(t-1)\,|\hat\beta_j(t)|$, and analogously $\mathrm{MAD}_C$. Interpretable as the return of a perfect-foresight tilt strategy. Plotted as 52-week moving averages.
- Pure factor volatilities and their cap-weighted averages.
- Cap-weighted average correlations of country factors ($\hat A+\hat\gamma_k$) and industry factors, rolling 52 weeks.
- Solnik-style diversification curves: average stock variance $28.8^2$ (cap-weighted 60-month vol of FT World constituents at 10/31/99); portfolio variance $\sigma^2/n + \frac{n-1}{n}\overline{\mathrm{cov}}$.
- Maximum-Sharpe portfolios of factors.

## Main results

**Table 3. Pure factor returns, annualized (%).** Subperiods: P1 = 12/85–12/90, P2 = 12/90–12/95, P3 = 12/95–11/99.

| Factor | Mean full | P1 | P2 | P3 | Vol full | P1 | P2 | P3 |
|---|---|---|---|---|---|---|---|---|
| World $A$ | 6.6 | 2.7 | 4.8 | 14.3 | 13.5 | 15.6 | 10.3 | 14.3 |
| BusSrvs/CompSoft | 7.7 | −1.8 | 12.2 | 15.2 | 13.6 | 12.5 | 13.0 | 15.4 |
| Comp/Comm/Office | −0.2 | −9.2 | −3.5 | 17.6 | 13.1 | 10.5 | 10.8 | 17.6 |
| Electronics/Inst | 3.3 | −6.2 | 5.7 | 13.7 | 15.8 | 16.9 | 11.7 | 18.7 |
| Oil | −1.3 | 4.7 | −3.4 | −5.8 | 12.5 | 12.9 | 9.5 | 15.0 |
| Non-oil energy | −5.6 | −0.3 | −7.8 | −9.3 | 21.2 | 17.3 | 16.2 | 29.6 |
| Precious metals | −9.3 | −4.3 | −0.1 | −25.5 | 22.2 | 21.2 | 18.8 | 26.8 |
| Aerospace/Defence | −6.1 | −6.4 | 4.7 | −18.2 | 12.1 | 8.4 | 9.7 | 17.4 |
| Health/Pers Care | 2.5 | 4.1 | 1.6 | 1.6 | 8.4 | 7.1 | 9.0 | 9.0 |
| US | 3.2 | 0.7 | 6.3 | 2.7 | 7.8 | 9.3 | 7.5 | 5.7 |
| Japan | −5.1 | 4.3 | −8.1 | −12.5 | 14.1 | 12.2 | 14.0 | 16.4 |
| UK | −0.7 | −3.1 | 2.9 | −2.0 | 11.3 | 13.3 | 10.5 | 9.4 |
| Netherlands | 3.6 | −5.8 | 6.6 | 13.0 | 11.9 | 12.3 | 9.5 | 13.9 |
| Finland | 8.4 | −11.6 | 4.7 | 32.7 | 22.1 | 17.4 | 25.3 | 20.7 |
| Hong Kong | 5.4 | 7.4 | 18.1 | −11.3 | 24.7 | 26.4 | 23.1 | 24.2 |
| Singapore | 1.9 | 9.2 | 8.6 | −14.1 | 24.0 | 25.1 | 18.0 | 28.9 |
| New Zealand | −10.0 | −20.1 | 4.5 | −13.7 | 19.4 | 23.5 | 16.3 | 16.9 |
| **Cap-weighted industry vol** | | | | | **9.7** | **10.3** | **7.8** | **10.9** |
| **Cap-weighted country vol** | | | | | **11.6** | **12.2** | **11.1** | **9.8** |

- Over the full sample, country factors are still more volatile on a cap-weighted basis (11.6% vs 9.7%). In the last subperiod the ranking flips (10.9% industry vs 9.8% country).
- Several industries are more volatile than countries. Example in the text: oil (12.5%) vs the Netherlands (11.9%), full sample. Unlike Rouwenhorst (1999), where most country factors are more volatile than the most volatile industry.
- Attribution examples: Japan's underperformance is mostly a pure country effect, not industry mix. Australia's recent underperformance is mostly its basic-goods exposure.
- Finland's 32.7% pure country return in P3 illustrates an identification problem: Nokia and UPM-Kymmene could be firm-specific or a "Finnish factor."

**MAD (Figures 1–2).** Since early 1997, industry MAD exceeds country MAD, and the ratio keeps rising to the end of the sample. Collapsing the 36 industries into 21 groups based on economic fundamentals (e.g., computers grouped with software) gives the same pattern. So granularity is not driving the result. The authors also note that Rouwenhorst's "energy" corresponds to their oil + non-oil energy, which are volatile and correlated (0.55, Table 4).

**Correlations (Figure 3, Table 4).** Cap-weighted correlations of country factors rose over time, consistent with Beckers–Connor–Curds (1996) and Solnik–Roulet (1999). Industry factor correlations were stable. By 1999-11-03 the 52-week country and industry correlations were equal. Within-sector industry factors correlate more (e.g., Electronics–Household durables 0.63, Electronics–Computers 0.61, Food–Beverage 0.50).

**Diversification (Figures 4a–c).**
- 12/85–12/94 volatilities: diversifying across countries beats diversifying across industries (the classic result).
- Last five years (to 11/03/99): industries slightly better.
- Last 52 weeks: industries clearly better.

**Table 5. Maximum Sharpe ratios (full-sample covariance, short sales allowed, annualized).**

| Factor set | Historical means | Null means* |
|---|---|---|
| Industries only | 1.41 | 0.67 |
| Countries only | 1.28 | 0.58 |
| Industries + countries | **1.84** | **0.75** |

\* Country and industry factor means set to zero; world mean kept at its historical value. This isolates the diversification (risk) contribution.

## Robustness / extensions

- 21-industry regrouping (Figure 2): same rising industry/country MAD ratio.
- Equal-weighted correlation scheme gives results similar to the cap-weighted one (endnote 8).
- Beckers–Connor–Curds relative-variability measures: similar results, higher significance (not shown).
- Diversification curves use cap-weighted volatilities; Heston–Rouwenhorst weighted by number of securities.

## Limitations and critique

*Acknowledged by the authors:* 0/1 loadings; global (not regional) industry effects; multinationals and domestic firms get the same country loading (Ford vs Winn-Dixie); no style factors (size, value), whose behavior was "rather unstable" recently; Nokia-type identification problems.

*My critique:*
- **Evidence for "dominance" is short and late.** The crossover dates from early 1997 and is measured by 52-week averages over less than three years, ending in November 1999 at the height of the TMT bubble. The biggest P3 industry effects are technology and old-economy losers (precious metals −25.5%, aerospace −18.2%). The shift may be partly a bubble-period phenomenon rather than permanent integration. The authors' claim that it will "persist and even strengthen" is a forecast, not a result.
- **Cap weighting shapes the comparison.** The US (40.9%) and Japan (28.3%) dominate the country average. The constraint forces the US pure factor to be small (vol 7.8%, 5.7% in P3), which pulls cap-weighted country volatility down. Heston–Rouwenhorst used equal weights. The paper does not report equal-weighted volatility averages, so part of the reversal may be weighting.
- **Indices, not stocks.** Using country–industry indices gives the same factor estimates, but the diversification curves rely on an assumed average stock volatility (28.8%) rather than stock-level covariances.
- **Sharpe ratio exercise is in-sample.** Full-sample means and covariances of 57 factors, with shorts allowed, overstate attainable Sharpe ratios. Even the "null mean" version uses the full-sample covariance and exploits hedging of the world factor (world alone has Sharpe ≈ 6.6/13.5 ≈ 0.49). The industry vs country gap (0.67 vs 0.58) also reflects 36 vs 21 factors, i.e., more dimensions to optimize over.
- **No statistical tests** for the change in MAD ratios, volatilities or correlations.
- **Internal inconsistencies.**
  - The text quotes oil and non-oil energy vols of 12.5% and 21.2% "for the 12/31/95–11/03/99 period"; in Table 3 these are full-sample values (P3: 15.0% and 29.6%).
  - Date ranges: the sample is described as "December 1985 through November 1999" and as starting 1986-01-01. The five-year window is 11/03/94–11/03/99 in the text but 12/31/94–11/03/99 in the Figure 4B title. The 52-week window is 11/11/98–11/03/99 in the text but 11/03/98–11/03/99 in the Figure 4C title.
  - Table 1 lists a minimum of 0 companies for Finland. Table 2 shows Fabricated metal products with a lower excess-return s.d. (17.6) than total-return s.d. (17.8), while all other rows are equal or higher.

## Practical relevance for a quant PM

- The model is the standard world + country + industry block of a global risk model, with cap-weighted sum-to-zero constraints. $\hat A+\hat\beta_j$ and $\hat A+\hat\gamma_k$ are investable pure-factor portfolios for allocation and attribution.
- The relative importance of country and industry factors changes over time. Track rolling cap-weighted MAD ratios, pure-factor volatilities and factor correlations. Use them to set risk budgets between country and industry bets, rather than fixing a "country first" or "sector first" process.
- Work in local excess returns (currency-hedged) to separate currency from country effects.
- Use a fine industry classification (tens of industries). Coarse sectors understate industry effects.
- Home bias creates industry bets. Example: UK information technology ≈ 1.5% of the UK market vs ≈ 11.3% of World (1999). A UK-biased portfolio is underweight a volatile global industry.
- For stock selection, compare stocks against global industry peers, not only against the local market. The authors mention earlier evidence (Cavaglia et al. 1995) that industry returns across countries are predictable, but this paper tests no forecasts.
- Treat the 1997–99 reversal as regime-dependent. Re-check with equal-weighted measures and style factors before reorganizing a process around it.
