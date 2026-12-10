# Equity Return Decomposition Models: Theoretical Foundations and Investor Applications

**No author or date given (sources cited up to Dec 2024) · unpublished survey/report, 20 pages · Source file `Finance/Equity Return Decomposition Models_ Theoretical Foundations and Investor Applications.pdf` · no data; illustrative arithmetic and secondary-source claims only**

The document reads like a research-assistant report answering a question about return decompositions and "variance of earnings growth". Its bibliography is mostly secondary: Investopedia, Wikipedia (Grinold–Kroner), a Ben Carlson blog post (Bogle), an Alpha Architect summary (Ma et al., FAJ 2024), a Cochrane blog post (Campbell–Shiller), CFI (CAPM), an accounting-firm note (discount rates), Damodaran's notes, and Research Affiliates' CME methodology.

## Claim / contribution

- All the standard frameworks reduce expected equity return to three things: **cash yield**, **growth of that cash**, and **change in the multiple** paid. They differ in whether these are fixed or time-varying and in whether risk is explicit.
- Cash-flow decompositions (Gordon, Bogle, Grinold–Kroner, CAPE) describe *where* returns come from. Risk-factor models (CAPM, Fama–French) describe *why* expected returns differ across assets. The report treats the two views as complementary.
- Uncertainty is usually not a separate term. It enters through a higher discount rate, scenario ranges, a margin of safety, or factor premia.
- The report is a pedagogical synthesis. It has no new theory and no empirical tests.

## Setup: the frameworks

**1. Gordon growth model (constant-growth DDM).**
$$V_0=\frac{D_1}{r-g}\quad\Longrightarrow\quad r=\frac{D_1}{P_0}+g .$$
Expected return equals dividend yield plus growth, assuming constant multiples (price grows at $g$, yield stays fixed). All risk sits in $r$; there is no separate volatility parameter. Uses: valuing stable payers, and inverting index level and dividends to get an implied market return and ERP (Damodaran). Example in the text: DY 2% and growth 5% give $r\approx7\%$; with $R_f=4\%$ the implied ERP is about 3%. Multi-stage DCF (5–10 years of high growth, then a Gordon terminal value) is the usual extension.

**2. Yield + growth + valuation change (Research Affiliates).** Starting from $r_{t,t+1}=D_{t+1}/P_t+(P_{t+1}-P_t)/P_t$,
$$r_{t,t+1}\approx \text{DY}_t+g+\Delta V ,$$
where $\Delta V$ is the re-rating (change in P/E or dividend yield). Assets priced rich are expected to have $\Delta V<0$ as valuations normalize; cheap assets $\Delta V>0$.

**3. Bogle: investment return + speculative return.**
$$\mathbb{E}[R]\approx \text{DY}+\text{EPS growth}\pm\Delta(P/E).$$
- Investment return = yield + per-share earnings growth. Speculative return = change in the P/E.
- Bogle noted that dividend yields had fallen from 4–5% historically to about 2%. He noted S&P earnings grew about 5% real (6–7% nominal), and might be haircut to about 4%.
- He reported the model came close to realized S&P 500 returns over many decades. Treat it as an expected *realized* return, not a required return.
- Figure 1 (decade decomposition, 1900s–2010s): the 1980s–1990s had strong fundamentals plus rising P/E. The 2000s had low dividends, little earnings growth and a sharp P/E decline, for a total of about −1%/yr.
- The speculative term washes out over very long horizons. Over 10–15 years, starting valuation matters a lot.

**4. Grinold–Kroner.**
$$\mathbb{E}[R]=\frac{D_1}{P_0}+i+g-\Delta S+\Delta(P/E),$$
with $i$ expected inflation, $g$ real earnings growth, $\Delta S$ percent change in shares outstanding (buybacks mean $\Delta S<0$, which adds return), and $\Delta(P/E)$ multiple change. Worked example in the text: $2+2+3-(-1)+(-0.5)=7.5\%$. Against an 8% required return the market looks slightly expensive. Grinold, Kroner and Siegel (2011) used it to estimate an ERP of about 3.5–4%. The report calls it an accounting identity, not a risk-adjusted prediction. The **Fed model** (E/P vs 10y Treasury yield) is mentioned as a related, academically disputed quick check.

**5. Campbell–Shiller and CAPE.**
- Log-linear present-value identity: unexpected returns = cash-flow news − discount-rate news.
- Most long-run variation in prices comes from expected-return news. Per the Cochrane source, nearly 100% of the variance of the price/dividend ratio is due to expected returns.
- CAPE approach: $\mathbb{E}[R^{\text{real}}]\approx 1/\text{CAPE}+g^{\text{real}}+$ (valuation mean reversion).
- Ma et al. (FAJ 2024, via Alpha Architect): a three-component model (yield + growth + change in CAPE) significantly beats single-component models for 10–20-year forecasts. It also beats naive historical means.

**6. Risk-factor models.** $\mathbb{E}[R_i]=R_f+\beta_i(\mathbb{E}[R_m]-R_f)$, plus Fama–French size and value premia. There is no explicit cash-flow split here. Valuation shows up as factor exposure (e.g., the value factor picks cheap multiples).

## Main results

**Comparison of frameworks (condensed from the report's Table 1).**

| Model | Components | Valuation | Growth | Risk | Typical use |
|---|---|---|---|---|---|
| Gordon | $D_1/P_0+g$ | Constant multiple | Constant forever | All in $r$ | Stable payers; implied ERP |
| Bogle | DY + EPS growth ± $\Delta P/E$ | Mean-reverting P/E | Long-term, GDP-linked, per share | Implicit; ranges (e.g., 4–6%) | 10-year market forecasts; asset allocation |
| Grinold–Kroner | DY $+i+g-\Delta S+\Delta(P/E)$ | Explicit $\Delta(P/E)$ (reversion or trend) | Inflation + real; buybacks/issuance | Not explicit; overlay via scenarios | CFA curriculum; institutional CMAs; ERP |
| CAPE / multi-stage | Earnings yield + growth + CAPE reversion | Mean-reverting CAPE; stable terminal multiple | Near-term vs long-run | High CAPE = valuation risk; DCF rate from CAPM | 10–20-year forecasts; single-stock DCF |
| CAPM / multi-factor | $R_f$ + loadings × premia | Implicit in prices | Through factor loadings | Central input | Cost of equity; quant factor models |

**Ways to include uncertainty.**
1. **Higher discount rate.** Example values: about 7% for staples, 12%+ for a volatile tech startup.
2. **Scenarios / Monte Carlo** on growth, inflation and P/E. For example, prefer an 8–12% outcome range over −5% to +20% at the same point estimate.
3. **Margin of safety / hurdle.** For example, buy only with about 30% upside to DCF value.
4. **Factor premia.** Firms with volatile earnings trade cheaper and earn more on average; quality-minus-junk is invoked (see critique).

More formal angles mentioned:
- a stochastic DCF with growth as a random process;
- Merton's ICAPM hedging demand and the volatility risk premium;
- Campbell–Shiller variance accounting;
- mean–variance certainty equivalent $\mathbb{E}[R]-\tfrac{\lambda}{2}\sigma^2$.

Conceptually: $\mathbb{E}[R]=\text{DY}+g+\Delta V+$ uncertainty adjustment. In practice this adjustment is implemented through $r$ or scenarios. Empirically, the ERP is higher when the VIX is elevated.

**Investor applications.**
- *Discretionary.*
  - State a thesis as components, e.g., "~15% = 2% yield + ~10% growth + P/E from 12 to 15".
  - Compare DCF-implied return with the required return. An implied 5% against a required 8% means overvalued.
  - Tilt allocation, e.g., US equities at 4% vs EM at 8%.
  - Attribute realized returns, e.g., "12% = 2% dividends + 8% growth + 2% multiple". Only the growth part is likely repeatable.
- *Quantitative.*
  - Value factors (high E/P, D/P) bet on yield and on $\Delta V>0$.
  - CMA engines (Research Affiliates, BlackRock, AQR) use yield + growth + valuation reversion over about 10 years.
  - Alpha means a gap between fundamental and market-implied expected returns. Risk models scale down high-variance names.

## Robustness / extensions

There are none in the empirical sense. The only quantitative evidence is cited second-hand: Ma et al. (2024) via a blog summary, Campbell–Shiller via a blog post, Grinold–Kroner–Siegel (2011) via Wikipedia, and Bogle's track record via a blog. Campbell and Thompson (2008) is in the bibliography but, as the report admits, "not directly cited above".

## Limitations and critique

**Inconsistencies and errors in the manuscript.**
- **Truncated Bogle example.** "Expected annual stock returns would be roughly 2." The intended figure is $2+5-1=6\%$.
- **Grinold–Kroner double count.** $g$ is defined as real growth in earnings *per share*, and $\Delta S$ is then subtracted. If $g$ is already per share, buybacks are counted twice. In the standard formulation $g$ is aggregate real earnings growth, and $-\Delta S$ converts it to per-share terms. The text also says Bogle's growth "is generally per-share", which is the same ambiguity.
- **CAPE sign convention.** The text writes "earnings yield + growth − mean reversion in valuation". The mean-reversion term should be signed $\Delta(P/E)$, which can be positive or negative.
- **Approximation not stated.** $r\approx\text{DY}+g+\Delta V$ drops the cross term $g\,\Delta V$ (exact in logs, approximate in simple returns). Gordon also requires $r>g$; the report states neither.
- **Loose option argument.** The option analogy calls the volatility effect on equity-as-option "the volatility smile", which is a different phenomenon.
- **Loose factor framing.** Factor models are said to reflect "volatility" in CAPM beta. Value and quality premia are presented as risk compensation without mentioning the mispricing interpretation. It also misstates quality-minus-junk. The report says low-quality ("junk") firms earn higher average returns. In the QMJ literature (Asness, Frazzini and Pedersen; my note, not cited in the report) quality stocks earn higher risk-adjusted returns.
- **Figure 1 is unusable.** It is described but its numbers are not reproduced in the text (only the 2000s figure of about −1%/yr).
- **No author, date or provenance.** Sources are largely blogs and encyclopedias, and some citations are placeholders ("【42†】").

**My critique.**
- All examples are illustrative arithmetic, not forecasts, and none is tied to a date.
- The report does not discuss how badly $\Delta(P/E)$ forecasts perform at short horizons. It also skips how to estimate the speed of valuation mean reversion, and the overlap between "value as risk" and "value as $\Delta V$ reversion".
- Nothing on total shareholder yield, beyond the $\Delta S$ term.
- Nothing on the joint distribution of growth and valuation errors.
- Nothing on the bias of using analyst growth forecasts.

## Practical relevance for a quant PM

- Use the identity $\mathbb{E}[R]\approx\text{yield}+i+g-\Delta S+\Delta(P/E)$ as a checklist for any long-horizon CMA. Make each component explicit, and in particular do not double-count buybacks.
- Over 10–15 years the valuation term dominates. Trailing averages after a multiple expansion overstate forward returns.
- For cross-sectional work, value signals map to the yield and $\Delta V$ channels. The report adds no evidence on whether these are risk or mispricing.
- The uncertainty discussion boils down to: raise $r$, widen the scenario range, or penalize variance in the optimizer. That is standard mean–variance practice.
- Best used as an onboarding primer. For citable results, go to the primary sources (Grinold–Kroner 2002, Campbell–Shiller 1988, Ma et al. 2024).
