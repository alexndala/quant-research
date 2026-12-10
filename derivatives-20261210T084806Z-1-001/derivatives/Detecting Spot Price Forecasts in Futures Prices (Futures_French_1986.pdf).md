# Detecting Spot Price Forecasts in Futures Prices

Kenneth R. French, *Journal of Business* 59(2), Part 2, April 1986, S39–S54. [Source PDF](<../../Finance/Futures_French_1986.pdf>). The 17-page supplied file contains a JSTOR cover, the complete article, and its technical appendix. References below use journal pages. This is French's explanatory model and interpretation of evidence in Fama and French's 1985 working paper, not that separate empirical paper.

## Why this matters

A futures price can incorporate available information efficiently and still fail to beat today's spot price by a statistically detectable margin. The reason is that only part of a future spot-price change is predictable when the forecast is formed. If that part has little variance relative to later shocks, even the correct conditional expectation produces a low explanatory $R^2$ and noisy forecast comparisons.

French's contribution is to explain why the predictable fraction should differ across commodities. Inventory connects prices across dates. Cheap storage and a nearly constant marginal convenience yield transmit shocks from the current spot price to the expected future spot price, leaving little predictable change between them. Costly storage, low inventories, seasonal production, and responsive future production or consumption can weaken that transmission. Expected price changes then become more important relative to realized changes, making forecast power easier to detect.

The central distinction is between the quality of information processing and the amount of forecastable variation. Neither a weak regression slope nor low forecast $R^2$ alone establishes market inefficiency. Conversely, a significant relationship between basis and subsequent spot changes does not establish profitable futures trading: risk premia, execution costs, and the difference between spot forecasts and futures returns remain separate issues.

## Objects and the two-period economy

Let $t$ be the current date and $T$ the second, terminal date. Write $S_t$ for today's spot price, $S_T$ for the future spot price, and $M_t=E_t[S_T]$ for its expectation given information at $t$. The stock of the commodity available at $t$ is $X_t$. It is allocated between current consumption and inventory carried forward:

$
X_t=D_t(S_t,u_t)+I(S_t,M_t).
$

The current demand shock $u_t$ is known before consumption and inventory decisions. Terminal consumption equals production during the interval plus inventory:

$
D_T(S_T,u_T)=Q(M_t,v_t,v_T)+I(S_t,M_t).
$

The production response depends on the expected terminal price, a production shock known at $t$, and one arriving later. Terminal demand also has a later shock. The basic model carries no inventory beyond $T$. It is a local comparative-statics framework rather than a fully parameterized dynamic stochastic storage model.

The equilibrium storage condition equates the expected capital gain with financing cost, marginal storage cost, and compensation for commodity risk:

$
M_t-S_t=S_t\{r(t,T)+c(I)+p(t,T)\}.
$

Here $r(t,T)$ is the interval's interest cost as a fraction of current commodity value, and $p(t,T)$ is the corresponding commodity risk premium. The marginal storage-cost fraction $c(I)$ equals physical storage costs less marginal convenience yield. Convenience yield is the productive service from holding inventory, such as avoiding interruptions in flour production. It is not necessarily a cash dividend that can be separately traded.

Physical storage cost is assumed to be a constant fraction of current value. Convenience yield is high when inventory is scarce and falls as inventories rise. The resulting net marginal storage cost satisfies $c'(I)>0$ and $c''(I)<0$: it rises with inventory but becomes less sensitive at higher inventory. Net storage cost can be low or negative because convenience services offset warehouse and insurance costs.

Rearranging gives

$
\frac{M_t}{S_t}=1+r(t,T)+c(I)+p(t,T).
$

The comparative statics hold risk compensation fixed. A changing risk premium is explicitly outside the article's forecasting analysis. This restriction is critical when translating expected-price results into observed futures-basis results.

The equations describe an interior storage relationship. Nonnegativity, stockouts, production constraints, and physical perishability can generate corner solutions not explicitly solved here. Applying differentiable formulas at zero inventory requires care; the article supplies no numerical treatment of those boundaries.

## Seasonality and intertemporal transmission

Between harvests, inventory tends to be high and net marginal carrying cost relatively high, so prices must be expected to rise enough to induce storage. Across a harvest, little inventory needs to be carried from the old crop into the new one; convenience yield can be high relative to physical cost, and the spot price can be expected to fall.

A steeper inventory-to-carrying-cost relationship permits a larger seasonal price pattern. A flatter one links the dates more tightly. The model therefore predicts stronger seasonal prices when low-inventory convenience services are high and high-inventory carrying costs are large. Seasonal variation in production or demand is also necessary: metals are not assigned strong harvest seasonality simply because a storage mechanism exists.

The article contrasts corn's relatively concentrated annual harvest with wheat's longer, multiple harvesting periods. Its prediction concerns the magnitude of the underlying seasonal signal, not a guaranteed ranking of estimated forecast regression significance. Subsequent shocks can obscure even a genuine seasonal expected-price pattern.

Inventory also transmits unanticipated shocks. A positive transitory demand shock raises today's price. If future production and consumption can adjust, the expected future price rises less, implying a subsequent expected decline. This is a mean-reversion mechanism generated by intertemporal allocation, not an assumption that every commodity price follows a fixed autoregression.

To formalize it, define the elasticity

$
e=\frac{dM_t}{dS_t}\frac{S_t}{M_t}.
$

For shocks affecting current demand or current available supply, equation (5) gives

$
e=\left[1-S_tc'(I)\left\{
\frac{\partial D_T}{\partial S_T}
-\frac{\partial Q}{\partial M_t}\right\}\right]^{-1}.
$

The terminal demand derivative is negative, the production derivative is positive, and $c'(I)$ is positive. Thus $0<e<1$ in the nondegenerate case. The closer $e$ is to zero, the less the expected terminal price follows the current shock and the larger the predictable subsequent reversal.

There are two distinct economic margins. If terminal demand is highly price-elastic, a given inventory change can be absorbed with little terminal price movement. If production is highly responsive to the expected price, output changes can similarly offset inventory effects. Both widen the difference between current and expected future price responses. A steep marginal storage-cost curve further insulates terminal conditions from current shocks.

For precious metals, French argues that marginal convenience yield is approximately zero over reasonable inventory levels. If marginal net storage cost is consequently almost constant, $c'(I)$ is close to zero and $e$ approaches one. Current and expected future prices then respond nearly proportionately. There can be large realized price movements but little predictable change over the forecast interval.

This is a conditional model implication, not a claim that a precious metal can never be forecast by any information. Changes in rates, risk premia, the convenience-yield relationship, or demand persistence are additional channels outside that simple limit.

## News about future production works in the other direction

A shock known at $t$ that raises production during the interval first lowers $M_t$. The weaker terminal price reduces desired storage, which lowers current demand for inventory and therefore $S_t$. Here inventory transmits news backward from future production to the current spot market.

When the shock leaves current supply and current consumption demand unchanged, equation (6) becomes

$
e=1-\frac{S_t^2}{M_t}c'(I)\frac{\partial D_t}{\partial S_t}.
$

Since current demand slopes downward, $e>1$. The expected terminal price changes more in percentage terms than the current spot price. The sign of predictable change differs from the current-demand case, but the common measure of potential forecastability is the distance of $e$ from one.

If current demand is perfectly price-inelastic, its derivative is zero and $e=1$. A future-production shock then moves current and expected prices proportionately without changing inventory, leaving no predictable percentage change. Again, the relevant mechanism is the ability of inventory and consumption to absorb the news, not simply the presence of supply shocks.

Permanent demand shocks create another qualification. If today's demand shift persists into terminal demand, the shock reaches the future price both through inventory and directly through demand. That increases transmission and reduces the predictable reversal relative to a transitory shock.

The article discusses additional periods but does not solve a complete multiperiod equilibrium. Its verbal discussion of how a longer storage chain changes the elasticity is not fully consistent with its description of the resulting price response. The two-period formulas and the stated ambiguity of horizon effects are the reliable reconstruction targets; an exact dynamic extension requires additional equations rather than extrapolating one sentence.

## Proof logic in the appendix

The appendix derives the elasticities by differentiating market clearing and storage equilibrium, holding the relevant other shocks and the risk premium fixed. Write the terminal forecast error as $w_T=S_T-M_t$. Terminal demand and production shocks alter $w_T$ but not the already chosen inventory or expected production response.

For a current-demand or current-stock shock, terminal clearing implies

$
dI=\left(\frac{\partial D_T}{\partial S_T}
-\frac{\partial Q}{\partial M_t}\right)dM_t.
$

Differentiating the carrying condition gives

$
dM_t-\frac{M_t}{S_t}dS_t=S_tc'(I)dI.
$

Substitution and division yield equation (5). This makes the sign restrictions transparent and shows where a fixed carrying-risk term enters. The differentiation is local; it does not establish a global elasticity valid across stockouts or large nonlinear shifts.

For news about terminal production, current clearing instead gives $dI=-(\partial D_t/\partial S_t)dS_t$. Substituting that relation into the same differentiated carrying condition yields equation (6). The distinction between the two shocks is which market-clearing equation supplies the inventory response. Mixing the derivatives from the two experiments would reverse the interpretation.

The model is not numerically calibrated in this paper. Demand slopes, production elasticities, storage-cost curvature, shock variances, and inventory paths are not estimated. Reproducing the theoretical comparative statics requires specifying functions satisfying the sign assumptions; matching numerical price paths would require parameters not reported here.

## How much forecast power can be detected?

Define expected change $a_t=M_t-S_t$ and unexpected terminal change $w_T=S_T-M_t$. Then

$
S_T-S_t=a_t+w_T,\qquad
R(t,T)=\frac{\operatorname{Var}(a_t)}{\operatorname{Var}(S_T-S_t)}.
$

Under correct conditional expectations, the terminal error is orthogonal to information available at $t$, including $a_t$. The variance ratio is the fraction of realized-change variance attributable to the conditional mean. With a perfect signal for that conditional mean, it is a population explained-variance ceiling for this forecast experiment. It is not a realized trading Sharpe ratio.

Appendix II assumes that current and expected terminal prices were equal just before the current shocks arrived. Let $w_t$ denote the unexpected movement in today's spot price. A local linearization gives

$
a_t\approx(e-1)w_t.
$

Therefore,

$
R(t,T)\approx
\frac{(1-e)^2\operatorname{Var}(w_t)}
{(1-e)^2\operatorname{Var}(w_t)+\operatorname{Var}(w_T)}.
$

With equal shock variances, this simplifies to $(1-e)^2/\{1+(1-e)^2\}$. The square is essential; OCR can obscure it. At $e=1$ the ratio is zero; at $e=0$ it is one half under the equal-variance assumptions. At $e=0.5$ it is 0.2. These last substitutions are arithmetic illustrations of the formula, not estimates in the paper.

Equal pre-shock expected prices, a local elasticity, and equal shock variances are simplifying assumptions, not universal features of futures markets. Seasonality adds predictable variation not exhausted by this shock-only calculation. If later shocks have much larger variance, detectable forecast power can remain small despite a sizeable predictable response to current news.

The horizon effect is ambiguous. A longer horizon can allow current shocks to dissipate, moving the elasticity farther from one and enlarging predictable changes. It also creates more opportunities for new shocks before maturity. The denominator can grow enough to offset the signal gain. There is no general monotonicity result saying longer-dated futures must forecast better.

## Empirical design actually reported

Section III interprets Fama and French's study of 21 commodities over 1965–1984. The groups are ten agricultural products, five animal products, two wood products, and four metals. This paper reports a summary table and qualitative inference from that companion work; it does not supply raw contract observations or a new independent out-of-sample forecasting exercise.

The first regression examines the relative basis:

$
\frac{F(t,T)-S_t}{S_t}=\sum_{m=1}^{12}\alpha_md_m+\epsilon_{t,T},
$

where $d_m$ indicates the contract's delivery month. The underlying empirical work also includes a nominal interest-rate regressor. The table's interpretation emphasizes the seasonal coefficients. Delivery month is different from observation month, and changing that indexing changes the experiment.

The spot proxy is the maturing futures price, $S_t=F(t,t)$. The table reports basis and realized-change standard deviations for a two-month horizon, except platinum, which uses a three-month horizon. The precise observation frequency, contract-roll convention, quotation filters, synchronized price times, and inference correction are not specified in this summary article. Those details must come from the companion empirical study; they cannot be reconstructed from a generic continuous-futures series.

The direct forecasting regression is

$
S_T-S_t=\alpha+\beta\{F(t,T)-S_t\}+z_{t,T}.
$

A positive statistically reliable slope indicates incremental information in the basis about future spot changes. Unbiasedness of futures as a spot forecast is a stronger joint restriction, $\alpha=0$ and $\beta=1$, and also depends on risk-premium assumptions. The article does not establish those restrictions merely by classifying forecast power.

A constant risk premium can shift a level relationship or intercept. A time-varying premium can alter both basis variation and the forecasting slope. Thus comparing basis variance with spot-change variance is only indirect evidence of expected-price variation when the basis is substantially driven by rational forecasts rather than changing compensation for risk.

The table does not report regression coefficient estimates, standard errors, p-values, or a uniform significance cutoff. Its categories are qualitative. Overlapping horizons can induce residual dependence, but a specific HAC lag or other correction is not provided. An exact empirical reproduction therefore requires the underlying study's methods rather than invented implementation defaults.

## Findings and their magnitude

Reliable basis seasonality appears in six agricultural commodities—coffee, corn, oats, orange juice, soybeans, and wheat—and all five animal products. It does not appear in cocoa, cotton, soybean meal, soybean oil, either wood product, or the four metals. Seasonal supply and expensive storage are consistent with the animal-product evidence, but seasonality is not necessary for a basis to contain information from nonseasonal shocks.

The reported two-month basis and price-change standard deviations illustrate the signal-to-noise contrast. Broilers have 0.058 and 0.111; eggs 0.132 and 0.163; hogs 0.071 and 0.129. Gold has 0.006 and 0.131, while silver has 0.005 and 0.185. These are the paper's price-series units, not monthly return percentages. Cross-commodity comparisons should therefore use relative magnitudes rather than compare raw price volatility across currencies, quotation units, or contract sizes.

For illustration, the ratio of basis to realized-change standard deviation is approximately 0.523 for broilers, 0.810 for eggs, 0.550 for hogs, 0.046 for gold, and 0.027 for silver. These ratios are calculated from the table. Squaring them gives a rough variance comparison only under additional assumptions connecting basis to the conditional expected change. They are not reported regression $R^2$ estimates and should not be labeled as such.

The direct regressions find reliable information across most maturities for eight commodities: broilers, eggs, hogs, pork bellies, cotton, oats, soybeans, and soybean meal. The first three animal products are classified as strong in the table, pork bellies as good, while cattle is weak. Gold, platinum, silver, and copper are weak. The broad pattern agrees with the claim that storage costs relative to value affect the amount of predictable spot-price variation.

There are informative exceptions. Lumber has relatively high basis volatility, 0.069 against spot-change volatility 0.115, but is classified weak. Plywood is classified good despite no reliable basis seasonality. Coffee has seasonal basis variation but weak direct forecast evidence. These observations show why basis variability and seasonality are indicators of potential forecastability, not sufficient statistical guarantees.

Of the 11 commodities with reliable basis seasonals, direct regressions find forecast power in seven. Later shocks can obscure a predictable seasonal component. Conversely, nonseasonal forecastability can arise from temporary supply and demand shocks. The evidence supports the mechanism qualitatively; the paper does not estimate a causal regression of forecast quality on measured inventory costs controlling for alternative commodity characteristics.

## What a reproducible extension would require

For the model, select explicit demand and production functions, a concave increasing net marginal storage-cost function, a shock process, and a horizon. Solve both market-clearing equations jointly with the carry condition, respecting nonnegative inventories. Differentiate numerically around an interior equilibrium and compare with the two analytic elasticities. Separate current-demand shocks from news about future output. This is a suggested reconstruction of the theoretical mechanism, not a calibration performed by French.

For the empirical comparison, recover the original contract-level observations and their historical market conventions. Reproduce the delivery-month dummy design, maturing-contract spot proxy, and horizon-specific basis. Match the companion paper's inference before adding a new forecast test. A prospective extension should then compare a spot-price benchmark, an unadjusted futures forecast, and a training-window bias-adjusted futures forecast on common future dates, with dependence-aware uncertainty.

Report realized forecast errors separately from expected-change estimates and from returns to holding futures. Include a risk-premium model if interpreting the basis as a conditional expectation. A portfolio strategy additionally needs contract notionals, roll trades, margin funding, liquidity, and costs; none is specified by this article.

The source's lasting result is an identification warning: the absence of statistically clear incremental forecasting power can arise because there is little predictable price variation to detect. Inventory economics explains why that problem differs across commodities. It does not allow inefficiency, unbiasedness, or profitable speculation to be inferred from one forecast regression alone.
