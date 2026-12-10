# Positive Feedback Investment Strategies and Destabilizing Rational Speculation

J. Bradford De Long, Andrei Shleifer, Lawrence H. Summers, and Robert J. Waldmann, *Journal of Finance* 45(2), June 1990, pp. 379–395. Source: [NoiseTraders_DelongShleiferSummersWaldmann_1990a.pdf](<../../Finance/NoiseTraders_DelongShleiferSummersWaldmann_1990a.pdf>). The filename's “1990a” should not be used to identify the paper: the document is the positive-feedback article, conventionally distinguished from the authors' separate *Noise Trader Risk in Financial Markets*. All 18 PDF pages, including the archive cover and references, were inspected; equation and page pointers below refer to the article.

## Why this matters

Rational speculation need not mean buying underpriced assets and selling overpriced ones immediately. If other investors predictably buy after a price increase, an informed investor can rationally buy ahead of their demand. In equilibrium that anticipatory buying raises today's price, induces tomorrow's feedback demand, and increases the eventual deviation from fundamentals. The rational investor can initially amplify mispricing and later trade against it without holding inconsistent beliefs.

The innovation is a competitive, price-taking mechanism. No individual speculator needs to manipulate prices or command market power. Destabilization comes from the aggregate response of informed investors interacting with a demand rule that responds to past price changes. The paper establishes a theoretical possibility with explicit comparative statics. It does not estimate the prevalence, profitability, or welfare cost of this mechanism in a contemporary market.

## Four-date economy and investor types

Dates are $0,1,2,3$. Cash is available elastically and pays zero net interest. A stock-like asset is in zero net supply, so positions represent side bets whose aggregate holdings sum to zero. It pays $\Phi+\theta$ at liquidation in date 3. The final shock $\theta$ is independent normal risk with mean zero and variance $\sigma_\theta^2$, unresolved until date 3. The earlier fundamental component $\Phi$ has mean zero and takes values $\phi,0,-\phi$. A signal about it arrives to informed speculators at date 1; its value becomes public at date 2.

There is mass one of feedback investors, mass $\mu$ of informed rational investors, and mass $1-\mu$ of passive investors. Thus total non-feedback risk-bearing capacity is held fixed as informed investors replace passive ones. This is the main comparative experiment. Simply adding informed capital would also increase aggregate risk-bearing capacity and introduce a separate stabilizing effect. The paper abstracts from that effect to isolate anticipation of future demand.

The passive investors are not fully rational uninformed investors. They neither receive the date-one signal nor infer it from prices, even when equilibrium prices would reveal it. Their demand rules are imposed. The feedback investors likewise do not optimize with correct beliefs under the actual price process. The rationality claim applies specifically to the informed speculators.

Date 0 is a benchmark with $p_0=0$ and no trade. At date 1, feedback demand is zero because there was no previous price increase. Passive demand is $-\alpha p_1$. At date 2, feedback demand is

$
D_2^f=\beta(p_1-p_0)=\beta p_1,\qquad \beta>0.
$

This is an order based on the prior change, independent of the current date-two execution price. It is not instantaneous positive feedback to the current price. That lag is central to the opportunity to anticipate demand.

Both passive investors and each rational speculator have date-two demand

$
D_2^e=D_2^r=\alpha(\Phi-p_2),\qquad \alpha=\frac{1}{2\gamma\sigma_\theta^2},
$

where $\gamma$ is the risk-aversion coefficient in a mean–variance formulation with penalty $\gamma\operatorname{Var}(W)$. The factor two in the denominator follows that convention. Do not silently replace it with a utility convention using half the variance penalty. At date 3 the dividend is known and the asset settles at $p_3=\Phi+\theta$.

For a stable finite amplification solution the paper requires $\alpha>\beta$. As feedback approaches the aggregate stabilizing demand slope, the amplification denominator becomes small. At or beyond the boundary the finite stable equilibrium derived here is unavailable; this is not a calibrated prediction of infinite real-world prices.

## Backward solution with a perfect signal

At date 2, market clearing is

$
0=\beta p_1+\alpha(\Phi-p_2),\qquad p_2=\Phi+\frac{\beta}{\alpha}p_1.
$

With a noiseless signal at date 1 and any $\mu>0$, informed investors know the date-two price. A riskless round trip between dates 1 and 2 forces $p_1=p_2$. For a positive fundamental realization $\Phi=\phi$,

$
p_1=p_2=\frac{\alpha\phi}{\alpha-\beta}.
$

Without informed investors, $p_1=0$ and $p_2=\phi$. Informed trading brings information forward, but also creates the past price rise that attracts feedback buying. If $\beta>\alpha/2$, the positive-signal price at date 1 lies farther from the signal-implied fundamental $\phi$ than the uninformed price of zero does, and date-two price is also farther from its fundamental.

The solution is discontinuous at $\mu=0$: an arbitrarily small positive mass of informed investors can eliminate a known interdate price difference through unlimited positions. Increasing $\mu$ further does not change the price path. This is a consequence of the noiseless short-horizon arbitrage and absent position limits, rather than a general claim that one tiny informed investor always determines prices. The noisy-signal model removes this discontinuity and makes risk-bearing capacity relevant to anticipatory trading.

## Noisy signal, state-contingent prices, and optimal demand

The joint probabilities in Equation 5 are

$
\Pr(\epsilon=\phi,\Phi=\phi)=\Pr(\epsilon=\phi,\Phi=0)=\Pr(\epsilon=-\phi,\Phi=-\phi)=\Pr(\epsilon=-\phi,\Phi=0)=\frac14.
$

Conditional on $\epsilon=\phi$, the fundamental is $\phi$ or zero with probability one-half each. Call these date-two states $a$ and $b$. Market clearing gives

$
p_{2a}=\phi+\frac{\beta}{\alpha}p_1,\qquad p_{2b}=\frac{\beta}{\alpha}p_1.
$

For $0<\mu<1$, date-one clearing requires $\mu D_1^r=\alpha(1-\mu)p_1$. The informed investor's optimized date-two opportunity has the same certainty-equivalent value in the two states because both the asset's fundamental and price differ by $\phi$. This permits treating the first-stage choice through the distribution of date-two certainty-equivalent wealth.

Specifically, after choosing $D_1^r$, that wealth is

$
W_{2a}=D_1^r(p_{2a}-p_1)+\frac{\alpha}{2}(p_{2a}-\phi)^2,\qquad
W_{2b}=D_1^r(p_{2b}-p_1)+\frac{\alpha}{2}p_{2b}^2.
$

The squared opportunity terms are equal because $p_{2a}-\phi=p_{2b}$. Maximizing the mean–variance criterion therefore yields Equation 17:

$
D_1^r=\frac{p_{2a}+p_{2b}-2p_1}{\gamma(p_{2a}-p_{2b})^2}.
$

Solving these four equations gives the date-one equilibrium in Equation 18:

$
p_1=\frac{\phi}{2}\frac{\alpha}{\alpha-\beta}
\left[1+\frac{\phi^2}{4\sigma_\theta^2}\frac{\alpha}{\alpha-\beta}\frac{1-\mu}{\mu}\right]^{-1}.
$

Set $p_1=0$ separately at $\mu=0$. At $\mu=1$, $p_1=(\phi/2)\alpha/(\alpha-\beta)$: aggregate rational holdings at date 1 are zero because there is no passive counterparty, and the price equals expected date-two price. For intermediate masses, risk limits the extent to which speculators bring the expected future price into the present. This gives a continuous response to informed participation.

No cost model, funding constraint, short-sale restriction, or wealth-dependent capacity is included. Negative asset prices are mathematically permissible because the security is a zero-supply side bet. The normal terminal shock and mean–variance approximation should not be interpreted as a literal model of a limited-liability equity share with large shocks. The authors require fundamental news to be small enough for their approximation.

## Destabilization conditions and price paths

For any positive informed mass after a positive signal, $p_1>0$. Consequently, both date-two states have overpricing $p_2-\Phi=(\beta/\alpha)p_1>0$. Without informed investors the date-two price equals its then-known expected dividend. Informed entry therefore always increases date-two distance from fundamentals in this experiment.

At date 1 the appropriate conditional fundamental is $\phi/2$. A small informed mass initially moves price toward that value. To be farther from it than the no-informed price of zero is, price must exceed $\phi$, not merely exceed $\phi/2$. Equation 21 gives the exact condition:

$
\frac{1-\mu}{\mu}<\frac{2\sigma_\theta^2}{\phi^2}\left[1-2\frac{\alpha-\beta}{\alpha}\right].
$

The right-hand side is positive only if $\beta>\alpha/2$. With that restriction, a threshold $\mu^*<1$ exists above which date-one distance also increases. Stronger feedback lowers the threshold. A higher ratio of terminal unresolved risk to signal uncertainty also makes this distortion easier in the paper's comparative discussion, subject to the relationships among $\alpha$, risk aversion, and terminal variance. One should specify which primitive parameters are held fixed when changing that ratio.

Figures 1 and 2 are schematic price paths illustrating the noiseless and noisy cases, not estimated trajectories or simulations with a reported market calibration. Reproducing the algebra requires only the stated parameters and state probabilities; reproducing a particular real market episode would require data and estimates the paper does not supply.

## Return patterns and the distinction from rational bubbles

In the noisy case, a positive signal raises $p_1$, and the expected price tends to rise further at date 2 because speculators demand compensation for the uncertainty resolved then. At liquidation prices return to realized fundamentals. This can generate short-horizon continuation and longer-horizon reversal. The same investor can anticipate both without inconsistent expectations: the expected near-term buyer is a feedback trader, while terminal value remains fundamental.

At the peak, rational investors may sell their long positions and go short even as feedback investors buy. The model's zero unconditional risk premium makes expected subsequent price changes negative in the illustrative peak state. With a positive equilibrium premium, the relevant conclusion could instead be subnormal but positive expected returns. This differs from a fully rational bubble in which the expected return at the peak remains at its required risk-adjusted level.

These correlations are not uniquely diagnostic of the mechanism. The authors acknowledge that public news followed by feedback trading could produce continuation and reversal without anticipatory speculators. They also note that nonsynchronous trading can create spurious short-horizon index autocorrelation. Most importantly, long-run reversal is forced by the imposed terminal liquidation date. The model does not endogenously determine when a bubble crashes, how long it survives, or which calendar horizon a trading rule should use.

## Evidence, limitations, and replication use

Section I reviews experimental and survey evidence for extrapolation. In the cited Andreassen–Kraus experiments, trending series move about 9% over 40 simulated trading days, whereas the trendless comparison is adjusted to return to its initial level. Subjects tend to switch from level tracking to trend chasing when a sustained trend is apparent. Housing, exchange-rate, and 1987-crash surveys provide additional motivation. These are previously published studies summarized by the authors, not experiments newly conducted or re-estimated in this paper.

The discussion of conglomerates, REITs, and Soros supplies historical intuition, not an identified quantitative test. There is no new dataset, portfolio backtest, transaction-cost evaluation, statistical confidence interval, or estimated feedback coefficient. Claims that the mechanism explains actual aggregate market volatility remain hypotheses consistent with selected observations.

To reconstruct the theory, choose $\gamma,\sigma_\theta,\phi,\beta$, derive $\alpha$, verify $0<\beta<\alpha$, and solve backward under each information structure. In the noisy case, verify date-one clearing using Equation 17 and date-two clearing in both states, then compare conditional fundamental distances for several $\mu$ values. Separate the perfect-signal limit from the small-informed-mass limit: the discontinuity of the former is economically material. Also keep the main replacement experiment distinct from adding new informed capital.

Persistence of feedback behavior is assumed rather than solved through learning or wealth evolution. The authors suggest slow learning across rare episodes, replacement of investors, replenished savings, and possible risk compensation as reasons it might persist. They do not prove survival in this model. The practical takeaway is therefore a warning about equilibrium incentives: informed, competitive traders may amplify a predictable demand wave before correcting it. It is not a guarantee that trend following earns abnormal profits, or that more sophisticated participation always destabilizes prices.
