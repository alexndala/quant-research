# The Economics of High-Frequency Trading: Taking Stock

Albert J. Menkveld, *Annual Review of Financial Economics* 8 (2016), pp. 1–24. First published online 8 September 2016. DOI: 10.1146/annurev-financial-121415-033010. [Source PDF](<../../Finance/HighFrequency_Menkveld_2016.pdf>). The PDF contains the complete review and references plus a volume contents page. Page references below match the article's printed pages.

## Why this matters

High-frequency trading is not one economic activity. The same speed technology can support competitive market making, connect fragmented venues, anticipate a slow institutional order, or pick off a stale quote after public news. Aggregating all those actions into one HFT participation measure can conceal opposing effects on investors' execution costs and incentives to acquire information.

Menkveld's contribution is an evidence-weighted organization of the literature around seven economic mechanisms. For each, he compares model assumptions with empirical findings, rather than counting favorable and unfavorable studies as interchangeable votes. The review's overall judgment is that HFT benefits probably outweigh costs, with room for better market design. That is the author's synthesis of evidence available in 2016, not a new causal estimate of aggregate welfare and not a statement about every subsequent market.

For a quantitative researcher, the organizing question is what a fast trader is doing at each point in an execution: supplying liquidity, transferring inventory, processing public information, or trading ahead of a detectable sequence of child orders. The answer determines which cost statistic and identification strategy can test the mechanism.

## Population, market structure, and basic distinctions

The review describes HFTs as very fast proprietary algorithmic traders, typically managing small, short-lived positions and limited overnight inventory. It acknowledges that no universally accepted formal definition exists. Algorithmic traders are a broader group: an institution splitting a large parent order algorithmically is not necessarily an HFT.

The taxonomy distinguishes high-frequency market makers, who post passive limit orders, from high-frequency bandits, who aggressively execute against stale quotes. Other traders are the remaining participants. These are economic roles rather than a guarantee that every firm belongs permanently to one exclusive category. Empirical identification depends on the underlying account labels or behavioral classifications.

A continuous limit-order market maintains outstanding buy and sell quotes. An incoming executable order trades against the best compatible quote, subject to the venue's priority rules. An unexecuted order joins the book. Fast cancellation can protect a market maker from adverse selection after news; fast aggressive execution can impose that same adverse selection on an existing quote.

The classic Glosten–Milgrom intuition is a useful baseline. A competitive risk-neutral intermediary sets prices conditional on the information in incoming trade direction. Better-informed traders earn at the expense of less-informed traders, and the spread compensates for that expected adverse selection. Faster processing of public information can narrow the intermediary's informational disadvantage. But speed advantages can also transfer surplus away from slower traders who would otherwise provide liquidity themselves.

The review does not provide one structural model nesting every channel. Table 1, page 7, instead maps thirty theoretical papers by endogenous market-making and aggressive roles, endogenous outside trading and information acquisition, fragmentation, dynamics, analytical results, and outcomes for liquidity, volatility, and welfare. A checkmark denotes a model feature or analyzed outcome; it does not mean that outcome is always beneficial. The differences in model closure explain many apparently conflicting conclusions.

## Historical cost evidence and its limits

Figure 2 combines estimates from several sources for U.S. equities in 2001 and 2011:

| Cost measure | 2001 | 2011 | Decline calculated from displayed values |
|---|---:|---:|---:|
| Effective spread | 20 bp | 7 bp | 65% |
| Retail commission | 43 bp | 20 bp | Approximately 53% |
| Institutional implementation shortfall | 50 bp | 9 bp | 82% |
| Institutional commission | 15 bp | 6 bp | 60% |

The figure assumes an average stock price of \$30 and retail order size of \$6,000. The institutional shortfall series refers to an order of approximately \$695,000. Effective spreads and retail commissions come from Angel, Harris, and Spatt; institutional shortfall from Frazzini; institutional commissions from Cappon. They are not four outcomes from a single harmonized experiment.

The quote-to-trade ratio increased from about 2 to 20. HFT participation grew from largely absent to roughly half of trades by the end of the decade. Aggregate dollar volume approximately doubled; the figure expresses volume in February 2016 dollars.

Those facts are consistent with cheaper electronic intermediation, but simultaneous changes in technology, competition, venue entry, regulation, and investor behavior prevent a clean attribution to HFT alone. The author explicitly recognizes that a different electronic design might have produced even lower costs. More volume also need not mean proportionately more reallocation between ultimate investors: additional intermediate transfers can inflate reported volume without changing the end-user transfer.

Implementation shortfall, quoted spreads, and commissions measure different things. A small investor may execute through one market order, whereas a large institution accumulates impact and timing costs over many child trades. A favorable quoted spread can coexist with expensive parent-order execution. Combining the statistics without accounting for their conventions can double-count costs or miss the mechanism of interest.

## Channel 1: information processing and speed dispersion in limit-order markets

The theory separates three cases. A better-informed market maker can quote more accurately and accept more inventory because uncertainty about future order flow or value is lower. A trader who can merely act faster than others can instead drive slower liquidity suppliers out or worsen the prices they are willing to post. When fast traders have both informational and action advantages, the net effect depends on which friction dominates.

Aït-Sahalia and Sağlam's inventory model gives the market maker improved ability to predict the sign of future market orders. Because its spread is fixed by assumption, improved liquidity appears through depth rather than a narrower spread. Goettler, Parlour, and Rajan allow agents to choose market or limit orders in a dynamic book; relatively low-private-value agents become market makers, and their improved information can increase liquidity.

Bernales introduces fast and slow agents into a dynamic book and obtains reduced realized gains from trade as slow agents face adverse selection. Hoffmann shows that fast cancellation after news can make other traders post less aggressive quotes. These are failures of slow traders' opportunity to earn liquidity compensation, not simply a claim that every observed spread must rise.

Jovanovic and Menkveld distinguish useful intermediation of common-value news from a private information advantage that adds adverse selection. A fast intermediary can bridge an early seller and later buyer, updating quotes as public news arrives between them. If the intermediary instead sees information unavailable even to the later buyer, it can reduce gains from trade. Thus a lower average spread alone does not establish higher total welfare: outsiders may lose the ability to supply liquidity profitably.

The empirical evidence is generally supportive of market making. The NYSE automation event studied by Hendershott, Jones, and Menkveld is used to identify a causal effect of algorithmic trading on lower spreads and adverse-selection costs. A Canadian fee change supplies another event. Studies with identified HFT accounts show more passive provision when spreads are wide and aggressive taking when spreads are narrow. Colocation events often improve spreads, depth, or price discovery, though those dimensions need not all improve together.

Several numerical findings describe the relevant speed and information scale. About 20% of trades cluster within a millisecond in the cited nanosecond analysis. Hasbrouck and Saar report approximately 60% of cancellations followed by resubmission within 100 milliseconds; the review reports that 49% are at one or zero milliseconds. Their median stock has daily averages of 26,862 limit-order submissions, 24,015 cancellations, and 2,482 market orders. These are descriptions of a particular underlying sample, not thresholds defining HFT universally.

HFTs account for an estimated 60–80% of information in quote updates in the reviewed price-discovery analysis. An early-access macroannouncement study finds most index-futures price discovery within 0.2 seconds after recipients see information two seconds before its official release. Direct exchange feeds lead consolidated public feeds by milliseconds. Together these findings support rapid information processing, while also showing why feed choice and timestamp alignment matter to empirical classification.

The review concludes that fast traders are both quick to act and well informed. Colocation evidence and one calibrated entry model suggest a moderately positive net effect. It does not report a single universal welfare gain in basis points that can be transferred to every security or institution.

## Channel 2: predation and anticipation of large orders

A large trader's demand can be predictable without being immediately elastic. A distressed seller may need to complete a sale regardless of price; another trader can initially sell in the same direction and later buy back, worsening the distressed seller's execution. If the large order is informed, detecting its early child orders lets a fast trader infer the information and trade before the remaining order is complete.

The strategic response matters. An informed institution that expects back-running may trade less aggressively, delay execution, or avoid acquiring costly information. Price discovery can consequently slow even if the HFT's own trades move in the eventual permanent-price direction. Short-run informational trading by a fast intermediary does not automatically imply that its presence improves long-run information production.

The reviewed execution models also permit both leaning against and trading with a large order. Small-position traders can initially absorb its inventory pressure, then change behavior as they learn or manage their own positions. The sign of contemporaneous HFT order flow therefore cannot establish predation on its own.

Hirschey finds that HFT aggressive flow in a given second predicts other traders' aggressive flow over the following thirty seconds. His analysis considers alternatives such as quicker reaction to news, outsiders following the HFT, and account misclassification. The finding supports anticipation, but prediction alone would otherwise be consistent with common public information.

Parent-order studies report that HFTs initially trade against large institutional orders and eventually trade with long-lasting ones. Van Kervel and Menkveld distinguish closing the initial inventory from opening a position in the institution's direction. They find behavior exceeding simple inventory liquidation, profitable to the HFT and associated with higher institutional execution costs for informed orders. This is stronger evidence for back-running than a raw positive correlation in signed flows.

A speed-upgrade study finds no statistically clear change in institutional costs, but emphasizes low power: the change in HFT activity is small and institutional shortfall is noisy. Failure to reject an effect is not evidence that execution cost is identically unaffected. The review's synthesis is that HFTs mostly supply liquidity to institutions, with predation a particular concern for extremely large, long-lived orders rather than a universal description of every interaction.

## Channel 3: races after public news

Suppose public news raises value while an old ask remains in the book. The market maker tries to cancel or update it, while an aggressive trader tries to buy before the update. Whoever reaches the matching engine first determines whether the maker is adversely selected. This is a race over public information, not necessarily superior fundamental research.

A compact explanatory representation is

$
L_{\mathrm{race}}=\lambda\,\Pr(\tau_b<\tau_m)\,E[\ell\mid\tau_b<\tau_m],
$

where $\lambda$ is the event rate, $\tau_b$ and $\tau_m$ are bandit and maker arrival times, and $\ell$ is the stale-quote loss. This notation summarizes the mechanism; it is not an estimated equation printed by Menkveld. Competitive makers must recover expected adverse-selection and technology costs through trading terms. Privately profitable speed investment can therefore be socially wasteful when it primarily redistributes the same stale-quote rent.

Budish, Cramton, and Shim argue that continuous-time priority creates this arms race and that frequent discrete batch auctions sharply reduce the advantage of tiny speed differences. The review reports an order-of-magnitude reduction in speed-investment benefit in that model, not a universal measured reduction in all trading costs.

Fragmentation extends the mechanism. An order execution in one venue can reveal information before an institution's messages reach other venues. Random communication latency prevents perfectly simultaneous arrival, allowing fast cross-market reactions. That can reduce the original analyst's information rents and incentive to acquire information.

Faster exchange processing has competing effects. It can expose more maker quotes to races that would otherwise have been filled by uninformed orders already in transit. It can also let makers refresh more often. Menkveld and Zoican find spread effects depend on the ratio of news to liquidity traders. Li's auction-frequency model adds endogenous entry of informed traders: less frequent batches can reduce their profits, cause exit, and raise the surviving traders' rents. Batch design cannot be assessed solely by suppressing one race while holding every other equilibrium margin fixed.

Empirical studies find persistent aggressive and passive HFT roles, adverse selection on stale quotes, and gross profits concentrated among the fastest liquidity suppliers. A 250-millisecond minimum quote life reduced adverse-selection costs for other traders without changing the average spread in the cited study. This is compatible with offsetting changes in which traders post or undercut quotes. Studies of exchange speed upgrades find mixed spread effects, broadly consistent with the theory's competing channels.

The policy implication is targeted rather than categorical: distinguish the value of timely execution and information updating from expenditure to win a priority contest. The review does not deliver an optimal universal batching interval, quote-life requirement, or latency floor.

## Channel 4: connecting fragmented markets and its failure mode

Fast cross-market arbitrage can connect buyers in one venue with sellers in another. Figure 5, page 15, shows a trader selling passively in one Dutch equity book and rapidly buying in three other books to close the position. Specializing in connectivity can save each end-user the cost of maintaining every venue connection.

This supports venue entry, lower fees, stronger quote competition, and innovation. Menkveld's earlier entry evidence finds lower spreads after a new venue appears, but only once a large HFT becomes active on both entrant and incumbent. The timing is consistent with the connection mechanism, rather than venue count alone guaranteeing integration.

The same dependence creates fragility. If reselling opportunities suddenly vanish, an intermediary holding inventory may try to pass it to other intermediaries. Rapid interdealer turnover can then increase volume while prices fall. A large seller might interpret that volume as deep end-user demand and accelerate its order, amplifying the decline.

The review connects this mechanism to Flash Crash evidence: arbitrage reportedly broke down about one minute before the crash, HFT participation rose during the steep decline, and fragmented securities were especially exposed. Delayed data feeds and intermarket sweep orders are additional pieces of the account. These observations are consistent with the model; they are not a unique causal decomposition proving that every proposed explanation is resolved.

Venue competition can itself create inefficient speed differentiation. Pagnotta and Philippon show that the fastest venue can overinvest and the slowest underinvest to soften competition and cultivate distinct customers. Lower explicit fees do not exhaust the welfare accounting when technology spending and resilience also change.

## Channel 5: quote flickering

Fast quote changes need not be manipulation. In models where competitors easily observe and undercut one another, a pure deterministic quote can invite immediate displacement. Randomizing participation and prices can form a mixed-strategy equilibrium and produce short-lived quotes.

The reviewed models differ on the welfare effect of additional makers. Baruch and Glosten obtain diminishing rents as competition grows. Jovanovic and Menkveld include a small quote-submission cost and find that entry beyond two HFTs can increase outsider costs through an uninternalized message-cost externality. The cost structure and equilibrium concept matter.

The evidence is suggestive. The cited quote-spike study finds that 74% of U.S. securities experience at least one episodic burst per year. Another study reports that quotes canceled within 100 milliseconds peaked at an average 61.8 per minute in 2014 within its 2007–2015 sample. These are different statistics and samples, not a common calibrated flickering parameter.

Hasbrouck's diagnostic compares $256$ times the variance of 50-millisecond quote returns with the variance of 12.8-second quote returns. The ratio rises from 2.90 in 2001 to 3.16 in 2011, versus one under a random-walk benchmark. Clipping extreme peaks changes the comparison to 1.55 versus 2.91. The statistic indicates transitory high-frequency variation; it does not identify manipulation or assign all noise to HFT. Yueshen's structural noise estimates also increase, conditional on that model's decomposition.

## Channel 6: productive versus redundant intermediation chains

An extra intermediary can simply extract rent. Cartea and Penalva formalize an HFT interposed between investors and existing professionals. More trades then need not mean more useful risk transfer.

Other models give chains productive functions. Weller shows that fast intermediaries can supply immediate execution and slower intermediaries can absorb inventory risk. Glode and Opp show sequential sharing of informational asymmetry can allow trade that no single intermediary could profitably handle alone. Roşu shows heterogeneous speeds can make informed trading more revealing early, lowering later information asymmetry under that model's assumptions.

These results are conditional. Weller cautions that endogenous speed choices can undo a productive ordering; Roşu assumes slow market makers and focuses on aggressive informed traders. One cannot combine each model's favorable feature while discarding its restrictions.

In commodity futures, Weller reports that 65–75% of trades are intermediated, the median chain has two members, and the 90th-percentile chain has six. Other studies find persistent speed rankings and higher profits among faster HFTs. A richer colocation menu is associated with sorting across services, narrower spreads, and greater depth. These observations support heterogeneous intermediary functions, without proving that every observed chain is socially optimal.

## Channel 7: the value of fast completion

Investors may value speed because prices move while orders wait and target portfolios require rebalancing. A continuous-time constant-relative-risk-aversion investor has continuing rebalancing needs as values change. Bongaerts, Kong, and Van Achter show that rebalancing value grows less than proportionally with speed in the limit. If technology cost grows more than proportionally, unlimited escalation eventually fails a welfare test.

The conclusion depends on preferences and technology, which the evidence does not pin down tightly. Moallemi and Sağlam's partial-equilibrium calibration reduces reaction latency from 500 to 5 milliseconds and reduces adverse-selection cost from 20% to 5% of the spread. Those are fractions of the spread, not a fall from 20% to 5% of portfolio value or a fifteen-percentage-point investment return gain.

Cespa and Vives add a resilience trade-off: very short-lived hedging needs can outpace available intermediaries, creating episodes of market breakdown. The review calls evidence on investor utility and socially optimal speed thin. Its broad favorable assessment of electronic trading does not settle the optimal final increment of latency investment.

## Reproduction plan and boundaries of this source

This review supplies mechanisms, literature pointers, and selected magnitudes. It explicitly omits standard datasets for most reviewed equity papers to keep the narrative concise. Consequently, it does not report a unified stock universe, full sample dates for every study, cleaning and trade-sign rules, timestamp corrections, matching-engine reconstruction, regression controls, standard errors, calibration parameters, or executable optimization routines. Exact reproduction of an underlying paper requires that original source and its data documentation. Those missing details must not be invented from this review.

An empirical implementation motivated by the review would need synchronized order-level messages, venue identifiers, reliable trader classification, and institutional parent-order identifiers where anticipation is tested. Define quote time, decision time, execution time, and post-trade price horizons separately. For example, a conventional signed effective-spread diagnostic is $2d(p-m)/m$, with direction $d$, trade price $p$, and contemporaneous midpoint $m$. This is an explanatory conventional measurement formula, not an additional estimated result in the review. Midpoint staleness and inconsistent feed latencies can contaminate it precisely in the episodes of interest.

A parent-order analysis must distinguish initial inventory absorption from later same-direction positioning, account for order size and duration, and separate public-news response from order detection. An exchange event study needs an argument that the event changes the relevant speed exposure, suitable controls, pre-event comparisons, and adequate power. The review points to such designs but does not supply a complete common specification.

Finally, welfare includes realized gains from trade, investors' ability to provide liquidity, information-production incentives, technology expenditure, and resilience. A lower spread is valuable but incomplete evidence. The review's strongest practical lesson is to measure the particular channel at issue, retain the equilibrium responses that generate it, and avoid turning average improvements in ordinary trading into an assumption that large-order execution or stressed markets are equally improved.
