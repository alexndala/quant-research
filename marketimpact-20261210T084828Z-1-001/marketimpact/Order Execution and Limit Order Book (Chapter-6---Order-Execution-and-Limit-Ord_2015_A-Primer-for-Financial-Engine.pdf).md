# Order Execution and Limit Order Book

Ali N. Akansu and Mustafa U. Torun, *A Primer for Financial Engineering*, Chapter 6, Elsevier, 2015, pp. 108–138. This chapter gives an execution-cost derivation, a limit-book state example, and intraday correlation measurements on U.S. stocks and an ETF. [Local chapter](../../Finance/FinancialEngineering/Chapter-6---Order-Execution-and-Limit-Ord_2015_A-Primer-for-Financial-Engine.pdf) · [Chapter DOI](https://doi.org/10.1016/B978-0-12-801561-2.00006-X)

## Why this matters

A portfolio signal can specify a desired position using a common decision price. A real order receives a series of fill prices, while the unsold position remains exposed to market moves. The chapter's execution framework prices these two effects separately. It also explains why a backtest using observations sampled every second can underestimate how closely stocks and their ETF move together. The event sequence that determines fills also determines how quickly a price innovation appears in the return series.

The chapter brings a single modeling distinction to three practical problems. The schedule for a parent order allocates intended trade requests over time. A queue model explains whether those requests receive fills at the prices observed on a screen. A covariance estimator determines how to combine observations from multiple asynchronous queues. Confusing these levels can turn a correct signal model into a backtest with unrealistic realized turnover, understated liquidity costs, and incorrect short-horizon hedge weights.

## Measuring and benchmarking liquidation costs

In Section 6.1 the parent order is a sale of $X$ units from a long position, at equal intervals $\tau=T/N$ with deadline $T$. Let $x_i$ be inventory after trade $i$ with $x_0=X$, $x_N=0$, and $n_i=x_{i-1}-x_i$. Define the initial mark $S_0$ and fill price $\widetilde S_i$ for each child order. Implementation shortfall and average sale price are

$
\chi=S_0X-\sum_{i=1}^{N}n_i\widetilde S_i ,
\qquad
\overline S=\frac{1}{X}\sum_{i=1}^{N}n_i\widetilde S_i .
$

Use actual fill quantities if an order receives multiple executions. The expression in the chapter assumes a completely liquidated order. A partial implementation requires a rule for valuing the residue or charging the opportunity cost of the incomplete trade. The arrival-price benchmark accounts for both the impact of the order and unrelated market movement after the decision. For 900 shares marked at \$40, sales of 200 at \$39.94, 400 at \$39.72, and 300 at \$39.80 generate \$35,816. This is an execution average of about \$39.7956 and a shortfall of \$184, or 51.1 basis points of the initial mark. A low or negative shortfall on one order can reflect favorable market price moves over the holding period, so evaluate a strategy over a population of comparable orders.

A time-weighted schedule, TWAP, sells $X\tau_i/T$ in interval $\tau_i$. It balances requested order size across time. A volume-weighted schedule, VWAP, sells $X\widehat v_i/\sum_j\widehat v_j$, where $\widehat v_i$ is the forecast volume in interval $i$. A constant participation schedule in volume time is another way to express that profile. The historical VWAP benchmark weights actual market trades by volume. An advance execution plan needs historical estimates or a dynamic forecast of the intraday volume curve, because realized volume over a still-unfinished interval is unknown. The link from a schedule to its benchmark assumes execution at each interval's representative price. Large share sizes, price drift, queues, and limited fills can break that link.

In the chapter's four intervals the prices are \$7.12, \$7.86, \$7.45 and \$8.12. TWAP is \$7.6375. With market volume of 200, 200, 1,200 and 100 shares in those intervals, VWAP is about \$7.4988. Figure 6.1.1 shows how much AAPL trading volume can vary over a day, with high activity clustered near the open as expected and greater variation near the close than midday. For replay, keep forecasts strictly in the information set at order release, and evaluate tracking error against the realized benchmark as well as arrival-price shortfall. Given transaction data, an actual consolidated VWAP over an interval uses the volumes and prices of included prints, an operation that can differ from multiplying total volume by the unweighted average of prints in each bin. See pp. 108–114.

## Mean–variance execution under linear market impact

The chapter presents the Almgren–Chriss single-asset liquidation example with additive price innovations. Use dollar price units in this exercise: $\sigma$ is dollar volatility per share per square root of unit time, $\xi_i$ has mean zero and unit variance, and $u_i=n_i/\tau$ is the execution rate. The market price after interval $i$ and the current execution price obey

$
S_i=S_{i-1}+\sigma\sqrt{\tau}\,\xi_i-\tau g(u_i),
\qquad
\widetilde S_i=S_{i-1}-h(u_i).
$

The term $g$ shifts the mark on future outstanding inventory. The term $h$ affects only the price paid on the current slice in this specification. Summation by parts using $n_i=x_{i-1}-x_i$ and $x_N=0$ gives $\sum_i n_iS_{i-1}=XS_0+\sum_i x_i(S_i-S_{i-1})$. Consequently

$
\chi=\sum_{i=1}^N x_i\{\tau g(u_i)-\sigma\sqrt{\tau}\,\xi_i\}
+\sum_{i=1}^N n_i h(u_i).
$

For a fixed schedule and uncorrelated $\xi_i$, $V(\chi)=\sigma^2\tau\sum_i x_i^2$. The convention measures the interval's price risk on post-trade inventory because the child order executes against the prior mark. Another execution-time convention requires corresponding changes in the cost recursion.

Take $g(u)=\gamma u$ and $h(u)=\epsilon\,\operatorname{sign}(u)+\eta u$. Here $\epsilon$ has dollar-per-share units, $\eta$ is a cost per sale rate, and $\gamma$ is the permanent price effect per share sold. Calibrating $\epsilon$ requires a stated quote reference and spread convention. For a monotone liquidation, summing $\gamma x_in_i$ yields

$
E[\chi]=\frac{\gamma}{2}X^2+\epsilon X+
\frac{\widetilde\eta}{\tau}\sum_{i=1}^N n_i^2,
\qquad \widetilde\eta=\eta-\frac{\gamma\tau}{2}.
$

This follows from $\sum_i n_ix_i=(X^2-\sum_i n_i^2)/2$. With $\widetilde\eta>0$, the expected cost penalizes concentration across slices. Larger slices reduce the inventory and price risk earlier in the horizon. There is an efficient frontier as $\lambda$ varies in $E[\chi]+\lambda V(\chi)$, while the first two expected-cost terms remain fixed for monotone schedules.

Differentiating with respect to each interior $x_j$, holding both endpoints fixed, gives

$
\frac{x_{j-1}-2x_j+x_{j+1}}{\tau^2}
=\frac{\lambda\sigma^2}{\widetilde\eta}x_j,
\qquad j=1,\dots,N-1 .
$

For $\kappa\geq0$ solving $2[\cosh(\kappa\tau)-1]/\tau^2=\lambda\sigma^2/\widetilde\eta$, the solution for $\lambda>0$ is

$
x_j=X\frac{\sinh\{\kappa(T-j\tau)\}}{\sinh(\kappa T)}.
$

As $\lambda$ tends to zero, this approaches $X(1-j\tau/T)$ and the child size becomes constant. For long horizons and away from the terminal region, inventory decays approximately as $\exp(-\kappa t)$. Thus $1/\kappa$ is an e-folding time; half decay in that approximation takes $\log 2/\kappa$. For a numerical implementation, calculate $\kappa$ with an inverse hyperbolic cosine or solve the tridiagonal first-order conditions. Use the linear schedule for the zero-penalty limit and check $\sum_i n_i=X$ before rounding to lot sizes. Ranking trajectories by realized shortfall in a single price history confounds impact and volatility costs. Compute the model mean and variance as well as realized cost when evaluating ensembles.

Example 6.4 uses $X=1{,}000{,}000$, $T=10$ days, $\tau=1$ day, \$60 as the initial price, daily volume of five million shares, $\sigma=\$0.189$ per share per square-root day, $\epsilon=\$0.01$ per share, $\gamma=2\times10^{-8}$ dollars per share squared and $\eta=2\times10^{-7}$ dollars per share per share/day. It compares $\lambda=10^{-5}$ and $10^{-6}$ per dollar with TWAP. The plotted legend correctly puts the $10^{-5}$ case on the most front-loaded trajectory. Nearby prose calls the lower value more risk averse, which is inconsistent with both the formula and figure. The reported rates of 1.34 and 0.42 per day are approximate. With those parameters, computing equation (6.1.22) literally using the finite-step adjustment gives approximately 1.28 and 0.43 per day, respectively. Both rates imply faster initial trading under the higher risk penalty. The example illustrates chosen impact coefficients and does not fit them to an execution sample. For other stocks or participation scales, impact calibration, execution timestamps, and higher-order effects can matter more than the difference between these two rates. See pp. 115–119.

## What the limit order book changes

Section 6.2 focuses on an electronic order book that matches marketable orders with resting liquidity. A resting limit order has a side, price and quantity. For a buy, the displayed ask is the minimum resting sale price; for a sale, the displayed bid is the maximum buy price. A child order larger than the quantity on the touch can execute at several levels. A resting order placed behind an earlier limit order at the same price has queue risk. It may be passed over until its predecessors fill or cancel. A cancellation request and its acknowledgment are distinct events, so an execution can arrive while cancellation is in flight. The chapter illustrates price-time matching and discusses alternatives such as pro rata matching at a price.

Rebuild Figure 6.2.3 with a best bid of \$98.75 and best offer of \$98.76. Append a new buy limit of 100 shares at \$98.75 after a resting 200-share order. A sell market order for 200 consumes only the earlier order. Canceling the remaining 100 after this execution depletes the best bid. The next bid, \$98.74, becomes the new best and the spread increases from one cent to two. Figure 6.2.3 shows a change in the quoted spread from a cancellation without any trade print at the new best bid. A sample of last-traded prices then depicts a different return path from a sample of midquotes. This is one bridge from execution data to the covariance discussion.

The authors describe multi-level queue models based on separate random arrivals of placements, cancellations and aggressive orders. Under constant independent Poisson intensities, the state can be represented by queue lengths and price levels, and the next event time comes from the combined intensity. To check the one-level version, simulate additions and removals to the bid and ask queues until a side reaches zero. The first depletion time is an estimate of the inter-price-change duration under the model. If the ask depletes first and the book moves up under the specified reset rule, that path contributes to the upward-move probability. Conditioning on starting queue sizes provides a sanity check against event data. This procedure requires an explicit post-depletion reset law and a convention for order sizes. The chapter discusses the alternative of history-dependent Hawkes intensities to capture clustered arrivals and cross-excitation; it supplies neither an estimated point-process model nor the data to calibrate it. Keep venue and order-type assumptions explicit, since a displayed best price is different from position in its queue. See pp. 119–125.

## Sampling and the Epps effect

For synchronized zero-mean log returns $g_{1,t}$ and $g_{2,t}$ at sampling interval $T_1$, the $T_2=kT_1$ return is the sum of $k$ short returns. Its cross-covariance contains all combinations of short returns across the two return series on the common clock. Let $\Gamma_{12}(\ell)=E[g_{1,t}g_{2,t-\ell}]$. Under stationarity, the aggregate cross-covariance is

$
\operatorname{Cov}(G_1^{(k)},G_2^{(k)})
=\sum_{\ell=-(k-1)}^{k-1}(k-|\ell|)\Gamma_{12}(\ell).
$

If the only nonzero entry is $\Gamma_{12}(0)$ and neither series has serial correlation, the numerator grows by $k$, each volatility grows by $\sqrt{k}$, and measured correlation is independent of sampling frequency. This is the synchronous uncorrelated-increment result in equations (6.3.1)–(6.3.5). A lead or lag between innovations, mismatched print times and short-horizon pricing noise alter the components. In particular, previous-tick sampling can allocate the same economic shock to different bins in two names, making their same-bin return product small at short intervals. A sticky printed price can arise from a deep queue as well as from a lack of trading.

Figure 6.3.4 plots AAPL–QQQ log-return correlation over 60 observed days from April 1 to June 30, 2010. The curve rises from near zero at fine intervals to roughly 0.8–0.9 over several minutes. A separate March 17, 2011 illustration compares normalized last prints in the first two minutes at one-second sampling and over the session at five-minute sampling. It emphasizes that price changes scarce at one resolution may coincide in the same interval at another. Figure 6.3.5 repeats the sampling curve for QQQ and AAPL, MSFT, ORCL, GOOG, and INTC. Figure 6.3.6 examines AAPL–QQQ paired log-return products for one-second and daily sampling and plots the frequency of products within $3\times10^{-6}$ of zero. That frequency falls at coarser sampling. It is evidence on the distribution of observed products. The effect on the correlation coefficient also depends on how the marginal volatility estimates respond. Discarding unchanged intervals conditions on trading activity and can change the statistical target.

A faithful reconstruction requires a trade clock common across instruments, matching regular trading sessions, removing overnight moves for intraday calculations, defining how prints map to grid times, and using a consistent Pearson correlation divisor. In equation (6.3.7) the printed limits count $N+1$ products beside an $N-1$ divisor; use the actual synchronized pair count consistently. Count stale prints and measured lead-lag correlations by interval and inspect trade-return and midquote-return versions on the same dates. Decide separately whether the estimator targets contemporaneous latent covariance or observed strategy P&L at the trading clock. Section 6.4.2 discusses nonparametric synchronization, methods that work with overlapping observation intervals, and likelihood-based estimators for asynchronous prices. Those methods make different choices about microstructure noise and matching observations. The chapter gives references and illustrations rather than a comparative benchmark with code, latencies or data cleaning choices. See pp. 125–134.

## Limits on translating the models into a backtest

The chapter distinguishes market making, observed institutional order flow, automated news interpretation and cross-venue or related-security arbitrage. Its historical discussion places the 2010 Flash Crash alongside evidence that fast traders can improve price discovery on average and can exacerbate volatility under exceptional order-flow pressure. Those are claims from different empirical settings discussed in the cited literature, and the descriptive book chapter conducts no identification exercise of its own on HFT's causal effects. Seconds and milliseconds also have different infrastructure and data requirements. Even a forecast that is fast enough for its intended scale can lose its profitability after queueing, routing and fill-price selection.

The execution trajectory assumes fixed completion, no drift, known impact parameters and a deterministic schedule. The chapter illustrates the interaction of order-book depth and estimation using prices and snapshots but does not supply the venue-level event data, precise clocks or original MATLAB functions with this chapter. Recompute the chapter's arithmetic examples before estimating any parameters. In an empirical study, preserve the arrival-time reference, compare predicted versus executed child sizes, and keep realized fills, execution shortfall, inventory risk, and benchmark tracking as separate outcomes. That structure lets the same execution model be checked in liquid and stressed books without using the quality of the forecast signal to explain an execution discrepancy.
