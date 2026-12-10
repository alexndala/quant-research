# Market Microstructure

Mark B. Garman (1976), *Journal of Financial Economics* 3. Received November 1974; revised October 1975. [Source PDF](<../../Finance/garman1976.pdf>). This supplied scan has 19 pages, with printed pagination 257–275. Pointers below use those printed pages. It contains the complete model development, simulation comparison, single-price solution and references present in the file.

## Why this matters

Market clearing in expectation does not mean that buyers and sellers arrive together. A dealer must finance the random mismatch, while an order book must retain unmatched orders until another trader arrives or the orders expire. Garman makes those timing frictions explicit. Even independent, uninformed Poisson order arrivals can produce inventory failure, bid–ask spreads and reversals in transaction-price changes.

The innovative component is the construction of continuous-time stochastic exchange mechanisms from asynchronous orders. Dealer and auction markets are treated as different matching systems with different implications for transaction timing. This is not an adverse-selection model, an equilibrium with optimizing informed traders, or an empirical estimate of an optimal modern spread. It demonstrates mechanisms that can exist before informational explanations are added.

## Orders, rates and stochastic equilibrium

Individual $i$ submits orders at epochs counted by $N_i(t)$, with quantities $Y_{in}$. Cumulative demand is $X_i(t)=\sum_{n=1}^{N_i(t)}Y_{in}$. Aggregating many individually small order streams motivates an approximately compound Poisson process. Sufficient motivating conditions include a large population, independent timing, no small dominant subset and no infinite number of orders in finite time. The assumptions are substantive restrictions: strategic clustering, common news and dominant traders can violate them.

A supply or demand curve now maps price to an arrival intensity, not to a deterministic quantity that must transact during a chosen interval. Let $\lambda_B(p)$ denote public buy-order intensity and $\lambda_S(p)$ public sell-order intensity. Typically the former decreases and the latter increases with price. The stochastic equilibrium price $p^*$ equates them at $\lambda^*$. Realized flows still differ randomly. Unit order size is imposed in the tractable models, so counts and quantities coincide; with random sizes their means and variance rates would differ.

The paper also distinguishes latent willingness to trade from prices actually presented to the market. Price probability functions allocate orders across permissible prices. In the auction model these become discrete probability masses. They are exogenous inputs, not outcomes derived from individual utility or information. A market's state includes active bids, active offers and any other variables needed by the matching rule.

## Dealer market: exact inventory accounting

Section 2 initially assumes a monopolist dealer through whom every trade passes. Public buy and sell arrivals are independent Poisson streams; no customer-to-customer execution occurs. Orders have quantity one. The dealer quotes $p_B$ to buyers and $p_S$ to sellers, so these are respectively the dealer's ask and bid. This notation is easy to reverse accidentally. The accepted intensities are $\lambda_B(p_B)$ and $\lambda_S(p_S)$.

For executed public buy and sell counts $N_B,N_S$, dealer cash $C$ and stock inventory $I$ obey

$
C(t)=C(0)+p_BN_B(t)-p_SN_S(t),\qquad
I(t)=I(0)+N_S(t)-N_B(t).
$

The model disallows negative inventory or cash. Thus bankruptcy here means inability to finance the next required trade under these constraints, not insolvency after marking a leveraged portfolio to market. There is no unlimited shorting or external financing facility. The dealer seeks expected profit per unit time while avoiding certain eventual failure, initially without transaction costs.

Two drifts must be positive to avoid certainty of ruin in the fixed-quote approximation:

$
p_B\lambda_B(p_B)>p_S\lambda_S(p_S),\qquad
\lambda_S(p_S)>\lambda_B(p_B).
$

The first is positive expected cash accumulation; the second positive stock accumulation. Together they require a positive spread. They do not imply zero ruin probability: an adverse finite sequence can exhaust a finite buffer. Nor do they require the two quotes to straddle $p^*$. A dealer willing to accumulate stock can keep both quotes above it. Under monotonic rates, keeping both below it cannot meet the stock-drift condition.

The paper does not solve the full joint two-inventory ruin problem. Equation (9), p. 264, approximates cash depletion using a birth-and-death process when cash is large relative to one trade and the spread is small relative to the price level:

$
P(\text{cash ruin})\approx
\left[\frac{p_S\lambda_S(p_S)}{p_B\lambda_B(p_B)}\right]^{C(0)/\bar p}
$

when the numerator is below the denominator, with $p_S<\bar p<p_B$; otherwise eventual cash depletion is certain in that marginal approximation. The stock analogue is $[\lambda_B/\lambda_S]^{I(0)}$ when the ratio is below one. These probabilities concern coupled risks. Adding them as if they were disjoint, independent default events would be incorrect.

## Monopoly spread and transaction costs

For tractability the paper then changes the financing assumptions: inventories are effectively infinite and stock has zero expected drift, so $\lambda_B(p_B)=\lambda_S(p_S)=\lambda$. Profit arrives in cash at rate $(p_B-p_S)\lambda$. Total transaction count has rate $2\lambda$, since a customer buy and a customer sell each count as a trade.

With $\lambda_S(p)=\alpha+\beta p$ and $\lambda_B(p)=\gamma-\delta p$, $\gamma>\alpha\geq0$ and positive slopes $\beta,\delta$, invert the two curves:

$
p_S=(\lambda-\alpha)/\beta,\qquad p_B=(\gamma-\lambda)/\delta.
$

The profit-maximizing common rate is

$
\hat\lambda=\frac{\gamma\beta+\alpha\delta}{2(\beta+\delta)}.
$

This is half the competitive crossing intensity under the interior linear specification. The spread is finite because widening it suppresses arrivals. Parameters and quotes must remain in the region where the linear rate functions are nonnegative; the algebra does not authorize negative arrival intensities or an unconstrained optimum outside their domain.

If the dealer pays a cost $\xi$ on each trade, a completed buy/sell round trip costs $2\xi$. Maximizing $[p_B-p_S-2\xi]\lambda$ reduces the interior rate to

$
\lambda_\xi=\hat\lambda-\frac{\beta\delta\xi}{\beta+\delta}.
$

Thus the bid decreases, ask increases and volume falls linearly until a boundary is reached. The model describes an exogenous per-trade cost, not proportional price impact or a fee schedule with maker rebates. It also solves fixed quotes under an infinite-inventory simplification, not the dynamic inventory-dependent quoting policy whose necessity motivates the paper.

For a fixed-quote dealer accepting every arrival, the superposed transaction stream is Poisson: its count mean and variance over duration $t$ both equal $(\lambda_B+\lambda_S)t$. That conclusion does not automatically survive state-dependent quotes, rejection, finite inventory stops or strategic order flow.

## A zero-spread dealer eventually exhausts a buffer

Section 2.2 restores finite buffers and assumes a benevolent dealer at $p_B=p_S=p^*$ with matched intensities $\lambda^*$. Let initial stock be $I_s$ and cash finance $n=\lfloor C(0)/p^*\rfloor$ shares. The embedded inventory walk has absorbing boundaries at stock depletion and cash depletion. With the paper's boundary convention, stock depletion occurs with probability $n/(I_s+n)$, cash depletion with probability $I_s/(I_s+n)$, and

$
E[\tau]=\frac{I_s n}{2\lambda^*}.
$

The factor two is the combined event rate. Holding total initial wealth fixed, the product $I_sn$ is maximized by allocating equal value to stock and cash. Ruin is still certain eventually. The numerical illustration combines a 400-share specialist position requirement, 95% leverage, 6,000 daily shares of trading and 25% dealer participation to obtain a maximal expected survival of about 53 trading days; without leverage the paper gives roughly half a day. These are historical model illustrations, not contemporary exchange requirements or empirically measured default horizons.

The mechanism is the central lesson: matching mean supply and demand is insufficient to make a finite dealer a perpetual passive buffer. The article does not derive the optimal inventory-sensitive control rule; it lists that as future research.

## Double auction: state and exact simulation rules

Section 3 removes the dealer. Orders arrive at one of $K$ discrete ordered prices $p_1<\cdots<p_K$. Total buy and sell arrival rates are $\lambda$ and $\mu$, with price masses $b_j$ and $s_j$, each summing to one. Every resting order independently expires with exponential hazard $\nu$. Its mean lifetime is $1/\nu$, not $\nu$.

The state is an integer vector $n=(n_1,\ldots,n_K)$: positive entries count resting buys and negative entries resting sells. Immediate crossing prevents both types from resting at the same price. The best bid is the highest positive occupied level, and best ask the lowest negative occupied level; the implementation needs sentinel values when a side is empty.

An event-driven reconstruction of the model is straightforward:

1. At state $n$, set total event intensity $r=\lambda+\mu+\nu\sum_j|n_j|$ and draw a holding time from an exponential distribution with rate $r$.
2. Select a buy arrival, sell arrival or expiration with probabilities equal to their intensities divided by $r$. Draw a new order's intended price from $b$ or $s$.
3. A buy at or above the current ask executes one unit at that ask and increases its negative count by one. Otherwise it adds one to the buy count at its own price. A sell at or below the current bid executes there and reduces its positive count by one; otherwise it adds a resting sell.
4. For expiration, choose a level with probability proportional to $|n_j|$ and move its count one unit toward zero. This is equivalent to independent identical exponential clocks for all resting orders.
5. Record transaction price and execution time only for crossing events, while retaining all events for time-weighted state statistics.

This is an implementation of assumptions A-1–A-4 and the transition logic, not pseudocode printed in the article. Unit quantity means that queue priority within a level is immaterial to aggregate depth; it would matter for a tagged trader's fill probability. There are no market-wide news signals, hidden orders, latency races, strategic cancellation or endogenous price selection.

The full vector process is Markov. Its stationary probabilities formally solve the balance equations, but the general solution is difficult, motivating Monte Carlo simulation. The transaction-price series is only a projection of the state. It need not itself be a first-order Markov chain, and Poisson input does not imply a Poisson output transaction stream when execution depends on the standing book.

## Simulation experiment and observed reversals

The published experiment, p. 270, specifies $K=8$, $p_i=i$, $\lambda=\mu=50$, $\nu=1$, and buy masses

$
b=(1,3,12,17,9,7,5,3)/57.
$

Sell masses reverse this sequence, implementing buyer/seller symmetry. Approximately 10,000 transactions are simulated. The prices and intensities are arbitrary illustrative units. No random seed, initial book, burn-in length, Monte Carlo uncertainty, repeated-run distribution or calibration criterion is supplied. A reproduction must disclose those choices; exact cell-for-cell matching of a single stochastic table is not a reasonable validation target without the original random stream.

The table counts successive price changes $\Delta P_{t-1}$ and $\Delta P_t$, in tick units, including zero changes. Eleven observations involving changes of magnitude four were omitted for comparison. Table 1 displays 9,965 pairs. Given a preceding −1 tick change, the next −1 count is 296 while the next +1 count is 907; after a preceding +1, the next −1 count is 897 versus 288 for another +1. Immediate reversals dominate continuation at this scale.

Table 2 reproduces Niederhoffer and Osborne's observations from the first seven stocks in the Dow Jones Industrial Average, totaling 10,536 pairs. After −1 the empirical −1 and +1 cells are 231 and 777; after +1 they are 709 and 236. Zero-to-zero changes occur 3,139 times, compared with 1,384 in the simulation. The visual resemblance in reversal cells is qualitative rather than a fitted likelihood or goodness-of-fit test. Market dates, full stock identities and collection details are not supplied here; they would need the cited source for exact empirical reconstruction.

Garman argues that market structure can generate reversals without attributing them to behavioral dependence in trader decisions. That is a possibility result, not identification that all empirical reversals arise from this mechanism. His discussion also questions simple stationary transition models. Strictly, projection of a stationary book can produce a stationary price process that is not first-order Markov; non-Markov dependence and nonstationarity should not be treated as synonyms. The model gives a reason to condition on book state, not a general proof that unconditional transition frequencies cannot be stationary.

## Single-price model: an analytic verification target

Set $K=1$. Let integer $n$ be the signed queue: positive for waiting buys, negative for sells, zero for empty. Denote arrival rates $\lambda_B,\lambda_S$. The upward and downward transition intensities are

$
q_{n,n+1}=\lambda_B+\nu\max(-n,0),\qquad
q_{n,n-1}=\lambda_S+\nu\max(n,0).
$

A generator's diagonal is the negative sum of its off-diagonal intensities; the paper writes a positive departure rate in its balance-equation notation. These conventions should not be mixed in a matrix implementation.

Detailed balance gives, for $m\geq1$,

$
a_m=a_0\prod_{i=1}^m\frac{\lambda_B}{\lambda_S+i\nu},\qquad
a_{-m}=a_0\prod_{i=1}^m\frac{\lambda_S}{\lambda_B+i\nu}.
$

Normalize the two infinite tails and $a_0$ to one. This recurrence is usually easier to implement reliably than special-function identities; accumulate terms until the omitted tail is negligible and use scaling or log sums for large ratios. The incomplete-gamma representation in Equations (20)–(22) is another route, but its integrand convention must be checked against the series.

For equal arrival rates with $\lambda^*/\nu=2$, the paper gives $a_0\approx0.294$, each sign's total mass about 0.353, $a_{\pm1}\approx0.196$, $a_{\pm2}\approx0.098$ and $a_{\pm3}\approx0.039$. These furnish useful independent checks on an event-driven simulator. Sample state probabilities in calendar time, weighting each state by its holding time; sampling only transaction epochs gives a different distribution.

Taking the generator's expectation yields $E[n]=(\lambda_B-\lambda_S)/\nu$. The imbalance is absorbed by expiration in stationarity. From Equation (27),

$
E|n|=\frac{(\lambda_B+\lambda_S)a_0+
(\lambda_B-\lambda_S)a_++(\lambda_S-\lambda_B)a_-}{\nu},
$

where $a_+,a_-$ are total positive and negative masses. The next printed sentence incorrectly drops $a_0$ when specializing to equal arrivals. The correct specialization is $E|n|=2\lambda^*a_0/\nu$, about 1.176 in the stated example, rather than $2\lambda^*/\nu=4$. This follows both from the displayed Equation (27) and the stationary probabilities. It is a source correction, not a new empirical finding.

## Scope and practical use

The paper separates three ideas often conflated in execution research: mean flow balance, inventory survival, and transaction-price dependence. Its dealer model provides finite-buffer ruin logic; its order-book model provides an explicit stochastic matching mechanism; its simulation demonstrates a plausible reversal pattern. These results do not calibrate order-arrival curves, validate Poisson independence on modern data or solve an optimal control problem.

A disciplined extension would estimate arrivals and cancellation hazards from timestamped book events, test whether counts and durations fit the independent exponential assumptions, then compare state-conditioned simulated and observed spread, depth, waiting-time and transaction-change distributions. That is a research design suggested by the model, not an experiment completed in the source. Its lasting methodological contribution is to make the exchange mechanism part of the model rather than infer trader preferences directly from a transaction series whose dynamics already reflect that mechanism.
