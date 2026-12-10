# Intraday Correlation: It’s a Sector-Pickers’ Market

Kathryn Berkow, Simon Emrich, and Akram Khan, Morgan Stanley QDS, October 22, 2013. Source: [Morgan Stanley QDS 20131022 - Intraday Correlation - It's a Sector-Pickers' Market.pdf](../../Finance/Morgan%20Stanley%20QDS%2020131022%20-%20Intraday%20Correlation%20-%20It's%20a%20Sector-Pickers'%20Market.pdf). Seven-page sales/trading study; all pages read. Data extend through August 31, 2013, with August 22 excluded.

## Why this matters

A low average stock correlation can coexist with substantial common movement inside sectors. Portfolio diversification and the transition risk of paired orders depend on the covariance of the actual names being traded, not the market-wide average. This study measures intraday group patterns and cautions against inferring a broad stock-selection opportunity from declining aggregate correlation.

Its contribution is a conditional, time-of-day description. The proposed execution policies are interpretations; the paper does not demonstrate a net profitable sector-timing strategy or compare executed orders under randomized schedules.

## Estimator and grouping

For every S&P 500 stock pair and clock minute, calculate a running 30-minute sample correlation using one-minute returns. Average the correlations across days, then across pairs within the desired population. In notation, $\rho_{ij,d}(t)=\operatorname{Corr}(r_{i,d,t-29:t},r_{j,d,t-29:t})$ and $\bar\rho_G(t)$ averages these values over dates and qualifying pairs. Arithmetic averaging of correlations is the described method; Fisher transformations or correlation of pooled returns would be different estimators.

The first measured point around 10:00 uses returns from the opening half hour. It is not an instantaneous estimate at 09:30. Overlapping windows create strong dependence between adjacent plotted points, while roughly thirty returns per individual correlation produce sampling noise.

Partition by GICS sector and selected industry groups. Separate same-group pairs from different-group pairs. The pooled average is dominated numerically by the more numerous between-sector pairs; it is not an equal average of sector summaries. Market capitalization and share turnover—volume divided by shares outstanding—are averaged and divided into quintiles. The source does not specify the averaging window or point-in-time ranking schedule, which prevents exact replication and can create look-ahead if full-period characteristics are used for a live strategy.

## Main patterns

The broad shape persists from 2011 to 2013: correlation rises into approximately 10:30, declines or stays relatively flat to around 13:00, then rises toward the close. The level falls substantially in each successive year. Figure 2 suggests late-day averages around 46%, 37%, and 30% for 2011, 2012, and 2013, respectively; these are visual approximations rather than tabulated estimates.

Same-sector pairs show clearly higher correlations than different-sector pairs. The within-sector curve has a stronger early-day bulge and midday decline. Utilities are especially correlated; Energy and Financials also stand above average. Health Care and Consumer Discretionary have comparatively low internal correlations. Telecommunication includes only eight names. The authors associate its low estimate with small group size, but fewer names alone do not mathematically lower expected pairwise correlation; they increase sampling uncertainty and sensitivity to composition.

Within Financials, Diversified Financials, Insurance, and Real Estate remain highly correlated, while Banks have a larger morning effect that moves toward average later. Media stocks are more correlated than the rest of Consumer Discretionary. The paper selectively examines industry groups with notable differences, so those displays are exploratory rather than an exhaustive prespecified multiple-testing exercise.

Capitalization groups have a smaller overall within/between gap than sectors, but large stocks show higher correlation and the large/small gap widens during the day. Turnover groups likewise show only a small aggregate within/between gap, while high-turnover stocks have lower internal correlation than low-turnover stocks. None of these comparisons includes uncertainty bands, a matched regression, or a formal causal attribution to index flows.

## Execution mechanism and limitations

For a two-leg hedge with dollar changes $q_i,q_j$, transition variance depends on $q_i^2\sigma_i^2+q_j^2\sigma_j^2+2q_iq_j\rho_{ij}\sigma_i\sigma_j$. With opposite signs, higher correlation can reduce common transition risk, holding other inputs fixed. This explanatory identity is not an execution-cost model and does not make an unmatched hedge safe.

The authors suggest that same-sector pairs in Utilities, Energy, and Financials may begin earlier rather than wait for the market-wide late-day correlation peak. Cross-sector pairs may benefit more from the broader late-day increase. Early trading still faces wider spreads, more volatile price discovery, information leakage, and uncertain fills. Suggested passive/opportunistic orders and randomized placement are not tested as optimized policies here.

Exact reproduction needs minute-price definitions, synchronization, zero-return and stale-price rules, quote versus trade returns, corporate-action handling, constituent histories, holiday filters, and averaging weights. The source does not supply those inputs or explain its excluded date in detail. Observed correlation also changes with sampling frequency and nonsynchronous trading. The robust implication is to measure the relevant group's intraday covariance before making allocation or execution claims; low correlation alone establishes neither forecast skill nor a larger realizable alpha pool.
