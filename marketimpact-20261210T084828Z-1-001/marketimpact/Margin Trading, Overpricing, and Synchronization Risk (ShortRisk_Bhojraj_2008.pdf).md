# Margin Trading, Overpricing, and Synchronization Risk

Sanjeev Bhojraj, Robert J. Bloomfield, and William B. Tayler, *Review of Financial Studies* 22(5), 2009, pp. 2059–2085; advance publication May 7, 2008; DOI 10.1093/rfs/hhn045. [Source PDF](<../../Finance/ShortRisk_Bhojraj_2008.pdf>). The complete 27-page article, equilibrium appendix, and participant instructions were read. Page references use journal pagination.

## Why this matters

Greater short-selling capacity can lower the equilibrium price while making actual convergence to that price slower. A trader who shorts a known overvaluation can be liquidated if other informed traders keep buying before they eventually sell. Bhojraj, Bloomfield, and Tayler isolate this coordination problem in laboratory markets with a known terminal payoff and perfectly predictable outside demand.

The contribution is experimental evidence about the path toward equilibrium. It is not evidence that restricting short sales necessarily improves real markets. The design removes fundamental uncertainty and exogenous noise-trader uncertainty; remaining uncertainty concerns other human traders' behavior. The authors argue that margin calls make correcting their temporary front-running strategy risky, allowing transient overpricing to persist through repeated markets.

Two experiments compare different capital endowments and equity-to-assets requirements. The second uses experienced participants and zero initial shares so that shorting is necessary in both treatments. The evidence is strongest for larger deviations from each treatment's equilibrium and persistent hump-shaped price paths, not for a universal increase in time-averaged absolute price levels when leverage becomes easier.

## Market mechanism and accounting

There are $N$ strategic human traders and a deterministic sentiment robot. An asset pays known liquidating value $V$ at the end of a finite, common-knowledge trading interval. Each human starts with cash $C_0$, shares $Q_0$, and no debt. Borrowing cash and shares is allowed only where the margin requirement permits it; the theoretical borrowing rate is zero.

The robot buys $N$ shares per model period for $T$ periods. A computerized specialist absorbs every imbalance and adjusts price according to cumulative net purchases:

$
P_t=V+k\sum_{i=0}^{N}\sum_{s\leq t}q_{i,s},\qquad k=1/N.
$

Thus aggregate buying of $N$ shares raises price by one laboratory dollar. This is permanent linear impact imposed by the mechanism, not an estimated impact curve or an equilibrium competitive dealer quote. The theoretical discussion executes infinitesimal order pieces in random sequence; the laboratory implementation uses integer prices and one-share button orders.

For a participant, assets are cash plus the marked value of owned shares; liabilities are cash debt plus the marked value of borrowed shares sold short. Equity is assets less liabilities, and the margin ratio is equity/assets. Purchased shares use available cash before debt; sales dispose of owned shares before creating a short. A sufficiently adverse price move can violate the maintenance ratio and trigger forced liquidation to a higher restoration ratio. This distinction between maintenance and restoration thresholds is essential for reproducing risk exposure.

The specialist has unlimited resources and need not satisfy human participants' margin restrictions. It is consequently able to take the other side of trades that constrained humans cannot absorb. Dealer competition, capital limits, stock-loan availability, and endogenous spreads are absent.

## Equilibrium and the coordination mechanism

The paper defines a symmetric competitive equilibrium in which all humans follow the same strategy and no additional feasible trade offers positive expected profit after observing prices. With a deterministic final payoff and known stopping time, backward induction gives a flat equilibrium price at $V+d^*$, provided initial capital permits the opening adjustment. If aggregate arbitrage capital can fully absorb robot demand, $d^*=0$; otherwise the terminal margin constraint supports a positive wedge.

With no borrowing or shorting, each trader can sell at most its endowed inventory net of any initial purchases. In the model's normalized price units,

$
d^*=\max(0,T-Q_0),\qquad P^*=V+d^*.
$

Participants initially buy enough to establish the equilibrium wedge, then sell at the rate required to offset robot purchases. Appendix A's printed expression for the price in this case is inconsistent with its own numerical examples; the expression above separates the wedge from the price correctly. The appendix also mistakenly calls the robot a seller in one sentence; the experimental instructions and design clearly specify buying.

For the binding-margin case with sufficient initial cash and no owned shares remaining at the close, Appendix A constructs terminal equity and cash assets as

$
E_T(d)=C_0+Q_0(V+d)+\tfrac12d^2,
$

$
A_T(d)=C_0+T(V+d)-d(V+d/2).
$

Solve $E_T(d)/A_T(d)=R^*$ and use the feasible nonnegative wedge. The opening purchases occur along the impact ramp at average price $V+d/2$, while subsequent sales occur at $V+d$. Transaction fees and integer-price implementation mean the continuous benchmark and exact simulator need not match to the last dollar. For the first experiment's low-endowment loose-margin treatment the continuous equation gives approximately 3.8; the article uses an integer wedge of four. For the second experiment's tight treatment it reports a wedge of thirty-five.

Appendix A's separate sufficient-capital formula uses $[C_0+Q_0V]/[C_0+Q_0V+TV]$. This is not identical to terminal marked accounting for every nonzero inventory case. A simulator should check actual holdings, debt, and cash directly, rather than use that shortcut as a universally exact margin identity. The stated benchmark prices below are nevertheless the article's experimental comparison targets.

The disequilibrium alternative is to buy early, let robot demand raise the price, and sell late. Collectively this can produce more human profit than the competitive equilibrium, at the robot's expense. Individually a trader can gain by selling a little before others. Without shorting, earlier sales mainly risk missing additional gains; with shorting, selling too early can create actual mark-to-market losses and a forced buyback before terminal correction. Competition therefore need not unravel delayed selling equally fast under all financing rules.

This is an explanation of learning and coordination outside the benchmark equilibrium. The article does not estimate a structural learning law or prove a general comparative-static theorem that every relaxation of margin raises synchronization risk. More borrowing capacity also increases loss-absorption capacity; the net effect depends on the positions required by the treatment's equilibrium.

## Experiment 1: complete design

Four cohorts of nine Cornell graduate and undergraduate students, primarily MBA, engineering, and physics students, participated in approximately ninety-minute sessions. Each cohort traded twenty-four securities: six repetitions of each cell in a $2\times2$ design. Treatment order follows a balanced Latin square. There are 96 markets, but only four independently interacting cohorts; treating every order or trader-second as an independent experimental unit would exaggerate precision.

Each security pays laboratory \$500 after ninety seconds. The robot buys nine shares each second for eighty seconds, beginning five seconds after opening and ending five seconds before closing. Market price is

$
P=500+\operatorname{INT}(\text{cumulative imbalance}/9),
$

where imbalance includes human and robot purchases less sales. The INT operator truncates fractions. A trader buys at market price plus laboratory \$1 and sells at market price minus laboratory \$1, producing a two-dollar round-trip spread. These fees are present in the experiment even though the preceding idealized theoretical mechanism abstracts from transaction costs.

All humans receive laboratory \$45,000 cash per security. Initial inventory is either ten or ninety shares. Tight treatment requires equity/assets of one and disallows borrowing and shorts. Loose treatment requires at least 0.60; if a price move breaches that threshold, the computer liquidates enough to restore 0.80.

| Treatment | Initial shares | Maintenance ratio | Benchmark price | Main financing feature |
|---|---:|---:|---:|---|
| 90T | 90 | 1.00 | 500 | Inventory can absorb robot demand |
| 90L | 90 | 0.60 | 500 | Ample initial resources, little margin risk |
| 10T | 10 | 1.00 | 570 | No shorts, positive equilibrium wedge |
| 10L | 10 | 0.60 | 504 | Extensive shorting needed to enforce low price |

Four practice securities precede paid trading. Instructions state the terminal payoff, robot flow, impact rule, positions, margin restrictions, and payoff direction. The screen shows current price, own and aggregate volume, holdings, debt/cash, equity, realized/unrealized gains, and the equity ratio. Price and volume charts can aggregate from one to twenty seconds.

Participants are told that gains raise their cash payment and losses lower it, with a minimum payment of USD \$5 and an expected average near USD \$25. They are not told the exact laboratory-dollar conversion formula, to avoid signaling expected profits. This preserves monotonic incentives but prevents complete reconstruction of monetary risk preferences. Other participants' gains do not affect their payment.

## Outcome measurement and first experiment results

The main path statistic is the trapezoidal integral of the difference from the benchmark, divided by trading duration. On a 0.1-second grid,

$
\bar d=\frac1{H}\sum_{r=1}^{H/0.1}\frac{0.1}{2}
[f(t_{r-1})+f(t_r)],\qquad f(t)=P(t)-P^*(t).
$

Here $H=90$ seconds in experiment one. The text initially calls this an absolute deviation, but the reported statistic is signed: 10T has negative entries. Tables and results should therefore be reproduced with signed differences, while absolute distance can be added as a separately labeled diagnostic. The low-inventory tight benchmark ramps from 500 to 570 during the first ten seconds to reflect a laboratory processing limit of about sixty trades per second. A flat benchmark from the first instant would change its path loss.

Table 1's signed deviations, in laboratory price units averaged over time, are:

| Treatment | Repetition 1 | Repetition 6 | All six mean |
|---|---:|---:|---:|
| 90T | 21.08 | 9.70 | 13.01 |
| 90L | 22.18 | 2.71 | 9.26 |
| 10T | −20.95 | −0.52 | −6.49 |
| 10L | 36.58 | 27.47 | 32.36 |

Figure 1 confirms persistently high opening and intermediate prices in 10L, while 10T approaches its much higher equilibrium price. Thus better convergence need not mean closer proximity to fundamental value: a market can learn a constrained equilibrium that remains seventy dollars above liquidation value.

A repeated-measures ANOVA includes cohort, inventory, margin, repetition, and interactions. The inventory-by-margin interaction is significant at $p=0.01$, supporting the special persistence of low-inventory loose-margin errors. The overall repetition effect is $p=0.06$. Within-treatment movement has reported $p=0.396$ in 10L, $0.006$ in 10T, $0.051$ in 90L, and $0.111$ in 90T. The final-repetition comparison of 10L with the other settings has $p<0.001$.

The prose swaps some percentage convergence labels. From the table, 90L falls from 22.18 to 2.71, about 88%; 90T falls from 21.08 to 9.70, about 54%; the absolute 10T discrepancy falls about 98%. The low-inventory loose case improves only about 25%. These arithmetic comparisons do not supply new significance tests.

Table 2 reports profit deviations from equilibrium per trader per second: average values are 10.00 in 90T, 7.29 in 90L, −8.63 in 10T, and 22.90 in 10L. The prose makes the equilibrium adjustment explicit, despite table captions describing winnings more generically. In 10T, equilibrium profit is about laboratory \$35 per trader-second, so a negative entry denotes earning less than that benchmark, not necessarily an actual loss. In 10L the profit excess changes only from 23.30 to 19.78 across repetitions; in 90L it falls from 19.48 to 1.28.

Closing prices in 10L remain higher than predicted. Only one-quarter of participants finish near the permitted 0.60 equity ratio, half below 0.67, and one-quarter never end with a short position. This could reflect caution, misunderstanding, or incomplete capital deployment rather than the proposed timing mechanism alone. Experiment two addresses that concern through experienced participants and a more forgiving equilibrium financing cushion.

## Experiment 2: experienced traders and obligatory shorts

The same participants return. They receive laboratory \$15,000 cash and no shares; both treatments therefore require short selling to offset robot purchases. There are six repetitions of each of two treatments across four cohorts, or 48 reported markets, with balanced treatment order and one practice market. Other balanced, unreported markets are acknowledged in a footnote, leaving their full content unavailable for replication.

Trading lasts eighty seconds. Robot purchases begin at second ten, continue for fifty seconds, and cease at second sixty, leaving twenty seconds for correction. The rest of the price-impact and payoff environment remains comparable.

| Treatment | Maintenance ratio | Forced-restoration ratio | Benchmark price |
|---|---:|---:|---:|
| 0T | 2/3 | 5/6 | 535 |
| 0L | 1/3 | 2/3 | 500 |

Use the fractional or four-decimal values in Appendix C, not only the rounded 0.66/0.33 prose. One sentence refers to an equity ratio of “37.5”; in context the capital-cushion statement concerns 37.5%, not a dimensionless ratio of 37.5. A program should not encode that sentence literally.

Table 3 reports signed equilibrium deviations of 40.81 initially and 23.17 finally in 0L, with mean 30.82. The tight treatment is near equilibrium from the start: 3.32 initially, 5.33 finally, mean 4.86. The margin main effect has $F=141.04$ and reported $p<0.01$; the margin-by-repetition interaction has $F=10.15$. Printed $p=0.00$ entries are rounding, not zero probabilities. Changes over the final three loose-treatment repetitions are not significant, $p=0.27$.

Figure 2 shows the loose treatment's sharper early hump, often peaking above the tight treatment, and prices returning much closer to the benchmark after robot flow ends. It does not imply that every point of the loose path exceeds the tight path. In fact the benchmarks differ by thirty-five dollars. A 30.82 deviation above 500 versus 4.86 above 535 is not evidence that the loose treatment has the higher mean price. The article's claims about peak overpricing, path instability, and distance from equilibrium should be kept distinct.

Profit deviations in Table 4 average laboratory \$20.45 per trader-second in 0L and \$1.59 in 0T. The loose sequence declines from 28.14 to 13.93; the last-three repetition trend has $p=0.56$. The profit margin effect is $F=164.27$, reported $p<0.01$. These payoffs include the experimental dealer mechanism and cannot be interpreted as attainable live arbitrage returns.

## Replication limits and implications

The article supplies unusually useful participant instructions, exact robot timing, endowments, maintenance and restoration rules, benchmark calculations, repeated-treatment structure, and numerical outcome tables. It does not supply participant-level time-stamped orders, the executable trading engine, exact network scheduling and forced-liquidation priority, the complete payoff conversion formula, or fully reproducible randomization files. A reimplementation can reproduce the environment and analysis plan, but cannot reconstruct the original human price paths from the PDF alone.

The design identifies treatment effects in a small, stable laboratory environment. Margin permission changes both the capacity to ride rising prices and the exposure involved in early correction, so mediation exclusively through fear of forced liquidation is not separately estimated. Loss aversion and ordinary downside-risk aversion remain competing interpretations. Six repetitions cannot establish permanent failure to converge, and returning participants do not provide an independent population replication.

For quantitative strategy design, the useful implication is to separate terminal mispricing from a trade's funding path. Even certain terminal convergence can be untradeable at a proposed position size if interim mark-to-market losses force exit. The experiment further shows why other informed traders can initially worsen that path by exploiting predictable demand. Translating the result to real markets requires adding uncertain fundamentals, changing investor flow, stock-loan frictions, dealer competition, and realistic financing. Those additions are not estimated in this study, and the evidence does not by itself justify a general policy conclusion that tighter margin always reduces bubbles.
