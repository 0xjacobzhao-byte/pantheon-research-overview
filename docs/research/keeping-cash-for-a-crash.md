# Does Keeping Cash for a Crash Pay?

**In our test it did not. Waiting cost more than the cheap purchases earned, and a fixed mix with the same average in shares did just as well.**

*[Pantheon Open Research](README.md) · OR-25 · 27 December 2026 · Reconstructed US returns, 1934 to 2025 · Historical simulation, with a calculation to run*

Keep some money in cash, wait for a crash, then buy. The plan sounds prudent, and it always comes with good stories, because everyone can point to a year when shares were cheap.

The stories describe the purchase. They leave out the wait. [An earlier note](waiting-for-a-better-entry.md) looked at one purchase, delayed by a few weeks in the hope of a dip. This one asks about a standing policy: should an investor hold back part of a portfolio, always, for the next crash?

## The plan

We used 92 years of returns on large US companies and Treasury bills. The **reserve plan** starts with 80% in shares and 20% in bills. When shares end a month at least 20% below their previous high, dividends included, all the bills buy shares. When shares reach a new high, the plan goes back to 80/20. While it waits, it resets to 80/20 every January.

Three other accounts show what to compare it with.

| Account | Return a year | Worst fall | Average in shares |
|---|---:|---:|---:|
| **Fully invested** | 10.70% | −51% | 100% |
| **Reserve plan** | 9.80% | −48% | 85% |
| **Fixed 85% in shares** | 9.84% | −45% | 85% |
| **Fixed 80%, reserve never used** | 9.52% | −42% | 80% |

*February 1934 to December 2025, month ends. Trades cost 0.10% of the shares bought or sold. Before tax and fund fees. The fixed accounts reset each January.*

## Three comparisons, three questions

<picture><source media="(max-width: 600px)" srcset="assets/crash-reserve-comparisons-mobile.png"><img src="assets/crash-reserve-comparisons.png" alt="Return of the reserve plan minus three alternatives, in points a year, with 90% ranges. Against full investment: minus 0.90, range minus 1.51 to minus 0.34. Against the same reserve never used: plus 0.28, range 0.07 to 0.49. Against a fixed mix with the same average in shares: minus 0.04, range minus 0.27 to 0.19." width="100%"></picture>

**What did the whole plan cost? 0.90 points a year.** On $1 million that is about $9,000 in the first year. A reserve that was never used would have cost 1.18.

**What did buying in crashes add? 0.28 points,** compared with leaving the reserve in bills. This is the number a supporter of the plan would quote. But the purchases also raised the average amount in shares from 80% to 85%, and over these 92 years shares beat bills on average. A higher share would have raised the return without any skill in timing. The figure is not solid either: a second way of estimating the range gave about −0.1 to +0.6.

**Was the timing any good? We found no sign of it.** An account that held a fixed 85%, with no view on crashes, did 0.04 points *better*. That is too small to mean anything.

The third result is not an extra cost to add to the first. It asks a different question of the same plan. Set against full investment, nearly all of the 0.90 is the price of owning fewer shares.

## Why cheap purchases were not enough

The plan can never own more than 100% in shares. After it buys, it only keeps pace with someone who was invested all along. So it can win in just one way: **shares must return less than bills while the reserve is waiting.** Once the plan has bought, a deeper fall hurts both accounts equally.

That is a race between the crash and the calendar. Suppose shares return 7% a year and bills 3%. The chart shows how far prices must then fall below the level they would have reached.

<picture><source media="(max-width: 600px)" srcset="assets/crash-reserve-break-even-mobile.png"><img src="assets/crash-reserve-break-even.png" alt="Calculation. The fall needed for a waiting dollar to match investing at once, if shares return 7% a year and bills 3%: 4% after one year, 11% after three, 17% after five, 32% after ten and 53% after twenty. A 20% fall is enough only if it comes within about six years." width="100%"></picture>

```python
shares, bills = 0.07, 0.03
for years in (1, 3, 5, 10, 20):
    fall = 1 - ((1 + bills) / (1 + shares)) ** years
    print(f"{years} years: {fall:.0%}")
```

It prints 4%, 11%, 17%, 32% and 53%. A 20% fall is enough only if it comes within about six years. At the average returns of our 92 years, 10.7% and 3.6%, it had to come within 3.4 years.

The real waits were often longer. The reserve sat idle for about three-quarters of all months. One wait lasted from 1943 to 1962, while shares grew almost tenfold and bills by about a third. Of nine waits, the last one still open, only three left the plan ahead of full investment, by 1% to 5% each. The worst left it 29% behind.

## Eight wins that prove nothing

The plan bought eight times, and all eight purchases made money. That sounds like skill, and it was built in. The plan holds until shares reach a new high. Buy at least 20% below the old one, sell above it, and a gain is certain in any market that recovers.

Nor was the plan much protection. It was fully invested before the low points of 1974 and 2009. Its worst fall was deeper than that of the fixed 85% account.

## What this does not show

- **It does not say that cash is useless.** Money for emergencies, for known bills or for a loan covenant has a job that this test ignores. So does cash that stops someone from selling in a panic. The finding is about waiting for a better price.
- **It does not say that everyone should be fully invested.** That account fell by half. If you want smaller losses, choosing a lower fixed share did the job here.
- **It is thin evidence.** Eight purchases in one country, over 92 years in which its market always recovered. The US record cannot tell you what happens where a market does not.
- **The fixed 85% used hindsight.** We took the plan's own average. It is a yardstick for timing, and nobody could have known the number in 1934.
- **The data are approximate.** Falls within a month are missed. Trading cost far more than 0.10% in the early decades, and tax would probably have hurt the plan most. Large companies are the largest tenth by size in an academic data set [[1]](#references), and bill yields come from the Federal Reserve [[2]](#references).

The idea behind the result is old. Sharpe argued in 1975 that a manager who moves in and out of the market needs to be right most of the time just to keep up, partly because cash misses the good years [[3]](#references). We tried triggers of 10% and 30% and reserves of 10% and 40%. None beat full investment. The main accounts were rebuilt with separate code by an AI system within the programme.

## What would change our view

A rule, fixed in advance, that beats a constant mix holding the same average amount in shares, over many more than eight separate crashes and in more than one country.

## Read next

[Is Waiting for a Better Entry Worth It?](waiting-for-a-better-entry.md) covers a single purchase. [Bitcoin's 200-Day Moving Average](bitcoin-200-day-moving-average.md) also compares timing with simply holding less. [When Cash Pays More Than Bonds](when-cash-pays-more-than-bonds.md) asks what cash is for. [Did Momentum Work, or Was It Gold?](did-momentum-work-or-was-it-gold.md) puts another popular rule through the same kind of matched comparison.

## References

1. Chen, A. Y. and Zimmermann, T. (2022). Open source cross-sectional asset pricing. *Critical Finance Review*, 11(2), 207–264. [doi.org/10.1561/104.00000112](https://doi.org/10.1561/104.00000112). Data release of October 2026, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Used in changed form.
2. Board of Governors of the Federal Reserve System. *Selected Interest Rates (H.15)*, 3-month Treasury bills. [federalreserve.gov/releases/h15](https://www.federalreserve.gov/releases/h15/). Downloaded December 2026.
3. Sharpe, W. F. (1975). Likely gains from market timing. *Financial Analysts Journal*, 31(2), 60–69. [doi.org/10.2469/faj.v31.n2.60](https://doi.org/10.2469/faj.v31.n2.60)

---

**Cite as:** Pantheon Research (2026). “Does Keeping Cash for a Crash Pay?” *Pantheon Open Research*, OR-25, 27 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/keeping-cash-for-a-crash.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
