# Myopic Loss Aversion and the Equity Premium Puzzle

Shlomo Benartzi and Richard H. Thaler. *The Quarterly Journal of Economics* 110(1), February 1995, pp. 73–92. JSTOR identity 2118511. [Source PDF](<../../Finance/Myopic Loss Aversion and the Equity Premium Puzzle.pdf>). The supplied file contains a JSTOR cover followed by the complete 20-page article. PDF page 2 corresponds to journal page 73. All pages, footnotes and three figures were inspected; there is no separate appendix in this file.

## Why this matters

A long investment horizon does not necessarily produce a willingness to hold substantial equity risk. Someone saving for retirement in thirty years can still react to every quarterly statement as a separate gain or loss. If losses hurt more than equally sized gains please, frequent evaluation can make an attractive long-run gamble feel unattractive. The paper calls the combination of short evaluation intervals and loss aversion *myopic loss aversion*.

The contribution is a disciplined plausibility calculation for the equity premium puzzle. Instead of fitting an enormous coefficient of consumption risk aversion, the authors take prospect-theory parameters estimated elsewhere and ask how often an investor would have to evaluate returns to regard historical stocks and bonds as similarly attractive. The answer is approximately annually. A separate portfolio exercise then finds a broad range of mixed stock/bond allocations attractive at that evaluation interval.

This is a descriptive model of preferences over investment gains and losses. It is not a theorem that equities become objectively safe over long horizons, a recommendation to ignore liquidity constraints, or a direct estimate of a population's reporting frequency. Its usefulness is to connect the form and timing of performance evaluation with asset demand, including situations in which a beneficiary's long horizon coexists with an agent's short accountability horizon.

## The puzzle and what changes in the model

The introduction contrasts roughly 7% annual real stock returns since 1926 with less than 1% real Treasury-bill returns. It cites Mehra and Prescott's result that a conventional representative-agent consumption model would require relative risk aversion above 30 to reconcile the historical premium, much larger than commonly plausible values near one. Those historical numbers and the discussion of earlier models motivate the paper; the authors are not estimating a new consumption-based stochastic discount factor.

The crucial modeling change is the carrier of utility. Standard expected utility is defined over consumption or final wealth. Here, utility is attached to changes from a reference point, interpreted as investment returns since the last evaluation. The reference point therefore moves as accounts are evaluated. Loss aversion creates a kink: a negative change of a given magnitude receives a larger value penalty than the positive value of the matching gain.

Mental accounting specifies which outcomes are combined before applying that nonlinear function. Summing the utilities of separately observed annual returns generally differs from applying utility to the aggregate twenty-year result. The difference remains even if final wealth is identical. This ordering of aggregation and evaluation is the paper's central mechanism; it is not produced by an ordinary variance penalty alone.

Section II considers whether the historical premium is special to the post-1926 period and reviews alternative explanations. It cites longer histories and retirement-saving calculations rather than conducting a new international survivorship-adjusted study. Claims about the stability of historical equity returns and past forty-year comparisons are claims about the records discussed in this 1995 article. They do not establish that future equity returns dominate bonds in every comparable horizon or that later rare-disaster and habit models have been ruled out.

## An elementary demonstration of aggregation

The opening example uses a 50% chance to gain \$200 and a 50% chance to lose \$100. A piecewise-linear value function assigns value $x$ to gains and $2.5x$ to losses. A single play then has expected value in utility units

$
0.5(200)+0.5(2.5)(-100)=-25.
$

Two independent plays aggregated before evaluation have outcomes \$400 with probability 0.25, \$100 with probability 0.50 and −\$200 with probability 0.25. Their expected value under the same function is

$
0.25(400)+0.50(100)+0.25(2.5)(-200)=25.
$

The joint gamble is attractive even though each play evaluated separately is not. Nothing about the probabilities or dollar payoffs has improved; only the psychological accounting interval has changed. This example uses a loss multiplier of 2.5 for illustration. The empirical simulations later use the prospect-theory estimate 2.25 instead. Confusing the example's utility with the calibrated simulation would introduce a parameter error.

The discussion of Samuelson's theorem is also qualified. Expected-utility consistency rules out accepting repeated gambles if every single gamble would be rejected at every wealth level that can occur along the path. Merely observing rejection of one gamble at one current wealth level does not establish all those conditions. The authors use the example to motivate accounting and loss aversion rather than overturning the theorem under its assumptions.

## Cumulative prospect theory: exact specification

Section III, PDF pages 8–10, adopts the cumulative version of prospect theory. The value of an outcome $x$, measured relative to the current reference point, is

$
v(x)=\begin{cases}x^{\alpha},&x\geq0,\\-\lambda(-x)^{\beta},&x<0.\end{cases}
$

The parameter values are $\alpha=\beta=0.88$ and $\lambda=2.25$. The value function is concave for gains and convex for losses, with a steeper loss side. Because the powers are below one, the derivative at zero is not a finite slope; loss aversion should be understood through the relative gain/loss valuation rather than by trying to calculate two finite derivatives at exactly zero.

For a discrete prospect with outcomes $x_i$ and probabilities $p_i$, prospective utility is

$
V(G)=\sum_i\pi_i v(x_i).
$

Decision weights $\pi_i$ depend on cumulative probabilities and are not generally equal to the raw probabilities. The paper's Equation 4 uses

$
w_{\gamma}(p)=\frac{p^{\gamma}}{[p^{\gamma}+(1-p)^{\gamma}]^{1/\gamma}},
$

with $\gamma=0.61$ for gains and $\gamma=0.69$ for losses. This denominator and exponent were checked in the rendered source because OCR damages them. The transformation is applied separately on the gain and loss domains. It must not be applied independently to each interval probability and then normalized, which would be a different model.

One explicit implementation convention, stated here to remove coding ambiguity, sorts outcomes ascending, $x_1\leq\cdots\leq x_N$. For gains, use upper-tail differences:

$
\pi_i^+=w_+\left(\sum_{j=i}^{N}p_j\right)-w_+\left(\sum_{j=i+1}^{N}p_j\right),\quad x_i\geq0.
$

For losses, use lower-tail differences on the negative branch:

$
\pi_i^-=w_-\left(\sum_{j=1}^{i}p_j\right)-w_-\left(\sum_{j=1}^{i-1}p_j\right),\quad x_i<0.
$

These formulas express the cumulative gain/loss treatment behind the article's prose definition. In particular, rank losses by how bad they are and do not accidentally apply the favorable-outcome gain tail to losses in ascending order. Outcomes equal to zero contribute zero value. With nonlinear weighting, the decision weights on a mixed prospect need not sum to one as ordinary probabilities do; this does not license arbitrary renormalization.

## Evaluation period versus planning horizon

The evaluation period is the interval over which gains and losses are aggregated before utility is experienced. A person may have a thirty-year planning horizon but a three-month evaluation period. Under the paper's approximation, the long-horizon investor who repeatedly evaluates each year's return behaves much like an investor choosing a one-year investment for consumption next year.

That similarity relies on the assumption that changes, rather than the level of wealth, are the primary utility objects, and that past gains and losses do not strongly alter subsequent preferences. The authors explicitly note potential house-money effects as a qualification. The paper does not solve a fully dynamic consumption, labor-income and reference-point problem with all future states and feedback effects.

The contrast with Merton and Samuelson is narrow. With independent returns and constant relative risk aversion, certain standard portfolio problems have horizon-independent optimal risky shares. The authors do not dispute those results under their assumptions. They offer a different descriptive preference structure in which temporal aggregation changes perceived attractiveness. If returns are predictably mean reverting, horizon can matter even in other models, but the simulations here deliberately remove serial dependence.

## Data and simulation design

Section IV uses CRSP monthly historical returns on stocks, bonds and Treasury bills for 1926–1990. The bond comparison uses five-year bonds. The article does not supply security-level membership, an exact CRSP series code/version, the inflation series identifier, download vintage or a machine-readable data supplement. A replication therefore needs to document the chosen aggregate series and reconcile its moments before interpreting any small difference in a crossing horizon.

For each evaluation length $n$, starting at one month and increasing one month at a time, the authors generate 100,000 simulated $n$-month returns with replacement from the historical monthly data. Their footnote explicitly says this procedure removes serial correlation. The natural operational reconstruction is to sample historical monthly observations independently, then compound the sampled one-month gross returns within each path. It is not a bootstrap of contiguous historical $n$-month blocks if those blocks preserve the serial structure the authors say they remove.

Using $r_{a,m}$ for an arithmetic monthly asset return, a compounded path in this reconstruction is

$
X_{a,n}^{(b)}=\prod_{k=1}^{n}(1+r_{a,I_{b,k}})-1,\qquad b=1,\ldots,100000.
$

The exact compounding and random-number implementation are not printed as source code, so this formula makes an implementation choice explicit rather than claiming recovery of an undocumented original line of code. A sum of monthly arithmetic returns is not interchangeable with compounding over the longer horizons in Section V.

The simulated outcomes are ranked from best to worst and represented at twenty intervals of the cumulative distribution. The resulting discrete distribution is passed through the cumulative weighting and value functions. The authors also try 100 intervals and report substantially unchanged results. They do not specify the precise within-bin representative statistic, endpoint convention, random seed, number of independent simulation repetitions or Monte Carlo confidence intervals. Those omissions limit exact numerical reproduction, particularly around a relatively flat allocation optimum.

The comparisons are run four ways: stocks against five-year bonds and against bills, each using nominal and real returns. The authors prefer the nominal stock/bond comparison descriptively because long-term investors may see bonds as the closer substitute and typically receive nominal performance reports. In real terms, bills can have positive average returns but enough losses to produce negative prospective utility across the tested evaluation periods. That is a framing result under these preferences, not a claim that Treasury bills have negative expected nominal payoffs.

For mixed portfolios, preserve the historical contemporaneous relationship between stock and bond returns when resampling. Independently drawing stock months and bond months would destroy their cross-asset covariance and change the prospective utility of a blend. The source is much more explicit about removing time dependence than about the exact cross-asset bootstrap code, so contemporaneous vector resampling is a transparent replication convention that should be disclosed and checked rather than silently attributed to unpublished code.

## Inverting the model to obtain an evaluation interval

The first exercise compares prospective utility for all-stock and all-bond portfolios as a function of $n$. The indifference point solves $V_S(n)=V_B(n)$. This is an inversion of a preference model conditional on historical returns and externally estimated parameters. It is not a likelihood estimate from observed investor choices.

Figure I, PDF page 13, reports a crossing at about thirteen months for nominal stock/bond returns. For real returns the crossing is between ten and eleven months. Comparisons against bills cross approximately one month earlier in nominal and real terms. These should be retained as approximate graphical results, not transformed into exact estimated parameters such as 13.000 months with an implied standard error.

The authors argue that an interval around one year is plausible because annual reports, tax filing and institutional reporting are salient. A single investor may evaluate casually every quarter and seriously every year; the model compresses that into one interval. The paper does not directly observe that investor's mental accounts, and a reporting calendar is not proof that only one annual utility realization matters.

The exercise has a useful identification limitation. Holding $\lambda$ fixed identifies a crossing interval within the model, but different loss aversion, return distributions, reference points or framing can also change it. The numerical crossing alone cannot distinguish a one-year evaluator from all alternative preference specifications. Taking laboratory parameters as given imposes discipline but does not eliminate transportability questions between laboratory gambles and investment decisions.

## Robustness: which preference ingredient does the work?

The principal robustness message is that loss aversion matters more than the particular cumulative weighting function. Replacing decision weights with actual probabilities gives an indifference interval around ten months. Using actual probabilities and a piecewise-linear value function with loss multiplier 2.25 yields about eight months. Under that simplified linear-probability model, a twelve-month interval can instead be obtained with loss multiplier 2.77.

The paper's robustness paragraph describes its original weighted comparison as eleven to twelve months, while the earlier preferred nominal stock/bond paragraph gives about thirteen months and the real comparison ten to eleven. These are approximate results across closely related comparisons. A faithful note should not conceal that wording difference by claiming one exact baseline crossing applies to every specification.

These tests do not prove that probability weighting and curvature never matter. They show that the paper's main annual-scale plausibility result survives removing them in the examined variants. The loss-aversion coefficient and evaluation frequency are partial substitutes, which reinforces why an evaluation interval inferred from returns should not be treated as independently measured behavior.

## Portfolio choice rather than an all-or-nothing comparison

The second exercise fixes a one-year evaluation period and considers stock weights from 0% through 100% in ten-percentage-point increments, with the remainder in bonds. Each portfolio's prospective utility is computed using nominal returns; the authors report qualitatively similar real-return results. Figure II on PDF page 14 shows a broad plateau, with approximately 30%–55% equities producing very similar prospective values.

The plateau is more informative than a claim that the optimal portfolio is exactly 50/50. The stated tested grid has 10% spacing; the curve and the quoted 55% endpoint should not be taken as evidence that an optimizer estimated a precise 55% boundary. Small changes in discretization, returns or simulation draws could change the maximizer within a nearly flat region while leaving the economic conclusion intact.

The article compares the range to then-observed institutional allocations of roughly 53% stocks/47% bonds and common 50/50 contribution choices in TIAA–CREF. Those observations provide a plausibility check, not an out-of-sample prediction fitted to a separate dataset. Contributions and existing wealth weights also differ: equal ongoing contributions need not maintain equal holdings after unequal asset returns. The authors note this distinction rather than treating an unchanged contribution split as coherent continuous rebalancing.

The source does not fully specify within-evaluation-period rebalancing for the simulated blends. A transparent reproduction should declare whether a starting stock/bond mix is bought and held for the evaluation period or rebalanced monthly. These policies have different compounded distributions. Recovering the broad plateau may be feasible under both; exact figure matching requires resolving the original convention rather than selecting whichever version produces a desired answer.

## Required premium as a function of evaluation length

Section V reverses the calculation again: how large a stock premium is needed for indifference if evaluation becomes less frequent? It uses real stock returns and real five-year bond returns. The reported annual premiums are:

| Evaluation interval | Model-implied annual equity premium |
|---|---:|
| One year | 6.5% |
| Two years | 4.65% |
| Five years | 3.0% |
| Ten years | 2.0% |
| Twenty years | 1.4% |

Figure III, PDF page 15, shows the declining schedule. These are counterfactual premiums implied by the preference calculation, not realized returns from five investment strategies. The manuscript does not print a full algorithm specifying exactly how the stock return distribution is shifted while solving for each premium. A replication must state whether it shifts monthly arithmetic returns, gross-return growth rates or log means; these are not mathematically identical operations.

The authors describe the difference between 6.5% and 1.4%, or 5.1 percentage points annually, as a psychological cost of annual evaluation for someone with a twenty-year horizon. That is an interpretation of willingness to bear risk in the model. It is not a guaranteed extra 5.1% attainable by checking an account less often, a measured transaction cost, or an implementable arbitrage with no interim losses. An investor's liabilities, liquidity and future information needs do not disappear when evaluation frequency changes.

## Institutional interpretation

Section VI asks whether a model of individual preferences can be relevant when pensions and endowments own large amounts of equity. For defined-benefit pensions, the corporate sponsor bears the residual funding consequences: poor returns can require higher future contributions. The fund may have a long life, but its treasurer, CFO or manager faces nearer-term reporting and career accountability. Agency incentives can therefore create short effective evaluation horizons even without assigning a literal household value function to the institution itself.

The paper discusses roughly 60/40 stock/fixed-income allocations as historical institutional practice. It does not optimize a pension's liability-relative portfolio, model sponsor distress jointly with asset returns, or establish that a higher equity share is appropriate under current funding rules. Its institutional mechanism is that accountability can make short-term losses matter despite long ultimate horizons.

Endowments add a real cash-flow channel. Spending is often a fixed percentage of a moving average of endowment values, with the averaging window commonly five years or less in the source's description. A large fall can therefore reduce programs and operating expenditure for several years. That cost is not purely psychological. The paper also highlights an agency problem when no current decision-maker directly represents beneficiaries far in the future.

This distinction limits the simple proposal to evaluate less often. If interim losses cause actual service cuts or funding needs, removing a reporting date does not remove their economic cost. A fuller model should include the spending rule, buffer assets and the institution's intertemporal objective. The article suggests that spending rules might be improved but does not derive an optimal replacement.

## An analytic check on the evaluation-frequency mechanism

An approximation makes the aggregation effect transparent without pretending to reproduce the historical simulation. Consider a piecewise-linear value function with loss multiplier $\lambda>1$ and ordinary probability weights. For an aggregated return $X_h$ over $h$ periods,

$
E[v(X_h)]=E[X_h]-(\lambda-1)E[(-X_h)^+].
$

This identity follows by writing the loss-side value as the ordinary payoff minus an additional penalty whenever the outcome is negative. Now suppose, solely for this analytic check, that additive returns are independent normal increments with per-period mean $\mu>0$ and standard deviation $s$. Then $X_h$ has mean $\mu h$ and standard deviation $s\sqrt h$. With $a_h=\mu\sqrt h/s$ and standard-normal density $\phi$ and CDF $\Phi$,

$
E[(-X_h)^+]=s\sqrt h\,\phi(a_h)-\mu h\,\Phi(-a_h).
$

Consequently,

$
E[v(X_h)]=\mu h-(\lambda-1)\left[s\sqrt h\,\phi(a_h)-\mu h\,\Phi(-a_h)\right].
$

At short intervals, the potential loss term can outweigh the positive mean. At longer intervals, the positive mean grows linearly while dispersion grows with the square root, and the probability of a negative aggregate outcome declines. Applying the loss penalty once to the aggregate can therefore produce a different preference from repeatedly applying it to individual increments. The calculation isolates temporal aggregation; it does not require a forecastable return reversal.

This is not the authors' numerical model: they compound empirical returns, use the curved value function and cumulative decision weights, and retain the historical cross-asset distribution. The normal additive approximation is a diagnostic for signs and limiting behavior. If a piecewise-linear implementation penalizes losses with the wrong sign or becomes less attractive simply because a positive-mean independent gamble is aggregated over a modestly longer interval, this identity helps locate the coding error.

The check does not prove that the probability of a terminal equity loss is the only relevant measure of risk. Terminal loss magnitude, interim consumption, insolvency, labor income and information arrival can all matter outside this simplified preference experiment. Nor does declining loss probability justify mechanically increasing leverage: scaling and borrowing constraints can change both outcomes and reference points. The original paper's contribution concerns how the same return process is evaluated, not an elimination of its economic risks.

## Replication checklist and interpretation limits

A useful reproduction stores the input series, monthly date alignment, inflation conversion, bootstrap indices, seed, horizon grid, compounding rule, mixed-portfolio rebalancing convention and quantile-bin construction. Use common simulated paths across nearby horizons or portfolio weights to reduce avoidable comparison noise, labeling that as an implementation improvement rather than an author-reported parameter. Verify the prospect-value routine first on simple all-gain, all-loss and mixed prospects, where wrong-tail weighting errors are easy to expose.

Report both the twenty-bin baseline and the hundred-bin sensitivity, the four nominal/real and bond/bill comparisons, and the linear-probability/piecewise-linear variants. Add Monte Carlo uncertainty separately from historical sampling uncertainty: 100,000 simulated paths can reduce numerical noise without proving that the 1926–1990 return distribution is the true future distribution. A block bootstrap or international sample would test additional risks but would change the original independence assumption and must be labeled an extension.

The paper establishes that conventional prospect-theory loss aversion plus approximately annual evaluation can reconcile historical stock/bond attractiveness without an extreme conventional consumption-risk coefficient. It does not establish a unique explanation of the equity premium, estimate a universal reporting interval, or show that longer holding automatically eliminates risk. The central reusable idea is that the observation and aggregation rule is part of the preference model. Leaving that rule implicit can change portfolio demand as much as changing a numerical risk-aversion parameter.
