# Statistical Arbitrage in the U.S. Equity Market

Marco Avellaneda and Jeong-Hyun Lee. June 30, 2008 manuscript. Source: [original PDF](<../../Finance/Arbitrage_AvellanedaLee_2008.pdf>). This note concerns this 45-page version, including all displayed trading rules, tables, and Figures 1–36; it does not import details from subsequent versions. References below use PDF page numbers, which match the printed numbering.

## Why this matters

A short-term reversal signal depends critically on the return component being reversed. Reversing a stock's raw price move can amount to betting against market or sector news. This paper instead removes systematic returns using either principal components or sector ETFs, then trades unusually large excursions of a fitted mean-reverting residual. Its principal contribution is a comparison of those factor choices in a common historical trading framework, supplemented by a volume adjustment and an analysis of August 2007.

The work provides a useful architecture for a reproducible strategy: define the universe, estimate factors, obtain stock residuals, fit a stationary model, express deviations in equilibrium-standard-deviation units, use entry/exit hysteresis, hedge factor exposure, and account for trading costs. It also illustrates why market neutrality is an incomplete risk description. Strategies with low estimated market beta can experience correlated losses when other investors unwind similar positions.

Several inputs needed for exact reproduction are absent or ambiguous in this manuscript. In particular, it does not fully document the regression-to-residual-level calibration, position sizing by sector, data-vintage and delisting handling, or a feasible same-close execution protocol. The equations below distinguish reported rules from mathematical reconstruction and proposed implementation checks.

## Model and distinction from ordinary pairs trading

For stock $i$, the continuous-time model is

$
\frac{dS_i(t)}{S_i(t)}=\alpha_i\,dt+\sum_{j=1}^{m}\beta_{ij}\frac{dI_j(t)}{I_j(t)}+dX_i(t),
$

where $I_j$ denotes a factor portfolio or sector ETF, $\alpha_i$ is residual drift, and $X_i$ is a stationary relative-value component. The factor portfolios explain common returns; they are not themselves the mispricing signal. A position long one dollar of stock and short $\beta_{ij}$ dollars of each factor has residual expected return driven by $\alpha_i\,dt+dX_i$ under locally stable loadings.

The authors model $X_i$ as Ornstein–Uhlenbeck:

$
dX_i(t)=\kappa_i\big(m_i-X_i(t)\big)dt+\sigma_i\,dW_i(t),\qquad \kappa_i>0.
$

Time is measured in years, with one trading day $\Delta=1/252$. Here $m_i$ is the stationary mean, $\kappa_i$ the annual mean-reversion speed, and $\sigma_i$ the diffusion scale. Conditional on the current residual, expected residual return over a small interval is $[\alpha_i+\kappa_i(m_i-X_i)]dt$. High residual levels predict underperformance relative to the hedge, while low levels predict outperformance.

The stationary variance is $\sigma_i^2/(2\kappa_i)$, so the equilibrium standard deviation is

$
\sigma_{\mathrm{eq},i}=\frac{\sigma_i}{\sqrt{2\kappa_i}},\qquad
s_i=\frac{X_i-m_i}{\sigma_{\mathrm{eq},i}}.
$

The source occasionally calls $\sigma_{\mathrm{eq}}$ a variance; its formula and role are those of a standard deviation. $s_i$ is dimensionless. It measures an excursion of the estimated residual level, not a standardized one-day return. A one-day return z-score would implement a different strategy.

The characteristic reversion time is $\tau_i=1/\kappa_i$, or $252/\kappa_i$ trading days. It is not the half-life, which is $252\log(2)/\kappa_i$ days. Parameters are estimated over sixty business days. Eligible stocks have characteristic reversion time shorter than thirty days, equivalently $\kappa_i>8.4$ annually. This is a fitted-speed filter; the manuscript does not give a formal unit-root test, stationarity-test significance level, or explicit confidence interval for speed.

In the 2007 descriptive sample, Table 3 reports a median characteristic time of 7.5 days, quartiles 4.9 and 11 days, and range 0.5–30 days. These are estimated quantities conditional on the procedure. They should not be read as evidence that a trade reliably exits within one characteristic time or that the true long-run residual is stationary.

## Principal-component factor construction

Let $R_{ik}$ be dividend-adjusted daily simple return for stock $i$ over a trailing window of $M$ observations. Estimate stock mean $\bar R_i$ and sample standard deviation $\widehat\sigma_i$, then standardize:

$
Y_{ik}=\frac{R_{ik}-\bar R_i}{\widehat\sigma_i},\qquad
\rho_{ij}=\frac{1}{M-1}\sum_{k=1}^{M}Y_{ik}Y_{jk}.
$

The construction uses the correlation matrix rather than the unstandardized covariance matrix. Thus high-volatility stocks do not dominate solely through variance magnitude. The manuscript illustrates a one-year window, and Figure 20 explicitly uses 252 trading days for correlation estimation. This is distinct from the sixty-day signal-calibration window; exact synchronization of every historical fit is not fully specified.

Order correlation eigenvalues $\lambda_1\geq\cdots\geq\lambda_N$ with orthonormal eigenvectors $v^{(j)}$. The eigenportfolio associated with mode $j$ has dollar weights proportional to $v_i^{(j)}/\widehat\sigma_i$, and return

$
F_{j,k}=\sum_i\frac{v_i^{(j)}}{\widehat\sigma_i}R_{i,k}.
$

These factor returns are uncorrelated within the estimation sample. Their arbitrary scaling and eigenvector sign do not change fitted projections if coefficients and hedge weights are transformed consistently. They are not automatically unit-investment long-only portfolios. An implementer must retain the stock-level weights needed to trade or net the hedge.

The paper compares a fixed fifteen-factor specification with a variable count. For explained-variance target $q$, the natural rule is the smallest $m$ satisfying

$
\frac{\sum_{j=1}^{m}\lambda_j}{\sum_{j=1}^{N}\lambda_j}\geq q.
$

The tested targets include 45%, 55%, and 65%, with a 75% example demonstrating poor performance. Since a correlation matrix has trace $N$, the denominator is $N$ when all series are valid. The source occasionally says to sum eigenvectors rather than eigenvalues; the latter are the variance quantities.

Figures 1–6 and Tables 1–2 show economic coherence in leading modes. The dominant mode resembles a broad market portfolio; other modes contrast industries, such as energy versus airlines and financials, or utilities versus semiconductors. These interpretations are empirical observations, not guarantees that every future eigenvector represents a stable sector. The source also acknowledges a few negative entries in the leading mode; universal positivity should not be assumed when correlations include negative pairs.

The low-rank-plus-diagonal correlation expression on pp. 9–10 is a model approximation. Projecting onto a subset of eigenvectors generally leaves a residual covariance matrix with off-diagonal entries, not an exactly diagonal remainder. Residual correlations and their evolution still matter for portfolio risk, especially during crowded unwinds.

## Sector-ETF factors and universe

The practical ETF specification regresses each stock on a single ETF assigned to its industry, rather than fitting all ETFs jointly. The loading is its stock–ETF covariance divided by ETF variance. A broader sparse regression is discussed but not used for the main backtests. Ridge regression is mentioned as a way to stabilize a correlated factor set; conventional ridge does not generally produce exact sparsity, so it should not be treated as the reported selection algorithm.

The fifteen ETF labels are HHH, IYR, IYT, OIH, RKH, RTH, SMH, UTH, XLE, XLF, XLI, XLK, XLP, XLV, and XLY. They represent internet, real estate, transportation, oil exploration, regional banks, retail, semiconductors, utilities, energy, financials, industrials, technology, consumer staples, healthcare, and consumer discretionary. These are historical instruments and classifications. Replacing them with present-day ETFs or current sector assignments changes the experiment.

The trading universe includes U.S. stocks with market capitalization above \$1 billion at the trading date. Figure 7 reports 1,417 stocks at the beginning of January 2007, ranging from 22 internet stocks to 210 financial stocks. This is a date-specific illustration, not a constant membership list. The paper does not fully specify historical identifiers, exchange/share-class screens, price thresholds, delisting-return handling, and corporate-action treatment for the complete dataset.

For dates before many actual ETFs existed, the authors construct fifteen synthetic capitalization-weighted industry indices. Actual-ETF tests begin in 2002, while synthetic tests extend to 1996 and PCA performance is reported from 1997. Synthetic indices require dated constituent and capitalization information. An index calculated using later constituents would introduce look-ahead bias, and an untraded synthetic benchmark cannot be assumed to be an available ETF hedge.

ETF factors offer transparent economic interpretation but place relatively large weight on larger companies. Correlation PCA does not start with capitalization weights, although its inverse-volatility weighting can still favor less volatile firms. Neither approach can be described as free of all size effects. The paper's central comparison is whether the resulting residuals produce better trading signals, not which factor model explains the largest fraction of stock-return variance.

## Calibrating the residual process: reported inputs and reconstruction

The source states that betas, residual parameters, and signals are recomputed daily using a sixty-day signal window, with parameters locally constant. It does not provide a complete executable sequence for constructing residual levels and separating their linear drift from mean reversion. That omission is material because $dX$ rather than $X$ enters the return equation.

A mathematically consistent reconstruction would first fit stock returns on the selected factor returns and an intercept. With daily residual increments $\widehat\epsilon_k$, form a cumulative residual path, for example $X_0=0$ and $X_k=\sum_{\ell\leq k}\widehat\epsilon_\ell$. Fit an AR(1) to that path:

$
X_{k+1}=a+bX_k+\eta_{k+1}.
$

For a genuine discretized OU process with $0<b<1$, the exact transition implies

$
\kappa=-\frac{\log b}{\Delta},\qquad
m=\frac{a}{1-b},\qquad
\sigma_{\mathrm{eq}}^2=\frac{\operatorname{Var}(\eta)}{1-b^2},\qquad
\sigma^2=\frac{2\kappa\operatorname{Var}(\eta)}{1-b^2}.
$

These formulas are derived here from the paper's OU transition Eq. (13). They are a possible implementation, not a reported appendix algorithm in this version. The treatment of the intercept, sample innovation variance, invalid estimates $b\leq0$ or $b\geq1$, and changing residual anchors must be specified. A continuous-time OU model with real positive speed does not have a negative discrete persistence coefficient.

The authors additionally subtract the cross-sectional mean of estimated $m_i$ from each $m_i$, Eq. (18), reporting improved backtest performance and adopting the adjustment thereafter. This is an empirically selected correction, not a consequence of stationarity. Residual levels and means depend on their anchoring convention; an ordinary within-stock shift cancels in $X_i-m_i$, but a cross-sectional mean correction can depend on how paths were anchored. Record the normalization precisely. Mean centering also does not by itself enforce zero portfolio factor beta.

A drift variant uses

$
s_{\mathrm{mod},i}=s_i-\frac{\alpha_i}{\kappa_i\sigma_{\mathrm{eq},i}}.
$

Positive residual drift makes short entry harder and long entry easier. The authors describe the effect as small and do not provide its backtest results. Using their illustrative daily drift of fifteen basis points, seven-day reversion time, and 300-basis-point equilibrium scale gives a shift of $15\times7/300=0.35$. The printed arithmetic mixes units; all three inputs must use consistent daily/basis-point units. This variant should not be credited with the published pure-mean-reversion performance.

## Entry, exit, hedging, and sizing rules

The detailed Section 4 rule is asymmetric on exit:

| Existing position | Condition | Action in stock |
|---|---|---|
| Flat | $s_i<-1.25$ | Open long |
| Flat | $s_i>1.25$ | Open short |
| Short | $s_i<0.75$ | Close short |
| Long | $s_i>-0.50$ | Close long |

Opening a stock position includes the opposite factor hedge in proportion to estimated loadings. The introduction's description of a common 0.5 exit threshold is simplified; the detailed rule closes shorts at 0.75. These cutoffs were chosen empirically with ETF simulations over 2000–2004. Consequently, overlapping performance years are not an untouched test set, despite the authors' use of simple common parameters to reduce data mining.

Positions are all-or-nothing at their permitted per-stock size. There is no continuous scaling with score magnitude. The source says this “bang-bang” implementation outperforms continual adjustment, but does not supply a complete optimization comparison. Hysteresis between entry and exit reduces rapid turnover near a single threshold.

Let $Q_i$ be signed dollar exposure. For factor $j$, estimated neutrality requires $\sum_iQ_i\beta_{ij}=0$, including hedge positions. It is not the same as dollar neutrality, $\sum_iQ_i=0$. A stock plus its factor hedge is neutral to the fitted factor under current loadings, but changing betas, omitted factors, and imperfect hedge implementation leave residual exposure. In the synthetic-index experiment, the authors explicitly add an S&P 500 futures hedge and adjust it daily.

Stock exposure is proportional to current strategy equity, with a common sizing coefficient controlling average leverage. For example, one hundred longs and one hundred shorts at 2% of equity each produce approximately two times equity long and two times equity short: “2+2” leverage, or gross exposure four. The coefficient is applied when opening positions, avoiding daily resizing of every existing stock. Actual exposure therefore drifts as prices, equity, and position counts change.

The manuscript also says leverage is modulated by sector, especially in ETF strategies, without supplying the complete schedule. It does not specify what happens when a held stock fails the speed filter, exits the capitalization universe, loses sufficient history, or changes its assigned industry. It gives no explicit stop loss, maximum holding time, borrow constraint, or optimization-based risk budget. These policies must be supplied and marked as replication choices rather than attributed to the paper.

## Timing, costs, and financing

The simulation estimates signals, evaluates rules, and rebalances daily, assuming trades at that day's closing price. If the same closing price and full-day volume are used to generate the signal, execution at that close is not automatically feasible. A reproduction should first match the stated idealized convention, then separately test signals delayed to the next available execution opportunity or formed before a closing-auction deadline. Those are different experiments and should be reported separately.

The transaction-cost coefficient is $\epsilon=0.0005$, five basis points per dollar traded, or ten basis points for a round trip in a single leg. A hedged stock trade incurs changes in the hedge too; netting shared ETF or stock hedges can reduce total traded notional. Costs should be charged to the actual net book changes rather than assuming every signal is an isolated one-leg round trip.

The wealth equation on p. 23 includes interest on equity, stock gains, dividend cash flows, financing, and $\epsilon\sum_i|Q_{i,t+1}-Q_{i,t}|$. It requires care before literal coding. Earlier return definitions use dividend-adjusted prices; separately adding dividends to total returns would double count them. Also, under the ordinary convention that $Q_i$ is signed invested dollars, cash equals $E-\sum_iQ_i$, so the financing contribution is $(E-\sum_iQ_i)r\Delta$, not an additional positive financing charge on invested dollars. The printed equation has a plus sign on that term. A replication must reconcile conventions and audit the cash account.

The paper assumes no borrowing/lending spread and does not model stock-loan fees, recalls, intraday auction impact, nonlinear capacity, or stressed execution. Thus its “after costs” results are after a particular linear slippage assumption, not after every cost an institutional implementation faces.

## Main performance comparisons

The headline PCA result is an annual Sharpe ratio of 1.44 over 1997–2007, with substantial deterioration after 2002. Figure 19 gives annual portfolio Sharpes of 1.4, 1.4, 0.2, 2.2, 2.6, 3.4, 0.9, 2.2, 1.2, 1.0, and −0.7 for 1997 through 2007. The abstract reports about 0.9 for the later 2003–2007 period. A full-period Sharpe is not generally the arithmetic average of annual Sharpes; preserve the aggregation convention rather than deriving one from the other.

The actual-ETF result in Figure 16 has annual Sharpes 2.7, 0.8, 1.6, 0.1, 0.7, and −0.2 for 2002–2007, with 0.9 since inception. Its caption reports about 0.6 for 2003–2007. The abstract's broader ETF figure of 1.1 is not an actual-ETF test extending to 1997, because those tests begin later. Synthetic and actual ETF histories should not be spliced without explanation.

Figure 27 provides a useful common later-period comparison:

| Specification | Reported since-inception Sharpe in the comparison |
|---|---:|
| One PCA factor | 0.7 |
| Fifteen PCA factors | 0.9 |
| PCA target 45% variance | 0.6 |
| PCA target 55% variance | 0.7 |
| PCA target 65% variance | 0.4 |

These later-period numbers should not be confused with the 1.44 PCA result over the longer history. Figures 25–26 show the trade-off: too few factors leave common returns in the residual; too many remove much of the fluctuation available to pay costs. A 75% explained-variance strategy loses steadily in the displayed 2007–April 2008 example. Greater statistical fit therefore does not imply better trading performance.

The number of factors needed to explain a fixed fraction of correlation variance varies through time. Figure 20 shows fewer factors during stressed, highly correlated markets and more during the quieter mid-2000s. The authors associate this with market conditions and the VIX, but do not estimate a causal regime model or supply a validated timing strategy based on that relation. There are no reported confidence intervals for Sharpe differences or comprehensive multiple-testing adjustments across these variants.

## Trading volume adjustment

The additional innovation treats price changes per unit of trading volume as a signal input. For daily share volume $\delta V_{i,t}$ and a trailing typical volume $\langle\delta V_i\rangle$, Eq. (20) replaces the daily stock return by

$
\widetilde R_{i,t}=R_{i,t}\frac{\langle\delta V_i\rangle}{\delta V_{i,t}}.
$

Low-volume moves become larger signal observations; high-volume moves become smaller ones. For example, half typical volume doubles the transformed return, while twice typical volume halves it. The transformation does not change the realized economic return used to mark the stock position. Substituting transformed returns into portfolio P&L would create fictitious gains and losses.

The interpretation is that a high-volume move may reflect information that should not be readily reversed, whereas a low-volume excursion is more suspect. This is a modeling hypothesis, not a direct classification of informed and uninformed trades. Nor is multiplying daily returns by inverse relative volume literally the same as reconstructing all intraday prices at equal-volume intervals; it is the paper's daily approximation.

The manuscript does not fully specify the typical-volume averaging window, treatment of zero or unusually small volume, corporate-action adjustment of volume, or the complete alignment of stock and factor transformations. The inverse-volume ratio can become extreme, making those choices material.

For actual ETFs, Figure 29 reports a 2003–2007 aggregate Sharpe of 1.51, with annual values approximately 0.9, 3.1, 1.6, 1.5, and 0.4. This is the main reported improvement. For fifteen-factor PCA, the corresponding trading-time comparison gives about 0.80 and no convincing overall improvement relative to calendar-time signals. The volume adjustment is therefore empirically helpful mainly in the ETF construction; it is not a universally effective enhancement across factor models.

## August 2007 and failure modes

Figures 33–36 examine the sharp drawdown and rebound in early August 2007. At the paper's approximately 2+2 leverage, the authors describe losses around 5% for PCA and 10% for ETF-based strategies, followed by a recovery over roughly ten days. Their simulations broadly resemble the contrarian-strategy pattern studied by Khandani and Lo after adjusting leverage consistently.

Technology and consumer discretionary positions were hit particularly hard, in some cases more than financials and real estate, despite the credit-related origin of the broader crisis. The sector loss bars and subsequent rebound are consistent with common-position liquidation across quantitatively managed books. They support the plausibility of an unwind mechanism; they do not identify actual sellers or prove that deleveraging is the sole cause.

A simulated strategy can survive and benefit from the rebound because its financing, capital base, and ability to retain positions are assumed. An investor facing margin calls, redemptions, borrow recalls, or reduced liquidity may sell near the low and miss the recovery. Stable estimated factor neutrality does not protect against this funding and crowding channel. In addition, the late-2007 decline shown in the paths demonstrates that the August rebound did not guarantee a strong full-year outcome.

## Reimplementation priorities

First establish dated stock eligibility and historical ETF mappings, then reproduce factor returns and residual diagnostics before trading. Store each day's correlation window, factor count, regression coefficients, residual anchor, OU parameters, eligibility decision, score, and position state. Next reproduce the detailed asymmetric entry/exit rule and cross-sectional mean correction, with every unresolved sizing and forced-exit policy documented. Keep signal returns distinct from realized total returns and verify the cash, dividend, hedge, and cost ledger.

Report a matched idealized backtest and a separate feasible-execution version. Compare variants over identical dates and leverage, record turnover and gross/net exposures, and retain stress paths alongside average performance. These are necessary implementation extensions rather than additional findings claimed by the paper. The durable takeaway is a transparent residual-reversal design with a documented historical edge, substantial dependence on factor choice and trading frictions, and a clear demonstration that market-neutral portfolios remain exposed to collective liquidation risk.
