# Hedge Fund Excess Returns under Time-Varying Beta

Ron Bird, Harry Liem, and Susan Thorp, October 2010, University of Technology Sydney, Paul Woolley Centre Working Paper Series 9. [Source PDF](<../../Finance/HedgeFunds_BirdLiemThorp_2010.pdf>). The complete 33-page local manuscript includes strategy definitions, three figures, descriptive statistics, and four regression tables. References below are PDF page numbers. The paper studies historical equal-weighted hedge-fund indexes; its results do not describe current industry performance or a prospectively selected manager portfolio.

## Why this matters

An attractive hedge-fund return can combine leverage, equity style exposures, stale valuation, and compensation for selling downside insurance with genuine value added. A fixed-beta regression can then misattribute changes in those exposures to manager skill. This paper attempts to separate those components before assessing whether positive abnormal returns survive conditional betas, asymmetric residual volatility, and nonlinear market exposure.

The headline finding is positive residual performance for the aggregate index and eight of ten style indexes in the baseline model, with aggregate alpha approximately 2.8% annually. Adding a quadratic timing term raises the estimated selection intercept but reveals negative aggregate curvature. Public-information conditioning then reduces the intercept to roughly 3.1% annually from the timing model's 3.5%. These are model intercepts, not directly observed investor profits or causal measures of stock-selection skill.

The innovative component is the combination of a leverage normalization, autoregressive liquidity proxy, put-writing factor, Fama–French style factors, conditional exposure interactions, and GJR-GARCH variance specification. The empirical evidence is useful for constructing a reproducible diagnostic model, but the manuscript contains ambiguities and numerical inconsistencies that must be resolved before exact replication.

## Data universe and selection bias

The main sample consists of monthly HFRI aggregate and ten strategy indexes from January 1994–December 2009, a stated 192-month span. Index returns are equal weighted and net of manager fees. The styles are convertible arbitrage, dedicated short, emerging markets, market neutral, event driven, distressed debt, global macro, equity long–short, managed futures, and multistrategy. Appendix A, p. 25, describes the contemporary strategy classifications; those definitions should not be assumed to match every later classification revision.

As of December 2009, the database contains 2,481 single-manager funds used in the described index universe: 1,930 active and 551 graveyard funds. The authors start in 1994 because dead-fund coverage is not available before then. They argue that index construction avoiding retroactive return revisions mitigates backfill and including dead funds reduces survivor bias. Those choices do not recover the entire unobserved population of hedge funds or guarantee inclusion of a failing fund's last unreported loss.

Their auxiliary database check removes the first 12 and then 24 reported months of individual-fund histories, finding backfill effects of approximately 1.9–2.9 percentage points annually. Comparing live-only with live-plus-dead records suggests approximately 0.9 percentage point annual survivor bias. These diagnostics are distinct from the index regression results and are not automatic deductions from the main alpha.

Self-selection remains unmeasured. Some unsuccessful managers do not report; some large successful managers stop reporting when capacity is full. Only six of the cited twenty largest managers report to the examined database. The source therefore permits either an upward or downward selection bias. Equal weighting also differs from the experience of an asset-weighted investor. An index-level residual cannot establish that the same proportion of individual managers has skill or that investors can access those returns at scale.

The paper does not provide the exact historical index vintages, constituent entry and deletion calendar, return revisions, missing-data filters, individual-fund share-class consolidation, or a full accounting of index availability. No prospective fund-selection or out-of-sample allocation experiment is performed.

## Leverage normalization

Let $R^L_{i,t}$ be the observed leveraged return of strategy $i$ and $R^{DL}_{i,t}$ its normalized return. If $I_{i,t}$ is the financing rate and $\lambda_i$ leverage, equation (4) states

$
R^L_{i,t}=R^{DL}_{i,t}+(R^{DL}_{i,t}-I_{i,t})(\lambda_i-1),
$

hence

$
R^{DL}_{i,t}=\frac{R^L_{i,t}+I_{i,t}(\lambda_i-1)}{\lambda_i}.
$

Financing is based on the three-month Treasury-bill rate plus a credit spread, with an assumed one-percentage-point spread floor. Leverage is gross long-plus-short exposure divided by net assets, using reported strategy estimates and external checks rather than a complete observed monthly leverage history.

Table 1 reports leverage 1.8 for the aggregate index; 2.5 for convertible arbitrage; 1.2 dedicated short; 1.3 emerging markets; 1.7 market neutral; 1.4 event driven; 2.0 distressed and macro; 2.2 equity long–short; 2.0 managed futures; and 1.5 multistrategy. The normalization is therefore materially different by style.

This is an assumed leverage transformation, not a reconstruction of every fund's balance sheet. Gross long–short exposure does not always imply identical funding needs, financing costs, or nonlinear derivative exposure. The paper does not supply a monthly financing-spread series, exact rate-compounding convention, or contract-level leverage mapping. Table 1 also says returns are measured on a log basis, while equation (4) has the form of a simple-return financing identity. The sequence of log conversion and leverage normalization is not stated clearly enough to treat them as automatically interchangeable.

For exact reconstruction, the analyst must obtain the original index returns, align the financing series at monthly frequency, fix the leverage definition, and state whether the identity is applied before or after converting to log returns. Those decisions change the dependent variable and should not be silently inferred from a table heading.

## Baseline conditional-mean model

Define normalized excess return $y_{i,t}=R^{DL}_{i,t}-R_{f,t}$, market excess return $M_t=R_{m,t}-R_{f,t}$, put-writing excess return $P_t=R^{PUT}_t-R_{f,t}$, and the standard size and value factor returns $S_t$ and $H_t$. The baseline mean equation is

$
y_{i,t}=\alpha_i+\beta_{i,m}M_t+\rho_i y_{i,t-1}
+\beta_{i,p}P_t+\beta_{i,s}S_t+\beta_{i,v}H_t+\epsilon_{i,t}.
$

The market is represented by the S&P 500 in the empirical discussion. The risk-free series is the three-month Treasury-bill measure. SMB and HML are intended to capture equity-style tilts even for strategies with other instruments. These choices are explanatory factors; calling the model an ICAPM variant does not establish a full equilibrium derivation or prove these are the complete priced risks for every hedge-fund strategy.

The lagged dependent variable is the illiquidity or smoothing proxy. The motivation is that infrequently traded holdings may be valued using stale prices, generating serial correlation. An autoregressive term can capture persistence, but is not a separately traded liquidity premium. Persistence can also arise from predictability, accounting practices, or dynamic positions. The regression does not identify the source of serial correlation uniquely or fully unsmooth a latent economic return series.

The PUT factor sells one-month at-the-money S&P 500 puts and invests proceeds in Treasury bills. Positive exposure represents compensation and losses associated with put writing; negative exposure is consistent with offsetting that factor's adverse-state risk. The index was introduced in 2007 but the regression begins in 1994, so the historical factor reconstruction matters. The manuscript identifies the index but does not provide its complete prelaunch methodology, option selection rules, transaction costs, or exact downloaded vintage.

The baseline includes both market and PUT returns, which can be correlated. A negative market coefficient in a multivariate regression need not equal a negative unconditional beta or prove a strategy is globally market neutral. It is exposure holding the other included regressors fixed.

## Timing and publicly conditioned exposures

The augmented Treynor–Mazuy model adds $\delta_iM_t^2$ to the baseline. A positive coefficient describes convexity relative to the market after other regressors, while a negative coefficient describes concavity. The authors interpret these as timing ability and poor timing, respectively. That interpretation is model-dependent: mechanical option holdings, dynamic trading, stale returns, and omitted nonlinear factors can also generate curvature without a forecast signal. The presence of a PUT factor addresses part of that issue but cannot establish full identification.

The conditional model allows selected exposures to depend on three public variables observed one month earlier: VIX; the ten-year Treasury yield minus the three-month Treasury-bill yield; and Moody's Baa–Aaa credit-spread difference. The later results describe the variables as demeaned. If $z_{j,t-1}$ denotes a centered instrument and $F_{k,t}$ an included factor, the intended conditional-factor structure is

$
\beta_{i,k,t}=b_{i,k}+\sum_j c_{i,j,k}z_{j,t-1},
$

so returns include interactions $c_{i,j,k}z_{j,t-1}F_{k,t}$.

An important inconsistency appears in equation (7) and the printed table model: the market interaction uses $z_{j,t-1}M_{t-1}$, whereas the general conditional model earlier uses lagged information multiplied by the current factor. The former is a lagged-return interaction; the latter is a time-varying exposure to current market return. Both can be estimated, but they are different models. A faithful replication needs to resolve the intended timing or report both variants as a sensitivity check rather than silently replacing the printed equation.

The model begins with all candidate interactions and applies backward elimination until five remain, removing the least significant terms step by step. With five underlying exposure terms and three instruments, there are fifteen candidate interactions before selection. The chapter does not state an exact p-value stopping threshold beyond the five-term rule, tie-breaking, whether base factors are always retained, or whether the volatility model is refitted at each elimination. No holdout sample or adjustment for specification search is reported. Final significance stars are therefore post-selection rather than independent prespecified tests.

## Residual variance, likelihood, and reconstruction requirements

The conditional variance equation is GJR-GARCH(1,1):

$
h_{i,t}=\gamma_{0i}+\gamma_{1i}\epsilon_{i,t-1}^2
+\gamma_{2i}h_{i,t-1}
+\gamma_{3i}\epsilon_{i,t-1}^2\mathbf1\{\epsilon_{i,t-1}<0\}.
$

The object $h$ is variance, not standard deviation. Negative shocks receive coefficient $\gamma_1+\gamma_3$, while positive shocks receive $\gamma_1$. The paper describes asymmetric volatility as a leverage effect, distinct from the balance-sheet leverage normalization applied to returns.

The model section writes conditionally normal errors, but the results and all main tables report t-distributed errors and an estimated t parameter. This leaves the exact likelihood specification unclear. A Student-t implementation must state whether innovations are variance-standardized, how degrees of freedom are constrained, and how standard errors are calculated. The source does not supply optimization tolerances, starting values, variance initialization, optimizer, or complete parameter constraints.

Under a symmetric innovation distribution, the usual persistence summary is $\gamma_1+\gamma_2+\gamma_3/2$, which the tables report. A value below one alone does not ensure a globally nonnegative variance recursion. Common sufficient positivity restrictions require $\gamma_0>0$, $\gamma_1\ge0$, $\gamma_2\ge0$, and $\gamma_1+\gamma_3\ge0$. Several reported estimates violate these familiar restrictions, including negative ARCH coefficients. A reconstruction must investigate whether the original likelihood constrained only in-sample variances, used another parameterization, or produced inadmissible global dynamics. The printed record does not resolve this.

The sample is only 192 months before lags and initialization. Rolling analyses use three-year windows, so they contain still fewer observations per estimated specification. The paper fits in sample, reports adjusted $R^2$ and likelihood, and plots rolling coefficients. It does not establish a predictive trading advantage or provide an out-of-sample likelihood comparison.

## Baseline results: what is actually measured

Table 1, p. 29, reports aggregate annual total return 9.1%, normalized excess return 4.9%, annual standard deviation 7.3%, unconditional market beta around 0.4, skewness $-1.3$, and excess kurtosis 5.8. Dedicated-short normalized excess return is negative at $-6.2\%$. These descriptive excess returns are returns above the risk-free measure, not regression alphas after all factor controls.

In Table 2, p. 30, aggregate monthly alpha is $0.0023$, significant at the 1% level, equivalent to approximately 2.76% using the paper's multiplication-by-twelve annualization. Other aggregate coefficients are market $0.2664$, own-lag $0.1916$, PUT $-0.0225$ without significance, SMB $0.1857$, and HML $-0.0745$. Market, persistence, size, and value loadings are marked significant at 1%. Adjusted $R^2$ is 0.7890.

The aggregate variance coefficients are ARCH 0.0264, GARCH 0.8475, and negative-shock increment 0.1181, with persistence summary 0.9329. Only the GARCH coefficient is strongly significant among those three in the printed table. The reported t-error parameter is 7.4070. These estimates support persistent conditional residual volatility under the fitted model, not proof of literal long memory in the fractional-integration sense.

Eight of ten style intercepts are significantly positive in Table 2: convertible arbitrage, emerging markets, market neutral, event driven, distressed debt, macro, equity long–short, and multistrategy. Dedicated short and managed futures have insignificant intercepts. Emerging-markets alpha is $0.0055$ monthly, about 6.6% annually; the paper says adding an emerging-minus-developed market factor reduces it toward the range of other styles, but supplies no full replacement regression table.

The aggregate index fit cannot be generalized to every style. Adjusted $R^2$ ranges from approximately 0.0627 for managed futures and 0.0886 for market neutral to 0.8642 for distressed debt. Calling the model an 80%-explanation of all hedge-fund styles would be incorrect. Low explanatory power for some styles also leaves substantial room for omitted systematic exposures, not just manager skill.

With an autoregressive dependent variable, $12\alpha$ is an annualized one-period conditional intercept. It is not automatically the unconditional mean abnormal return of an independently tradable fund. In a simplified constant-factor environment the long-run response to an intercept is $\alpha/(1-\rho)$; dynamic benchmark valuation is needed before translating that response into an economic performance measure. The paper labels the regression intercept alpha without fully discussing this distinction.

## Timing results and internal disagreements

Table 3, p. 31, gives aggregate monthly intercept $0.0029$, or about 3.48% annually, market coefficient 0.2730, own-lag 0.1888, and quadratic coefficient $-0.3387$, significant at 5%. Adjusted $R^2$ is 0.7936. Relative to Table 2, separating negative curvature raises the intercept; this is a reallocation of fitted components, not a newly earned additional return.

The prose says seven of ten strategies have significantly negative timing and names managed futures as the notable exception. The actual table is more nuanced. Five styles have significant negative quadratic coefficients: dedicated short $-0.7416$, emerging markets $-1.0944$, event driven $-0.3491$, distressed debt $-0.2512$, and multistrategy $-0.3848$. Market neutral and macro are negative but unstarred. Convertible arbitrage is positive but unstarred. Both equity long–short, $+0.2782$, and managed futures, $+0.8361$, are significantly positive at 1%.

Thus seven negative point estimates are not seven significant negative estimates, and managed futures is not the only positive significant coefficient in that specification. These are discrepancies between the narrative and the printed table, confirmed from the page image. They should not be resolved by discarding the unexpected equity long–short result.

Figures 1–2 fit simpler bivariate curves, so they are not the same regression as Table 3. The aggregate curve is approximately $-0.768M^2+0.2665M+0.0046$, with $R^2=0.5766$. The negative curvature visually emphasizes poor outcomes in large adverse-market months. The authors acknowledge outlier sensitivity but argue stress observations are economically central. Neither a scatterplot nor a squared-return coefficient alone distinguishes failed forecasting from deliberate insurance provision.

## Conditional results and time variation

Table 4A, p. 32, reduces aggregate alpha to $0.0026$ monthly, about 3.12% annually. Its market coefficient is 0.2699, own-lag 0.1567, SMB 0.1730, HML $-0.0522$, and timing coefficient $-0.2961$, the last significant at 5%. Adjusted $R^2$ rises to 0.8249. The authors interpret part of the changed curvature as public-information-driven beta adjustment rather than private timing.

Table 4B's selected aggregate interactions are VIX–market $-0.0022$ without a star; credit–market $-6.5713$, significant at 5%; credit–PUT 2.3478 without a star; credit–SMB $-7.0301$ and credit–HML 5.0396, both significant at 1%. Coefficient magnitudes depend on whether spreads are entered in decimal or percentage units, an input convention not fully documented. Their signs support reduced market and small-stock exposure and increased value exposure when credit conditions deteriorate under the intended conditional-beta interpretation.

Across styles, VIX and credit interactions are selected more often than term-spread interactions. The paper describes tail and liquidity responses as heterogeneous. These coefficients are associations conditional on a selected regression, not causal effects of a one-unit policy intervention in VIX or credit spreads.

Figure 3, p. 28, plots three-year rolling estimates with 95% bands. The text summarizes equity exposure around 0.20–0.40, own-lag exposure around 0.10–0.30, and generally negative but statistically weak aggregate PUT exposure. SMB loading declines over time, HML is often negative, and aggregate timing remains negative. Rolling alpha is described as comparatively stable. Overlapping windows and broad confidence bands mean visual stability is not a formal parameter-stability test.

The discussion sometimes equates growth with low quality. HML distinguishes book-to-market value from growth; it is not a general quality measure. A negative HML coefficient alone does not establish poor profitability, weak balance sheets, or low-quality businesses. That economic interpretation should remain narrower than the prose suggests.

## Reimplementation priorities and implications

A faithful implementation needs archived HFRI index returns and a declared gross-to-net/log-return transformation; the stated strategy leverage ratios and financing inputs; monthly risk-free, S&P 500, PUT, SMB, and HML series; lagged centered VIX, term, and credit instruments; and the precise likelihood and selection algorithm. It should reproduce baseline, timing, and conditional models on identical aligned observations, preserve the distinction between bivariate figures and multivariate estimates, and explicitly test the conflicting market-interaction lags.

The manuscript permits reconstruction of the model architecture, the sample window, principal coefficients, and stated selection rule. It does not provide all software inputs necessary to reproduce every p-value or variance path. Resolving variance positivity, normal-versus-t errors, return compounding, historical PUT data, and post-selection inference is substantive rather than cosmetic work.

The defensible conclusion is that positive residual index performance survives several adjustments in this historical sample, while systematic equity and persistence exposures remain important and aggregate payoffs are concave. Calling the intercept stock-selection skill and curvature forecasting skill requires stronger identification than this index-return regression alone supplies. Equal-weighting, unobserved selection, omitted strategy factors, leverage assumptions, and the printed inconsistencies limit what can be inferred about the average manager or an investable allocation.
