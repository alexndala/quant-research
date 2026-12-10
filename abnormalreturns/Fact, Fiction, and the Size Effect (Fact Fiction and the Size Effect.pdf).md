# Fact, Fiction, and the Size Effect

Ron Alquist, Ronen Israel, and Tobias Moskowitz, *The Journal of Portfolio Management* 45(1), Fall 2018, pp. 3–30. [Source PDF](<../../Finance/Fact Fiction and the Size Effect.pdf>). The local 30-page file includes a cover, blank branding page, article, references, and disclosures. PDF pages coincide with the printed article page labels from p. 3 onward. This note covers the complete document and its 24 exhibits. It distinguishes the authors' new descriptive tests from findings they attribute to earlier research.

## Why this matters

A small-cap allocation, a size risk exposure, an illiquidity exposure, and a quality-controlled small-stock strategy are different objects. This paper argues that treating them all as evidence for a strong unconditional size premium obscures what produces returns and what can actually be traded. A factor can be useful for describing a manager's exposures even when it is a weak source of standalone expected return.

The headline conclusion is conditional rather than simply anti-small-cap. Conventional size portfolios have weak market-adjusted returns, substantial dependence on microcaps and January, and limited robustness across measures and markets. Other factors often work better inside small-cap universes, and controlling for quality can substantially strengthen a conditional size effect. Those findings can justify particular small-stock selections without establishing a general premium from buying small companies indiscriminately.

The article combines a literature reassessment with transparent factor-return comparisons, alternative size definitions, seasonal splits, international and cross-asset tests, microcap exclusions, liquidity regressions, trading-cost evidence, and quality controls. Its most useful contribution is to separate these experiments and prevent one result from being used as evidence for a different proposition.

## Main hypotheses and research design

The authors test whether size is strong relative to other anomalies; persists after its discovery; survives non-price definitions; exists outside January; generalizes internationally or to other asset classes; survives removal of tiny firms; adds return beyond liquidity; and becomes more informative after controlling for quality. These are robustness and spanning tests, not a single structural causal model of firm size.

Most U.S. results use monthly factor returns from Kenneth French's data library. The paper uses its market, size, value, momentum, and profitability series, as well as returns for long and short legs and size-conditioned versions where available. Betting-against-beta and some customized stock portfolios come from AQR's data library. International stock tests use Worldscope and an MSCI stock universe. Several trading-cost estimates and broader quality results are imported from related papers, rather than completely re-estimated from raw trades in this article.

Three U.S. time windows must be kept separate: January 1936–December 1975, corresponding to the original Banz study; July 1926–December 2017, the long available return sample; and January 1976–December 2017, a post-original-sample window. The last is not identical to a postpublication window because Banz's article was published in 1981. The authors explicitly discuss strong returns in 1976–1986, so interpreting all of 1976 onward as arbitrage after public discovery would be incorrect.

The article reports arithmetic mean returns, standard deviations, t-statistics, Sharpe ratios, CAPM alphas, and alpha-to-residual-volatility information ratios. U.S. full-sample tables annualize monthly returns and risk; conventional reconstruction uses $12\bar f$ and $\sqrt{12}s_f$. The source does not fully specify serial-correlation corrections, heteroskedasticity-robust standard-error choices, or lag lengths for all tables. Seasonal tables explicitly report monthly return and alpha levels, so their units must not be confused with annual figures elsewhere.

## Portfolio definitions and regressions

The conventional SMB is built from six size-by-book-to-market portfolios. Small and big are separated using NYSE size breakpoints, and each side averages value and growth subdivisions. The separate extreme-size strategy is long the smallest size decile and short the largest, again using NYSE breakpoints. A half-universe spread and an extreme-decile spread have materially different volatility, beta, microcap concentration, and trading costs.

The primary risk adjustment is

$
f_t^{\mathrm{size}}=\alpha+\beta_m M_t+\epsilon_t,
$

where $M_t$ is market excess return. Because small stocks can have higher market exposure than large stocks, a positive raw long–short return need not be a positive CAPM alpha. Nonsynchronous trading motivates an extension,

$
f_t^{\mathrm{size}}=\alpha+\beta_0M_t+\beta_1M_{t-1}+\epsilon_t.
$

A lag coefficient can capture delayed incorporation of market-wide information. It is not itself a measured transaction cost and should not be subtracted from realized returns as if it were a fee. Its effect is on the estimated benchmark exposure and resulting abnormal-return component.

Other specifications add HML, momentum, profitability, investment, quality, or a separately constructed liquidity factor. Because size is the dependent variable, SMB is excluded from the right-hand side even when the paper uses shorthand labels such as FF3 and FF5. Regressing SMB on a full factor set containing SMB would produce a trivial identity and is not the reported experiment.

Custom portfolios and source-series downloads require different levels of reconstruction. Downloading the contemporaneous factor series approximates the authors' data input. Rebuilding them from current security data additionally requires historical universe membership, delisting returns, accounting lags, breakpoints, weights, rebalancing, and data-vintage decisions. The article does not restate all those inputs. In particular, its brief verbal descriptions should not replace the complete external factor-construction definitions.

## Baseline size premium and comparison with other factors

Exhibit 1, p. 4, reports the original 1936–1975 sample. SMB's annualized mean is 1.9%, volatility 9.8%, mean t-statistic 1.21, and Sharpe ratio 0.19. The extreme-decile spread has a larger 7.1% mean but 25.3% volatility, t-statistic 1.78, and Sharpe 0.28. After market adjustment, SMB alpha is $-0.3\%$ with $t=-0.22$; the decile spread's alpha is 2.5% with $t=0.66$. Neither is reliably positive by conventional tests.

Over July 1926–December 2017, Exhibit 2 gives SMB mean 2.5%, volatility 11.1%, mean t-statistic 2.13, and Sharpe 0.22. The decile strategy has mean 6.1%, volatility 25.6%, t-statistic 2.29, and Sharpe 0.24. CAPM alphas are only 0.9% for SMB, $t=0.86$, and 2.2% for the decile spread, $t=0.89$. The distinction between raw and market-adjusted inference drives much of the paper's argument.

Exhibit 3 compares factors over their longest available samples ending in 2017:

| Factor | Annual mean | Sharpe ratio | Annual CAPM alpha | Alpha t-statistic |
|---|---:|---:|---:|---:|
| Betting against beta | 8.1% | 0.73 | 8.7% | 7.44 |
| Value, HML | 4.6% | 0.38 | 3.4% | 2.73 |
| Momentum | 7.9% | 0.48 | 10.2% | 6.32 |
| Profitability, RMW | 3.0% | 0.39 | 3.7% | 3.68 |
| Size, SMB | 2.5% | 0.22 | 0.9% | 0.86 |

Start dates differ: BAB begins in late 1930, HML and SMB in July 1926, momentum in January 1927, and RMW in July 1963. The authors state that the ranking also holds over the common July 1963–December 2017 window, but do not print a complete matching table. Cross-factor comparisons on different samples are therefore evidence to interpret alongside that stated robustness, not a perfectly controlled same-period contest.

The paper attributes part of the difference between original historical findings and later reconstructions to corrected delisting data. Performance-related delistings were disproportionately small firms and often had negative returns absent from early databases. This is a data-vintage issue: reusing original dates with corrected prices need not reproduce an original publication. The cited negative delisting magnitudes come from prior studies; the article does not hand-collect a new delisting dataset.

## Time variation and what counts as out of sample

Exhibit 5 compares the original sample with 1976–1986, 1987–1996, 1997–2006, and 2007–2017. The strongest decade is 1976–1986, with Sharpe around 0.86. Performance subsequently falls, including a negative following decade and weak later decades. The authors discuss arbitrage, increased small-cap products, shifting institutional demand, profitability shocks, and data mining as possible explanations; the evidence does not uniquely identify their contributions.

For other factors, the defined post-original-sample windows are 1991–2017 for HML, 1990–2017 for momentum, and 1969–2017 for BAB. The authors find continuing positive evidence for those factors while size remains comparatively weak. Notably, SMB's full post-1975 Sharpe is slightly higher than its original-sample Sharpe because it includes the strong 1976–1986 episode. Therefore “all out-of-sample returns fell” would misstate the result.

The article's labels refer to historical research samples, not a prospective model trained once and deployed with frozen data and parameters. It does not provide a conventional machine-learning training/validation/test split. Any replication should preserve the historical windows while distinguishing calendar sample robustness from real-time implementability.

## Alternative size definitions

The authors replace market capitalization with book assets, book equity, sales, property, plant and equipment, and employees, forming analogous extreme-decile spreads. Accounting availability generally limits these comparisons to January 1951–December 2017. They also examine 1976–2017.

Exhibit 7 reports CAPM alpha of approximately 1.8% for market-cap size, $-3.3\%$ for book assets, $-0.8\%$ for book equity, $-5.5\%$ for sales, 1.7% for PP&E, and $-2.1\%$ for employees. Exhibit 8's post-1975 figures are 2.3%, $-7.5\%$, $-2.8\%$, $-9.2\%$, 0.8%, and $-2.6\%$, respectively. Four of the five non-price measures have negative alpha in both displays.

Market cap contains price, whereas these alternatives describe operating or accounting scale. The paper discusses Berk's concern that a return denominator and a market-cap regressor share a lagged price, making size–return correlations difficult to interpret as an effect of economic scale alone. Shared variables do not mechanically guarantee the same correlation under every data-generating process; the important empirical finding is sensitivity to the size definition.

This experiment does not hold all other characteristics constant or establish that book assets, employees, and market cap measure identical economic objects. Different coverage, accounting timing, industry composition, and missingness can matter. The paper's stronger claim is that an unconditional size premium lacks the measurement robustness that one would want before treating generic firm scale as an independent return source.

## Seasonality

The January experiment holds SMB only during January and cash otherwise, compared with holding it outside January and cash in January. The paper shows cumulative return paths and separate monthly regressions. These are conditional calendar samples, not annual portfolios whose monthly Sharpe ratios can be compared without recognizing different exposure time.

For the full long sample, January SMB averages 2.1% in that month with monthly standard deviation 3.2%, mean $t=6.25$, and CAPM alpha 1.9%, $t=5.64$. Non-January mean rounds to 0.0%, with $t=0.32$, and alpha is $-0.1\%$, $t=-0.88$. The positive raw premium is concentrated in January under this construction.

In 1976–2017, January mean falls to 1.0%, with $t=2.39$, and alpha remains 1.0%, $t=2.24$. Non-January mean is 0.2%, $t=1.09$, and market-adjusted alpha rounds to 0.0%, $t=0.27$. Thus the later seasonal effect is weaker but still central to the residual evidence.

Tax-loss selling, year-end rebalancing, cash inflows, and window dressing are discussed explanations from earlier research. This paper does not identify them separately or demonstrate an executable low-cost January arbitrage. Concentrating the entire strategy into a narrow calendar window can raise market impact and capacity problems rather than make the premium easier to harvest.

## International and cross-asset experiments

The developed international stock study covers 24 countries, an MSCI universe, and Worldscope data from January 1984–December 2017. Country SMB portfolios use the stated Fama–French-style construction; regional returns are equal-weighted country averages. The regional groupings are Europe, North America, Pacific, and global, with a separate French global-ex-U.S. series.

No regional CAPM alpha is reliably positive. At country level, the largest positive alpha t-statistic is Austria's 1.89, and 13 of 24 countries have negative point estimates. These tests overlap a period when U.S. size is weak and share global shocks, so they are not 24 statistically independent replications. The authors acknowledge the shared-period limitation.

The emerging-equity test, July 1994–December 2017, uses top and bottom 10% size portfolios, cap weighted and rebalanced annually. Its mean is 3.8%, volatility 14.0%, raw $t=1.31$, and CAPM alpha 3.7%, $t=1.27$. Adding lagged market return reduces the reported alpha to 2.3%, $t=0.80$. Same-period U.S. figures are also weak.

Country-index size uses total national equity-market capitalization, long the smaller half and short the larger half, equal weighting countries within each leg. The developed universe contains 24 indexes from January 1975; the emerging universe contains 25 from January 1988, both through 2017. Means are 1.3% and 0.6%; CAPM alphas are 2.0%, $t=1.68$, and 0.5%, $t=0.81$.

Corporate-bond tests sort issuers by equity-market capitalization and trade their bonds rather than their shares. The U.S. high-yield and investment-grade universes average about 450 and 500 bonds, respectively, over January 1997–December 2017. Extreme deciles are cap weighted with equal weighting of bonds within an issuer. High-yield mean is $-5.2\%$ and CAPM alpha $-8.0\%$, $t=-2.91$; investment-grade mean is 0.5% and alpha $-0.2\%$, $t=-0.25$.

Currency portfolios use GDP to rank country size, trade currencies against the U.S. dollar, and equal weight the smaller versus larger halves. The stated developed sample is 24 currencies from January 1980 and emerging sample 23 currencies from January 1997, ending in 2017. Mean returns are 0.1% and $-1.6\%$, with CAPM alphas 0.2% and $-1.0\%$, neither significant. A caption referring to market cap conflicts with the text's GDP definition; the latter states the actual conceptual construction.

These extensions challenge broad universality, but national GDP, issuer equity value, and a commodity's production weight are not identical economic size concepts. No single failure proves every possible scale-related premium absent. The paper does not fully specify currency hedging, bond-return adjustments, matched benchmark identities, or all cross-asset data filters, limiting exact replication of these tables.

## Microcaps, delayed trading, and costs

The microcap experiment progressively removes the smallest 0%, 1%, 5%, 10%, 20%, and 30% of firms before forming decile spreads. It uses an AQR-built series to maintain consistency across exclusions, rather than mixing it with the downloaded French decile portfolio; the two full-universe series have correlation 0.95. Exhibit 18's baseline mean is 7.2% and alpha 4.3%, different from Exhibit 2 for that reason.

Removing the smallest 5% lowers the mean to 4.1% and alpha to 1.0%. Removing 10% gives mean 2.5% and alpha $-0.3\%$. Removing 20% gives 0.7% and $-1.9\%$. All CAPM-alpha t-statistics remain below conventional significance. The June 2016 illustrative cap cutoffs for removing 1%, 5%, and 10% are \$5.8 million, \$18.8 million, and \$37.3 million. These are one date's nominal breakpoints, not fixed exclusion thresholds for every historical month.

Exhibit 20 relates size to several liquidity measures. The smallest decile has lagged market beta 0.31, $t=8.84$, while the largest has approximately $-0.02$. With an illustrative annual market premium of 5%, the omitted lag exposure corresponds to roughly 1.55% annual benchmark compensation for the smallest decile. That arithmetic concerns abnormal-return attribution, not a reduction in its actual recorded return.

Calibrated market impact from related AQR live-trade research is about 61 basis points for the smallest decile versus 10 for the largest. The authors explicitly note that market value is an input to that cost model, so its monotonic relationship is partly built into the specification. Other measures—TAQ spreads and impact, Amihud-style illiquidity, zero-return frequency, and a modified Roll measure—provide corroborating descriptive evidence. Exact definitions and calibration are delegated to the cited trading-cost work.

The article reports annual SMB trading-cost estimates of about 88 basis points at \$200 million, 152 at \$2 billion, and 240 at \$5 billion. These are strategy- and implementation-specific capacity estimates, not per-trade spreads. They cannot be applied unchanged to every small-cap manager or subtracted from an arbitrary gross factor return without matching turnover and trade construction. The main point is that a modest premium concentrated in illiquid names can be highly sensitive to realistic implementation.

## Liquidity spanning and quality conditioning

For each liquidity proxy, the authors construct a long–short portfolio buying the least-liquid 10% and selling the most-liquid 10%, then regress size on that factor plus contemporaneous and lagged market returns. Sample dates vary by measure, from long historical lag-beta tests to TAQ-based windows beginning in 1993. None of the residual alphas is significantly positive, and the size portfolios have large positive liquidity-factor loadings. Extreme-decile size spreads load more strongly than broader SMB.

For example, SMB alpha against the AQR-impact liquidity factor is $-4.3\%$, $t=-3.05$, with loading 0.51; the extreme-decile spread's alpha is $-7.1\%$, $t=-4.05$, with loading 0.84. Other proxies produce different magnitudes and sometimes positive but insignificant alpha. These are overlapping characteristic portfolios and spanning regressions, not causal proof that liquidity is the only possible mechanism or that a particular liquidity factor is itself fully investable after costs.

The opposite adjustment occurs with quality. Adding market, value, and momentum does little to strengthen size. Adding profitability and investment produces a positive size-alpha t-statistic of 3.02, with profitability driving much of the change. Adding the broader quality-minus-junk factor raises the market-cap size alpha t-statistic from about 0.91 under market/value/momentum controls to 4.84. Non-price size definitions also become substantially stronger, with several quality-controlled alpha t-statistics near or above five.

The mechanism is negative quality exposure: small firms tend to be lower quality, while quality earns a positive average premium in the cited framework. Generic SMB is therefore long a potential conditional size premium and short a quality premium. In regression arithmetic,

$
\alpha_{\mathrm{SMB}}=E[\mathrm{SMB}]-\beta_M E[M]-\beta_QE[Q]-\cdots.
$

If $\beta_Q<0$ and $E[Q]>0$, quality adjustment increases the intercept. That is not free additional return on the original unhedged SMB portfolio. Harvesting a quality-neutral version requires a changed portfolio or hedge, with its own weights, risk, costs, and constraints.

The paper summarizes related evidence that controlling quality improves post-1980s persistence, reduces microcap and January dependence, and uncovers stronger international conditional size returns. It does not reproduce every underlying cross-sort and numerical test. The appropriate interpretation is conditional size evidence, not retrospective validation of the unconditional size portfolio criticized earlier.

## Factor interactions, interpretation, and replication limits

Exhibit 22 shows stronger gross factor performance among small firms: BAB Sharpe 0.85 versus 0.37 in large firms, HML 0.47 versus 0.24, momentum 0.57 versus 0.36, and profitability 0.42 versus 0.25. Both long and short sides operate within the relevant size universe, so these are differences in another factor's premium, not a simple small-minus-big payoff. Exact size neutrality depends on construction; a size bucket alone does not guarantee every residual size characteristic matches perfectly.

Higher gross premiums can support a selective small-stock allocation, but higher costs can offset them. The article does not solve an optimal integrated portfolio or provide exact trading constraints for such a strategy. It also distinguishes a return-predicting factor from an exposure-description factor: SMB may remain useful in explaining managers who explicitly select small-cap mandates or benchmarks, even if its standalone premium is weak.

A faithful replication should preserve data vintages, factor definitions, windows, annualization, calendar conditioning, customized versus downloaded portfolios, and measure-specific samples. It must add documented choices for accounting publication lags, universe and delisting filters, exact breakpoints, missing data, regression covariance estimation, and costs wherever the source omits them. The paper's central result is the joint pattern across those transparent comparisons: unconditional size is weak and implementation-sensitive, while quality conditioning and other factor opportunities create more nuanced reasons to own particular small companies.
