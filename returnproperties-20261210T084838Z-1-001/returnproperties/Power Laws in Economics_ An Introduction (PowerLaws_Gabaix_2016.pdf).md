# Power Laws in Economics: An Introduction

Xavier Gabaix, Journal of Economic Perspectives 30(1), Winter 2016, pp. 185–206, DOI 10.1257/jep.30.1.185. [Source PDF](<../../Finance/PowerLaws_Gabaix_2016.pdf>). The supplied file contains 21 pages, printed 185–205; no additional online appendix or dataset is bundled here. This is an explanatory survey drawing on several earlier empirical and theoretical papers, not a new unified estimation exercise. References below use printed pages.

## Why this matters

Large firms and institutions may remain economically important even in a system containing millions of participants. If sizes are sufficiently heavy-tailed, simple “many independent units” intuition can materially understate concentration and aggregate risk. Related scaling arguments connect institutional size, trade size and price impact to the tails of market returns. The paper also shows why the numerical exponent matters: a straight line on logarithmic axes is not merely a visual curiosity but a constraint on a proposed mechanism.

The distinctive synthesis connects three steps. Proportional random growth can generate heavy-tailed sizes when a stationary distribution is supported by appropriate boundaries, entry or exit. Matching and optimization can transfer these distributions into wages, trades and price effects. Concentration then prevents idiosyncratic shocks from washing out quickly in aggregates. The survey offers mechanisms and illustrative facts; it does not show that one exponent is exact for all assets, periods or economic systems.

## Definitions that prevent exponent errors

A scaling relation is $Y=aX^\beta$: multiplying $X$ by $c$ multiplies $Y$ by $c^\beta$. A distributional power law instead concerns a tail, commonly

$
\Pr(S>x)\sim ax^{-\zeta},\qquad x\geq x_{min},
$

where $\zeta>0$ is the survival-tail or Pareto exponent. If the tail has a smooth density, differentiation gives $f(x)\sim a\zeta x^{-\zeta-1}$. Thus a density slope near −2 corresponds to a survival exponent near 1, not 2. Descending rank is approximately proportional to survival probability, so log rank versus log size has slope $-\zeta$. Reversing the axes instead estimates the reciprocal relation. Zipf's law means $\zeta\approx1$.

A change of units changes the constant but not the exponent. This invariance makes cross-system comparisons meaningful. A smaller exponent means heavier tails, not higher precision or a better fit. For an unbounded exact Pareto tail, $E[S^p]$ is finite for $p<\zeta$ and divergent for $p\geq\zeta$. At equality the divergence is logarithmic. Real datasets have finite maxima, so the infinite-moment statement concerns the idealized distribution, not the impossibility of calculating a finite sample variance.

For $Y=cS^a$ with $a>0$, the transferred survival exponent is $\zeta_Y=\zeta_S/a$. This follows directly by substituting $(y/c)^{1/a}$ into the survival function. It is the basic mathematical bridge later used to connect volume to price moves. A deterministic power transformation alone cannot identify the economic process that generated the original tail.

## The empirical regularities and what was estimated

The city illustration uses 2010 US metropolitan statistical areas with populations above 250,000, drawn from the 2012 Statistical Abstract. For 184 cities, the source gives

$
\log(\operatorname{Rank})=7.88-1.03\log(\operatorname{Size}),\qquad R^2=0.98.
$

The nominal OLS slope standard error is 0.01, but footnote 3 explicitly rejects it for rank-size data. The appropriate approximation given there is $|\hat\zeta|\sqrt{2/N}$, approximately 0.107 for $N=184$, reported as 0.11. Rank observations are not independent regression errors, and visually impressive fit does not make the exponent known to two decimal places. The bibliography points to rank-minus-one-half estimation, but this introductory fit is presented as log rank; do not silently relabel the reported estimator.

Figure 2 uses geographically constructed UK agglomerations rather than arbitrary administrative boundaries. The approximate power-law fit begins around 500 inhabitants, with an exponent statistically indistinguishable from one above 12,000. The difference in geographic definition and cutoff is material: a result for large metropolitan areas cannot simply be applied to all municipal units.

For US firms, the 1997 employee-count distribution from Axtell yields a density scaling approximately $S^{-2.059}$, corresponding to survival exponent 1.059. The figure reports a slope magnitude around 2.06, standard error 0.054 and $R^2=0.99$. This is binned frequency evidence, not the city rank regression. Static explanations of an optimal firm size are challenged by a broad size distribution without a dominant scale, motivating a dynamic growth explanation.

The stock-return discussion cites a “cubic law,” $\Pr(|r|>x)\propto x^{-3}$. Figure 4 compares daily returns across four capitalization bins ranging from \$10^8–10^9 through \$10^{11}–10^{12}. After normalizing each return series by its volatility, the plotted tails approximately collapse. The exponent concerns **absolute-return exceedance probabilities**, not a density exponent of three or a signed-mean return model. A cubic survival tail has a finite second moment but an idealized divergent third absolute moment and fourth moment. Gaussian sampling error formulas for higher moments are therefore questionable even when variance exists.

Under an exact cubic tail above the relevant cutoff, a 10-standard-deviation event is 125 times less likely than a two-standard-deviation event, and a 20-standard-deviation event is 1,000 times less likely. These are ratios $(10/2)^{-3}$ and $(20/2)^{-3}$, not absolute probabilities. They require both thresholds to lie in the same scaling regime. The survey's comparison with Gaussian tails emphasizes why Gaussian extrapolation can vastly understate extremes, but does not calibrate every tail probability for a particular security.

Other cited exponents are approximately three for trade counts, 1.5 for volume over an interval, and one-half for price impact as a function of volume. Typical wealth exponents are near 1.5 and income exponents between 1.5 and three. These are distinct variables with different sampling and aggregation conventions. The survey does not supply one common raw dataset or a modern cross-market re-estimation of them.

## Why random growth needs a stationarity mechanism

Pages 191–192 begin with Gibrat's law: proportional growth has mean and variance approximately independent of current size. Repeated multiplicative shocks alone broaden a lognormal distribution; they do not automatically deliver a stationary Pareto distribution. A lower boundary, entry/exit or a related friction changes the stationary problem.

A useful explicit reconstruction is reflected log size $X=\log(S/S_{min})\geq0$ with diffusion

$
dX=m\,dt+\sigma\,dW+dL_t,\qquad m<0,
$

where $L_t$ enforces reflection at zero. A zero-current stationary density solves $m p-(\sigma^2/2)p'=0$, hence

$
p_X(x)=\lambda e^{-\lambda x},\quad \lambda=-\frac{2m}{\sigma^2},\qquad
\Pr(S>s)=\left(\frac{s}{S_{min}}\right)^{-\lambda}.
$

This derivation supplies the missing intermediate steps behind the review's qualitative explanation; it is not the full model of every cited growth paper. If size itself follows geometric Brownian motion with arithmetic drift $\mu$, then $m=\mu-\sigma^2/2$ and $\zeta=1-2\mu/\sigma^2$. The boundary and negative log drift are essential for this particular stationary construction. Other entry, death or reset mechanisms alter the exponent equation.

A simulation of this reconstruction must specify $m$, $\sigma$, $S_{min}$, time step, boundary scheme, burn-in, observation horizon and number of units; none is calibrated by the survey. Reflection in log space should not be confused with replacing bankrupt firms by an arbitrary fixed-dollar size. Testing stationary tails requires checking convergence and sensitivity to discretization and the lower boundary. These are conditions on a simulation, not new empirical results.

Gabaix's Zipf argument combines a small lower-size friction with an aggregate adding-up constraint. The exponent tends toward the heaviest tail compatible with a finite mean, near one from above. At exactly one the unbounded Pareto mean diverges, so finite population, a finite system or truncation must remain part of the interpretation. The review suggests approximate constant returns and productivity or amenity shocks as microfoundations. It acknowledges that mean reversion, temporary shocks, geography and measurement error can complicate the simple proportional-growth picture.

## Matching, superstars and dual scaling of compensation

Pages 193–195 summarize a competitive assignment model. Larger firms match with more talented CEOs because a given percentage improvement has a larger dollar effect in a larger firm. Extreme-value reasoning controls spacing among top talents without requiring direct measurement of the complete talent distribution. The reported equilibrium pay relation is

$
w(n)=D(n^*)\,S(n^*)^{1-b}S(n)^b,
$

where $n$ ranks firms and talent, $n^*$ is a reference rank, $S(n^*)$ the reference firm size, and $D(n^*)$ a parameter-dependent constant. The empirical calibration takes $b\approx1/3$, with reported estimates generally in the 0.3–0.4 range.

This is dual scaling. Holding the reference scale fixed, an eightfold larger firm pays a CEO about twice as much. Multiplying **all** firms' sizes by eight multiplies both size terms and raises all pay eightfold. Across separate national CEO labor markets, keeping own firm size fixed while changing the reference size predicts an elasticity $1-b\approx2/3$. Cross-sectional, aggregate time-series and cross-country elasticities answer different questions; the cross-sectional one-third exponent cannot be used to predict the aggregate pay response to economy-wide scaling.

These conclusions rely on competitive matching and the model's talent and firm-size structure. The survey reports consistency with post-1970 evidence but does not reproduce the assignment optimization, talent calibration or an instrument separating firm size from other causes of CEO pay. Statements attributing rising pay to firm size are model interpretations rather than a model-free accounting identity.

The incentive application distinguishes percent/percent sensitivity from dollar/dollar sensitivity. If $d\log w/dr=k$ is size-invariant and $w\propto S^b$, then

$
\frac{dw}{dS}=\frac{w}{S}\frac{d\log w}{dr}\propto S^{b-1}\approx S^{-2/3}.
$

A small dollar wealth change per dollar of firm value can therefore coexist with strong percentage incentives. Figure 5 pools 1994–2008 observations after dividing compensation, sensitivity and size by their respective annual medians and taking logs. Compensation includes ex-ante Black–Scholes valuation of granted options. Median normalization removes common year scales for these plots; it does not turn them into an estimate of aggregate compensation growth. The review's finding that risk changes can affect cross-sectional pay while common risk changes leave its level unchanged belongs to the specified assignment/incentive model, not a universal labor-market theorem.

## Granularity: an explicit aggregation calculation

For independent firm shocks $\varepsilon_i$ with common variance $\sigma_\varepsilon^2$ and output weights $s_i=S_i/\sum_jS_j$, aggregate growth innovation is $g=\sum_i s_i\varepsilon_i$. Conditional on weights,

$
\operatorname{Var}(g\mid s)=\sigma_\varepsilon^2\sum_i s_i^2,\qquad
N_{eff}=\frac1{\sum_i s_i^2}.
$

This elementary reconstruction makes the mechanism visible. Equal weights give standard deviation proportional to $N^{-1/2}$. With Zipf-ranked sizes $S_i\propto1/i$, weights are $s_i=1/(iH_N)$, where $H_N=\sum_{j=1}^{N}1/j$. Then

$
\sum_i s_i^2=\frac{\sum_i i^{-2}}{H_N^2}\sim\frac{\pi^2}{6(\log N)^2},\qquad
\sigma_g\sim\frac{\sigma_\varepsilon\pi}{\sqrt6\log N}.
$

The decline is logarithmic rather than square-root. It explains the survey's slow-diversification statement in a concrete finite ranking. It is not a rate for every Pareto exponent or arbitrary correlated-shock network. If shocks correlate, use $s'\Sigma_\varepsilon s$; independent firm shocks are a substantive assumption. Gross sales relative to GDP also require care because sales can double-count intermediate production.

The cited evidence attributes roughly one third of US GDP fluctuations to large-firm idiosyncratic shocks, over half in France in another study, and 40% of aggregate loan and investment fluctuations to bank shocks in a separate banking study. These are study-specific explanatory results, not additive fractions of one common variance decomposition. The review does not supply their residualization procedures, instruments or complete samples. They should not be interpreted as newly replicated causal estimates.

Time variation in concentration and sector volatility provides a proposed account of the Great Moderation and its reversal: declining heavy manufacturing reduced fundamental volatility, while energy and later finance could raise it. Networks transmit and amplify shocks. The broad statement that small firms necessarily wash out also requires qualification: network centrality and correlated effective exposures can matter even when direct firm sales look small. The survey's emphasis is on granularity, but its introductory discussion is not a complete theorem ruling out other network mechanisms.

## From institutions to trade sizes and return tails

Pages 198–200 propose that large financial institutions selling under time pressure can generate crashes and smaller fluctuations through the same mechanism. Institutions are approximately Zipf-distributed, but larger ones trade proportionally less and execute larger trades more slowly to control costs. The resulting trade-volume tail is thinner, with exponent around 1.5; square-root impact then transforms it into a cubic return tail.

Writing a stylized signed impact as $r=\operatorname{sign}(Q)c|Q|^{1/2}$, if $\Pr(|Q|>q)\sim Aq^{-3/2}$, then

$
\Pr(|r|>x)\sim A\left(\frac{x}{c}\right)^{-3}\propto x^{-3}.
$

This exponent transfer is exact under those asymptotic assumptions. It does **not** derive the volume exponent or square-root impact from first principles. The survey points to earlier papers for the institution's optimization, liquidity supply, timing tradeoff and equilibrium. It supplies no calibrated objective, impact coefficient, order-splitting algorithm or empirical identification design to reconstruct those full models from this article alone.

The historical references to LTCM, Société Générale's unwind and the flash crash are proposed illustrations. The text itself uses speculative language for some episodes. They do not establish that a single forced trader was the sole cause of each event, and a power-law fit cannot determine the historical causal narrative. Likewise, stock-market disaster models mentioned in a footnote are an additional hypothesis, not proof that market and macro disaster tails share one mechanism.

## Empirical reconstruction and unresolved inputs

The survey's firm-growth example reports $\sigma(S)\propto S^{-0.15}$, similar to a GDP-growth scaling across 152 countries for 1950–1992. The text cites US manufacturing firms for 1975–1991, while the reproduced Figure 6 caption describes Compustat 1974–1993. That discrepancy must be resolved from the underlying studies before claiming an exact rerun. The figure labels the common exponent approximately one-sixth; this is close to, not numerically identical with, 0.15. Independent identical business units would imply one-half, so the observed weaker decline is informative about dependence and organization.

A faithful empirical extension must choose a size definition, lower cutoff, sample inclusion rules and observation horizon before estimating a tail. Rank plots, density histograms and survival functions need different slope interpretations. Dependence and repeated observations affect uncertainty; high $R^2$ on log axes is not a goodness-of-fit test against lognormal, truncated-tail or other alternatives. The paper provides the corrected city standard-error approximation but not a complete cutoff-selection, bootstrap or model-comparison protocol. Such procedures would be additional research choices, not recovered parameters.

The closure language on p. 196 should be understood asymptotically and with conditions. Independent sums and maxima of regularly varying positive variables usually inherit the heaviest tail. Minima multiply survival probabilities under independence, adding exponents. Positive powers rescale exponents. Products can retain power-type tails but equal exponents can introduce logarithmic factors. These are not statements that every finite-sample distribution remains an exact Pareto under every transformation or dependence structure.

The survey's broader examples—trade gravity, networks, word frequencies and biological scaling—illustrate possible research directions. A metabolic exponent of three-quarters or an inverse-distance trade relationship is not evidence that the same optimization problem governs financial markets. The useful discipline is to ask which exponent a mechanism predicts, on which range and under which aggregation rule. Power laws can organize risk and concentration analysis, but they are neither a standalone return forecast nor a substitute for validating the sample, cutoff and causal mechanism.
