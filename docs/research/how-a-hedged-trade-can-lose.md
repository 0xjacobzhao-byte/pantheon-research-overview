# How Can a Hedged Trade Lose 17%?

**The price finished where it started. The investor lost one-sixth of the capital, because one side of the trade was closed on the way.**

*[Pantheon Open Research](README.md) · OR-24 · 27 December 2026 · Invented prices and simplified rules · Worked example with code to run*

An investor owns something worth 100 and has also bet against it. If the price rises by 10, one side gains 10 and the other loses 10. The two together should not care where the price goes.

One day the price jumps by 26% and falls back to exactly where it was. The investor started with 150 and now has 125, a loss of 16.7%. Nothing was stolen, no fee was charged and the hedge was the right size.

## Where the money sits

The 150 is in three places:

- **100 in the asset**, held in ordinary custody.
- **25 at a broker**, as collateral for the short position. This is a contract that gains 1 for every 1 the price falls and loses 1 for every 1 it rises.
- **25 in reserve**, in cash or short-term bills somewhere else.

The rules below are invented to keep the arithmetic short. They are not those of any real broker or exchange.

1. The broker looks only at the collateral account. Gains on the asset do not count, because the asset is held elsewhere.
2. When that account reaches zero, the broker closes the short at that moment's price. That happens at 125, where the short has lost 25.
3. Moving money to the broker takes a day. The jump and the fall both happen within one day, and the investor does nothing until the price is back at 100.
4. There are no fees, interest or tax, and the income that usually motivates such a trade is left out.

## Two points higher, 25 poorer

<picture><source media="(max-width: 600px)" srcset="assets/hedged-trade-paths-mobile.png"><img src="assets/hedged-trade-paths.png" alt="Two invented price paths over one day, both starting and ending at 100. The first peaks at 124, just under the level of 125 at which the short is closed, and the investor ends with 150. The second peaks at 126. The short is closed at 125, the investor holds the asset without a hedge while the price falls back, and ends with 125." width="100%"></picture>

If the price peaks at 124, the collateral falls to 1 and then recovers. The investor ends with 150. If it peaks at 126, the short is gone, and the investor ends with 125.

Follow the money through the second case. The total includes the reserve of 25, which never moves:

| Price | Total | Asset | Broker |
|---|---:|---:|---:|
| 100, start | 150 | 100 | 25 |
| 110 | 150 | 110 | 15 |
| 125, closed | **150** | 125 | 0 |
| 126, peak | 151 | 126 | 0 |
| 100, end | **125** | 100 | 0 |

Look at the row for 125. **When the short was closed, the investor had lost nothing.** The asset had gained exactly what the short had lost. The hedge worked up to that point.

What changed is that one of those two amounts was now final. The loss of 25 had been paid. The gain of 25 existed only as long as the price stayed high, and no longer had anything to offset it. The fall from 125 to 100 did the damage.

<picture><source media="(max-width: 600px)" srcset="assets/hedged-trade-collateral-mobile.png"><img src="assets/hedged-trade-collateral.png" alt="Bars showing where the investor's money sits at three moments. At the start: asset 100, collateral 25, reserve 25, total 150. When the short is closed at a price of 125: asset 125, collateral 0, reserve 25, total still 150. When the price is back at 100: asset 100, collateral 0, reserve 25, total 125." width="100%"></picture>

## A bet nobody chose

After the closure the investor simply owns the asset. The ending total is the final price plus 25. Had the price stayed at 125, the total would still be 150. At 140 it would be 165, and at 80 it would be 105.

So a forced closure does not always end in a loss. It replaces a hedged position with an open one, at a moment the investor did not pick. In this example the open position lost 25.

## The same money, kept elsewhere

The investor had 50 in cash and needed just over 26. The reserve was large enough but in the wrong place. This program changes one thing at a time:

```python
def ending(at_broker, peak, buffer=0):
    closed_at = 100 + at_broker - buffer      # price at which the broker acts
    if peak < closed_at:
        return 150                            # the hedge survives
    return 100 + buffer + (50 - at_broker)    # asset, collateral left, reserve

print(ending(25, 126))             # the example: 125
print(ending(25, 126, buffer=5))   # broker insists on 5 left: 130
print(ending(25, 124, buffer=5))   # and a lower peak: 130
print(ending(50, 126))             # all the cash at the broker: 150
```

Real brokers usually require a minimum balance, so they act before the account is empty. That makes the loss smaller, but a smaller jump is enough to cause it. With a buffer of 5, the peak of 124 that did no harm above now costs 20.

Prices can also skip levels. If the price leapt from 120 straight to 126 and the short was closed there, it would have lost 26. If the investor owes the missing 1, the ending is 124. If the broker absorbs it, 125.

Sending all the cash to the broker avoids this loss, at a price. That money may earn less, and it now depends on the broker staying solvent. A jump above 50% would still close the short.

## It happens to large institutions too

In September 2022, UK government bond yields rose very fast. Many pension schemes used funds that hedged their long-term obligations. Higher yields generally helped the schemes, because those obligations fell in value. Yet the hedges needed collateral at once. The Bank of England described a “vicious spiral of collateral calls and forced gilt sales” and bought bonds to steady the market [[1]](#references). The details differ from our example, but the weak point is similar. A gain in one place does not pay a bill in another.

The general point is old. A trade expected to pay in the end can still fail if its owner runs out of money before then [[2]](#references).

## Four questions before calling a trade hedged

1. **What price move closes the losing side?** Take the collateral, subtract the minimum balance, and divide by the size of the position.
2. **How long does it take to add money**, including at night and at weekends?
3. **Does the winning side count as collateral?** If both sides sit in one account that recognises the offset, most of this problem disappears.
4. **What will you do if only one side is left?** Decide before it happens.

In the United States, a brokerage firm can raise its own margin requirements at any time without advance written notice [[3]](#references). The answer to the first question can therefore change after you have asked it.

## What this does not show

The example shows how such a loss can arise. It does not say how often it happens or how large it usually is. The size of 17% comes from the invented numbers: 25 lost out of 150. The example also assumes that both sides always have the same price, which real hedges do not guarantee.

## What would change the conclusion

Three things would each prevent this loss: collateral that covers the largest move, transfers that arrive faster than the price moves, or a broker that counts the asset's gain. The arithmetic would stay the same.

## Read next

[Where Does the Higher Foreign Yield Go?](where-the-foreign-yield-goes.md) follows a hedge that works and shows what it costs. [Your Strategy Makes 3% Alpha. How Much Can You Actually Keep?](how-much-alpha-survives-trading-costs.md) subtracts ordinary trading costs.

## References

1. Bank of England (2022). [Financial Stability Report, December 2022](https://www.bankofengland.co.uk/financial-stability-report/2022/december-2022), section on liability-driven investment funds.
2. Shleifer, A. and Vishny, R. W. (1997). The limits of arbitrage. *The Journal of Finance*, 52(1), 35–55. [doi.org/10.1111/j.1540-6261.1997.tb03807.x](https://doi.org/10.1111/j.1540-6261.1997.tb03807.x)
3. Financial Industry Regulatory Authority (2026). [Know What Triggers a Margin Call](https://www.finra.org/investors/insights/margin-calls), 4 June 2026.

---

**Cite as:** Pantheon Research (2026). “How Can a Hedged Trade Lose 17%?” *Pantheon Open Research*, OR-24, 27 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/how-a-hedged-trade-can-lose.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
