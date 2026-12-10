# Where’s My Alpha? De-Correlation ≠ Dispersion

Charles Crow and Simon Emrich, Morgan Stanley QDS, May 31, 2011. Source: [CorrelationDispersion_MorganStanley_2011.pdf](../../Finance/CorrelationDispersion_MorganStanley_2011.pdf). Eleven pages, including all exhibits and disclosures. This sales/trading communication develops a descriptive alpha-budgeting framework; it does not estimate a new predictive model with out-of-sample trading results.

## Why this matters

Correlation is normalized comovement; cross-sectional dispersion is the scale of differences among realized asset returns. Lower correlation does not necessarily imply wider dispersion if individual volatility also falls. Nor is all realized dispersion forecastable or accessible after costs: a few overnight jumps can create a large measured opportunity that a systematic investor could not have captured.

The paper's contribution is to examine dispersion by source, sector, outlier contribution, and holding horizon. Its economic interpretation is conditional: a large return spread can enlarge the reward to correct selection, but it supplies no selection skill by itself.

## Measurement and necessary qualifications

The source's internal-correlation measure is

$
\rho_{\mathrm{int}}=\frac{\sigma_m^2-\sum_iw_i^2\sigma_i^2}{(\sum_iw_i\sigma_i)^2-\sum_iw_i^2\sigma_i^2}.
$

This is an average pairwise correlation weighted by $w_iw_j\sigma_i\sigma_j$, not simply the market-capitalization-weighted mean of pair coefficients. Dropping the diagonal variance terms gives an approximation for a well-diversified universe. The report also describes using only large names' volatilities as a proxy; exact reproduction needs the chosen subset and normalization.

The sidebar defines realized squared dispersion as $N^{-1}\sum_i(r_{it}-r_{mt})^2$. If $r_m$ is a capitalization-weighted index, this is a mean squared deviation around that index, not necessarily the ordinary equal-weight sample variance. The heuristic $\chi^2\approx\bar\sigma^2(1-\bar\rho)$ presumes compatible weighting, approximately homogeneous volatilities, and negligible drift. It is not an identity for arbitrary heterogeneous assets and one realized date.

The sector decomposition is exact with consistent weights and centering. For weights $a_i$ summing to one, sector totals $A_s$, weighted sector means $\bar r_s$, and total mean $\bar r$,

$
\sum_i a_i(r_i-\bar r)^2=
\sum_sA_s(\bar r_s-\bar r)^2+
\sum_sA_s\sum_{i\in s}\frac{a_i}{A_s}(r_i-\bar r_s)^2.
$

Mixing equal-weight stock dispersion with cap-weight sector means can leave extra cross terms. The note's printed formulas use different-looking conventions without a complete reconciliation; an implementation must choose one coherent system rather than assume every displayed expression is simultaneously exact.

## Empirical construction

The universe is S&P 500 stocks, with long histories in some exhibits beginning in 1980 or 1992. The long correlation comparison uses rolling 36-month returns and six-month smoothing; the short comparison uses 60 daily returns and 20-day smoothing. Figure labeling is imperfect, so distinguish the text's estimation windows from casual chart labels. Betas are estimated monthly using sixty daily returns.

The contemporary sector top-down contribution is around 11%, close to its historical median after higher values in 2008–2009. Thus declining common market comovement has not translated automatically into larger sector or bottom-up opportunity. Betas' cross-sectional dispersion and return dispersion both decline over the recent period.

Under a one-factor model $r_i=\beta_i r_m+\epsilon_i$, zero market-residual covariance and mutually uncorrelated residuals give $\rho_{ij}=\beta_i\beta_j\sigma_m^2/(\sigma_i\sigma_j)$. For realized cross-sectional variance, however,

$
\operatorname{Var}_{CS}(r)=r_m^2\operatorname{Var}_{CS}(\beta)+\operatorname{Var}_{CS}(\epsilon)+2r_m\operatorname{Cov}_{CS}(\beta,\epsilon).
$

The report's simpler decomposition omits the final term as an approximation. Time-series orthogonality does not force that realized cross-sectional covariance to vanish on every date. Its “zero covariance for all i and j” wording should also exclude $i=j$, since residual variances need not vanish.

Reported median market-regression $R^2$ rises from about 15% in the 1990s to 25% in 2003–2006 and 40% since 2007. The 10th-percentile beta rises from around 0.25 to 0.5. Passive flows and herding are proposed explanations, not identified causal coefficients.

## Outliers and sector rotation

An outlier lies more than two cross-sectional standard deviations from that period's average stock return. Monthly counts average approximately thirteen positive and 10.5 negative names. Their contribution to squared dispersion averages about 40% since 1980, peaks near 70% in August 2008, falls to 30% in September 2010, and reaches 44% in April 2011.

A roughly Gaussian number of tail observations does not imply Gaussian tail severity. For comparison, standard-normal observations beyond two standard deviations contribute approximately 26% of population second moment, despite being only about 4.6% of observations. This is an explanatory benchmark, not a test performed by the authors. Their larger observed share motivates examining jump concentration rather than counting tails alone.

Outlier moves often arrive around earnings, M&A, and overnight announcements. After excluding outlier effects, sector contributions rotate away from Financials toward Information Technology and Materials. Daily and monthly dispersion can differ: Telecommunication shows wider daily but narrower monthly dispersion, while Materials shows the reverse. The paper proposes reallocating active risk toward useful dispersion, but does not estimate forecast accuracy conditional on these observations.

## Horizon, factor persistence, and overnight risk

The report annualizes dispersion across one-day, one-week, one-month, three-month, six-month, and one-year horizons. Under temporally uncorrelated additive relative returns, standard deviation scales with square root of horizon. With autocovariances $\gamma_k$, aggregate variance is $h\gamma_0+2\sum_{k=1}^{h-1}(h-k)\gamma_k$. Therefore deviations from square-root scaling can reveal serial dependence. They do not by themselves establish a compensation premium for holding risk longer.

Illustrative sector-neutral factors buy the top quintile and short the bottom quintile within sectors, rebalancing monthly. Signals are Sales/Price, trailing dividend yield, estimated one-year EPS growth, market capitalization, and six-month price momentum. Six recent phases are described retrospectively; no fixed phase-detection algorithm, factor weighting, cost model, or causal forecast is supplied.

The 60-day correlation between overnight and subsequent intraday returns is around -0.2 by the report date, with overnight variance about 60% of close-to-close variance. The latter is a variance ratio, not a 60% volatility ratio. Because close-to-close variance also includes twice the overnight/intraday covariance, the ratio is not an additive variance attribution when that covariance is nonzero.

## Reproduction and practical limits

Reproduce the descriptive work with point-in-time constituents, total returns, consistent stock/sector weights, historical signal data and lags, and exact outlier filtering. Keep raw dispersion, annualized dispersion, correlation, and beta dispersion distinct. The source does not give all data filters, covariance conventions, costs, confidence intervals, or a validated adaptive allocation rule.

The reliable lesson is that realizable alpha requires forecastable dispersion at the relevant horizon and a feasible execution process. Lower correlation, higher hindsight spread, or a retrospective change in factor leadership is insufficient on its own. The report is useful for diagnostics and hypothesis generation, with much weaker evidence for its proposed tactical investment responses.
