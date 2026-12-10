# International Transmission of Stock Market Movements

Cheol S. Eun and Sangdal Shim, *Journal of Financial and Quantitative Analysis* 24(2), June 1989, pp. 241–256. Source: [InternationalStockMarkets_EunShim_1989.pdf](<../../Finance/InternationalStockMarkets_EunShim_1989.pdf>). The 17-page PDF includes a JSTOR cover; all article pages, the orthogonalization appendix, tables, and response plots were inspected. Page references below use printed pagination.

## Why this matters

Low contemporaneous international return correlations do not imply weak international information transmission. Markets close at different times, so the same news can appear in returns labeled with different calendar dates. Eun and Shim use a nine-market vector autoregression to recover dynamic links that monthly or weekly returns can conceal. The substantive result is strong U.S. influence during 1980–1985, with much of the foreign adjustment appearing at the first opportunity to trade after U.S. news.

The paper's useful methodological distinction is between describing reduced-form propagation and identifying an economic causal shock. Its VAR provides a reproducible accounting of historical innovations, conditional on a recursive ordering. The authors use language of influence and causal priority; these quantities should not be treated as ordering-free structural causal effects. Nor do one-day responses automatically imply a tradable delay: an overseas market may simply have been closed.

## Data and the trading clock

The authors use daily closing stock-market indices from Morgan Stanley Capital International Perspective, denominated in local currencies. The nine countries are Australia, Canada, France, Germany, Hong Kong, Japan, Switzerland, the United Kingdom, and the United States. They collectively represented about 93% of the cited world index's value at year-end 1985. The source states 1,560 observations from December 31, 1979 through December 20, 1985; the analysis is described as January 1980–December 1985. These are the source's dates and count, not a reconstructed modern trading calendar.

Index levels are transformed to daily returns before estimation. The paper does not explicitly distinguish log from simple returns, specify treatment of dividends, or document the reconciliation of different national holidays. It says the indices do not double-count cross-listed stocks. Currency conversion is deliberately absent: the analysis concerns local equity-market movements, not a common-currency investor's total return or exchange-rate spillovers.

Table 1 gives exchange hours in New York time as of December 1985. Australia trades from 8 p.m. on the preceding New York day to 1 a.m.; Japan from 8 p.m. to 2 a.m.; Hong Kong from 10 p.m. to 3:30 a.m. London and Zurich trade 4:30–10:30 a.m.; Paris 5:30–8:30 a.m.; Frankfurt 5:30–7 a.m. Toronto and New York both trade 10 a.m.–4 p.m. These historical hours must be used to interpret this sample; present-day exchange hours are not substitutes.

A U.S. shock occurring late in its session cannot be reflected in the already-closed German market's same-calendar-day return. A day-one German response can therefore be the efficient first response. The reverse direction differs: German news can enter the U.S. return on the same day. Canada overlaps the U.S. completely, and London and Zurich overlap the first half-hour. The analysis interprets these timing differences after estimation rather than constructing synchronized intraday returns.

## VAR specification and estimation

Let $y_t$ be the $9\times1$ vector of daily returns. Equation 1 specifies an unrestricted reduced-form VAR:

$
y_t=c+\sum_{s=1}^{15}A_s y_{t-s}+e_t,\qquad E[e_t e_t']=\Sigma.
$

Each equation contains a constant and all nine returns at every lag. There are 135 lag coefficients plus an intercept per equation and 1,215 lag coefficients across the system. Since all equations have identical regressors, equation-by-equation least squares is the natural reconstruction of this unrestricted system. The text does not provide code, software settings, a residual-covariance degrees-of-freedom convention, or the coefficient matrices.

Fifteen trading days, approximately three weeks, are retained. The authors cannot reject excluding lags 16–20 when comparing against a 20-lag model at 5%, and likewise cannot reject zero coefficients for lags 21–25. No exact test statistics, information-criterion table, or minimum-lag search is supplied. This procedure supports dropping the tested higher lags; it does not show that 15 is uniquely optimal or that every included lag is economically informative.

The source describes innovations as serially uncorrelated forecast errors. In a population projection on the complete past, that is the intended Wold innovation property. Estimated residuals from a finite fitted VAR require diagnostic checking; finite lag selection alone does not prove whiteness. A faithful replication should inspect residual autocorrelation and stability of the companion matrix, while distinguishing these additional diagnostics from reported tests.

For a stable VAR, center returns by their unconditional mean and form the moving-average coefficients $B_h$:

$
y_t-E[y_t]=\sum_{h=0}^{\infty}B_h e_{t-h},\qquad B_0=I,
$

$
B_h=\sum_{s=1}^{\min(15,h)}A_sB_{h-s}.
$

This recursion is the operational way to generate responses. Individual lag coefficients describe conditional direct links, whereas $B_h$ incorporates feedback through all intermediate markets and dates. A single coefficient is consequently not a complete measure of market influence.

## Orthogonal shocks and forecast-error variance shares

Residuals can be contemporaneously correlated. The paper factors their covariance as $\Sigma=VV'$ with lower-triangular $V$ and defines $e_t=Vu_t$, where $E[u_tu_t']=I$. Orthogonalized responses are $C_h=B_hV$. The response to a unit innovation in orthogonal shock $j$ is column $j$ of $C_h$.

The exact recursive order is U.S., U.K., Switzerland, Japan, Hong Kong, Germany, France, Canada, Australia. The display order of country columns in the tables is different; do not accidentally use that display order for the Cholesky factor. Ordering the U.S. first permits its shock to account for same-day covariance with later-ordered markets. It is an identifying convention, not a consequence of the unrestricted lag equations.

The appendix illustrates this in three dimensions. A unit first orthogonal shock produces residual innovations $\sigma_1$, $\sigma_2\rho_{12}$, and $\sigma_3\rho_{13}$ in the three markets. Thus an orthogonal U.S. shock is not an experiment that changes the observed U.S. residual while holding every other observed residual at zero. It preserves contemporaneous covariance through the first Cholesky column. A second shock is orthogonal to the first and has a correspondingly different interpretation.

For an $H$-step-ahead return forecast, the share of market $i$'s error variance attributed to shock $j$ is

$
\theta_{ij}(H)=\frac{\sum_{h=0}^{H-1}(C_h)_{ij}^2}{\sum_{k=1}^{9}\sum_{h=0}^{H-1}(C_h)_{ik}^2}.
$

Multiply by 100 for Table 3 percentages. Equation notation in the source uses a $T+1$-step forecast summed from zero through $T$; matching horizons matters. Shares are decompositions of the forecast error of a future daily return. They are not shares of cumulative holding-period return variance, which would require summing responses before squaring.

The authors report that changing ordering still leaves the U.S. dominant, but provide neither the full alternative-order results nor uncertainty intervals. A modern sensitivity analysis could enumerate plausible orders or use generalized responses. Those would be extensions, rather than the exact procedure used here.

## Quantitative results

Table 3 reports 5-, 10-, and 20-day horizons. At 20 days, the U.S. own-innovation share is 88.98%, leaving 11.02% attributed collectively to foreign innovations. The Canadian own share is 47.98% and its foreign share is 52.08%. The latter is the table's value; the prose says 52.02%, a small internal discrepancy. The text's average foreign share is 25.93%, approximately 26%.

The following selected 20-day shares preserve the table's distinction between U.S. influence and all foreign influence:

| Response market | Share from U.S. innovations | Share from all foreign innovations |
|---|---:|---:|
| Australia | 14.89% | 29.95% |
| Canada | 42.03% | 52.08% |
| France | 12.72% | 22.19% |
| Germany | 13.88% | 28.02% |
| Hong Kong | 6.43% | 15.51% |
| Japan | 11.04% | 23.78% |
| Switzerland | 19.49% | 28.87% |
| U.K. | 13.76% | 22.06% |

The U.S. average contribution to the eight foreign markets is about 16.78%, compared with reported averages of 2.56% for Switzerland and 2.15% for the U.K. The system therefore exhibits considerable interaction but a strongly asymmetric contribution from the U.S. Japan's large capitalization does not translate into comparable innovation influence during this sample.

One sentence says no individual foreign market explains more than 2% of U.S. variance. Table 3 actually gives Canada 2.24% and the U.K. 2.09% at 20 days. The substantive contrast remains large, but the literal 2% threshold is inaccurate. The U.S. is nearly, not completely, exogenous under this accounting. Indeed, the reported Granger tests reject exogeneity of every individual market, and of a U.S.–Canada block, at 5%. Exact statistics are not shown.

Switzerland is described as particularly interactive; the source interprets smaller Commonwealth links and Japanese dependence on U.S. and European innovations. These are interpretations of the fitted system. The model contains no direct economic-integration variables and cannot isolate integration from shared information or omitted global shocks.

## Response timing and efficiency interpretation

Table 4 and Figure 1 show responses to a positive one-standard-deviation U.S. shock. At day zero, Canada has normalized response 0.67, followed by 0.21 on day one and 0.04 on day two. France responds 0.02, 0.40, and −0.05 over those dates. Germany has 0.05, 0.41, and −0.04; Switzerland 0.08, 0.51, and 0.01. These continental European responses are concentrated at their next session.

The U.K. responds 0.18 on day zero, 0.35 on day one, and −0.10 on day two. Australia responds 0.04, 0.41, and 0.18; Japan 0.02, 0.31, and 0.17. Hong Kong has 0.09, 0.22, and 0.08. The Asian-Pacific second-day responses are relatively more visible. The authors suggest that part of this reflects subsequent reactions to the U.K.'s response, which those earlier-closing markets could not yet observe on day one. This is a plausible transmission interpretation, not a separately identified mediation test.

The normalization deserves care. The text and table footnote describe moving-average coefficients divided by their “standard errors,” but also interpret the results as correlation-like quantities and set the U.S. own impact to 1. These should not be read as coefficient-estimation $t$-statistics. Their stated role is cross-market response standardization using return/innovation scales. The PDF does not unambiguously document every denominator used in the calculation. Reproduction should preserve raw responses, explicitly state any residual-standard-deviation normalization, and compare with the published table rather than silently treating its entries as percentage returns or significance tests.

Responses generally taper quickly after the first two days. The paper calls this broadly consistent with informational efficiency and argues that observing foreign movements is unlikely to generate abnormal profits. It does not actually form a timed executable portfolio, subtract costs, test a risk-adjusted trading rule out of sample, or provide confidence bands for the response plots. The empirical evidence supports rapid propagation under the historical clock; it does not establish zero achievable profit as a theorem.

## Reproduction limits and research use

A reconstruction requires the contemporaneous MSCI index series and their original calendar treatment. After defining returns and aligning dates, estimate the nine VAR equations with 15 lags, factor the residual covariance in the specified recursive order, generate responses through at least 20 days, and compute forecast-error shares with the correct horizon convention. Compare own shares, U.S. shares, and the first three response dates before attempting to reproduce every rounded table entry. Keep local-currency returns separate from currency effects.

Unavailable inputs include the exact historical data vintage, return convention, holiday-filling rule, handling of missing observations, estimation code, and response-normalization details. The paper supplies neither estimation uncertainty for the decomposition nor rolling stability, crisis subsamples, or a post-1985 validation period. Its conclusions are historical and should not be transferred unchanged to contemporary electronic markets.

For a quantitative researcher, the durable result is methodological: model the global trading clock before interpreting lead–lag relationships, and separate reduced-form innovation accounting from causal identification. A large day-one coefficient may represent prompt incorporation of overnight news; a large Cholesky share may depend on assigning common contemporaneous information to an early-ordered market. Both can be economically informative when those qualifications remain visible.
