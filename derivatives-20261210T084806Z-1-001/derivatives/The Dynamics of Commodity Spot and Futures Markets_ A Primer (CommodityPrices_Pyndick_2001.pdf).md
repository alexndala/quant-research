# The Dynamics of Commodity Spot and Futures Markets: A Primer

Robert S. Pindyck, *The Energy Journal* 22(3), 2001, pp. 1–29. [Source PDF](<../../Finance/CommodityPrices_Pyndick_2001.pdf>). This note covers the full 29-page article, including its glossary, figures, and references. It is distinct from Pindyck's 1994 inventory paper and the separately cited 2001 structural working paper *Volatility and Commodity Price Dynamics*. Page references correspond to both PDF and printed pagination.

## Why this matters

Commodity futures curves reflect more than expectations of future spot prices. Inventory services, storage cost, financing, production flexibility, and compensation for bearing risk all affect the relationship. A high spot price can coincide with a large convenience yield because immediately available inventory is valuable, while a higher level of volatility can itself raise desired inventories and the opportunity cost of current production.

The article's main contribution is an integrated account of two linked markets: the flow market for current production and consumption, and the stock market for inventories and their services. It uses petroleum-market data to illustrate how temporary demand shocks and persistent volatility shocks propagate differently through spot prices, inventory changes, convenience yields, and futures spreads. Its empirical construction also shows how one can infer an unobserved spot price and a shadow value of storage from a futures curve.

This is primarily a conceptual research primer with descriptive empirical illustrations. It does not estimate a complete structural model in the article, conduct a trading backtest, or identify causal shock effects using an econometric experiment. Its central equations and data transformations are reproducible to the extent stated, but exact parameterized equilibrium dynamics and the underlying data-cleaning choices require information from the separately cited research.

## Cash-market accounting and inverse net demand

Let $P_t$ be spot price, $X_t$ current production, $Q_t$ consumption, and $N_t$ inventories. Demand and supply depend on price, observable shifters, and shocks:

$
Q_t=Q(P_t;z_{1t},\epsilon_{1t}),\qquad
X_t=X(P_t;z_{2t},\epsilon_{2t}).
$

Demand shifters can include weather, income, and relevant capital stocks; supply shifters include input costs, production capacity, efficiency, and disruptions. The standard signs are $\partial X/\partial P>0$ and $\partial Q/\partial P<0$.

Inventory accounting imposes

$
\Delta N_t=N_t-N_{t-1}=X_t-Q_t.
$

Production need not equal consumption each period. Their difference is inventory accumulation, which is negative during a drawdown. The source calls this difference net demand, a terminology that can be confusing: numerically it is production minus consumption, not consumption minus production. Maintaining the sign convention is essential for reproducing the comparative-static diagrams.

Invert the flow relationship to write

$
P_t=f(\Delta N_t;z_{1t},z_{2t},\epsilon_{1t},\epsilon_{2t}).
$

For fixed shifters, this curve slopes upward in $\Delta N$: a higher price raises production and lowers consumption, allowing more inventory accumulation. An outward consumption-demand shock shifts the inverse relation upward. At any fixed accumulation rate, a higher price is needed to clear the flow market.

Figure 1, p. 6, illustrates why inventories buffer transitory disturbances. If inventories could not change, a temporary consumption shock would require a larger immediate price increase. A drawdown releases previously produced units and limits that increase. This does not eliminate the shock's cost; rebuilding depleted inventories creates subsequent demand for production.

## What the storage market prices

Inventories reduce production-adjustment costs, facilitate scheduling and delivery, and lower the chance of stockouts. The marginal unit's service flow is called marginal convenience yield, denoted $\psi$. It is a shadow benefit of physical availability, not necessarily a cash payment received from another party.

At a given instant, inventory stock is the physical supply of storage services. Desired holdings decrease with the service price. The article represents storage demand as $N(\psi;\sigma,z_3,\epsilon_3)$, with $N_\psi<0$ and a convex demand curve. In inverse form,

$
\psi_t=g(N_t;\sigma_t,z_{3t},\epsilon_{3t}).
$

The inverse demand falls with inventory. An additional unit is less useful when stocks are plentiful, while scarcity can make the marginal unit extremely valuable. Inventories cannot be negative, and operational requirements can make effective scarcity occur before the physical stock reaches zero.

Storage-demand shifters include expected consumption, production requirements, seasonality, commodity value, and volatility. A coming heating season raises desired heating-oil stocks. A higher commodity value can increase the value of protecting against a stockout. Greater uncertainty in production or consumption raises the value of a buffer, shifting desired holdings upward at a given service price.

The inventory holder pays for these services economically through physical storage expense, forgone interest, and possibly expected depreciation of the commodity. Physical cost and forgone interest together constitute cost of carry in the paper. Expected depreciation can be substantial after a temporary price spike: the holder accepts the risk or expectation of a lower future resale price in exchange for current availability.

The two inverse relations describe the flow–stock mechanism, but their existence is not a complete numerical algorithm. To solve a quantitative dynamic equilibrium one must specify functional forms, shock laws, expectations, inventory constraints, and the intertemporal valuation linking current and future storage services. The primer supplies economic sign restrictions and diagrams rather than a fully identified set of estimated coefficients.

## Temporary demand shock: path rather than one-period effect

The heating-oil example starts from a steady state with price $P_0$, inventory $N_0$, convenience yield $\psi_0$, and zero net accumulation. An unexpectedly cold but temporary period shifts consumption demand outward. Spot price rises, but firms draw inventory down, so the increase is smaller than it would be without storage. As the inventory stock falls, the marginal value of the remaining buffer rises and convenience yield increases.

When weather returns to normal, the cash-market curve shifts back. Spot price initially remains above $P_0$ because production must exceed current consumption to rebuild inventory. Only after the stock returns to its prior level does accumulation cease and price return to the initial steady state. Convenience yield declines as scarcity abates. Figure 3, p. 10, separates the jump in flow conditions from the slower adjustment in the stock.

The empirical illustration examines heating oil around January 1990. The article reports unusually high U.S. heating degree-days and a sharp, short-lived rise in heating-oil price and convenience yield without a comparable contemporaneous crude-price increase. It contrasts that episode with the second half of 1990 and early 1991, when both crude and heating-oil prices rose around the Iraq–Kuwait conflict and Gulf War. A crude-input cost shock and a product-specific weather shock need not have the same cross-market signature.

This is descriptive event interpretation, not a controlled causal estimate. The paper does not give a weather-shock regression, confidence interval, exact inventory-response coefficient, or a counterfactual decomposition of the observed price change. It reports that January 1990's heating-degree-day peak was the highest in the relevant 1984–2000 comparison, but does not restate the geographic weighting and raw weather-data source needed to reproduce that series exactly.

## Persistent volatility shock and the production option

A sustained increase in volatility changes both markets. More variable consumption and production increase desired buffer stocks, shifting storage demand upward. Separately, greater price uncertainty increases the value of waiting to exercise a producer's operating option. Producing now sacrifices the option to produce later under potentially better conditions, so current production has an additional opportunity cost.

For an extractive commodity, in-ground reserves resemble an option with extraction cost as an exercise price and spot revenue as the payoff. A larger continuation value can reduce willingness to extract now at a given price. In the diagram, the cash-market inverse net-demand relation shifts upward as well as the storage-demand curve.

With inventory initially fixed, convenience yield jumps. Desired inventory accumulation also raises spot demand for current production, causing spot price to jump sharply. As inventory builds, the accumulation rate subsides; spot price and convenience yield partially retreat. If volatility remains permanently elevated, the new steady state in Figure 6, p. 13, has higher inventories, spot price, and convenience yield than the initial state.

The illustrative historical episode is July 1990–January 1991. The article reports monthly-scale crude volatility increasing from approximately 11% before and after the episode to approximately 25% during it, accompanied by higher crude prices and convenience yield. It describes roughly six months of elevated uncertainty, followed by restoration after the war. Actual historical supply conditions also changed, so this episode does not isolate a pure exogenous volatility intervention.

These comparative statics belong to the paper's assumed storage and production-option mechanisms. Their signs need not describe every commodity, production technology, inventory constraint, or volatility shock. An immediately binding production constraint or a nonstorable good would require a different system. No simulation with numerical elasticities is reported here.

## Futures, forwards, and convenience-yield measurement

A forward fixes a delivery price with settlement at maturity. Futures are marked to market through interim cash transfers. With deterministic interest rates, the distinction does not affect the basic comparison; with stochastic rates correlated with commodity prices, futures and forward prices can differ. The source reports an estimated difference below 0.01% for one-month heating-oil contracts and therefore treats the instruments as equivalent for its empirical purposes.

Let $F_{t,T}$ be delivery price for horizon $T$, $r_T$ the risk-free return over that horizon, $k_T$ the per-unit physical storage cost, and $\psi_{t,T}$ the capitalized convenience-service flow. Equation (6), p. 16, is

$
\psi_{t,T}=(1+r_T)P_t-F_{t,T}+k_T.
$

The period return notation is important: $r_T$ is already the horizon's interest return. Multiplying an annualized rate by a horizon or using a continuously compounded exponential instead requires a deliberate convention change. The article uses the discrete form above.

The economic argument combines holding one unit of the physical commodity with a short forward or equivalent futures hedge. Terminal commodity-price exposure cancels, leaving storage services, the delivery price, physical holding cost, and financing. The equality is the paper's marginal service-valuation relationship under the relevant carrying assumptions; it should not be read as a guarantee that an investor without physical inventory access can capture a convenience yield as cash income.

Net convenience yield is

$
\psi_{t,T}-k_T=(1+r_T)P_t-F_{t,T}.
$

This net quantity can be inferred from matched spot and delivery prices without independently measuring physical storage cost. Gross convenience yield cannot. The percentage net basis divides the net service flow by spot price; it is analogous to a dividend-yield measure in the paper's framework, with horizon and units retained.

The article distinguishes strong backwardation, $P_t>F_{t,T}$, from weak backwardation,

$
F_{t,T}>P_t>\frac{F_{t,T}}{1+r_T}.
$

Weak backwardation here means positive net convenience yield even though the nominal futures price exceeds spot. Its definition overlaps with contango, which the paper defines simply by $F>P$. Consequently, this terminology must be kept explicit when comparing the paper with datasets that classify backwardation only by the sign of $P-F$.

The resource-option argument helps explain positive net convenience yield for extractive commodities. Without a sufficient current benefit from producing rather than keeping reserves unextracted, producers would prefer to retain the option. Greater uncertainty increases that waiting value and can require stronger current scarcity compensation. This is a production-incentive mechanism, distinct from a risk premium for holding a futures position.

## Futures are not physical-measure forecasts

Let $\rho_T$ be the risk-adjusted required return from holding the physical commodity over the same horizon. Its expected holding return satisfies

$
E_t[P_{t+T}]-P_t+\psi_{t,T}-k_T=\rho_TP_t.
$

Combining this with the carry relation gives equation (8):

$
F_{t,T}=E_t[P_{t+T}]+(r_T-\rho_T)P_t.
$

Futures equal the expected future spot price only when the relevant risk premium is zero. If the physical exposure covaries positively with priced aggregate risk and $\rho_T>r_T$, futures lie below the physical expectation. A low futures price relative to expected spot is not an arbitrage because the unhedged physical payoff is risky.

The article gives illustrative crude betas of 0.5–1 and a 9% annual equity premium, suggesting an annual commodity risk premium of 4.5%–9%. It then states that a six-month future might underpredict spot by around 3%–4.5%. A simple half-year scaling of the stated annual range gives 2.25%–4.5%; the text's lower endpoint is approximate rather than an exact consequence of its inputs. These are period-specific illustrations, not estimated universal risk-premium constants.

A forward curve's slope also does not isolate that risk premium. Storage services and financing affect the curve simultaneously. Treating a backwardated curve as a pure forecast of falling spot prices, or a contangoed curve as a pure forecast of rising spot prices, omits the central valuation components of the article.

## Reconstructing the empirical series

The descriptive petroleum sample contains crude oil, heating oil, and gasoline. Figures 8–10 show weekly values from January 1984–January 2001. Daily futures observations are used to infer daily spot proxies because cash transaction prices may differ in grade, location, averaging interval, and relationship-specific discounts from the relevant delivery contract.

When a current-delivery-month contract is unavailable, the article extrapolates backward from the nearest and next-nearest active futures. If $F1_t$ and $F2_t$ are their prices, $n_{0t}$ is days until the first expiry, and $n_1$ days between expiries, equation (9), p. 20, is

$
\widehat P_t=F1_t\left(\frac{F1_t}{F2_t}\right)^{n_{0t}/n_1}.
$

This extends the observed log-price slope backward to zero maturity. It does not observe the physical spot directly. It presumes that the nearby curve's shape can be extrapolated over that interval; seasonality, delivery squeezes, contract-specific conditions, and kinks can invalidate that approximation.

Next, use the inferred spot and a three-month futures price to compute net convenience yield from the carry equation. Divide the three-month dollar flow by three to express it in monthly terms. Estimate monthly physical storage cost as the absolute magnitude of the most negative monthly net convenience yield in the sample, then add that constant to the net series to obtain gross convenience yield. Interpreted algebraically, if $y_t^{\mathrm{net}}$ is the monthly net series, the procedure sets $\hat k=-\min_t y_t^{\mathrm{net}}$ when the minimum is negative and uses $\hat\psi_t=y_t^{\mathrm{net}}+\hat k$.

This is a normalization anchored to a sample extreme, not an independent engineering estimate of tank or warehouse cost. It makes the estimated minimum gross service yield zero and shifts every observation by the same amount. Measurement errors in the minimum affect the entire gross-yield level. Using the full-sample minimum also introduces future information if the resulting level is later used as a live historical trading signal; the article uses it descriptively, not in a claimed real-time strategy.

The source does not provide a contract-selection calendar, exact three-month interpolation rule, holiday handling, interest-rate instrument, settlement-time synchronization, roll rule, or weekly sampling day. Those details must be documented as assumptions in a reconstruction. Replacing its inferred spot with a modern continuous cash or rolled-futures series without checking the transformation would change the estimated convenience yield.

## Reported magnitudes and volatility estimation

Gross convenience yields fluctuate sharply, with both seasonal patterns and irregular spikes. Heating-oil storage demand tends to rise in fall and early winter, while gasoline storage demand rises in late spring and summer. Convenience yield and spot price are positively but imperfectly correlated because their underlying demand curves can move independently.

The source reports mean monthly crude convenience yield of \$0.98 per barrel and mean spot price of \$21 per barrel, describing the ratio as nearly 4% per month. Those rounded numbers imply approximately 4.7%; they should not be converted into a precise annual investment yield. Heating-oil and gasoline monthly convenience yields are reported as 3.4% and 8.1% of their respective mean spot prices. These are estimated marginal physical-inventory services under the normalization, not futures strategy returns.

Weekly volatility estimates use daily log changes in inferred spot prices. Each is essentially a moving sample standard deviation over the current week and preceding four weeks, with a correction for nontrading days described in the separate structural paper. The estimate is multiplied by $\sqrt{30}$ to report monthly-scale volatility. Replacing that with $\sqrt{21}$ while retaining the original correction would be a methodology change, not a faithful transcription.

The paper reports many episodes above 20% monthly volatility and occasional values at or above 40%, though values are usually below 10%. Pairwise correlations between the volatility series are 0.733 for crude–heating oil, 0.732 for crude–gasoline, and 0.767 for heating oil–gasoline. These correlate rolling volatility estimates, not spot-return series, production shocks, or structural innovations.

Spikes generally last one or two months, with some exceptions. Overlapping five-week estimation windows themselves smooth the series and induce persistence, so the plots alone are not a consistent estimate of a latent volatility mean-reversion coefficient. The primer does not supply confidence intervals, a formal stochastic-volatility fit, or a causal decomposition of common versus product-specific uncertainty.

## Price-process implications and limits

A fixed-volatility geometric Brownian motion is convenient for valuation but conflicts with the short-run variability illustrated here. The article discusses models with a persistent equilibrium component and transitory mean-reverting deviations. A stationary log-price component can be written $dp=\kappa(p^*-p)dt+\sigma dW$, while a separate long-run equilibrium component can drift stochastically. It cites existing estimated models rather than estimating their parameters in this article.

Horizon matters. Short-lived financial options depend on near-term volatility and reversion; long-lived facilities and reserves depend more on long-run price behavior, production technology, and other cash-flow uncertainties. The reported roughly 5% option-value errors from a cited stock-price study are not a measured error bound for every energy project. Similarly, the statement that related structural models forecast spot prices and convenience yields well over four to eight weeks refers to a separate paper without reproducing its forecast table, benchmark, or validation window.

Hedging also leaves basis risk when grade, location, asset, or maturity differs from the contract. A matched delivery price converges at settlement; a proxy hedge need not. The article's historical examples of available and unavailable contracts describe its period and should not be treated as a current exchange-product inventory.

The reimplementation goal supported by this source is a transparent descriptive system linking inventory accounting, service yields, curve-implied spot proxies, and short-run uncertainty. A complete predictive or trading model still requires functional forms, estimation inputs, identification assumptions, point-in-time data construction, constraints, costs, and out-of-sample evaluation. The article's value is to show which economic quantities such a model must keep separate and why a futures curve alone cannot supply all of them.
