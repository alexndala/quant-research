# Country and Sector Effects in International Stock Returns Revisited

**Lieven De Moor (European University College Brussels; KU Leuven), Piet Sercu (KU Leuven) · 2006 (KU Leuven AFI working paper 0615; first version 14 Feb 2004, current 17 Oct 2006) · Source file `Finance/[De Moor, Sercu] - Country and Sector Effects in Intl Stock Returns 2006.pdf` · Data: merged and cleaned Datastream Research and Dead lists, 39 countries, 44,318 unbalanced USD return series; base case 21 OECD countries, 1990–1999; size tests 1980–1999; frontier tests Mar 1992–Dec 1999**

## Claim / contribution
The paper takes the Heston–Rouwenhorst (1994, HR) decomposition as a starting point. It raises four issues, and the first three all imply HR-style studies *overstate* sector importance:
1. **Size coverage.** Small caps are more volatile, after country and sector controls, and only weakly tied to world sector indices. Dropping them inflates sector effects.
2. **Exposures.** HR assumes unit exposure to the stock's own country and sector. This is rejected. Ranking by factor-*generated* variance $\mathrm{var}(\gamma\kappa)$ vs $\mathrm{var}(\delta\iota)$ tilts much more toward countries than ranking by factor variance $\mathrm{var}(\kappa)$ vs $\mathrm{var}(\iota)$.
3. **Estimation error.** Cross-sectional variance of estimated exposures includes error variance. Correcting it tilts further toward countries.
4. **Diversification.** HR is about variances; diversification is about covariances. In their data, 34 Level-4 sector indices give a better mean-variance frontier than 39 country indices, even though country factors are more volatile.

Headline: the country/sector variance ratio goes from 3.35 (base HR) to 10.92 (exposure-aware, error-corrected) (Table 4).

## Data
- Countries: North America (2), Latin America (6), Japan, Asia ex-Japan (10), euro-in (11), euro-out (5), Switzerland, Australasia (2), South Africa. That is 39 countries.
- Removed: dual listings (ADRs, GDRs, identical shares), preferreds, warrants, certificates, multiple voting classes, error shares, funds, trusts, investment companies and financial holdings.
- Monthly filters: drop observations with market cap below \$10m, monthly volume below \$100k, or price below \$1. If volume is missing, an unchanged local price marks the month as illiquid, and both adjacent returns are dropped. Negative book-to-market quotes are dropped.
- Return errors (decimal shifts, odd first prices, returns inconsistent with cap or dividends, pre-listing or post-delisting data, typos, mishandled offerings) are set to missing.
- 36% of stocks have no book value. Their median cap is \$60.9m, vs \$135.1m for the others. A book-value requirement would therefore impose a large-cap bias.
- Korea and Mexico are treated as non-OECD because they joined after 1990.

## Setup
**HR model (eqs. 1–3).** Each stock $j$ belongs to one country $K(j)$ and one sector $I(j)$:
$$
R_{jt}=\omega_t+\kappa_{K(j),t}+\iota_{I(j),t}+\varepsilon_{jt},\qquad \sum_k v_{kt}\kappa_{kt}=0,\quad \sum_i w_{it}\iota_{it}=0 .
$$
It is estimated each month by cross-sectional dummy regression.

The authors use **country × sector portfolios** as regressands instead of single stocks. This reduces errors-in-variables and gives balanced panels without survivorship bias. Portfolio weights, WLS weights and constraint weights are matched (EW: number of stocks; VW: market cap).

**Interpretation (eqs. 5–6).** With $n_{ik}/N_k$ the sector weights inside country $k$:
$$
\kappa_k = CR_k-\omega-\sum_i\Big(\frac{n_{ik}}{N_k}-w_i\Big)\iota_i .
$$
The pure country factor is the country index's excess over the world, corrected for the sector-mix difference. The last term is the *sector imbalance effect*. The sector case is symmetric, with a *country imbalance effect*.

The authors argue HR is best read as a transparent recipe for building pure indices. Using factor variances to rank importance, however, implicitly assumes equal exposures.

**Base case.** 21 OECD countries; within each, the largest stocks up to 80% of average cap; equal-weighted Level-3 (10 sector) country × sector portfolios; 1990–1999. This is meant to mimic a mainstream-fund universe.

## Main results
### Base-case HR decomposition (Table 3; variances in percent-per-month squared)
| Quantity | Value |
|---|---|
| $\mathrm{var}(\omega)$, world factor | 16.52 |
| Average $\mathrm{var}(\kappa)$, country | 28.40 |
| Average $\mathrm{var}(\iota)$, sector | 8.48 |
| Pure-country share of excess country variance | 98.00% |
| Sector-imbalance share of excess country variance | 1.98% (average level 0.41) |
| Pure-sector share of excess sector variance | 88.64% |
| Country-imbalance share of excess sector variance | 16.06% (average level 1.05) |

- Country variances: US 9.16 is the lowest; UK 12.10, Switzerland 12.09, Belgium 12.26. Highest: Greece 154.08, Japan 48.38, Finland 40.74, Italy 37.98.
- Sector-imbalance shares are small everywhere except Canada (10.44%, specialised sector mix), Spain (4.96%) and Australia (4.52%).
- Sector variances: Resources 26.15, Utilities 18.24, IT 17.97, Financials 7.10. The rest are 1.1–4.8.
- Basic Industries: 43.73% of its excess variance comes from country imbalance; it is geographically concentrated.
- Why imbalance effects are asymmetric: decompose $\mathrm{var}(CR-\omega)=\mathrm{var}(\kappa)+w_I^2\mathrm{var}(\iota)$ and $\mathrm{var}(IR-\omega)=\mathrm{var}(\iota)+w_C^2\mathrm{var}(\kappa)$, ignoring covariances. The differential-weight norms are similar ($w_I=0.19$, $w_C=0.16$). So the asymmetry (1.05 vs 0.41) comes mainly from $\mathrm{var}(\kappa)\gg\mathrm{var}(\iota)$.
- Average excess-index variance is 28.70 for countries and 9.22 for sectors.

### Issue 1: small stocks (Tables 1, 2, 4)
- Naive check: small-quintile SD exceeds large-quintile SD in only 21 of 39 countries.
- With controls (eq. 10: SD regressed on size, 39 country and 34 Level-4 sector dummies, with zero-sum constraints): $a=13.30$ ($t=130$), $b_1=-b_2=0.57$ ($t=11.9$). Small caps are 1.14 pp/month more volatile.
- Sector affinity: build up to 2 × 34 × 39 = 2,652 country/sector/size portfolios (1,400 non-empty). Regress each on its world sector index (eq. 11), then regress $\beta_p$, $t(\beta_p)$ and $R^2_p$ on dummies (eq. 12).

| Affinity measure | Grand mean $a$ | Size coefficient $b_1$ | Implied small vs large |
|---|---|---|---|
| $\beta_p$ | 0.48 | −0.14 | 0.34 vs 0.62 (gap 0.28) |
| $t(\beta_p)$ | 2.71 | −1.88 | 0.83 vs 4.59 |
| $R^2_p$ | 0.12 | −0.05 | 0.07 vs 0.17 |

- Naive count: the average sector $t$-stat is significant in only 7 of 39 countries for small stocks, vs 32 for large stocks.
- Two effects of adding small caps: average sector exposure falls, and sector indices diversify (their variance falls).
- Table 4: with all stocks, sector variance falls from 8.48 to 8.02 and country variance stays at 28.34. The ratio rises from 3.35 to 3.53.

### Issue 2: non-unit exposures (Section 5)
- Brooks–Del Negro (2003) estimate free own-country and own-sector loadings (confirmatory factor analysis via EM). The authors call this a black box: the zero restrictions are surely violated (Warnock–Cai 2004 find foreign exposure linked to foreign sales), and there are many series relative to $T$.
- Their alternative is a Fama–MacBeth-style two-pass procedure:
  1. Time-series OLS of each portfolio on HR factors gives $\hat\beta_j,\hat\gamma_{j,K(j)},\hat\delta_{j,I(j)}$ (eq. 14).
  2. Cross-sectional regressions on these exposures give revised factors (eq. 15).
- Wald test that each portfolio's country exposure equals its sector exposure: $\chi^2=3353.08$, $p=0.00$.
- Second-pass factors are nearly identical to HR factors (average pairwise correlation 0.994). What changes is the metric. Factor-generated variance is
$$
\mathrm{var}(\gamma\kappa)=\frac{1}{NT-1}\sum_k\sum_{j:K(j)=k}\sum_t\big(\gamma_{j,K(j)}\kappa_{kt}-\overline{\gamma\kappa}\big)^2 \quad\text{(eq. 16)}.
$$
- Result: country 25.48, sector 2.95, ratio 8.63.

### Issue 3: estimation error in exposures (Section 6)
Moment decomposition (eq. 17):
$$
\mathrm{var}(\gamma\kappa)=[\mathrm{var}(\gamma)+E(\gamma)^2][\mathrm{var}(\kappa)+E(\kappa)^2]+\mathrm{cov}(\gamma^2,\kappa^2)-\big[E(\gamma)E(\kappa)+\mathrm{cov}(E(\gamma|k),E(\kappa|k))\big]^2 .
$$
Factor-generated variance rises, for given $\mathrm{var}(\kappa)$, if (i) mean-square exposures are larger, (ii) high-variance countries have dispersed exposures, or (iii) mean country returns correlate with mean exposures across countries.

Error correction (eqs. 18–19):
$$
\mathrm{var}(\gamma)=\mathrm{var}(\hat\gamma)-E[\mathrm{SE}(\hat\gamma)^2],\qquad \mathrm{cov}(\gamma^2,\kappa^2)=\mathrm{cov}(\hat\gamma^2,\kappa^2)-\mathrm{cov}(\mathrm{SE}(\hat\gamma)^2,\kappa^2).
$$
Result: country 24.36 (−4% vs 25.48), sector 2.23 (−24% vs 2.95), ratio 10.92. Sector exposures are estimated less precisely, as expected given that sector factors are less volatile.

### Summary (Table 4)
| Step | Average country variance | Average sector variance | Ratio |
|---|---|---|---|
| Base case (HR, 80% cap, OECD) | 28.40 | 8.48 | 3.35 |
| + small stocks | 28.34 | 8.02 | 3.53 |
| Exposure × factor | 25.48 | 2.95 | 8.63 |
| + estimation-error correction | 24.36 | 2.23 | 10.92 |

### Issue 4: HR vs diversification (Section 7, Figure 6)
- Mean-variance frontiers (Merton 1972, eq. 20) for balanced samples of 10 EW Level-3 sector indices, 34 EW Level-4 sector indices and 39 country indices, Mar 1992–Dec 1999.
- Spanning regression (eq. 21): $R^x=A+B'R^y+E$; test $A=0$.
  - 34 Level-4 sectors are not spanned by 39 countries: Wald 293.67, $p=0.00$.
  - 39 countries are not spanned by 10 Level-3 sectors: Wald 70.45, $p=0.00$.
- Reading: the number of indices matters (39 countries beat 10 sectors). More importantly, the Level-4 sector frontier lies to the left of the country frontier, despite larger country factor variance.
- No single index drives the result. IT intercepts are only insignificantly positive, so the result is not an artefact of the IT bubble.
- Conclusion: HR variance rankings say diversifying across countries within a sector beats diversifying across sectors within a country. They say nothing about the global covariance structure, so no allocation rule follows.

## Robustness / extensions
- The authors say robustness to EM coverage, period, classification level and weighting is documented in the literature and that they "found similar results". No such tables are shown.
- The exposure and error-correction steps reuse HR first-pass factors. The 0.994 correlation suggests the factors themselves are robust.

## Limitations and critique
Acknowledged by the authors:
- Zero exposure to foreign countries and sectors is still imposed, although Warnock–Cai show foreign-sales exposure.
- The two-pass procedure is inconsistent between passes and ignores first-pass error in the second pass. Using portfolios only partly fixes this.

Own critique:
- **The samples behind Issue 4 and Issues 1–3 differ.** The variance ratios use 21 OECD countries (1990–99, 80% cap). The frontier test uses 39 countries including emerging markets (1992–99). So the "apparent contradiction" between HR and the frontiers compares different universes.
- **In-sample frontiers with $N$ close to $T$.** There are 39 or 34 assets and about 94 monthly observations. In-sample frontiers are then heavily inflated by estimation error. A larger or finer asset set (34 Level-4 sectors vs 10 Level-3) mechanically looks better. The spanning tests address significance but not out-of-sample usefulness.
- **The reverse spanning test is missing.** It is not reported whether countries are spanned by Level-4 sectors. "Sectors diversify better" rests on the graph.
- **The exposure step's starting point is ambiguous.** The text compares sector variance "8.02 against 2.95" (small-stock sample) but country "28.40 against 25.48" (base case). It is unclear which sample the exposure and error-correction rows use.
- **Error in Table 2 reading.** The text says small-cap $R^2$ "drops to essentially zero". Table 2 implies about 0.07 (0.12 − 0.05).
- **Other textual slips:** eq. 12 is described as using "two size, 34 country and 39 sector" dummies, the reverse of eq. 10; Table 2's key cites eq. (12) for the exposure regression, which is eq. (11); Section 7 refers to "Figure 3" for the frontier (it is Figure 6).
- **Shares in Table 3 exceed 100%** for several entries (Netherlands 105.62%, Utilities 107.78%, Greece 101.26%), and the two shares do not sum to 100% (Basic Industries 40.33% + 43.73%). This is because covariance terms are ignored. It is not flagged in the text.
- **Only the EW base case is reported.** No VW results and no subperiods, so the post-1999 TMT unwind and EMU effects cannot be seen.
- **Exposure-weighted variance compresses sectors by construction** when sector loadings are low (average $\beta$ about 0.48 on world sector indices). Low loadings partly reflect noisy sector definitions, not just weak sector economics.

## Practical relevance for a quant PM
- When you judge "country vs sector" for a risk model, use broad coverage including small caps. Rank factor-generated variance (loading × factor), not raw factor variance. Correct loading dispersion for estimation error.
- At the stock level, country factors dominate risk in this 1990s OECD sample. A risk model should keep a strong country block.
- For allocation, variance decompositions are not portfolio rules. Test spanning, ideally out of sample, on the instruments you would actually trade. Finer sector grids may add diversification beyond countries.
- Own note: the in-sample frontier comparison is exactly where covariance cleaning (shrinkage or RMT methods) should be applied before drawing allocation conclusions.
