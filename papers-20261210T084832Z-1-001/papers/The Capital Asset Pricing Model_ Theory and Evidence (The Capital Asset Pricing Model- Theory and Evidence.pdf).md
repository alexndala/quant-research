# The Capital Asset Pricing Model: Theory and Evidence

Eugene F. Fama and Kenneth R. French. *Journal of Economic Perspectives* 18(3), Summer 2004, pp. 25–46. [Source PDF](<../../Finance/The Capital Asset Pricing Model- Theory and Evidence.pdf>). All 22 supplied pages, footnotes and three figures were inspected. PDF page numbers below correspond to journal page number minus 24. This is a critical review with updated empirical illustrations, not a report of contemporary post-2004 factor performance.

## Why this matters

A covariance measure can be useful without being a complete model of expected returns. Market beta describes sensitivity to market movements. The CAPM makes the stronger equilibrium claim that beta alone explains expected-return differences. Fama and French argue that the evidence is poor enough to make common applications unreliable: a passive value or low-beta tilt can look like managerial skill, and the same misspecification can distort an estimated cost of equity.

The paper's central logical link is between asset pricing and portfolio efficiency. CAPM tests ask whether a proposed market portfolio is mean–variance efficient relative to the assets used in the test. If another feasible combination offers a better risk/return tradeoff, the market proxy's betas do not fully price that opportunity set. This provides a coherent interpretation of cross-sectional regressions, time-series alphas and joint tests rather than treating them as unrelated empirical techniques.

The review does not conclude that every rejection proves investor irrationality. A failed model can omit relevant risks, use a poor market proxy, or fail because of behavioral pricing. Those explanations differ, but none makes a demonstrably unsuccessful proxy automatically adequate for a practical application using the same proxy.

## From Markowitz to an equilibrium restriction

The starting investor selects a one-period portfolio caring only about its mean and variance. An efficient risky portfolio minimizes variance at a given expected return and lies on the upper branch of the minimum-variance frontier. Efficiency in this sense is a property of the joint return distribution and available constraints, not a synonym for good realized returns in one year.

Sharpe–Lintner add agreement about the true joint distribution and unrestricted borrowing/lending at a common risk-free rate. Combining a risky portfolio with a riskless asset creates a straight line in expected-return/standard-deviation space. The best such line is tangent to the risky frontier, giving a single risky tangency portfolio. Investors differ in how much they borrow or lend, but all hold that same risky portfolio.

Market clearing identifies it as the value-weighted market portfolio: the aggregate weights must equal the outstanding market values of assets. This is where an algebraic efficiency condition becomes an equilibrium asset-pricing statement. Without market clearing and the assumptions identifying the efficient portfolio, a regression beta does not by itself generate the CAPM.

For a minimum-variance portfolio $M$, expected asset returns satisfy

$
E[R_i]=E[R_{ZM}]+\beta_{iM}(E[R_M]-E[R_{ZM}]),\qquad \beta_{iM}=\frac{\operatorname{Cov}(R_i,R_M)}{\operatorname{Var}(R_M)}.
$

Here $R_{ZM}$ is the return on a portfolio uncorrelated with $M$. The equation states linearity in beta relative to the efficient portfolio. Sharpe–Lintner's additional risk-free trading assumption pins $E[R_{ZM}]=R_f$, producing

$
E[R_i]-R_f=\beta_{iM}(E[R_M]-R_f).
$

The zero-beta asset need not itself be riskless. Its covariance with the market is zero, so it makes no marginal covariance-risk contribution in the market portfolio. The equality of its expected return with the risk-free rate is an equilibrium implication of the model's trading assumptions, not a statement that every zero-beta payoff has no standalone variance.

## What beta measures and what Black changes

Beta is both a regression slope and normalized covariance risk. If market weights are $w_i$, then

$
\operatorname{Var}(R_M)=\sum_iw_i\operatorname{Cov}(R_i,R_M),\qquad \sum_iw_i\beta_{iM}=1.
$

The second identity follows from the first and is a useful implementation check. Beta measures how the asset contributes to market risk relative to the average contribution. It does not equal total volatility, and a volatile idiosyncratic payoff need not have a large beta.

Black's version removes risk-free borrowing/lending but permits unrestricted short sales of risky assets. The market remains efficient, and the general zero-beta relation holds. It requires a positive expected premium for beta but does not require the intercept to equal the Treasury-bill return. A relation flatter than Sharpe–Lintner predicts can therefore be consistent with Black.

If both unrestricted riskless trading and unrestricted short selling are removed, combining individual efficient portfolios need not produce an efficient market portfolio. The familiar beta equation no longer follows automatically. This is not a minor numerical adjustment to a beta premium: a condition needed for the equilibrium restriction has changed.

Figure 1, PDF page 3, depicts the risky frontier and tangency construction. It is a theoretical opportunity diagram, not an empirical estimate of the frontier. The authors retain the framework as an introduction to portfolio theory while rejecting its common empirical use as a sufficient expected-return model.

## Three implications and two families of tests

The review separates linearity and sufficiency of beta, a positive beta premium, and the Sharpe–Lintner-specific intercept/slope restrictions. A model can pass one and fail another. In particular, evidence that the slope is positive does not prove that beta exhausts expected-return variation.

A cross-sectional test regresses average returns on estimated betas. Sharpe–Lintner predicts an intercept equal to the risk-free return and a slope equal to the market excess return. Additional predetermined characteristics test whether beta is sufficient. If a price ratio or size adds explanatory power, that rejects sufficiency relative to the specified market proxy, even if the estimated beta slope is too noisy to distinguish from zero.

Two early difficulties are measurement error in estimated security betas and correlated cross-sectional residuals. Grouping assets into diversified portfolios can improve beta precision. Sorting on estimated beta helps retain a range of exposures, although grouping can reduce information and power. The return and beta of a portfolio are weighted averages of constituent returns and betas; this linearity is why a valid individual-security restriction also applies to portfolios.

Fama–MacBeth regressions estimate the cross section separately each month and use the time series of estimated coefficients for inference. Schematically,

$
R_{i,t}=\gamma_{0,t}+\gamma_{1,t}\widehat\beta_i+\gamma_{2,t}Z_i+u_{i,t}.
$

Average $\gamma_{1,t}$ tests the beta premium and average $\gamma_{2,t}$ tests incremental information in characteristic $Z$. Variation across months incorporates the effect of contemporaneous residual co-movement on coefficient estimates. It does not automatically eliminate generated-regressor error, time-varying betas or serial dependence in the coefficient series. Those issues require separate treatment in a new implementation.

The time-series approach estimates

$
R_{i,t}-R_{f,t}=\alpha_i+\beta_{iM}(R_{M,t}-R_{f,t})+\varepsilon_{i,t}.
$

The Sharpe–Lintner restriction is $\alpha_i=0$ for all test assets. An alpha is the mean excess return left after the specified beta benchmark. It is not a model-free measure of skill. The choice of test assets matters: sorting on a characteristic associated with model failure can reveal inefficiency missed by a more limited collection of portfolios.

The review explains the Gibbons–Ross–Shanken joint intercept test economically: optimally combining the market proxy and test assets constructs a candidate tangency portfolio, and the statistic asks whether it improves reliably on the market proxy's opportunity line. The paper does not print a full implementation formula or all distributional assumptions for that finite-sample test. Its mention of an exact small-sample test should not be generalized to arbitrary fat-tailed, autocorrelated or conditional returns without checking the original test's assumptions.

## Updated beta-sort illustration: design

Figure 2 updates the early evidence. Each December, estimate a preranking beta for eligible CRSP stocks using between two and five years of preceding monthly returns, as available. The included exchanges are NYSE from 1928, AMEX from 1963 and NASDAQ from 1972, with the study ending in 2003. Securities need December market equity and ordinary-common-equity status; ADRs, REITs and other excluded security types are not treated as ordinary common stocks.

Sort into ten beta portfolios, value weight them, and hold the resulting groups for the next twelve months. Repeat annually from 1928 through 2003. The result is 912 monthly portfolio returns. Estimate postranking beta by regressing each portfolio's full 1928–2003 return series on the CRSP value-weight US common-stock market return. The average one-month Treasury-bill rate and average market excess return define the predicted CAPM line.

The distinction between preranking and postranking beta is essential. Preranking estimates use historical information to form the portfolios. Full-sample postranking estimates characterize exposures after formation for the figure. Using full-sample stock betas to form the portfolios would introduce look-ahead and change the experiment. The test is not a trading rule that knows its final beta estimates in advance.

The source does not publish every data-cleaning decision, security-code mapping, delisting-return convention, beta-regression treatment of missing observations or exact mechanics of value-weight updates within the annual holding period. It supplies a substantial formation design but not a turnkey reproducibility package. These remaining choices should be logged rather than inferred to have no effect.

## Beta-sort results and their interpretation

The lowest-beta portfolio earns an annualized average monthly return of 11.1% against a CAPM prediction of 8.3%. The highest-beta portfolio earns 13.7% against a prediction of 16.8%. The endpoint gaps are therefore approximately +2.8 and −3.1 percentage points per year. These are differences in annualized arithmetic monthly means, not necessarily compound annual wealth-growth differences.

The actual relation is flatter than the Sharpe–Lintner line. Low-beta assets produce positive intercepts and high-beta assets negative intercepts under that benchmark. The evidence still looks roughly linear in Figure 2, so it does not by itself reject every Black zero-beta specification. The later price-ratio results are what challenge the common prediction that beta alone suffices.

Early tests adding squared beta and residual variance often failed to find incremental explanatory power. That initially supported market-proxy efficiency under the weaker Black model. A failure to reject on those specific additional variables was not proof that no other portfolio grouping could expose inefficiency. The subsequent anomaly literature changed the test assets and conditioning information rather than simply repeating the same low-power test indefinitely.

## Why price ratios and size challenge beta sufficiency

The review summarizes evidence on earnings-to-price, market equity, debt-to-equity and book-to-market. These variables predict returns beyond market beta in the cited studies. Price ratios are natural diagnostic variables because price depends on both expected cash flows and discount rates. Scaling price by an accounting quantity partly removes arbitrary units while potentially exposing expected-return information.

That argument is not a theorem that every cheap stock is mispriced. A low price may reflect high discount rates, low expected cash flows or investor error. Ratios also overlap mechanically because they share price in the denominator. The empirical question is whether their return patterns remain unexplained by the proposed pricing model; the causal explanation is a separate question.

International evidence on value effects reduces the concern that the US result is a single-sample artifact. The review cites Japanese and European studies and tests in twelve non-US major markets and emerging markets. It does not supply a new harmonized international data pipeline here. Independent confirmation across samples strengthens the descriptive challenge but does not remove all specification search, publication or measurement concerns.

## Book-to-market illustration: a more demanding test

Figure 3 uses ten value-weight portfolios from July 1963 through December 2003, or 486 months. Formation is at the end of June of year $t$. Rank on book equity for fiscal years ending in calendar year $t-1$, divided by December $t-1$ market equity. Using a lagged fiscal year and June formation separates accounting measurement from the holding period.

Book equity is stockholders' equity plus balance-sheet deferred taxes and investment tax credit when available, minus preferred stock. Preferred stock is measured using redemption value, then liquidation value, then par value in that priority order. Stockholders' equity uses reported values when available; otherwise common equity plus preferred par, then assets minus liabilities. Data come from Compustat and Moody's manuals, while returns and market equity come from CRSP.

Stocks require positive prior-year book equity and both December and June market equity. The universe includes NYSE and AMEX from 1963 and NASDAQ from 1972, restricted to ordinary common equity. Annual decile breakpoints use NYSE stocks in June, rather than the pooled exchange distribution. Apply those breakpoints to the full eligible universe. Using all-exchange breakpoints could give a quite different allocation when NASDAQ contains many smaller firms.

Returns rise almost monotonically from 10.1% for the lowest book-to-market decile to 16.7% for the highest. The growth endpoint has beta 1.09; the value endpoint beta 0.98. The high-return portfolio therefore does not have higher market beta. Reported CAPM predictions are 11.8% and 11.2%, implying endpoint gaps of approximately −1.7 and +5.5 percentage points annually.

There is an arithmetic inconsistency in the article's explanatory paragraph on PDF page 18, confirmed visually. It calls 11.3% the average *market premium* while giving a 5.8% risk-free rate, the above betas and predictions. Those predictions instead imply a premium near 5.5%, consistent with 11.3% being the market's total average return. For example, $5.8\%+0.98(5.5\%)\approx11.2\%$. Using an 11.3% excess premium would yield about 16.9%, not the printed 11.2%. This note flags the conflict rather than propagating it as a valid calibration.

At that roughly 5.5% premium, matching the observed endpoint means through beta alone would require betas near 0.78 and 1.98. The authors regard changes from 1.09 and 0.98 to those values under a plausible alternate market proxy as unlikely. This is an economic assessment of the size of the required correction, not a proof that no conceivable true-market portfolio exists.

## Multifactor alternatives and what they do not settle

The ICAPM extends preferences beyond current payoff mean and variance to covariances with future investment opportunities, consumption prices and labor income. An efficient portfolio can then require several priced covariance dimensions. The market may be multifactor efficient without being sufficient in a one-beta model.

The Fama–French three-factor specification is

$
E[R_i]-R_f=\beta_{iM}(E[R_M]-R_f)+\beta_{is}E[SMB]+\beta_{ih}E[HML].
$

SMB is a diversified small-minus-big return and HML a high-minus-low book-to-market return. The corresponding time-series regression adds both factors to the market excess return and again asks whether intercepts are zero. These are regression factor loadings, not simply the firm's observed size or book-to-market ratio inserted as coefficients.

For 1927–2003 the paper reports annual average premiums of 8.3% for market excess return, 3.6% for SMB and 5.0% for HML. Their annual standard deviations are 21.0%, 14.6% and 14.2%; means are respectively 3.5, 2.1 and 3.1 standard errors from zero. These belong to a different sample than the 1963–2003 book-to-market figure. Substituting the 8.3% long-sample premium into that figure's shorter-sample predicted line would mix periods.

The three-factor model captures many size/value and related price-ratio patterns that CAPM misses, but its empirical construction does not identify the underlying economic state variables. The authors argue that diversified factors can be useful without literally mimicking each state variable. Behavioral researchers instead interpret some of the premiums as correlated mispricing. Return covariance evidence alone does not settle that dispute.

Momentum remains a major failure of both CAPM and the three-factor model in this review. Adding a winner-minus-loser factor can help benchmark manager returns or isolate information effects. The authors distinguish this short-lived return pattern from a persistent cost-of-capital premium; the choice of factors should reflect the application rather than treating every historical predictor as a permanent discount-rate component.

## Joint hypotheses, market proxies and estimation uncertainty

Roll's critique is that the true aggregate market—including relevant nonfinancial assets—is unobservable, so empirical tests use imperfect proxies. A US stock index may exclude international securities, bonds, property, consumer durables or human capital. Tests consequently assess the efficiency of the proxy relative to observed test assets, not all imaginable wealth.

Fama and French take a pragmatic position: a reasonable efficient proxy would still be useful, but the standard proxies in applications are the same ones rejected by the tests. Invoking an unseen better market does not make an unsuccessful observed proxy adequate. Expanding the proxy or adding global stocks has not, in the cited evidence, eliminated the major value patterns.

The joint-hypothesis problem also prevents identifying mispricing from alpha alone. A high expected cash flow at a given price implies a higher expected return whether the price was rationally set or irrationally set. A characteristic predicting returns beyond a model can therefore expose missing risk or pricing error. The review rejects CAPM sufficiency without claiming that its evidence uniquely selects one explanation of market behavior.

Even a correctly specified model would face substantial input uncertainty. The 1927–2003 market premium estimate of 8.3% has standard error 2.4%, producing a two-standard-error range of 3.5%–13.1%. Multiplying that uncertain premium by a noisy security beta can create wide cost-of-equity uncertainty. Multifactor models also have imprecisely estimated premiums; replacing CAPM does not eliminate estimation risk.

## Deriving the flat-beta alpha pattern

A useful algebraic consequence, derived here from the review's zero-beta equation, explains why early Sharpe–Lintner rejections could coexist with Black's model. Suppose the true expected-return relation uses zero-beta mean $z=E[R_{ZM}]$:

$
E[R_i]=z+\beta_i(E[R_M]-z).
$

Subtract the risk-free benchmark and then subtract $\beta_i(E[R_M]-R_f)$. The resulting Sharpe–Lintner alpha is

$
\alpha_i=(1-\beta_i)(z-R_f).
$

If the zero-beta mean exceeds the risk-free rate, assets below beta one have positive alpha and assets above one have negative alpha. This is precisely a flatter security market line. The pattern can arise without stock-picking skill and without violating a linear zero-beta relation. But it cannot rescue a one-beta relation when portfolios with similar betas systematically have very different expected returns, as in the book-to-market illustration.

This derivation also clarifies what a free-intercept cross-sectional regression tests. Allowing its intercept to differ from $R_f$ relaxes Sharpe–Lintner toward a Black-type restriction; it does not eliminate the requirement that additional characteristics have zero incremental pricing information. One should not compare the free-intercept fit of one model with the constrained fit of another without stating which theoretical restrictions changed.

For portfolio evaluation, an apparently favorable intercept could reflect this benchmark mismatch, omitted size/value exposure, or skill. The model does not identify the source by the sign of alpha. A regression adding HML may reduce a value manager's intercept, but that reduction says the manager shares a systematic historical return pattern; deciding whether that pattern is rational compensation or mispricing remains a joint-hypothesis question.

A related diagnostic separates exposure estimation from premium estimation. Multiplying an observed beta by the historical market premium imposes a pricing relation. Estimating the cross-sectional beta price freely asks whether the data support that relation. If the fitted slope differs from the market premium, reporting the fitted slope as a CAPM premium would conceal the rejected restriction. Both quantities can be reported, but they answer different questions and carry different estimation errors.

The portfolio experiments also show why the test-asset menu is part of the empirical design. A beta sort deliberately spans market covariance risk. A book-to-market sort deliberately exposes return patterns the covariance ranking may not span. Passing the first while failing the second is an economically interpretable model failure, rather than a reason to discard the second test because it was not organized by the proposed model's own sufficient statistic.

## Reproduction boundary and practical use

A reproduction should reconstruct the two portfolio experiments separately, preserving their exchange start dates, accounting lags, NYSE-only book-to-market breakpoints, value weighting and distinction between formation betas and evaluation betas. Report annualized monthly means as such. Inspect the missing-data and delisting conventions, and reconcile the printed market-premium inconsistency before comparing predicted lines. No transaction-cost or portfolio-capacity model is part of these efficiency illustrations.

For a new model comparison, report the test assets, market proxy, factor construction, estimation periods, joint-alpha statistic and assumptions. A model that fits beta-sorted portfolios but fails characteristic-sorted portfolios has not passed a universal pricing test. For manager evaluation, distinguish a systematic exposure's expected return from selection skill; for cost of capital, distinguish historical sample means from forward-looking estimates.

The durable contribution is the chain from equilibrium assumptions to portfolio efficiency to empirical restrictions and application error. Beta remains a useful covariance statistic. Treating it as the only priced risk requires evidence that the chosen benchmark can support that role, and the review's historical tests show substantial failures under common implementations.
