# Why Low Inventories Do Not Guarantee Higher Prices

**When everyone can see that oil is scarce, scarcity is already in the price.**

*[Pantheon Open Research](README.md) · OR-15 · 26 December 2026 · United States oil data from 1986, futures to April 2024 · Empirical estimate and synthetic demonstration*

Suppose that oil stocks are low. Less oil in store should mean higher prices, so an investor buys.

The reasoning is sound as far as it goes. Low stocks and high prices do belong together. But they arrive together, and the investor who buys today pays the price that scarcity has already produced. To profit, stocks must turn out *lower than the market expects*, or demand higher. The level alone does not say so.

In United States data, crude stocks moved consistently with the shape of the futures curve and gave no reliable sign of what a futures position would earn over the next three months. This note shows how both can be true, using a small invented oil market in which every rule is known.

## What the record shows

Oil for delivery now and oil for delivery in a year have different prices. Set side by side, those prices form the *futures curve*. If later oil is dearer, the curve is in *contango*, which rewards people for storing. If oil today is dearer, it is in *backwardation*, which happens when buyers will pay extra to have barrels at hand.

| Question about United States crude stocks | Kind of evidence | Answer |
|---|---|---|
| Do high stocks go with contango *at the same time*? | Descriptive | Yes. A steeper contango in every five-year window since 1986 |
| Are low stocks *followed* by gains on a futures position held for three months? | Predictive | No reliable link. Rank correlation +0.06, 90% interval −0.07 to +0.18 |

*Pantheon analysis of United States Energy Information Administration data, first published in [Chapter 5 of the methodology](../methodology/05-ficc-and-commodities.md#do-physical-shortages-lead-the-price-of-energy).*

The first answer is what the theory of storage has long predicted [[1]](#references). The second is an absence of evidence. The interval leaves room for a small advantage, or a small disadvantage.

## A market where nothing is hidden

Our invented market trades one good, four times a year, with no seasonal pattern. Supply varies at random around 100 units a quarter. A high price reduces consumption. Anyone may store oil at a cost, and having some at hand is worth more when there is little of it. Everyone knows the rules and sees the stocks. Economists have long used models of this kind to study commodity prices [[3]](#references).

We assume that a futures price equals the average of all the prices that could follow. Real futures prices may also contain a reward for risk. We left it out so that the effect of stocks could be seen alone.

<picture><source media="(max-width: 600px)" srcset="assets/inventory-curve-and-outcomes-mobile.png"><img src="assets/inventory-curve-and-outcomes.png" alt="An invented oil market. With low stocks the price is 81 now and 74 for delivery in twelve months. With normal stocks it is 69 now and 71 later. With high stocks it is 61 now and 67 later. Three months on, the price is higher 31%, 52% and 67% of the time, with 80% ranges of 69 to 92, 64 to 77 and 59 to 67." width="100%"></picture>

When stocks are low, oil costs 81 dollars today and 79 for delivery in three months. The market expects some relief, since a high price discourages use and an average quarter allows stocks to be rebuilt. Three months later the price is above today's level only 31% of the time.

An investor who takes low stocks as a reason to buy at 79 will, on average, receive 79. The result of any one attempt varies widely. In eight cases out of ten the price ends between 69 and 92.

That width is worth noticing. With high stocks, the same range runs only from 59 to 67. A full tank absorbs a shock and an empty one cannot. In this market the level of stocks tells you a good deal about *how far* the price may move, and nothing about whether a futures buyer will profit on average.

## A signal that seems to work backwards

Now sort 200,000 simulated quarters by the stocks at the start.

| Stocks at the start | Curve, three months out | Average change in the oil price | Average result on a futures contract |
|---|---:|---:|---:|
| **Lowest third** | −2.6% | −2.7% | about 0% |
| **Middle third** | +1.5% | +1.5% | about 0% |
| **Highest third** | +2.7% | +2.7% | about 0% |

*Invented market. The last column is close to zero because we assumed fair futures prices. It illustrates the mechanism and is not evidence about real markets.*

Look at the third column alone and you might announce a discovery: *high* stocks predict rising prices. The pattern is real in this market and earns nothing. The rise was already quoted in the curve, and it pays for storage and finance. A futures buyer paid for it at the outset.

Pantheon met this trap with natural gas. A first test found that high storage was followed by higher prices, the opposite of what one would expect. Measured on a futures contract that an investor could have held, the effect disappeared. We did not turn the odd result into an inverse trading rule, because it had been a property of the measurement.

So before believing any inventory signal, ask which price was used. A change in the *spot* price, the price for immediate delivery, is not a return that most investors can earn.

## What may still carry information

The level of stocks is public. A surprise is different. If the market expects stocks to fall by eight million barrels and the report shows a fall of three, stocks have fallen and the news is bad for the price. (The numbers are made up.) Someone who forecasts the balance better than others do may profit, and the profit would come from the forecast.

Two habits keep the ideas apart.

- **Describe with levels.** Use stocks and the curve to say how tight the market is and how sharply it might react.
- **Predict with differences.** State what you expect, what the curve already implies, and why you should be right about the gap.

## Limits

*Not enough evidence* is the right reading of our result. Three-month outcomes overlap when they are measured often, so decades of data hold far fewer separate tests than they have rows.

Several choices could move the estimate. Stocks have a strong seasonal pattern, and “low” depends on how the normal level for the time of year is worked out. Inventory data are published with a delay and later revised, and today's files show the revised figures and not what traders saw. We studied United States stocks, which are measured every week [[4]](#references), while much of the world's oil is stored where the figures are poorer.

Other researchers reach a different answer in a broader setting. A study across many commodities found that low inventories went with higher average futures returns [[2]](#references), which it interprets as a reward for bearing risk when stocks are thin. One market over one horizon does not refute that.

Nor do we claim that the curve contains everything worth knowing. We claim only that it already contains the visible part.

## What would change our view

An inventory signal, with its definition of “normal” fixed in advance and using figures as first published, that earned money on futures contracts after costs in a period not used to design it. Evidence from many commodities together would be more persuasive than a stronger result for oil alone.

## Read next

[Does Cheap Oil Have to Get Expensive Again?](oil-price-mean-reversion.md) tests a different belief about the same market, that the price returns to its average. [Why Did Gold Rise While Real Interest Rates Rose?](gold-and-interest-rates.md) shows another relationship that explains better than it predicts.

## References

1. Working, H. (1949). The theory of price of storage. *The American Economic Review*, 39(6), 1254–1262. [jstor.org/stable/1816601](https://www.jstor.org/stable/1816601). The link between stocks and the difference between near and distant prices.
2. Gorton, G. B., Hayashi, F. and Rouwenhorst, K. G. (2013). The fundamentals of commodity futures returns. *Review of Finance*, 17(1), 35–105. [doi.org/10.1093/rof/rfs019](https://doi.org/10.1093/rof/rfs019).
3. Deaton, A. and Laroque, G. (1992). On the behaviour of commodity prices. *The Review of Economic Studies*, 59(1), 1–23. [doi.org/10.2307/2297923](https://doi.org/10.2307/2297923). The family of storage models to which our invented market belongs. We add a value for having oil at hand.
4. United States Energy Information Administration. [Weekly Petroleum Status Report](https://www.eia.gov/petroleum/supply/weekly/). The regular source for United States stocks.

---

**Cite as:** Pantheon Research (2026). “Why Low Inventories Do Not Guarantee Higher Prices.” *Pantheon Open Research*, OR-15, 26 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/oil-inventories-and-future-prices.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
