# Carry

**Ralph S. J. Koijen, Tobias J. Moskowitz, Lasse Heje Pedersen, Evert B. Vrugt · 2018 · *Journal of Financial Economics* 127, 197–225 · 29 pp. · DOI 10.1016/j.jfineco.2017.11.002 · Source file `Finance/Carry_KoijenMoskowitzPedersenVrugt_2018.pdf` ([PDF](../../Finance/Carry_KoijenMoskowitzPedersenVrugt_2018.pdf)) · Data: monthly futures, forwards and synthetic futures in 9 strategies. Earliest starts are US Treasuries Aug 1971, credit Feb 1973, commodities Feb 1980, FX and bonds Nov 1983, equities Mar 1988 and index options Jan 1996. Samples end Sep 2012 (options Dec 2011).**

*This is the published version, with Appendices A–D. Printed page = PDF page + 196.*

## Claim / contribution

- Define carry for **any** asset as the futures return when the spot price stays constant. Then return = carry + expected price appreciation + shock. Carry is observable ex ante and model-free; expected appreciation is not.
- A rank-weighted long/short carry trade earns positive returns in all nine strategies: global equities, 10Y bond levels, 10Y–2Y slopes, US Treasury maturities, commodities, currencies, US credit, index calls and index puts. The average Sharpe ratio is **0.78**. The volatility-weighted **global carry factor (GCF)** has a Sharpe ratio of **1.20** before costs.
- Panel regressions **reject a generalized uncovered interest parity / expectations hypothesis (UIP/EH)**, i.e., that carry is offset by price moves. The predictive slope on carry exceeds 1 in equities, bond levels, credit and currencies, and lies in $(0,1)$ in Treasuries, commodities and puts.
- Carry is not spanned by value, momentum or time-series momentum (TSMOM), and it largely spans the classic predictor in each asset class (dividend yield, yield spread, credit spread, short volatility). Downside, liquidity and volatility risk, and global recessions, explain **part** of the premium but not all of it.

## Setup

**Definition.** For a futures contract expiring at $t+1$ with capital $X_t$ per contract:
$$r_{t+1}=\frac{F_{t+1}-F_t}{X_t},\qquad C_t=\frac{S_t-F_t}{X_t},\qquad r_{t+1}=C_t+E_t\!\left[\frac{\Delta S_{t+1}}{X_t}\right]+u_{t+1}.\quad(3\text{–}5)$$
The default is full collateral, $X_t=F_t$, so $C_t=(S_t-F_t)/F_t$. Carry and returns must use the same $X_t$; doubling leverage doubles both.

**Per asset class** (eqs. 7–18):

| Asset | Carry | Interpretation |
|---|---|---|
| Currency (CIP forward) | $(r^{f*}-r^f)/(1+r^f)$ | Rate differential; use quoted forwards even if covered interest parity fails |
| Equity index | $\big(E^Q_t D_{t+1}/S_t-r^f\big)\,S_t/F_t$ | **Forward-looking** dividend yield minus local short rate |
| Commodity | $(\delta_t-r^f)/(1+r^f-\delta_t)$ | Net convenience yield, i.e. the **basis** |
| Bond, $\tau$ periods to maturity | $C^\tau_t=\frac{S^{\tau-1}_t-F^\tau_t}{F^\tau_t}=\frac{(1+y^\tau_t)^\tau}{(1+r^f)(1+y^{\tau-1}_t)^{\tau-1}}-1\approx\underbrace{(y^\tau-r^f)}_{\text{slope}}\underbrace{-D^{mod}(y^{\tau-1}-y^\tau)}_{\text{roll-down}}$ | Hold the **yield curve** fixed, not the bond price |
| Treasuries, credit, slope | Carry and return divided by duration, $X=F^\tau D^\tau$ (14). Slope position: $C^{10Y}-C^{2Y}$, each duration-scaled (15) | Risk-equalized positions |
| Option $j$ | $\frac{G^j(\tau-1,K;S_t,\sigma_{t,\tau-1})}{(1+r^f)G^j(\tau,K;S_t,\sigma_{t,\tau})}-1\approx\frac{-\theta+\nu(\sigma_{\tau-1}-\sigma_\tau)}{G}-r^f$ | Theta decay plus roll-down on the implied-volatility term structure; the exact ratio is used |

The maturity-sensitive definition is justified by noting that $\tau=1$ makes the alternative ("same-dated claim's price unchanged") absurd, and that $\tau=\infty$ nests equities and FX. Foreign-currency futures with FX-hedged margin (App. C) have return $\frac{F_{t+1}-F_t}{F_t}+\frac{\Delta e}{e}\frac{F_{t+1}-F_t}{F_t}$ and the same carry. Unhedged margin adds $r^{f*}-r^f$ to carry.

**Universe** (Table 1, App. D):
- **Equities:** 13 index futures (Bloomberg). Returns come from the front contract rolled 3 days before expiry; carry uses a curve interpolated to 1 month.
- **FX:** 19 countries including the legacy EMU currencies and the US as a zero reference; the text also says "20 FX forward contracts". Sources are Barclays Bank International (BBI) before 1997 and WMR/Reuters after, with a cleaning algorithm that flags implied rates more than 2 pp from IBOR.
- **Commodities:** 24 commodities. Returns are GSCI excess-return indices, rolled on business days 5–9; carry uses the nearest three contracts (LME metals: cash and 3-month).
- **Bonds:** 10 countries of synthetic 10Y bond futures from zero curves (Wright to May 2009, then Bloomberg), with correlation >0.95 to actual futures where those exist; the same curves give the 10Y–2Y slopes.
- **US Treasuries:** six CRSP maturity buckets, 1–12 to 61–120 months, with carry from Gürkaynak–Sack–Wright yields.
- **Credit:** 8 Barclays indices (intermediate and long × AAA/AA/A/BAA).
- **Options:** OptionMetrics, 1996–2011, nine index groups. Each month, take options 30–60 days from expiry in two delta buckets per index (OTM 0.2–0.4 and ATM 0.4–0.6 in absolute delta), picking by volume, then open interest, then price; hold 1 month.

**Portfolios.** Rank weights $w^i_t=z_t[\operatorname{rank}(C^i_t)-(N_t+1)/2]$, scaled to \$1 long and \$1 short (19), rebalanced monthly. The portfolio's own carry, $\sum_i w^iC^i$, is always positive (22). Variants:
- Carry1m: current signal.
- Carry1–12: 12-month average signal, which removes dividend and commodity seasonality.
- Carry2–13: the same average lagged one month (App. B).
- Timing: $w^i_t=z_t[2\mathbf 1(C^i_t>\bar C)-1]$ with \$2 gross, with $\bar C=0$ or the expanding mean (24).

The **GCF** weights each class by 10%/full-sample volatility.

## Main results

**Table 2 (annualized %, Sharpe ratio (SR); EW = passive equal-weight long).**

| Strategy | Carry1m mean | Vol | Skew | SR | EW SR | Classic predictor SR | Carry1–12 SR | Carry2–13 SR |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Global equities | 9.58 | 10.48 | 0.24 | 0.91 | 0.33 | D/P 0.36 | 0.58 | 0.44 |
| 10Y bonds (level) | 3.85 | 7.45 | −0.43 | 0.52 | 0.74 | Yield 0.46 | 0.46 | 0.49 |
| 10Y–2Y (slope) | 0.68 | 0.66 | 0.33 | 1.03 | 0.01 | – | 0.35 | 0.26 |
| US Treasuries | 0.46 | 0.67 | 0.47 | 0.68 | 0.57 | – | 0.78 | 0.77 |
| Commodities | 11.22 | 18.78 | −0.40 | 0.60 | 0.08 | Basis 0.60 (identical) | 0.65 | 0.58 |
| Currencies | 5.29 | 7.80 | −0.68 | 0.68 | 0.36 | (carry itself) | 0.55 | 0.52 |
| Credit | 0.24 | 0.52 | 1.31 | 0.47 | 0.34 | Spread 0.07 | 0.46 | 0.45 |
| Calls | 63.55 | 171.51 | −2.82 | 0.37 | −0.23 | Short vol 0.33 | 0.27 | 0.45 |
| Puts | 178.90 | 99.30 | −1.75 | 1.80 | −1.01 | Short vol 0.33 | 1.52 | 1.39 |
| **GCF** | 7.18 | 5.96 | −0.03 | **1.20** | 0.40 | – | 1.12 | 1.10 |

- The GCF has excess kurtosis 5.40, against 9.28 for the passive EW mix. Skew is mixed: mildly negative for FX (−0.68), bond level and commodities, positive for equities, slope, Treasuries and credit, and strongly negative for options. So crash risk alone, the usual currency-carry story, does not generalize.
- Regional/group carry (Panel B) still works: equities SR 0.54, bond level 0.44, slope 0.85, commodities 0.48, FX 0.44.
- Cross-class correlations are small (Table 7): of 36 pairs, 24 are positive and 10 significant at 5%.

**Spanning (Table 3, monthly α %).**
- Regressing carry on the classic predictor gives: equities 0.77 ($t$=4.36; correlation with D/P only 9.0%), bond level 0.05 (1.22; correlation 94.4%, β=0.91), credit 0.02 (2.96), calls 5.11 (1.45), puts 14.29 (6.84).
- Reverse regressions all have insignificant α (e.g., D/P on carry 0.27, $t$=1.42).
- In bonds, carry and yield spread are essentially the same strategy: neither has significant α on the other.

**Panel regressions $r^i_{t+1}=a^i+b_t+cC^i_t+\varepsilon$ (Table 4, $t$ clustered by time).**

| Class | $c$ (both FE) | $t$ | $c$ (time FE only) | $c$ (no FE) |
|---|---:|---:|---:|---:|
| Equities | 1.22 | 4.18 | 1.15 | 1.28 |
| Bond level | 1.44 | 3.08 | 1.19 | 1.47 |
| Bond slope | 0.81 | 4.91 | 0.83 | 0.48 |
| Treasuries | 0.45 | 2.65 | 0.59 | 0.64 |
| Commodities | 0.01 | 0.13 | 0.07 | 0.06 |
| Currencies | 1.09 | 2.69 | 0.82 | 1.28 |
| Credit | 1.46 | 2.01 | 1.20 | 2.07 |
| Calls | 0.16 | 0.77 | 0.15 | −0.05 |
| Puts | 0.60 | 4.16 | 0.54 | 0.77 |

- $c=0$ is generalized UIP/EH, $c=1$ means price changes are unpredictable, and $c>1$ means prices move in carry's favor. Equities with $c>1$ fit the discount-rate story: high expected return → low price → high carry. The $t$-stats test $c=0$; the paper notes $c$ is mostly not significantly different from 1.
- The traded long/short carry portfolio corresponds to the **time-FE-only** column.
- **Static vs dynamic** (Table 5): the cross-sectional correlation of average carry with average return is 98.5% (slope), 99.3% (Treasuries), 97.0% (credit) and 83.9% (commodities), but only 11.7% for equities. For Treasuries, credit and slope, the carry trade is therefore largely a **persistent tilt** (long steep, long-maturity or low-grade, duration-scaled). Equity carry is mostly dynamic.

**Timing (Table 6, SR; threshold zero / expanding mean).**

| Class | Zero | Mean |
|---|---:|---:|
| Equities | 0.41 | 0.75 |
| Bond level | 0.65 | 0.69 |
| Slope | 0.44 | 0.46 |
| Treasuries | 0.60 | 0.31 |
| Commodities | 0.40 | 0.75 |
| Currencies | 0.78 | 0.53 |
| Credit | 0.64 | 0.59 |
| Calls | 0.23 | −0.14 |
| Puts | 1.01 | 0.96 |
| GCF | 0.93 | 0.94 |

The two GCF timing versions correlate 59%.

**Other factors (Table 8, monthly α % with passive + value + momentum + TSMOM).**
- Equities 0.82 (4.71); bond level 0.33 (3.08); slope 0.05 (5.01); Treasuries 0.02 (2.74); currencies 0.30 (2.31); credit 0.02 (1.70); calls 6.93 (2.15); puts 12.55 (4.55); **GCF 0.51 (6.74)**.
- Commodities fall from 0.93 to 0.64 (2.57): value −0.21 and momentum +0.29 offset each other, and $R^2$ rises to 20%.
- Calls are insignificant against passive alone, 3.21 (1.07), because of a −0.34 passive beta.

**Turnover and costs (Table 9).** Turnover $=\tfrac14\sum_i|w^i_{t-1}(1+r^i_t)-w^i_t|$, ×12 for annual. Costs for liquid classes use Bollerslev et al. (2016) half-spreads; options use OptionMetrics closing spreads; credit has no cost estimate.

| Carry1m | Turnover/yr | SR, 0 half-spreads | 1 | 2 | 5 |
|---|---:|---:|---:|---:|---:|
| Equities | 6.2 | 0.91 | 0.90 | 0.88 | 0.82 |
| Bond level | 1.4 | 0.52 | 0.51 | 0.51 | 0.49 |
| Slope | 2.3 | 1.03 | 0.93 | 0.84 | 0.55 |
| Treasuries | 2.5 | 0.68 | 0.63 | 0.57 | 0.39 |
| Commodities | 3.6 | 0.60 | 0.58 | 0.57 | 0.53 |
| Currencies | 1.1 | 0.68 | 0.67 | 0.66 | 0.63 |
| Calls | 6.7 | 0.37 | −0.77 | −1.62 | −3.18 |
| Puts | 6.4 | 1.80 | 0.42 | −0.67 | −2.71 |

Carry1–12 cuts turnover (e.g., equities to 1.4, commodities 1.1, FX 0.5, Treasuries 0.5) but barely for options (puts 5.6), whose SR goes from 1.52 to 0.20 at one half-spread.

**Risk explanations.**
- **Henriksson–Merton** ($r=\beta_0+\beta_{mkt}r_m+\beta_{down}\max(0,-r_m)$, local passive market, returns scaled to 10% vol; Table 10A): downside betas are significant only for calls (−1.21, $t$=−9.60) and puts (−0.74, $t$=−7.49). Intercepts become insignificant for equities (0.42, $t$=1.30), bond level (1.78) and Treasuries (0.39).
- **Lettau–Maggiori–Weber** (CRSP market; Fama–MacBeth (FM)): downside-risk price 0.017 ($t$=4.89), but the market-risk price is −0.019 ($t$=−2.65), the wrong sign. The model explains bond level, commodities and options. Alphas remain for equities 0.91% (5.38), slope 0.79% (5.14), Treasuries 0.85% (5.76), FX 0.27% (2.70) and credit 0.35% (2.90).
- **Liquidity and volatility** (Table 11; liquidity is the Asness et al. first principal component, 1987–2011; volatility is ΔVXO from 1986):
  - Currency carry loads +2.19 ($t$=3.01) on liquidity and −0.15 ($t$=−4.46) on ΔVXO. Credit +3.89 (3.34); puts +1.26 and −0.13.
  - FM prices: liquidity 0.16 ($t$=3.53), volatility −2.28 ($t$=−2.65).
  - **Currency carry is fully explained** (α −0.08%, $t$=−0.64), as are bond level, commodities and calls. Alphas remain for equities 0.71% (4.09), slope 0.61%, Treasuries 0.94% (5.98) and puts 0.70%. Credit turns significantly negative (−0.31%, $t$=−5.46).
  - **Treasury carry hedges both risks** (liquidity −0.29; volatility +0.10, $t$=2.37), so it is the hardest strategy to explain.
- **Drawdowns** (App. A, cumulative-sum drawdown): the three largest GCF drawdowns are Aug 1972–Sep 1975, Mar 1980–Jun 1982 and Aug 2008–Feb 2009, all during global recessions (GDP-weighted regional dummies). In these episodes, all carry strategies underperform their passive benchmarks.

## Robustness / caveats

- **Robustness checks:** carry1–12, carry2–13 (no overlap between signal and return data: GCF SR 1.10), regional aggregation, dropping each month's first trading day, excluding the DAX (a total-return index), and including all five Frazzini–Pedersen option delta groups (said to be stronger, not shown).
- **GCF sizing is look-ahead.** It uses full-sample volatilities, so the paper's claim that timing is "fully out of sample" holds per class but not for the GCF.
- **GCF composition changes over time.** Before 1980 it contains only Treasuries and credit, so the 1972–75 "global" drawdown is a fixed-income event. Equities enter only in 1988 and options in 1996, so the SR of 1.20 averages different regimes.
- **Units.** Duration-scaled Treasury, slope and credit returns are tiny (0.24–0.68% a year) and need large notional leverage. Option returns are per dollar of premium, with means of 64–179% a year. Average option carry in Table 1 is about −520% to −770% a year (theta), so the option trade is long the *least negative* carry.
- **Text–table inconsistencies:**
  - The text says the slope coefficient exceeds 1, but all four Table 4 estimates are below 1.
  - The text says the bond forward rate is the gross ratio $(1+y^\tau)^\tau/(1+y^{\tau-1})^{\tau-1}$, but eq. (12) uses it as a net rate.
  - The low-market state is $r_m<\mu-\sigma$ in the text but "one standard deviation below zero" in the Table 10 caption.
  - Table 10 says returns are scaled to 10% vol, yet the Henriksson–Merton option intercepts are 49.69 and 43.14.
  - The main text extrapolates commodity spot from the **two** nearest contracts; App. D interpolates from **three**.
  - Treasuries use six CRSP buckets, but Table 1 labels them 1, 2, 3, 5, 7 and 10 years.
- **Replication gaps:** option-surface interpolation for the $\tau-1$ price, startup rules for carry1–12, tie handling, exact cost inputs, and inference choices for the time-series regressions. The FX cleaning step uses quotes from one day after month-end.

## Critique

- The real contribution is **measurement**: one payoff-based definition that maps cleanly to dividend yield, basis, slope plus roll-down, and theta. The predictive evidence is uneven. Strong, cost-robust results: equities, FX, commodities, slope (but only carry1m) and Treasuries. Bond-level carry is just the yield spread and does worse than passive (SR 0.52 vs 0.74). Option results disappear after costs.
- **Equity carry1m is partly a dividend-season trade.** Its SR falls from 0.91 to 0.58 (carry1–12) and 0.44 (carry2–13), and turnover is 6.2 a year. Slope carry falls from 1.03 to 0.35. The Table 2 SRs therefore rely on the freshest signal.
- The fixed-effect decomposition shows that for Treasuries, credit and slope the premium is mostly a static tilt. That is closer to a term or credit premium (and to "betting against beta" in duration-scaled bonds) than to a time-varying carry signal. The Treasury timing SR is only 0.31 against the expanding mean.
- The paper says carry "spans" classic predictors. That rests on insignificant reverse-regression alphas, which means the tests fail to reject spanning; it is not evidence that spanning holds. In bonds the relation is mutual.
- The risk story is mixed by construction. Liquidity and volatility explain the classic currency carry trade completely but not equities or Treasuries, and the Lettau–Maggiori–Weber market price has the wrong sign. The 1.2 SR rests on low cross-class correlation, but common recession drawdowns undo that diversification exactly when it matters.

## Relevance for practice

- **Signal construction:** compute carry as $(S-F)/F$ from tradable curves (bond carry = slope + roll-down; equity carry = implied forward dividend yield minus the local rate). Duration- or volatility-scale positions within a class, and use rank weights. Average over 12 months where seasonality exists (equities, commodities) to cut turnover by roughly half or more at a modest SR cost.
- **Portfolio use:** a multi-asset carry sleeve diversifies value, momentum and TSMOM (no significant GCF loadings). Expect losses in global recessions, liquidity crunches and volatility spikes, i.e., it behaves like a short-volatility / funding-liquidity exposure in FX, credit and puts. Treasury curve carry is the natural internal hedge.
- **Skip option carry** unless execution is far better than closing spreads; also stress-test equity carry against dividend-season effects. Size the GCF with rolling, not full-sample, volatility.
- **Related work:** Asness–Moskowitz–Pedersen (2013) *Value and Momentum Everywhere* (same rank-weighting and liquidity factor); Moskowitz–Ooi–Pedersen (2012) TSMOM; Lettau–Maggiori–Weber (2014) downside risk; Brunnermeier–Nagel–Pedersen (2008) currency crashes; Fama (1984) forward premium.
