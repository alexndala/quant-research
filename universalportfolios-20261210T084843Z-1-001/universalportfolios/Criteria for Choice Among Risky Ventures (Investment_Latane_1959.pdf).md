# Criteria for Choice Among Risky Ventures

Henry Allen Latané, *Journal of Political Economy* 67(2), April 1959, pp. 144–155. [Source PDF](<../../Finance/Investment_Latane_1959.pdf>). The PDF has a JSTOR cover followed by the complete twelve-page article. Page references below use printed pagination. This is a theoretical decision-criterion paper, without an estimated investment strategy or historical performance experiment.

## Why this matters

Latané supplies a specific answer to a question that mean–variance efficiency leaves open: which efficient portfolio should a person choose when wealth is repeatedly reinvested? His answer is to maximize the probability-weighted geometric mean of gross returns. The justification is long-run relative wealth, rather than an assertion that every investor possesses logarithmic utility. With suitable repeated-trial assumptions, the portfolio with the higher expected log return eventually beats any fixed competitor with a lower expected log return with probability approaching one.

That conclusion concerns a chosen objective and a limiting experiment. It does not establish that growth maximization is appropriate for every liability, finite investment horizon, or investor. Latané explicitly excludes one-off life-changing decisions and recognizes that an urgent cash threshold can justify behavior that would perform poorly under repetition. This distinction is the principal practical contribution: select the economic objective before selecting the optimization criterion.

The note gives a mathematically explicit reconstruction of his argument. Some qualifications, particularly the distinction between convergence of annualized wealth and convergence of wealth itself, are necessary to use the result correctly. Equations introduced to make the method executable are identified as reconstructions, not empirical findings from the paper.

## Contribution and intellectual position

The opening separates three elements of decision-making. A goal specifies the ultimate desired outcome, such as terminal wealth. A subgoal supplies a criterion that can actually be selected before uncertainty resolves. A payout matrix then makes the choice operational. Terminal wealth alone cannot tell an investor which strategy to choose ex ante when different states favor different portfolios. Maximizing expected utility is one possible subgoal; Latané proposes a different one for repeated cumulative decisions.

His proposed subgoal, denoted $P'$ in the article, is to choose a strategy with the greatest long-run probability of attaining at least as much wealth as a significantly different competing strategy. The geometric-mean criterion implements this subgoal under the repeated proportional-return experiment. It makes a recommendation among portfolios without requiring the analyst to elicit a separate coefficient trading variance against expected return.

This is not presented as the invention of logarithmic gambling optimization. Footnote 6 on p. 147 acknowledges Kelly’s 1956 information-rate paper and Bellman and Kalaba’s 1957 work. Latané says he was unaware of those results when presenting his own approach at a February 1956 Cowles seminar. The distinctive exposition is the connection between a repeated wealth objective, a probability-of-relative-success subgoal, and portfolio selection. It also explains why Bernoulli’s logarithmic calculations can be useful without treating his proposed utility shape as a universal psychological law.

## The payout matrix and what must be specified

Table 1, p. 146, describes a finite collection of portfolios $i=1,\ldots,m$ and relevant future states $j=1,\ldots,k$. Let $p_j$ be the subjective probability of state $j$, with $p_j\geq0$ and $\sum_jp_j=1$. Let $a_{ij}$ be the gross payoff per unit of beginning-period wealth from portfolio $i$ in state $j$. Gross payoff includes return of principal. A value of $1.04$ therefore means a 4% simple return; it is not a return of 104% in the usual net-return convention.

The source permits nonnegative gross payoffs, but the finite-log version of the argument requires $a_{ij}>0$ whenever $p_j>0$. A strategy with a positive probability of total loss has expected log payoff $-\infty$. Zero-probability states can be removed from the sum. This treatment is essential when implementing the criterion: replacing a zero gross return with an arbitrary small positive number changes the problem and can change the selected portfolio.

The paper largely takes the matrix as given. It emphasizes that deciding which states to include and estimating their probabilities and payoffs is often the hardest practical task, and does not offer an estimation solution. Subjective uncertainty about an underlying probability can be integrated into predictive state probabilities for a single decision. That observation does not mean uncertainty about a persistent unknown parameter becomes independent from year to year; updating or dependence requires an additional model.

For a stationary matrix repeatedly faced by the investor, define the expected logarithmic growth and geometric mean as

$
g_i=\sum_{j=1}^k p_j\log a_{ij},\qquad G_i=\exp(g_i)=\prod_{j=1}^k a_{ij}^{p_j}.
$

Maximizing $G_i$ and maximizing $g_i$ produce the same ranking because the exponential is increasing. Computing $g_i$ is numerically preferable to multiplying many powers. The mathematical criterion concerns the full joint payoff distribution, not just each security’s separate mean and volatility. Portfolio gross payoffs must first be constructed state by state.

## Reinvestment and the exact long-run claim

Suppose $J_t$ is the realized state in period $t$, and the same portfolio proportions are restored before each period. Starting with wealth $W_0>0$, wealth under strategy $i$ is

$
W_{i,n}=W_0\prod_{t=1}^n a_{iJ_t}.
$

For independent and identically distributed states with probabilities $p_j$, the law of large numbers gives

$
\frac{1}{n}\log\frac{W_{i,n}}{W_0}=\frac{1}{n}\sum_{t=1}^n\log a_{iJ_t}\longrightarrow g_i.
$

Consequently the annualized gross wealth factor, $(W_{i,n}/W_0)^{1/n}$, converges to $G_i$. Latané’s p. 147 discussion moves between terminal wealth, the $n$th power of $G_i$, and an expression normalized by $n$. The safe interpretation is the normalized-log or annualized-growth result above. The law of large numbers does not generally imply that the absolute difference $W_{i,n}-W_0G_i^n$ tends to zero, or that $W_{i,n}/(W_0G_i^n)$ tends to one. Fluctuations in accumulated log wealth can remain economically large even while growth per period converges.

For a fixed competing strategy $h$, use both strategies on the same sequence of realized states. If $g_i>g_h$, then

$
\frac{1}{n}\log\frac{W_{i,n}}{W_{h,n}}\longrightarrow g_i-g_h>0,
$

so $\Pr(W_{i,n}>W_{h,n})\to1$. This is the central relative-performance statement. For a finite menu, if the maximizer has strictly greater growth than every other strategy, the probability that it beats all the alternatives also tends to one: apply a union bound to the finitely many failure probabilities. The result does not require asset returns to be independent of one another within a period. Their co-movement is already represented in the state payoff matrix.

The article does not develop conditions for uniform dominance over an infinite strategy class or a class that changes with the horizon. A competitor with exactly the same expected log growth is outside the strict comparison. Nor is the growth maximizer guaranteed to maximize the probability of winning at each finite horizon. Those are different optimization problems. More general stationary ergodic log returns can support related growth arguments, but that extension is not proved in this paper.

## What rebalancing means here

Footnote 4, p. 146, is operationally important. Choosing the same percentage portfolio each year differs from choosing an initial buy-and-hold portfolio and never trading again. An investor who repeatedly wants 40% bonds and 60% stocks must trade when relative prices move, even if beliefs remain unchanged. The repeated payoff matrix therefore naturally describes a constant-proportion strategy, with the associated restoration trades assumed feasible.

The model contains no bid–ask spread, market impact, taxes, position indivisibility, or trading limit. A backtest that applies the theorem to frictionless rebalancing but reports implementable growth without deducting trading costs would add an unsupported claim. If costs are modeled, they must enter the wealth transition before taking logs. Because turnover depends on the previous realized holdings, a cost-inclusive model may require a state larger than the article’s simple repeated matrix.

Footnote 5 permits withdrawals that are a fixed proportion of wealth and common to all strategies. Such withdrawals multiply every wealth path by the same sequence of factors and therefore leave relative rankings unchanged. Fixed dollar withdrawals, consumption floors, or strategy-dependent fees need not preserve the result. They change the wealth dynamics and may introduce bankruptcy even where a frictionless portfolio has positive gross returns in every modeled state.

## Reconstructing the lottery examples

Pages 148–150 revisit Bernoulli’s lottery ticket. The ticket pays 20,000 ducats or zero, each with probability one-half; a sale price of 9,000 is available. Table 2 compares monetary gains and losses. Expected ticket payoff is 10,000, so a pure expected-money calculation recommends keeping the ticket rather than selling for 9,000, and buying it when offered at that price.

Table 3 instead expresses outcomes relative to the holder’s total wealth. The poor ticket holder has 1,000 ducats besides the ticket. Using the available sale value, beginning economic wealth is 10,000. Holding the ticket gives gross outcomes $2.1$ and $0.1$, while selling gives $1$ in both states. Thus

$
A_{\mathrm{hold}}=\tfrac12(2.1+0.1)=1.1,\qquad G_{\mathrm{hold}}=\sqrt{2.1\cdot0.1}=\sqrt{0.21}\approx0.4583.
$

Selling has arithmetic and geometric means of one. Expected money favors holding, but growth favors selling. The latter avoids repeatedly exposing nine-tenths of wealth to a severe loss under equivalent proportional opportunities.

The rich prospective buyer starts with 100,000 ducats. Paying 9,000 for the ticket gives final wealth of 111,000 or 91,000. Gross outcomes are $1.11$ and $0.91$, so their arithmetic mean is $1.01$ and geometric mean is

$
G_{\mathrm{buy}}=\sqrt{1.11\cdot0.91}=\sqrt{1.0101}\approx1.00504.
$

Not buying produces one. Buying therefore improves expected log growth for the rich investor while keeping the ticket harms it for the poor holder. This is not an inconsistency: the gamble consumes different fractions of each person’s economic wealth. Table 3 rounds the poor holder’s geometric mean to 0.46 and the rich buyer’s to 1.005.

The long-run interpretation requires repeated opportunities with comparable proportional exposures, rather than literally assuming the poor man repeatedly finds the same ticket. Latané is explicit about that economic interpretation. It remains a substantive modeling assumption; the existence of one favorable lottery does not prove that future opportunities will recreate its proportional payoff matrix.

The article also contrasts a single large ticket with 10,000 independent tickets, each paying two ducats or zero. The total expected payout is again 10,000, but concentration risk is much smaller. For clarity, a reconstruction gives total-payout standard deviation of 100 ducats: each ticket has variance one and independent variances add. That numerical standard deviation is an explanatory calculation, not an estimate reported by Latané. It illustrates why expected-money and growth recommendations can become close for small, diversified individual risks.

## Solving the cash–risky-asset example

Pages 154–155 describe a device with equally likely gross payoffs $R-s$ and $R+s$, together with cash paying one. If a fraction $f$ of wealth is invested in the device and $1-f$ is held in cash, the two portfolio gross returns are $1+f(R-1-s)$ and $1+f(R-1+s)$. The following algebra makes the example executable; the source describes the opportunity set without presenting this closed-form optimizer.

Set $\mu=R-1$. On the no-borrowing domain $0\leq f\leq1$, with strictly positive state wealth, expected log growth is

$
g(f)=\tfrac12\log[1+f(\mu-s)]+\tfrac12\log[1+f(\mu+s)].
$

The geometric mean satisfies $G(f)^2=1+2\mu f+(\mu^2-s^2)f^2$. In the source’s interesting case $R>1$ and $R-s<1$, we have $0<\mu<s$. The squared geometric mean is a concave quadratic, with unconstrained maximizer

$
f_0=\frac{\mu}{s^2-\mu^2}.
$

Choose the feasible boundary or $f_0$ as appropriate, enforcing positivity of both gross returns. The lower-state solvency condition is $f<1/(s-\mu)$ when $s>\mu$. If this bound lies inside the nominal interval, points at or beyond it are inadmissible for finite-log optimization. A positive-weight zero-payoff boundary gives negative infinite log growth, not a finite candidate optimum.

This example shows what the geometric criterion adds to mean–variance efficiency. As $f$ increases, expected gross return is $1+f\mu$ and standard deviation is $fs$. All such combinations can be efficient in the source’s simple cash–risky setting, but efficiency alone does not select $f$. The growth objective selects a particular exposure by considering the compounding effect of the bad state. The formula above should not be extrapolated to arbitrary distributions with the same $\mu$ and $s$; the two-state equal-probability specification is doing real work.

## From a payoff matrix to a reproducible portfolio calculation

For multiple assets, let $r_{aj}$ denote asset $a$’s gross payoff in state $j$, and let weights $w_a$ sum to one. In the simplest long-only reconstruction, $w_a\geq0$ and portfolio gross payoff is $a_j(w)=\sum_aw_ar_{aj}$. Solve

$
\max_{w\geq0,\;\mathbf1'w=1}\sum_jp_j\log a_j(w),\qquad a_j(w)>0\ \text{for every }j\text{ with }p_j>0.
$

The objective is concave because log is concave and each state payoff is affine. Its gradient is $\sum_jp_jr_{aj}/a_j(w)$ in coordinate $a$, and its Hessian is $-\sum_jp_jr_jr_j'/a_j(w)^2$. A feasible concave optimizer is consequently global, though strict uniqueness needs enough variation in state payoffs to distinguish different feasible weight vectors. These optimization details are a reconstruction of the criterion, rather than an algorithm published in the article.

A replication should preserve the state probabilities exactly, check that they sum to one, enforce any economically intended leverage and shorting restrictions, and verify state-by-state solvency. Optimize expected logs directly. Report both arithmetic expected return and expected log growth because they answer different questions. If simulation is used to illustrate the theorem, compare strategies on common realized state sequences, restore the specified weights at each decision date, and report the distribution of relative terminal wealth across paths and horizons. A sample-average log-growth estimate and the probability of beating a comparator should not be labeled interchangeable statistics.

The source does not specify numerical portfolio constraints for a security universe, an estimator for $p_j$, a return dataset, a training window, a rebalancing calendar beyond the illustrative annual language, simulation counts, random seeds, or an out-of-sample validation design. No empirical replication can be uniquely recovered from this article because none is reported. Those missing inputs should be chosen and documented by a new experiment, not silently attributed to Latané.

## Utility, risk, and limits of the recommendation

The geometric criterion gives the same ranking as expected logarithmic utility of wealth in the repeated proportional setting. Latané stresses that identical mathematics can have different justifications. Bernoulli motivates logarithmic utility through diminishing marginal satisfaction, while the growth argument motivates it through a chosen long-run relative-wealth objective. Neither argument demonstrates that every person ought to accept the same terminal-wealth risk.

The paper’s discussion of mean and variance is qualitative. Its concluding suggestion that $G$ depends on mean and variance must not be read as saying those two moments determine expected log return for every distribution. Higher moments and proximity to zero gross wealth matter. An explanatory small-return expansion is $\mathbb E\log(1+r)\approx\mathbb E r-\tfrac12\mathbb E r^2$ when returns are sufficiently small and the omitted terms are controlled. This is an approximation, not an exact mean–variance representation of the source’s general criterion.

Finally, the closing claim that correct probability beliefs and maximizing $G$ eliminate the chance of ruin needs a narrow interpretation. With a safe alternative and positive attainable growth wealth transitions, a log optimizer avoids a modeled positive-probability immediate total-loss exposure. This does not guarantee a drawdown floor, avoid margin liquidation, rule out losses outside the modeled support, or keep an account above every positive operational threshold. A long-run growth theorem is compatible with a difficult finite-horizon experience. The practical takeaway is to use the criterion when repeated compounding is the intended objective, then model the actual solvency constraints and estimation uncertainty that the 1959 payout matrix leaves unspecified.
