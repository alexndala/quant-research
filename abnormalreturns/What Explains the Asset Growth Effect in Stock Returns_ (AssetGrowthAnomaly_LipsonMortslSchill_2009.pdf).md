# What Explains the Asset Growth Effect in Stock Returns?

Marc L. Lipson, Sandra Mortal, and Michael J. Schill, March 2009 manuscript. [Source PDF](<../../Finance/AssetGrowthAnomaly_LipsonMortslSchill_2009.pdf>). All 45 PDF pages were read, including the variable-definition appendix, eight tables, and two event-time figures. Printed page number equals PDF page number minus two after the title pages. This paper investigates mechanisms behind the anomaly; it is distinct from Cooper–Gulen–Schill's original asset-growth documentation.

## Why this matters

Firms that grow their asset base rapidly subsequently earn lower returns than firms that contract or grow slowly. That observation can be consistent with changing investment opportunities and expected risk premia, or with mispricing that is costly to arbitrage. A factor constructed from the anomaly does not settle the issue: a characteristic-based return pattern can mechanically make its own mimicking portfolio appear explanatory.

The paper's novel contribution is to test the asset-growth effect jointly with arbitrage-risk proxies and to separate growth characteristics from estimated exposure to growth factors. The strongest return differences occur among high-idiosyncratic-volatility stocks; the lowest-volatility quintile has little reliably positive asset-growth spread. Growth characteristics generally retain explanatory power after factor-loading controls, while loading spreads largely disappear conditional on characteristics.

This is evidence consistent with costly arbitrage and characteristic-linked mispricing. It is not a causal demonstration of mispricing or proof that no rational risk model can explain the pattern. Idiosyncratic volatility is an estimated market-model residual measure, not a directly observed arbitrageur holding cost. The paper itself allows changing risk to play a role and does not supply a fully specified structural mispricing process or a net trading strategy.

## Universe and the annual information set

The sample uses nonfinancial firms with Compustat annual industrial data and CRSP monthly data. The stated exclusion is one-digit SIC equal to six. A company must have been listed in Compustat for two years before inclusion, intended to reduce backfilling bias. The source does not specify a separate exchange-only restriction, minimum price, or explicit microcap exclusion for the main sample. Size breakpoints in specified auxiliary sorts are based on NYSE firms.

Sort at the end of June of year $t$, using financial-statement information for fiscal years ending by December 31 of $t-1$, and measure monthly returns from July through the following June. Thus asset growth is a lagged annual signal with a six-month calendar buffer. It is not growth measured from contemporaneous quarterly releases or a monthly re-estimated characteristic. Accounting data have to be joined by their appropriate fiscal-year labels rather than the calendar date of portfolio return.

The analysis refers to sorting years 1968–2006. Portfolio-table captions identify 39 annual formations and 468 monthly return observations. Following every June formation through the next June implies that the last formation requires returns into the subsequent year; the prose's generic “1968 to 2006” description should not replace that holding-window logic. The final return endpoint should be verified explicitly against the original data rather than guessed from the abbreviated sample label.

Size is June market equity. Book-to-market uses previous December market equity and lagged book equity. Book equity is Compustat stockholders' equity, legacy item 216, plus deferred taxes and investment tax credit, item 35, minus preferred stock using items 56, 10, or 130 in that order of availability. These legacy numbers need a documented mapping to contemporary Compustat field names. The paper does not provide a complete extraction script, listing-history construction, delisting-return policy, or duplicate-security consolidation procedure.

Table 1 reports averages of annual medians rather than pooled cross-sectional means: median size averages \$83 million, book-to-market 0.74, and total-asset growth 7.9%. The distribution of growth is skewed. Correlations and regressions use logarithmic transformations, adding one where a growth measure can be negative, and winsorization at the first and 99th percentiles. The precise order of transformation/winsorization, handling of nonpositive denominators, and treatment of values at or below −1 are not completely documented.

## Growth measures and their differences

Let $A$ be total assets, $I$ inventories, $PP^g$ gross property, plant and equipment, $PP^n$ net property, plant and equipment, and $C$ capital expenditures. With year $t$ denoting the June sorting year, the appendix defines:

| Label | Formula using prior fiscal years | Economic coverage |
|---|---|---|
| CGS | $A_{t-1}/A_{t-2}-1$ | Total balance-sheet growth |
| LSZ | $(I_{t-1}-I_{t-2}+PP^g_{t-1}-PP^g_{t-2})/A_{t-2}$ | Inventory plus gross fixed-capital investment |
| XING | $C_{t-1}/C_{t-2}-1$ | One-year capital-expenditure growth |
| TWX | $C_{t-1}/\operatorname{mean}(C_{t-2},C_{t-3},C_{t-4})-1$ | Capex relative to three prior years |
| PS | $C_{t-1}/PP^n_{t-2}$ | Capex relative to lagged net fixed assets |
| AG | $C_{t-1}/C_{t-3}-1$ | Two-year capex growth |

Legacy Compustat items are total assets 6, inventories 3, gross PPE 7, net PPE 8, and capex 128. Total-asset growth can include acquisitions, financing-related balance-sheet changes, and working capital; it is not equivalent to physical investment alone. Denominator timing matters: PS uses lagged net PPE, and LSZ divides by beginning assets. Replacing either with end-year assets changes the signal.

The appendix also defines an FF per-share asset-growth measure using assets divided by shares outstanding times the split-adjustment factor, items 25 and 27. Its growth is expressed in log differences. The manuscript's main prose emphasizes six measures, while Tables 1–2 include the FF variant as well. A reproduction should distinguish an already logged ratio from a simple percentage growth rate before applying the later transformation language.

The growth measures are positively correlated, but not interchangeable. Table 1 gives CGS–LSZ correlation 0.702, CGS–XING 0.385, and TWX–AG 0.884. The prose quotes an approximate maximum of 0.84, while the actual table prints 0.884. Book-to-market correlations are negative, including −0.256 with CGS. That dependence motivates controls but does not imply the value effect and growth effect are the same anomaly.

## Cross-sectional regression design

Each month, regress individual stock returns on the lagged annual characteristics and then average the monthly slope estimates. This is a Fama–MacBeth procedure, not one pooled stock-month regression. A compact baseline is

$
R_{i,m}=a_m+b_{S,m}\log Size_{i,t}+b_{B,m}\log(1+BM_{i,t})+b_{G,m}\log(1+CGS_{i,t})+u_{i,m},
$

where $m$ belongs to the July–June holding year associated with formation $t$. The paper reports serial-correlation-robust inference for time-series mean slopes, but does not give a complete bandwidth/lag-selection protocol. Returns are not log transformed or winsorized with the regressors. The arbitrage-proxy table explicitly exempts cost measures from those characteristic transformations.

Table 2's baseline book-to-market slope is 0.003, $t=3.81$; after including CGS it is 0.002, $t=2.92$. The CGS slope is −0.012, $t=-9.09$. These are monthly decimal-return slopes on transformed characteristics, not a −1.2% payoff for a one-percentage-point change in raw asset growth. The size slope remains negative. All the separately entered investment measures have negative significant slopes, but their units and transformation make simple coefficient-magnitude rankings inappropriate.

To test overlap, include current CGS and an extra-year-lagged CGS alongside each alternative growth measure. CGS generally subsumes the others: LSZ's $t$ statistic falls from −7.54 to −0.50, TWX from −5.86 to −1.05, PS from −4.46 to −0.69, and AG from −5.70 to −1.54. XING remains marginally significant, $t=-2.31$, after falling from −5.93. “Largely subsumes” is therefore more accurate than claiming every alternative loses all explanatory power.

The main innovation adds a holding-risk proxy $V$ and its interaction with growth:

$
R_{i,m}=a_m+b_{S,m}s_i+b_{B,m}b_i+b_{G,m}g_i+b_{V,m}V_i+b_{GV,m}g_iV_i+u_{i,m}.
$

For this notation, $g_i=\log(1+CGS_i)$ and $V_i$ is the disclosed untransformed volatility measure. A negative interaction means the return-growth relation becomes more negative as volatility increases. The coefficient on growth alone is the slope at $V=0$; its insignificance does not by itself prove an anomaly is absent for every empirically low-volatility firm. The portfolio sorts provide a separate, less functional-form-dependent test.

## Arbitrage proxies and timing

IVOL is the standard deviation of residuals from a stock's daily-return regression on the equal-weighted market index over July 1 through June 30 before the formation, requiring at least 100 daily observations. This removes market exposure only; it is not a Fama–French-residual volatility or an option-implied uncertainty measure. The paper reports that alternative residual definitions give similar conclusions but does not supply a complete numerical sensitivity table.

Daily IVOL is the regression input unless explicitly rescaled. Table 4 reports a monthly-equivalent value by multiplying by $\sqrt{21}$. Confusing the table's 19.5% monthly number with a daily input would materially rescale the interaction coefficient. A market-model residual also need not be independent across stocks; omitted industry or other common shocks can remain. The name “idiosyncratic” does not eliminate all cross-sectional covariance by definition.

GIBBS is Hasbrouck's Gibbs-sampler estimate of an effective Roll spread from daily price behavior, measured over the calendar year before sorting and obtained from the researcher. LOT is the Lesmond–Ogden–Trzcinka transaction-cost estimate from daily zero-return behavior, also supplied by the researcher for the prior calendar year. The PDF does not disclose the estimation code, sampler prior and iteration choices, or all minimum-history rules. These supplied datasets are inputs to replication, not algorithms fully recoverable from their names alone.

AMIHUD averages $|R_{i,d}|/DollarVolume_{i,d}$ over the prior twelve months. Nasdaq volume is divided by two to adjust for dealer-related overstatement under the study's convention. The source calls the average annualization, but does not multiply a daily price-impact ratio by a time scaling factor. Its reporting scale differs: Table 3 multiplies the measure by 1,000, while Tables 4–5 use one million. Coefficients and descriptive numbers cannot be interchanged without undoing those scales.

GIBBS, AMIHUD, and LOT are transaction-related proxies, whereas IVOL is motivated as a holding-risk proxy. They do not include every actual borrowing or capital constraint. In particular, realized stock-loan fees and available short quantities are not observed. Distinguishing these concepts is central: evidence weakly related to estimated spreads need not be weakly related to risks borne during a multi-year convergence trade.

## Interaction estimates and economic interpretation

Table 3's IVOL-growth interaction is −0.260, $t=-3.87$. The standalone growth slope in that column is −0.001, $t=-0.46$, and standalone IVOL is −0.007, $t=-0.10$. The prose gives a different standalone growth number, −0.008 with $t=-0.48$; use the actual table for replication and retain the discrepancy as a source limitation.

With all proxies and interactions present, the IVOL interaction remains negative, −0.48 with $t=-4.11$. GIBBS interacted with growth is negative and borderline significant when considered separately, −0.217 with $t=-1.97$, but does not survive the full joint specification. AMIHUD's standalone coefficient is positive and significant, but its growth interaction is not. LOT likewise provides little significant interaction evidence. Thus the study's preferred distinction is not that transaction costs never matter, but that the IVOL relationship is the most stable conditional association tested.

Size and book-to-market are retained throughout. The positive book-to-market coefficient remains significant, and the growth–IVOL relation survives size controls. That counters a simple explanation that volatility is merely a small-company proxy in these regressions. It does not establish causal exogeneity of IVOL or rule out an omitted variable jointly related to growth, residual risk, and expected returns.

For intuition, the paper considers independent residuals in equally weighted long and short baskets. In that special case, residual portfolio variance is $\bar v_L/M+\bar v_S/N$. With 100 names per side and average individual residual variances 0.5 annually on each side, portfolio standard deviation is 10%. This illustrates residual risk remaining finite even with many names.

The source's wording then confuses variance and volatility when discussing halving risk. To halve the portfolio standard deviation while keeping name counts fixed, average constituent variances must fall to one quarter, not one half. Alternatively quadrupling both basket counts works under residual independence. For unequal weights or correlated residuals, the correct variance is the full quadratic form including covariance terms. These qualifications strengthen the need to measure residual portfolio risk rather than assume diversification removes it automatically.

## Portfolio sorts and the core return gradient

The basic portfolios are equal-weighted asset-growth quintiles formed each June and rebalanced annually. Table 4 gives average median growth rates of −14.9%, 0.5%, 7.9%, 18.3%, and 57.5%. Mean monthly holding returns decline monotonically across them: 1.88%, 1.55%, 1.35%, 1.17%, and 0.57%. The low-minus-high spread is 1.31 percentage points per month. Multiplying by twelve gives roughly 15.7% annually; that arithmetic annualization is not the same as compounding the realized long–short wealth series.

The tails have higher individual risk than the middle. Monthly-equivalent IVOL is 19.5% in the low-growth group, 10.5% in the middle, and 14.8% in the high-growth group. Low-growth firms are especially small, with average median market equity \$30 million, against \$122.2 million in the highest-growth group. The anomaly therefore combines economically different long and short baskets, not symmetric companies differing only in investment policy.

Estimated GIBBS spread costs sum to 2.2% for the two extreme legs; LOT sums to 12.2% from the printed 8.2% and 4.0%, approximately 12% in the text. The authors compare these with the approximately 15.7% annual gross spread under full annual rebalancing. This is an illustrative comparison, not a fully net return calculation. Partial turnover, stock borrowing, impact under actual trade size, dividend obligations on shorts, financing, and waiting-time risk are not jointly modeled.

Table 5 uses independent five-by-five sorts. For asset growth versus IVOL, low-minus-high growth returns increase from 0.1%, $t=1.02$, in the lowest IVOL quintile to 0.6%, $t=4.48$; 1.0%, $t=6.67$; 1.2%, $t=7.72$; and 1.7%, $t=7.47$. This monotone gradient is the central numerical result. The insignificant bottom-quintile result means the data do not show a reliable spread there, not a proof that its population spread is exactly zero.

The other double sorts do not show the same clean absence at low costs. GIBBS quintiles have growth spreads ranging from 0.6% to 1.4%, with positive significant values even at the low end; AMIHUD and LOT also show significant low-cost spreads and less monotone gradients. These results support focusing on residual holding risk rather than treating all illiquidity proxies as equivalent.

The value effect survives within asset-growth groups: high-minus-low book-to-market returns are about 1.0%, 1.0%, 0.7%, 0.7%, and 1.2% monthly across growth quintiles. Growth spreads also remain positive within size groups. There is an internal numerical difference for the largest-size group: the prose quotes 0.7%, $t=3.90$, while Table 5 Panel B prints 0.8%, $t=3.67$. The table is the numerical reference for this version. The broader conclusion is coexistence of the effects, not a unique structural separation of them.

## Three-way controls and the risk of the spread itself

To control additional characteristics without making cells too sparse, Table 6 uses three-way independent terciles of growth, IVOL, and one further variable: book-to-market, size, GIBBS, AMIHUD, or LOT. Size uses NYSE breakpoints. Returns are monthly equal-weighted low-minus-high-growth spreads, with annual formation and July–June holding. Cells are not reported where the median number of firms in either leg is below ten.

The positive relationship with IVOL generally persists. For example, within the lowest size tercile the spread rises from 0.2% to 0.7% to 1.3% across IVOL terciles. In the highest size tercile the high-IVOL intersection is unavailable; it is not evidence of a zero return. Some low-IVOL tercile spreads are significant, including 0.4% in the large-size subset. Accordingly, the strong concluding language that high IVOL is a “necessary condition” should be read as the paper's empirical interpretation rather than a strict result holding in every reported partition.

Table 7 measures the residual risk of the actual long–short portfolios. Market-model residual standard deviation rises from 2.5% monthly for the lowest-IVOL intersection to 4.7% for the highest. In that top group, individual long and short basket residual standard deviations are 8.5% and 8.6%. The spread's residual 25th and 75th percentiles are −2.1% and +2.1%. Thus even the strategy with a strong positive average retains economically material interim residual fluctuations.

Those risk statistics are relevant to the costly-arbitrage interpretation, but they do not show that no broader hedge or larger strategy universe can diversify them further. Neither the arbitrageur's risk aversion, available capital, redemption constraint, nor optimal position sizing is estimated. Calling the spread an arbitrage in informal anomaly language should not obscure its lack of an almost-sure convergence-profit guarantee.

## Characteristics versus estimated factor exposures

The paper constructs three investment factors: INV from LSZ, IGR from XING, and GRO from total-asset growth. It uses independent growth and NYSE-size terciles, averages growth portfolios across size groups, and differences extreme growth groups. SMB and HML are also constructed with tercile sorts. These are the paper's mimicking portfolios, not automatically identical to downloaded standard factor series.

For beta-estimation history, the authors hold factor-portfolio composition fixed using June formation weights, following the stated Daniel–Titman approach. Loadings come from stock monthly excess-return regressions on market, SMB, HML, and one investment factor over about 36 months ending in the December before formation. The exact return-history reconstruction for the frozen June composition, missing-member rules, and inclusive window endpoints require further implementation detail. Using an ordinary contemporaneously reconstituted factor series throughout is a potential methodological change.

Table 8 switches to value-weighted test portfolios and uses independent sorts on growth characteristics and estimated investment-factor beta. This differs from the equal-weighted IVOL tests. Beta-only quintiles show marginal high-minus-low return differences: approximately 0.4% for INV, $t=1.99$; 0.3% for IGR, $t=1.54$; and 0.4% for GRO, $t=1.93$. These weak unconditional beta gradients cannot by themselves distinguish priced risk from a beta correlated with the underlying characteristic.

Conditional sorts are the key. Within INV-beta quintiles, the LSZ characteristic spread is about 0.4–0.7% monthly and generally significant, while beta spreads conditional on LSZ are not significant. For GRO, CGS spreads are 0.4–0.7% across beta groups, all significant at the displayed levels; beta spreads within growth groups are mostly insignificant, with a low-growth exception. IGR results are weaker and include a significant beta spread in one high-growth subgroup. The conclusion is a broad relative advantage for characteristics, not literally no beta-related return information anywhere.

Estimated-beta noise can attenuate a conditional beta relationship, and the selected factors need not span every economically relevant risk. The test therefore challenges these particular growth-factor explanations. It does not establish that all investment-based asset-pricing theories are false, nor that a newly named growth factor is automatically mispricing rather than risk.

## Event-time factor patterns and final assessment

Figures 1–2 estimate a five-factor model with market, SMB, HML, momentum, and GRO around each growth sort, for event years −5 through +5. Coefficients are fit using the twelve monthly returns corresponding to each event year. A five-factor regression plus intercept on twelve observations leaves very little residual degrees of freedom; no comprehensive confidence bands or simultaneous event-window inference are supplied in the figures.

The low-minus-high growth alpha is negative before formation, becomes positive after, and then declines toward zero. Temporary HML, momentum, and GRO loading changes do not remove this reversal pattern; market and SMB do not show a convincing postformation rise that explains it. Partitioning by IVOL places most of the alpha reversal and transient loading changes in the high-IVOL group. Exact intermediate plotted values should not be inferred as tabulated estimates.

The figure captions say sorting occurs at calendar year-end while the main portfolio method uses end-June formation. They also refer to July-start return windows. That conflict must be resolved before reproducing event-year alignment. The figures are retrospective event studies, including years before the characteristics used to select the groups were known, and are not trading returns available to an investor in those earlier years.

A faithful reconstruction should first reproduce the annual characteristic definitions and Table 4 quintile counts and returns, then the daily market-model IVOL scale and the independent-sort gradient. Next match monthly cross-sectional regressions with and without the interaction, tracking sample changes from each cost dataset. Factor-loading tests need separate value-weighted returns and frozen-composition beta histories. Finally reproduce event-time figures with an explicit formation calendar, leaving any unresolved source convention visible.

The most consequential result is that a strong gross growth signal is concentrated where residual position risk is harder to avoid, while estimated transaction-cost proxies and growth-factor beta provide less consistent explanations. This makes the signal's attractiveness inseparable from its implementation and holding risk. The paper supports costly-arbitrage mispricing as a plausible account, but its correlations, noisy beta tests, and retrospective factor patterns leave room for other risk and information mechanisms.
