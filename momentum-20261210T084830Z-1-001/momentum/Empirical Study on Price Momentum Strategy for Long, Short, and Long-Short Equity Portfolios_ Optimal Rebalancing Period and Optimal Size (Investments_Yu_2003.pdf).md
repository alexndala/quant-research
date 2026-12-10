# Empirical Study on Price Momentum Strategy for Long, Short, and Long-Short Equity Portfolios: Optimal Rebalancing Period and Optimal Size

Susana Yu and Avner Wolf. *The Journal of Wealth Management*, Summer 2003, pp. 73–87. [Source PDF](<../../Finance/Investments_Yu_2003.pdf>). All sixteen PDF pages were read, including the ten exhibits, references, and final rights page. The title’s slash is represented by a hyphen in this note’s filesystem title. Numerical tables and the margin-return equations were checked visually.

## Why this matters

Momentum implementation requires choosing how many ranked stocks to include and how frequently to replace them. Those choices trade signal concentration against diversification and turnover. Yu and Wolf examine a fixed six-month price-momentum signal over portfolio sizes up to 200 stocks, several holding periods, and four assumed round-trip trading-cost rates. They also compare a simple short-return treatment with a funded short-account model that includes initial margin, interest on that margin, and a rebate on short-sale proceeds.

The principal contribution is an empirical implementation grid, not a new momentum signal or a general optimal-control solution. Its best configurations are selected from the same historical sample used to estimate performance. Most headline monthly factor-adjusted returns are not statistically different from zero even before accounting for this selection. The financing model changes reported returns enough that collateral accounting is as consequential as the ranking rule. An educated implementation should therefore reproduce the portfolio ledger and exposure denominator before interpreting the reported optimal sizes as investment recommendations.

## Data, eligibility, and ranking

Monthly return observations come from CRSP, July 1990–June 2000. Annual balance-sheet observations come from COMPUSTAT for 1989–1999. Eligible instruments are domestic primary common stocks on NYSE, AMEX, and Nasdaq. Closed-end funds, REITs and other trusts, ADRs, and foreign stocks are excluded. The study restricts its sample to the 2,000 firms with the largest market equity, arguing that survivorship bias in COMPUSTAT should be less severe among large companies.

That restriction does not itself eliminate survivorship bias. The paper does not clearly specify the timestamp of the top-2,000 selection, whether it is refreshed monthly, how identifiers are linked, or how historically failed firms enter the merged sample. Neither does it provide an annual or monthly constituent count, price floor, minimum listing history beyond the ranking window, or a complete missing-data policy. A replication needs point-in-time market capitalization and should distinguish a dynamically selected top-2,000 universe from a fixed list selected using later information.

At the beginning of each month, rank stocks in descending order of their compound return over the previous six months. A compatible explicit signal is

$
M_{i,t}=\prod_{s=t-6}^{t-1}(1+r_{i,s})-1.
$

The long side purchases past winners; the short side is intended to sell past losers. Portfolio size $N$ ranges from one to 200 securities, and holding length $K$ ranges from one to twelve months in the stated design. No one-month skip or one-week gap is specified. Do not import such a gap from other momentum studies. The source describes the standard momentum construction but does not fully specify stock weights; its turnover example uses equal-size positions, making equal initial weighting a reasonable reconstruction assumption that should be documented.

If a stock delists during a holding month, its partial-month return is used as the full monthly return. Thereafter its return is set to zero through the end of that holding period, so the proceeds are not reinvested. This is a cash-like continuation convention, not reinvestment in the market or redistribution among surviving stocks. The source does not explain how CRSP delisting-return fields, terminal distributions, or missing partial returns are reconciled. That omission is especially material for short positions and losing stocks.

The reported data window must also be distinguished from the available preformation history. Six-month signals at the start of July 1990 require earlier return observations. The source does not separately identify that prehistory or state whether the first reported months are omitted until a signal is available.

## Overlapping vintages, replacement, and costs

The method forms a new ranked cohort every month and maintains $K$ overlapping vintages. Each month, approximately $1/K$ of portfolio capital reaches its scheduled revision date. The other vintages continue to be held. The source’s example is a fifty-stock portfolio with a five-month holding period: one fifth of the account is eligible for revision in each month.

Costs are applied to the fraction of stocks actually replaced in the expiring sleeve. If ten out of fifty names are changed and the round-trip cost is 0.5%, the portfolio-level deduction is

$
\frac{10}{50}\times0.005\times\frac15=0.0002=0.02\%.
$

In general, with $m_t$ replaced equal-weight positions, its example implies a deduction $c_t=(m_t/N)c_{RT}/K$, where $c_{RT}$ is the assumed round-trip rate. This is an executable starting point, but it is not a complete transaction-cost model. Weight drift, partial replacements, names shared between vintages, netting between purchases and short-covering, and changes in market values can alter actual turnover. The paper does not supply a weight-level ledger or say whether sleeves are periodically re-equalized.

The four tested round-trip rates are 0%, 0.5%, 1%, and 2% of traded stock value. These are hypothetical sensitivity scenarios rather than measured stock-specific costs. There is no market-impact function, liquidity participation limit, separate locate fee, recall model, or variable borrow spread by security. Equal costs across names also mean that adding more stocks affects turnover through the replacement fraction and signal dilution, not through an explicitly modeled fixed cost per name.

The article is inconsistent about the sign of the unmodified combined return: p. 74 describes short minus long, while p. 81 describes subtracting the short portfolio from the long portfolio. A conventional winner-minus-loser spread is $r_W-r_L$, where $r_L$ is the return of the underlying loser stocks. If the symbol for the short leg already means the short seller’s payoff, that payoff must instead be **added**. These conventions cannot be mixed. The intended long-winner/short-loser exposure is clear, but exact reconciliation of the published series requires knowing what each stored short-return variable represents.

## Factor-adjusted performance estimator

The regression model is a Fama–French three-factor time-series specification:

$
R_{p,t}-R_{f,t}=\alpha_p+b_p(R_{M,t}-R_{f,t})+s_pSMB_t+h_pHML_t+\varepsilon_{p,t}.
$

The tables call $\alpha_p$ the monthly risk-adjusted return. It is a regression intercept, not the portfolio’s raw mean return, a Sharpe ratio, or a geometric growth rate. The source uses the CRSP three-month Treasury-bill yield as its approximation to the risk-free rate. It runs a regression with a value-weighted sample-stock market return and another with an equally weighted market return, but does not clearly map every reported exhibit to these alternatives. The conversion of a quoted bill yield to a monthly return is not specified.

The factor construction uses NYSE breakpoints applied to NYSE, AMEX, and Nasdaq stocks. Size splits at the NYSE median market equity; book-to-market splits at the 30th and 70th NYSE percentiles. Book equity is shareholders’ equity plus deferred taxes and investment tax credit when available, less preferred-stock book value. Book-to-market for June of year $t$ uses fiscal-year book equity from calendar year $t-1$ and market equity at December $t-1$.

Six portfolios are formed from the independent small/big and low/middle/high book-to-market sorts. Monthly value-weighted returns are calculated July $t$–June $t+1$, and portfolios are reformed the following June. The prose also says allocation occurs at each month-end, leaving a tension between monthly sorting language and annual June reconstitution. The annual calendar is the most explicit holding description, but a faithful replication should resolve rather than conceal that conflict.

The usual factor formulas consistent with those six cells are

$
SMB=\frac{S_L+S_M+S_H}{3}-\frac{B_L+B_M+B_H}{3},\qquad
HML=\frac{S_H+B_H}{2}-\frac{S_L+B_L}{2}.
$

These are a transparent reconstruction of the cited method; the source does not print the complete formulas or all security-level construction details. Preferred-stock valuation hierarchy, negative-book-equity handling, missing accounting data, and the exact factor universe relative to the top-2,000 restriction remain unspecified.

Standard errors are not described in sufficient detail to establish whether they allow for autocorrelation from overlapping vintages. The study does not reserve a test sample, adjust inference for searching across sizes and holding periods, or report confidence sets for the location of an optimum. Applying an excess-return regression to an unfinanced zero-cost spread also requires a declared cash-account convention; subtracting a risk-free rate mechanically without defining invested capital can change the intercept.

## Selected configurations and reported significance

Exhibit 1 reports these sample maxima. Returns are monthly alphas in percent, with the published alpha $t$ statistics.

| Portfolio | Round-trip cost | Holding period | Stocks | Monthly alpha | $t(\alpha)$ |
|---|---:|---:|---:|---:|---:|
| Long | 0% | 1 month | 39 | 0.354% | 0.570 |
| Long | 0.5% | 7 months | 57 | 0.104% | 0.260 |
| Long | 1% | 7 months | 57 | 0.034% | 0.080 |
| Short | 0% | 6 months | 46 | 0.366% | 0.930 |
| Short | 0.5% | 6 months | 46 | 0.284% | 0.720 |
| Short | 1% | 9 months | 34 | 0.221% | 0.580 |
| Short | 2% | 10 months | 31 | 0.113% | 0.300 |
| Long/short | 0% | 6 months | 35 | 0.882% | 1.340 |
| Long/short | 0.5% | 8 months | 57 | 0.736% | 1.340 |
| Long/short | 1% | 8 months | 57 | 0.612% | 1.120 |
| Long/short | 2% | 8 months | 57 | 0.364% | 0.660 |

The summary exhibit does not provide a 2%-cost long-only optimum. None of its alpha statistics reaches the usual 5% two-sided significance threshold. A positive maximized estimate is therefore not evidence that the estimated optimal strategy has a reliably positive population alpha. Searching thousands of related candidates would further weaken naive selected-strategy inference.

For no-cost long portfolios, 182 of the 200 sizes achieve their best alpha at a one-month holding period. At 1% cost, seven and eight months dominate many sizes: Exhibit 3 counts 93 sizes favoring seven months and 94 favoring eight months. The globally largest alpha is the 57-stock, seven-month configuration, but a nearby holding length can be best for many other sizes. Thus “optimal holding period” depends on whether the objective is the global maximum or the modal best period across $N$.

For no-cost shorts, six, seven, and eight months are best for 58, 57, and 60 sizes, respectively. The global maximum is 46 stocks held six months. At 1% cost, nine months is best for 171 sizes, compared with five favoring eight months and seventeen favoring ten; the global maximum is 34 stocks held nine months. Higher costs shift short rebalancing toward longer intervals.

For the no-cost long/short account, Exhibit 3 says seven months is best for 131 sizes, while the global maximum in Exhibits 1 and 3 is the 35-stock **six-month** portfolio at 0.882%. The prose on p. 80 instead assigns that same maximum to seven months. This is an unresolved source inconsistency, not a reason to change the table silently. At 1% cost, eight months is best for 174 sizes and gives the global 57-stock maximum of 0.612% per month.

The no-cost long optimum has market beta 1.685, SMB loading −0.208, HML loading −0.818, and $R^2=0.636$. The no-cost short optimum has beta −1.359, SMB −0.345, HML +0.447, and $R^2=0.778$. The combined optimum has beta +0.251, SMB −0.500, HML −0.476, and $R^2=0.103$. Its estimated beta has $t=1.36$, but statistical insignificance does not establish exact neutrality. At 1% cost, the selected long/short beta is +0.144, HML −0.429, and $R^2=0.089$.

The low combined $R^2$ means the factors explain little of its monthly variation; it does not mean there is no risk, that the model is invalid, or that alpha must be significant. Likewise, negative factor loadings describe covariance exposures, not general claims that size or financial distress causes returns.

## Portfolio breadth and the meaning of optimal size

The empirical curves and distributions favor intermediate breadth. Very small portfolios, especially roughly one to twenty names, produce unstable and often poor factor-adjusted performance. Many top-ranked long configurations contain 50–69 names, short configurations 30–59, and combined configurations 30–69. Returns tend to flatten around 80–100 names and decline when more than 100 names are included, especially on the short and combined sides.

This pattern plausibly reflects a tradeoff between diversifying individual-stock noise and diluting a ranked signal by moving farther down the list. The paper calls it an economy and diseconomy of scale, but it does not estimate an operational scale-cost function or assets-under-management capacity. Number of names is not portfolio dollar size. Nor do these curves prove the prose claim that all unique risk has vanished around 80–100 stocks: residual correlations, industry concentration, and unequal exposures can persist.

Exhibits 6–7 tabulate where the ten best and ten worst alphas occur across sizes and holding lengths. These are repeated rankings of nested portfolios, not independent observations. A 39-stock and 40-stock winner portfolio share nearly all their holdings, so a broad cluster of high results gives useful stability information but not dozens of independent confirmations. No resampling analysis or out-of-sample test establishes that 39, 46, or 57 is a stable optimum rather than a sample-specific maximizer.

The article’s distribution exhibits often list holding periods one through nine and twelve months, while the stated search spans one through twelve and the short optimum at 2% is ten months. The displayed subsets should not be mistaken for a complete return surface over the stated design. Similarly, some figure legends and prose references are inconsistent with the long-only optimum’s one-month horizon. Exact grid reconstruction requires the underlying results, not just tracing the published curves.

## Funded shorts: leverage, collateral interest, and rebates

The modified short model follows Alexander’s margin-account setup. Sell a share for $P_0$, post margin $mP_0$, and later cover at $P_1$ while paying dividend $D$. The initial-margin account earns rate $r_{f1}$, and short-sale proceeds earn $r_{f2}$. Dividing profit by posted margin yields the explicit accounting identity

$
R^{short}=\frac{P_0-P_1-D}{mP_0}+r_{f1}+\frac{r_{f2}}{m}
=-\frac{R^{stock}}{m}+r_{f1}+\frac{r_{f2}}{m},
$

where $R^{stock}=(P_1-P_0+D)/P_0$. This sign is necessary: a rising underlying price hurts the short seller. The source’s equation (1) has an ambiguous positive shorthand for its intermediate return term, while equation (2) explicitly gives negative expected stock return. The cash-flow identity above resolves the economic sign without claiming that the printed shorthand is internally consistent.

The chosen initial margin is $m=0.5$. Interest on posted margin is prime plus 1.25%; the rebate on short-sale proceeds is prime minus 0.50%. The background discussion mentions a 35% maintenance requirement, but no dynamic margin-call or forced-liquidation algorithm is implemented in the reported method. The source does not give the prime-rate series, the annual-to-monthly conversion, compounding, changing margin balance, or how rates vary through an overlapping holding period. These omissions are material when interpreting large monthly alpha changes.

If total investor equity is $E$, allocating two thirds to a fully paid long account creates long notional $2E/3$. Allocating one third as 50% short margin creates short notional $(E/3)/0.5=2E/3$. The combined account is initially dollar neutral, with gross notional $4E/3$. Its return under these simplifying assumptions is

$
R^{combined}=\frac23R_W+\frac13R^{short}
=\frac23(R_W-R_L)+\frac13r_{f1}+\frac23r_{f2}.
$

This is a derived clarification of the leverage convention. Equal long and short **notional** is not equal equity allocation, and neither ensures zero beta when winner and loser betas differ. Dynamic neutrality also requires rebalancing as prices and margin change, which is not fully specified here. The source’s phrase “truly market neutral” is therefore stronger than the accounting establishes.

## Modified results and numerical cautions

Exhibit 10 makes the financing effect tangible. For a 31-stock short portfolio held one month with zero trading cost, reported monthly alpha changes from 0.194% to 2.778%. For a one-stock short account, it changes from −3.638% to −4.885%. A sixty-stock short portfolio held six months changes from 0.318% to 3.033%. These changes combine leverage and modeled interest/rebate income; they should not be described as improved stock-picking skill.

For the combined account, the one-stock, one-month no-cost alpha changes from −4.506% to −2.476%, while the sixty-stock, six-month figure changes from 0.318% to 1.093%. At 1% cost, that latter modified figure is 0.931%. The exact monthly interest assumptions need to be reconciled before accepting these unusually large financing-related uplifts as implementable returns.

There is an additional apparent table problem: every unmodified six-month entry for the four displayed sizes and four cost rates is identical in the short-only and long/short panels of Exhibit 10. Distinct portfolios can occasionally share an estimate, but duplication of the entire displayed block raises a transcription or labeling concern. The article does not explain it. These entries are reported here as source values, not independently verified outputs.

The financing adjustment is not a simple universal multiplication of returns. Interest adds a time-varying intercept component while margin scales underlying exposure; changing the combined equity weights changes the interpretation again. Costs do appear to have similar incremental effects before and after adjustment in several examples: the 31-stock, six-month combined original alpha falls 0.342% to 0.259% when costs rise from zero to 0.5%, while its modified alpha falls 1.060% to 0.978%. Those are about eight basis points per month, not a general proof that leverage leaves transaction costs unchanged.

## Reimplementation boundaries and takeaways

A reconstructing researcher should maintain separate series for underlying winner and loser stock returns, short trading P&L, posted margin, interest on that margin, short-sale proceeds, rebates, dividends owed, and trading costs. Establish consistent capital denominators before computing combined returns and factor alphas. Reproduce the paper’s delisting convention and a separately labeled alternative using complete terminal returns. Keep annual accounting lags and the exact signal vintage visible in the data pipeline.

Build the full size-by-holding-by-cost surface rather than select only the reported maxima. Verify the six-versus-seven-month contradiction, factor-reconstitution calendar, and duplicated Exhibit 10 block. Estimate uncertainty allowing for overlapping vintages, nested candidate portfolios, and in-sample maximization. A separate validation window and stability analysis around broad ranges of $N$ would be new work required to turn an in-sample ranking into a robust operating rule.

The paper supports the practical proposition that turnover costs can lengthen preferred holding intervals and that concentrating in a few extreme ranks can be unstable. It does not establish a universal optimal number of stocks or a statistically secure positive alpha. Its most valuable implementation lesson is that financing, exposure normalization, and turnover accounting must be specified as carefully as the momentum signal. Missing inputs and internal inconsistencies should be resolved before reproducing the headline return magnitudes.
