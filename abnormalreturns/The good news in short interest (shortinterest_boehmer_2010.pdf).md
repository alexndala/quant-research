# The good news in short interest

Ekkehart Boehmer, Zsuzsa R. Huszar, and Bradford D. Jordan, *Journal of Financial Economics* 96 (2010), pp. 80–97, DOI 10.1016/j.jfineco.2009.12.002. Source: [shortinterest_boehmer_2010.pdf](<../../Finance/shortinterest_boehmer_2010.pdf>). All 18 pages were inspected, including the sequential-sort tables and robustness discussion. Numerical signs below were checked against rendered tables because text extraction drops many minus signs.

## Why this matters

Most short-interest research asks whether heavy shorting forecasts bad returns. This paper focuses on the opposite signal: low short interest, especially in actively traded stocks where lack of shorting is less plausibly explained by an inability to trade. It finds positive subsequent abnormal returns that are often broader and more persistent than the negative-return signal from heavy shorting.

The conceptual contribution is that absence of a position can contain information. If informed short sellers avoid an easily traded stock because their valuation is not below its price, their absence may convey good news. However, low short interest can also reflect borrowing constraints, small size, market structure, or unmeasured risks. The empirical design explores these alternatives without directly observing every investor's information or stock-loan terms.

## Sample and information availability

The study uses monthly exchange-reported short interest for NYSE, Amex, and Nasdaq stocks from June 1988 through December 2005. CRSP supplies monthly returns, volume, prices, and shares outstanding; Compustat annual files supply fundamentals. Domestic common shares have CRSP share codes 10 or 11 and must have been listed for at least one year. When-issued securities and observations missing return, volume, share count, or price are excluded. Delisting stocks remain, with CRSP delisting returns incorporated.

The final sample contains 930,109 stock-months: 634,583 Nasdaq, 285,541 NYSE, and 9,985 Amex. There are about 4,400 firms per month. Identifiers are matched using TAQ CUSIPs and tickers, with company-name checks when needed. Nasdaq files are missing February and July 1990; the paper explicitly excludes those months from time-series graphs, but does not fully document every portfolio treatment of these missing reports.

Define the short-interest ratio and turnover as

$
SIR_{i,t}=\frac{\text{shares sold short}_{i,t}}{\text{shares outstanding}_{i,t}},\qquad
TO_{i,t}=\frac{\text{monthly share volume}_{i,t}}{\text{shares outstanding}_{i,t}}.
$

SIR is an outstanding-position snapshot, not the fraction of daily trading initiated by short sellers. Positions can turn over quickly, so low outstanding SIR does not imply no short-sale flow. Days to cover divides shorted shares by average daily share volume, which is a different denominator from monthly turnover.

The data were publicly released monthly during the sample. At each month's start, portfolios use the prior month's published report and hold through the next calendar month. This publication lag is central to the claimed efficiency implication. A reconstruction must use actual release availability, not the settlement-date snapshot as though it was immediately tradable. The article does not give a complete date-by-date release calendar or exact execution timestamp.

## Tail portfolios and factor model

Each month form high-SIR portfolios above the 99th, 95th, or 90th percentile and low-SIR portfolios below the 1st, 5th, or 10th percentile. Include every zero-SIR stock in each low portfolio; add positive-SIR stocks only if needed to reach the intended percentile. In early years zero-SIR stocks can comprise 20% of the universe, so a nominal “bottom 1%” portfolio can contain far more than 1% of stocks. These are not fixed-count symmetric tails.

Rebalance monthly and evaluate equal- and value-weighted returns using

$
R_{p,t}-R_{f,t}=\alpha_p+b_pRMRF_t+s_pSMB_t+h_pHML_t+m_pMOM_t+e_{p,t}.
$

The intercept is a monthly abnormal return under the four-factor specification. It is not a direct measure of net trading profit or proof of mispricing under every asset-pricing model. Factors are obtained from WRDS. The source does not document an alternative multiple-testing correction, the complete standard-error settings, or the exact lag convention for value weights. These should be declared in a replication rather than silently assumed.

Table 1's average bottom-1% portfolio has 232 stocks versus 45 in the top 1%, consistent with the zero tie rule. The bottom 5% and 10% averages are 302 and 473 stocks. This asymmetry matters when comparing breadth and aggregate economic relevance of the two signals.

## Baseline results and sign conventions

The equal-weighted bottom-1% portfolio returns 2.1% raw per month, with four-factor alpha 1.4% and market beta 0.563. The corresponding high-SIR portfolio returns −0.1%, alpha −1.2%, and beta 1.359. Low-SIR 5% and 10% portfolios have alphas about 1.3%, while high-SIR 5% and 10% alphas are −0.5% and −0.4%.

For value-weighted portfolios, the bottom-1% alpha is 0.5%, $p=0.003$, and beta 0.544; the top-1% alpha is −0.9%, $p=0.005$, and beta 1.436. Bottom-5% and bottom-10% alphas are 0.5% and 0.4%. Broader high-SIR value-weighted portfolios have little abnormal return: −0.1% for the top 5% and approximately zero for the top 10%.

The equal-weighted low-minus-high 1% portfolio has alpha 2.6% in the rounded table and market beta −0.796. The prose rounds its alpha to 2.7%; this is a small table/text difference. The value-weighted spread has alpha 1.3% and beta −0.892. Rounded individual leg alphas need not subtract to the exact separately rounded spread. Preserve the negative beta: plain text extraction often loses that sign.

These spreads have unequal factor exposures and are not market neutral simply because they are long–short. A negative market beta explains why risk-adjusted alpha can exceed average raw return. A valid zero-investment spread should be regressed as its long-minus-short return with appropriate financing treatment; the paper's generic excess-return notation and summary table do not fully spell out that bookkeeping. It is safer to preserve the reported regression values than infer an exact financed portfolio from the rounded raw/excess columns.

Figure 3 shows that value-weighted low-SIR abnormal performance persists for six months after formation. Negative performance for the most shorted 1% is also persistent, but disappears much more readily when expanding the short leg to the top decile. Rolling 48-month regressions in Figure 4 show a relatively stable positive low-decile alpha and more variable high-decile alpha. These rolling estimates overlap heavily; they are not independent replications or a postpublication holdout sample.

## Size, turnover, and listing venue

Low-SIR stocks are systematically smaller. Table 4's bottom-decile median market cap is about USD 28.85 million, versus USD 410.40 million for high-SIR stocks. Median prices are USD 5.30 and USD 18.36, and median monthly turnover is 1.9% versus 18.2%. Low-SIR stocks have higher book-to-market and lower leverage. These large differences motivate controls beyond a single SMB loading.

The core refinement is a sequential $4\times4\times4$ sort: size quartiles, then turnover quartiles within size, then SIR quartiles within size–turnover cells. This produces 64 value-weighted portfolios. Put all zero-SIR stocks in the lowest within-cell SIR group; if they exceed one quarter, split the remaining positive-SIR stocks into three equal groups. Breakpoints are recomputed for each sample considered. This is a conditional sort, not independent full-universe quartiles intersected afterward.

In Table 5 Panel A, low-SIR high-turnover alpha is 1.8% monthly in the smallest size quartile, 1.6% in the second, 1.2% in the third, and 0.5% in the largest, with the last only marginal at $p=0.052$. In the third size quartile, high-turnover high-SIR alpha is −0.7%, giving a 1.9% low-minus-high spread. The effect therefore extends above the full-sample size median, while remaining weak among the largest stocks.

The simple exchange split finds stronger low-SIR performance on Nasdaq. For NYSE–Amex value-weighted low-SIR tails, alphas of 0.2%–0.3% are not conventionally significant. Conditional sorts clarify that active, smaller exchange-listed stocks can still exhibit the effect: the smallest high-turnover NYSE–Amex cell has low-SIR alpha 1.3%, high-SIR alpha −1.3%, and spread 2.6%. The prose sometimes calls this NYSE-only while the table labels NYSE–Amex; reproduce the displayed sample definition explicitly.

For Nasdaq, the authors also reconstruct four factors using Nasdaq-only size breakpoints. Low-SIR alphas remain positive in 15 of 16 size–turnover cells and significant in ten, whereas high-SIR alphas are often indistinguishable from zero. This addresses a mismatch between many small Nasdaq stocks and NYSE-based factor breakpoints. It does not establish that every omitted risk factor has been ruled out.

## Robustness experiments

Table 6 excludes stocks priced below USD 5 and the 1998–2000 bubble years, then re-sorts the remaining universe. In the smallest high-turnover cell, low-SIR alpha is 1.2%, high-SIR alpha −1.0%, and the separately rounded spread 2.3%. The corresponding second-size-quartile spread is 1.8%. Large-stock results remain weaker. Exclusions change the size cutoffs, so the restricted “small” category is not the original group minus a few observations.

The optionability check removes stocks with listed options, using historical data for 1988–1995 and OptionMetrics afterward. In the later source, both option volume and open interest must be nonzero to classify a stock as optionable. Results are reported as similar but untabulated. This checks whether access to synthetic shorts changes the pattern; it does not directly measure borrowing fees or prove absence of constraints for every remaining stock.

Adding one-month-lagged versions of the four factors addresses nonsynchronous trading. The authors report low-SIR alpha still around 1.4% equal weighted and 0.5% value weighted. A sentence refers to “turnover quintiles” even though the main conditional design uses quartiles; the reproducible main design is the table's four-way split.

Momentum presorts divide stocks above or below the median prior three-month return, with a separate six-month variant. Among prior losers, the extreme low-minus-high portfolio has alpha 3.4% equal weighted and 2.1% value weighted, with betas −0.845 and −0.822. The broader decile spread has alphas 2.0% and 1.1%. These are additional in-sample conditioning tests, not independently selected trading recommendations.

To separate levels from recent changes, compare current SIR with its prior-three-month average and separately its previous-month value. A large decline requires at least 25% relative reduction and at least one basis point absolute SIR reduction, avoiding classification of a tiny positive ratio falling to zero as a major economic event. Excluding large changes removes 7.7% of observations and leaves conclusions unchanged. Double sorts indicate that SIR level adds information after changes, whereas changes add little after level. Low-SIR membership is persistent: 77% move no more than one decile next month, versus 96% for high-SIR stocks.

## Interpretation and implementation limits

The authors interpret the positive low-SIR alphas as undervaluation and a challenge to theories emphasizing delayed incorporation only of negative information. A narrower empirical statement is warranted: public low SIR predicts positive subsequent returns unexplained by the selected four-factor model, especially among smaller high-turnover stocks. This is consistent with informed avoidance by short sellers, but does not identify their private valuations or eliminate alternative risk explanations.

Turnover measures trading activity, not the full cost of buying a position, and public signal availability alone does not establish unlimited scalable arbitrage. The paper supplies no bid–ask, market-impact, borrow-fee, turnover-of-strategy, or capital-capacity simulation. The buy-only signal avoids the need to borrow the recommended low-SIR stocks, but still faces execution and portfolio risks. Long–short results require especially careful treatment of the high-SIR borrow leg.

An exact replication needs exchange short-interest files and release dates, CRSP identifiers and delisting processing, prior-month weights, zero-tie handling, and the conditional breakpoints. Audit raw-return signs against the PDF tables, preserve the seasoned-stock requirement, and distinguish snapshots from flows. Reconstruct the original four-factor tests before adding modern risk factors or cost models. The study's historical sample ends in 2005; no claim about persistence after publication is established by this source.

The durable takeaway is the informational content of avoidance: an absent short position can matter when shorting was otherwise plausible. The strongest result is not a universal low-SIR rule across all stocks, but a conditional pattern involving size, turnover, signal timing, and portfolio weighting.
