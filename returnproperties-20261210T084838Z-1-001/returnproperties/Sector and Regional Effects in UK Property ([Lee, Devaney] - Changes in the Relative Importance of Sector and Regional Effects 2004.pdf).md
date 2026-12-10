# Changes in the Relative Importance of Sector and Regional Factors: 1987–2002

**Stephen Lee, Steven Devaney (Centre for Real Estate Research, University of Reading) · 2004 · Pacific-Rim Real Estate Society (PRRES) annual meeting, Bangkok, January 2004 (conference paper) · Source file `Finance/[Lee, Devaney] - Changes in the Relative Importance of Sector and Regional Effects 2004.pdf` · Data: IPD UK Monthly Index standing investments, retail/office/industrial, Jan 1987 – Dec 2002 (192 months), ~1,000 properties early rising to ~2,500; 3 sectors × 3 regions.**

## Claim / contribution

- The real-estate stylised fact is that sector (property type) matters more than region. The paper asks whether this dominance is constant over time.
- It applies Heston–Rouwenhorst (HR) dummy regressions to **monthly** UK data and tracks the sector/region balance with 2-year moving averages.
- Finding: sector effects dominate most of the time, especially in volatile phases of the property cycle. In calm phases, sector and regional effects are roughly equal, and regions occasionally dominate. The authors conclude that sector remains the primary lever for active strategy.

## Setup

**Data.** IPD's monthly-valued universe. These are mostly Property Unit Trusts and Managed Funds, which must value monthly by UK law. At end-2002: 2,484 properties, £11.6bn, 53 funds. This is a subset of the annual databank with a different mix: few large-lot assets such as shopping centres. "Standing investments" only: not bought, sold, developed or substantially improved during the period. Agriculture, residential and leisure are excluded. Microdata were processed inside IPD for confidentiality.

**Average weights (Table 1).** Sectors: Retail 53%, Office 27%, Industrial 20%. Regions: London 18%, rest of South East 35%, Rest of UK 47%. The mix is stable month to month. The coarse 3×3 grid is forced by the small early sample. Following Eichholtz et al. (1995) and Lee–Byrne (1998), this makes sector and region portfolios similar in size. That avoids the Griffin–Karolyi (1998) bias against finding regional effects when regions are finer than sectors. Andrew et al. (2003) report that finer regions do not change the 3×3 conclusions.

**Model.** Each month, cross-sectionally,
$$R_i=\alpha+\sum_{j=1}^{3}\beta_jF_{ij}+\sum_{k=1}^{3}\gamma_kF_{ik}+e_i,$$
where $F_{ij},F_{ik}$ are sector and region dummies. The model is unidentified as written (perfect collinearity). The authors estimate it with one sector and one region dropped. They then recover all coefficients with the Suits/Kennedy/Sweeny–Ulveling transformation, using constants equal to the sample proportions. This is equivalent to imposing $\sum_j w_j\beta_j=0$ and $\sum_k w_k\gamma_k=0$ with sample weights $w$. Then:
- $\hat\alpha_t$ is the equal-weighted UK sample return (the national/cycle factor);
- $\hat\beta_{jt}$ is the region-neutral sector excess return;
- $\hat\gamma_{kt}$ is the sector-neutral region excess return.
Identification requires that no two sectors have identical regional mixes.

**Metrics.**
1. *MAD* (Rouwenhorst 1999): equal-weighted average of $|\hat\beta_j|$ and of $|\hat\gamma_k|$. The sector MAD is read as the tracking error of a region-neutral sector portfolio vs the benchmark. Relative importance is the ratio sector MAD / region MAD (Cavaglia et al. 2000).
2. *Variance* of the pure effects (HR 1995), equal-weighted across sectors and across regions. Higher variance means more risk reduction from diversifying along that dimension.
3. *Adjusted $R^2$* of sector and of region dummies (Beckers–Connor–Curds 1996).
4. *2-year moving averages* of MADs and variances and of their sector/region ratios. The window trades off responsiveness against smoothing.

## Main results

**Table 2 (annualised), sub-periods 87–90 / 91–94 / 95–98 / 99–02 / full.**

*Panel A: coefficients (% p.a.)*

| | P1 | P2 | P3 | P4 | Full |
|--|--:|--:|--:|--:|--:|
| Retail | −3.41 | 1.04 | −0.42 | −0.84 | −0.91 |
| Office | 2.05 | −3.75 | −0.24 | 0.56 | −0.34 |
| Industrial | 6.88 | 2.74 | 1.71 | 1.81 | 3.29 |
| Abs. avg, sectors | 4.11 | 2.51 | 0.79 | 1.07 | 1.51 |
| London | 1.05 | −3.98 | 2.45 | 1.77 | 0.32 |
| South East | −0.44 | −1.03 | −0.45 | −0.21 | −0.53 |
| Rest UK | 0.03 | 2.55 | −0.45 | −0.48 | 0.41 |
| Abs. avg, regions | 0.51 | 2.52 | 1.12 | 0.82 | 0.42 |

*Panel B: variances (%² p.a.)*

| | P1 | P2 | P3 | P4 | Full |
|--|--:|--:|--:|--:|--:|
| Retail | 18.08 | 2.32 | 0.69 | 5.61 | 9.24 |
| Office | 41.39 | 7.52 | 2.33 | 10.10 | 19.88 |
| Industrial | 34.18 | 13.07 | 2.64 | 4.90 | 18.16 |
| Sector avg | 31.22 | 7.64 | 1.89 | 6.87 | 15.76 |
| London | 40.63 | 5.58 | 3.20 | 6.33 | 20.36 |
| South East | 5.60 | 2.38 | 1.20 | 0.39 | 2.48 |
| Rest UK | 9.84 | 2.11 | 0.57 | 0.85 | 4.91 |
| Region avg | 18.69 | 3.35 | 1.66 | 2.52 | 9.25 |

*Panel C: adjusted $R^2$ (%)*

| | P1 | P2 | P3 | P4 | Full |
|--|--:|--:|--:|--:|--:|
| Sector | 1.37 | 1.28 | 0.22 | 1.64 | 1.13 |
| Region | 0.16 | 0.65 | 0.19 | 0.33 | 0.33 |

**Reading of the tables**
- **Coefficients.** Full-sample sector/region absolute-average ratio is 1.51/0.42 ≈ **3.6:1**. Andrew et al. (2003), using annual data for 1981–2001, found 1.4:1. Sectors dominate in P1 and P4; P2 is a tie (2.51 vs 2.52); regions dominate in P3 (0.79 vs 1.12). Industrial outperformed in every sub-period (+3.29% p.a. full sample). South East underperformed in every sub-period. The "best" P1 portfolio was industrials overweight London; in P2 it was industrials overweight Rest of UK. The authors attribute the shift to differences in cycle timing across the UK.
- **Variances.** Office and Industrial are the most variable sectors; Retail is the least. Regional variances are lower than sector variances, except **London**. London has the highest full-sample variance (20.36) and in P1 (40.63) is nearly equal to Office (41.39). The authors read this as evidence that London is a separate market (Cullen 1993; Hamelink et al. 2000). Full-sample variance ratio 15.76/9.25 ≈ **1.7:1** (Lee 2001: 2:1; Andrew et al.: 3:1). Both composite variances are highest in P1 and collapse in P3.
- **Explanatory power is tiny.** Sector dummies explain 1.13% and region dummies 0.33% of the cross-section of monthly returns. Andrew et al. (annual) found 5% and 3.7%. Sector $R^2$ exceeds region $R^2$ in every sub-period. Other property-level variables dominate.

**Time variation (Figures 1–4).**
- The national-factor MAD traces the cycle: a major boom/bust in the late 1980s – early 1990s, a minor one in 1993–96, average performance to 2001, then a short rise.
- 2-year MA of sector MAD: 5.72% p.a. at the start; peak **7.99%** (Feb 1990); low **1.03%** (Jan 1998); then 1–3%, ending at 2.01% (Dec 2002). Region MAD starts at 3.57% and then moves between 1% and 3.5%. It is almost always below the sector MAD.
- Sector/region MAD ratio (Fig. 2) is above 1 except **Sep 1993 – Jun 1996** and **Jun 1997 – May 1999**. Variance ratios (Figs 3–4) "tell a similar story". No numbers are reported for them.

## Robustness / extensions

- Sub-periods and moving windows are the only robustness device. Finer regional grids are deferred to Andrew et al. (2003).
- There are no standard errors, no formal test of time variation and no regime model. Statements about "calm" and "volatile" periods are narrative.

## Limitations and critique

**Inconsistencies in the manuscript**
- The equation is numbered (2) but referred to as (1) throughout. The Greek symbols are lost in the PDF, so the definitions list is partly blank.
- "Regional effects are the most variable in the second sub-period of the sample (1987 and 1990)". The dates are those of Period 1, and Table 2 shows the regional average peaks in P1 (18.69), not P2 (3.35).
- P2 (1991–94) is called a period of "relative calm" for the coefficient result. But the Figure 1 narrative places the major bust in the early 1990s, and P2 has the largest office and London moves (−3.75, −3.98). The calm/volatile labelling is not applied consistently.
- The text says regions "dominate" in P2–P3. The abstract and conclusion say the effects are "of equal importance" in calm periods. P2 is in fact a tie.
- The sample is "over 1000" properties in the abstract and "up to 2,500" in the conclusion. Both are consistent with the data section but describe different ends of the sample.
- The full-sample "absolute average" (1.51 vs 0.42) is the absolute value of *time-averaged* coefficients. It is not a MAD (the time average of $|\hat\beta_{jt}|$). The rolling MADs (1–8% p.a.) are therefore a different object. The 3.6:1 ratio mainly reflects Industrial's persistent outperformance, not dispersion.
- The annualisation method (for coefficients and variances) is not stated. It is also unclear whether Panel C reports sector-only and region-only regressions or incremental $R^2$.

**Own critique**
- *Weighting mechanics.* With the weighted-sum-zero constraint, a small-weight group's coefficient is mechanically more volatile than a large-weight group's. For two groups with weights $w,1-w$, group 1's effect is $(1-w)(x_1-x_2)$. So part of the high variance and mean of Industrial (20%) and London (18%) may be compositional. South East (35%) being less variable than Rest UK (47%) shows it is not the whole story.
- *Estimation noise.* Early months have ~1,000 properties spread across 9 cells. Noise in $\hat\beta_{jt}$ inflates both MADs and variances, and it affects the region and sector sides differently if cell sizes differ.
- *Appraisal smoothing.* Valuation-based monthly returns are smoothed and partly stale. This depresses $R^2$ and variance levels. Ratios are more robust only if smoothing is similar across sectors and regions. This is untested.
- *Generality.* The monthly PUT/Managed Fund universe excludes large lots. The UK 3×3 grid may not generalise (Newell–Keng 2003 find the opposite ordering for Australia).
- Equal-weighted benchmark: results are relative to an equal-weighted sample portfolio, not the value-weighted IPD index.

## Practical relevance for a quant PM

- For UK core property, a sector-first top-down process is supported on average: variance ratio ~1.7:1 and sector $R^2$ always above region $R^2$.
- The hierarchy is cyclical. In calm markets the sector/region ratio falls to about 1, so regional bets carry comparable active risk. A rolling sector/region MAD or variance ratio is a simple diagnostic for setting risk budgets.
- Treat London as its own risk factor. Its pure-effect variance rivals the most volatile sectors.
- Sector and region labels explain ~1–1.5% of monthly property-level variance. Use them for top-down risk budgeting and attribution, not as a return model. Asset-level selection dominates.
- The analogy to equities is HR country/industry decomposition: same tools, with "sector" playing the role of industry. The same caveats apply (unit exposures, equal weighting, estimation noise).
