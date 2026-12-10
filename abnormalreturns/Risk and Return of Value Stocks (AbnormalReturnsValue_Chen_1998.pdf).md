# Risk and Return of Value Stocks

Nai-fu Chen and Feng Zhang, *Journal of Business* 71(4), October 1998, pp. 501–535. DOI: 10.1086/209755.

Source: [AbnormalReturnsValue_Chen_1998.pdf](<../../Finance/AbnormalReturnsValue_Chen_1998.pdf>). All 37 PDF pages were read, including the article's fourteen tables, figure, footnotes, and references. Printed page 501 is PDF page 2; article page references below use printed numbering.

## Why this matters

High book-to-market stocks need not represent the same economic condition in every market. A cheap, small company in a mature economy may be a distressed former winner, whereas a relatively cheap company in a rapidly expanding market may still have positive growth prospects. Chen and Zhang compare six markets to investigate whether differences in the value premium align with differences in financial leverage, dividend cuts, and earnings uncertainty.

The paper is useful for interpreting a value portfolio's fundamental exposures and for questioning whether an accounting ratio carries a stable meaning across countries. Its results are historical associations, not an identified equilibrium risk premium or a prospective trading forecast. In particular, several explanatory risk measures use full-sample outcomes. They cannot be copied directly into a live signal without replacing them with estimates based on information available at formation.

## Contribution and hypothesis

The authors compare the United States, Japan, Hong Kong, Malaysia, Taiwan, and Thailand. Their primary hypothesis is that small, high-book-to-market firms have greater structural risk than large, low-book-to-market firms, and that the associated return difference is larger where the structural-risk gap is larger. They use dividend-cut frequency as a distress proxy, debt relative to market equity as financial leverage, and the time-series standard deviation of portfolio earnings/price as earnings uncertainty.

This differs from estimating loadings on explicitly specified macroeconomic shocks. The paper asks which firm characteristics could make securities respond differently to the same economic forces. Size and book-to-market are treated as reduced-form risk proxies, and the three proposed fundamentals are intended to give them more direct economic interpretations.

The distinctive empirical contribution is a common set of structural measures across six countries and a normalized portfolio-level cross-sectional comparison. The authors do not derive a stochastic discount factor, estimate a market price of each underlying shock, or demonstrate that the proposed characteristics are sufficient statistics for marginal utility exposure. Their conclusion favors risk compensation over naive extrapolation, but the design does not uniquely separate those explanations.

## Data and sample periods

U.S. monthly prices and returns for NYSE and AMEX stocks come from CRSP, with accounting information from Compustat. The U.S. sample does not include Nasdaq in the stated design. Non-U.S. return and accounting data come from the Pacific-Basin Capital Markets databases.

| Market | Return sample |
|---|---|
| United States | July 1970–December 1993 |
| Japan | July 1976–December 1993 |
| Hong Kong | July 1981–December 1993 |
| Malaysia | July 1977–December 1993 |
| Taiwan | July 1976–December 1993 |
| Thailand | July 1978–December 1993 |

All stocks with required information in the respective database are eligible. The exact security filters, point-in-time database vintages, link procedures, delisting-return handling, and coverage of failed companies are not documented sufficiently for an exact code-level reconstruction. The six markets have different observation windows, so their long-run comparisons are not a matched-calendar experiment.

Most return results are in local currency; tables also report all-stock returns in U.S. dollars. Currency conversion is relevant to the cross-country market-growth comparison, but the paper does not construct a currency-hedged strategy or report hedging costs. Nor does it model transaction costs, borrow fees, market impact, short-sale constraints, or investability restrictions in the individual markets.

## Annual formation and portfolio definitions

Portfolios are formed at the end of June each year, with formation-year returns measured July through the following June. Size is June market capitalization. The main text describes book equity from a fiscal year ending between June of the previous year and May of the current year; table notes refer more compactly to prior fiscal-year book equity and prior December market equity. A replication must resolve that fiscal-year convention against the database calendar, especially for Japanese March-year-end firms. The source does not document publication-date lags for every statement, so the use of a recently completed fiscal year should not be assumed free of reporting-delay concerns.

The book-to-market ratio divides the designated book equity by December market equity before formation. Stocks with negative book equity are excluded from book-to-market portfolio formation. However, a stock selected with positive equity is retained in pre- and postformation analyses even if its book equity is negative in those other years. Conditioning those analyses on positive equity every year would change the selected cohort.

Tables 1–6 have three panels. Panel A forms five equal-count size groups, reporting value-weighted returns. Panel B forms five equal-count book-to-market groups among positive-equity firms, again value weighted. The all-stock populations can differ between panels because requirements differ. The value premium in Panel B is the highest-minus-lowest book-to-market quintile return; it is distinct from the combined small-value-minus-large-growth spread used later.

For the United States and Japan, Panel C forms nine jointly classified portfolios. Book-to-market uses one-third and two-thirds breakpoints. Large U.S. firms exceed the cutoff identifying the largest two-ninths of NYSE stocks; small firms fall in the smallest four-ninths of NYSE stocks, with a middle category between them. Japan uses the same size fractions based on its own sample. The unusual asymmetric size cuts must be preserved; these are not the familiar median-size and 30/70 book-to-market factor sorts.

For Hong Kong, Malaysia, Taiwan, and Thailand, the smaller samples lead to four portfolios: high versus low book-to-market at the median, and large versus small size at the largest-one-third cutoff. The resulting groups include $S.H$, $S.L$, $B.H$, and $B.L$. The combined value effect is $S.H-B.L$ and mixes size with valuation. It should not be called a pure size-neutral HML factor.

For a cohort formed in year $t$, define event year $i=0$ as July $t$ through June $t+1$, with $i=-3,-2,-1$ before formation and $i=1,2,3$ afterward. Cohort composition remains fixed apart from entries and exits from the available universe; group membership is not re-sorted separately within its seven-year history. Figures and tables average corresponding event-year outcomes across formation cohorts. Overlapping cohort histories require dependence-aware inference; the complete implementation of every correction is not supplied.

## Basic return evidence

Panel B's high-minus-low book-to-market monthly spreads are:

| Market | Monthly spread | t-statistic |
|---|---:|---:|
| United States | 0.931% | 3.11 |
| Japan | 0.893% | 3.22 in Table 2 |
| Hong Kong | 0.741% | 1.80 |
| Malaysia | 1.074% | 2.59 |
| Taiwan | 0.330% | 0.38 |
| Thailand | −0.079% | −0.15 |

The discussion gives Japan's t-statistic as 2.22, inconsistent with the table's 3.22. The table supports the reported significant Japanese premium; the discrepancy should remain visible rather than being silently harmonized. Hong Kong's evidence is weaker than a blanket claim of significance at 5% would imply.

Size spreads also vary. Small-minus-large quintile monthly returns are 0.602% in the United States, 0.785% Japan, 3.150% Hong Kong, 2.231% Malaysia, 0.630% Taiwan, and 1.301% Thailand. Taiwan's t-statistic is only 0.83. These are arithmetic monthly return spreads, not annual compound returns. Multiplying by twelve would be an arithmetic annualization and should not be presented as a realized compound investment result.

The combined $S.H-B.L$ effect is particularly persistent in the United States. Its monthly spread is 0.875% in formation year, followed by 0.766%, 0.870%, and 0.987% in the next three event years, with t-statistics approximately 2.99, 2.86, 3.27, and 3.78. Its preformation spreads are negative: −1.423%, −1.893%, and −0.831% per month. This is consistent with a cohort of past relative losers subsequently earning more, though sorting on price-based characteristics mechanically relates selection to past performance.

Japan's corresponding formation and later spreads are 0.710%, 0.389%, 0.436%, and 0.197%, becoming statistically unreliable. Hong Kong and Malaysia also exhibit less persistence, while Taiwan and Thailand do not show a reliable positive combined effect. Figure 1 displays these seven-year cohort patterns. It is descriptive event-time evidence, not an independently held-out evaluation of a tuned allocation rule.

## Profitability and three proposed risk measures

Tables 7–12 compare $S.H$ with $B.L$ before, during, and after formation. Portfolio earnings, equity, assets, and debt are aggregated across constituents before forming ratios, rather than averaging individual ratios. Most statistics are value-oriented aggregate measures, but dividend-cut frequency is a simple count fraction.

Return on assets is operating income before interest and taxes for the relevant year divided by prior-year assets. Return on equity is equity earnings divided by prior-year book equity. Earnings/price is fiscal-year equity earnings divided by preceding December market equity. Low ROE need not imply low operating ROA: high debt costs can depress equity profitability without equally weak operating returns. The paper finds consistently lower ROE for $S.H$ across countries, but ROA patterns are mixed, including the opposite ranking in Taiwan.

### Earnings uncertainty

For each event year $i$, calculate each formation cohort's aggregate earnings/price, then take its time-series standard deviation across formation years $t$:

$
SEP_{p,i}=\operatorname{sd}_{t}\left(\frac{Earnings_{p,t+i}}{MarketEquity_{p,t+i-1}}\right).
$

The denominator timing is prior December and the numerator is the subsequent fiscal-year earnings described in the tables. SEP is not individual-stock residual return volatility, analyst disagreement, a rolling earnings forecast error, or a cross-sectional standard deviation within one portfolio. It is an ex-post measure of the variability of aggregate earnings per invested currency unit.

Because the calculation uses the sample's formation years and realized earnings, it is not fully available to an investor at the beginning of the sample. It also combines economic earnings variation with changes in cohorts and price denominators. A production strategy would need an explicit historical estimation window and information lag, neither supplied as a live SEP rule here.

### Financial leverage

LEV is book debt divided by market equity, averaged across the relevant formation observations, using nonfinancial firms only. Financial companies are not globally excluded from all portfolios, but their leverage is excluded from this measure because debt has a different business interpretation. This creates a denominator-population distinction that a reproduction must preserve.

Market equity appears in both leverage and book-to-market. Their close correlation can therefore reflect common denominators as well as common underlying economic risk. The paper acknowledges proxy overlap but does not identify how much of the association is mechanical.

### Distress through dividend cuts

DIV is the number of firms reducing dividends by at least 25%, divided by the total number of firms in the portfolio in the preceding year. The count is not value weighted. A 25% threshold is used instead of the 50% threshold in earlier research because very large dividend cuts are sparse in the rapidly growing markets. The source does not specify every treatment of nonpayers, zero initial dividends, special distributions, or missing dividend records. Those details matter for literal implementation and log transformations downstream.

## Magnitudes of fundamental differences

In the U.S. formation year, $B.L$ has SEP 0.028, LEV 0.410, and DIV 0.027; $S.H$ has 0.175, 3.560, and 0.135. The table's $S.H/B.L$ ratios are approximately 6.25, 8.68, and 4.93. A DIV value 0.135 means 13.5% of firms cut dividends by the specified amount, not a 13.5% average dividend reduction. A leverage value 3.560 means debt is 3.56 times market equity, not debt/assets of 356%.

The U.S. ROE contrast is 4.0% for $S.H$ versus 18.9% for $B.L$, while operating ROA is 9.2% versus 21.5%. Japanese formation-year SEP and leverage ratios are both about 1.86, with a dividend-cut ratio about 4.10. Hong Kong has especially large earnings-uncertainty differences, a SEP ratio about 9.37, alongside leverage and dividend-cut ratios 3.38 and 2.44.

The gaps are generally smaller in Taiwan and Thailand. Taiwan's formation SEP, leverage, and DIV ratios are approximately 1.76, 2.28, and 1.75. Thailand's are 1.40, 2.00, and 0.847. Thailand is the explicit exception where the small-value group has a **lower** dividend-cut fraction than large growth in formation year. Therefore the paper does not establish that every proposed risk statistic is greater for value in every market.

Postformation relative-risk ratios tend to decline, especially outside the United States, while U.S. differences remain substantial. This parallels the return persistence pattern but is conditional on surviving stocks and available outcomes. It is not direct evidence that a marginal investor is compensated by a fixed price of each risk dimension.

## Cross-country portfolio regression: exact normalization

Section III uses 34 observations: nine portfolios each for the United States and Japan, and four each for the remaining markets. Each observation is a portfolio's time-average return and characteristics, evaluated separately for event years zero through three. These are not thousands of independent monthly observations in one pooled forecasting regression.

The objective is to explain within-country return dispersion, not differences in market-average returns across countries. For country $c$ and portfolio $p$, normalize the mean return by subtracting the simple average across that country's portfolios and dividing by their cross-sectional standard deviation:

$
z^R_{p,c}=\frac{\bar R_{p,c}-\operatorname{mean}_{q\in c}\bar R_{q,c}}{\operatorname{sd}_{q\in c}(\bar R_{q,c})}.
$

Transform size and book-to-market by logs. Also log DIV, LEV, and SEP; CAPM beta remains a beta before normalization. Studentize each explanatory variable within country in the same way. The exact handling of zero DIV or nonpositive ratios before taking logs is not specified, so any floor or exclusion is a reproduction choice to disclose.

Market beta is a post-ranking estimate from monthly portfolio excess returns regressed on market excess returns over the whole available sample. This is another full-sample characteristic, not an out-of-sample forecast. Pool the 34 normalized observations in regressions such as

$
z^R_{p,c}=a+b_\beta z^\beta_{p,c}+b_Dz^{\log DIV}_{p,c}+b_Lz^{\log LEV}_{p,c}+b_Sz^{\log SEP}_{p,c}+e_{p,c}.
$

Within-country centering eliminates country-level means, but does not make the six countries contribute equal numbers of observations: the United States and Japan each contribute nine while the others contribute four. Country normalization also induces dependencies among portfolios. Table 13 says t-statistics are adjusted for covariance of cross-sectional residuals; it does not provide a full estimation algorithm for reproducing that covariance correction.

The reported fit column is labeled $R^2$, yet some simple specifications have negative values, which ordinary in-sample OLS $R^2$ with an intercept cannot have. Its numerical behavior is consistent with an adjusted fit statistic. A reproduction should determine that convention rather than assume all printed values are raw explained-variance fractions.

## Regression findings and what they establish

At formation, normalized book-to-market correlates 0.94 with leverage, while size correlates −0.61 with dividend-cut frequency. Return correlates 0.65 with book-to-market, 0.69 with leverage, 0.61 with SEP, and 0.56 with DIV. These high correlations explain why individual coefficient significance changes substantially when proxies are included together.

Table 13 Equation A, using beta, size, and book-to-market, has reported fit 0.458 in event year zero and 0.441 in year one. Formation-year book-to-market coefficient is 0.59, $t=2.95$, while size is −0.30, $t=-1.28$, and market beta is −0.03, $t=-0.14$. A positive book-to-market coefficient in this normalized portfolio cross-section is not itself a priced HML-factor beta.

LEV alone gives coefficient 0.69, $t=3.29$, fit 0.461 in formation year. SEP alone gives 0.61, $t=2.59$, fit 0.354. In year one, SEP's coefficient is 0.74, $t=3.85$, fit 0.537. DIV alone has formation coefficient 0.56, $t=2.58$, fit 0.296, but loses much of its association by year three.

Equation E combines beta and the three proposed fundamentals. Reported fits are 0.478 and 0.515 in the first two event years, comparable to or above the size/book-to-market specification. But simultaneous formation-year coefficients are DIV 0.06, $t=0.27$; LEV 0.47, $t=2.10$; and SEP 0.29, $t=1.01$. Thus “the three fundamentals jointly explain the spread” does not mean each retains independent statistical significance.

When every variable enters Equation L, formation-year book-to-market remains 0.69 but its t-statistic falls to 1.23; size is −0.28, $t=-0.76$, and none of the individual proposed fundamentals is significant. Reported fit is 0.499. This is consistent with highly overlapping proxies and limited cross-sectional information. It is weaker evidence than a definitive demonstration that fundamentals causally subsume size and value.

Alternative normalizations based on log portfolio-to-market ratios or division by within-country ranges reportedly give similar conclusions. Complete numerical alternative tables, code, standard-error routines, and model-selection uncertainty are not supplied. The many correlated specifications should be viewed collectively rather than counting each as an independent test of risk compensation.

## Market growth and the six-country comparison

Table 14 defines a country's combined value effect as its mean $S.H-B.L$ return divided by the standard deviation of market excess returns. This is not the spread's Sharpe ratio, because the denominator is market volatility rather than spread volatility. Values are 0.192 United States, 0.137 Japan, 0.108 Hong Kong, 0.092 Malaysia, 0.033 Thailand, and −0.007 Taiwan.

The normalized value effect correlates −0.854 with the small-value portfolio's average excess return over the three preformation years, and −0.977 with average U.S.-dollar market return. It correlates 0.840 with the log relative DIV measure, 0.676 with relative leverage, 0.610 with relative SEP, and 0.817 with the mean of those three log ratios. The summary measure is an equal average chosen for simplicity, not an estimated optimal risk index.

This comparison has only six country observations and uses different sample start dates. Realized market return is a proxy for market growth, not a direct measure of ex-ante expected GDP growth or corporate investment opportunities. Endogenous price denominators, omitted country institutions, sample selection, and common return components can contribute to the correlations. Their large numerical values do not identify a causal effect of economic growth on the value premium.

As a check, replacing value-weighted market returns with equal-weighted returns still gives a negative correlation, −0.924. The authors also distinguish expected growth from realized market performance: even a market expected to grow rapidly can realize large high-beta versus low-beta return differences. The paper's interpretation is that value stocks are less exceptional in their distress and uncertainty in those expanding markets, not that a strong market mechanically eliminates every possible value strategy.

## Reproduction priorities and practical interpretation

Reconstruct each country's annual formation universe and original fiscal-year book-equity convention first. Preserve negative-equity selection only at formation, the asymmetric size cuts, value weighting, local-currency return units, and fixed cohort histories. Then compute aggregate financial ratios and the non-value-weighted dividend-cut frequency. Matching descriptive Tables 1–12 should precede any attempt to reproduce the normalized 34-observation regressions.

For the regression stage, distinguish across-time SEP from within-country standardization, retain the full-sample post-ranking beta convention, and document the handling of zero dividend cuts and missing outcomes. Replicate the table's reported fit and residual-covariance adjustment before attributing coefficient differences to economic changes. A live implementation would require newly specified rolling SEP and beta windows, historical publication lags, and costs; the article supplies no such backtest.

The most useful takeaway is that the fundamental meaning of “value” depends on the market and cohort. In these samples, small-value portfolios often combine weak equity profitability, substantial leverage, dividend distress, and uncertain earnings, and the return effect is more persistent where those gaps remain large. This provides a coherent risk interpretation to investigate. The evidence remains descriptive and proxy based; it does not settle the risk-versus-mispricing debate or prove a universal return premium for every high-book-to-market stock.
