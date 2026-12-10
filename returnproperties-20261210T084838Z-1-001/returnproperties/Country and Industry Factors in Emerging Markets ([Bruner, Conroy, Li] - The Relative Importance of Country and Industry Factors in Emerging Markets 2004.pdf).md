# The Relative Importance of Country and Industry Factors in Emerging Markets

**Robert Bruner, Robert Conroy, Wei Li (Darden, University of Virginia) · 2004 (working paper v3.0, revised 26 Feb 2004; first draft March 2003) · Source file `Finance/[Bruner, Conroy, Li] - The Relative Importance of Country and Industry Factors in Emerging Markets 2004.pdf` · Data: monthly USD total returns of all stocks in the IFC Investable (IFCI) indices of 31 emerging markets, Jan 1990–Jan 2003; 1,424 distinct firms, 151,689 firm-months**

## Claim / contribution
- The paper applies the Heston–Rouwenhorst (1994) dummy-variable decomposition to emerging-market (EM) equities.
- Main finding: in EM the country factor strongly dominates sector and industry factors. This holds for pure-factor dispersion, monthly F-tests and incremental $R^2$.
- Implications drawn by the authors: diversification across EM countries reduced risk more than diversification across industries. Country allocation and country specialists remain central for EM managers. EM cost-of-capital models need local factors.
- Context: in developed markets, several late-1990s studies (Cavaglia–Brightman–Aked 2000; Diermeier–Solnik 2001) argued industry had overtaken country. The only prior EM evidence cited is Marber (1998), who reports Barr Rosenberg/IFC findings that industry dominates in developed and country in developing markets.

## Data
- IFCI constituents: 221 firms in 1990, 1,424 at the 1997 peak, 963 by Jan 2003. The drop reflects crises, mergers, delistings and S&P inclusion rules. The panel is strongly unbalanced.
- SIC codes give one-digit sectors and 63 two-digit industries (S&P classification, Appendix A). Table 1 has nine sector columns (Agriculture, Mining, Construction, Manufacturing, TCU = transport/communication/utilities, Trade, Finance, Services, Other).
- **Concentration (Table 1, VW weights):** Manufacturing 33.5%, TCU 21.1%, Finance 20.5%, Mining 8.5%, Other 7.9%. Manufacturing holds about half of firm-months (69,968 of 151,689). TCU is under 10% of firm-months but 21% of cap, reflecting 1990s privatisations.
- Russia: over 40% of firms and 73% of cap in Mining (oil and gas). An IFCI Russia tracker is largely an energy bet. Oil-rich Venezuela has no investable mining firm. India is mainly manufacturing. Malaysia is the most evenly spread across sectors and supplies most of the thin sectors (Agriculture, Construction, Services).
- Largest VW country weights: South Africa 12.95%, Mexico 12.46%, Malaysia 11.93%, Brazil 10.03%, Korea 8.21%, Taiwan 8.01%.

## Descriptive evidence (Tables 2–3)
| Statistic | EW | VW |
|---|---|---|
| IFCI EM mean return (%/month) | 0.98 | 0.66 |
| IFCI EM std. dev. (%/month) | 6.98 | 6.61 |
| Average cross-country correlation | 0.19 | 0.21 |
| Average cross-sector correlation (as stated in text) | 0.83 | 0.64 |

- Country means and vols differ widely. Best: Russia (EW 3.27, VW 2.29), Venezuela (2.74/2.78), Poland (2.46/2.54), Turkey (2.26/1.63), Brazil (2.10/2.12). Worst: Egypt (−1.54/−1.70), Czech Republic (−0.45/−0.23), Slovakia (−0.44/−1.29). Country vols are mostly 8–23% per month.
- EW returns exceed VW returns, with higher vol. So small investable caps outperformed.
- USD returns were positive on average even though local currencies depreciated (EM average depreciation 1.37%/month).
- Sector indices are less volatile than country indices (EW 6.6–9.4%). The authors explain this mechanically: there are more countries than sectors, so a sector portfolio is more geographically diversified.
- Key inference: low cross-country correlation is not caused by different industry mixes, because sectors are highly correlated with each other. An Indian manufacturer co-moves with an Indian bank more than with a Thai manufacturer. The authors attribute this to country-specific institutions, legal infrastructure and macro policy.

## Model
Null (pure market model): $R_{nt}=\alpha_t+\varepsilon_{nt}$, with $\hat\alpha^e_t=N_t^{-1}\sum_n R_{nt}$ or $\hat\alpha^v_t=\sum_n w_{nt}R_{nt}$.

Alternative, for stock $n$ in country $c$ and industry $i$ (eqs. 4, 7):
$$
R_{nt}=\alpha_t+\sum_{c=1}^{C}\beta_{ct}D^C_{nc}+\sum_{i=1}^{I}\gamma_{it}D^I_{ni}+\varepsilon'_{nt}.
$$
Each stock has unit exposure to its own country and industry and zero to others. Country and industry effects are additive.

Identification, imposed each month:
- EW (OLS): $\sum_c N_{ct}\beta_{ct}=0$, $\sum_i M_{it}\gamma_{it}=0$ (eqs. 5–6).
- VW (WLS with beginning-of-month investable cap): $\sum_c w_{ct}\beta_{ct}=0$, $\sum_i v_{it}\gamma_{it}=0$ (eqs. 8–9).

Then $\hat\alpha_t$ is the IFCI index return. $\hat\alpha_t+\hat\beta_{ct}$ is the *pure country* return: a country-$c$ portfolio with the benchmark's industry mix. $\hat\alpha_t+\hat\gamma_{it}$ is the *pure sector* return: a sector-$i$ portfolio with the benchmark's country mix. Specifications use 31 countries with either the one-digit sectors or 63 two-digit industries.

Tests:
- Monthly F-tests of $H_0:\beta_{ct}=0\ \forall c$ and $H_0:\gamma_{it}=0\ \forall i$ (eqs. 10–11).
- 36-month moving averages of $R^2$ adjusted for the intercept, for nested specifications (Figures 6–7).

## Main results
### Pure factor returns (Tables 4–5, Figures 2–5)
| | EW mean range (%/month) | Typical std. dev. (%/month) |
|---|---|---|
| Pure country (31) | −0.68 (Egypt) to 2.47 (Venezuela) | 3.8 (Morocco) to 18.9 (Turkey 18.91, Indonesia 17.52, Brazil 17.32, Argentina 16.19) |
| Pure sector (one-digit) | 0.76 (Agriculture) to 1.69 (TCU) | 6.7–8.4 |

- EW pure sector means: Agriculture 0.76, Mining 1.01, Construction 1.08, Manufacturing 0.79, TCU 1.69, Trade 0.95, Finance 1.27, Services 0.87, Other 0.88.
- Controlling for sectors barely changes country means, vols or correlations relative to Table 2. Country performance is mostly a country effect.
- The exception is specialised countries. **Russia (VW):** raw excess over EM = 2.29 − 0.66 = 1.63%/month. Pure country excess = 0.72 − 0.66 = 0.06%/month. The authors attribute the rest partly to oil and gas specialisation.
- Controlling for countries lowers VW sector vols and raises cross-sector correlations. Geographically diversified sectors look even more alike.
- Episodes (36-month moving averages): Argentina's pure return was high in the early 1990s (recovery from the late-1980s crisis) and fell sharply after the peso devaluation. The 1997 Asian crisis hit Korea and Thailand; Argentina, South Africa and Turkey were largely unscathed. Russia's pure excess return was high in the early 2000s as oil rose from under \$10/bbl in Jan 1999. TCU led sectors in the early-to-mid 1990s but was second worst by Jan 2003; Mining became the best performer.

### F-tests (Table 6): months per year (out of 12) in which the null is rejected
| Specification | Weighting | Country, 5% | Industry, 5% | Industry, 1% |
|---|---|---|---|---|
| 31 countries + one-digit sectors | EW | 12 every year | 2–5 | 1–5 |
| | VW | 12 every year | 8–9 | 7–9 |
| 31 countries + 63 industries | EW | 12 every year | 3–6 | 1–3 |
| | VW | 12 every year | 3–6 | 1–3 |

Country effects are significant in every month at 5% and 1%. Industry effects are intermittent.

### Explanatory power (Figures 6–7)
- Adding one-digit sectors or 63 industries to $\alpha_t$ raises $R^2$ only marginally.
- Adding the 31 country effects raises $R^2$ a lot.
- Adding industries after countries adds little again.
- The paper gives these results as charts only; no $R^2$ levels are quoted in the text.

### Is the country factor just currency? (Table 7)
Each pure country return is regressed on monthly local-currency depreciation vs USD.
- Average $R^2$ is "a little over 12%". My recomputation from Table 7: EW mean 12.8%, VW mean 12.3%, EW median only 5.7%.
- Range: 0.00% (Greece VW; the text says .002%) to 43.0% (South Africa EW).
- High: South Africa 43.0/42.5, Indonesia 37.4/34.1, Mexico 35.5/29.7, Korea 32.4/28.3, Israel 32.4/30.9, Zimbabwe 30.6/32.4, Malaysia 29.8/29.6, Philippines 28.6/13.4, Chile 23.5/23.8 (EW/VW).
- Near zero: Greece, Egypt, Argentina, Portugal, Poland, Hungary, Russia.
- Slopes are negative and often below −1 (Malaysia −3.26, Taiwan −2.69, Philippines −2.45, India −2.38 EW). So depreciation coincides with falling *local-currency* prices too, not only the translation loss.
- Conclusion drawn: currency is not a material driver on average. The authors suggest institutional, legal, financial-infrastructure and policy differences, but do not test them.

## Robustness / extensions
- Results hold under both EW and VW and under one-digit and two-digit classifications.
- No other robustness checks are reported: no subperiods beyond the moving-average plots, no developed-market control, no alternative exposure model.

## Limitations and critique
From the paper: the economic drivers of country effects are not identified. Why currency $R^2$ varies across countries is left for future research.

Own critique:
- **Investable universe only.** IFCI covers what foreigners can buy. Results say nothing about the full local market.
- **Unbalanced panel.** Firm counts swing from 221 to 1,424 to 963. Some countries are tiny (Slovakia 285 firm-months, Zimbabwe 560, Sri Lanka 703, Morocco 708). Their pure-country estimates are noisy, and their sample windows differ.
- **No standard errors on means.** With monthly vols of 10–19% and at most 157 months, the SE of a country mean is roughly 1–1.5%/month. Much of the "−0.68 to 2.47" dispersion of means is within noise. The vol and correlation evidence is the stronger argument.
- **Heston–Rouwenhorst assumptions.** Unit exposures and additive effects are critiqued elsewhere (Marsh–Pfleiderer; De Moor–Sercu). Heterogeneous betas could shift the attribution.
- **Coarse industries.** Conglomerates, common in EM, are easy to misclassify.
- **Russia decomposition does not add up from published numbers.** Under the additive model the industry-mix term is $\sum_i (w_{i,\rm RUS}-w_{i,\rm EM})\hat\gamma_i$. Using full-sample VW pure Mining (0.78 vs EM 0.66) and Russia's 73% mining weight gives only about 0.1%/month, not 1.57%. The gap presumably comes from Russia's short, late sample window and time-varying weights. The paper does not show this.
- **Internal inconsistencies:**
  - The text says "eight sectors" (Section 3, Table 4 caption, eq. 11 "$i=1,\dots,8$") but also "9 one-digit sectors" (Section 4, Table 6). Tables 1, 3 and 5 list nine columns.
  - The text says sector nulls are not rejected in "about one-quarter" of tests with 63 industries. Table 6 shows industry rejections in only 3–6 of 12 months at 5% (1–3 at 1%), i.e., non-rejection in 50–75% of months. Finer industries reject *less* often than VW one-digit sectors (8–9/12), not more.
  - Also in Table 6, under VW the one-digit sectors are significant in most months (8–9/12). So "sectors fail in over half the tests" is true only for EW.
  - Table 6 rows are identical for 1990–92 and EW and VW columns are identical for the 63-industry case. This looks like a tabulation artefact.
  - The stated average EW cross-sector correlation (0.83) does not match Table 3's lower triangle, which averages about 0.72 by my calculation. The VW figure (0.64) does match.
  - Section numbering repeats ("3. Data description" and "3. Estimation").
- **No out-of-sample or forecasting content.** The paper is a variance decomposition (ANOVA), not an asset-pricing test of segmentation.
- **Sample ends in 2003**, before China's large weight in EM indices.

## Practical relevance for a quant PM
- In an EM risk model, keep a full country factor block. Do not import developed-market "industry first" structures without re-estimating on EM data.
- Treat "EM sector" sleeves with caution. Without country neutralisation they are mostly stacks of country bets.
- Decompose country performance into pure country and industry-mix pieces. Russia's raw index was largely an energy position.
- FX hedging removes only a small share of country variance in most markets. It matters more in a few (South Africa, Indonesia, Mexico, Korea, Israel, Malaysia).
- Own note: the incremental-$R^2$ comparison (industry after country) is a simple monitoring tool for EM integration on a current universe.
