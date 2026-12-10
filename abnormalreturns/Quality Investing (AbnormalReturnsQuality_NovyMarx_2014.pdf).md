# Quality Investing

Robert Novy-Marx, working-paper version associated with 2014; the supplied PDF has no explicit cover date. Its sample ends in December 2013 and it cites Novy-Marx and Velikov (2014). This note concerns this 37-page version, including both appendices, rather than the separate 2013 gross-profitability paper.

Source: [AbnormalReturnsQuality_NovyMarx_2014.pdf](<../../Finance/AbnormalReturnsQuality_NovyMarx_2014.pdf>). Page references are PDF page numbers, which agree with the printed numbering.

## Why this matters

Quality is an investment label covering materially different signals. A profitable firm, a conservatively financed firm, a firm reporting cash-backed earnings, and a low-volatility stock need not be the same security. This paper compares seven popular definitions under a largely common portfolio design, then asks how quality should enter a value portfolio. Its principal empirical finding is that gross profits relative to assets is particularly useful, especially in large stocks. Its principal construction finding is that selecting securities jointly on value and quality can achieve stronger combined exposures than splitting capital between separately selected portfolios.

For replication, the second finding is as important as the first. An attractive long–short alpha does not automatically produce a better unlevered long-only allocation. Quality can hedge a value portfolio's active risk while diluting its expected return. An integrated security-selection rule changes that trade-off. The paper supports studying signal definitions and portfolio implementation together; it does not establish that every product marketed as quality delivers the same premium.

## Contribution and economic interpretation

The paper's distinctive contribution is a common empirical horse race between Graham quality, Grantham quality, return on invested capital, accrual-based earnings quality, Piotroski financial strength, defensive equity, and gross profitability. It separates standalone spreads, factor-adjusted returns, incremental spanning results, size-universe results, and long-only implementation. Appendix B supplies a stylized Gaussian signal model explaining why combined selection differs from combining sleeves.

The economic motivation is a discounted-payout identity. Holding expected payouts fixed, a lower price implies a higher discount rate; holding price fixed, higher expected payouts likewise imply a higher discount rate. Value and profitability can therefore be understood as two dimensions of acquiring productive capacity cheaply. This argument is an organizing intuition, not an identified causal asset-pricing model. The author explicitly allows mispricing: investors may demand the wrong return for a security. Historical profitability predicting returns does not by itself distinguish rational compensation from expectations errors.

Gross profitability is proposed as a cleaner proxy for economic productivity than bottom-line earnings. Research, advertising, sales effort, and human-capital expenditures may be expensed even when they increase future productive capacity. Net income can then be depressed precisely when the firm is investing in valuable activities. This is the rationale for examining a measure near the top of the income statement, not a claim that gross profit is a complete cash-flow valuation model.

## Data, information timing, and portfolio construction

The empirical sample runs from July 1963 through December 2013. Stock and accounting information comes from CRSP and Compustat. Both financial and nonfinancial firms are included. Because assets and tangible capital have different meanings for financial businesses, stocks with one-digit SIC code 6 are ranked separately from nonfinancial firms. This is a broad financial/nonfinancial adjustment, not full industry neutrality.

Each quality strategy sorts stocks on the relevant quality rank, uses NYSE breakpoints, buys the top 30%, and shorts the bottom 30%. Each side is value weighted. Membership is reconstituted at the end of June annually, using accounts for fiscal years ending in the preceding calendar year. Appendix A treats that information as available by the following June. Long-only portfolios use the corresponding long side. Joint quality–value portfolios sort on average characteristic ranks. A faithful implementation must maintain that six-month-or-longer accounting convention rather than join fiscal-year data immediately to returns.

Separate experiments restrict investment to the Russell 1000 and Russell 2000 universes. Their average shares of total market capitalization are 86.2% and 11.7%. The paper does not document a complete point-in-time constituent reconstruction for the early sample, before the modern index histories. It also does not fully specify CRSP share-code filters, delisting-return treatment, duplicate share classes, negative-denominator exclusions, all missing-value requirements, rank ties, or portfolio drift between annual reconstitutions. Those choices must be recorded in a reproduction rather than silently attributed to the author.

Returns are net of estimated trading costs, following Novy-Marx and Velikov and Hasbrouck's Bayesian-Gibbs estimator of a generalized Roll effective spread. Reported typical annual costs are approximately 0.5% for large-cap and 1.5% for small-cap strategies. The paper attributes modest turnover to persistent quality signals. It does not reproduce the complete spread-estimation and turnover implementation, nor establish capacity at institutional trade sizes. Borrow fees, stock-loan availability, taxes, financing haircuts, and market impact are not separately quantified here. “Net” should consequently be read as net of the specified estimated trading friction, not every real-world cost.

For notation, let $r^L_t$ and $r^S_t$ be monthly value-weighted returns on the selected high- and low-quality baskets. A conventional spread implementation is $r^{LS}_t=r^L_t-r^S_t$, with separate unit investment in each leg. Long-only excess return is $r^L_t-r^f_t$. Tables describe long–short returns as excess returns; the note does not infer an additional financing convention beyond the reported construction. Reported return and alpha units are percentage points per year; bracketed numbers are t-statistics. The source does not specify the standard-error estimator or serial-correlation lag convention in sufficient detail to reproduce every t-statistic exactly.

## Signal definitions and accounting inputs

Appendix A, pp. 29–30, supplies the following operational definitions. These details matter because a generic profitability or quality score will not reproduce the experiment.

**Book-to-price.** Book equity is shareholders' equity plus deferred taxes minus preferred stock. Shareholders' equity uses SEQ, otherwise CEQ plus the carrying value of preferred stock, otherwise AT minus LT. Deferred taxes use TXDITC when present, otherwise TXDB and/or ITCB. Preferred stock uses redemption value PSTKR, then liquidating value PSTKRL, then carrying value PSTK. Market equity is lagged six months for strategies not trading momentum, to avoid unintended momentum positions. This timing differs from simply dividing current book value by June market capitalization.

**Graham G-score.** Sum five binary conditions: current assets ACT exceed twice current liabilities LCT; working capital WCAP exceeds long-term debt DLTT; net earnings are positive in each of the last ten years; dividends plus repurchases are positive in each of those years; and current earnings per share exceed their level ten years earlier by at least one-third. The resulting score lies between zero and five. This is an adaptation, not a literal implementation of every Graham screen: the enterprise-size screen is omitted, the cash-distribution requirement includes repurchases, and the history requirement is shortened. Price/earnings and price/book screens are not components of this pure quality score. Ties in a five-point score can be economically material, but are not resolved explicitly in the PDF.

**Grantham quality.** Average ranks of ROE, assets relative to book equity, and inverse ROE volatility. ROE is net income divided by book equity; its volatility is the standard deviation over the preceding five years. There is a direction ambiguity: the economic description emphasizes low leverage, whereas assets/book equity rises with leverage, and the appendix does not explicitly state a reversed rank for that term. A replication should test and disclose the rank orientation; it should not silently claim that the literal ascending-rank formula implements low debt. Missing five-year histories and negative book equity likewise require an explicit policy.

**ROIC and the magic formula.** ROIC is EBIT divided by tangible capital, where tangible capital is gross property, plant, and equipment PPEGT plus WCAP. This is not EBIT divided by a generic commercial invested-capital field. The Greenblatt earnings-yield measure is EBIT divided by enterprise value, with enterprise value equal to market equity plus DLTT plus DLC plus preferred stock minus CHE. These definitions are supplied alongside the joint-sort discussion. The text describes joint strategies generally through average value and quality ranks, while the magic-formula motivation specifically pairs ROIC with EBIT/enterprise value. A reproduction should identify which valuation input is used in its magic-formula row rather than assume all value denominators are interchangeable.

**Earnings quality.** The strategy favors low accruals, scaled by average current and lagged total assets. The appendix's verbal transcription contains mislabeled accounting items: CHE is described incorrectly, LCT is called long-term liabilities, and LCT is repeated where debt in current liabilities would normally be DLC. The conventional balance-sheet interpretation consistent with the named Sloan measure is

$
ACC_t=\frac{(\Delta ACT_t-\Delta CHE_t)-(\Delta LCT_t-\Delta DLC_t-\Delta TXP_t)-DPC_t}{(AT_t+AT_{t-1})/2}.
$

This equation is an explicitly identified interpretation of the intended measure, not a verbatim error-free formula printed in the source. Earnings quality increases as $ACC$ falls. Resolving those field errors against code or the cited original is necessary for exact reproduction.

**Piotroski F-score.** Sum nine strength indicators: positive earnings before extraordinary items IB; positive operating cash flow OANCF; increasing ROA measured by IB/AT; negative accruals; decreasing debt; increasing current ratio; no equity issuance; increasing gross margin $(REVT-COGS)/REVT$; and increasing asset turnover REVT/AT. The maximum is nine. The appendix identifies the economic conditions but leaves the precise debt scaling, issuance-field mapping, and all missing-data conventions less complete than a production specification. Its accrual condition is described as negative accruals; substituting another common F-score implementation without checking this choice changes the test.

**Defensive equity.** The discussion emphasizes low volatility and low market beta. Unlike several accounting measures, Appendix A does not provide the exact beta estimator, volatility window, combination rule, or lag. This is a genuine reconstruction gap. The results should not be represented as a fully specified minimum-variance optimization or beta-neutral betting-against-beta implementation.

**Gross profitability.** The signal is

$
GP/A=(REVT-COGS)/AT.
$

Higher values indicate greater quality. There is no bottom-line earnings adjustment, R&D capitalization, or cash-flow reconstruction in this definition. Financials are ranked separately because their accounting structure can otherwise make them look mechanically unprofitable under this ratio.

## Empirical comparisons and principal numerical results

Table 1 establishes that the quality labels are neither identical nor uniformly opposed to value. Of 21 pairwise quality-return correlations, 18 are positive. Gross profitability's correlation with the book-to-price strategy is −0.58; the corresponding correlations are −0.38 for Grantham, −0.24 for Graham, +0.14 for earnings quality, and +0.20 for defensive equity. Gross profitability and earnings quality correlate −0.26. These are realized strategy-return correlations, not cross-sectional correlations of raw accounting ratios. The Gaussian model later uses a different correlation parameter for true stock-level factor loadings.

Table 2 compares standalone long–short outcomes. Gross profitability earns 2.70% annually, $t=2.15$, and three-factor alpha 5.21%, $t=4.65$. Traditional value earns 3.49%, $t=2.33$, but alpha −1.54%, $t=-2.27$, relative to the three-factor benchmark. Grantham quality earns −0.55%, $t=-0.37$, while its alpha is +4.84%, $t=4.90$. ROIC earns 2.17%, $t=1.16$, and alpha 4.66%, $t=2.78$. Piotroski earns 2.24%, $t=1.69$, and alpha 4.33%, $t=3.57$. Defensive equity's raw spread is −1.55%, despite alpha +3.45%.

The distinction is economically consequential. Gross profitability is the only one of these seven quality measures with a conventionally significant positive raw spread across the full universe. Other positive alphas often reflect negative market, size, and value exposures. Gross profitability has loadings approximately −0.08 on market, −0.02 on SMB, and −0.46 on HML; defensive equity has approximately −0.66, −0.86, and +0.39. A profitable hedging exposure is not equivalent to a high standalone return.

### Incremental information and size

Tables 3 and 5 perform spanning regressions. Their printed equation includes market, SMB, HML, momentum UMD, and one competing quality strategy:

$
y_t=\alpha+\beta_M MKT_t+\beta_S SMB_t+\beta_H HML_t+\beta_U UMD_t+\beta_x x_t+\epsilon_t.
$

The nearby prose describes the Fama–French factors more loosely; use the displayed five-factor specification when reconstructing the table. A positive significant intercept means the test strategy adds historically unspanned mean return relative to those controls. An insignificant intercept is not proof of economic equivalence, especially with correlated signals and finite samples.

Gross profitability retains annual alphas of 3.34% against Grantham, 3.56% against ROIC, and 4.40% against Piotroski, with t-statistics 3.03, 3.80, and 3.87. Grantham also survives against gross profitability: 3.07%, $t=3.16$. Thus the full-universe evidence is not that gross profitability uniquely absorbs every quality effect. Earnings quality retains 2.86%, $t=2.50$, against gross profitability. The broad “subsumes most” claim admits meaningful exceptions.

Within Russell 1000 stocks, Table 4 reports gross profitability's raw spread 1.95%, $t=1.49$, but alpha 4.99%, $t=4.60$. No large-cap raw spread, including traditional value, is conventionally significant. In the large-cap spanning tests, gross profitability retains alpha 2.97% against Grantham and 4.35% against Piotroski, while Grantham's residual alpha against gross profitability falls to 1.09%, $t=1.36$. Earnings quality again remains an exception, with 2.30%, $t=2.14$, against gross profitability.

Small-cap results are more dispersed. Graham earns 2.75%, $t=2.53$, gross profitability 3.32%, $t=2.99$, and earnings quality 2.02%, $t=2.45$. Their three-factor alphas are 4.10%, 3.85%, and 1.59%. Graham's incremental alpha against gross profitability is 3.12%, $t=3.03$, showing that a weak aggregate strategy may contain useful information in a restricted universe. These findings favor universe-specific validation rather than a universal ranking of quality signals.

## Why long-only integration differs from blending

For a diversified long-only portfolio, market risk dominates. An additional quality sleeve may sharply reduce benchmark tracking error while doing relatively little to total volatility. It can therefore improve an information ratio and lower a Sharpe ratio simultaneously.

Table 7 quantifies this mechanism. Traditional value has annual excess return 8.70%, volatility 16.2%, Sharpe ratio 0.54, CAPM alpha 3.36%, tracking error 7.46%, and information ratio 0.45. A 50/50 blend with gross profitability has return 7.90%, volatility 15.2%, Sharpe 0.52, alpha 2.40%, tracking error 3.52%, and information ratio 0.68. With Grantham quality the corresponding return is 7.22%, Sharpe 0.48, and information ratio 0.56. These are fixed blends, not an out-of-sample optimized allocation. The author's ex-post mean–variance argument for selecting 50/50 examples is not a prospective allocation rule.

Table 6's gross-profitability long side earns 7.10% with CAPM alpha 1.44%, $t=2.03$. Its further factor alpha is 2.74%, $t=4.17$. That table's heading says four-factor model although the displayed loadings and discussion identify market, SMB, and HML. The missing additional loading makes exact specification ambiguous; the discrepancy should not be hidden by calling every reported alpha the same object.

Integrated strategies instead rank each stock on value and quality jointly and buy the highest combined ranks. In Table 8, large-cap profitable value earns 9.20% annually versus 7.49% for traditional value, with CAPM alpha 3.68% versus 2.38%. Its three-factor alpha is 1.70%, $t=2.75$, versus −0.78% for value. The magic-formula row earns 8.15%, and Piotroski–So 7.83%. In small caps, profitable value earns 12.3% against traditional value's 11.7%; its CAPM alpha is 5.73% against 5.31%. The larger incremental result is therefore in large stocks, not uniformly across all universes.

Table 9 and Figure 2 report compounded total wealth and relative drawdowns. In large caps, an initial \$1 becomes \$595 for profitable value, \$269 for value, and \$111 for the benchmark. Maximum cumulative underperformance relative to the benchmark is −18.9% for profitable value against −43.0% for value. These are relative-performance drawdowns, not maximum absolute capital losses. One- and five-year benchmark outperformance frequencies are 72.2% and 81.3%, versus 55.7% and 67.5% for value. The paper does not provide an independent-trial interpretation or confidence interval for these overlapping horizon frequencies.

In small caps, terminal wealth is \$1,690 for profitable value versus \$1,302 for traditional value; relative drawdowns are −28.3% versus −34.6%. Table 9 has an additional “Book-to-price” row and apparent label inconsistencies in the small-cap block; those extra rows should not be treated as a fully documented additional strategy. The central comparison is supported by the clearly named rows and surrounding narrative.

## Appendix B: reconstructing the integration argument

Let each stock have true loadings $(\beta_1,\beta_2)$, jointly Gaussian with zero means, equal variance $\sigma_\beta^2$, and correlation $\rho$. Observed signals are $S_i=\beta_i+\varepsilon_i$, with independent Gaussian noise of equal variance $\sigma_\varepsilon^2$, independent of true loadings. Define $\sigma_S^2=\sigma_\beta^2+\sigma_\varepsilon^2$ and $q=\sigma_\beta^2/\sigma_S^2$. These are cross-sectional assumptions; the model does not assume observed strategy returns are jointly normal over time.

For a portfolio selecting the top fraction $a$ on $S_1$, Gaussian conditioning and the truncated-normal mean imply own-factor loading

$
L=\frac{\sigma_\beta^2}{\sigma_S}\frac{\phi(\Phi^{-1}(a))}{a}.
$

Its other-factor loading is $\rho L$. A 50/50 blend of the two pure portfolios therefore loads $(1+\rho)L/2$ on each factor. Selecting the top fraction $a$ on the combined standardized signals instead produces per-factor loading

$
L_{joint}=\frac{1+\rho}{\sqrt{2(1+\rho q)}}L.
$

Consequently, for nondegenerate parameters, the ratio of integrated to blended exposure is

$
\frac{L_{joint}}{L_{blend}}=\sqrt{\frac{2}{1+\rho q}}.
$

At zero correlation this is $\sqrt{2}$, approximately 1.414: each loading is about 0.707 of a pure loading rather than 0.5. Negative true-loading correlation makes the relative advantage larger. Perfectly observed signals give $\sqrt{2/(1+\rho)}$; vanishing signal reliability makes the ratio approach $\sqrt{2}$. The latter is a relative statement: as signal information disappears, absolute useful exposure also vanishes. At exact perfect negative correlation both equal-weight target exposures can degenerate, so the ratio should not be applied mechanically at that endpoint.

The proof uses the conditional expectation of a Gaussian variable given a linear signal and the mean of a truncated standard normal. No numerical optimizer or dynamic trading rule is required. It assumes symmetric variances and independent equal-quality noise; unequal reliability, nonlinear payoffs, correlated measurement error, costs, and portfolio constraints beyond selection are outside the result.

The equal-fraction comparison can give the blend more unique holdings. Appendix B therefore also compares a joint portfolio holding fraction $a$ with pure sleeves each holding $a/2$. The ratio becomes

$
\frac{\phi(\Phi^{-1}(a))}{\phi(\Phi^{-1}(a/2))}\sqrt{\frac{1}{2(1+\rho q)}}.
$

For negatively correlated loadings it remains above one when portfolios hold less than roughly 40% of stocks, according to the paper's discussion. This is a concentration comparison within the stylized model, not a universal empirical turnover or diversification guarantee.

Table 10 checks whether joint long–short strategies realize larger exposures to the corresponding pure strategies. Average value and quality loadings are 0.73 and 0.53; their reported sum averages about 1.27 versus 1.0 for a half-and-half blend. Profitable value earns 6.55%, $t=4.98$, with loadings 0.82 on pure value and 0.75 on pure profitability. After market, SMB, and those two pure strategies, its residual alpha is only 0.09%, $t=1.63$. Thus much of integration's gain is increased exposure to useful components, not a wholly new independent alpha.

## Reproduction priorities and limits

A reproduction should first validate accounting fields and information dates, then reproduce the pure spread tables before evaluating combined signals. The Grantham leverage orientation, Sloan field errors, defensive estimator, universe reconstruction, and magic-formula valuation choice are the principal unresolved specification issues. Compare both raw and benchmark-adjusted results; a benchmark hedge can look excellent in alpha while earning a weak raw spread. Confirm the momentum control in spanning tests and separately investigate the inconsistent Table 6 heading.

The evidence is historical and substantially in sample. There is no held-out tuning period, preregistered signal selection, multiple-testing adjustment for the entire horse race, or prospective validation of portfolio weights. The relatively low turnover and large-cap efficacy support implementability, but the cost estimates are not a measured capacity frontier. Likewise, reduced relative drawdowns do not eliminate absolute market losses or extended factor underperformance. Industry capital intensity may partly cancel between book-based value and profitability, but the paper does not prove exact sector neutrality.

The practical research takeaway is to treat gross profitability as a promising complement to valuation and test integrated security selection against a sleeve blend under identical constraints, costs, and universes. Preserve the distinction between signal economics, exposure efficiency, and residual alpha. The source supplies a strong methodological reason to care about construction; its incomplete field and estimator details still require documented choices before claiming an exact numerical replication.
