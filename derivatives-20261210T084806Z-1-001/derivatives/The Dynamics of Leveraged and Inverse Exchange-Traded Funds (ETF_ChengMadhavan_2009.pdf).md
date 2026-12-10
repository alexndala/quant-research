# The Dynamics of Leveraged and Inverse Exchange-Traded Funds

Minder Cheng and Ananth Madhavan, Barclays Global Investors, April 8, 2009. Source: [ETF_ChengMadhavan_2009.pdf](../../Finance/ETF_ChengMadhavan_2009.pdf). The complete 23-page manuscript was read, including six tables, five figures, footnotes, and references. This paper is distinct from Avellaneda–Zhang's contemporaneous path-dependence study: its central additional emphasis is the direction, scale, and potential market impact of rebalancing flows.

## Why this matters

Holding a long leveraged fund and an inverse fund against the same index does not make their daily reset trades cancel. Both can demand purchases after an index rise and sales after a decline. Inverse funds can require more adjustment than equally sized positive-leverage funds. A market-impact or closing-liquidity model based only on net directional ETF exposure can therefore miss a common source of procyclical demand.

The paper derives that demand, places it in a simple feedback model of prices, and estimates its scale using early-2009 fund assets. It also models compounded fund returns and distinguishes mean from median long-run outcomes. Those mechanisms are useful for reconstructing product behavior. The empirical evidence, however, does not causally establish that leveraged ETFs produced a specified fraction of closing volatility, and several cost and asymptotic arguments need qualification.

## Product mechanics and the reset calculation

Use $A_n$ for a fund's beginning-of-period net assets, $x$ for its target leverage, and $r_n$ for the underlying index's return over the next reset interval. The examples cover $x=-3,-2,-1,2,3$. Ignore dividends, fees, investor subscriptions/redemptions, and tracking discrepancies initially. The fund starts with signed underlying exposure $L_n=xA_n$. After the index moves, that exposure is $E_{n+1}=xA_n(1+r_n)$, whereas fund net assets become $A_{n+1}=A_n(1+xr_n)$.

To restore leverage $x$ on the new asset base, target exposure is $L_{n+1}=xA_n(1+xr_n)$. Consequently the additional signed exposure required is

$
\Delta_{n+1}=L_{n+1}-E_{n+1}=A_n(x^2-x)r_n.
$

For the leverage values studied, $x^2-x$ is nonnegative. It is two for $x=2$ or $x=-1$, six for $x=3$ or $x=-2$, and twelve for $x=-3$. A positive index return calls for buying more exposure, including reducing a short position in an inverse fund. A negative return calls for selling exposure, including making an inverse fund's short position larger.

The demand is proportional to *beginning* assets times the underlying return. It is not six times the change in a double-inverse fund's own NAV: its NAV change is $xA_nr_n$, so the reset demand equals $(x-1)$ times that change. For $x=-2$, it is minus three times the NAV change. The introductory wording conflates these scales; Eq. (11) supplies the precise calculation.

For fractional positive leverage between zero and one, $x^2-x$ is negative and the direction changes. The authors' claim about universal same-direction flow pertains to their leveraged and inverse products, not every constant-weight allocation. Unleveraged $x=1$ needs no reset from this mechanism. Ordinary ETFs can still rebalance because of index changes, corporate actions, or investor flows; the result only eliminates the leverage-maintenance component.

## Two-day numerical examples

Start with index 100 and fund net assets USD 100. Let the index fall 10%, then rise 10%, ending at 99. A double-long fund falls to 80, then rises to 96. Its first reset cuts exposure from 180 to 160, a sale of 20; the next reset raises exposure from 176 to 192, a purchase of 16.

For a double-inverse fund, assets rise to 120 after the first day and then fall to 96. Its signed exposure moves from −180 before reset to −240 after reset, a sale of 60. On the second day the pre-reset exposure is −264 and the target is −192, a purchase of 72. The long and inverse funds therefore trade in the same direction on both dates even though their daily returns have opposite signs.

A different path that stays at 100 on day one and falls to 99 on day two leaves the double-long fund at 98, rather than 96. Both paths have the same terminal index level. Their compounded leveraged values differ because resetting responds to intermediate returns. These examples require no stochastic model; they follow exactly from the discrete product $\prod_n(1+xr_n)$.

The comparison to $1+x(S_N/S_0-1)$ is a comparison with static leverage. Its financing and margin assumptions must be stated if interpreted as a tradable alternative. In particular, a static leveraged account can reach negative equity under moves that a smooth continuously reset model avoids.

## Aggregate demand and what is being approximated

For funds sharing a common underlying return, aggregate reset flow is

$
\Delta_n=\left[\sum_{i=1}^K A_{i,n-1}(x_i^2-x_i)\right]r_n.
$

For heterogeneous indexes, the more faithful expression sums $A_i(x_i^2-x_i)r_{i,n}$ before mapping each exposure into constituent stocks, swaps, or futures. The paper's scenario table assumes that all indexes and subindexes experience the same return. This simplifies aggregation during highly correlated markets but is not an identity when sectors diverge.

The equation describes funds' required changes in economic exposure. It does not say that every dollar must appear as an aggressive cash-equity order in the closing auction. Swap counterparties can net client exposures, hedge earlier, use futures, warehouse risk, or trade related instruments. Creations and redemptions can offset or reinforce the mechanical reset. The baseline calculation excludes those channels.

In a simple flow extension, an end-of-period cash subscription $F$ adds target exposure $xF$ to the reset equation, subject to its actual timing. This derived term can oppose $A(x^2-x)r$. Therefore the no-offset result applies to the mechanical long-versus-inverse reset components, not to every possible aggregate flow after investors and dealers respond.

The authors argue that execution tends to cluster near the close because the target depends on the close-to-close return. This is a plausible exposure-control mechanism. It does not provide exact execution timestamps or prove that all counterparties wait until the final auction. The use of total-return swaps shifts execution to dealers rather than eliminating its possible market impact.

## A linear feedback model of prices

Section 3.2 assumes a positive impact coefficient $\lambda$, non-ETF signed flow $q_n$, a news/noise shock $w_n$, and a fraction $\phi$ of the reset's price effect occurring contemporaneously. Let $c_n=A_n(x^2-x)/S_n$. A consistent same-period notation is

$
\delta S_{n+1}=\lambda[q_n+\phi\Delta_{n+1}+(1-\phi)\Delta_n]+w_n,\qquad \Delta_{n+1}=c_n\delta S_{n+1}.
$

Solving gives

$
\delta S_{n+1}=\frac{\lambda[q_n+(1-\phi)\Delta_n]+w_n}{1-\lambda\phi c_n}.
$

The source's Eq. (12) labels the contemporaneous hedge with a different time subscript from Eq. (13), while Eq. (14) uses the contemporaneous substitution. The reindexing above makes the intended feedback explicit. Under $0\leq\lambda\phi c_n<1$, the denominator magnifies movements caused by other flows and news as well as the initial fund-related disturbance.

If the numerator's conditional variance were fixed, price-change variance would be multiplied by $(1-\lambda\phi c_n)^{-2}$. This is a model implication, not an estimated causal multiplier in the paper. When part of the impact spills into the next interval, lagged flow can introduce serial dependence. The model requires compatible units for price changes, exposure flow, and the impact coefficient; an index-point change and a dollar cash order cannot be mixed without a conversion.

The stability condition matters. An apparent singularity as the feedback coefficient approaches one is not evidence that a real market must explode. Liquidity supply, impact, investor flows, execution schedules, and constraints would change. The linear model contains no endogenous stabilizing response or nonlinear equilibrium construction beyond its specified domain.

Neither $\lambda$ nor $\phi$ is estimated from identified fund orders. Volatility may itself increase dealer impact and attract fund inflows, so observed association between product growth and late-day price variation is not a causal test of this feedback equation. The mechanism offers a hypothesis and scenario framework, rather than a complete empirical attribution of the 2008 crisis.

## Empirical inventory and scenario magnitudes

The broad introduction refers to more than 106 leveraged and inverse US products with around USD 22 billion in assets, including asset classes beyond domestic equities. The domestic-equity section first says 83 funds and then describes 84 funds with about USD 19 billion at end-January 2009. That count discrepancy is unresolved. About USD 1.4 billion, 7.3%, is in newly introduced positive or negative triple-leverage products.

Table 4 summarizes quoted liquidity, expenses, and a turnover-based holding-period proxy by leverage group. For positive double leverage, reported spread is 42.4 basis points, quoted depth USD 134,200, typical order size USD 17,800, expense ratio 89.4 basis points, and holding-period proxy 15.2 days. Negative double leverage has spread 35.3 basis points, depth USD 249,200, order size USD 67,800, expense ratio 89.4 basis points, and proxy 6.7 days. The positive/negative triple groups have much shorter holding proxies, 1.7 and 1.2 days.

The holding proxy is month-end shares outstanding divided by average daily share volume. It is not a direct observation of each investor's holding period: the same shares can trade repeatedly and trading is heterogeneous. Weighting conventions for every table average and the full trade/quote cleaning rules are not specified, limiting numerical reconstruction.

For end-February 2009 assets, Table 5 predicts reset demands of USD 787 million, 3.934 billion, 7.873 billion, and 11.811 billion for common index rises of 1%, 5%, 10%, and 15%. Corresponding quoted closing-volume shares are 16.8%, 50.2%, 66.9%, and 75.2%.

Those percentages add the projected reset volume to the denominator. They are approximately $D/(V_0+D)$, with baseline closing volume around USD 3.9 billion implied by the rounded entries. They are not $D/V_0$, and not observed fractions of a fixed realized auction. This explains why dollar demand is linear in return while the tabulated share is nonlinear.

The analogous five-percent-move scenarios using year-end 2007 and 2008 assets yield about USD 2.1 billion and 3.5 billion, respectively, versus approximately 3.9 billion later. These are changes in modeled demand given asset inventories. The sample omits leveraged mutual funds and assumes common returns, while actual dealer netting may reduce external execution. Neither omission supplies a one-sided numerical bound on realized stock-market flow without additional evidence.

## Continuous return dynamics

The return model assumes geometric Brownian motion $dS/S=\mu dt+\sigma dW$ with constant drift and volatility, and continuously maintained leverage $dA/A=x\,dS/S$. Fees, dividends, and financing are initially excluded or regarded as implicit in product implementation. The solution is

$
A_T/A_0=(S_T/S_0)^x\exp\left[\frac{x-x^2}{2}\sigma^2T\right].
$

It follows from subtracting $x$ times the underlying log-return equation from the fund log-return equation. Fund log return has mean $(x\mu-x^2\sigma^2/2)T$ and standard deviation $|x|\sigma\sqrt T$. The paper repeatedly writes $x\sigma$ as a volatility even for negative $x$; volatility is nonnegative, so the absolute value is required. The signed Brownian loading remains $x\sigma$ and retains the direction of comovement.

The variance scalar is less than one for the leverage values under study. At $x=3$ or $x=-2$, volatility 50% and five years give $e^{-3(0.5)^2(5)}\approx0.0235$, close to the source's 2.3%. This is the multiplier on the *power* of the underlying gross return, not the final fund value by itself and not a fixed percentage loss relative to every static strategy.

With constant volatility and continuous resetting, a fixed terminal index level and fixed horizon determine the scalar. Genuine path variation in realized variance is more apparent in a stochastic-volatility extension or in the exact discrete product. The source uses finite discrete examples to motivate path dependence and a continuous constant-volatility model to obtain tractable distributional results. Those are related descriptions, not interchangeable exact formulas at every reset frequency.

The strict positivity of a geometric Brownian solution should also not be generalized to arbitrary daily-reset products with jumps. A discrete factor $1+xr_n$ can become nonpositive after a sufficiently adverse move. Real products may stop, rebalance intraday, or change exposure. Limited liability and the model's positivity are not proof that the fund retains meaningful capital under every possible path.

## Expected values, medians, and corrected growth conditions

Under the model, $E[A_T/A_0]=e^{x\mu T}$ whereas the median is $e^{(x\mu-x^2\sigma^2/2)T}$. The mean can be driven by rare favorable outcomes while most paths fare much worse. In the constant-coefficient Brownian model, the long-run realized log-growth rate is $x\mu-x^2\sigma^2/2$ because $W_T/T\to0$ almost surely.

For positive leverage $x>1$, the underlying has positive median growth when $\mu>\sigma^2/2$, while the leveraged fund has negative median growth when $\mu<x\sigma^2/2$. Thus the joint region is

$
\sigma^2/2<\mu<x\sigma^2/2.
$

The final special-case inequality on PDF p. 16 omits the factor one half in its upper bound. The earlier individual condition and the log-growth equation imply the corrected version above. For inverse exposure $x<0$ and positive underlying drift, both the drift contribution and variance term reduce log growth.

A decaying variance scalar does not by itself establish that the fund's absolute value converges to zero: the power term can grow. Likewise, higher volatility can lower median growth while leaving the arithmetic expectation unchanged at fixed $\mu$ in this particular idealized model. State the comparison and conditioning before calling the scalar “value destruction.” The paper itself acknowledges sufficiently favorable price paths that produce substantial gains.

## Frictions: useful scaling, problematic interpretation

The dealer-cost section replaces leverage by $x'=(1-\theta)x$, so the daily return is modeled as $(1-\theta)xr_n$. This is an exposure attenuation model. It is not equivalent to deducting a positive transaction fee from wealth: when the underlying return is zero it charges nothing, and when the leveraged return is negative it softens the loss. The preceding cost expression proportional to *signed* exposure can also become negative for inverse funds. A literal cash-cost implementation needs a nonnegative cost based on absolute exposure or traded amount.

The impact-cost illustration assumes a per-period normalized charge proportional to $(x^2-x)|r_n|$. With negligible daily mean and normal increments, $E|r_n|\approx\sigma\sqrt{2\tau/\pi}$, giving expected charge proportional to $(x^2-x)\sigma\sqrt{2\tau/\pi}$. The cost coefficient here needs its own units and should not automatically be identified with the earlier price-impact coefficient.

For a fixed calendar horizon, there are approximately $T/\tau$ trades, so total expected cost under this linear absolute-flow convention scales as $1/\sqrt\tau$. Less frequent resets reduce modeled cumulative cost while increasing deviation from fixed daily leverage. Doubling the interval raises cost per trade by $\sqrt2-1\approx41.4\%$, not the printed 44%, and halves the number of trades. This is a consequence of the assumed linear cost; a different impact function changes the scaling.

Changing the reset interval does alter exact finite-frequency compounding and extreme-loss exposure. The assertion that it leaves long-run economics unchanged is only a broad continuous-approximation statement, not an exact equality between daily and weekly products on a fixed return path. No optimal reset frequency is estimated.

## SKF example and what it identifies

Using Bloomberg corporate-action-adjusted closes, the authors regress 502 daily SKF returns on IYF returns from February 1, 2007–February 1, 2009. The slope is −1.94 and $R^2=0.98$, against nominal daily leverage −2. First-order autocorrelations are −0.07 for SKF and −0.09 for IYF. They interpret the slope attenuation as $\theta=0.03$ in their model.

That three percent is the relative reduction in slope magnitude from two to 1.94. It is not an identified daily three-percent cash trading cost. Basis mismatch, market-price versus NAV differences, financing, return measurement, reset timing, and noise can also affect the regression. The fitted slope does not isolate one friction channel.

For the stated monthly comparison over November 2008–February 2009, the slope is −1.75 and $R^2=0.76$. The description leaves the exact monthly regression sample construction unclear. Compounding alone changes a monthly linear relation, so a weaker slope does not by itself measure accumulated dealer impact. The source reports SKF and IYF both falling, by 25.1% and 36.35%, from November 2008 through March 2009; that illustrates path dependence, not a contradiction of inverse daily exposure.

Historical capital-gain distributions are cited as an additional friction, with 2008 examples spanning 4%–86%. These are historical observations from the manuscript, not current tax guidance. Tax consequences depend on investor circumstances and distribution character; no complete after-tax portfolio comparison is supplied.

## Reproduction limits and implications

A faithful reconstruction begins with fund assets by date, leverage mandates, index assignments, daily returns, and a clear distinction between signed exposure and traded notional. Reproduce the tables' common-return scenarios before introducing actual sector returns, investor flows, and dealer netting. Maintain separate accounting for reset demand, its executable instruments, price impact, and cash costs.

The paper provides no identified order-flow dataset, estimated feedback parameters, prospective trading test, cost-adjusted front-running strategy, or uncertainty intervals around the aggregate scenarios. Its proposals for investor education, exposure disclosure, and product-design scrutiny follow from the mechanisms, but are not evaluated as policy experiments. Its regulatory descriptions concern 2009 and should not be treated as current rules.

The most robust result is the reset identity $A(x^2-x)r$: opposite daily investment exposures can create reinforcing hedge trades. The geometric-Brownian model then clarifies the difference between arithmetic expectation and typical compound growth. Claims about realized closing volatility, cash transaction costs, and universal long-horizon suitability are materially weaker and require the additional data, corrected formulas, and information about actual market implementation identified above.
