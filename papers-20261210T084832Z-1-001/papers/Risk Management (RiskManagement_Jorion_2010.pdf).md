# Risk Management

Philippe Jorion (2010), *Annual Review of Financial Economics* 2, 347–365; DOI 10.1146/annurev-financial-073009-104045. [Source PDF](<../../Finance/RiskManagement_Jorion_2010.pdf>). The article occupies PDF pages 1–19; pages 20–21 are the volume contents. Printed pagination is used below. This review is distinct from Jorion's short encyclopedia entry “Market Risk.”

## Why this matters

A position-based risk system answers what could happen to the portfolio held now, rather than assuming that historical portfolio returns describe today's exposures. Jorion's central contribution is an integrated account of that architecture: collect positions, map them to factors, model factor changes, revalue the portfolio and validate the resulting loss forecasts. The system is more valuable than a single reported VaR because it can evaluate concentrations, changing assumptions and stress scenarios.

The review's second message is that a model designed for ordinary short-horizon market variation becomes less trustworthy when used for rare one-year solvency events, illiquid liquidation or system-wide feedback. Those changes require more than selecting a higher confidence level. They challenge the assumed portfolio, market process and price-taking behavior.

This is a methodological review with worked illustrations, not a new calibrated model or a prospective empirical contest. Its regulatory and market-size statements describe the setting through 2010. They should not be interpreted as current capital rules, exchange specifications or legal requirements.

## Exposure is only one input to risk

The paper separates sensitivity from the distribution of the factor that changes. A large sensitivity to a stable factor can have a different risk profile from a smaller sensitivity to a volatile factor. For a smooth instrument value $P(f)$, the local relation is $\Delta P\approx\nabla P'\Delta f$; risk measurement combines that mapping with a joint distribution for $\Delta f$.

For a bond priced from yield $y$, Macaulay duration $D$ gives

$
\Delta P\approx-\frac{DP}{1+y}\Delta y.
$

The illustration is a ten-year 5% coupon bond at a 5% yield, with duration about 8.1 years. A one-percentage-point yield increase gives a local price decline of approximately $8.1/1.05\times0.01=7.71\%$. This is not the exact repriced bond loss. The equation uses the stated yield convention; coupon frequency and compounding must match an actual implementation. Parallel-shift duration also does not capture curve twists, spreads or embedded options.

Stock beta is estimated from $R_{i,t}=\alpha_i+\beta_iR_{M,t}+\epsilon_{i,t}$. Unlike a bond duration calculated from contractual cash flows and a pricing convention, beta depends on the measurement window, frequency and observations. A beta of 0.5 implies a −5% fitted market component when the market falls 10%; it does not guarantee that the stock itself falls exactly 5%, because the residual remains.

For an option, $\Delta V\approx\Delta\,\Delta S$ locally. The source's call illustration has underlying price \$100, option value \$4.20 and delta 0.57; a \$1 underlying decline produces an approximate \$0.57 loss. Strike, interest rate and volatility inputs are not fully supplied, so the quoted option price cannot be independently reconstructed from those numbers alone. Larger moves require gamma and potentially volatility, rate and time effects. A delta-neutral position is not riskless.

Portfolio sensitivities can be added for the same factor with consistent units and signs. Combining unlike sensitivities requires a factor mapping and dependence model. Summing individual VaRs or adding dollar duration to an equity beta does not perform that aggregation.

## Covariance, factor models and concentration

For two assets, variance is

$
\sigma_p^2=w_1^2\sigma_1^2+w_2^2\sigma_2^2+
2w_1w_2\rho_{12}\sigma_1\sigma_2.
$

For equal weights, equal volatility $\sigma$ and a common correlation $\rho$ across $N$ assets,

$
\sigma_p=\sigma\sqrt{\frac1N+\left(1-\frac1N\right)\rho}.
$

For a valid equicorrelation matrix $\rho\geq-1/(N-1)$. Holding a fixed nonnegative correlation as $N$ grows gives the limiting common-risk floor $\sigma\sqrt\rho$. Zero correlation makes risk shrink with $1/\sqrt N$; finite portfolios are not literally riskless. A fixed negative correlation cannot remain admissible for arbitrary population size.

The number of distinct pairwise correlations is $N(N-1)/2$. This motivates factor models: estimate common economic drivers and instrument-specific residual risk instead of an unconstrained enormous covariance matrix. But dimensionality reduction can omit a risk that is central to a trading strategy. A model that treats basis residuals as tiny and diversifiable can encourage leverage precisely where joint stress losses matter.

Jorion uses Long-Term Capital Management's reported \$4.7 billion loss in 1998 to illustrate leverage interacting with underestimated dependence. The paper does not re-estimate LTCM's positions or decompose its losses statistically. The general inference is that apparent diversification under normal conditions can be overwhelmed by correlated adverse moves and financing constraints; the historical account is not a controlled test of a single correlation parameter.

## Hedges, basis risk and leverage

The review computes a beta hedge for \$1 million of stock with beta 0.5. An index future is assumed to have beta one and notional \$250 times an index level of 1,000, or \$250,000. Setting net dollar beta to zero gives

$
0.5(1{,}000{,}000)-N(250{,}000)=0,
$

so sell two contracts. These are the source's hypothetical contract inputs, not specifications for every index future. The hedge removes the modeled market exposure, leaving residual stock risk, beta estimation error, basis variation and margin funding needs.

For a general cash exposure and hedge instrument, minimum variance uses the covariance between their changes divided by the hedge variance, with contract size and direction then applied. The paper describes this logic rather than supplying a full estimated hedge experiment. Stable historical relationships are an assumption, not an empirical guarantee.

Futures leverage is clarified with a \$1 million position requiring \$50,000 initial margin. Keeping the remaining \$950,000 in a deposit makes the overall economic position comparable to a fully funded cash exposure under the illustration's simplifying assumptions. Using that freed balance to multiply the notional instead increases risk. Initial margin is not a bound on possible loss, and a solvent overall portfolio can still face a short-term liquidity problem when variation margin is due before other assets can be realized.

Table 2 reports global derivative notionals rising from \$1.083 trillion in 1986 to \$651.761 trillion in 2008, with 2008 OTC notional \$591.963 trillion and CDS notional \$41.868 trillion. Notional is neither market value nor a direct default-loss estimate. Some listed OTC subcategories do not sum to the table total, so the table should not be reverse-engineered into a complete exhaustive risk decomposition.

## VaR and expected shortfall: definitions that avoid ambiguity

Use positive loss $L=-\Delta P$ and define

$
\operatorname{VaR}_c(L)=\inf\{l:P(L\leq l)\geq c\}.
$

A daily 95% VaR of \$15 million means the model assigns about 5% probability to a larger loss over that horizon, not that \$15 million is the maximum possible loss. The paper's distribution picture uses a left-tail profit/loss orientation despite a “Loss” axis label; an implementation should choose and consistently document its sign convention.

If profit/loss has mean $\mu$ and standard deviation $\sigma$ under a normal model, positive-loss VaR is $-\mu+z_c\sigma$. The familiar $2.33\sigma$ at 99% assumes the mean is neglected or risk is measured relative to the mean. That approximation must be distinguished from an absolute liquidation loss. An elliptical family can also supply a distribution-specific multiplier for linear portfolios, but not every nonlinear portfolio retains an elliptical loss distribution.

Expected shortfall can be defined as

$
\operatorname{ES}_c(L)=\frac{1}{1-c}\int_c^1\operatorname{VaR}_u(L)\,du.
$

For a continuous distribution it equals the conditional expected loss beyond VaR. With probability mass at the cutoff, the quantile integral handles the necessary fractional mass; simply averaging losses strictly larger than VaR can give a different answer. The review calls this quantity conditional VaR. It measures tail severity that a quantile alone discards.

The coherence properties discussed are monotonicity, cash translation, positive homogeneity and subadditivity. Subadditivity means risk of a combined fixed payoff does not exceed the sum of component risks. It does not say that adding positions can never increase total risk. VaR can violate it for general distributions; expected shortfall satisfies it under standard integrability conditions. For joint elliptical linear payoffs, VaR subadditivity needs the relevant nonnegative risk multiplier, not a blanket claim at every possible confidence level.

Coherence is not a liquidity model. If a larger sale changes the price it receives, the payoff mapping itself is size dependent and a fixed-distribution calculation can miss that cost. A formally coherent statistic cannot correct an economically incomplete portfolio loss function.

## Position-based architecture

Figure 3, p. 358, separates the position warehouse, factor-modeling system and risk engine. Trades arrive from the front office into a global repository. Current positions are mapped to shared factors and exposures. Market data update the factor distribution. The engine combines both to produce hypothetical portfolio losses and reports.

A faithful reconstruction needs identifiers, quantities, valuation conventions, corporate actions, accrued cash flows and consistent timestamps before any statistical model is fitted. The review does not publish an instrument schema or production reconciliation procedure, but its architecture makes those dependencies clear. A sophisticated factor distribution cannot repair a missing trade, stale sensitivity or inconsistent currency conversion.

Mapping is a deliberate approximation. Too many factors create instability, cost and slow computation; too few miss strategy-specific risks. Options require volatility factors as well as underlying prices. Curve trades need more than a parallel-shift factor. The paper's message is that the factor basis must adapt to the strategies actually held, rather than be selected solely because a convenient data feed exists.

Historical portfolio returns are a different object. If today's book has changed substantially, fitting their volatility measures past trading decisions as well as current market exposure. Position-based simulation holds the current book fixed while applying hypothetical market moves. Over longer horizons that assumption becomes less realistic because trading, hedging and business decisions change the book.

## Three loss-distribution engines

The delta-normal method takes current dollar factor exposures $x_t$ and a forecast covariance $\Sigma_{t+1}$:

$
\sigma^2_{P,t+1}=x_t'\Sigma_{t+1}x_t,\qquad
\operatorname{VaR}_{c,t}\approx z_c\sqrt{x_t'\Sigma_{t+1}x_t}.
$

This is fast and separates changes caused by positions from changes caused by the factor distribution. It assumes locally linear valuation and a joint normal innovation distribution. Changing the scalar multiplier alone handles another elliptical linear family only when that family and its scale interpretation are actually specified. It does not repair arbitrary skewness, mixtures, nonlinear payoffs or wrong dependence.

Historical simulation takes joint historical factor changes for a chosen window—250 daily observations is the example—and applies each vector to current factor levels. For scenario $k$, $f_i^{(k)}=f_{i,t}+\Delta f_{i,k}$ and $P^{(k)}=P(f^{(k)})$. The loss is $P_t-P^{(k)}$, adjusted consistently for cash flows and valuation time. Applying each day's whole vector preserves that observed cross-factor co-movement; independently shuffling columns would destroy it.

The source uses additive factor moves. An actual implementation may use log returns, relative changes or basis-point changes depending on the factor, but must declare the transformation rather than apply an absolute equity-price change indiscriminately across price levels. Full revaluation can capture nonlinear payoffs even though the scenarios come from historical data. Equal weighting assumes the window represents the forecast environment. Old shocks may be inappropriate, and a short window may entirely miss devaluation, default or volatility regimes.

Monte Carlo draws joint changes from a specified distribution $g(\theta)$ and uses the same revaluation mapping. It can include nonlinear valuation and more elaborate dynamics, but requires explicit marginal laws, dependence, parameters and horizon simulation. The review supplies no definitive $g$, parameter estimates, path count, variance-reduction method or convergence tolerance. These are choices to make and test, not hidden reproducibility inputs available in the article.

Simulation error and model error are different. More paths can stabilize a quantile conditional on $g$ while leaving a wrong tail or missing risk factor untouched. For a reproducible implementation record the random generator, seed, number of paths and quantile convention, then examine stability across independent streams. These are implementation implications of the method, not numerical experiments reported by Jorion.

## Time-varying volatility and the S&P illustration

The EWMA recursion is

$
h_{t+1}=\lambda h_t+(1-\lambda)R_t^2,\qquad 0<\lambda<1,
$

where $R_t$ must be the appropriately centered factor innovation. It gives declining geometric weight to older squared shocks. Initialization matters in a short sample. With no constant and coefficients summing to one, it lacks the finite long-run mean-reversion target of a stationary GARCH model; fast updating should not be confused with a complete long-horizon variance forecast.

Figure 2 compares an EWMA forecast with a 250-day moving average for the S&P 500 over the period shown from the end of 1998 through the end of 2008. The EWMA line responds more rapidly to volatility surges in 2002 and especially 2008, while both show lower volatility in 2005–2006. The chart reaches around 4–5% daily volatility for EWMA during the crisis versus roughly 2–3% for the moving average, but these are graphical approximations rather than tabulated exact estimates.

The figure does not disclose the EWMA decay value, starting variance, precise return definition, vendor or formal forecast-loss comparison. The text calls EWMA more accurate in that episode, but the chart alone is not a complete out-of-sample evaluation. Reproducing it requires those inputs; comparing squared returns with both forecasts using an agreed loss function would be a further validation exercise.

## Backtesting and tail-data scarcity

At a 99% daily confidence level, a correctly calibrated model gives an expected 2.5 exceptions in 250 days. That is an expectation rather than a requirement that every year have two or three losses. Under independent correctly calibrated exceptions the count is binomial, with variance $250(0.01)(0.99)=2.475$. Conditional coverage additionally requires that exceptions not cluster predictably in time. An acceptable total count can conceal poor timing.

The review does not prescribe a particular likelihood-ratio test, exact acceptance region or exception-independence statistic. It establishes backtesting as the feedback loop. Comparisons should use a loss series matching the forecast: realized trading P&L includes intraday position changes and fees, whereas a fixed-position risk forecast is most directly compared with corresponding hypothetical unchanged-position P&L. A production validation can examine both, but should not interpret the mismatch as pure distributional error.

Raising confidence increases the scarcity problem. In 250 observations the expected number beyond a 99.9% quantile is 0.25; an empirical estimate relies on very little direct evidence. Extreme-value methods may smooth or extrapolate a tail under additional assumptions, but do not create observed crisis data. Stress scenarios address plausible events missing from the sample, such as a previously fixed exchange rate devaluing. Their chosen magnitudes need not have defensible estimated probabilities to be informative as conditional loss calculations.

## Credit, operational risk and economic capital

Credit loss requires default probability, exposure at default, loss severity and their dependence. A transparent accounting representation is $L=\sum_i EAD_i\,LGD_i\,\mathbf1_{\{\tau_i\leq T\}}$; this expresses the components described by the review rather than a calibrated model supplied in it. Multiplying separate means can fail when exposure, recovery and default deteriorate together.

Structural models connect default to firm assets relative to debt, treating equity as an option on asset value. Reduced-form models specify a default intensity conditional on state variables. Turning an intensity into a horizon default probability requires its integrated survival process, not treating a rate as an unconditional probability. Portfolio credit models also need dependence across borrowers; marginal default probabilities alone do not determine tranche or portfolio tails.

The article discusses how loan origination, securitization and risk transfer can change incentives and apparent balance-sheet risk. Support to sponsored vehicles can return exposures that seemed transferred. It also emphasizes network externalities: understanding a counterparty's direct default probability is insufficient when its own counterparties and funding links matter. Clearing can reduce exposures through netting, margin and transparency while concentrating risk in the clearing infrastructure. The review explicitly warns that insufficiently capitalized or poorly managed clearinghouses can themselves create systemic risk.

Operational-risk models combine event frequency with conditional severity into an aggregate loss distribution. A compound-sum representation $L_T=\sum_{j=1}^{N_T}X_j$ makes the architecture explicit, but the paper does not choose a Poisson count, a severity family or independence assumptions. Large-loss data are scarce and may not transfer across control environments. Fitting a tail to external events without accounting for institutional differences can therefore create misleading precision.

Economic capital aggregates categories at a very high confidence level, illustrated by 99.97% over one year. A 0.03% exceedance probability corresponds to roughly one event in 3,333 independent institution-years under a stationary model, illustrating the extrapolation involved rather than a demonstrated default frequency. The exact capital convention—loss quantile or unexpected loss above a mean—must be specified separately; the review does not provide a full calibrated enterprise aggregation.

The long horizon weakens fixed-position assumptions, the extreme quantile increases estimation uncertainty, and the joint model must include business-cycle and cross-risk interactions. Liquidity risk additionally concerns whether payment obligations can be met on time, even if modeled long-term assets remain valuable. Forced sale, margin calls and counterparty responses can endogenously alter both exposures and prices.

## Reproduction boundary and takeaways

The worked sensitivities, hedge equation, covariance aggregation and three scenario engines can be reconstructed from the article. Its illustrative charts and historical examples lack enough inputs for exact data-level reproduction, and it does not deliver a standalone solvency or systemic-risk simulator. Additional choices should be recorded as additions rather than attributed to the author.

The review supports an architecture in which a coherent trade inventory and factor mapping feed both probabilistic forecasts and conditional stresses, with subsequent loss feedback. Its strongest warning concerns using a numerical output beyond the assumptions that produced it. A larger confidence multiplier cannot resolve missing liquidity, changing behavior, omitted network links or a portfolio that has already changed before the forecast is evaluated.
