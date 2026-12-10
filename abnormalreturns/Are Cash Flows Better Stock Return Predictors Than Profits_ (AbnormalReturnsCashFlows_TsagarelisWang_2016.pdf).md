# Are Cash Flows Better Stock Return Predictors Than Profits?

**Stephen Foerster, John Tsagarelis & Grant Wang · 2016 (version May 24, 2016; forthcoming *Financial Analysts Journal*) · 43 pp. incl. Appendix A and Tables 1–7 · Source file `Finance/AbnormalReturnsCashFlows_TsagarelisWang_2016.pdf` ([PDF](<../../Finance/AbnormalReturnsCashFlows_TsagarelisWang_2016.pdf>)) · Data: historical S&P 1500 constituents ex-financials, Oct 1994 – Dec 2013, S&P Xpressfeed fundamentals and prices, monthly value-weighted deciles**

## Claim / contribution

- Recast the indirect-method cash-flow statement into an approximate **direct-method template** that separates core operating cash, financing, tax, non-operating ("extraordinary") items and capex.
- Show that cash-based return-on-assets and cash-yield signals predict the cross-section better than Novy-Marx gross profitability (GP/TA), Ball et al. (2015a) operating profitability (OP/TA) and ROA / earnings yield.
- Headline (abstract): the top cash-flow decile beats the bottom by "over 10% annually, risk-adjusted". Cash taxes and capex carry incremental information beyond operating cash flow.
- The total operating cash flow is the same under the direct and indirect methods. Any gain comes from the **intermediate subtotals** and from where capex, interest and taxes are deducted, not from a different total.
- Interpretation offered: cash measures are economically "cleaner" and less manipulable through accruals. The authors explicitly allow both mispricing and missing-risk readings. The evidence is predictive, not causal.

## Setup

**Template (Table 1).**
$$
\begin{aligned}
A &= \underbrace{\text{Sales} \pm \Delta\text{AR} \pm \Delta\text{deferred rev.} \pm \Delta\text{other op. inflows}}_{\text{cash inflows}} - \text{COGS} - \text{SG\&A} \pm \Delta\text{AP}_{\text{op}} \pm \Delta\text{Inventory} \\
B &= A - \text{interest expense} \pm \text{other financing} \qquad\text{(after financing)}\\
C &= B - \text{income-statement tax} \pm \Delta\text{taxes payable} \pm \Delta\text{deferred tax} \qquad\text{(after tax)}\\
D &= C \pm \text{disc. ops/special charges} \pm \text{FX} \pm \text{pension items}, \qquad \text{FCF} = D - \text{Capex}.
\end{aligned}
$$
The paper says $D$ equals reported operating cash flow (OANCF), and $D-\text{Capex}$ reconciles to FCFE as they define it (fn. 4: CFO + depreciation − capex, **excluding** net borrowing). Table 1's note is weaker: CFIM is only "similar to" $D-\text{Capex}$.

**Signals.** Each is capex-adjusted and scaled by total assets (TA) or market equity (MVE):
- $\text{CFO}=A-K$, $\text{CFAF}=B-K$, $\text{CFAFAT}=C-K$ (the "direct method", DCFM), where $K$ = capex.
- $\text{CFIM}=\text{OANCF}-K$ (indirect method).
- Benchmarks: OP (sales − COGS − SG&A excl. R&D, per Ball et al.), GP (sales − COGS), NI (= IBCOM).
- Naming trap: "CFO" here is **after capex**, unlike the usual meaning of the abbreviation.
- The authors' prior was that CFAF or CFAFAT would be best. Whether the tax subtotal helps depends on how sustainable tax savings are.

**Data mechanics.**
- Xpressfeed mnemonics: OANCF, SALE, RECCH, COGS, XSGA, DP, DPC, FOPO, APALCH, INVCH, AOLOCH, SPPIV, XINT, TXT, TXACH, TXDC, SPI, DO, XI, CAPX, IBCOM. The field-by-field algebra (e.g., how AOLOCH or FOPO enter, sign conventions, missing values, YTD-to-quarter conversion) is **not given**, so exact replication requires choices.
- Fundamentals are trailing-twelve-month, updated quarterly and **lagged 4 months** (fn. 11: 99% of S&P 1500 firms file the 10-Q within 3 months).
- Historical monthly index membership, so no survivorship bias. Financials (banks, insurers, REITs; about 15%) are excluded. Negative-earnings (about 13%) and negative-OCF (about 6%) firms are kept.
- Each month, sort into deciles P1 (low) to P10 (high); one-month-ahead value-weighted returns; spread = P10 − P1. IR = annualised spread mean / annualised s.d. $=\sqrt{12}\,\bar r/\sigma$.

**Appendix A example (XYZ Corp.).** Sales 1,000; COGS 700; opex 100; depreciation 10; interest −10 / +3; tax 35; NI = 148. ΔAR +200, ΔInv +100, ΔAP$_{op}$ −50, ΔAP$_{tax}$ +90.
- Direct method: inflows $1000-200=800$; outflows $700+100+100+50=950$; $A=-150$; financing $-7$; net tax $-35+90=+55$; OCF $=-102$.
- Indirect method: $148+10-200-100-50+90=-102$.
- The point: NI (+148), core operating cash (−150) and OCF (−102) tell three different stories, and a temporary tax-payable build masks the operating cash burn. The prose says costs plus working-capital needs "totaled \$850", which contradicts the displayed 950; the arithmetic above follows the line items.

## Main results

**Correlations (Table 2).** CFODM/TA ($A$/TA) vs CFOIM/TA: 0.81; vs CFONM/TA (Novy-Marx FCF = NI + D&A − ΔWC − capex): 0.45. The same numerator over TA vs over MVE correlates only 0.28 (CFODM), 0.32 (CFOIM) and 0.47 (CFONM), so asset-scaled and price-scaled versions are **different signals** (productivity vs yield). Caveat: these are correlations of *time series of cross-sectional equal-weighted averages*, not cross-sectional correlations. The intro also quotes the 0.45 / −0.17 figures as "DCFAFAT vs CFONM", while Table 2 reports them for CFODM.

**Fama–MacBeth (Table 3)**: next-month return on TA-scaled variables plus log B/M, log ME, $r_{1,1}$ and $r_{12,2}$, independent variables winsorised at 1/99%. Coefficient [t]:

| Spec | Main variable | Fin Act | Tax Act | Non-Op | Capex | adj. $R^2$ |
|---|---|---|---|---|---|---|
| (1) GP | 0.0046 [1.81] | | | | | 5.78% |
| (2) OP | 0.0159 [3.38] | | | | | 5.52% |
| (3) $A$ | 0.0153 [3.22] | | | | | 5.64% |
| (4) GP + $A$ | GP 0.0018 [0.70]; $A$ 0.0140 [2.92] | | | | | 6.10% |
| (5) OP + $A$ | OP 0.0090 [1.11]; $A$ 0.0094 [1.18] | | | | | 6.05% |
| (7) OP + comps | OP 0.0205 [3.85] | −0.0450 [−0.84] | −0.026 [−1.70] | −0.0107 [−1.17] | −0.0171 [−1.70] | 7.22% |
| (8) $A$ + comps | $A$ 0.0194 [3.60] | −0.0577 [−1.08] | −0.0286 [−1.91] | 0.0025 [0.25] | −0.0200 [−2.03] | 7.29% |
| (9) CFOIM + comps | 0.0257 [3.71] | −0.0403 [−0.72] | −0.0223 [−1.49] | −0.0157 [−1.69] | −0.0215 [−2.18] | 7.31% |
| (10) CFONM + comps | 0.0077 [0.93] | −0.0512 [−0.92] | −0.0052 [−0.36] | −0.0233 [−2.17] | −0.0065 [−0.55] | 7.31% |

- Cash flow subsumes gross profit.
- Against **operating profit it is a draw**: (5) is jointly insignificant (collinearity), and OP stays strong in (7) with $t=3.85$.
- Capex is consistently negative (the investment / asset-growth effect). Cash taxes are only marginally negative. Financing is never significant.
- Short-term reversal ($r_{1,1}$, $t\approx-3.1$ to $-3.4$) is the only consistently significant control.

**Decile spreads (Table 4)**: monthly %, P10 − P1.

| Signal | /TA spread [t] | IR | /MVE spread [t] | IR |
|---|---|---|---|---|
| CFAFAT | 0.642 [2.14] | 0.489 | 0.716 [2.77] | 0.630 |
| **CFAF** | **0.819 [2.73]** | **0.623** | **0.766 [3.03]** | **0.692** |
| CFO | 0.786 [2.61] | 0.595 | 0.554 [1.91] | 0.436 |
| CFIM | 0.489 [1.56] | 0.356 | 0.729 [2.71] | 0.618 |
| OP | 0.488 [1.56] | 0.356 | 0.699 [1.67] | 0.380 |
| GP | 0.491 [2.10] | 0.480 | 0.581 [1.37] | 0.313 |
| NI | 0.056 [0.17] | 0.040 | 0.425 [1.19] | 0.271 |

- CFAF is best under both scalings, as the authors predicted.
- GP/TA has the highest P10 return (1.276%) but a narrower spread. Its low volatility (3.547%) gives it a respectable IR.
- NI spreads are tiny because P1 (loss firms) earns high returns (fn. 18).
- The /MVE profitability spreads are volatile: OP/MVE has a s.d. of 6.381% and a maximum month of +38.8%.
- CFAF/TA: P1 0.413%, P10 1.232%; worst/best month −12.9% / +15.3%.
- Annualised figures in the text compound the monthly mean, e.g., $(1.00819)^{12}-1\approx10.3\%$.

**Factor regressions** (White s.e.; FF3 in Table 5, FF5 in Table 6), P10 − P1 monthly α % [t]:

| Signal | FF3 α (TA) | FF5 α (TA) | FF3 α (MVE) | FF5 α (MVE) |
|---|---|---|---|---|
| CFAFAT | 0.91 [3.16] | 0.70 [2.28] | 0.56 [2.27] | 0.41 [1.56] |
| CFAF | 1.11 [3.90] | 0.78 [2.63] | 0.61 [2.51] | 0.45 [1.73] |
| CFO | 1.07 [3.69] | 0.74 [2.48] | 0.31 [1.21] | 0.16 [0.57] |
| CFIM | 0.90 [3.12] | 0.62 [2.08] | 0.67 [2.68] | 0.42 [1.63] |
| OP | 0.94 [3.64] | 0.62 [2.48] | 0.25 [0.79] | 0.10 [0.31] |
| GP | 0.59 [2.56] | 0.31 [1.29] | 0.04 [0.13] | −0.16 [−0.46] |
| NI | 0.49 [1.78] | 0.07 [0.31] | 0.52 [1.74] | 0.19 [0.65] |

- FF3 alphas for the TA-scaled cash signals **exceed the raw spreads** because the spreads have negative market and size betas. CFAF/TA: MKT −0.276, SMB −0.313, HML −0.146. The paper's "14.2% annual" is FF3 α 1.11% compounded.
- The MVE-scaled spreads load on HML (CFAF/MVE 0.456; OP/MVE and GP/MVE about 1.28). They are largely **value** in disguise.
- FF5 cuts the alphas by roughly 30%. CFAF/TA loads RMW 0.503 [2.88] and CMA 0.348 [1.68]. Only the TA-scaled cash signals and OP/TA stay significant at 5%, and CFIM/TA ($t=2.08$) and OP/TA ($t=2.48$) are close to the DCFM numbers. The MVE versions are at best marginal ($t\le1.73$).
- The paper uses Harvey–Liu–Zhu's $t>3$ hurdle, but only under FF3. Under FF5 no signal clears 3.
- GP/TA FF3 α 0.59% is close to Novy-Marx's 0.52%.
- Adding UMD and Pástor–Stambaugh LIQ, or using the Hou–Xue–Zhang q-factors, is reported as "qualitatively the same" (no tables).

## Robustness / caveats

- **Horizons.** CFAF/TA earns 2.1% over 3 months (8.7% p.a.) and 3.4% over 6 months (6.9% p.a.). CFAF/MVE earns 2.1% over 3 months (8.6% p.a.) and almost 7.5% over 12 months. CFIM/MVE and GP/MVE earn about 3.8% over 6 months. The effect tapers only slightly, but the overlapping-portfolio construction and dependence corrections are not described.
- **Turnover and costs.** Average two-way monthly turnover is 19% (cash, TA), 25% (cash, MVE), 10% (profitability, TA) and 24% (profitability, MVE). Under annual rebalancing it is 113% / 113% / 78% / 100% per year. Costs are taken as 0.882 bp per 1% of turnover (Leclerc et al. 2013), i.e., cost $\approx 0.00882\times$ turnover. That gives about 0.17% per month (cash, TA) and 0.22% (cash, MVE) vs 0.09% and 0.21% for profitability, or about 0.99% / 1.00% per year with annual rebalancing. The authors conclude that monthly rebalancing nets more. Borrow fees, market impact and capacity are ignored.
- **Subperiods** (unreported): Oct 1994–Feb 2000, Mar 2000–Jul 2007, Aug 2007–May 2009, Jun 2009–Dec 2013. Cash beats profitability in all **except the 2007–09 crisis**. This is not a crisis hedge.
- **Sector neutrality (Table 7**, sorting within 20 non-financial GICS industry groups):

| Signal | Spread [t] | IR |
|---|---|---|
| CFO/TA | 0.693 [2.57] | 0.585 |
| CFAF/TA | 0.661 [2.37] | 0.541 |
| NI/TA | 0.644 [2.43] | 0.553 |
| OP/TA | 0.340 [1.21] | 0.276 |
| GP/TA | 0.203 [0.90] | 0.204 |
| CFO/MVE | 0.774 [3.25] | 0.741 |
| OP/MVE | 0.868 [2.42] | 0.552 |

  The authors read this as GP/OP results in other studies partly reflecting long-one-industry / short-another bets. Note that NI/TA becomes competitive within industries. Panel B alphas: CFO/TA 0.99% [3.91], CFAF/TA 0.95% [3.69], OP/TA 0.64% [2.57], GP/TA 0.41% [1.98]. The caption says five factors but only MKT/SMB/HML are shown.
- Other robustness, all unreported: equal weights, including financials, ROE / return-on-capital variants and GICS-sector IRs (no consistent pattern; utilities weak everywhere).

## Critique

- **The signal choice is not independent of the data.** Fourteen signals, two scalings, four horizons, FF3/FF5 and sector-neutral variants were tested, with the winner (CFAF) declared consistent with a stated prior. No multiple-testing adjustment is made beyond citing HLZ under FF3.
- **"Over 10% annually, risk-adjusted" is the FF3 number.** Under FF5 the best signal is 0.78% per month with $t=2.63$. Much of the FF3 edge is RMW/CMA exposure: cash profitability minus investment is close to what RMW+CMA already span.
- **Direct beats indirect only in part.** Against CFIM, the DCFM advantage is clear for TA scaling in raw spreads (0.82 vs 0.49), but small after FF3/FF5 (0.78 vs 0.62 FF5) and reversed for MVE (CFIM/MVE ≥ CFO/MVE). In Fama–MacBeth, CFOIM has the *higher* t (3.71 vs 3.60).
- **Cash vs operating profit is unresolved** in Fama–MacBeth (spec. 5; OP $t=3.85$ in spec. 7). Ball et al. (2015b), cited in fn. 9 and 13, reach a similar cash-based-profitability result over 1963–2014 without the capex adjustment.
- **Reporting inconsistencies:**
  - Table 5C swaps the average returns of OP/MVE (0.581) and GP/MVE (0.699) relative to Table 4 (0.699 / 0.581).
  - Table 7 text refers to "Table 2/Table 3" where Tables 4/5 are meant.
  - Table 7B's caption says FF5 but only three factors are shown, and alphas are printed in decimals.
  - Appendix "\$850" vs 950.
  - The OANCF $=D$ vs "similar to $D-K$" wording conflicts.
- **Short, large-cap sample.** 231 months, S&P 1500 only. It is liquid, but statistically thin and pre-2014.
- Table 2's time-series-of-averages correlations say little about cross-sectional redundancy.

## Relevance for practice

- A practical recipe for a **cash-based quality signal**: $(\text{OCF before interest and tax} - \text{interest} - \text{capex})/\text{TA}$ is the paper's CFAF. Build it from TTM data with a 4-month lag. Deduct capex, and keep the TA version (productivity) separate from the MVE version (a value/yield tilt with HML loading around 0.45).
- Before claiming alpha, test it against RMW, CMA and cash-based operating profitability (Ball et al. 2015b). Expect most of the effect to be spanned by a profitability + investment model. The residual alpha in this paper, about 0.6–0.8% per month for TA scaling, is the upper bound to try to replicate.
- Sector-neutral construction matters for profitability signals. GP/TA's edge vanishes within industries, while cash-flow signals survive.
- At roughly 19% monthly turnover the costs are small for S&P 1500 names. The bigger risk is crisis drawdowns: worst months of about −12% to −13% for CFAF.
- The accounting point is useful on its own: the direct-method decomposition separates operating cash burn from tax or payables timing, which helps with screening earnings quality (Sloan-type accrual logic) and with fundamental due diligence.
