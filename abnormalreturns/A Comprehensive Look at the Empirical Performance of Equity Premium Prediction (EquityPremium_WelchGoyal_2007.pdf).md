# A Comprehensive Look at the Empirical Performance of Equity Premium Prediction

**Ivo Welch & Amit Goyal · 2008 (advance access March 2007) · *Review of Financial Studies* 21(4), 1455–1508, doi:10.1093/rfs/hhm014 · 54 pp. · Source file `Finance/EquityPremium_WelchGoyal_2007.pdf` ([PDF](../../Finance/EquityPremium_WelchGoyal_2007.pdf)) · Data: S&P 500 equity premium, annual 1871–2005 (Shiller + CRSP), monthly 1927–2005 (CRSP); ~17 published predictors + kitchen sink, model selection, $cay$**

"Recent" always means the paper's endpoint (2005), not today.

## Claim / contribution

A common audit of the published equity-premium predictors, using the same data construction, horizons (1-month, 1-year, 5-year), sample conventions, and a hard, implementable null: the **prevailing (expanding) historical mean** premium. Main findings as of end-2005:

1. Most predictors are **not even in-sample (IS) significant** over the full sample; at the annual horizon only $b/m$, $i/k$, $ntis$, $eqis$ and the kitchen sink are (10% two-sided).
2. Out of sample (OOS), almost all models **underperform** the historical mean; their apparent success is concentrated before and especially **during the 1973–75 Oil Shock**, with poor IS *and* OOS performance over 1976–2005.
3. The failure pattern is **instability, not low power**: low-power OOS tests would predict badly early (few estimation data) and well late; the models do the opposite.
4. The models would not have helped a real-time investor time the market. Judgment is reserved for $eqis$; $i/k$ (and perhaps $caya$) look promising at 5-year horizons but rest on few independent observations.

The authors stress the analysis is conservative in favour of the predictors: variables were chosen *because* they had been published on the same history, so this is pseudo-OOS (parameter estimation is real-time, variable selection is not).

## Setup

Predictive regression and forecasts (recursive, expanding window — the paper calls it "rolling" but no data are dropped):

$$
r^e_t=\gamma_0+\gamma_1 x_{t-1}+\varepsilon_t,\qquad
\hat r^{A}_t=\hat\gamma_{0,t-1}+\hat\gamma_{1,t-1}x_{t-1},\qquad
\hat r^{N}_t=\tfrac{1}{t-1}\textstyle\sum_{s<t} r^e_s .
$$

**Data.** Dependent variable: continuously compounded S&P 500 total return minus the short rate (Tables 1–2 use log premia; Table 3 uses simple returns to match Campbell–Thompson). Pre-1920 risk-free rate is imputed from NYC commercial paper: $\widehat{tbill}=-0.004+0.886\,CP$ (1920–1971 fit, $R^2=95.7\%$; premia with actual vs. imputed T-bill correlate 99.8%). Premium mean (s.d.): 4.85% (17.79%) 1872–2005; 6.04% (19.17%) 1927–2005; 4.03% (15.70%) 1965–2005.

**Predictors.** $d/p$ (log 12m dividends − log price), $d/y$ (vs. lagged price), $e/p$, $d/e$ (S&P earnings after 1987 interpolated from quarterly), $svar$ (sum of squared daily returns), $csp$ (Polk–Thompson–Vuolteenaho cross-sectional beta premium, 1937:5–2002:12), $b/m$ (Dow Jones, prior-year-end book; Jan–Feb use book two year-ends back), $ntis$ (12m net issues / NYSE cap, with $\text{NetIssue}_t=\text{Mcap}_t-\text{Mcap}_{t-1}(1+vwretx_t)$, implicitly −100% delisting returns), $eqis$ (Baker–Wurgler equity share of issuance), $tbl$, $lty$, $ltr$, $tms=lty-tbl$, $dfy$ (BAA−AAA), $dfr$ (corp − govt long return), $infl$ (CPI, lagged an extra month for release), $i/k$ (Cochrane). Plus:
- **all**: kitchen-sink OLS on all variables (excl. $cay$).
- **ms**: each period, choose among all $2^K$ subsets the one with the lowest cumulative OOS prediction error to date (Rissanen; Bossaerts–Hillion).
- **$cay$**: Lettau–Ludvigson DOLS $c_t=\alpha+\beta_a a_t+\beta_y y_t+\sum_{i=-k}^{k}(b_{a,i}\Delta a_{t-i}+b_{y,i}\Delta y_{t-i})+\epsilon_t$, $k=8$ quarterly, $k=2$ annual (annual series rebuilt for 1945–2005). **$cay^p$** uses full-sample construction coefficients (look-ahead, as in L&L's "OOS" exercise); **$cay^a$** re-estimates the cointegrating regression with data up to $s$ only. **$cay3$** (monthly) puts $c,a,y$ separately into the forecasting regression.

**Sample conventions.** (i) OOS forecasts start 20 years after data begin; (ii) start in 1965 (or 20 years after data, if later); (iii) discard pre-1927 data entirely. Post-WWII-only estimation (Lewellen) changes some significance (notably $d/p$ and the Oil Shock) but not the conclusions.

**Statistics** (eq. 6–7), with $e^N,e^A$ OOS errors and $h$ the overlap:

$$
R^2_{OOS}=1-\frac{MSE_A}{MSE_N},\quad
\Delta RMSE=\sqrt{MSE_N}-\sqrt{MSE_A},\quad
MSE\text{-}F=(T-h+1)\frac{MSE_N-MSE_A}{MSE_A},\quad
ENC=\frac{T-h+1}{T}\frac{\sum_t\big(e_{N,t}^2-e_{N,t}e_{A,t}\big)}{MSE_A}.
$$

Tables report the degrees-of-freedom-adjusted $\bar R^2$. **Printing defect:** eq. (6) shows $\bar R^2=R^2-(1-R^2)\frac{T-k}{T-1}$, which taken literally would push every $\bar R^2$ to ≈ −1; the paper's own example ($cay3$: raw $R^2=0.0040$ → $\bar R^2=-0.0034$ with 3 extra regressors and >400 months) is consistent with the conventional $\bar R^2=1-(1-R^2)\frac{T-1}{T-k}$. Keep raw MSEs in any replication.

**Inference.** Nested models ⇒ MSE-F and ENC have non-standard null distributions (Clark–McCracken). Critical values come from a Mark (1995)/Kilian (1999) bootstrap imposing the null $y_{t+1}=\alpha+u_{1,t+1}$, $x_{t+1}=\mu+\rho x_t+u_{2,t+1}$, resampling the residual *pairs* (preserving the Stambaugh correlation and predictor persistence), 10,000 series, random initial date. OOS tests one-sided, IS two-sided. Exceptions: no bootstrap for $cay^p$, $cay^a$, all (McCracken asymptotic values instead), none at all for ms. **Power** is reported both unconditionally and conditional on IS significance (the authors argue only the latter is relevant, since one would only run the OOS diagnostic on an IS-significant model). CUSUMQ (unreported) rejects stability for all monthly models and all annual models except $ntis$, $i/k$, $cay^p$ (1927 start).

**Diagnostic plots.** Cumulative $\sum_{t\le\tau}(e_{N,t}^2-e_{A,t}^2)$, IS and OOS; rising = predictor beats the mean. The authors urge future papers to include them. A credible signal needs: IS significance + good OOS over the full sample; a generally upward drift; not concentrated in one episode (Oil Shock); positive over the last decades.

## Main results

### Annual (Table 1; log premia; OOS from 20 years after data start)

| Predictor | IS $\bar R^2$ | OOS $\bar R^2$ | $\Delta$RMSE (%/yr) | Power: all (cond. on IS sig.) | Recent-30y OOS $\bar R^2$ |
|---|---:|---:|---:|---:|---:|
| $d/p$ | 0.49 | −2.06 | −0.11 | – | −15.14 |
| $d/y$ | 0.91 | −1.93 | −0.10 | – | −20.79 |
| $e/p$ | 1.08 | −1.78 | −0.08 | – | −5.98 |
| $b/m$ | 3.20* | −1.72 | −0.01 | 42 (67) | −29.31 |
| $i/k$ | 6.63** | −1.77 | +0.07 | 47 (77) | −18.02 |
| $ntis$ | 8.15*** | −5.07 | −0.26 | 57 (78) | −8.63 |
| $eqis$ | 9.15*** | **2.04\*\*** | +0.30 | 72 (85) | −15.33 |
| all | 13.81** | −139.03 | −5.97 | – | – |
| $cay^p$ (look-ahead) | 15.72*** | 16.78*** | +1.61 | – | 7.60 |
| $cay^a$ (real-time) | – | −4.33 | −0.14 | – | −12.39 |
| ms | – | −22.50 | −1.69 | – | −43.40 |

The 12 other variables ($dfy$, $infl$, $svar$, $d/e$, $lty$, $tms$, $tbl$, $dfr$, $ltr$, ...) are IS-insignificant with negative OOS $\bar R^2$ (e.g. $svar$ −27.14, $ltr$ −11.79). Recent-30y figures are fits of the full-sample model on 1976–2005 residuals, not re-estimated models. Points worth keeping:
- **Price ratios** are not IS-significant at 90% over 1872–2005; $d/y$ and $e/p$ become IS-significant (2.71*, 3.20*) if pre-1927 data are dropped, but OOS stays negative. They lost full-sample significance only in the 1990s, through more volatile 1991–2005 errors rather than worse fit. Over half of $d/p$'s OOS success came from the Oil Shock.
- **$b/m$**: the observed $\Delta$RMSE of −0.01 occurred in *none* of the stable-model simulations; positive OOS performance arose in 78% of them — evidence against "low power".
- **$i/k$**: about half its IS and OOS performance is from the Oil Shock.
- **$eqis$** is the only annual variable with significant OOS performance, and that is essentially the Oil Shock. The authors reconcile Butler–Grullon–Weston vs. Baker–Taliaferro–Wurgler: useless to an outside investor post-1975, but IS evidence is the relevant test of $eqis$ as documentation of corporate market timing.
- **$cay$**: L&L's result replicates only with look-ahead construction; real-time $cay^a$ has the worst OOS $\bar R^2$ of the single-variable models.
- **Kitchen sink and ms** show how adding regressors or model search raises IS fit while wrecking forecasts.

Oil Shock magnitude: S&P 500 fell from 108.29 (Oct 1973) to 63.54 (Sep 1974), recovering to 95.19 (Jun 1975). No annual variable passes all four criteria.

### Five-year (Table 2; overlapping premia, bootstrapped critical values)

IS-significant: $ntis$ (6.59*), $d/p$ (10.24*), $i/k$ (33.99***), all (41.48***). OOS: $d/p$ negative in every period; all −499.83; ms −14,465.67 (the worst result in the paper). Positives:
- **$i/k$**: OOS $\bar R^2$ 12.99** ($\Delta$RMSE +3.39% per 5 years), recent-30y IS 30.60% / OOS 28.00%. Driven by calling the 2000 crash: in 1997 it forecast −0.01 for 1998–2002 (benchmark 0.31, realized −0.23); in 1999, −0.07 for 2000–2004 (benchmark 0.34, realized −0.25). Units are cumulative 5-year premia.
- **$cay^a$**: 9.10***, +2.50% per 5 years ($cay^p$: 30.35***, +7.50).
- **$tms$**: +2.77% per 5 years (OOS $\bar R^2$ 12.59**) only with 1927–2005 data and forecasts from 1965; negative with forecasts from 1947.

The authors call these preliminary: few independent 5-year windows, and overlapping-return inference is only addressed tangentially.

### Monthly and Campbell–Thompson (Table 3; simple returns; Dec 1927–Dec 2004, $csp$ 1937:5–2002:12, $cay3$ 1951:12–2004:12)

Campbell–Thompson (CT) restrictions: truncate negative forecasts at 0; use the historical mean if the slope has the wrong sign. Truncation bites hard ($d/y$ 54.2% of months, $e10/p$ 52.4%, $csp$ 44.7%, $d/p$ 32.3%); the sign rule matters only for $dfr$, $ltr$ (and slightly $d/e$). Untruncated, only $eqis$ is IS (0.82%) and OOS (0.14%) positive and significant. After truncation, IS- and OOS-positive and significant: $csp$, $eqis$, $d/p$, $tbl$, plus $tms$ (IS significance just misses, $p=0.101$). Seven of the 11 IS-significant models ($cay3$, $ntis$, $e10/p$, $b/m$, $e/p$, $d/y$, $dfy$) stay negative OOS.

CEV gains: power-utility investor, $\gamma=3$, equity weight in $[0,150\%]$; base CEVs are 82 bp/month for the historical-mean timer, 79 bp for the market and 40 bp for T-bills.

| Model | CT OOS $\bar R^2$ (%) | $\Delta$RMSE (%/mo) | % months at 150% cap | CEV gain (bp/mo) | Recent-30y CT OOS $\bar R^2$ |
|---|---:|---:|---:|---:|---:|
| $tms$ | 0.21** | +0.0073 | 59.3 | 14.40 | −0.81 |
| $eqis$ | 0.30*** | +0.0093 | 55.8 | 13.67 | −1.00 |
| $tbl$ | 0.25** | +0.0081 | 16.4 | 9.53 | −1.06 |
| $csp$ | 0.15** | +0.0072 | 13.5 | 6.12 | −0.41 |
| $cay3$ | −0.34* | +0.0088 | 13.2 | 6.10 | −1.60 |
| $ntis$ | −0.16 | −0.0003 | 57.4 | 1.53 | – |
| $d/p$ | 0.17* | +0.0066 | 16.1 | ≈ −10 | −1.09 |

Caveats the paper documents:
- The magnification from tiny $\Delta$RMSE to CEV (CT: utility gain ≈ $R^2_{OOS}/\gamma$) is a monthly-horizon effect. At monthly frequency $R^2_{OOS}$ is ~43× $\Delta$RMSE; at annual frequency, ~12×.
- With $\gamma=3$, much of the gain is just being long and levered equity in a good sample (even $dfr$, with negative $\Delta$RMSE, has a positive CEV). At $\gamma=7.48$, which makes stocks and bills equally attractive, $eqis$ falls from 13.67 to 8.74 bp; about half of $tms$'s gain comes from being equity-heavy; $ntis$ turns negative.
- **Release lags**: $cay3$'s components appear 1–2 months late. Truncated $\Delta$RMSE / CEV: immediate +0.88 / +6.10 bp; one-month delay −1.62 / −11.82 bp; two-month delay −1.11 / −9.80 bp.
- **$csp$**: zero net performance from its first OOS forecast (Apr 1957) to Aug 2001; its CT edge depends on truncating 66 months (Jul 1957–Jan 1963) that the authors cannot explain. Its Oil Shock performance accounts for nearly all of its OOS gain.
- Costs: $ntis$ needs ~4.6% extra monthly turnover for 1.53 bp; $cay3$ ~10% extra. Cost references: ~38 bp institutional round trip (Keim–Madhavan, 1991–93); ~5 bp equivalent in futures. No unified net-of-cost backtest is run.
- Every one of these models relies on the Oil Shock and has underperformed over the last 30 years. The paper's $cay3$ $\Delta$RMSE (0.0088) differs from CT's (0.0356) because of the end date (CT end 2/2003), start date, and $cay$ vintage.

## Robustness / alternative specifications

- **Longer-memory ratios** (Table 4): of 90 combinations of 1/5/10-year $d/p$, $e/p$, $d/e$, 27 are IS-significant (none of the $d/e$ versions); only 5 are OOS-positive and significant (2 only at 90%), and none performed well after the Oil Shock. The 5-year $e/p$ variants that work with forecasts from 1902 fail badly from 1965 (e.g. $e10/p$ OOS $\bar R^2$ −25.65).
- **Persistence corrections** (Table 5, monthly; predictor AR(1) up to 0.9989 for $d/e$, 0.9927 for $d/p$, 0.9879 for $e/p$): the Stambaugh and Lewellen corrections decouple $R^2$ from significance. Lewellen flags eight models (six in all 10,000 bootstraps) yet improves OOS for none except $e/p$ (OOS $\bar R^2$ −0.01%, recent 30y −0.08%). Only $csp$ (0.70***) and $tms$ (0.09*) have positive OLS OOS $\bar R^2$ in this 1927–2005 setup.
- **Encompassing** (Table 6): the ex-post optimal combination $(1-\lambda)\hat r^N+\lambda\hat r^A$ always has $\Delta RMSE^*\ge0$ by construction, but recursively estimated $\lambda$ gives negative $\Delta RMSE^*_r$ almost everywhere. Example, annual $eqis$: $\lambda=0.67$, $\Delta RMSE^*=+0.39$, $\Delta RMSE^*_r=-0.06$. The exceptions ($d/e$, $dfy$, all) have negative $\lambda$; $cay^p$ uses look-ahead; $cay^a$ fails post-1975. Estimated $\lambda$ is not constrained to $[0,1]$, and the first three observations assume perfect foresight, which favours the combination.
- **$svar$**: Guo's (2006) OOS success depends on a post-WWII sample and down-weighting 1987Q4; it disappears in the longer sample.
- The results draw on a larger set of unpublished tables covering other definitions, frequencies and periods. Most notable: no model beats the mean OOS after 1975.

## Critique

- **The null also learns.** The prevailing mean benefits from the high-premium 1980s–90s; with hindsight, the "equity premium like it always has been" benchmark is itself one estimated model.
- **Linear, constant-coefficient OLS only** (CT truncation aside). Forecast combination, shrinkage, regime-switching and time-varying coefficients are natural responses to the documented instability (later literature pursued them); the paper flags structural-shift models and Kalman filters as directions but does not test them.
- **Bootstrap DGP** is a stable AR(1); it cannot represent the very instability the paper diagnoses, and inference is uneven ($cay$/all asymptotic, ms none).
- **Evaluation on a single path dominated by one episode**: the Oil Shock cannot be discarded ex ante (the authors say so), but it also means "significant" vs. "not" can turn on a few contiguous years, and $eqis$'s significance depends on the end-year choice.
- **Five-year evidence** rests on very few independent windows; $i/k$'s success is largely one call (the 2000–02 bear market).
- **Data-vintage issues**: revised macro series ($i/k$, $cay$) and interpolated post-1987 earnings are not fully real-time, which biases toward the predictors.
- **Utility metric** depends on $\gamma$, the 150% cap and the equity-friendly sample, and the variance estimator follows CT without full specification here. Statistical and economic significance can disagree in sign (e.g. $d/p$).

## Relevance for practice

- For a market-timing overlay, the default prior is the long-run mean; a signal must show stable cumulative-SSE gains after its discovery date, not merely IS $t$-stats. Make the cumulative $\Delta$SSE plot standard in research reviews.
- Build an origin-by-origin forecast ledger using **release-dated** inputs. Re-estimate generated regressors (e.g. $cay$) inside the loop; one month of release lag flipped $cay3$ from +6 to −12 bp/month CEV.
- Report raw MSE, $R^2_{OOS}$, $\Delta$RMSE and the 1976–2005-style recent-subsample fit together. A small monthly $R^2_{OOS}$ can be economically material, but check how much of the CEV comes from simply holding levered beta (rerun with a $\gamma$ that makes the investor indifferent between stocks and bills).
- Kitchen sinks and per-period model selection are the worst performers; any multivariate timing model needs shrinkage toward the mean or toward forecast combination.
- Truncating negative premium forecasts (CT) is a cheap, sensible guardrail, but it is a non-linear filter whose benefit can come from a few odd periods (the $csp$ 1957–63 case).
- Corporate issuance variables ($eqis$, $ntis$) are better read as evidence on firms' timing than as tradable signals. Longer-horizon valuation/investment signals ($i/k$, $cay^a$) are candidates for strategic tilts rather than tactical timing.
- The data set (Goyal's website) became the standard testbed. Results here end in 2005; later updates should be checked before citing the conclusions as current.
