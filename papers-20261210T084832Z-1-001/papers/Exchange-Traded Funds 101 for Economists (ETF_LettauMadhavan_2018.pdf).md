# Exchange-Traded Funds 101 for Economists

Martin Lettau and Ananth Madhavan (2018), *Journal of Economic Perspectives* 32(1), 135–154; DOI 10.1257/jep.32.1.135. [Source PDF](<../../Finance/ETF_LettauMadhavan_2018.pdf>). All 22 supplied PDF pages were inspected: the final two are a later citing-article list, not original evidence. Printed page numbers below refer to the article. The separate six-page [publisher appendix](https://www.aeaweb.org/articles/materials/8440), dated December 14, 2017, was also read, including rendered regression equations.

## Why this matters

The ETF wrapper changes who trades, who supplies liquidity and who bears implementation costs. It is therefore inadequate to analyze an ETF simply as a mutual fund that trades throughout the day. Secondary-market ownership transfers, authorized-participant creation/redemption and underlying-asset trading are distinct flows. Confusing them can turn trading volume into a fictitious demand shock or mistake a stale valuation mark for an arbitrage profit.

This article's main contribution is an institutional and economic synthesis, with an empirical factor-exposure supplement. It distinguishes product types, explains how arbitrage links fund and basket prices, and argues that several widely discussed systemic-risk claims are overstated. Its favorable assessment is an interpretation of the evidence available in 2017, not a proof that every ETF is liquid or harmless under every stress. One author was BlackRock's global head of ETF and index-investing research; the article states that the views are the authors' own.

## Architecture: three markets rather than one flow

A traditional open-end mutual fund holds underlying assets and transacts with investors at end-of-day net asset value. Inflows or outflows not offset by opposite transactions can force the fund to trade its portfolio. An ETF also holds assets, but most investors trade existing fund shares with one another through an exchange or liquidity providers.

Authorized participants, or APs, have contracts allowing them to create and redeem large blocks of shares, called creation units, with the sponsor. In a typical in-kind creation, the AP delivers the prescribed basket and receives new ETF shares; redemption reverses the exchange. Cash transactions are also possible. Holdings and the next creation/redemption basket are described as published daily in the product setting considered here. The actual basket can be similar to rather than identical to the entire portfolio.

Figure 1 separates the investor–AP, AP–capital-market and AP–sponsor relationships. An investor sale does not mechanically imply redemption. It can be absorbed by another investor or intermediary holding inventory. Similarly, a creation does not establish that the underlying securities were all bought at the same instant; an AP may source inventory or hedge first. A study of flow-induced asset demand needs the net primary issuance/redemption series and the relevant basket trades, not gross exchange turnover alone.

The article reports a secondary-to-primary trading ratio of approximately 4:1 across ETFs in 2014. That is an aggregate historical statistic, not a fixed engineering ratio for each fund or day. Intraday liquidity and end-of-day issuance are linked but operate at different frequencies.

## Arbitrage, fair value and stale marks

If the ETF trades above an AP's estimate of the realizable basket value by enough to cover acquisition, financing, hedging and creation costs, an AP can buy the basket and sell or short ETF shares, then create shares to settle. At a sufficiently large discount the reverse trade can be attractive. This creates an economic linkage, not an identity between the quoted ETF price and a published NAV at every instant.

An operational representation is a no-trade band around an executable basket value: a premium must exceed the total cost and risk of the create-and-sell trade, and a discount must exceed those of buy-and-redeem. The article explains that mechanism but does not estimate a universal band width or print a complete arbitrage-control model. Costs, balance-sheet capacity, timing and uncertainty can make the band asymmetric and state dependent.

Published NAV is a valuation mark, often using the latest recorded underlying prices. The intraday indicative value may be disseminated every 15 seconds yet still use stale component marks. Japanese stocks are closed during much of the US session; updating the exchange rate does not update their local fundamental prices. Infrequently traded bonds create a similar problem. A liquid ETF may incorporate news faster than those marks, so its observed premium or discount can reflect price discovery rather than mispricing.

The article summarizes Madhavan and Sobczyk's model and evidence on correction speeds: US equity funds have shorter average half-lives of price deviations than international-bond funds. It does not reproduce their complete equations, estimated half-lives, sample filters or standard errors. Reproducing that cited study requires the original source. A replication of the conceptual claim must align price timestamps and distinguish a lagged NAV from an independently measured contemporaneous basket value before fitting mean reversion.

## Who bears transaction costs: reconstructing the example

On pp. 139–140, a mutual fund starts with assets of \$100 million and one million shares, so NAV per share is \$100. Subscriptions total \$5 million and redemptions \$20 million, giving a \$15 million net outflow. The underlying bid–ask spread is assumed to be 0.20%, implying a 0.10% one-way execution cost relative to the mid valuation. Fundamentals are held constant.

Selling \$15 million incurs \$15,000 in execution costs. The remaining total assets are therefore \$84,985,000 rather than \$85 million. With 850,000 remaining shares, per-share NAV is approximately \$99.98235. The paper refers to the remaining total as “net asset value”; distinguishing aggregate assets from NAV per share prevents a unit error. Remaining investors bear approximately 1.765 basis points on their retained assets in this simplified example.

In an in-kind ETF redemption, basket disposal costs are borne through the transactions of the investors and intermediaries causing the trade, rather than a sponsor sale funded by all continuing shareholders. If \$15 million of net redemptions actually occurs, the simplified remaining asset pool is \$85 million. If the same apparent selling is only a transfer of existing shares in the secondary market, the fund's assets need not shrink at all. These cases should not be conflated.

Externalization does not eliminate costs. Spreads, commissions, market impact, financing and any basket fees still affect the trading investor. The example also excludes price impact, tax effects, cash drag, portfolio turnover and deviations between redemption and holding baskets. It is an accounting illustration, not an empirical estimate that every ETF saves 1.765 basis points per redemption event.

## Costs, transparency and product distinctions

The article associates ETFs with lower distribution and recordkeeping costs, rule-based holdings and potential tax benefits from in-kind transfers. It notes that ETF fees are generally below active mutual-fund fees but can exceed those of passive index mutual funds. The appropriate comparison is therefore an exposure and service bundle, including trading costs and advice charges, rather than expense ratio alone.

Its discussion of taxes, distribution commissions and disclosure describes the historical institutional setting, not current legal or tax guidance. The size of any tax benefit depends on jurisdiction, investor status, holdings and realized distributions. Intraday tradability can be valuable for exposure management yet encourage excessive turnover; the paper raises that possibility without estimating a causal ETF overtrading effect.

Product identity is central. A plain physical unlevered fund owns a portfolio. An exchange-traded note is an issuer debt obligation and exposes the holder to issuer solvency. A synthetic product adds derivative-counterparty arrangements. Leveraged or inverse products have different exposure mechanics; commodity-futures products need not follow spot commodity returns. A futures position's roll and financing components cannot be inferred from the spot-price chart alone.

The article's factor descriptions also contain a sign issue: CMA means conservative investment minus aggressive investment, so its usual long side is lower-investment firms and short side higher-investment firms. The text's explanatory sentence reverses that ordering. HML similarly distinguishes high book-to-market value from low book-to-market growth stocks. A long-only factor ETF is not the same portfolio as a theoretical dollar-neutral academic factor.

## Historical scale and classification data

As of September 2017 the article reports global exchange-traded assets of approximately \$4.3 trillion across about 6,300 vehicles, compared with equity and fixed-income market values exceeding \$160 trillion. Equity accounts for over 78%; bonds approximately 17%, or \$740 billion. These dates and denominators are part of the evidence and should not be presented as current market totals.

Table 2 uses 2015 figures, in millions of dollars:

| Equity category | AUM |
|---|---:|
| Market-cap based | 1,007,059 |
| Sector | 273,753 |
| Factor/smart beta | 435,701 |
| Other | 11,527 |
| Total | 1,728,040 |

Factor/smart beta is approximately 25.21% of that total. Its subcategories include growth/value at 230,529; dividend at 92,367; equal weight at 28,918; low volatility at 23,810; multifactor at 42,246; and single-factor at 17,830. The single-factor breakdown includes momentum at 3,840, quality at 2,474, value at 2,068, size at 4,463 and other at 4,985. The categories are a taxonomy, not necessarily independent causal factor exposures.

Table 1 separately lists benchmark counts and AUM by product type. Its sector count is 204 although nearby prose says 208. Such differences should not be silently reconciled by inventing an extra classification. The two tables describe different breakdowns; their numbers should not be combined without confirming geographic and product-universe definitions in the underlying ICI data.

For 2007–2015 the source reports inflows exceeding \$425 billion into passive mutual funds and \$730 billion into ETFs, against \$835 billion outflows from active mutual funds. These flows document a shift in vehicles. They do not by themselves identify whether fees, performance, advice incentives or investor preferences caused it.

## Empirical appendix: reported experiment and limits

The [appendix](https://www.aeaweb.org/articles/materials/8440) studies 2,407 US active CRSP funds, January 1980–December 2014. Fund excess returns are regressed on market excess return; then SMB, HML and UMD; then RMW and CMA; finally 12 industry factors. Median $R^2$ rises from 84% to 90% and ultimately about 94%. These measure explained variance, not replicated expected returns or executable ETF performance. Mean annualized net return is 5.70%, versus 7.79% for the index; mean four-factor alpha is −0.66%.

A cross-sectional alpha-on-$R^2$ slope is −1.1, t-statistic −2.53. Its stated endpoint predictions differ by 1.22 percentage points over an $R^2$ change of 0.25, inconsistent with that slope under ordinary percentage-point units. Exact screens, frequency, share-class treatment and inference settings are omitted. Referenced figures and Table A1 are absent from the six-page supplement. Academic factors ignore implementation costs; higher in-sample $R^2$ does not establish investable replication or lack of managerial skill.

## Closure, lending and settlement mechanisms

A physical fund closure is not analogous to issuer bankruptcy: the underlying portfolio still exists and liquidation or in-kind distribution can return value. Nonetheless, timing, spreads, taxes and liquidation costs can matter. The article contrasts this with unsecured Lehman exchange-traded notes in 2008, where there was no segregated physical portfolio to distribute in the same way.

Short selling can create lending claims and synthetic economic exposures exceeding shares outstanding, but it does not create additional valid redemption units. Redemption proceeds are released against delivery of actual ETF shares. An investor who has lent shares cannot redeem a merely notional claim without arranging delivery. This settlement mechanism undermines a simple “too many longs exhaust the assets” argument. It does not prove that concentrated failed deliveries, recalls or broker problems could never disrupt trading.

The source describes typical lending collateral of 102–112% and historical limits and safeguards. Collateral reduces exposure but is not a guarantee against gaps, wrong-way risk, reinvestment losses or operational failure. Whether lending revenues compensate investors depends on contractual sharing, expenses and residual risks, none of which are quantified fund by fund here. Lending the underlying portfolio and an investor lending ETF shares are related but separate activities.

## Liquidity mismatch and flash events

The authors argue that secondary trading can add a liquidity layer because investors can exchange ETF shares without forcing the basket to trade. This is a useful mechanism but does not imply unlimited executable liquidity. Observed dollar turnover is not equivalent to market depth or a bound on liquidation costs. If all APs cease arbitraging, shares may trade more like a closed-end fund with wider discounts or premiums.

A cited survey covers 931 US ETFs with \$1.8 trillion AUM and reports about 38 APs on average for the largest funds. Many contractual APs can reduce reliance on a single institution. The number contracted is not the same as the number actively quoting under stress, and their balance-sheet constraints may be correlated. The article's view that simultaneous withdrawal is unlikely is not a stress-tested probability estimate.

ETFs were disproportionately affected in the May 6, 2010 flash crash. The authors emphasize fragmentation and aggressive sweeping orders rather than attributing dislocations solely to the wrapper. Treasury and currency flash events provide examples of abrupt liquidity loss where ETF activity was minor. Those comparisons show that ETF structure is not necessary for a flash event; they do not establish that it can never amplify one.

The article reports that creation/redemption-related stock trades account for only about 5% of US stock-market trading. This aggregate scale argument is distinct from a causal estimate of effects at the margin, particularly in a concentrated asset or stressed interval. Gross secondary ETF turnover should not be assigned that same underlying-demand interpretation.

## Price impact, indexing and a research reconstruction

The source argues that capitalization-weighted funds hold proportional slices of the market and are price takers, while active capital still determines prices. It also notes that correlations have risen and fallen during periods with different indexing penetration, so contemporaneous growth in ETFs and correlation does not identify causation.

The accounting fact that aggregate non-index holdings equal the residual market does not prove that each marginal inflow into an index comes from selling a proportional cross-section of all non-index assets. Marginal financing, basket composition, substitution and demand elasticity can differ. Consequently proportional ownership alone is insufficient to rule out temporary flow effects. The article itself acknowledges that the theoretical effect of basket trading on underlying liquidity is ambiguous and an empirical question.

A replication of its institutional mechanisms would collect creation/redemption baskets, share counts, exchange transactions, executable underlying quotes and timestamped NAV inputs. It would separate stale-price effects, primary flow and ownership transfers before estimating price adjustment. A causal study would also need a source of variation that distinguishes ETF demand from the news moving both the fund and its holdings. Such designs are extensions, not tests completed in this survey.

The defensible practical takeaway is to analyze the specific product, trading mechanism and data clock. The paper offers a strong framework for avoiding mechanical misconceptions about redemptions, premiums and shorting. Its descriptive evidence and theoretical reasoning leave room for state-dependent arbitrage limits, product-specific counterparty risk and empirical disagreement about effects on underlying markets.
