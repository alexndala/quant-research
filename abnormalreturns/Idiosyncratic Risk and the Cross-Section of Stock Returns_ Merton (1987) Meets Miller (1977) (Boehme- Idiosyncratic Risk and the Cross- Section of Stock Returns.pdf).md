# Idiosyncratic Risk and the Cross-Section of Stock Returns: Merton (1987) Meets Miller (1977)

Rodney D. Boehme, Bartley R. Danielsen, Praveen Kumar, and Sorin M. Sorescu. Working-paper version January 5, 2006. [Source PDF](<../../Finance/Boehme- Idiosyncratic Risk and the Cross- Section of Stock Returns.pdf>). PDF pages 3–30 contain the main text, 35–38 Appendix A, and 39–49 Tables 1–6. This note preserves that version's results and does not substitute a later publication's design.

## Why this matters

An unconditional volatility-return regression can mix two different mechanisms. If investors recognize only some securities and therefore hold undiversified portfolios, idiosyncratic risk can require compensation. If pessimists cannot short adequately, disagreement can instead raise current prices and lower subsequent returns. The paper's contribution is to condition tests on recognition and shorting proxies rather than treat these predictions as universal competitors.

The strongest result is a positive high-minus-low residual-volatility alpha among low-institutional-ownership, low-short-interest stocks. The complementary negative relation is clearer for analyst forecast dispersion than for residual volatility among low-ownership, high-short-interest stocks. That qualification matters: the highest-volatility decile does not consistently underperform in the supposedly constrained group. The results concern conditional historical portfolio alphas, not a structural estimate of investor recognition or an executable net-return arbitrage.

## Hypotheses and the role of conditioning

The Merton hypothesis requires both low visibility and nonbinding short-sale constraints. Low recognition limits the set of securities investors can consider, preventing full diversification. A higher idiosyncratic risk must then be compensated through a lower price and higher expected return. High-visibility firms need not exhibit the effect because the recognition friction is less relevant.

The Miller hypothesis requires heterogeneous beliefs and binding shorting constraints. Optimists can express their valuation by buying while pessimists cannot fully offset it by shorting. Greater disagreement can then produce premium prices and low subsequent returns. Miller's argument does not itself give an unconditional comparative-static theorem about return volatility. Using residual volatility as a disagreement proxy adds an empirical assumption.

The paper partitions stocks using institutional ownership $IO$ and relative short interest $RSI$. Low $IO$ serves two roles: low investor visibility and a limited supply of lendable shares. Low $RSI$ is interpreted as weak shorting demand and comparatively low likelihood of a binding constraint. High $RSI$ combined with low $IO$ identifies the constrained group. High $RSI$ with abundant institutional ownership need not indicate the same scarcity because lendable supply is larger.

Thus the focal groups are:

| Group | Ownership | Short interest | Intended mechanism |
|---|---|---|---|
| Merton region | Low | Low | Low recognition, shorting constraint unlikely to bind |
| Miller region | Low | High | Disagreement priced under scarce lendable supply |
| High-visibility controls | High | Either | Recognition restriction less relevant |

These are proxies, not directly observed constraints. A low realized short position could also result from prohibitively expensive borrowing or a lack of lendable shares. The paper supplies an economic rationale for its classification, but not an identification theorem that rules out those alternatives.

## Appendix model and what it proves

Appendix A has two dates, $J$ risky securities, and a riskless claim paying one at date 1. Its date-0 price is $P_0(0)$. Investors have CARA utility $-\exp(-\phi_zW_z(1))$, $\phi_z>0$, and trade only recognized securities $j\in J_z$. They disagree about expected terminal prices but share a diagonal covariance matrix with variances $\sigma_j^2$. Zero covariances simplify exposition; this is not the empirical four-factor residual model estimated later.

Let $N_j^+(z)$ and $N_j^-(z)$ be nonnegative long and short quantities. A unit shorting cost $c_j>0$ reduces short-sale proceeds, and aggregate lendable supply is a fraction $a_j$ of the asset's unit endowment. The budget constraint is

$
\sum_{j\in J_z}\left[N_j^+(z)P_j(0)-N_j^-(z)(P_j(0)-c_j)\right]
+N_0(z)P_0(0)\le W_z(0).
$

Terminal wealth is

$
W_z(1)=\sum_{j\in J_z}(N_j^+(z)-N_j^-(z))P_j(1)+N_0(z).
$

CARA-normality converts expected utility to expected wealth minus $\phi_z/2$ times its variance. With positive shorting costs, an investor never optimally holds both a strictly positive long and short in the same security: offsetting them leaves the payoff unchanged and saves the fee. Proposition 1 formalizes this using the first-order conditions.

For an investor with a strictly positive desired short, the unconstrained short quantity is

$
\hat N_j^-(z)=\frac{(P_j(0)-c_j)/P_0(0)-E_z[P_j(1)]}
{\phi_z\sigma_j^2}.
$

Holding price and other inputs fixed,

$
\frac{\partial\hat N_j^-(z)}{\partial c_j}
=-\frac1{\phi_z\sigma_j^2P_0(0)}<0.
$

If the sum of desired shorts exceeds $a_j$, at least some investors must be rationed. Proposition 3 then motivates looking for nonbinding constraints among stocks with low observed short interest. But observed equilibrium shorting also depends on costs, prices, beliefs, and lendable supply. The appendix does not estimate these primitives, solve a fully calibrated equilibrium for every firm, or derive an empirically usable universal volatility-return slope. In particular, it does not justify identifying low $RSI$ with costless shorting in every environment.

The main text's illustrative mechanism is that greater uncertainty/disagreement can push desired shorting above available supply, allowing optimists' valuations to dominate. Figure 4 sketches a surface over disagreement and constraint severity with positive and negative regions. The authors explicitly say they map only its edges, not the entire interior or its second derivatives. It should not be read as an estimated nonlinear response surface.

## Sample, dates, and proxy construction

The core combined tests use US-domiciled common stocks on NYSE and Nasdaq, CRSP share codes 10 and 11. AMEX is not included in the stated universe. Monthly short-interest data are electronically available from January 1988 through 2002; reported portfolio-return regressions run February 1988–December 2002. Tickers in exchange/NASD short-interest reports are matched to CRSP. Missing short-interest records are excluded rather than interpreted as zero.

$RSI$ equals shares sold short divided by shares outstanding. Monthly reports refer to transactions settling by the 15th. A real-time reconstruction must distinguish the settlement reference date from the later public release date; the PDF does not provide a point-in-time announcement calendar.

$IO$ equals aggregate institutional shares from Thomson Financial 13F records divided by CRSP shares outstanding. The quarterly observation is carried across three months. The text's example uses end-March ownership for March, April, and May, while describing the relevant month as when filings occur. This is an important timing ambiguity: quarter-end holdings and public filing availability are not the same. Faithful reproduction of the stated assignment and a strictly tradable, publication-lagged version should be separate experiments. The paper does not document a 13F availability lag that resolves this issue.

Residual volatility, SIGMA, is the standard deviation of residuals from a daily Fama–French–Carhart regression estimated over the 100 days before the first day of each month. Exclude a stock-month if more than ten of those return observations are missing. The regression uses market excess return, SMB, HML, and momentum. SIGMA is a daily residual standard deviation, not annualized volatility, and should not be squared merely because the theoretical model uses a variance. The precise residual degrees-of-freedom convention is not specified.

Forecast dispersion uses I/B/E/S current-fiscal-year earnings forecasts, FY period 1:

$
DISPERSION=\frac{\operatorname{SD}(\text{analyst EPS forecasts})}
{|\operatorname{Mean}(\text{analyst EPS forecasts})|}.
$

Use the unadjusted historical forecast file to avoid split-adjustment rounding errors. At least two analysts are required. When the mean forecast is zero, omit the observation from breakpoint calculation and then assign it to the highest dispersion decile. The source does not prescribe winsorizing large ratios; monthly ranks reduce sensitivity to magnitudes. One December 2002 observation has dispersion 2,000 and drives the snapshot mean, illustrating why ranked rather than cardinal treatment matters.

Analyst coverage imposes a major sample change: only 8.1% of the focal low-$IO$, low-$RSI$ firms have two or more analysts. Consequently the dispersion experiments are not simply the same low-recognition universe with a different risk measurement. Small invisible firms often cannot enter them at all.

## Portfolio formation and return estimation

Each month, sort stocks first into $IO$ quartiles, then within each ownership quartile into $RSI$ quartiles, then within each of those 16 cells into SIGMA deciles. These are **sequential conditional sorts**, yielding $4\times4\times10=160$ groups; using global independent short-interest and volatility breakpoints changes the design. For dispersion tests, the final sort is on DISPERSION, with available forecast coverage. Treatment of ties, the exact joint missing-data intersection, and whether all initial breakpoints are recalculated within the forecast-covered subset are not fully documented.

Construct equally weighted stock portfolios. For one-month holding, formation information determines the next month's return. For 12-month holding, retain each monthly cohort for twelve months and combine active holdings in calendar time, rebalancing monthly. A firm can appear in multiple overlapping cohorts or different historical classification portfolios. The large reported “number of firms” in 12-month portfolios therefore should not be interpreted as unique independent securities.

Estimate monthly abnormal performance using

$
R_{pt}-R_{ft}=\alpha_p+\beta_p(R_{mt}-R_{ft})+s_pSMB_t+h_pHML_t+u_pUMD_t+e_{pt}.
$

The riskless series is the one-month Treasury bill. Factors are from Kenneth French's data. Hedge returns are highest-minus-lowest decile within the same $IO/RSI$ cell, regressed directly on the factors without subtracting the riskless rate again. Alpha is in return units per **calendar month** even for the 12-month holding strategy.

The authors describe WLS with monthly observations multiplied by the square root of the number of constituent firms; in conventional WLS notation this corresponds to weighting squared residuals by the count. Apply the transformation to regressors and intercept as well as the return. The PDF does not fully specify a hedge's count weight when its two legs differ, nor cohort-duplicate counting in the weight. It states that OLS produces highly similar conclusions.

Reported p-values come from temporal variation in calendar-time returns, not cross-sectional stock counts. The tables give no explicit HAC lag rule or multiple-testing adjustment. Most p-values fall below 0.5 even for weak negative estimates, suggesting directional/tail conventions that should be checked rather than assumed to be standard two-sided values. Preserve the authors' reported numbers, but record one- versus two-sided inference explicitly when rebuilding the analysis.

## Baseline results without conditioning

Table 2 shows no significant high-minus-low SIGMA alpha: 0.232% monthly, p=0.3544, for one-month holding; 0.702%, p=0.1240, for twelve-month holding. The decile pattern is not monotonic. Thus the baseline is not evidence of a universal positive residual-risk premium.

By contrast, unconditional high-minus-low forecast-dispersion alpha is −0.805% monthly, p=0.0011, for one-month holding, and −0.306%, p=0.1012, for twelve-month holding. SIGMA and DISPERSION have a mean monthly cross-sectional correlation of 0.358, but are not interchangeable. Sorting on dispersion raises mean SIGMA generally, with an exception among the lowest-dispersion deciles.

The Table 2 caption mentions constructing dispersion deciles from 1976, while its final results explicitly concern February 1988–December 2002. The text reports untabulated longer-sample checks using volatility since 1963 and dispersion since 1976, with no qualitative difference. Keep those checks separate from the tabulated combined-proxy sample; exact longer-sample estimates are not supplied.

## Conditional Merton results

In Table 3's low-$IO$, low-$RSI$ cell, high-minus-low SIGMA alpha is **2.268% monthly**, p=0.0166. The two nearby cells have alphas 0.430% for low ownership/second short-interest quartile and 1.095% for second ownership/lowest short-interest quartile; their p-values are 0.3119 and 0.0508. The predicted corner is strongest, but positivity is not confined mechanically to one cell.

Table 3B exposes the composition. In the focal group, low-SIGMA alpha is 0.629% monthly and high-SIGMA alpha 2.887%. The hedge-regression alpha need not equal the arithmetic difference of separately WLS-estimated leg intercepts because weights and samples can differ. Deciles 8 and 9 have alphas 0.761% and 1.496%; middle deciles do not form a smooth monotonic sequence. There are roughly 27–29 stocks per monthly decile. The result is driven particularly by the high-risk end of a small, low-recognition universe.

With twelve-month holding, Table 4's corresponding hedge alpha is **1.398% monthly**, p=0.0200. The focal low and high SIGMA decile alphas are 0.597% and 2.005%. Reported average cohort counts are about 302 and 261, far above monthly unique-security counts because of retention and overlap. Adjacent positive cells broaden, and the paper attributes stronger significance in some cells partly to lower-noise portfolio returns.

The authors report similar qualitative results in 1988–1995 and 1996–2002, but provide no full split-sample coefficient table. The central interpretation is conditional compatibility with investor recognition, not proof that the factor-model intercept is compensation for one uniquely identified economic risk. Low visibility, illiquidity, small size, historical return errors, and omitted conditional exposures remain potential confounds not eliminated by four unconditional factors alone.

## Conditional Miller results and an important failed prediction

Low-$IO$, high-$RSI$ stocks do not give an unambiguous negative SIGMA spread. Table 5 reports high-minus-low SIGMA alpha −0.279% monthly, p=0.4142, for one-month holding, and **+0.306%**, p=0.3718, for twelve-month holding. The latter has the opposite sign to the hypothesized high-risk underperformance.

The decile details explain why a broad verbal claim is insufficient. Monthly alphas decline from −0.376% in decile 1 to −1.494% in decile 8, but recover to −0.643% in decile 10. For twelve-month holding, decile 10's alpha is −0.305%, less negative than decile 1's −0.588%. A researcher should retain that top-decile failure, rather than select the first eight or nine deciles after inspecting results and present a monotonic law.

Analyst dispersion produces stronger evidence. In Table 6A's constrained cell, high-minus-low dispersion alpha is **−1.519% monthly**, p=0.0050. Table 6B gives **−0.950% monthly**, p=0.0150, with twelve-month holding. The one-month high-dispersion decile alpha is −1.887%, versus −0.363% for the lowest; the twelve-month figures are −0.766% and +0.171%. Each monthly dispersion decile has only about 16 stocks on average; the 12-month cohort counts are about 173–185.

Several other cells have significant negative dispersion spreads for monthly holding, but only the intended low-ownership/high-short-interest cell remains significant for twelve-month holding. This supports the interaction hypothesis more clearly than the residual-volatility test does. The authors interpret the 1.519% monthly effect as roughly −16.8% compounded annually; that arithmetic is a descriptive annualization, not an observed annual net investment return.

The abstract's statement that both risk and forecast dispersion become positive-return predictors in the unconstrained low-visibility region is broader than the fully detailed tabulated Merton evidence. The main positive tests supplied here use SIGMA; Table 6's low-ownership/low-short-interest dispersion spread is negative and insignificant. A faithful reading should privilege the actual conditional tables rather than infer a demonstrated positive analyst-dispersion premium from the abstract alone.

## Reproduction checklist and practical limits

Preserve the January 2006 source version, NYSE/Nasdaq universe, conditional sort order, daily 100-day estimation, missing-return filter, FY1 unadjusted forecast data, zero-mean forecast assignment, overlapping calendar-time construction, factor definitions, and monthly alpha units. Reconcile short-interest release dates and 13F public availability before calling the portfolios executable. Report both the source's date assignment and a publication-lagged robustness result if they differ.

The paper reports no borrow-fee deduction, locate success rate, short recall model, execution-cost estimate, or capacity analysis. This is especially consequential because the Miller result is strongest among securities classified as hard to short. An economically attractive return to a hypothetical short leg can coexist with an unprofitable or infeasible actual short. Similarly, extreme alphas in small low-visibility stocks need liquidity and data-quality checks before investment use.

Model identity is also unresolved: $IO$ proxies for recognition and lendable supply simultaneously, and $RSI$ reflects both demand and realized constraint effects. Forecast disagreement and residual risk overlap but differ, while analyst coverage selects a different population. The study's useful conclusion is that conditioning changes the apparent risk-return relation and reconciles two mechanisms in particular regions. It does not establish an invariant premium, a causal relaxation-of-constraints effect, or a complete calibrated asset-pricing surface.
