# On agricultural commodities’ extreme price risk

Maarten R. C. van Oordt, Philip A. Stork, and Casper G. de Vries, *Extremes* 24 (2021), 531–563. DOI 10.1007/s10687-020-00401-3. Published February 15, 2021. [Source PDF](<../../Finance/commoditiesTailIndex.pdf>). PDF page 1 corresponds to printed page 531; the model is in section 2, estimation in section 3, data in section 4, backtesting in section 8, and derivations and selection rules in appendices A–C.

## Why this matters

Severe crop shortages can create extremely large price increases even when the underlying productivity shock is not itself heavy-tailed. A nonlinear equilibrium price response can transform ordinary near-zero productivity realizations into power-law price spikes. The paper establishes that mechanism analytically, then estimates agricultural price-tail risk using unusually long spot histories and carefully rolled futures contracts.

The practical contribution is a reproducible separation of three tasks: test whether a positive extreme-value index is plausible; estimate rare-event magnitudes with a tail model; and evaluate rolling forecasts against realized exceedances. Normal estimates substantially understate extreme price increases in the reported tests. The evidence for every individual commodity being heavy-tailed is weaker than the abstract's broad wording: formal tests reject thin tails only for subsets of the series, and live cattle is a notable weak case.

## Household, production, and pricing model

The one-period economy has a competitive agricultural good $Z$, differentiated goods $Q_i$, and labor $L$. All goods are perishable; storage is deliberately omitted. Household utility is

$
U=Z^{1-\theta}\left(\frac1n\sum_{i=1}^nQ_i^\rho\right)^{\theta/\rho}
-\frac{L^{1+\delta}}{1+\delta},
$

with $0<\rho,\theta,\delta<1$. The agricultural consumption share is $1-\theta$; $\rho$ controls substitution across differentiated goods; $1/\delta$ is the Frisch elasticity of labor supply. The household budget is

$
wL+\Pi=qZ+\frac1n\sum_i p_iQ_i,
$

where differentiated-sector profits $\Pi$ are rebated to households. Technologies are $Z=BN$ and $Q_i=AN_i$. The productivity variables $B$ and $A$ describe agriculture and the differentiated sector. Agricultural competition yields $q=w/B$. Differentiated firms set prices while ignoring their effect on aggregate income and the price index; their optimal markup gives $p_i=w/(\rho A)$. A quantity-type monetary relation fixes the nominal scale: $M=wL$.

Appendix A derives demands, profits, and equilibrium. Differentiated-sector profits satisfy

$
\Pi=\frac{(1-\rho)\theta}{1-(1-\rho)\theta}wL.
$

Define

$
\varphi=\left[\theta^\theta(1-\theta)^{1-\theta}A^\theta B^{1-\theta}\right]^{1/\delta}.
$

Then $L=\varphi\rho^{\theta/\delta}$, $w=M/L$, and therefore

$
q=\frac{M\rho^{-\theta/\delta}}{B\varphi},\qquad
p_i=\frac{M\rho^{-\theta/\delta-1}}{A\varphi}.
$

These relations reconstruct Proposition 1 without ambiguity about nested exponents in the scanned equation. For fixed $A$ and $M$, write

$
q(B)=K B^{-\eta},\qquad
\eta=\frac{1+\delta-\theta}{\delta}>0,
$

$
K=\frac{M\rho^{-\theta/\delta}}
{[\theta^\theta(1-\theta)^{1-\theta}A^\theta]^{1/\delta}}.
$

An adverse productivity shock reduces output directly and also reduces equilibrium labor supply. Because prices respond as an inverse power, increasingly severe shortages have increasingly large price effects. This is an equilibrium mechanism, not an assumed heavy-tailed price process.

## Tail theorem, assumptions, and proof logic

For the illustrative bounded productivity distribution $\Pr(B<t)=t^\beta$ on $[0,1]$, $\beta>0$, a change of variables gives the exact upper tail

$
\Pr(q>u)=K^{\beta/\eta}u^{-\beta/\eta},\qquad u\ge K.
$

The price tail index is $\alpha=\beta\delta/(1+\delta-\theta)$. Thus even a bounded productivity variable can generate an unbounded heavy-tailed price.

Proposition 2 generalizes this result. With continuous productivity density and distribution, if

$
\lim_{s\downarrow0}\frac{w f_B(sw)}{f_B(s)}=w^\xi,
\qquad \xi>0,
$

then the equilibrium price tail is regularly varying,

$
\Pr(q>u)\sim\mathcal L(u)u^{-\alpha},\qquad
\alpha=\xi/\eta,
$

where $\mathcal L$ is slowly varying. The condition concerns the productivity distribution **near zero**, not the upper tail of productivity. Uniform and exponential productivity have $\xi=1$; a gamma shape parameter $l$ gives $\xi=l$, and a chi-squared distribution with $l$ degrees of freedom gives $\xi=l/2$.

Appendix B obtains the price density by the inverse transformation $B=(K/q)^{1/\eta}$ and its Jacobian, then expresses regular variation of that density in terms of the near-zero density ratio above. The illustrative beta case is an exact calculation; the proposition is an asymptotic statement. Productivity bounded away from zero cannot create an unbounded price tail through this channel. Lognormal productivity does not satisfy the finite-positive-index condition: extremely low productivity is too rare to create a regularly varying price tail. The fact that some thin-tailed or bounded shocks work does not mean all such shocks do.

A larger agricultural expenditure share or more elastic labor supply lowers $\alpha$, producing heavier tails. The paper gives a rough economic calibration: Frisch elasticity 2–4 implies $\delta$ around 1/2–1/4, and agricultural output relative to consumption around 3% gives $\xi$ roughly $\alpha/0.95$ to $\alpha/0.85$. This is an illustrative mapping, not a structurally estimated model jointly fitted to the price data.

A crucial scope distinction remains: the theorem directly establishes a distribution of **price levels** in a static perishable-good economy. The empirical application estimates tails of simple price changes over time. It does not estimate a dynamic productivity process, a joint distribution of adjacent price levels, or a structural transition from the static price theorem to every measured return tail. Storage, inventory constraints, term structure, and substitution across harvest dates are outside the analytical model. Those limits matter especially when applying the mechanism to storable commodities or futures.

## Data and return construction

Eight commodities are selected: corn, cotton, oats, soybeans, wheat, live cattle, oranges for spot prices/orange juice for futures, and sugar. Appendix C begins with US agricultural futures, excludes products with insufficient history, closely related by-products, low relevance to US production, and unreliable long spot histories. Butter, milk, dry whey, and rice lack sufficiently long series; soybean meal/oil and feeder cattle are redundant with selected commodities; cocoa/coffee are excluded for low US agricultural relevance; lean hogs and pork bellies lack reliable long spot series. Thus this is a selected US-relevant sample, not all global agriculture.

Monthly spot prices from Global Financial Data span 1928–2014. Observations January 1942–June 1948 are removed because wartime price controls could suppress volatility. Months with no price change and months immediately following them are also removed as an illiquidity precaution, averaging 47 removals per series. Final sample sizes range from 912 for wheat to 953 for live cattle; corn has 944. These filters can affect the interpretation of a calendar waiting time, so retain original dates as well as cleaned return arrays.

Futures inputs are daily contract prices and open interest from Thomson Reuters Datastream, January 1979–December 2012. Construct daily returns separately within each contract. Start with the contract having the largest open interest; retain its returns until six weeks before its last trading date, then switch to the later-expiring contract with greatest open interest. Repeat and compound into weekly returns, producing 1,773 observations per commodity, from an average of 164 contracts.

The order of operations is essential. Joining contract **prices** before calculating returns generates false jumps from differing delivery prices. Joining within-contract **returns** avoids treating the roll spread as a one-day capital loss. The paper cites an artificial −26.3% cotton return in a vendor continuous series as a warning. The resulting series represents futures price exposure, not a complete collateralized investment return including cash yield, fees, margin liquidity, and execution costs. Exact handling of holidays, unavailable open interest, and the weekly aggregation calendar is not specified in executable detail.

Use simple returns $R_t=(P_t-P_{t-1})/P_{t-1}$, not log returns. Data tickers for reconstruction are given in Appendix C; continuous futures returns are available from the corresponding author on request, rather than supplied as an accompanying public code archive in the PDF.

## Tail tests and estimators

For a heavy positive tail, $\Pr(X>u)\sim Cu^{-\alpha}$ with $\alpha>0$. The extreme-value shape is $\gamma=1/\alpha$. Positive $\gamma$ indicates a heavy tail, zero the Gumbel class, and negative $\gamma$ a finite upper endpoint. The usual generalized extreme-value **CDF** is $\exp[-(1+\gamma z)^{-1/\gamma}]$ on its support; the inequality direction displayed in the paper's equation (18) is inconsistent with that CDF form and should not be implemented as a survival function.

The authors first use generalized Hill (Beirlant–Vynckier–Teugels), moment (Dekkers–Einmahl–de Haan), and mixed-moment (Fraga Alves–Gomes–de Haan–Neves) estimators permitting either sign of $\gamma$. Only then do they use the more efficient positive-tail Hill estimator. Those generalized estimator algorithms are referenced rather than fully derived in the article; reproducing them requires the cited definitions, not treating all three as ordinary Hill estimates.

Order observations from largest to smallest, $X_1\ge\cdots\ge X_n$, with positive upper-tail threshold $X_{k+1}$. Then

$
\hat\gamma_H=\frac1k\sum_{j=1}^k\log\frac{X_j}{X_{k+1}},\quad
\hat\alpha=1/\hat\gamma_H,\quad
\hat C=\frac{k}{n}X_{k+1}^{\hat\alpha}.
$

For exceedance probability $p$, the positive-tail quantile is

$
\hat q_H(p)=X_{k+1}\left(\frac{k}{np}\right)^{\hat\gamma_H}.
$

For a long position's downside risk, analyze positive losses $-R$ rather than feeding negative returns into logarithms. Simple-return losses are bounded at 100% when price remains nonnegative; an unbounded Pareto loss model can only be an approximation away from the endpoint.

The general quantile estimator in equation (24) permits finite-endpoint behavior. Writing $h=k/(np)$ and $g=\hat\gamma_G$, it is

$
\hat q_G(p)=X_{k+1}+X_{k+1}(h^g-1)
\frac{\hat\gamma_H}{g\min\{1,1/|1-g|\}}.
$

Use the continuous limit $(h^g-1)/g\to\log h$ at $g=0$. The paper's chosen general estimator is mixed moment, with qualitatively similar results from the others. Do not claim the Hill/general estimators coincide for arbitrary negative shape parameters.

Full-sample threshold choices are $k=50$ for monthly spot and $k=75$ for weekly futures, approximately 5.4% and 4.2% of observations. The authors select relatively stable regions of Hill plots, which are not reproduced in the article. This judgment is an unreported reproducibility input. Standard errors and intervals use 10,000 fixed-block bootstrap replications, with block length $n^{1/3}$. Rounding, end-block handling, seeds, and precise interval convention are not supplied; record them in any implementation.

## What the tests actually establish

Table 2 uses approximately one-sided 5% cutoffs of $\pm1.6$ for the estimated shape divided by bootstrap standard error. For monthly spot data, thin tails are rejected in five of eight series by generalized Hill and mixed moment, and four by the moment estimator. For weekly futures the corresponding counts are three, three, and two. No series significantly rejects heavy-tailedness in favor of a nonpositive shape, but that is weaker than establishing a positive index in every series.

Live cattle's weekly estimates are −0.108, −0.064, and −0.018 for the three general estimators, with standard errors 0.15, 0.10, and 0.07. Wheat is also weak. Orange juice's weekly estimates are positive and significant across methods, approximately 0.307, 0.297, and 0.320. The abstract's overall heavy-tail conclusion should therefore be read alongside this heterogeneity.

Conditional on Hill's positive-tail approximation, Table 3 estimates monthly spot right-tail $\alpha$ at 2.88 for corn, 2.57 cotton, 2.94 oats, 2.59 soybeans, 3.14 wheat, 2.93 cattle, 1.95 oranges, and 2.36 sugar. Weekly futures estimates are respectively 3.79, 3.06, 3.40, 3.30, 3.20, 3.93, 2.85, and 3.63. Oranges/OJ have particularly heavy estimated upper tails. Cattle's positive Hill estimate does not resolve the general estimators' failure to reject thin tails; Hill is constrained to that model class.

Both scale and shape determine risk. Comparing only $\alpha$ can rank actual quantiles incorrectly. Scale constants in Table 3 assume percentage return units: inserting 25 for a 25% wheat jump is consistent with that table, whereas inserting 0.25 with the unchanged scale is not.

## Risk magnitudes and confidence intervals

Table 4 uses the general estimator for monthly downside and Hill for upside. Corn's 0.25% monthly downside quantile is 26.79% (95% interval 21.39%–36.57%), while its upside quantile is 37.59% (28.47%–50.01%). Oranges' 1% upside quantile is 84.61% (65.27%–108.60%); at 0.25% it is 172.37% (111.73%–259.72%). These wide intervals are economically important. A small tail probability does not make its estimated magnitude precise.

Selected weekly futures results from Table 5 are:

| Commodity | Downside 0.25% | Downside 0.05% | Upside 0.25% | Upside 0.05% |
|---|---:|---:|---:|---:|
| Corn | 11.19% | 15.09% | 13.62% | 20.82% |
| Wheat | 10.55% | 14.21% | 14.98% | 24.75% |
| Live cattle | 7.09% | 9.88% | 7.65% | 11.52% |
| Orange juice | 12.40% | 15.98% | 19.50% | 34.32% |
| Sugar | 14.33% | 17.63% | 18.90% | 29.43% |

OJ's 0.05% upside interval is 25.03%–49.07%; cattle's downside interval is 6.95%–18.35%. Rare tail estimates can have markedly asymmetric uncertainty. At 52 observations yearly, $p=0.0025$ and $0.0005$ correspond to mean waiting times around 7.7 and 38.5 years under a stable frequency interpretation. They do not mean an event is guaranteed once per career or cannot cluster.

For wheat, the authors illustrate $\Pr(R>25\%)\approx14.63\times25^{-3.20}\approx4.84\times10^{-4}$, implying about 2,065 weeks between exceedances on average. This is extrapolation from a fitted tail, not a directly observed 40-year frequency. Horizon conversion by square-root-of-time is inappropriate for an extreme-tail quantile; the paper discusses an approximate $4^{1/\alpha}$ tail scaling, with assumptions, rather than $\sqrt4$. Dependence and compounding can invalidate naive scaling.

## Rolling forecast experiment

Backtesting forecasts each next observation from a trailing window, counts exceedances separately for each tail, and applies Kupiec unconditional-coverage tests at 5%. Monthly windows have 360 returns and use the most extreme 1/12 of observations, approximately 30 per tail. Weekly windows have 520 returns and use 5%, or 26 observations. These differ from the full-sample thresholds above. Re-estimate parameters at each step; using full-sample indices would leak future data.

Compare normal, general-EVT, and Hill/power-law forecasts at probabilities 1%, 0.5%, and 0.25%. The most extreme full-sample weekly quantile, 0.05%, is **not** directly validated at that level by these tables. The paper does not provide an independence-of-exceedances test or a joint conditional-coverage test, so successful unconditional coverage does not establish calibrated clustering dynamics.

For monthly right tails, Table 6 reports average exceedance counts at 0.25% of 11.4 under normality, 4.6 under general EVT, and 2.0 under Hill, against an expected 1.7. Seven of eight normal-model coverage tests reject, compared with one general-EVT and zero Hill tests. At 0.5%, Hill gives 3.2 versus 3.3 expected. For monthly downside, Hill can be conservative: counts are 1.8 and 0.4 at 0.5% and 0.25%, below expected 3.3 and 1.7.

For weekly right tails, Table 7's 0.25% average counts are 13.1 normal, 5.4 general EVT, and 2.6 Hill, versus 3.1 expected. Weekly downside counts are 10.8, 7.8, and 3.5. Hill has no rejected coverage tests at 0.5% or 0.25% in either weekly tail, but has five rejected downside tests at 1%. The method performs best farther into the tail; it is not uniformly calibrated across all thresholds.

There is an unresolved accounting detail in the monthly experiment. Applying the stated 360-observation window to Table 1's cleaned sample sizes implies fewer test observations than Table 6's average expected counts appear to use. The PDF does not fully explain calendar alignment and exclusion handling in that calculation. A reconstruction should reconcile actual eligible forecast dates with the displayed expected counts rather than force agreement by adding observations. A separate prose passage mistakenly calls Table 7 weekly “spot” returns; its heading, sample, and construction identify futures.

## Limits and implementation priorities

The theoretical result depends on near-zero productivity and a static perishable-good model; it does not establish that speculation, storage, climate change, or financialization has no influence. Empirical tails assume enough stability across very long histories for extrapolation. Modern risk conditions can differ from the 1928–2014 or 1979–2012 samples. Bootstrap uncertainty cannot protect against structural breaks or an incorrect extrapolation class.

For replication, preserve contract identities, open interest, last-trading dates, original observation calendars, exclusion flags, return units, thresholds, and separate upside/downside transformations. Audit the largest observations against raw contracts before estimating a tail. Report both general-index tests and Hill estimates, and compare forecast coverage at each probability rather than only selecting favorable results. Portfolio applications additionally require tail dependence across commodities; the paper does not estimate a multivariate optimal allocation or demonstrate that its univariate tails imply reliable diversification in crises.
