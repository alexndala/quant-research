# Money Doctors

Nicola Gennaioli, Andrei Shleifer and Robert Vishny. *The Journal of Finance* 70(1), February 2015, pp. 91–114. DOI: 10.1111/jofi.12188. [Source PDF](<../../Finance/MoneyDoctors_GennaioliShleiferVishny_2015.pdf>). All 24 supplied pages were inspected. References below use PDF pages followed, where helpful, by journal page numbers.

**Source boundary.** The supplied article sends formal proofs and an alternative trust specification to an Internet Appendix; it does not contain that appendix. The [publisher lists the supplement](https://onlinelibrary.wiley.com/doi/abs/10.1111/jofi.12188), but the download returned an access error during inspection. The note reconstructs the static demand mechanism from the article's displayed equations and reports the dynamic propositions with their stated scope. It does not claim to have checked the unavailable appendix proofs.

## Why this matters

Delegated investment management is difficult to understand if the only service being purchased is abnormal return. Investors often continue to pay managers or advisers despite poor returns after fees. This paper changes the service being modeled: a trusted manager makes bearing financial risk psychologically easier. Paying for that service can make sense to an anxious investor even when the managed assets deliver the same gross returns available elsewhere and lower net returns.

The model links two consequences that are usually discussed separately. Trust can increase participation in risky assets, while manager-specific trust creates differentiation and supports fees above cost. When investors overestimate the returns of a fashionable asset class, the same pricing mechanism gives managers an incentive to accommodate the mistake. Managers collect fees on a larger asset base and can charge more per unit of that base. Long-run reputation need not offset this incentive.

For a quantitative researcher, the contribution is a mechanism for flows, fees and product allocation, not a trading signal or an estimated equilibrium risk premium. The paper holds asset prices and expected returns exogenous. Its discussion of destabilizing price pressure is an implication to explore in a richer model, not a solved price-dynamics result in this one.

## Novelty and evidence status

Trust here is not an inference of manager skill from past returns, nor primarily confidence that securities will not be stolen. It is relationship-specific comfort with bearing risk. Personal relationships, familiarity, communication and referrals can make investors feel less anxious with one manager than another. In the model this changes the effective cost of variance.

That distinction separates the paper from performance-based delegation models in which talented managers attract capital until skill rents or diminishing returns explain net performance. The authors show that positive fees, negative after-fee abnormal returns and investor willingness to delegate can arise even before introducing any manager skill. Skill is introduced only in the dynamic extension to examine whether reputation counteracts pandering.

There is no new empirical panel, experiment, portfolio backtest or estimated calibration. The introduction cites earlier studies reporting average mutual-fund underperformance of 65 and 67 basis points annually, and potentially about 2% underperformance when additional advice costs are included. These are motivating findings from other research, not estimates produced by Money Doctors. Likewise, the cited 0.4 higher portfolio beta among some advised investors is external evidence consistent with the mechanism, not a causal estimate of trust in this paper.

## Baseline economy and timing

Section I, PDF pages 5–8, specifies two dates, $t=0,1$, a unit mass of investors, and initial wealth of one per investor. Consumption is at date 1. A riskless asset has gross payoff $R_f>1$. A risky asset has expected excess return $R$ above the riskless asset and variance $\sigma$. An essential notational warning is that the article uses $\sigma$ for **variance**, not standard deviation. Replacing it by $\sigma^2$ in the displayed demand formulas would change the model unless all notation were redefined consistently.

The risky asset is in perfectly elastic supply. Investors take asset returns as given, and borrowing at the riskless rate is unrestricted. A risky allocation $x>1$ is consequently allowed. The model is not a budget-constrained long-only mutual-fund allocation problem, and it does not cap leverage at one unit of wealth.

In the baseline, an investor cannot comfortably access risky investment without a manager: stand-alone anxiety is effectively infinite. This sharp assumption makes the mechanism transparent. The authors explain that the qualitative idea also applies if some investors can invest alone or take a smaller amount of risk without advice. The particular formulas below nevertheless belong to the stated unit-mass baseline.

There are two managers, A and B, with identical investment technology and no modeled marginal cost. At date 0 they simultaneously choose fees per unit of assets under management. Investors observe those fees, select a manager and choose their risky allocation. Returns are realized at date 1. A baseline investor hires one manager rather than diversifying across both. Figure 1 on PDF page 8 fixes this order; managers do not set their fee after observing the allocation they have attracted.

## How trust enters preferences

Investor $i$ evaluates consumption under manager $j$ using

$
u_{i,j}(c)=E[c]-\frac{a_{i,j}}{2}\operatorname{Var}(c).
$

The preferred manager generates anxiety parameter $a\geq1$. The less-trusted manager generates $a/\tau_i$, with $\tau_i\in[0,1]$. Lower $a$ means a generally more comfortable investor; higher $\tau_i$ means that the alternative manager is a better substitute. When $\tau_i=0$, taking risk with the alternative is intolerable; when $\tau_i=1$, the managers are perfect substitutes for that investor.

Half the population prefers A, half prefers B. Within each half, relative trust $\tau_i$ is uniform on $[1-\theta,1]$, where $\theta\in[0,1]$. The parameter $\theta$ measures differentiation: at zero, everyone views the managers as interchangeable; at one, the distribution includes very attached investors but also investors who can switch readily. Trust is permanent and unaffected by realized performance in this setup.

This separates two channels. General anxiety $a$ controls how much investors allocate at a given fee. Differentiation $\theta$ controls the manager's competitive pricing power. Lower anxiety and more differentiation are therefore not interchangeable meanings of “more trust.” In particular, the model's equilibrium fee depends on $\theta$, but not on $a$.

## Investor demand and manager choice

Given fee $f_j$, expected utility for risky allocation $x$ is

$
U_{i,j}(x,f_j)=R_f+x(R-f_j)-\frac{a_{i,j}\sigma}{2}x^2.
$

For an interior positive risky allocation, strict concavity gives Equation 1:

$
\widehat x_{i,j}=\frac{R-f_j}{a_{i,j}\sigma},\qquad U_{i,j}^*=R_f+\frac{(R-f_j)^2}{2a_{i,j}\sigma}.
$

These expressions apply to the economically relevant fee range below $R$. If an implementation permits fees above expected excess return while constraining risky demand to be nonnegative, it must use a zero-allocation corner rather than mechanically squaring a negative net premium in the optimized-utility expression. This is an implementation qualification, not an extra return opportunity in the paper.

The investor chooses A when

$
\frac{a_{i,B}}{a_{i,A}}\geq\frac{(R-f_B)^2}{(R-f_A)^2}.
$

Conditional on choosing the same manager, greater variance reduces risky demand proportionately. Variance cancels from the comparison between managers because both offer the same risk. At equal fees, each investor hires the preferred manager. A sufficiently large fee cut can induce switching, but switchers remain more anxious with their second-choice manager and allocate less to it than its own loyal clients do.

That last point is crucial for reconstructing fee competition. Counting only client numbers misses the intensive margin: managers earn on assets, not on the number of people signing a contract. Investors also reduce their risky positions when a fee increases, even if they do not switch managers.

## Reconstructing the pricing game

The article integrates demand over the two uniform investor groups in Equations 4–7, PDF pages 9–10. A compact implementation uses $q_A=R-f_A$ and $q_B=R-f_B$, both positive, and a cutoff clipped below at $1-\theta$.

If $f_A\geq f_B$, manager A retains only its own clients with $\tau\leq(q_A/q_B)^2$. Set $c=\max\{1-\theta,(q_A/q_B)^2\}$. Its assets are

$
A_A=\frac{q_A}{a\sigma}\frac{c-(1-\theta)}{2\theta}.
$

If $f_A<f_B$, A retains all its preferred clients and attracts some B-preferring clients. With $c=\max\{1-\theta,(q_B/q_A)^2\}$,

$
A_A=\frac{q_A}{a\sigma}\left[\frac12+\frac{1-c^2}{4\theta}\right].
$

The squared cutoff in the second expression comes from integrating the switchers' reduced allocation, which is proportional to $\tau$. It is not enough to integrate their population mass. Profits are $\pi_A=f_AA_A$; interchange A and B to obtain the other manager's objective. Treat $\theta=0$ as a separate limit, avoiding division by zero in these formulas.

A pure-strategy Nash equilibrium makes each fee a global best response to the other fee. The article states uniqueness of the symmetric equilibrium, with formal proofs in the unavailable appendix. One can recover the candidate directly: at a common fee $f$, either one-sided derivative of the asset-demand expression yields the pricing condition

$
(R-2f)-\frac{2f}{\theta}=0.
$

Hence Proposition 1, Equation 8, gives

$
f^*=\frac{\theta}{1+\theta}\frac{R}{2}.
$

This derivative calculation explains the candidate and its economic mechanism; it does not replace a global uniqueness proof across all clipped demand regions. A numerical reproduction should search the full feasible fee domain and compare deviation profits, not merely check that this derivative vanishes.

## Static equilibrium, welfare and comparative statics

All investors choose their preferred manager. Total risky assets, divided equally between managers, are

$
A^*=\frac{2+\theta}{1+\theta}\frac{R}{2a\sigma}.
$

At $\theta=0$, Bertrand competition sets fees to zero and risky allocation equals $R/(a\sigma)$. At $\theta=1$, each manager charges $R/4$ and total allocation is $3R/(4a\sigma)$. These are fractions of the expected excess return, not 25% of initial wealth or a fee independent of the asset's premium. The equilibrium still contains competition at $\theta=1$; it is not the complete client immobility used in Proposition 4.

Fees rise with $R$ and $\theta$. Total managed assets rise with $R$, fall with anxiety $a$ and variance $\sigma$, and fall with differentiation $\theta$. The return increase raises both fees and the investor's remaining premium, with the demand effect dominating. Greater differentiation lets managers take a larger share and depresses risk-taking conditional on investors' preferred-manager anxiety.

Gross managed returns equal the risky asset's returns. After fees, investors receive less than passive gross exposure would deliver; this is the model's negative net alpha. Investors nevertheless prefer delegation to the baseline outside option because the outside option supplies no risky exposure. It would be incorrect to infer from this comparison that a costly manager dominates an equally trusted low-fee index provider or that every real-world advisory fee is welfare enhancing.

Corollary 1 measures investors' utility gain relative to no delegation:

$
\Delta U=\frac{R^2}{8a\sigma}\left(\frac{2+\theta}{1+\theta}\right)^2.
$

This uses trust as a legitimate element of utility. The paper recognizes that misplaced confidence can complicate objective welfare: anxiety reduction may encourage useful participation but can also encourage excessive risk. It does not solve a general welfare criterion in which beliefs, experienced utility and objectively measured risks all differ. The displayed quantity should not be relabeled as total social surplus including manager fee income without specifying that alternative accounting.

## Multiple assets and why proportional fees preserve composition

Section III adds two uncorrelated risky asset classes with returns $R_z$ and variances $\sigma_z$. Asset 2 has at least as high a return and variance as asset 1. The assumptions of zero cross-covariance and common manager-specific anxiety make the investor's demands separable across products.

Without fees, the relative allocation is

$
\frac{x_1}{x_2}=\frac{R_1/\sigma_1}{R_2/\sigma_2}.
$

These are return-to-variance ratios, not Sharpe ratios. Under competitive delegated management, Proposition 2 sets each product fee to $f_z^*=\theta R_z/[2(1+\theta)]$. Each net premium is reduced by the same proportional factor. Relative weights therefore stay unchanged even though total risky allocation falls. Investors delegate to the preferred manager across products, and total managed assets sum the corresponding single-asset allocations.

This is a precise, assumption-dependent absence of a composition distortion. Correlated assets, differing trust across products, product-specific costs, nonproportional fees or portfolio constraints need not preserve it. The prediction of higher fees in riskier products also uses the assumed positive relationship between risk and expected return. Risk by itself does not appear in the fee formula once expected return is fixed.

## Biased beliefs and the static pandering result

Section IV.A substitutes perceived expected return $R_{z,e}$ for actual return $R_z$ in investor demand. Variances remain correctly perceived. Managers know actual returns. Investors overrate asset 1, so perceived returns reverse the objective ordering: the hot asset has $R_{1,e}\geq R_{2,e}$ although actual return satisfies $R_2>R_1$.

The equilibrium now charges

$
f_z^*=\frac{\theta}{2(1+\theta)}R_{z,e},\qquad \frac{x_1}{x_2}=\frac{R_{1,e}/\sigma_1}{R_{2,e}/\sigma_2}.
$

Fees are higher on the hot product and the allocation is distorted toward it. Managers could correct composition by restricting products or changing relative prices enough to offset biased beliefs, but their profit objective does not select that correction. Each manager's equilibrium revenue is proportional to $\sum_zR_{z,e}^2/\sigma_z$: optimism raises both the fee rate and assets attracted. That quadratic exposure makes offering products suited to biased demand profitable.

This is pandering without requiring managers to believe the optimistic story themselves. It also differs from a model in which employee commissions or kickbacks alone create poor recommendations. Here, the manager's own organization profits from exploiting demand within a trusted relationship. Product proliferation and fund families are interpreted as ways to retain that relationship while offering clients fashionable choices.

The model does not estimate how often advisers actually do this, or show that every specialized product reflects a bias. It establishes an incentive under the specified beliefs and demand technology. The source's discussion of technology funds and expensive products is motivation and interpretation, not a new event study with measured treatment effects.

## Dynamic reputation versus present fees

Section IV.B has dates 0, 1 and 2 and successive one-period investor generations. Manager $j$ chooses the weight $\omega_j$ on the hot asset and a fee at date 0. After interim returns, new investors update skill assessments and managers choose again at date 1. Actual asset-class returns under manager $j$ are

$
\widetilde R_{z,j,t}=R_z+V_j+\varepsilon_{j,t},
$

with normally distributed initial skill $V_j$ of mean zero and variance $v$, and serially uncorrelated normal luck of mean zero and variance $\eta$. The common manager shock across asset classes removes a diversification motive in this extension: the objectively preferable corner is the higher-return cold asset. It is not the uncorrelated-assets portfolio problem from Section III with a small timing modification.

Investors do not update asset-return beliefs or trust. They attribute return surprises to skill or luck. Equation 19 gives expected reassessed skill:

$
E\widetilde V_j=\left[\omega_j(R_1-R_{1,e})+(1-\omega_j)(R_2-R_{2,e})\right]\frac{v}{v+\eta}.
$

Investing in the cold asset improves future expected skill assessments because it beats investors' pessimistic expectation; pandering disappoints optimistic expectations. Investors are naive in not inferring asset quality from the manager's initial portfolio choice. Allowing that inference or learning about asset returns changes the informational problem.

The main text's accompanying variance statement is not needed to reconstruct this expected-assessment mechanism, and a full distributional proof belongs to the missing appendix. A fresh Gaussian-learning implementation should distinguish the variance of an estimated posterior mean from the remaining posterior uncertainty about skill rather than treating both as the prior variance $v$.

Proposition 3 states that with $\theta=0$ there is no equilibrium in which both managers put everything in the hot asset. Present Bertrand profits are zero, so departing toward the cold asset sacrifices no current profit but improves future reputation. This is narrower than a theorem that every equilibrium is fully contrarian.

For differentiated trust, the authors do not solve a general nonlinear dynamic equilibrium. Proposition 4 instead studies fully attached investors, $\tau_i=0$ for everyone. This is stronger than $\theta=1$ in the earlier uniform distribution. Each manager is then an intertemporal monopolist. When misvaluation is symmetric, the article's Equation 20 gives the condition for both managers to pander:

$
\delta\frac{v(v+\eta)}{\eta(2v+\eta)}<\frac{R_{1,e}^2-R_{2,e}^2}{[(R_2-R_{2,e})+(R_{1,e}-R_1)]\,2R_{1,e}}.
$

Here $\delta$ is the discount factor. Impatience and a low skill-to-luck variance ratio weaken the future reputation benefit. The expression was checked visually on PDF page 21. It should not be applied mechanically outside symmetric misvaluation and the stated immobility case. The footnote mentions a linearized generalization, which is not an exact solution of the original nonlinear general-trust model.

## A numerical reconstruction of the static mechanism

The following is an analyst's arithmetic illustration of the displayed model, not a calibrated result in the article. Set expected excess return to $R=0.08$, variance to $\sigma=0.04$, preferred-manager anxiety to $a=2$ and differentiation to $\theta=0.5$. The equilibrium fee is $0.08/6=0.013333$, or 1.333 percentage points per unit of managed risky capital over the modeled period. The remaining excess premium is 0.066667, so each investor puts $0.066667/(2\times0.04)=0.833333$ units into the risky asset. Each manager receives half that population-weighted asset base, about 0.416667, and earns revenue about 0.005556 per unit of initial aggregate wealth.

With the same $R,a,\sigma$ but no differentiation, the fee is zero and each investor's risky demand is one. Thus differentiation reduces risky participation even though both managers have the same technology. If $a$ falls from two to one at the differentiated equilibrium, the fee stays at 0.013333 and risky demand doubles to 1.666667. The latter is feasible because the baseline explicitly permits risk-free borrowing. Clipping it to one would introduce an unmodeled constraint and change fee incentives.

Investor utility above the riskless baseline is $(0.066667)^2/(2\times2\times0.04)=0.027778$. The welfare expression in Corollary 1 gives the same number. This agreement checks the distinction between variance and volatility, the half-population split and the fact that the fee is charged on risky assets rather than total original wealth. Using 0.2 instead of variance 0.04 in demand would fail that reconstruction.

One can also recover the exact equilibrium revenue dependence. Let $c=\theta/[2(1+\theta)]$, so the common fee is $cR$ and each manager's asset base is $(1-c)R/(2a\sigma)$. Its revenue is therefore $c(1-c)R^2/(2a\sigma)$. For separate assets, replace the final ratio by a sum over $R_z^2/\sigma_z$. Under biased beliefs, the same expression contains perceived premiums. This derives the paper's quadratic incentive rather than merely asserting that optimism helps sales.

A useful numerical check perturbs only one manager's fee while holding its competitor at the analytical equilibrium. It must account for both retained loyal investors and the smaller allocations of switchers. Test fee cuts and increases on both sides of the clipping points, not just tiny symmetric changes. At a clipping boundary the demand expression changes region, so a smooth optimizer initialized in one branch can miss a profitable remote deviation. An explicit grid followed by local refinement within each region is a transparent verification method; it is not a substitute for the paper's formal equilibrium proof.

The example also shows why a low-fee alternative alone is not enough to determine behavior. A client may regard that provider as less trustworthy, lowering demand for its investment even when net return is higher. Conversely, equal trust destroys this differentiation and restores price competition. Empirical tests would need to measure or identify trust separately from skill beliefs, fees and switching frictions; observing persistent expensive funds is not by itself unique evidence for this mechanism.

## Reimplementation and limits

The static model can be reproduced without simulating returns: evaluate the piecewise demand functions, maximize each manager's fee revenue and compare best responses with the analytical solution. Check the homogeneous-manager limit separately and verify that increasing $a$ scales assets but leaves fees unchanged. For two products, verify that proportional fees preserve the return-to-variance allocation ratio under correct beliefs and that replacing returns with optimistic beliefs generates the predicted distortion. These are model verification tasks, not empirical validation.

A dynamic implementation additionally requires $\delta$, $v$, $\eta$, actual/perceived returns, the trust regime, fee normalization and the Bayesian updating convention. The paper offers no estimated parameter set, random seed, fitted trust distribution or quantitative forecast. Any numerical calibration must be labeled as an analyst's illustration. The unavailable appendix prevents claiming full proof-level reproduction of the dynamic equilibrium here.

The useful takeaway is that trust provides a service and a source of market power at the same time. It can expand participation while reducing pressure on managers to correct biased demand. The model supplies exact comparative statics and a conditional pandering mechanism, but neither an unconditional indictment of advice nor a solved account of endogenous bubbles. Empirical application must measure beliefs, anxiety, switching and fees separately if it is to distinguish this channel from skill, search costs or ordinary product differentiation.
