# A Review of Merton’s Model of the Firm’s Capital Structure with its Wide Applications

Suresh Sundaresan. *Annual Review of Financial Economics*, volume 5, 2013. DOI: 10.1146/annurev-financial-110112-120923. The supplied typeset file uses provisional page numbers 5.1–5.21. [Source PDF](<../../Finance/Mertonreviewcapstructure_Sundaresan_2013.pdf>). All 21 pages, two figures, the table and references were inspected. Page references below use PDF pages, which match the suffix of those provisional page numbers.

## Why this matters

Structural credit models connect the value of a firm's operating assets to equity, debt, default and financing decisions. Their central insight is that limited liability gives equity holders an option: they receive the upside after creditors are paid and can surrender the assets when repayment is unattractive. That option makes credit spreads and capital structure parts of one problem rather than unrelated valuation inputs.

This review traces how the original option-pricing framework is enriched to address facts it cannot explain by itself: meaningful short-term credit spreads, relatively conservative leverage, cash holdings alongside debt, renegotiation, financing/investment interactions, macroeconomic risk and contingent bank capital. Its contribution is a structured synthesis, not a new estimated model or a new backtest.

The distinction between a valuation framework and a complete capital-structure theory is essential. Merton's frictionless baseline values claims for a specified debt contract. Optimal leverage requires a reason that financing changes total firm value, such as tax benefits, distress costs or agency effects. One cannot infer an optimal debt ratio merely by applying the equity-as-call formula.

## Scope and a warning about the supplied equations

The review concentrates on structural models of optimal capital structure. It explicitly excludes a comprehensive treatment of reduced-form default models and most stochastic-interest-rate structural models. Later sections often summarize mechanisms and comparative statics without enough numerical inputs to reconstruct each cited paper. Those omissions are stated below rather than filled with guessed parameter values.

Visual inspection finds apparent typesetting errors in several baseline formulas. On page 3 the riskless-debt-minus-put expression omits face value $B$ multiplying the unit discount bond. On page 4 Equation 4 takes the logarithm of a debt price without the normalization needed to express a spread; the printed normal-CDF integral also has an incorrect lower limit. On page 6 the displayed equity expression appears to insert an extra tax-rate factor in a coefficient. These issues exist in the rendered PDF, not merely its extracted text.

This note gives internally consistent formulas derived from the article's stated terminal payoffs and value identities, and labels the corrections. It does not attribute those corrected literal expressions to an unseen erratum. The payoff representation, normal-tail signs and units should be used as replication safeguards.

## Merton baseline: assets, assumptions and payoffs

Section 1 starts with frictionless capital markets: no taxes or transaction costs, continuous trading, unrestricted short sales and borrowing/lending at the same known rate. The term structure is flat with rate $r$, and the unit riskless discount bond is $P(t,T)=e^{-r(T-t)}$. Firm value is initially positive and follows a diffusion. Capital structure does not change total value in the baseline.

The review writes the risk-neutral asset process as

$
dV_t=V_t[(r-\delta)dt+\sigma dW_t^Q],
$

where $\delta$ is a constant payout yield and $\sigma$ is asset volatility. Unlike the Money Doctors paper, $\sigma$ here is a standard-deviation parameter; instantaneous return variance is $\sigma^2dt$. The baseline liability is one zero-coupon debt claim with face value $B$ due at $T$. There is no default before maturity and no bankruptcy deadweight loss. Creditors take the assets if $V_T<B$; otherwise they receive $B$.

Thus the terminal claims are

$
D_T=\min(V_T,B)=B-(B-V_T)^+,\qquad E_T=(V_T-B)^+.
$

Debt is a riskless repayment claim minus a put, while equity is a call. This is a payoff identity, independent of a particular calibration. Limited liability is what makes the option interpretation possible. A model with coupons, intermediate default, liquidation costs or renegotiation changes the payoff problem and cannot retain every European-option formula unchanged.

Let $\tau=T-t$ and define

$
d_1=\frac{\ln(V_t/B)+(r-\delta+\sigma^2/2)\tau}{\sigma\sqrt{\tau}},\qquad d_2=d_1-\sigma\sqrt{\tau}.
$

With $N$ the standard normal CDF, the claim values implied by the stated maturity payoffs are

$
E_t=V_te^{-\delta\tau}N(d_1)-Be^{-r\tau}N(d_2),
$

$
D_t=V_te^{-\delta\tau}N(-d_1)+Be^{-r\tau}N(d_2)=Be^{-r\tau}-\operatorname{Put}_{BS}.
$

The factor $B$ in the final expression is necessary because $P(t,T)$ prices one unit, not the entire face amount. When $\delta=0$, the two terminal claims sum to $V_t$. With positive payouts, their values sum to the prepaid value $V_te^{-\delta\tau}$; interim distributions must also be allocated and included before claiming that all securityholder wealth equals the full asset value. A numerical model must not lose those cash flows by combining a positive payout yield with an unqualified terminal-claim identity.

## Spreads and default probabilities

Define the debt's continuously compounded yield by $D_t=Be^{-y\tau}$. The correct normalized credit spread is therefore

$
s=y-r=-\frac{1}{\tau}\ln\left(\frac{D_t}{Be^{-r\tau}}\right).
$

This follows immediately from the yield definition and corrects the dimensional problem in the supplied Equation 4. A price difference from the riskless bond is the put value in currency units; a yield spread is a logarithmic price-ratio transformation in annual rate units. They are related but not equal quantities.

Risk-neutral maturity default probability is $p_Q=N(-d_2)$. For a physical asset drift $\mu-\delta$, define

$
d_2^P=\frac{\ln(V_t/B)+(\mu-\delta-\sigma^2/2)\tau}{\sigma\sqrt{\tau}},\qquad p_P=N(-d_2^P).
$

The review gives the transformation

$
p_Q=N\left[N^{-1}(p_P)+\frac{\mu-r}{\sigma}\sqrt{\tau}\right].
$

If $\mu>r$, risk-neutral default probability exceeds physical probability for otherwise fixed inputs. Substituting $r$ for the physical drift and then calling the resulting number a real-world default frequency would mix pricing and forecasting. KMV's expected-default-frequency approach also uses empirical default information and is not identical to interpreting the raw Merton normal tail as an EDF.

The review separately describes discounted recovery conditional on default. It should not be confused with the unconditional put loss or an unweighted average accounting recovery. Recovery, default probability and the states in which losses occur jointly determine a price. They do not identify a spread through a universal probability-times-loss approximation across all maturities and risk premia.

## Reconstructing the valuation machinery

For a replicable baseline, specify $V_t,B,r,\delta,\sigma$ and $\tau$ in common units, calculate $d_1,d_2$, value the two payoffs and then calculate the normalized spread. Useful identities are $0\leq D_t\leq Be^{-r\tau}$, nonnegative equity, and the terminal payoff sum. With no payout, the security values must sum to assets. As time to maturity vanishes away from the default boundary, a solvent firm's diffusion-only default risk and short spread approach zero.

An independent pricing check can simulate terminal assets under the risk-neutral GBM and average discounted $\min(V_T,B)$ and $(V_T-B)^+$. This checks implementation of the closed form; it is not an empirical validation of GBM or firm-value observability. Under the physical measure, a separate drift is required for default forecasting.

In applications, asset value and asset volatility are usually latent while equity prices are observed. The review points to the option interpretation's role in equity-implied default measurement but does not provide a full inversion procedure, debt-aggregation rule, estimation window or calibration dataset. Any simultaneous estimation of assets and volatility from equity value and equity volatility would therefore be an added implementation step, to be documented rather than presented as this review's estimated procedure.

## Black–Cox: default becomes a stopping time

Section 1.1 adds safety covenants permitting creditors to take over when firm assets hit a boundary before contractual maturity. The review uses an exponentially specified boundary and gives a first-passage probability with two normal terms. Its form reflects the probability that the entire asset path crosses a barrier, not just that terminal assets are below face value. Equity becomes a barrier claim rather than a simple European call.

Covenants and restrictions on asset sales transfer value toward creditors under the stated contract comparison and can tighten issuance spreads. Seniority also affects claims differently. These are contractual changes to default rights and available actions, not mere changes in the observed leverage number.

For the perpetual specialization displayed on page 6, write $C$ for the continuous coupon and $V_B$ for the default barrier. Under the simplified no-payout setting used by that expression, the review gives

$
D(V)=\frac{C}{r}+\left(V_B-\frac{C}{r}\right)\left(\frac{V}{V_B}\right)^{-k},\qquad k=\frac{2r}{\sigma^2}.
$

The discounted state-price factor for eventually hitting the barrier is $q(V)=(V/V_B)^{-k}$. Debt is the riskless perpetuity plus a correction for the value lost at default. Equity value matching and smooth pasting yield

$
V_B=\frac{C}{r+\sigma^2/2}.
$

This is an endogenous equity-optimal default threshold for that specialization. It is not the face value of debt, a directly observed covenant in every firm, or a formula valid with arbitrary drift, payout and finite maturity. Those variants require their own characteristic exponents and boundary conditions.

The review also reproduces Merton's older perpetual coupon expression involving gamma and confluent hypergeometric functions, contrasting asset-sale/default assumptions. That is a different coupon-financing formulation. A reproduction should choose which cash-flow process and default policy it implements rather than mixing its special-function formula with the Black–Cox barrier formula.

## Leland: choosing the boundary and leverage separately

Section 1.2 adds a corporate tax rate, denoted $\tau_c$ here to avoid confusion with time to maturity, and proportional liquidation loss $a$. For the perpetual simplified setting, the total levered firm value is

$
F(V)=V+\frac{\tau_c C}{r}[1-q(V)]-aV_Bq(V).
$

The second term is the tax shield earned before default; the third is discounted expected liquidation loss. Debt at the barrier recovers $(1-a)V_B$, giving

$
D(V)=\frac{C}{r}+\left[(1-a)V_B-\frac{C}{r}\right]q(V).
$

Subtracting debt from total value yields the consistent equity expression

$
E(V)=V-\frac{(1-\tau_c)C}{r}+\left[\frac{(1-\tau_c)C}{r}-V_B\right]q(V).
$

This corrects the apparently extra tax factor in the supplied equity coefficient. It can be checked without relying on typography: at $V=V_B$, equity must be zero. The corrected coefficient satisfies that identity.

The solution is nested. For a given coupon, equity holders choose when to default; value matching and smooth pasting give

$
V_B(C)=\frac{(1-\tau_c)C}{r+\sigma^2/2}.
$

At issuance, choose the coupon or debt structure to maximize total firm value after substituting that endogenous default policy. Maximizing debt value alone, or varying $V_B$ independently while pretending it remains equity-optimal, solves a different problem. The review reports that Leland's unprotected-debt calibrations can imply leverage around 75%–95% at lower/moderate asset risk and around 50%–60% even for riskier cases with a 35% tax rate. These are cited model outcomes, not recommended targets or freshly estimated optimal ratios.

Protected debt with a positive-net-worth covenant can imply lower optimal leverage. More broadly, the very high leverage predicted by basic trade-off models motivates the later literature. This is evidence against taking one closed-form result as a complete description of financing behavior, not a failure of the underlying payoff identities.

## The empirical targets that force extensions

Section 2 lists several challenges: positive short-dated spreads that spike in crises, spreads larger than models calibrated to historical default/recovery data imply, leverage ratios that can be persistently low, frequent debt renegotiation, cash and credit lines alongside debt, and financing decisions made by agents with conflicting objectives. A single model need not explain all of them equally well.

The review uses crisis-era LIBOR–OIS spreads as a historical short-term example, contrasting a few basis points in ordinary conditions with more than 100 basis points in stress. It does not model that entire spread as pure corporate-default risk. Likewise, calibration to average historical default and recovery rates need not price losses in high-marginal-utility states correctly.

The article provides no new unified empirical estimation design with sample exclusions, fitted parameters, cost assumptions or out-of-sample validation. Its numerical claims are summaries of cited papers and illustrative historical exhibits. Reproducing those studies' quantitative fits requires their original methods and data, which the review does not restate in full.

## Jumps, information and liquidity

Section 3 relaxes the continuous-diffusion assumption. Downward jumps allow a solvent firm to cross the default boundary unexpectedly, producing meaningful near-term default risk and uncertain recovery. Hilberink–Rogers use one-sided Lévy jumps; Chen–Kou use a double-exponential jump specification. The review reports that jump risk can generate more realistic short-term spreads and lower debt use for high-operating-risk firms.

Incomplete accounting information is another route: investors do not observe the true asset value continuously, so default need not be predictable from their information even if the underlying value process is continuous. The reviewed Duffie–Lando formulation assumes equity is not traded, restricting its direct interpretation for public firms. Jump and information mechanisms can produce superficially similar spread behavior but require different estimation inputs.

Section 4 treats cash balances and loan commitments as parts of financing policy. Anderson–Carverhill jointly model cash, short-term borrowing, dividends and equity issuance with mean-reverting earnings. Cash policy depends on earnings and long-term debt, rather than being an independent exogenous reserve. Asvanunt–Broadie–Sundaresan emphasize contingent liquidity in bad states: credit lines can avoid some agency costs, indiscriminate liquidity injection and postponed distributions associated with carrying cash.

The latter comparison explicitly abstracts from future investment opportunities and repurchases. It is not an unconditional theorem that cash is inefficient. Whether cash or a credit line is preferable depends on commitment reliability, costs, incentives and the uses of liquidity included in the model. A cash value that lowers default risk can also change equity's default-option value, showing why financing instruments cannot be evaluated solely by their standalone cash yield.

## Dynamic leverage and adjustment policies

Section 5 explains why the option to change leverage later affects financing today. Fischer–Heinkel–Zechner obtain inaction bands with recapitalization costs, resembling inventory-control policies. Goldstein–Ju–Leland allow upward debt adjustment as earnings improve, with a default boundary below and refinancing boundary above the current state. Their scaling property means that multiplying firm size by $g$ scales coupons and boundaries by $g$; Figure 1 shows successive higher financing regimes along an asset path.

The direction of a leverage comparison is model-specific. The review says the Goldstein–Ju–Leland formulation produces higher leverage and spreads than its static counterpart, while later summarizing that dynamic models generally predict lower leverage than comparable static models. These statements should not be collapsed into a universal theorem. Adjustment opportunities, constraints and the chosen static comparator matter.

Titman–Tsyplakov jointly allow operating investment and financing adjustments, using numerical methods to address agency/distress interactions. Ju–Ou-Yang add mean-reverting interest rates and debt-maturity choice, with an illustrative optimal leverage of 35% under their parameters. The review does not give a parameter table or solver specifications for those examples. Matching them requires consulting the originals, not assigning the quoted leverage as a calibration input.

## Renegotiation and who controls distress

Section 6 broadens default beyond immediate liquidation. The 2008 Moody's table reports bankruptcies as 45.5% of issuer default accounts but 81.7% of dollar volume, distressed exchanges as 22.8% and 13.2%, and payment defaults as 31.7% and 5.2%. Dollar percentages have small rounding differences. The review also cites evidence that more than 90% of long-term private debt contracts are renegotiated before maturity, often for reasons other than distress. Contract renegotiation and default are therefore not interchangeable events.

Strategic debt-service models let borrowers offer creditors revised payments under the shadow of liquidation or reorganization. Creditors may accept less than the contractual amount because enforcing it destroys value. Bargaining can leave positive equity value when creditors have not been repaid in full, unlike the simple liquidation payoff.

Fan–Sundaresan's simplified threshold on page 13 is

$
V_B=\frac{(1-\tau_c)C}{r+\sigma^2/2}\frac{1}{1-\eta a},
$

where $\eta$ measures borrower bargaining power. Greater power can raise the reorganization threshold, inducing earlier renegotiation. At zero borrower power, the numerical boundary matches Leland's expression, but the economic event differs: restructuring versus liquidation. A formula match does not imply identical recovery rights or welfare.

The reviewed Chapter 11 models add exclusivity or grace periods, automatic stay and debt relief. Equity holders can choose distress strategically, and the equity-optimal boundary can differ from the first-best one. These are descriptions of models in the 2013 review, not current legal advice or a complete account of bankruptcy procedure.

## Agency, contingent bank capital and the macroeconomy

Section 7 brings operating decisions and hidden actions into the claim problem. Equity holders may increase asset risk after issuing debt or mistime investment to shift value away from creditors. Different models find different magnitudes of these costs. DeMarzo–Sannikov derive debt, equity and a credit line as parts of an incentive-compatible contract when outsiders cannot distinguish low cash flow caused by poor luck from diversion or insufficient effort. That is a security-design mechanism, not simply another exogenous liquidation haircut.

Section 8 compares contingent convertible bank-capital designs. Triggers based on accounting capital or asset value differ from triggers based on equity prices. Equity-price triggers can be circular because conversion itself changes equity value. Sundaresan–Wang's reviewed discrete-monitoring model requires no value transfer at conversion for unique equilibrium; the statement belongs to that specified model, not every conceivable CoCo contract. Other reviewed designs impose different assumptions, including par-valued deposits, perpetual debt or costless bankruptcy. The 2013 tax/regulatory observations are historical context and are not updated here.

Section 9 adds business-cycle states and investor preferences. Defaults become more likely in recessions, recovery can be lower and losses arrive when marginal utility is high. Figure 2 reproduces default/spread history and 1982–2008 recoveries, with a long-run Moody's mean recovery of 41.4%. Chen's mechanism combines cash-flow deterioration with state-dependent pricing of losses; Bhamra–Kuehn–Strebulaev link physical and risk-neutral probabilities in a representative-agent setting. Market leverage can be countercyclical even when newly chosen financing is more conservative in bad times, because asset-value declines change the denominator.

## First-passage implementation and boundary checks

The Black–Cox component can be made more explicit without conflating its boundary convention with Merton's terminal default. Let a barrier evolve as $H(u)=H(t)e^{g(u-t)}$ and let $x=\ln[V_t/H(t)]>0$. The relative log-distance process under the risk-neutral GBM has drift $m=r-\delta-g-\sigma^2/2$ and volatility $\sigma$. Reflection for a Brownian motion with drift then gives the probability of hitting the barrier within horizon $h$:

$
Q(\tau_B-t\leq h)=\Phi\left(\frac{-x-mh}{\sigma\sqrt h}\right)+e^{-2mx/\sigma^2}\Phi\left(\frac{-x+mh}{\sigma\sqrt h}\right).
$

This restates the review's two-normal-term construction with an explicitly defined forward barrier growth rate. It avoids a common sign mistake when a source instead describes the barrier using remaining maturity. Both terms matter: using only the terminal normal tail misses paths that hit the barrier and later recover. That distinction is exactly why a first-passage claim differs from a European maturity claim.

Several checks follow directly. At an already reached boundary, default is immediate; for $x>0$, the hitting probability tends to zero as $h$ tends to zero. It must lie between zero and one and increase with the horizon for a fixed process. A discretely monitored simulation generally misses some crossings between dates, so convergence to the continuously monitored analytical result requires refinement or a suitable Brownian-bridge correction. Using that simulation discrepancy as evidence that the closed form is wrong would confuse monitoring conventions.

In a numerical optimal-capital-structure solver, check the nested boundaries as well as prices. For the perpetual Leland specialization, evaluate equity at the proposed $V_B$ and its derivative there; value matching and smooth pasting require zero value and zero derivative. Then vary the coupon at issuance after recalculating the boundary. The liquidation fraction enters debt recovery and firm value, while the simplified equity-default threshold does not directly contain it. In the bargaining extension, the factor $1/(1-\eta a)$ changes that conclusion because control over restructuring changes the available payoff. Moving the liquidation parameter into the earlier threshold merely to make it “matter” would alter the model.

These checks are algebraic and numerical verification steps supported by the displayed model structure. They do not supply missing empirical parameter estimates, establish that actual firms follow the optimal stopping rule, or repair the review's limited descriptions of every cited extension. Their purpose is to make a clean benchmark implementation possible before a richer financing mechanism is introduced.

## Investment, implementation limits and research use

Section 10 integrates real investment options with financing. Growth opportunities can increase total firm value while reducing debt capacity because debt overhang discourages exercise and free-cash-flow benefits of debt shrink. Models with costly lumpy investment can also produce slow leverage adjustment even without financing transaction costs. This makes observed inaction insufficient by itself to identify a particular financing friction.

For implementation, use the corrected Merton and perpetual-boundary formulas as transparent benchmark modules, verify payoff accounting and then add only the mechanisms needed for the intended question. A jump model needs jump intensity and severity; a regime model needs transitions and state-dependent pricing; bargaining needs outside options and control rights; liquidity needs commitments and funding rules. The review does not provide one complete parameter set covering these extensions, and a combined implementation would be new modeling work.

The final research agenda emphasizes secured short-term funding, lender runs, multiple creditor classes and subordination of long-term unsecured claims. Calibrating a single-debt model only to average recoveries can miss these liability interactions. The enduring insight is that spreads, recoveries, default policy, investment and liability structure should be solved consistently. The review is a guide to choosing that structure and understanding its limits; it is not sufficient documentation to claim replication of every quantitative result in the literature it surveys.
