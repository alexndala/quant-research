# The Size Effect Is Primarily a Price Effect

William Kross. *The Journal of Financial Research* VIII(3), Fall 1985, pp. 169–179. [Source PDF](<../../Finance/StockReturn_Kross195.pdf>). The original filename is retained exactly, including `195`; the article itself is dated 1985. The complete eleven-page scan, including the sideways partial-correlation table and references, was inspected. Page references below use printed journal pagination.

## Why this matters

Market capitalization combines price per share and shares outstanding; earnings yield combines earnings per share and price. A relation between returns and either composite can therefore originate in different underlying components. Kross decomposes these measures and finds that nominal share price has the strongest average association with subsequent market-adjusted returns in the studied sample. He argues that much of what is labeled a size effect may reflect a price-related characteristic, possibly trading friction or uncertainty about risk estimates.

The contribution is an empirical decomposition, not proof that stock denomination causes expected returns or that a low-price strategy earns a stable premium. Price associations reverse sign in an important subperiod. The design also uses restrictive survival requirements, year-end earnings that may not yet have been public, and transformations that complicate a literal decomposition of earnings yield. The most useful application is as a diagnostic: inspect a signal’s algebraic components before giving its composite coefficient an economic interpretation.

## Sample and date alignment

The main sample uses NYSE and AMEX stocks with daily CRSP returns and COMPUSTAT accounting data. The broader source interval begins in June 1962 and ends in December 1978. Tests focus on fifteen calendar years, 1964–1978, divided into three five-year blocks: 1964–1968, 1969–1973, and 1974–1978.

A firm must have daily returns throughout an entire five-year block **and the year before that block**. For example, inclusion in the 1969–1973 block requires returns over 1968–1973. Only December fiscal-year-end firms are used. The block samples contain 1,099, 977, and 1,109 firms, respectively. These are block-specific sample counts, not a total number of unique firms or a distinct monthly universe.

Annual EPS before extraordinary items comes from the COMPUSTAT Industrial tapes. Year-end price and shares outstanding come from the quarterly tapes. At the beginning of test year $T$, define

$
MV_{i,T}=P_{i,T-1}S_{i,T-1},\qquad
EY_{i,T}=\frac{EPS_{i,T-1}}{P_{i,T-1}},
$

where $P$ is year-end nominal share price, $S$ shares outstanding, and $EY$ earnings yield. The source does not impose a positivity restriction on earnings; negative earnings are explicitly handled later through a transformation.

The requirement for a complete subsequent five-year return history selects firms using future availability and can create survivorship bias. Year-$T-1$ annual earnings are also not necessarily known at the beginning of $T$. The author acknowledges that some earnings-yield results may capture responses to fourth-quarter earnings announced during the test year. Consequently, these accounting signals are not demonstrably point-in-time tradable as constructed. The paper does not give exact earnings release dates or reporting lags.

Other missing implementation inputs include share-class exclusions, identifier linkage, split-adjustment consistency between EPS, shares, and nominal price, the handling of zero or missing prices, risk-free data source, and treatment of return gaps. Nominal price is central to the friction hypothesis, so mechanically using a retrospectively split-adjusted price series could change the economic question.

## Risk adjustment and annual outcomes

For each firm and year, estimate beta from the preceding full year of daily observations, typically 252 trading days. The initial market-model regression is

$
R_{i,k}=a_i+\beta_iR_{m,k}+\epsilon_{i,k},
$

where daily stock and market returns are logarithmic:

$
R_{i,k}=\log\frac{P_{i,k}+D_{i,k}}{P_{i,k-1}},\qquad
R_{m,k}=\log\frac{CVWI_k}{CVWI_{k-1}}.
$

$D_{i,k}$ is the dividend and $CVWI$ is the CRSP value-weighted index. During the following test year, the excess-return measure is

$
e_{i,k}=(R_{i,k}-R_{f,k})-\widehat\beta_{i,T}(R_{m,k}-R_{f,k}).
$

The previously estimated market-model intercept is **not** subtracted here. This outcome is therefore not the residual from the estimated regression with both intercept and beta removed. Annual firm outcomes sum the daily adjusted returns over the test year; portfolio outcomes average the firm outcomes. The use of log returns and additive annual aggregation should not be confused with a compounded simple long/short return.

The beta window precedes the outcome year, which avoids using subsequent returns for the initial beta estimate. It does not fix the future-survival sample selection or the accounting-release timing issue. The paper does not report an explicit treatment of serial dependence, cross-sectional residual covariance, or heteroskedasticity in the annual cross-sectional regressions.

## Extreme-decile evidence

Each year, independently sort stocks into ten groups by market value, earnings yield, and nominal price. The lowest value enters the first decile and the highest the tenth. Table 1 gives average characteristics and annual adjusted returns for the extremes. Subsequent regressions use individual securities rather than only the portfolio averages.

For all fifteen years, the reported extremes are:

| Ranking variable | Low-decile annual adjusted return | High-decile annual adjusted return | Economically relevant difference |
|---|---:|---:|---:|
| Nominal price | +8.00% | −1.94% | Low minus high: +9.94 points |
| Market value | +7.85% | −3.64% | Small minus large: +11.49 points |
| Earnings yield | −3.21% | +10.85% | High minus low: +14.06 points |

These are average sums of daily risk-adjusted log-return measures in the source’s convention, not realized net trading returns. No cost or financing ledger accompanies the spreads. Low-price stocks have average market capitalization of approximately \$34.2 million and price \$4; high-price stocks average \$2,467.0 million and price \$83⅜. The smallest-market-value decile averages \$4.6 million in capitalization and a price of \$6½, versus \$3,276.9 million and \$61¾ for the largest. Price and capitalization are therefore strongly entangled even before formal decomposition.

The subperiods demonstrate instability:

| Period | Low-price minus high-price | Small minus large | High earnings-yield minus low |
|---|---:|---:|---:|
| 1964–1968 | +31.17 percentage points | +34.37 points | +14.46 points |
| 1969–1973 | −23.37 points | −20.65 points | +17.19 points |
| 1974–1978 | +22.03 points | +20.68 points | +10.52 points |

These differences are arithmetic calculations from Table 1. In 1969–1973, low-price stocks average −22.88% annually while high-price stocks average +0.49%; the size and price effects both reverse. Earnings yield’s extreme spread remains positive. That distinction already cautions against treating all three effects as one permanent low-price premium.

The text also reports that the levels of size and earnings yield explain about 76% and 79% of differences in portfolio excess returns in an initial comparison. Those portfolio-level statements are different from the roughly 9%–10% explanatory power found later for individual-stock cross-sections. Aggregating firms reduces idiosyncratic noise, so the two percentages should not be interchanged.

## Regression decomposition and orthogonalization

For positive prices and shares, the identity $\log MV=\log P+\log S$ motivates separating price from share count. The paper estimates annual cross-sectional models of the form

$
r_{i,T}=a_T+b_{P,T}\log P_{i,T-1}+b_{S,T}z^S_{i,T-1}+u_{i,T},
$

and

$
r_{i,T}=c_T+d_{P,T}\log P_{i,T-1}+d_{E,T}z^E_{i,T-1}+v_{i,T}.
$

Here $r_{i,T}$ is the annual adjusted return. The nonprice regressors are orthogonalized before these second-stage fits. Regress $\log S$ on an intercept and $\log P$, retaining residual $z^S$. Similarly regress the transformed log EPS variable on price and retain residual $z^E$. Price itself remains in the second-stage model.

This direction of residualization matters. With $x=\log P$ and $q=\log S$, write $q=\gamma_0+\gamma_1x+z$. Regressing returns on $x$ and $z$ has the same fitted-value space as regressing on $x$ and $q$, but its price coefficient absorbs the portion of $q$ associated with price. If the original conditional coefficients are $\beta_x,\beta_q$, the residualized-model price coefficient is $\beta_x+\gamma_1\beta_q$. It is not the original coefficient of price holding shares fixed. The nonprice residual coefficient remains the conditional coefficient on $q$.

Consequently, larger price coefficients or their reported test statistics do not by themselves provide an order-independent attribution of shared variation. Coefficients also depend on variable scaling. The subsequent partial correlations are a more informative comparison, although they too require careful interpretation of shared versus unique variance.

Negative EPS prevents direct logarithms. Footnote 1 says a constant is added to EPS so that the most negative observation becomes 1.0, and then the logarithm is taken. A transparent expression is $e_i=\log(EPS_i+c)$, with $c=1-\min_i EPS_i$ over the chosen estimation set. The paper does not clearly specify whether that set and shift are recalculated each year or over a broader sample.

This transformation preserves ordering but not ratio meaning. In particular, $\log(EPS+c)-\log P$ is not the log of the original earnings yield. Its results can depend on the shift, and finding a higher fitted $R^2$ in eleven of fifteen years does not prove the transformation introduces no bias. A faithful reproduction must specify the shift and separately examine sensitivity to it.

## Reported coefficient patterns and their uncertainty

Table 2 gives annual coefficients and labels the parenthetical values as $t$ statistics. The author summarizes price as significant in thirteen of fifteen years, share count in twelve, and EPS positively significant in eleven. Price is negative in nine years and positive throughout 1969–1973. Share-count coefficients are significantly positive in four of those five reversal years, while EPS generally remains positive across regimes.

Examples illustrate the changing signs. The price coefficient is −0.265 in 1967, +0.161 in 1969, +0.090 in 1970, and −0.093 in 1977. Share-count coefficients in those years are −0.058, +0.025, +0.047, and −0.031. Transformed-EPS coefficients are +1.46, −0.264, +2.55, and +0.932. These are regression coefficients in the paper’s transformed-variable units, not percentage portfolio returns.

Some parenthetical statistics are exceptionally large: for example, 445.6 accompanies the 1967 price coefficient and 226.0 the 1968 coefficient. These numbers are visible in the original table, not OCR inventions. The source supplies neither standard errors nor sufficient estimator details to reconcile their scale with the cross-sectional fit statistics. The note preserves the authors’ significance descriptions without treating these unusually large printed statistics as independently validated inference.

## Partial $R^2$ and what the headline explains

Table 3 reports zero-order, one-control, and two-control squared partial correlations among returns, price, shares, and transformed earnings. Its average zero-order $R^2$ values are 0.076 for price, 0.047 for shares, and 0.028 for EPS. Thus price has the largest average standalone association, but none explains most individual-stock return variation.

A squared partial correlation controls for the other variable in **both** the outcome and the regressor. If $R^2_Z$ is the fit using controls $Z$ and $R^2_{Z,X}$ the fit after adding $X$, then

$
R^2_{r,X\mid Z}=\frac{R^2_{Z,X}-R^2_Z}{1-R^2_Z}.
$

It is the fraction of remaining unexplained variance accounted for by $X$, not necessarily its incremental fraction of total variance. Using the table’s average values as an approximate reconstruction, the joint price/share fit is

$
0.076+(1-0.076)\times0.018=0.092632\approx9.3\%.
$

The average squared partial correlation for price controlling shares is 0.048, versus 0.018 for shares controlling price. The author reports a difference statistic of 2.31. In total-variance units, those unique contributions are approximately $(1-0.047)0.048=4.57$ percentage points and $(1-0.076)0.018=1.66$ points. The remainder of the joint fit is shared association. The text rounds this to about 4.8 points price, 1.8 shares, and three jointly; exact additive attribution requires the original yearly matrices, because applying nonlinear identities to average partial correlations need not reproduce the average of yearly fits.

For transformed EPS, the reported price partial is 0.073 after controlling EPS, while EPS’s partial after controlling price is 0.024. The corresponding sequential calculation is $0.076+0.924\times0.024=0.098176$, roughly 9.9% in the paper’s rounding. The prose calls parts of this an E/P result, but Table 3 is explicitly a price/EPS component analysis. Controlling transformed EPS is not the same as controlling the original earnings-yield ratio.

After controlling both other variables, average squared partial correlations are 0.054 for price, 0.016 for shares, and 0.022 for EPS. Price remains strongest on average and in ten of fifteen years. The article’s “approximately three-fourths” headline concerns the share of the limited size/earnings-related association attributed to price, not 75% of all stock-return variance and not a causal mediation estimate.

## Robustness exercise

The author reruns the price/share-count model on a broader NYSE-only sample, roughly 1,500 firms, including each stock in years with available returns rather than requiring a complete six-year history. The transformed-EPS model is not repeated because machine-readable earnings are unavailable for the added companies.

This exercise also changes the return and risk adjustment. Stock returns become simple arithmetic returns, and excess returns are measured relative to the average return of stocks in the same risk class. Risk classes are defined using Scholes–Williams betas estimated during the year containing the return observation. This improves attention to nonsynchronous trading, but the contemporaneous beta classification is not a forecast known before the outcome year.

Total explained cross-sectional variance falls to 5.3%. The author reports approximately 2.4 points attributable to price alone, 1.3 to shares alone, and 1.6 shared. Price is significant in thirteen years, shares in ten, and price has greater explanatory power in ten. The detailed annual results are not tabulated; they were available from the author. Because survival requirements, exchange coverage, return functional form, and beta method all change together, this is a joint robustness check rather than an isolated experiment identifying which correction matters.

## Tick-size mechanism and competing explanations

The proposed mechanism reflects the historical one-eighth-dollar minimum price increment. A tick of \$0.125 is a return of 0.125% on a \$100 stock, but 2.5% on a \$5 stock. Small market movements may therefore not map smoothly into observed low-price stock changes. This can lower measured contemporaneous correlation with the market and complicate beta estimation.

For a one-percent market move and beta one, the exact threshold for one tick is \$0.125/0.01 = \$12.50; the prose loosely says above \$12. Analogously, a 0.79% move implies a threshold near \$15.82, not an exact \$15 cutoff. These are stylized tick calculations, not a full model of order-book dynamics or a rule that prices must move exactly one tick whenever the latent return crosses a threshold.

Table 4 covers about 4,600 trading days from July 2, 1962 to October 31, 1980. Value-weighted absolute daily returns exceed 1% on 679 days and 2% on 97 days; equal-weighted counts are 675 and 116. Reported daily standard deviations are 0.00755 and 0.00786. The mean entries printed as 0.0038 and 0.0074 are inconsistent in scale with the surrounding illustrative interval −0.0072 to +0.0079, whose midpoint is about 0.00035. They should not be silently accepted as validated daily mean inputs.

Kross offers two explanations: biased beta estimates could produce spurious abnormal returns, or investors could require compensation for uncertainty in risk estimates of low-price stocks. He reports that using monthly or quarterly beta estimates does not change the findings, but provides no detailed estimates. Both explanations remain conjectural. No direct parameter-uncertainty measure, order-flow model, or causal tick-size experiment is estimated.

## Reproduction priorities and limits

To rebuild the study, first replicate each block’s inclusion rules and annual accounting snapshots, while recording survivorship and release-date violations. Estimate trailing daily betas; form annual adjusted-return sums; reconstruct extreme deciles; and then run individual-stock regressions with the stated residualization direction and an explicitly documented EPS shift. Preserve original nominal prices for the economic friction question and use compatible split adjustments for accounting identities.

Reconstruct yearly correlation matrices and partial $R^2$ values before averaging, check the unusually large printed test statistics, and separate partial from incremental total-variance contributions. Then replicate the broader Scholes–Williams risk-class exercise as a distinct specification. It cannot be exactly reproduced from the article alone because risk-class breakpoints, detailed beta estimation settings, and annual robustness outputs are absent.

The result is historically informative but not an executable modern low-price strategy. There are no transaction costs, shorting assumptions, liquidity constraints, out-of-sample tests, or modern decimal-tick results. Nominal share price is affected by corporate denomination choices and correlated characteristics. The defensible takeaway is to decompose composite signals, respect the information date of accounting inputs, and test whether a proposed size effect survives control for nominal price and the microstructure regime that gives price its meaning.
