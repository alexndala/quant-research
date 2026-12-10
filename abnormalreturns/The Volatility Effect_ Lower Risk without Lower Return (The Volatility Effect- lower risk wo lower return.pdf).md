# The Volatility Effect: Lower Risk without Lower Return

David C. Blitz and Pim van Vliet. First draft December 2006; manuscript version April 2007, distributed in July 2007 as ERIM report ERS-2007-044-F&A. This note concerns that supplied working-paper version, not a later revision. [Source PDF](<../../Finance/The Volatility Effect- lower risk wo lower return.pdf>). Page references below use PDF pages; printed manuscript pages are two lower from PDF page 4 onward.

## Why this matters

A stock-selection strategy can be economically anomalous even if it does not raise average return. Holding approximately the same return with much less risk can improve the opportunity set available to an asset allocator. This paper tests that proposition using an unusually simple signal: the historical volatility of each stock, without estimating the full covariance matrix or solving a portfolio optimization problem.

The central result is a difference between absolute and risk-adjusted performance. Global low-volatility stocks earned 7.3% annualized excess log return with 10.1% volatility, compared with 6.0% and 15.0% for the equally weighted universe. Their Sharpe ratio was 0.72 rather than 0.40. High-volatility stocks earned only 1.4% with 27.5% volatility. The low-minus-high portfolio's 12.0% annual CAPM alpha is not its raw excess return: the latter was 5.9%, and its beta was negative. Confusing these objects would substantially misrepresent the investment opportunity.

For implementation, the relevant question is whether this historical improvement survives realistic data availability, trading costs, financing and benchmark constraints. The supplied paper establishes a gross historical result and explores its robustness. It does not estimate an implementable contemporary net premium or identify one causal explanation for it.

## What the authors add

The paper distinguishes its contribution from three antecedents. Minimum-variance studies use an estimated covariance matrix and optimization; here, individual stock volatility alone sorts stocks into portfolios. Research on one-month idiosyncratic volatility emphasizes very poor performance among the most volatile stocks; here, three years of weekly total returns produce a slower-moving signal and evidence for an attractive low-risk endpoint as well. Finally, historical low-beta evidence does not establish that sorting on total volatility is redundant: regional beta sorts and beta-conditioned volatility sorts are examined explicitly.

The additions are global developed-market evidence, comparisons with the United States, Europe and Japan separately, local and global size/value adjustments, characteristic-conditioned double sorts, and a discussion of why investors might fail to exploit a favorable Sharpe ratio. These are related tests of the same hypothesis rather than independent discoveries. None uses a randomized treatment or a structural estimation design that isolates leverage constraints, manager incentives or preferences for lottery stocks.

## Universe, data and return conventions

Section II, PDF pages 5–7, defines the investable universe using the constituents of the FTSE World Developed index at each month-end. Formation starts in December 1985 and ends in January 2006. The universe averages about 2,000 stocks and varies from approximately 1,500 to 2,400. Restricting the test to a developed-market large-cap index is deliberate: many reported anomalies weaken when microcaps are removed. It does not make the sample representative of all equities.

Factset supplies index membership and returns; Compustat supplies US fundamentals; Worldscope supplies non-US fundamentals; Thomson Financial Datastream supplies short-term rates. These data sources are substantive replication inputs, not interchangeable labels. A modern reconstruction needs historical membership and security identifiers, rather than the terminal-date index list. Accounting data must also be matched to the information actually available at formation. The manuscript does not provide a complete field dictionary, release-date rule, restatement treatment or security-linking code.

Returns are measured relative to each stock's local short-term risk-free rate and log-transformed. All reported return calculations use these log-transformed excess returns. The footnote on PDF page 16 describes local excess returns as equivalent to hedging currency exposure to a common base currency and then subtracting that base currency's risk-free return. This is an economic interpretation used by the paper; it is not an explicit simulated FX-forward book with bid–ask spreads, collateral and basis costs.

For clarity, let $r_{j,t}$ denote the monthly excess log return of stock $j$ under that convention. A transparent implementation should retain both local gross equity returns and local gross risk-free returns and document the conversion. Taking a logarithm of a raw arithmetic excess return would be undefined whenever that excess return is negative, and is not a sensible interpretation of the paper's wording. The exact order of portfolio averaging and log conversion should be checked against the authors' original code if exact numerical reproduction is required: the manuscript describes equal weighting and log returns but does not publish code resolving every aggregation convention.

The end-date language deserves a separate audit. The abstract calls the sample 1986–2006, while Table 2 labels its second subperiod January 1996 through January 2006. The text also says formation ends January 2006 and returns are measured in the following month. A replication should reconcile the final holding month and actual observation count, rather than silently treating these descriptions as identical. That ambiguity does not alter the published table values quoted here.

## Signal and portfolio construction

At every month-end, calculate each stock's historical volatility using the preceding three years of weekly returns. In notation introduced here, with available weekly observations $x_{j,u}$ in the trailing window,

$
\widehat\sigma_{j,t}=\left[\frac{1}{n_{j,t}-1}\sum_{u\in W_t}(x_{j,u}-\overline x_{j,t})^2\right]^{1/2}.
$

This is the standard sample-standard-deviation implementation of the stated volatility signal; the paper does not specify its small-sample denominator, exact weekly endpoint or missing-week policy. Multiplying every estimate by the same annualization factor does not change rankings. Differential missing-data treatment can change rankings and eligible constituents, so it cannot be dismissed as an annualization detail.

Rank stocks in ascending order of volatility and split the universe into ten equally weighted portfolios. D1 holds the lowest-volatility tenth and D10 the highest. Stocks within a decile receive equal capital weights at formation. Rebalance monthly and measure performance in the month after formation. A schematic weight is $w_{j,t}^{(d)}=1/N_{d,t}$ for a member of decile $d$ and zero otherwise; the corresponding one-period portfolio return is obtained using the paper's log-return convention. No covariance optimizer, volatility-targeting overlay or inverse-volatility weighting is part of the baseline strategy.

The signal is compared globally without imposing country or sector constraints. Consequently, a country's entire equity market can become relatively unattractive on a characteristic, and a global portfolio can carry pronounced regional or industry exposures. Separate regional experiments address the possibility that the global effect is only a regional allocation effect. They do not impose a sector-neutral portfolio on the original global test.

For benchmark strategies, rank stocks on book-to-market, prior twelve-month return excluding the latest month, and free-float market value. High book-to-market and high momentum define the preferred value and momentum deciles; low market value defines the preferred size decile. The volatility rank uses total historical volatility, not the residual standard deviation from a factor regression. Trading costs are ignored throughout. Although the longer signal is expected to reduce turnover relative to a one-month volatility signal, the paper does not provide a complete turnover series or a net-cost capacity analysis.

The equal-weighted average of all universe stocks is the market benchmark in the regressions. It is not a capitalization-weighted FTSE total-return index. The authors state that capitalization-weighted results are similar, but do not display them. Replacing the benchmark while expecting the published beta and alpha estimates to remain unchanged would be an incorrect replication target.

## Performance measurement and inference

For every decile, compute the time-series mean and standard deviation of subsequent monthly excess log returns. Annualized means and volatilities under conventional scaling are $12\overline r_d$ and $\sqrt{12}s_d$; the annual Sharpe ratio is their ratio. Annualization assumes that the chosen monthly scaling is appropriate. Serial dependence would affect inference and long-horizon risk even when the table is presented using those scaling conventions.

Equation 1, visually checked on PDF page 6, compares two Sharpe ratios using the Jobson–Korkie test with Memmel's correction:

$
z=\frac{SR_1-SR_2}{\sqrt{\frac{1}{T}\left[2(1-\rho_{12})+\frac{1}{2}\left(SR_1^2+SR_2^2-SR_1SR_2(1+\rho_{12}^2)\right)\right]}}.
$

Here $T$ is the number of observations and $\rho_{12}$ is the correlation between the two portfolio-return series. Sharpe ratios supplied to this statistic must use the same observation frequency as $T$; annualized table ratios cannot simply be inserted into a monthly-frequency statistic without conversion. The stated reference distribution is asymptotically standard normal. This is not a block bootstrap, a multiple-testing correction, or a general guarantee for heavy-tailed serially dependent returns.

CAPM regressions use monthly portfolio excess returns:

$
r_{d,t}=\alpha_d+\beta_d r_{m,t}+\varepsilon_{d,t}.
$

The expanded specification in Equation 2 adds the authors' size and value factors:

$
r_{d,t}=\alpha_d+\beta_d r_{m,t}+s_dSMB_t+h_dHML_t+\varepsilon_{d,t}.
$

SMB is the return difference between the smallest 30% and largest 30% of stocks. HML is the corresponding high-minus-low book-to-market spread between the outer 30% groups. Global and regional factors are constructed from the relevant universe. They are Fama–French-equivalent factors defined by this study, not necessarily the downloaded academic factors constructed with their usual joint size/value sorting procedure.

The paper reports significance from the regressions in the ordinary manner; it does not supply a detailed heteroskedasticity/autocorrelation adjustment recipe. It therefore supports the reported historical t-statistics, not a claim that a particular modern robust estimator has been reproduced. In a fresh implementation, report ordinary estimates for reconciliation and separately label any HAC or bootstrap sensitivity test as an extension.

## Main global evidence

Table 1, PDF page 17, gives the central annualized results. The table's negative values and column alignment were checked in the rendered PDF because raw text extraction displaces many entries.

| Statistic | D1: low volatility | D10: high volatility | D1 minus D10 | Equal-weighted universe |
|---|---:|---:|---:|---:|
| Excess log return | 7.3% | 1.4% | 5.9% | 6.0% |
| Standard deviation | 10.1% | 27.5% | 23.7% | 15.0% |
| Sharpe ratio | 0.72 | 0.05 | Not reported in that row | 0.40 |
| CAPM beta | 0.56 | 1.58 | −1.02 | 1.00 |
| CAPM alpha | 4.0% | −8.0% | 12.0% | Benchmark |
| Alpha t-statistic | 3.1 | −2.6 | 3.0 | — |
| Maximum drawdown | −26% | −86% | Not reported | −38% |

The intermediate deciles show a generally rising realized volatility and falling Sharpe ratio. Average returns alone have a much weaker ordering: D3, for example, earns 8.0%, exceeding D1. Thus the result does not say that ordering stocks by volatility perfectly orders their subsequent returns. It says that high risk is not adequately compensated and the extremes differ sharply in risk-adjusted performance.

The low-volatility portfolio's realized volatility is about 67% of the universe's, a roughly one-third reduction. Its beta of 0.56 means that comparing its 7.3% return with the full-risk universe understates its positive CAPM intercept. Conversely, the low-minus-high portfolio is strongly short market beta. Its 12% alpha is therefore not a 12% market-neutral cash return and cannot be treated as such in a capital-allocation calculation.

The D1 Sharpe improvement has a reported comparison statistic of 2.2; the D10 shortfall has a statistic of −2.7. D1 underperforms the market by 1.1% in up months and outperforms by 1.8% in down months. D10 has the reverse asymmetry: +1.4% in up months and −2.9% in down months. These rows are relative performance conditional on market direction, not the standalone total return in those months. Up months occur 59% of the time and down months 41%, so comparing conditional magnitudes without their frequencies would be misleading.

The maximum-drawdown result is consistent with lower exposure, but is sample-path dependent. D1's −26% remains a substantial equity drawdown; a lower historical maximum does not create a contractual loss floor. Figures 1 and 2 on PDF page 20 plot the Sharpe and beta relationships. Their theoretical reference lines illustrate the anomaly; they are not independently estimated investment strategies.

## Stability across time and regions

Table 2 splits the global sample. In January 1986–December 1995, D1 has 5.9% excess return, 11.9% volatility, Sharpe 0.49 and alpha 2.9%. The universe has 4.4% return, 15.8% volatility and Sharpe 0.28. The D1–D10 alpha spread is 6.5%. In January 1996–January 2006, D1 has 8.7% excess return, 8.0% volatility, Sharpe 1.09 and alpha 5.7%, versus a universe Sharpe of 0.53. The alpha spread reaches 19.8%. The effect is not visibly shrinking within these two historical subsamples, but that is not evidence about post-publication performance.

Regional results in Table 3 are:

| Region | D1 return | D1 volatility | D1 Sharpe | Universe Sharpe | D1–D10 CAPM alpha |
|---|---:|---:|---:|---:|---:|
| United States | 6.9% | 12.0% | 0.58 | 0.47 | 13.8% |
| Europe | 6.0% | 12.4% | 0.49 | 0.28 | 10.2% |
| Japan | 5.1% | 15.2% | 0.34 | 0.18 | 10.5% |

US low-volatility stocks actually earn less than their universe's 8.1% excess return. This is a particularly clear example of the paper's risk-adjusted claim. At the other extreme, Japanese D10 return is −2.3% with 33.0% volatility and Sharpe −0.07. The regional spread t-statistics are 2.3, 2.9 and 2.5 for the United States, Europe and Japan respectively.

The global portfolio avoids Japan during its late-1980s bubble and avoids technology/media/telecom exposures during the later bubble. It tends to favor utilities and real estate, although sector composition changes. Regional persistence shows that Japan avoidance alone does not explain the whole result. It does not establish that sector composition, interest-rate sensitivity, quality or every omitted characteristic is irrelevant.

## Separating volatility from other characteristics

Table 4 compares standalone sorts. The global size spread has only −0.3% CAPM alpha; value has 6.0%; momentum has 14.3%; volatility has 12.0%. The absence of a substantial size premium is specific to this large-cap universe. Momentum's preferred decile has Sharpe 0.69, slightly below the low-volatility decile's 0.72. These in-sample comparisons share the same sample and do not constitute a tournament with a held-out winner.

Table 5 reduces the global volatility alpha spread from 12.0% to 8.1% after size/value adjustment. D1 alpha falls from 4.0% to 2.8%; D10 improves from −8.0% to −5.4%, with rounding explaining the displayed spread arithmetic. Regional adjusted spreads are 7.0% for the United States, 7.4% for Europe and 9.8% for Japan. The authors infer that conventional exposures account for part, but not all, of the effect. Alpha remains conditional on the chosen factor model.

Because one full-sample regression treats exposures as constant, Section V also uses conditional sorts. Each month, first divide stocks into five quintiles of a conditioning characteristic. Within each quintile, form ten volatility deciles. Combine the five corresponding volatility deciles to produce portfolios balanced across the conditioning groups. Repeat separately for book-to-market, market value and momentum. This balances coarse characteristic-group membership at formation; it is not exact neutrality of every continuous characteristic or a regression beta.

Table 6 reports global CAPM alpha spreads of 11.1% after conditioning on value, 12.2% after size, and 8.9% after momentum. Regional spreads after value/size/momentum conditioning are 12.7%/11.6%/9.5% in the United States, 9.7%/9.2%/6.4% in Europe, and 6.6%/10.2%/10.1% in Japan. Momentum conditioning attenuates the global and European effect most among these tests, but does not eliminate it. Running the conditioning exercise after calculating a full-sample average score would introduce look-ahead and would not reproduce the procedure.

## Further robustness and mechanisms

Table 7 replaces three-year volatility with one-year weekly volatility. The global alpha spread is 11.2%; the US spread is 14.5%, Europe 11.7%, Japan 7.1%. This shows that the result is not unique to exactly three years, while its magnitude and regional behavior do depend on the horizon.

Regional beta sorts use three years of weekly observations. Their alpha spreads are 9.3% for the United States, 7.5% for Europe and 3.8% for Japan, below the corresponding volatility-sort spreads. Conditioning first on beta and then sorting volatility leaves spreads of 4.4%, 7.1% and 6.9%. These exercises support incremental information in total volatility; they do not prove that a residual-volatility strategy with every other exposure hedged will earn those amounts.

The proposed explanations are hypotheses. Borrowing restrictions prevent investors from scaling a low-volatility portfolio to their desired absolute risk, allowing risky shares to be expensive. Decentralized asset allocation gives equity managers a benchmark-relative incentive to buy high-beta stocks, especially when flows reward performance in rising markets. Behavioral portfolio theory suggests that some individuals use equities as a chance at exceptional wealth and overpay for lottery-like payoffs. The tests do not separately estimate demand curves or quantify the premium attributable to each channel.

A volatility of two-thirds of the market requires approximately 1.5 times exposure to match market volatility under a constant-scaling calculation. This arithmetic assumes unchanged portfolio covariance, financing and execution. The paper also suggests shifting a balanced allocation from 50% traditional equities/50% bonds toward 70% low-risk equities/30% bonds. That is an illustration of including low-risk stocks in strategic allocation, not a demonstrated universally optimal 70/30 policy. Bond duration, stock–bond correlation and liability structure still matter.

## Implementation checks that follow from the design

Three distinctions are useful when reconciling a backtest. First, decile portfolios are equal weighted independently. For an uneven universe, averaging the ten decile returns without adjusting for their constituent counts may differ slightly from the equal-weighted universe. A long D1/short D10 spread also requires a declared capital convention: the paper reports the difference between two fully invested leg returns, not an automatically funded return on one unit of net capital. Its 23.7% volatility is compatible with correlated legs whose individual volatilities are 10.1% and 27.5%; subtracting those standard deviations would be wrong.

Second, maximum drawdown and mean log return are different summaries. A log-return time series must be accumulated consistently before finding a peak-to-trough percentage loss. Summing percentage drawdowns, or treating an annualized mean log return as the exact arithmetic annual return, changes the quantity. The paper's drawdown values should be reconciliation targets, with any alternative accounting convention labeled explicitly.

Third, the conditioning sorts can become thin. Five conditioning groups followed by ten volatility groups create fifty cells at every formation date. The global sample is large enough for this to be feasible, but a regional cell can contain far fewer names. Record cell counts, tie-breaking and eligibility changes and test whether the equal-combination rule inadvertently changes effective single-name concentration. The source does not publish a minimum cell-size safeguard, so adding one would be a robustness variation rather than a recovered author parameter.

## What a beta hedge would change

The published D1-minus-D10 return is not beta neutral. A simple diagnostic, derived here from Table 1, is to add approximately 1.02 units of market excess return to offset its estimated beta of −1.02. Under the same linear regression fit, the resulting return series has approximately zero in-sample market beta and retains the original intercept. Its realized mean, volatility, gross exposure and financing requirements are different from those of the raw spread. The paper does not report this overlay as a separately costed strategy.

This distinction prevents two implementation errors. First, a positive regression alpha does not tell the allocator how much capital must support the stock legs and hedge. Second, the estimated hedge is not guaranteed to remain neutral out of sample: beta estimates, constituent weights and covariances change. A live hedge based on rolling prior data would need its own estimation window and lag, which are not supplied for an overlay in the source.

The low-volatility long-only result answers a different question and can be useful without taking the high-volatility short leg. Its historical 0.72 Sharpe ratio is calculated on the long portfolio's own risk, whereas the 12% intercept spread combines both endpoints. Evidence that the short endpoint is especially unattractive can dominate the spread even if an investor cannot borrow those securities economically. Report the long-only opportunity and the long/short anomaly separately when using these findings for allocation.

## Reproduction boundary and practical takeaway

A faithful first reproduction should preserve historical membership, trailing weekly signal windows, next-month holding returns, equal weighting, local excess log returns, monthly rebalancing, custom factors and the separate regional universes. Reconcile Table 1 before adding costs, sector controls or a volatility target. Check that the decile beta differences reproduce the spread's negative beta and that conditional up/down rows are interpreted relative to the universe. Maintain an explicit ledger of the unresolved end month, accounting lags, eligible-history rule, missing returns, delistings, rounding and weekly calendar choices.

A production extension should then measure turnover, taxes where relevant, stock-borrow availability for the short leg, market impact, currency-hedging costs, leverage financing, concentration and benchmark-relative drawdowns. These are proposed extensions, not results reported by the authors. A net strategy with constraints can be materially different from the gross characteristic portfolios.

The source supports a strong historical challenge to equating higher stock volatility with better expected compensation. It provides a reproducible sorting architecture and multiple checks against familiar confounds, while leaving important database details and implementation costs unspecified. Its most useful implication is to evaluate low-risk equities at the asset-allocation level, where their lower beta can be recognized, rather than discarding them because an unlevered equity mandate demands market-like absolute returns.
