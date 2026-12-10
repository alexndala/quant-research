# Risk Exposures

Michel Crouhy, Dan Galai and Robert Mark, five-page encyclopedia entry; publication date is not displayed. [Source PDF](<../../Finance/EncyclopediaQuantFinance/RiskExposures.pdf>). The reference list includes material through 2007. This is a taxonomy of financial and organizational risk, not an estimated risk model or new empirical study. Historical regulatory descriptions and examples are summarized as historical context, not current legal requirements.

## Why this matters

A position can be locally hedged against one market factor while retaining credit, basis, financing, operational and legal exposure. A taxonomy helps a researcher identify those omitted channels before compressing risk into a volatility or VaR number. The article's useful contribution is the connection between conventional market risks and risks arising from contracts, balance sheets, funding, systems and reputation.

Its opening association of risk with volatility is deliberately broad and should not be read as an exhaustive definition. A known liability can create a liquidity crisis without volatile marked returns, and rare defaults or operational events are not well described by ordinary daily standard deviation. The discussion itself extends beyond that opening definition.

## Market risks and imperfect hedges

Figure 1 separates equity, interest-rate, FX and commodity market risks. Market risk includes adverse changes in prices and rates, whether from explicit directional positions or imperfect relationships between ostensibly offsetting trades. Tracking error is market risk measured relative to a benchmark; basis risk is the possibility that an exposure and its hedge diverge.

A precise local reconstruction is

$
\Delta V\approx g'\Delta x,\qquad \operatorname{Var}(\Delta V)\approx g'\Sigma_xg,
$

where $g$ contains sensitivities in consistent price/rate units. This equation is added explanatory notation; the entry does not estimate $g$ or $\Sigma_x$. A scalar zero-beta constraint eliminates only one projected exposure. A full-rank residual sensitivity vector can remain large, and nonlinear instruments introduce curvature beyond this approximation.

Interest-rate risk depends on maturities, reset dates, cash-flow timing and nominal amounts on both assets and liabilities. A parallel-shift hedge does not neutralize changes in curve slope or curvature. Even matching maturity does not remove basis: the source compares three-month Treasury bills with Eurodollar funding. Both involve three-month rates, but government and bank-credit rates can move differently. A hedge should therefore identify the actual curve and spread factors, rather than matching only a duration label.

For an institution's balance sheet, gap risk arises from different rate sensitivities of assets and liabilities. A simple explanatory dollar-duration calculation is $\Delta E\approx-(D_AA-D_LL)\Delta y$, with $A,L$ market values and $D_A,D_L$ modified durations. This is only a common-factor, first-order reconstruction. Deposit behavior, repricing options, yield-curve basis and nonlinear cash flows can make the simple gap inadequate. The entry supplies no deposit model, maturity buckets, stress magnitudes or optimization procedure.

Equity risk separates broad-market effects from issuer-specific business and management events. Diversification reduces specific risk only under suitable limits on concentration and dependence; it does not eliminate common equity-market risk merely by holding many stocks. The source's statement about diversifying away idiosyncratic risk should not be interpreted as a guarantee for a finite, crowded or correlated portfolio.

FX risk can arise from business operations without any deliberate currency speculation. A foreign asset's home-currency value combines its local value and exchange rate. If $S$ is home currency per foreign unit, $V_H=SV_F$ and $dV_H\approx V_FdS+SdV_F$. Valuation and hedging can also require both countries' interest-rate curves. Hedging accounting translation does not necessarily hedge long-run competitive or operating-cash-flow exposure.

Commodity risk reflects storage, perishability, concentrated supply and changes in market depth. The article distinguishes precious/base metals, agricultural products and energy. These are economically different systems: electricity cannot simply be modeled as gold with another volatility input. Its broad claim that commodities often exhibit higher volatility and more discontinuities is contextual, not a supplied universal cross-asset estimate. The entry provides no common dataset, sample period or test of that comparison.

## Credit exposure is state dependent

The source distinguishes default from deterioration in credit quality. For a bilateral claim, current replacement exposure is approximately $E_t=\max(V_t,0)$ before collateral and netting. If the counterparty defaults when the firm is owed money, loss depends on what is recovered. Derivative notional is not the same as replacement value, and neither is necessarily the same as an exposure at future default.

The article's statement that credit risk matters only when a position has positive value refers to this unilateral replacement-loss concept. It is not a reason to ignore today's negative-valued derivative. Its value can become positive before maturity; collateral disputes, closeout rules, funding and bilateral effects can also matter. Risk measurement therefore needs a future exposure profile, not only the sign of today's mark.

A helpful schematic loss is

$
L=\mathbf1_{\{\tau\leq T\}}(1-R_\tau)E_\tau,
$

with default time $\tau$, recovery fraction $R_\tau$ and exposure at default $E_\tau$. This reconstruction illustrates the source's distinction; it is not a calibrated model in the PDF. Replacing the expectation of the product by default probability times average loss severity times average exposure requires dependence assumptions. Wrong-way exposure can invalidate that factorization. The entry does not specify a default-intensity process, recovery distribution, netting agreement or collateral simulation.

## Funding liquidity and asset liquidity

Funding liquidity concerns the cash needed to roll debt, meet margin or collateral calls, and satisfy withdrawals. Asset liquidity concerns the cost or inability to transact at the displayed market price. They are linked: falling executable collateral values or rising haircuts can require cash precisely when asset sales are expensive.

The source suggests cash buffers, credit lines and monitoring borrowing capacity under stress. A committed facility and an uncommitted expectation of borrowing are not equivalent resources. Similarly, a quoted mark need not be the liquidation value available for a large position. An implementation should distinguish cash-flow dates, collateral eligibility and haircuts from portfolio P&L, rather than assuming a small VaR implies adequate cash.

The article does not specify a liquidity-adjusted VaR, liquidation-cost curve, redemption shock or stress-haircut matrix. It identifies the channels that such a model should represent. Quantifying the feedback between forced sales, prices and funding would require an additional behavioral model and data.

## Operational, legal, business and reputation risks

Operational risk includes systems failure, fraud, inadequate controls, data-entry mistakes and process errors. The endnote lists internal/external fraud, employment and safety issues, client/product practices, physical damage, business interruption and execution/process failures. These categories are not mutually independent stochastic factors, and summing separately estimated capital charges would not automatically produce a coherent joint-loss model.

The source associates derivatives with heightened operational demands because of leverage and valuation complexity. This is a practical warning, not a theorem that every derivative is operationally riskier than every cash instrument. The controls needed depend on contractual complexity, trading scale, automation and reconciliation quality. It supplies no loss-frequency/severity distribution or evidence that a particular control quantitatively reduces losses.

Legal and regulatory risk concerns capacity to contract, enforceability, documentation, tax changes and disputes. The historical examples explain how a modeled cash flow may fail to be collectible or may change after a rule change. The PDF provides no jurisdiction-specific legal test and should not be used as current legal advice. The research implication is to treat legal terms and enforceability assumptions as part of the exposure definition rather than as a footnote after pricing.

Business risk concerns demand, pricing and production costs; strategic risk concerns major uncertain investments and possible write-offs. Reputation affects customer, creditor and regulator confidence and can connect conduct events to franchise-value loss or withdrawals. These labels overlap causally: a failed strategy can damage reputation, which can worsen funding. Classifying the same underlying event in several columns is not evidence of diversification across those columns.

The source cites a 2004 PwC/EIU survey of 134 international banks: 34% called reputation the largest risk to market/shareholder value, versus 25% each for market and credit risk. These are respondents' rankings, not shares of measured economic-capital consumption or estimated future loss probability. Sampling uncertainty, response selection and scandal salience are not analyzed. The article also describes the 2003 launch of the Equator Principles as an example of institutional responses to environmental/social concerns, without establishing their empirical effectiveness.

## Reconstruction boundary and practical use

There are no calibrated parameters, experimental design, backtest results or quantitative validation tables. The entry provides a structured exposure inventory. To operationalize it, map each position or activity to its actual cash flows, state variables, counterparties, funding dates, contractual constraints and failure channels; then choose measurement methods appropriate to each channel. Market sensitivities, default-event loss, cash-flow liquidity and operational scenarios need not share one statistical representation.

The strongest takeaway is that a hedge has to be named with respect to a risk. Duration neutrality is not curve neutrality, market-beta neutrality is not complete independence, positive current collateral is not guaranteed future liquidity, and a modeled value is not assured legal collectibility. The taxonomy is useful when it exposes those gaps; it does not itself quantify or eliminate them.
