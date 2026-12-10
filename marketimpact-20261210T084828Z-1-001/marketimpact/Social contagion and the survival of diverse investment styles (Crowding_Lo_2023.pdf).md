# Social contagion and the survival of diverse investment styles

David Hirshleifer, Andrew W. Lo and Ruixun Zhang, *Journal of Economic Dynamics and Control* 154, 104711, 2023. [Source PDF](<../../Finance/Crowding_Lo_2023.pdf>)

## Why this matters

A fund’s return distribution may influence which ideas spread as well as which investors accumulate wealth. These mechanisms can give different predictions about persistence, crowding and price pressure. The paper models idea transmission by making realized performance influence the number of future adopters of an investment philosophy. A high average return encourages transmission, while a large performance shortfall can suppress a philosophy’s representation across many later generations. Under basic assumptions, competition selects a philosophy that maximizes expected log growth of its following. That philosophy can use each of two investment styles with positive probability, even if it eventually dominates the population of philosophies.

This distinction gives a concrete comparison for studying fund adoption or attrition. Compare positive gross style payoffs as a joint distribution and observe whether a currently uncommon style can grow against the common one. Extend the experiment by making style demand affect prices, and by allowing conformity or novelty to alter transmission. The paper derives equilibrium and comparative-statics results and illustrates transitions with simulations. Its estimates of convergence time and price excursions describe specific simulated paths. Appendix E outlines empirical tests and does not estimate the model from actual holdings, fund flows or social records. [Source PDF, pp. 1–6, 13–21, 27–28](<../../Finance/Crowding_Lo_2023.pdf>)

## The population growth criterion

Two styles $a,b$ have strictly positive gross returns $X_{at},X_{bt}$. The pair is IID over generations in the baseline, with within-generation dependence allowed. Put a finite second-moment condition on the returns and on log mixed gross returns. A philosophy is $f\in[0,1]$. Each adherent independently chooses style $a$ with probability $f$ and $b$ with probability $1-f$, conditional on the environmental state. Agents using a given style in one generation experience the same style outcome. The style return is the replication multiplier of the parent philosophy, which passes on $f$ unchanged. A generation stands for a duration over which ideas spread. The large-population recursion can be normalized each period to describe shares in a fixed population of long-lived investors.

For sufficiently many adherents of each type, the fraction choosing $a$ equals $f$ in the large-population limit. Define $L_t(f)=fX_{at}+(1-f)X_{bt}$. The unnormalized type count follows $n_t(f)=n_{t-1}(f)L_t(f)$. Conditional diversification across the decisions of individuals produces that arithmetic mix of returns before the log. A useful implementation check is to compare each type’s realized growth rate from the recursion to the sample average of $\log L_t(f)$. Its almost-sure limiting rate is

$
g(f)=E\log\big[fX_a+(1-f)X_b\big].
$

Under a common environment and for initially present competing types, the type with larger $g$ eventually outgrows a type with smaller $g$. The limiting difference in log count per generation is $g(f)-g(h)$ for types $f$ and $h$. Spread across the two styles can act as an evolutionary hedge because small multipliers depress multiplicative growth substantially. The same formula is familiar from log-optimal allocation, but here it arises from transmission and population arithmetic with no utility maximization by the individual decision-makers. Finite populations can lose a type absent mutation, and a discrete grid can only select among types it includes.

For the exact baseline, maximize $g$ on the unit interval. With positive support and appropriate integrability for the derivatives,

$
g'(f)=E\frac{X_a-X_b}{fX_a+(1-f)X_b},
\qquad
g''(f)=-E\frac{(X_a-X_b)^2}{[fX_a+(1-f)X_b]^2}.
$

Evaluate $g'(0)=E[X_a/X_b]-1$ and $g'(1)=1-E[X_b/X_a]$. Choose the pure-$b$ corner if the former is nonpositive and pure-$a$ if the latter is nonnegative, resolving equalities explicitly. If $g'(0)>0>g'(1)$, solve the unique interior zero by bisection. For $X_a=X_b$ almost surely the objective is flat. Very small denominators can undermine numerical stability and endpoint moment estimates, so log integrability alone is insufficient assurance about sample ratio behavior. A bounded positive-support benchmark can check both expectation calculation and root finding. In simulation, pass the same draw of $(X_a,X_b)$ to every philosophy in a generation.

Appendix C extends the type to a probability vector $p$ on $m$ styles. Maximize $E\log(p^\top X)$ on the simplex. For $p^\ast$, the gradient component $E[X_j/(p^{\ast\top}X)]$ equals one for included styles and is at most one for excluded styles. The value one follows by weighting all gradient components by $p^\ast$. The appendix uses strict inequalities to describe regular omitted-style cases. Equality at a boundary needs a separate check. A simplex optimizer with these gradient residuals provides a direct extension even when analytic mixed-style comparative statics are difficult. [Source PDF, pp. 4–6, 24–26, 28, 33–34](<../../Finance/Crowding_Lo_2023.pdf>)

## Factor returns and parameter sensitivity

For the analytic examples, use $X_i=\mu_i+\beta_i r+\epsilon_i$, with $\beta_i>0$ and mutually independent, bounded, zero-mean $r,\epsilon_a,\epsilon_b$. Select supports that guarantee positive gross returns. Here $\mu_i$ is the mean gross return. The paper calls $\mu_i/\beta_i$ scaled alpha. It corresponds to $(E[R_i]-R_f)/\beta_i+(1+R_f)/\beta_i$ in terms of net return $R_i$ and fixed net risk-free return $R_f$. A regression alpha or an excess-return-to-beta ratio would materially change the predicted ordering, particularly at low beta.

Set $A_i=\mu_i/\beta_i$, $v_r=\operatorname{Var}(r)$ and $v_i=\operatorname{Var}(\epsilon_i)$. A second-order expansion of the invasion ratio near zero shocks is

$
E[X_b/X_a]\approx
\frac{\mu_b}{\mu_a}
+
\frac{\beta_a^2\beta_b}{\mu_a^3}(A_b-A_a)v_r
+
\frac{\mu_b}{\mu_a^3}v_a .
$

Interchange $a,b$ for the other ratio. The first-order terms integrate to zero under mean-zero shocks and the cross terms do so under independence. At the $a$ corner, higher $\mu_a$ or lower $\mu_b$ lowers the exact invasion ratio. To second order, higher $\beta_b$ favors the $a$ corner; increasing its own $\beta_a$ helps only when $A_a/A_b>2$. Greater common variance favors the $a$ corner if $A_a>A_b$. Higher $v_a$ opposes the corner. Under independence the numerator is linear in the opponent residual, so $v_b$ drops out of this corner comparison. An opponent’s variance still matters when assessing the other corner or an interior mix.

For an interior mix, let $\mu_f=f\mu_a+(1-f)\mu_b$ and $\beta_f=f\beta_a+(1-f)\beta_b$. Up to second order, the first-order condition multiplied by $\mu_f^3$ becomes

$
0=(\mu_a-\mu_b)\mu_f^2+
\beta_a\beta_b\beta_f(A_a-A_b)v_r+
(1-f)\mu_a v_b-f\mu_b v_a .
$

At an interior optimum, higher $\mu_a$ raises $f^\ast$ and higher $\mu_b$ lowers it exactly. With the second-order approximation, higher own residual variance reduces $f^\ast$, higher rival residual variance raises it, and more common variance favors the larger scaled alpha. The threshold for own beta to favor style $a$ rises from two at the corner to $2+(1-f^\ast)\beta_b/(f^\ast\beta_a)$ for the ratio $A_a/A_b$. Figure 1 plots this boundary and its counterpart for style $b$ for $\beta_a/\beta_b$ of 0.5, 1 and 2. The slope effect of beta changes depending on the current mix and its meaning relative to gross return. Direct estimation of the relative payoff ratios provides a check on these thresholds, particularly when shock tails or small gross returns make the truncated expansion inaccurate.

Appendix A supplies a simple benchmark. If $\mu_a=\mu_b$, $\beta_a>\beta_b$ and $v_a>v_b$, write $\Delta_\beta=\beta_a-\beta_b$. The second-order solution is

$
f^\ast\approx \max\left(0,\frac{v_b-\beta_b\Delta_\beta v_r}{v_a+v_b+\Delta_\beta^2 v_r}\right).
$

A pure strategy in the higher-risk style is excluded under this approximation. The less risky style dominates alone if the numerator is nonpositive. This is an especially useful test for a simulator: with no common-factor shock, the approximation favors the lower-idiosyncratic-variance style while retaining the other if both variances are positive. As common volatility rises, reduced exposure to the shared shock can outweigh the benefit of mixing idiosyncratic components. [Source PDF, pp. 6–11, 21–22, 28–29](<../../Finance/Crowding_Lo_2023.pdf>)

## Alternative transmission functions

Replace $X_i$ in the population update with a twice differentiable, nondecreasing function $\psi(X_i)$. Preserve strictly positive transformed multipliers and relevant log and ratio expectations when implementing the optimization. Recalculate both corner ratios using transformed payoffs and solve the same interior problem. If $\psi$ is concave, large wins have diminishing effects on recruitment. At an interior mix the paper’s two opposing idiosyncratic-variance effects retain their signs through second order, while the beta and market-volatility thresholds depend on $\psi$ evaluated at the means and its local slopes and curvature. A common multiplicative rescaling of both transformed payoffs is irrelevant to frequency evolution. This invariance is another simulator check.

The lottery mechanism is about curvature of recruitment. A sufficiently convex $\psi$ can make a large gain influential enough to reverse the interior variance effect, even though $g(f)$ remains concave in the probability $f$. For $Q_f=f\psi(\mu_a)+(1-f)\psi(\mu_b)$, the relevant sufficient condition on the local $a$ term at fixed $f$ is $\psi''(\mu_a)>2f[\psi'(\mu_a)]^2/Q_f$. The corresponding condition for the $b$ term uses $1-f$ and $\mu_b$. The paper gives a common bound in equation A.14. Estimate a sign by solving the transformed problem on both sides of a controlled perturbation rather than assuming that any convex transformation reverses the variance effect.

There is a boundary qualification. Proposition 10 states that convexity and higher $v_a$ favor dominance by $a$, while its proof evaluates the second derivative of $\psi(X_a)/\psi(X_b)$, which is the ability of $a$ to invade a pure-$b$ population. Dominance by $a$ requires the reciprocal ratio to fall below one. As a check, take $\psi(x)=x^2$, constant $X_b=1$ and constant $X_a=1.1$ before introducing an equal-probability shock of $\pm0.3$ to $X_a$. The transformed inverse expectation rises from about 0.826 to 1.036 and the forward ratio remains above one. The optimal choice changes from the pure-$a$ corner to a mix. This example retains strictly positive payoffs and can be represented with positive betas and a degenerate common factor. The endpoint conditions from Proposition 8 give the testable prediction here. The two ratios should be reported separately in variance experiments. [Source PDF, pp. 11–13, 29–33](<../../Finance/Crowding_Lo_2023.pdf>)

## Endogenous prices and simulation timing

Let $q_t(f)$ denote the normalized count of philosophy $f$ and $\lambda_t=\sum_f f q_t(f)$ the fraction of speculator demand for style $a$. The underlying fundamental values $\widetilde P_{it}$ compound by $X_{it}$. With speculator wealth $W_S$ and fundamentalist wealth $W_F$ fixed, dollar demand for style $a$ is $W_S\lambda_t$ and dollar supply is $W_F(P_{at}/\widetilde P_{at})^k$ for elasticity $k>0$. Equate them and apply the analogous calculation to $b$. Then

$
\frac{P_{at}}{\widetilde P_{at}}=\left(\frac{W_S\lambda_t}{W_F}\right)^{1/k},
\qquad
R_{at}=X_{at}\left(\frac{\lambda_t}{\lambda_{t-1}}\right)^{1/k}.
$

For $b$ replace $\lambda$ by $1-\lambda$. Demand levels change contemporaneous relative prices. Changes in demand change measured realized returns and feed back into the imitation process. For two stationary regimes, the ratio of normalized prices is the ratio of their style demand shares raised to $1/k$. Table A.1 shows that doubling the demand share gives normalized price ratios of approximately 1.07, 1.15 and 1.41 at $k=10,5,2$. The model fixes the wealth ratio and uses a stylized fundamental supply function. Its price elasticity and convergence time should be treated as settings for an experiment, not estimates for a real market.

The equilibrium argument sets the disappearing demand-change factors to one when aggregate shares stabilize. For a limiting $\lambda^\ast$ strictly between zero and one, that follows from convergence. A share converging to zero can continue shrinking at a nonunit proportional rate, so verify endpoint stability separately. Appendix F uses $0/0=1$ for exact zero shares and proposes a small constant demand as an alternative. For a simulation compare that convention to a positive floor introduced in the actual supply-and-demand equation as a sensitivity. Report near-boundary results under both because a relative change formula amplifies even small movements in the rarer style.

One consistent explicit clock assigns $q_t$ and $\lambda_t$ before the generation-$t$ return, computes the market return with $\lambda_t/\lambda_{t-1}$, and uses this return to produce $q_{t+1}$. Initialize $\lambda_{-1}$ by $\lambda_0$ or compute matching initial price levels, and document the indexing. This prevents using an allocation based on the very return that is being calculated in a single explicit step. For stable implementation, store log frequencies, add log multipliers, and subtract log-sum-exp when normalizing. Preserve tiny positive types over thousands of iterations and use the same shocks for each parameter comparison. Appendix B’s five-type example over 5,000 generations shows the $f=0.5$ philosophy eventually dominating. The alternate A.3 example increases $\mu_a$ to 1.1 and uses $k=0.3$ and $W_S/W_F=1.2$. Its endogenous path converges much more quickly toward $f=1$ than the exogenous path. The figures illustrate possible price feedback in transition rather than a general monotonic effect on convergence. [Source PDF, pp. 13–16, 22–24, 33](<../../Finance/Crowding_Lo_2023.pdf>)

## Conformity, novelty and figure replication

For conformity, multiply the payoff-based replication factor of type $f$ by $\exp[\tau(f-\lambda_{t-1})^2]$ with $\tau\le 0$. Types further from the preceding average have smaller multipliers. This penalizes departure from existing preferences and adds a path-dependent term to the log growth rate. A late-arriving or initially scarce philosophy may stay rare for many generations. A stable optimum already dominant is reinforced against nearby alternatives. Mutation as discussed in Appendix D can supply rare philosophies, but a mutation matrix and rate would be extra simulator choices.

For novelty, multiply by $\exp[\rho(1-q_{t-1}(f))]$ with $\rho\ge0$. The formula gives a larger multiplier to rarer philosophies. The accompanying sentence on PDF page 17 reverses that dependence. Use equation 27 and Appendix D.1 to resolve the discrepancy. With memory, replace $q$ in the exponent with exponentially weighted $\bar q$, with weight $1-\mathrm{decay}$ on the newest available share. The history-dependent terms in Appendix D are time averages of endogenous frequencies. Applying the baseline IID law of large numbers directly to them would require additional assumptions about the population path.

Use the lognormal shock specification in equations 25–26 for the exhibits. Fundamental payoffs are $X_i=\exp(\mu_i+\beta_i r+\epsilon_i-1)$, with $\mu_a=\mu_b=1$, $\beta_a=2$, $\beta_b=0.1$, and independent normals with standard deviations 0.1 for $r$, 0.3 for $\epsilon_a$ and 0.1 for $\epsilon_b$. These simulation $\mu$ terms shift log payoffs. The two gross payoff means differ even with equal log parameters. Set $k=1,W_S/W_F=2$ and grid $f=0,0.1,\dots,1$. In Figure 2, initialize 90% at $f=0$ and 1% at each other point. Run three conformity cases with $\tau$ equal to 0, −0.1 and −0.2. Use the axes and text’s 20,000 generations as the Figure 2 horizon, since its caption says 5,000. At $\tau=0$, the $f=0.5$ philosophy eventually dominates and both price-to-fundamental ratios settle close to one. At $\tau=-0.2$ the blue intermediate philosophy dominates most of the displayed horizon and the more popular style stays expensive relative to its own fundamental synthetic value.

For Figure 3 use 5,000 steps and benchmark $\rho=0$ against $\rho=0.1$ with immediate novelty and against $\rho=0.1$ with decay 0.9999. Under immediate novelty the price deviations fluctuate repeatedly and philosophy frequencies coexist at substantial levels rather than concentrating near a single point. With memory the plot exhibits longer swings, including sharp early overpricing in style $b$. Record the chosen initial lagged and memory states and random seeds, which are not sufficient to recover identical plotted paths from the source. Verify ensemble summaries on matched draws and measure the frequency and duration of price deviations under a declared threshold. The qualitative simulations do not supply frequencies of bubbles in live markets. [Source PDF, pp. 16–19, 22–27](<../../Finance/Crowding_Lo_2023.pdf>)

## Empirical tests and limits

The proposed primary observables are policy adoption, flows, investor counts and exits. For example, build two precisely identified and investable style return series and estimate their conditional gross means, positive factor betas and residual volatilities using only past observations. A centered market shock gives the mean coefficient convention in the analytic model. Compare subsequent style share changes at different measures of common volatility, interacting volatility with the gap in scaled alpha. Separate an implied long-run mix from short-run flow transitions. The model's comparison concerns gross returns and a common factor. Ratios can be noisy for funds with beta close to zero and the analytic sign conditions assume positive beta, so publish how the data qualify for the calculation.

Holdings and mutual fund or ETF flows can measure style adoption, but a dollar-AUM share rises mechanically with the performance used to predict it. If using AUM, compute a return-adjusted flow measure and compare results to the number of funds or investors in each style. Lipper/TASS alive and graveyard data and style-category indices are examples proposed for hedge funds. A study using them would need to handle self-reporting, backfill, survivor and classification biases, plus reporting end dates that can differ from true exits. Social profiles or discussion histories can measure stylistic alignment and peer exposure. Common news, marketing, price feedback and selection of investors into social groups can create similar adoption patterns. The model describes the separation an empirical design should try to make.

The principal testable predictions are higher expected return aiding adoption, lower residual variance usually aiding adoption, higher market variance favoring the higher scaled alpha, and beta effects varying with the starting mix and scaled-alpha gap. Conditional beta and residual-volatility anomaly interpretations require an additional link from demand to subsequent prices and returns. Definitions of fundamental value, conformity and novelty likewise matter for the tests of price deviations and duration. Begin by matching the exact finite-state optimum to an empirical or simulated joint return law, then compare the sample estimates and selection paths with the second-order approximations. Changing preferences, autocorrelated markets, varying capital supply and heterogeneous exposure to information would change the mapping, and the paper identifies several of these as extensions. [Source PDF, pp. 19–21, 26–28](<../../Finance/Crowding_Lo_2023.pdf>)
