# Industry Factors and Market Factors in Equity Risk Models

**Gregory Connor · June 1999 · BARRA internal research report (7 pages), written for the design of GEM2 · Source file `Finance/73 Connor_  Industry Factors and Market Factors in Equity Risk Models_1999.pdf` · No data: a purely conceptual/econometric memo**

## Claim / contribution

- BARRA single-country models have **no explicit market factor**. Each industry factor return is market return plus the industry's non-market return. Exposures sum to one, so every asset carries unit market exposure indirectly.
- A market factor and a full industry set are **collinear**, in time series and in cross-section. Identifying both needs a linear constraint, either hidden or explicit.
- **Recommendation for GEM2:** estimate country market factors and *extra-market* industry factors jointly by constrained regression. The cap-weighted (or $\sqrt{\text{cap}}$-weighted) industry factor returns are forced to sum to zero.
- This allows **local (country) industry factors**. Almost all cross-country correlation then sits in the country-market factors, and the factor correlation matrix can be made sparse.
- For single-country models the change is "almost cosmetic". Specific returns are unchanged and part of the common return is relabeled "market". It does change industry **marginal contributions to risk (MCR)**, especially in total-risk units.

## Setup

- $n$ assets with excess returns $r_{it}$ and market weights $w_i$. The market return is $r_{mt}=\sum_i w_i r_{it}$.
- Cap-weighted industry portfolios: $r_{jt}=\sum_i\omega_{ij}r_{it}$, $j=1,\dots,k$.

**Time-series view (Section 2).**

- Market model (1): $r_{it}=\alpha_i+\beta_i r_{mt}+u_{it}$.
- Pure industry model (2): $r_{it}=\alpha_i^*+\sum_j\beta_{ij}r_{jt}+u^*_{it}$. Connor notes that time-series estimates of (2) are very unreliable for single securities. He uses it for theory only.
- Result (3): regress $u^*_{it}$ on $r_{mt}$. Then $\alpha=\beta=0$ and $u^{**}=u^*$, because $r_m$ is an exact linear combination of the $r_j$. A full set of industry exposures leaves no room for a separate market beta.
- **Indirect constrained regression** (GEM1-style): take residuals $u_{it}$ from (1) and regress them on all industry returns (eq. 4). Since $u_i\perp r_m$, the second-step coefficients satisfy a hidden linear restriction (fn. 1).
- **Direct constrained regression** (eq. 5): $r_{it}=\alpha^*_i+\beta_i r_{mt}+\sum_j\gamma_{ij}r_{jt}+u_{it}$ subject to $\sum_j\omega_j\gamma_{ij}=0$. Almost any linear constraint identifies the model. For MCR analysis the constraint must be economically sensible and understood.

**Cross-sectional view (Section 3).**

- (6) $r_i=\beta_i r_m+\varepsilon_i$. Errors in pre-estimated time-series betas bias the estimated $r_m$ (errors-in-variables).
- (7) Unit betas, $r_i=1\cdot r_m+\varepsilon_i$, is a regression on an intercept. Justification: Fama–French (1993) find that marginal market betas, after size and value, are indistinguishable from 1. Connor argues this is even more plausible with industries in the model. "It sacrifices little fit, and eliminates a substantial amount of noise."
- (8) Industry dummies: $r_i=\sum_j\delta_{ij}f_j+\varepsilon_i$, with $\sum_j\delta_{ij}=1$. Combined with (7) the design is perfectly collinear, so the intercept is absorbed by the industries.
- (9) Free betas plus dummies: $r_i=\beta_i f_m+\sum_j\delta_{ij}f_j+\varepsilon_i$. This is "near-perfect-collinearity-plus-noise". The only thing that breaks collinearity is the estimation error in $\hat\beta_i$. "Not a sound foundation for a risk model."

## Main results

There are no empirical results. The arguments are:

| Design | Collinearity handling | Assessment |
|---|---|---|
| Classic BARRA single-country (USE1): industry dummies only (8) | market dropped; embedded in industries | Rosenberg's choice was "very wise": it captures market and industry effects without errors-in-variables in betas |
| Free betas + dummies (9) | measurement error in betas only | fails; per Ron Kahn's oral history, the GEM1 team tried national-market betas + global industry dummies and it "worked very poorly" |
| GEM1 sequential: local market model in time series, then cross-sectional regression of residuals on global industry dummies + risk indices | hidden constraint (indirect method) | workable; at the time constrained regression had not been applied to equity risk models |
| Proposed GEM2: intercept/country-market factor + industries, $\sum$ cap- (or $\sqrt{\text{cap}}$-) weighted industry factor returns $=0$ | explicit constraint | preferred |

**GEM2 covariance design:**
- Set cross-country, cross-industry factor correlations (e.g. Japanese textiles vs German telecoms) to zero, pending empirical confirmation.
- For cross-country same-industry correlations, use sample estimates if they show a positive tendency (autos is the example). Otherwise set them to zero (retail).
- Alternatively, set all same-industry correlations to a common average (fn. 5), as noise reduction.

**MCR reinterpretation:**
- Today an industry MCR is the risk change from more exposure to the industry *including its market exposure*, holding other factors fixed.
- With extra-market industries it is the risk change *holding market exposure constant*. The difference is "particularly dramatic" in total-risk units.

**Product notes:**
- Converting single-country models needs no re-estimation, because specific returns are unchanged. It could be an adjustment to existing models.
- Benefit: consistency with GEM2, in line with BARRA's integrated product strategy.

## Robustness / extensions

None tested. Footnote 2 notes that (6) is pointless for estimating $r_m$, which is observable, but variants with P/E or other characteristics are used to test the CAPM. Footnote 4: constrained regression is old, but its Heston–Rouwenhorst-type use in equity risk models dates only from the 1990s.

## Limitations and critique

- **No evidence.** Two claims are asserted, not demonstrated: that local industries "substantially improve fit", and that cross-country cross-industry correlations can be zeroed. Connor himself says the latter "requires empirical confirmation".
- **Two constraints are mixed.** Section 2 constrains *exposures* ($\sum_j\omega_j\gamma_{ij}=0$). Section 3 and the conclusion constrain cross-sectional *factor returns*. The memo does not separate the two. The symbol $\omega_j$ is also never defined; earlier, $\omega_{ij}$ denotes an asset's weight within an industry.
- *Own critique (algebra):* in the indirect method, OLS of $u_i$ on the industry returns $R$ gives $\hat\gamma_i=(R'R)^{-1}R'u_i$. Write $r_m=RW$, with $W$ the industry cap shares, and use $r_m'u_i=0$. Then $W'R'R\,\hat\gamma_i=0$. The hidden restriction is therefore orthogonality of the fitted industry component to $r_m$, i.e. weights $(R'R)W$. It is not the cap-weighted restriction $\sum_jW_j\gamma_{ij}=0$ of eq. 5. So the indirect and direct methods impose different constraints, and footnote 1 is correct only in this weaker sense.
- *Own critique:* "statistically identical" (conclusion) holds for fitted values and specific returns, because the column space is unchanged. The intercept equals the cap-weighted market return only if the constraint weights and regression weights match. With $\sqrt{\text{cap}}$ WLS and a cap-weighted constraint, it does not exactly equal it.
- Unit betas rest on Fama–French (1993) and are not tested here. Residual beta dispersion beyond industries and styles is assumed to be negligible.
- Minor inconsistencies: Rosenberg's design is dated "mid-1970s" in Section 3 and "early 1970s" in Section 4. "Rowenhorst" is misspelled. Some reference details may be off (*own note:* the Fama–French 1998 volume appears to be wrong).

## Practical relevance for a quant PM

- Know which convention your risk model uses. With "industry includes market", industry MCRs in total risk are mostly market risk. Do not double-count this with a separate beta overlay.
- Never put a free-beta market column and a complete set of industry dummies in one unconstrained cross-sectional regression. Use an intercept with a cap-weighted sum-to-zero constraint. This is now standard in Barra-style and other fundamental models.
- Extra-market industry factor returns are close to market-neutral sector bets. Classic industry factor returns embed market timing. Match the definition to the strategy when backtesting or attributing sector rotation.
- For global books, use country markets plus local industries with a structured (sparse or shrunk) cross-country correlation block. This gives a cleaner decomposition of country vs sector risk than global industries alone.
- Treat unit market exposure as a sensible default in a multi-factor model. Estimating per-stock betas as cross-sectional regressors mostly adds noise.
