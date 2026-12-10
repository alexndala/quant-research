# Global Pricing of Equity

**Jeff Diermeier (CIO, UBS Asset Management) and Bruno Solnik (HEC Paris) · 2001 · *Financial Analysts Journal*, July/August 2001, pp. 37–47 · Source file `Finance/[Diermeier, Solnik] - Global Pricing of Equity 2001.pdf` · weekly (Friday close) dividend-adjusted Datastream returns, July 1989–January 1999, 1,213 firms in 8 countries; 1997 foreign-sales ratios**

## Claim / contribution

- Treat a firm as a portfolio of national activities. Its stock should then load on foreign market and currency factors in proportion to the geographic split of its activities, not according to where it is headquartered or listed.
- Empirically, exposures estimated from returns line up with the foreign-sales ratio. Domestic exposure falls and international exposure rises with foreign sales. The fit is strong in Europe and Japan and weak in the US.
- Currency exposures rise less than market exposures, which the authors read as evidence of corporate hedging.
- Implications drawn by the authors:
  - Booking 100% of each stock to its HQ country and currency misstates risk.
  - Fully hedged portfolios and currency-hedged benchmarks overhedge.
  - "Multinationals" are not a separate asset class.
  - Research should be organized by industry rather than by country.

## Setup

**Theory (Exhibit 1).** Firm value in domestic currency is $V_i=\sum_k S_kV_{i,k}$, with $V_{i,k}$ the value of distributable earnings from country $k$ (in currency $k$) and $S_k$ the exchange rate. Each national piece follows a one-factor model with unit beta, $R_{i,k}=\alpha_{i,k}+I_k+\varepsilon_{i,k}$. Assuming no correlation between currency and country factors,
$$R_i=\alpha_i+\sum_k\varpi_{i,k}I_k+\sum_k\varpi_{i,k}C_k+\varepsilon_i,\qquad \varpi_{i,k}=S_kV_{i,k}/V_i. \tag{4}$$
With corporate currency hedging, currency loadings shrink:
$$R_i=\alpha_i+\sum_k\varpi_{i,k}I_k+\sum_k\psi_{i,k}C_k+\varepsilon_i,\qquad \psi_{i,k}<\varpi_{i,k}. \tag{5}$$

**Step 1: time series per stock.**
$$R_i=\alpha_i+\beta_iI_{\text{dom}}+\sum_{\text{reg}}\gamma_{i,\text{reg}}I_{\text{reg}}+\sum_{\text{reg}}\delta_{i,\text{reg}}C_{\text{reg}}+\varepsilon_i .$$

The factors:
- $I_{\text{dom}}$: an **equal-weighted index of mostly domestic firms**, not the cap-weighted national index. The cap-weighted index is dominated by multinationals; the top six Dutch multinationals are over 60% of Dutch market cap.
- $I_{\text{reg}}$: Europe, North America and Asia indices in local currency (ECU, USD, JPY). Each excludes the firm's own country. US and Japanese firms get only the two other regions.
- $C_{\text{reg}}$: the domestic-currency value of ECU, USD and JPY.

Net international exposure is $\sum\gamma$ and net currency exposure is $\sum\delta$. Both are measured *beyond* what is already in the domestic factor.

**Step 2: cross-section per country.** $\text{Expo}_i=\lambda_0+\lambda_1F_i+e_i$, where $F_i$ is the 1997 foreign/total sales ratio. Predictions under global pricing:

| Exposure | $\lambda_0$ | $\lambda_1$ |
|---|---|---|
| Domestic $\beta$ | 1 | −1 |
| International $\sum\gamma$ | 0 | +1 |
| Currency $\sum\delta$ | 0 | positive, below the market slope if firms hedge |

Under segmentation ("location of trade"), all slopes are 0. The authors expect slopes below 1 in magnitude (note 15) because:
- the domestic proxy is not purely domestic;
- $F_i$ is measured with error, which biases slopes down;
- the 1997 ratio overstates earlier internationalization;
- the two-step procedure suffers from errors in variables.

**Universe (Table 1).** Firms per country, with the domestic-revenue threshold for entry into $I_{\text{dom}}$:

| | FR | DE | IT | JP | NL | CH | UK | US | Total |
|---|---|---|---|---|---|---|---|---|---|
| Firms | 89 | 85 | 44 | 208 | 39 | 86 | 200 | 462 | 1,213 |
| Threshold | 75% | 85% | 85% | 99% | 65% | 60% | 99% | 99% | |

How the sample was built:
- Thresholds were chosen "arbitrarily" and by country, so that each domestic index is diversified.
- Firms with a major corporate event (e.g., a large cross-border acquisition) were excluded, and firms had to be listed continuously.
- Sales sources: Datastream/Worldscope/FactSet for Europe, Nomura for Japan, Morgan Stanley for the US.
- Data quality forced heavy cleaning. One vendor showed Boeing with 1% foreign revenue. Banks report at holding-company level. Some Europeans report "Europe" as domestic.
- Only about 500 US firms had data in all sources; 462 remained after screening.

## Main results

**Case study: SmithKline Beecham** (UK firm with 8% UK sales; about 50% US sales per the company).
- Domestic exposure 0.17.
- Net international exposure 0.94 (Asia 0.08, Europe 0.31, US 0.55).
- Net currency exposure 0.46 (yen 0.08, euro 0.27, dollar 0.27).
- A 1% sterling depreciation raises the sterling price by about 0.46%. So a US holder is only partly exposed to sterling, and a UK holder is heavily exposed to foreign currencies.

**Cross-sectional slopes (Tables 2–4; standard errors in parentheses; adjusted $R^2$).**

| Country | Dom. $\lambda_0$ | Dom. $\lambda_1$ | $R^2$ | Intl $\lambda_0$ | Intl $\lambda_1$ | $R^2$ | FX $\lambda_0$ | FX $\lambda_1$ | $R^2$ |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| France | 0.79 | −0.53 (0.12) | 17% | 0.13 | 0.61 (0.16) | 13% | 0.08 | 0.40 (0.17) | 6% |
| Germany | 1.03 | −0.32 (0.15) | 4% | −0.04 | 0.73 (0.12) | 31% | −0.06 | 0.38 (0.12) | 9% |
| Italy | 1.01 | −0.32 (0.12) | 13% | −0.03 | 0.49 (0.09) | 40% | 0.02 | 0.01 (0.13) | 0% |
| Japan | 1.06 | −0.56 (0.12) | 10% | −0.03 | 0.59 (0.08) | 22% | −0.03 | 0.56 (0.07) | 24% |
| Netherlands | 1.07 | −0.79 (0.15) | 41% | −0.12 | 0.79 (0.13) | 49% | −0.13 | 0.46 (0.15) | 19% |
| Switzerland | 0.97 | −0.51 (0.09) | 29% | −0.08 | 0.55 (0.09) | 32% | 0.02 | 0.08 (0.08) | 0% |
| UK | 0.96 | −0.28 (0.07) | 4% | 0.01 | 0.35 (0.05) | 22% | −0.05 | 0.29 (0.04) | 17% |
| US | 0.93 | **+0.26** (0.09) | 3% | 0.03 | 0.13 (0.04) | 2% | 0.00 | 0.16 (0.05) | 3% |

- **Domestic intercepts** are close to 1 (0.93–1.07), except France at 0.79.
- **Domestic slopes** are negative everywhere except the US.
- **International slopes** are positive and significant in all countries. Adjusted $R^2$ is large except in the US.
- **Netherlands** (the authors' showcase): domestic $\lambda_0=1.07$ (s.e. 0.10) is not different from 1, and $\lambda_1=-0.79$ is not different from −1 at 1%. International $\lambda_0=-0.12$ is not different from 0, and $\lambda_1=0.79$ is not different from 1. A Dutch firm with 50% foreign revenue has a predicted domestic beta of $1.07-0.79\times0.5\approx0.67$ (Figure 1 shows the scatter).
- **Currency slopes are below international slopes** (e.g., NL 0.46 vs 0.79), which points to hedging. The gap is largest in Switzerland (0.08) and Italy (0.01). Swiss firms are seldom listed abroad and smooth CHF earnings. Japan has the largest currency slope (0.56): exporters rise strongly when the yen falls (cf. Bodnar, Marston and Dumas 2000).
- **The US is the exception.** International exposure barely rises with foreign sales, which matches Lombard, Roulet and Solnik (1999). The proposed explanation: the US economy is so large and open that it is "more international internally".

**Portfolio implication: the Swiss market (Table 5; cap-weighted average exposures).**

| Factor | Asia | Europe | US | Total |
|---|---:|---:|---:|---:|
| Domestic $\beta$ | | | | 0.45 |
| Foreign market $\gamma$ | 0.07 | 0.38 | 0.15 | 0.60 |
| Foreign currency $\delta$ | 0.10 | 0.10 | −0.07 | 0.13 |

- A Swiss-only portfolio already carries substantial foreign exposure through Nestlé, Novartis, Roche and UBS. HQ accounting would book it 100% Swiss.
- Swapping Alusuisse (domestic exposure 1.04) for Roche (0.04) materially changes Swiss exposure, while country weights stay unchanged.
- Such a portfolio is still poorly diversified. It is concentrated in five or six names and missing whole industries (TMT).

## Robustness / extensions

These checks are described but not tabulated:
- **Domestic index:** varied thresholds, excluded the domestic-index members from the cross-section, and used FTSE "local" indices. Coefficients changed slightly; conclusions did not.
- **Other activity proxies:** profits and assets give the same conclusions. These samples are smaller and biased toward multinationals. The three proxies have correlation above 0.9 (Rugman 1976).
- **Joint estimation:** a multivariate estimation that constrains each exposure to $\lambda_0+\lambda_1F_i$ points the same way.
- **Two five-year subperiods:** no increase in $\lambda_1$. The authors conclude that developed markets were already integrated in the early 1990s. What changed was firms' real globalization through exports and cross-border M&A. Cited IDC figures for cross-border M&A: \$40B/yr in 1989–93, \$160B/yr in 1994–98, over \$500B in 1999, over \$1T in 2000.

## Limitations and critique

**Inconsistencies in the manuscript.**
- **US currency slope.** The text says currency slopes are always below international slopes "except in the case of the United States, where they are almost identical". In fact the US currency slope (0.16) is *above* the international slope (0.13).
- **US domestic slope.** It has the wrong sign (+0.26, s.e. 0.09, significant). The text discusses only the weak international slope and never addresses this.
- **Dependence assumption.** The derivation of (4) assumes no correlation between currency and country factors. Equation (5) and the hedging interpretation then rely on exactly that correlation being non-zero. The step from (4) to (5) is a reinterpretation, not a derivation.
- **Typo.** The UK currency intercept standard error is printed as "0.02)".

**My critique.**
- **Errors in variables.** Exposures come from a first-stage time series with sampling error, and $F_i$ is static and noisy. Cross-sectional standard errors ignore the first-stage error.
- **Hedging interpretation.** A currency slope below the market slope is consistent with hedging. It is equally consistent with foreign-currency costs (natural hedges), local financing, or pricing-to-market. The paper cannot tell these apart.
- **Mechanical link.** Membership of the equal-weighted domestic index is defined by the domestic-sales share, the same variable as $F_i$. The authors report that excluding index members from the cross-section leaves conclusions unchanged, but give no numbers.
- **Collinearity.** Regional indices and currencies are correlated, and US/Japan use only two regions. Individual $\gamma_{\text{reg}}$ and $\delta_{\text{reg}}$ are noisy. Only the sums are tested.
- **No asset-pricing test.** The authors acknowledge there is no formal test of integration and no pricing of risk premia. Results cover 8 developed markets only, and the survivor-like sample (continuous listing, no large M&A) excludes the firms whose geographic mix changed most.
- Robustness results are not reported numerically.

## Practical relevance for a quant PM

- **Risk models.** HQ-country dummies with unit loadings mismeasure exposure for multinationals. Estimate country/region and currency loadings, or tie them to geographic revenue shares. Build the "local" factor from domestic firms.
- **Exposure reporting.** Report holdings-weighted $\beta$, $\gamma$ and $\delta$ alongside HQ weights. Swaps such as Alusuisse→Roche change true exposure while country weights stay constant.
- **Currency overlays.** Hedge to estimated stock-level currency exposure, not to accounting currency weights. Otherwise expect overhedging, especially for Swiss- or Italian-type firms with low $\delta$. Fixed hedge ratios by country are inappropriate.
- **No "multinational" bucket.** Internationalization is continuous in $F_i$.
- **Home bias.** For MNC-heavy markets (CH, NL), home bias measured in factor space is smaller than in listing space, but idiosyncratic and industry concentration remains.
- **US names.** Foreign-sales-based loadings for US names will be weak predictors of foreign beta.
- **Data as an edge.** Geographic segment data are messy, so careful cleaning is a source of advantage (the authors' point on analyst edge).
