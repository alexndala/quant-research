# Three centuries of asset pricing

Elroy Dimson and Massoud Mussavian, *Journal of Banking & Finance* 23 (1999), pp. 1745–1769. [Source PDF](<../../Finance/AssetPricing_DimsonMussavian_1999.pdf>). All 25 pages, including references, were read. Section pointers below refer to the source; PDF page 1 is journal page 1745.

## Why this matters

The review explains how modern finance grew from three connected ideas: portfolio risk depends on covariance, equilibrium prices reflect how risks affect investors, and replicated payoffs cannot have different prices without an arbitrage opportunity. Their connections matter, but their assumptions and uses are different. A risk model, an expected-return model, and a derivative-pricing model should not be treated as interchangeable tools.

The authors' contribution is historical synthesis. They identify seminal papers, explain the problems each solved, and show how empirical difficulties prompted theoretical changes. They do not introduce a new estimated model or original dataset. The formulas in this note make the reviewed mechanisms explicit; they are explanatory reconstructions, not equations fitted by Dimson and Mussavian.

For reimplementation, the review is a map to original sources. It supplies enough conceptual structure to distinguish the main models and some empirical designs, but not full calibration or software for every theory. Its conclusions and assessments describe a literature viewed in 1999, not a current survey of all subsequent research.

## Expected utility, uncertainty, and state-contingent claims

Section 2 starts with Bernoulli's 1738 analysis of the St Petersburg problem. The key departure is from maximizing expected monetary payoff to evaluating the utility of wealth. Diminishing marginal utility makes the same additional payoff less valuable to someone already wealthy and permits a rational distinction between a high mean payoff and an attractive gamble.

In modern notation, an investor compares $E[U(W)]$ rather than $E[W]$. This distinction does not itself identify a utility function for every investor or supply probabilities. The review traces later axiomatization to von Neumann–Morgenstern and Savage and distinguishes Knightian risk, where probabilities can be assigned, from uncertainty where they cannot.

Arrow–Debreu analysis treats a good delivered at different times or in different states as a different contingent commodity. In a finite-state representation, a payoff $X_s$ can be valued as $\sum_s\pi_sX_s$ when state prices $\pi_s$ exist. This notation clarifies the organizing idea: a unit delivered in a bad state can have a different value from a unit delivered in a good state.

Completeness means the available claims span the relevant payoff space, not merely that the number of quoted assets is large. Sequential securities trading can implement allocations without a separate physical market for every possible future contingency, but this requires the appropriate spanning and information structure. The review presents the intuition rather than all existence, admissibility, and equilibrium conditions.

Its broad introductory language groups rationality, efficient markets, and arbitrage together as foundations. These are related but distinct assumptions. No-arbitrage pricing of a replicated claim does not require that every investor forms a correct forecast or that a particular CAPM holds. Conversely, utility maximization alone does not establish market completeness.

## Portfolio selection: covariance is the innovation

Markowitz's central distinction is between an asset's standalone variability and its contribution to portfolio risk. For weights $w$, expected returns $\mu$, and covariance $\Sigma$,

$
E[R_p]=w^\top\mu,\qquad \operatorname{Var}(R_p)=w^\top\Sigma w.
$

A collection of individually risky assets can form a relatively low-risk portfolio if their returns do not move together. Simply increasing the number of names does not guarantee diversification when their common exposures remain concentrated.

A standard reconstruction of the frontier minimizes $w^\top\Sigma w$ subject to $w^\top\mu\geq r^*$, full investment, and the chosen trading constraints. Sweeping $r^*$ generates efficient portfolios. The review emphasizes that maximum expected return and minimum variance are generally different objectives; a frontier expresses their trade-off rather than solving it without investor preferences.

Roy's independently developed safety-first approach asks how to control the probability of falling below a disaster threshold. The review describes its close connection to mean-variance analysis. That connection is not a general theorem that variance minimization solves every downside-probability problem for every return distribution. Distributional assumptions and the target matter.

Tobin adds a safe asset and separates the composition of the risky portfolio from the investor's allocation between safe and risky holdings. Under the relevant common-opportunity-set and mean-variance assumptions, different risk tolerances change the scale of exposure rather than the relative proportions inside the common risky fund. Borrowing constraints, differing forecasts, nontraded wealth, or additional intertemporal motives can alter that separation.

The original computational challenge was large: approximately two million covariance and return inputs for two thousand stocks. Sharpe's single-index structure reduces the burden. In an explanatory specification $R_i=a_i+b_iF+\varepsilon_i$, orthogonal residuals give covariance $b_ib_j\operatorname{Var}(F)$ between distinct names. That is a covariance restriction. It does not automatically establish that $F$ is a priced equilibrium factor or that the chosen index is the true market portfolio.

## Measuring risk before testing prices

Section 3.2 reviews King, Blume, infrequent-trading adjustments, and conditional volatility. King examines sixty-three NYSE stocks from 1927 to 1960 across tobacco, petroleum, metals, railroads, utilities, and retail. The purpose is to separate market and industry comovement, not to estimate a trading strategy's net alpha.

Blume compares betas across successive nonoverlapping periods. The review reports correlations around 0.5 for individual stocks, rising toward 0.99 when stocks are aggregated into portfolios. It also describes regression toward the mean. Those are historical findings summarized from the underlying study, not a universal promise of 0.99 predictive accuracy for an arbitrary portfolio.

Aggregation can reduce security-specific estimation noise. It does not make every extra-market common factor disappear. The source's suggestion that industry and other common risks rapidly diversify away should be qualified: they remain if portfolio weights retain systematic exposure to them. Distinct sectors can all be driven by another pervasive factor.

Infrequent trading creates a timing mismatch between observed prices and the market return. A stale security price may respond in a later observation interval, biasing a simple contemporaneous beta. Dimson and Scholes–Williams methods address this problem through adjusted lead/lag relationships and related estimation corrections. The review does not reproduce their full estimators, lag choices, or finite-sample implementation rules.

Engle's ARCH and Bollerslev's GARCH models distinguish time-varying conditional volatility from an unconditional distribution. Large moves clustering in time do not imply that the sign of the next return is predictable. A volatility forecast and an expected-return forecast serve different purposes. The review summarizes this innovation without estimating a new conditional-variance process.

## CAPM: equilibrium pricing of market covariance

The historical account traces the CAPM to Treynor, Sharpe, Lintner, and Mossin. Its core prediction is that expected excess return depends on covariance with the aggregate market, not total standalone variance. In its familiar risk-free form,

$
E[R_i]-R_f=\beta_{iM}(E[R_M]-R_f),\qquad
\beta_{iM}=\frac{\operatorname{Cov}(R_i,R_M)}{\operatorname{Var}(R_M)}.
$

This is an equilibrium restriction under assumptions about portfolio choice, opportunities, beliefs, and trading. It is stronger than the statistical statement that stock returns correlate with an index.

The review records uncertainty over Treynor's manuscript date: conventionally cited as 1961, although his personal communication suggests completion more probably in 1962. This is a useful example of distinguishing a conventional bibliographic label from established historical certainty.

Black's zero-beta version changes the intercept when risk-free borrowing is unavailable. Its explanatory form is $E[R_i]=E[R_Z]+\beta_{iM}(E[R_M]-E[R_Z])$, where $Z$ is an appropriate zero-beta portfolio. Replacing the risk-free rate with an arbitrary low-beta portfolio return would not reproduce the model: the portfolio and equilibrium conditions matter.

Other extensions introduce taxes, nontraded assets, international barriers, heterogeneous beliefs, and dynamic decisions. The point is not that all such complications are harmless. It is that one must identify which version's prediction is being tested instead of moving between specifications after seeing data.

Treynor–Black connects a passive benchmark with active security selection using expected abnormal returns and residual risk. It explains why the desired degree of diversification can depend on the opportunities perceived by an informed manager. The review does not give a complete active-portfolio estimator, confidence adjustment, or implementation after costs.

## CAPM testing: what the designs identify

The review's empirical discussion centers on Black–Jensen–Scholes, Fama–MacBeth, Gibbons, and Roll. Early tests ask whether the expected-return–beta relation is linear, whether its intercept and slope match the risk-free CAPM, and whether other risk or characteristics help explain returns.

A two-pass reconstruction first estimates market betas in time-series regressions, often using preformed portfolios to reduce estimation noise. A second pass relates returns to estimated betas across assets. Black–Jensen–Scholes use cross-sectional average returns; Fama–MacBeth run cross-sectional regressions repeatedly, then analyze the time series of coefficients.

In notation, a first pass might estimate $R_{i,t}-R_{f,t}=a_i+b_i(R_{M,t}-R_{f,t})+u_{i,t}$. A repeated second pass fits $R_{i,t}=\lambda_{0,t}+\lambda_{M,t}\widehat b_i+e_{i,t}$. Averaging $\widehat\lambda_{M,t}$ gives an estimated premium, with inference based on its time-series variation under the chosen assumptions. The review explains the logic but does not supply a complete portfolio formation calendar, rolling estimation length, instrument set, or modern covariance correction.

Estimated betas are generated regressors. Portfolio formation reduces but does not eliminate their errors-in-variables problem. Gibbons' simultaneous maximum-likelihood approach estimates parameters under return restrictions rather than treating a first-pass beta as observed without error. The survey says this approach still rejects the CAPM in the studies reviewed; it does not report new estimates or p-values.

Roll's critique is about the market proxy. The theoretical market includes all relevant wealth, potentially human capital, property, bonds, foreign holdings, and other assets. A domestic equity index is not automatically that portfolio. Tests using it jointly assess a pricing restriction and whether the proxy has the needed mean-variance efficiency.

This does not mean empirical work is meaningless. It means a rejection cannot be uniquely attributed to the abstract CAPM while the market portfolio remains unidentified. The review discusses broader proxies and correlation bounds as responses, while reporting continued difficulties. It also notes characteristic evidence involving size, earnings yield, and book-to-market. None supplies a complete causal explanation merely by appearing in a return regression.

## Intertemporal models and consumption risk

A single-period investor cares about terminal wealth. An intertemporal investor also cares about changes in future investment opportunities. Merton's ICAPM introduces hedging demand against adverse movements in state variables, in addition to the familiar mean-variance demand for current risky opportunities.

The review's interest-rate example compares an investor facing a constant 5% rate with one facing a future rate of either 2% or 10%. Even at the same present wealth, their future consumption opportunities differ. A security's payoff can therefore be valuable because it hedges a change in future opportunities, not only because of its covariance with current market wealth.

A compact explanatory relation is $E[R_i]-R_f=\beta_{iM}\lambda_M+\sum_k\beta_{ik}\lambda_k$. The state factors and their prices require an actual economic specification. The review's statement that the number of betas is one plus the number of state variables describes its ICAPM presentation; it is not a free license to append arbitrary correlated predictors and call them equilibrium state risks.

Breeden's consumption perspective focuses on payoffs when marginal utility of consumption is high. A general organizing equation is $1=E[m_{t+1}R_{i,t+1}]$ for gross returns, with $m$ a stochastic discount factor. In a standard consumption-utility representation, $m$ reflects discounted marginal-utility growth. This notation makes the mechanism explicit but is not a model estimated in the review.

A payoff delivered when consumption is low can command a high price because it is valuable in an adverse state. The relevant covariance is not simply a security's standalone volatility. Consumption-beta versions require their own aggregation and dynamic assumptions; the review does not establish that one observed consumption series prices every asset empirically.

Cox–Ingersoll–Ross adds production and endogenous equilibrium rather than treating all asset supplies and interest rates as given. The companion term-structure analysis links the yield curve to economic fundamentals. The review explains the conceptual advance but does not print a full production model, preference calibration, or bond-pricing implementation.

## APT: spanning systematic risks without the full CAPM

Ross's arbitrage pricing theory starts from a factor structure and restrictions excluding suitable arbitrage opportunities. If payoffs are exactly spanned by factors with no residual risk, two portfolios with the same factor exposures cannot have different prices or expected returns consistent with that spanning. A portfolio exploiting such a difference would offset systematic payoffs while retaining a pricing advantage.

With security-specific residuals, diversification can make a pricing relation approximate in a large asset market. A common notation is $E[R_i]\approx\lambda_0+b_i^\top\lambda$. The approximation and assumptions about residual risk are essential. A finite basket of risky stocks does not become a riskless arbitrage merely because its fitted factor exposure is near zero.

The source loosely describes assets with no specific risk as leveraged copies. With several factors, the precise idea is common spanning by a multidimensional factor space; individual assets need not all move in lockstep with one scalar portfolio.

Factor selection remains open. Roll and Ross's statistical factor analysis is reported to find four priced factors in its U.S. sample, while Chen–Roll–Ross uses economically motivated changes in production, yield spreads, and inflation. The latter study's reported lack of additional market-index or oil-price explanatory power is conditional on its tested specification, not a universal statement that equity markets or energy shocks are irrelevant.

Statistical factors can explain a covariance matrix well without a unique economic interpretation. Macroeconomic factors require careful measurement of innovations and expectations. The review provides no complete data construction or estimation protocol for reproducing those results. Shanken's critique and Dybvig–Ross's response concern whether approximate individual-security restrictions are testable without additional equilibrium assumptions.

## Derivative valuation: replication, not an expected-return forecast

Black–Scholes pricing is explained through a self-financing dynamic position in stock and a riskless asset that reproduces a European option payoff. Under the model's assumptions, equal terminal payoffs and no arbitrage imply equal initial values. The stock's physical expected return drops out of the option price because the hedge removes that risk locally; the option's actual expected return need not equal the risk-free rate.

For illustration of the argument, a one-step binomial stock starts at $S$ and ends at $uS$ or $dS$. A derivative pays $X_u$ or $X_d$. With risk-free gross growth $G$, no arbitrage requires $d<G<u$. The replicating stock holding is

$
\Delta=\frac{X_u-X_d}{S(u-d)},\qquad
B=\frac{X_d-\Delta dS}{G}.
$

The current claim value is $\Delta S+B$. Equivalently, define $q=(G-d)/(u-d)$ and value it as $[qX_u+(1-q)X_d]/G$. The probability $q$ is a pricing probability inferred from traded payoffs, not the investor's estimated probability of an up move. These formulas explicitly reconstruct the binomial mechanism described in Section 5, not a new result attributed to this historical review.

A multiperiod tree repeats backward induction. American exercise adds a comparison between immediate exercise and continuation at each eligible node. Convergence toward Black–Scholes requires an appropriately scaled tree and its underlying assumptions; not every arbitrary sequence of binomial parameters has that limit.

Harrison–Kreps generalizes martingale pricing under specified regularity and market assumptions. Discounted gain processes, with dividends handled consistently, are martingales under an appropriate pricing measure. This is not a claim that physical risky expected returns all equal the risk-free rate. Completeness or replication determines uniqueness; no arbitrage alone does not necessarily identify one price for every unspanned claim.

## Interest-rate and real-option extensions

Vasicek takes short-rate dynamics as primitives and derives bond-pricing restrictions. Ho–Lee starts from the current zero-coupon curve and models its evolution consistently with no arbitrage. Heath–Jarrow–Morton develops a broader continuous-time term-structure framework. The review's distinction is between endogenous economic determination of rates and arbitrage-consistent evolution conditional on observed prices; both are useful, but answer different questions.

Real options apply the value of flexibility to investment, operation, delay, and abandonment. A mine need not be opened whenever static NPV first turns positive if waiting has value and entry is costly or irreversible. Once operating, it need not close at the same threshold that justified opening. Separate positive and negative thresholds create a region of inaction.

The review highlights Brennan–Schwartz, McDonald–Siegel, and later investment-timing work. It does not provide all cash-flow processes, switching costs, boundary conditions, or numerical solution grids. Moreover, nontraded project risks may not be perfectly spanned, so unique financial replication cannot be assumed just because a project has option-like features.

## What the source supports and what it does not

This paper supports reconstructing the conceptual dependencies among utility, covariance risk, equilibrium, factor spanning, and contingent-claim replication. It supplies selected sample details and historical findings but no common empirical dataset, new numerical estimates, original robustness tests, or complete proof of each reviewed theorem.

To reproduce a specific test or pricing model, the original cited work is needed for assumptions, data timing, constraints, estimation windows, probability measure, and inference. The review's historical generalizations occasionally compress qualifications, so assertions such as complete diversification of common risks or equality of physical and pricing probabilities must be handled with care.

The central research lesson is to identify what makes a result work. Mean-variance efficiency follows from a portfolio objective and opportunity set; a risk premium follows from additional equilibrium or pricing restrictions; a replicated derivative price follows from trading and no-arbitrage conditions. Keeping those foundations distinct makes implementations clearer and prevents a successful model in one task from being treated as evidence that an unrelated model is correct.
