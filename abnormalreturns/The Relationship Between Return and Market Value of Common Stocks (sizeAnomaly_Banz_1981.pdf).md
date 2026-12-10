# The Relationship Between Return and Market Value of Common Stocks

Rolf W. Banz, Journal of Financial Economics 9 (1981), pp. 3-18. Source: [sizeAnomaly_Banz_1981.pdf](../../Finance/sizeAnomaly_Banz_1981.pdf). Sixteen PDF pages. Central pointers: Sections 2-3 for methods and sample; Table 1 for cross-sectional coefficients; Figures 1-2 for nonlinearity; Table 3 for beta-adjusted long-short portfolio returns. The source includes historical terminology and OCR damage; results below retain the original units and sample definitions.

## Why this matters

Banz finds that very small NYSE firms earned higher average returns than a CAPM beta adjustment explains. The strongest effect is concentrated in the smallest stocks, rather than a linear premium applying uniformly across firm sizes. The contribution is evidence of a pricing-model specification problem and a demonstration that a fitted linear size coefficient is not an adequate description of the observed return pattern.

The paper does not identify size as a causal risk factor, prove market inefficiency, or demonstrate a tradeable net-of-cost arbitrage. Its title uses market value of equity, not accounting assets or the stock's price alone. The distinction matters for constructing a replication signal.

## Sample, timing, and market proxies

The underlying data are monthly CRSP returns, prices, and shares outstanding for common stocks quoted on the NYSE for at least five years between 1926 and 1975. Market value is price times shares outstanding; in the regressions it is represented as market proportion, with equivalent relative-size normalization. The grouped pricing tests report 1936-1975, after the two five-year estimation stages; the simpler portfolio-return exercise reports 1931-1975.

The five-year listing condition is part of the original sample definition. A modern replication must implement it explicitly and separately assess any selection introduced by requiring adequate history. The article states that monthly portfolio rebalancing includes stocks delisted during the five-year holding interval, so the initially specified number of names need not remain constant. It does not provide a modern detailed delisting-return replacement convention, which should not be invented as part of the original method.

Three market proxies are used: CRSP value-weighted stocks, CRSP equally weighted stocks, and a broader value-weighted combination of stocks plus corporate and government bonds. Bond data come from Ibbotson-Sinquefield; stock and bond market values determine annually updated aggregate weights. The broader proxy still excludes real estate, foreign assets, and other wealth. Commercial-paper returns proxy the risk-free rate, with reported monthly mean 0.0026 and standard deviation 0.0021 over 1926-1975.

Comparing proxies addresses sensitivity to the market index, not the impossibility of observing the complete theoretical market portfolio. Rejection relative to these proxies remains a joint test of the pricing model and its empirical implementation.

## Pricing specification and interpretation

The working cross-sectional model is

$
E[R_i]=\gamma_0+\gamma_1\beta_i+\gamma_2z_i,\qquad
z_i=\frac{\phi_i-\phi_m}{\phi_m}.
$

Here $\phi_i$ is equity market value or the equivalent market proportion, and $\phi_m$ is its cross-sectional average. $\gamma_0$ is the zero-beta return, $\gamma_1$ the beta premium, and $\gamma_2$ the coefficient on relative size. A negative $\gamma_2$ means larger firms have lower expected return holding beta fixed. Setting $\gamma_2=0$ reduces the specification to a zero-beta CAPM relation.

For each month, regress realized returns on an intercept, estimated beta, and relative size. Coefficient series are then averaged over time. OLS and GLS variants differ in treatment of cross-sectional residual variance. Grouping securities reduces beta measurement error but sacrifices individual-stock information.

The coefficients can also be understood as returns on minimum-variance portfolios with specified exposures. The size coefficient corresponds to a zero-investment, zero-beta portfolio with normalized size exposure. This gives an economic meaning to the regression coefficient but does not imply that its sign or magnitude is an immediately implementable small-cap strategy return.

## Two-stage sorting and beta correction

Stocks are first assigned to five similar-population size groups, then each size group is divided into five beta groups, producing twenty-five portfolios. The first five years estimate individual-stock betas; the next five years re-estimate the betas and residual variances of the resulting portfolios. Prices and shares at the ends of the relevant five-year intervals establish market proportions. The portfolio formation is updated annually, and cross-sectional pricing regressions run monthly.

An additional Black-Scholes correction regresses the coefficient-return series on market excess return. The theoretical betas of the zero-beta, unit-beta, and size-coefficient portfolios are zero, one, and zero, respectively. Their actual estimated betas may depart from those targets. Correcting the intercepts avoids interpreting unintended market exposure as a pricing premium.

The paper finds especially large deviations for the stock-and-bond market proxy, where typical stock betas are between two and three. For the full sample the reported actual beta of the zero-beta coefficient portfolio is 0.45, the unit-beta coefficient portfolio 0.75, and the size portfolio about 0.01. This makes the beta correction substantive, not a cosmetic extra regression.

Banz discusses an individual-security errors-in-variables method but does not use it for the final results: its dependence on estimated residual variance creates problems when the underlying one-factor return model is incomplete. Beta noise correlated with size can contaminate the size coefficient. The grouped design reduces this concern without establishing that it has disappeared.

## Cross-sectional results and nonlinearity

Table 1's broader-market GLS specification gives a monthly size coefficient of -0.00052 for 1936-1975, with $t=-2.92$. That is -5.2 basis points per unit of the paper's relative-size regressor, not a small-minus-big portfolio return. The two twenty-year subperiod estimates are -0.00043, $t=-2.12$, and -0.00062, $t=-2.09$.

The zero-beta excess return in the full sample is 0.00450 per month, $t=2.76$. The difference between the estimated beta premium and the market excess return is -0.00092, $t=-1.00$. These estimates illustrate departures from the simplest Sharpe-Lintner implementation as well as the size relation.

With the equally and value-weighted stock indices, the full-sample size coefficients are both approximately -0.00044, compared with -0.00052 for the broader proxy. The qualitative size finding is therefore not unique to the broader index. Reported OLS and GLS results are similar. Dropping five portfolios and reversing the order of beta/size grouping do not materially overturn the finding.

Figures 1-2 show that small-stock portfolio residuals remain systematically positive after the linear size regression and are especially large after beta-only adjustment. The use of a logarithmic size axis does not turn the relation into a log-linear law. The author explicitly says that taking log market proportion does not remove the nonlinearity.

Table 2 removes the smallest five portfolios. With the equally weighted index the full-sample coefficient is -0.00044, $t=-2.42$, for twenty-five portfolios and -0.00043, $t=-2.54$, for the remaining twenty. Similar fitted slopes do not mean the economic relation is linear: a coefficient can remain stable while residual plots reveal that a particular tail of the cross-section is poorly described.

## Direct portfolio experiment

To avoid relying entirely on the linear size specification or a fitted covariance matrix, Banz forms equal-dollar, equally weighted portfolios of the smallest, median, and largest firms at the beginning of a year. He examines ten, twenty, and fifty names per portfolio, holds the selected groups for five years, and rebalances monthly. Return differences are regressed on market excess returns to adjust differences in beta.

The three spreads are small minus large, small minus median, and median minus large. Table 3 uses the CRSP value-weighted market index and interprets regression intercepts as zero-beta spread returns. These are historical beta-adjusted returns, not riskless profits.

For 1931-1975, small-minus-large monthly intercepts are 1.52%, 1.48%, and 1.01% for ten, twenty, and fifty names, with $t$ statistics 2.99, 3.53, and 3.07. Small-minus-median intercepts are 1.30%, 1.24%, and 0.89%, with $t=2.90$, 3.56, and 3.64. Median-minus-large returns are much smaller: approximately 0.21%, 0.24%, and 0.12%, with $t=1.06$, 1.41, and 0.85.

The ten-name small-minus-large monthly figure corresponds to the paper's approximately 19.8% annualized calculation using compounding. It is not a reported geometric growth rate of a funded investable strategy. The returns vary sharply over time: the ten-name spread is 5.89% monthly in 1931-1935 but negative in 1946-1950 and 1951-1955. A positive full-period mean therefore does not establish a stable premium in every holding period.

Small-stock portfolios have substantially higher residual risk and poorer diversification than large-stock portfolios of the same count. The fifty largest firms account for more than one quarter of NYSE equity market value, so a value-weighted index naturally explains their returns better. The reported spreads omit transaction costs, bid-ask effects, shorting costs, financing constraints, and capacity. No live-trading profitability claim follows from their size.

## Explanation and replication limits

Banz cannot determine whether equity size itself is priced or is a proxy for omitted factors. An information-based conjecture is that small firms are less known, some investors exclude them because of estimation uncertainty, and limited investor participation raises required returns. The paper labels this conjectural; it does not estimate information coverage, investor participation, or a structural premium.

The discussion cites contemporary work on earnings-price and book-market relations. Those historical statements should not be silently updated into a later multifactor interpretation. The paper predates many later corrections and does not implement them. Its own central warning is that an omitted size relation can contaminate CAPM-based efficiency tests.

Exact replication requires the historical CRSP vintage, bond-index and outstanding-value series, commercial-paper data, and the detailed Black-Scholes grouping implementation cited externally. The article gives the timing structure and portfolio counts but not all modern data-cleaning decisions or source code. Its strong result is a nonlinear historical size-return pattern after the stated beta adjustments. The causal explanation and attainable after-cost premium remain unresolved.
