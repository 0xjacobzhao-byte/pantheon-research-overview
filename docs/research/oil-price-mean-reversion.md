# Does Cheap Oil Have to Get Expensive Again?

**A price far below its average has a distance to travel. It may have no destination.**

*[Pantheon Open Research](README.md) · OR-14 · 26 December 2026 · Brent crude, signals December 1983 to October 2018 and outcomes to December 2020 · Empirical estimate and synthetic demonstration*

Suppose that oil is 30% below its ten-year average. It is tempting to conclude that it is cheap and will recover. The step from the first sentence to the second needs something the average does not provide: a reason for the price to go back.

We looked for that return in 35 years of monthly readings on Brent crude, adjusted for inflation. Oil below its ten-year average did tend to rise a little more afterwards than oil above it. But prices generated at random, with nothing pulling them back, usually show the same pattern, and on average a slightly stronger one. We found no evidence of a return beyond what chance produces.

That is a statement about the evidence and not a law of oil. The test was weak, as shown below. It does mean that “30% below average” is a description of the past, and should not be used as a forecast of a 43% rise.

## What an average can and cannot tell you

Three quantities are easily confused.

**The money price and the real price.** If oil costs the same in dollars for ten years while other prices rise by 2.5% a year, its real price has fallen by 22%. A comparison over many years should use real prices. All the results here do.

**A historical average and an anchor.** An average is arithmetic, and any series has one. An anchor is a level that something enforces. For oil the usual candidate is the cost of the last barrels the world needs. When prices stay below it, drilling stops and supply shrinks. That mechanism is sensible, but it works slowly, and the cost itself moves with technology, taxes, discoveries and demand [[2]](#references).

**A level and a forecast.** To say that oil is low is to compare today with yesterday. To say that it will rise is a claim about tomorrow, which has to be tested separately.

The difference matters because the same gap can mean quite different things. In the figure, three invented prices each stand about 30% below their ten-year average.

<picture><source media="(max-width: 600px)" srcset="assets/oil-three-mechanisms-mobile.png"><img src="assets/oil-three-mechanisms.png" alt="Three invented price histories, each about 30% below a ten-year average of 100. With no anchor, the price is 68 and the middle outcome in five years is 68. With a stable anchor, 71 becomes 110. With an anchor that fell 40% four years ago, 68 becomes 77." width="100%"></picture>

With **no anchor**, the price is as likely to fall as to rise, and the middle outcome in five years is where it stands today. With **a stable anchor**, where half of any gap closes in two years, the middle outcome is a large recovery. With **an anchor that moved** four years ago, most of the average describes a world that has gone, and the price has only a little ground to recover.

A chart of the past ten years does not say which of the three you are looking at. We chose the pictures by a rule fixed in advance, the first history from a set random seed to end 28% to 32% below its own average, and not for their looks.

## An average that comes to meet the price

A moving average can also create a recovery that never happened. Suppose a price is 100 for ten years, falls to 70, and stays there for good.

| Years after the fall | 0 | 2 | 5 | 8 | 10 |
|---|---:|---:|---:|---:|---:|
| **Price** | 70 | 70 | 70 | 70 | 70 |
| **Ten-year average** | 100 | 94 | 85 | 76 | 70 |
| **Gap** | −30% | −26% | −18% | −8% | 0% |

The gap closes completely and nobody who bought at 70 has earned anything. “The price always returns to its average” is true here, and useless. The test has to follow the *price*.

## What we tested

For every month we measured how far real Brent stood from its average of the previous ten years, and then how much the real price changed over the following two years. If cheap oil recovers, a low starting point should go with a larger rise, giving a negative correlation. We used ranks, so that a few extreme episodes would not dominate.

The correlation was −0.09. Taken alone, that leans towards recovery. The question is what a price with *no* anchor would have scored.

One might expect zero. It is not zero. In any finite history the highest prices are, by definition, the ones that were not exceeded, so they tend to be followed by falls, and the lowest by rises. Looking back, even a random series seems to return. This bias is well known in statistics [[1]](#references), and it is large when long averages are compared with few separate outcomes.

<picture><source media="(max-width: 600px)" srcset="assets/oil-reversion-test-mobile.png"><img src="assets/oil-reversion-test.png" alt="Average rank correlations in 4,000 simulated histories: random walk −0.14, a pull that closes half the gap in five years −0.23, and in two years −0.36, with wide overlapping ranges. Real Brent oil, December 1983 to October 2018, −0.09." width="100%"></picture>

A random walk with oil-like swings scores −0.14 on average. When the random series is built from Brent's own monthly changes, the average is −0.15. The real figure, −0.09, is closer to zero than either. About 64% of the random histories built from Brent's changes looked *more* like a recovery than Brent did.

## Why this does not prove the opposite

Thirty-five years sounds long. Cut into separate two-year periods, it is only about 17 observations.

We checked what a test of this size can see. If half of any gap truly closed every two years, a strong pull, our test would have detected it in only about 29% of the simulated histories. If it took five years, about 10%. (The test accepts a false alarm 5% of the time.) A slow anchor could exist and we would probably have missed it.

One result points the other way. Taken separately, the two halves of the period scored −0.40 and −0.14, both further towards recovery than the whole. But a shorter record exaggerates the bias. Random walks over half the period average about −0.25, and more than a quarter of them score −0.40 or lower. The halves do not change the verdict.

So the fair verdict is *not enough evidence*. Someone who believes in an anchor is free to do so, but the belief has to rest on supply and demand. This price history does not add much to it.

Other limits apply. We examined one main measure, with a ten-year average and a two-year horizon. A one-year horizon gave the same verdict. Oil prices before about 1979 were largely set by producers and enter only through the early averages. Consumer prices are used as revised today. A change in the real price is not an investor's return either, because holding oil means paying for storage or rolling futures contracts.

## How to use this

When someone says that oil, or anything else, must return to its average, three questions help.

1. **What enforces the level?** Name the mechanism, such as costs, substitution or policy, and how long it takes.
2. **Has the level moved?** Compare averages over five, ten and twenty years. If they disagree, the choice of window is making the forecast.
3. **Did the price move, or the average?** A gap can close from either side.

If the answers are weak, plan for a range around today's price, and make it a wide one. “No change” sounds unambitious, but it is the forecast that researchers use as the one to beat [[3]](#references).

## What would change our view

Evidence of reversion that beats a random walk in data not used to find it, preferably across several commodities with different histories. A measure of the anchor itself, such as the cost of new supply recorded at the time, would be better still, since it could be compared with the price directly.

## Read next

[Why Low Inventories Do Not Guarantee Higher Prices](oil-inventories-and-future-prices.md) asks a different question of the same market: what oil in storage reveals. [How Much Backtest History Is Enough?](how-much-backtest-history-is-enough.md) explains why 35 years can be a small sample. Pantheon's approach to commodities is in [Chapter 5 of the methodology](../methodology/05-ficc-and-commodities.md).

## References

1. Stambaugh, R. F. (1999). Predictive regressions. *Journal of Financial Economics*, 54(3), 375–421. [doi.org/10.1016/S0304-405X(99)00041-0](https://doi.org/10.1016/S0304-405X%2899%2900041-0). Why a slow-moving signal built from past prices is biased in short samples.
2. Pindyck, R. S. (1999). The long-run evolution of energy prices. *The Energy Journal*, 20(2), 1–27. [doi.org/10.5547/ISSN0195-6574-EJ-Vol20-No2-1](https://doi.org/10.5547/ISSN0195-6574-EJ-Vol20-No2-1). The case for a slow return towards a level that itself keeps moving.
3. Alquist, R., Kilian, L. and Vigfusson, R. J. (2013). Forecasting the price of oil. *Handbook of Economic Forecasting*, 2, 427–507. [doi.org/10.1016/B978-0-444-53683-9.00008-6](https://doi.org/10.1016/B978-0-444-53683-9.00008-6). A survey that uses “no change” as the forecast to beat.

**Data.** Brent: World Bank, [Commodity Markets](https://www.worldbank.org/en/research/commodity-markets) (“Pink Sheet”) monthly averages, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), adjusted for inflation by Pantheon. The World Bank does not endorse this analysis. Consumer prices: United States Bureau of Labor Statistics, CPI-U, seasonally adjusted ([CPIAUCSL](https://fred.stlouisfed.org/series/CPIAUCSL)).

---

**Cite as:** Pantheon Research (2026). “Does Cheap Oil Have to Get Expensive Again?” *Pantheon Open Research*, OR-14, 26 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/oil-price-mean-reversion.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
