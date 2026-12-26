# Is Waiting for a Better Entry Worth It?

**Waiting improves the price on the days it works. The purchases it misses are part of the price too.**

*[Pantheon Open Research](README.md) · OR-13 · 26 December 2026 · Invented prices only · Synthetic demonstration*

You have done the work and decided to buy. The share stands at 100. Do you buy today, or bid 95 and wait for a dip?

The second choice feels more careful, and a record of filled orders will usually support it, because every filled order was cheaper than 100. The orders that were never filled are missing from that record. Count them, and the advantage can vanish. In a market with no trend, we simulated bids from 1% to 10% below today's price. Counting every purchase, including the late ones, the average price paid was 100.0 in each case.

So waiting is worth something only if you can say why this price is more likely to dip than an ordinary one. Wanting a better price is not such a reason. This note uses invented prices to show how to make the comparison fairly.

## Hold the decision fixed

A fair test compares two ways of carrying out *one* decision, and counts the purchases that were missed [[1]](#references). Both investors want the same share, start with the same cash on the same day, and are valued on the same later date. Only the entry differs.

| Item | Both investors |
|---|---|
| **Capital** | 10,000, decided on day 0 at a price of 100 |
| **Buy at once** | 100 shares at 100 |
| **Wait** | Bid 95 for 20 trading days for as many shares as 10,000 will buy at 95 |
| **Filled when** | The price trades *below* 95, or opens below it. Touching 95 is not enough |
| **If never filled** | Buy at the market on day 20 |
| **Idle cash** | Earns 4% a year. No trading costs |
| **Valued** | On day 60, shares and cash together |

<picture><source media="(max-width: 600px)" srcset="assets/wait-four-paths-mobile.png"><img src="assets/wait-four-paths.png" alt="Four invented price paths, with the value on day 60 of buying at once and of waiting. The dip arrives: 11,000 against 11,596. It never comes: 12,000 against 11,143. Touched but not filled: 11,200 against 10,801. It falls through: 8,000 against 9,175." width="100%"></picture>

**The dip arrives.** The bid is filled at 95 and the price ends at 110. Waiting adds 596.

**It never comes.** The share climbs, and the waiting investor pays 108 on day 20. That costs 857. Someone who refused to pay up and stayed in cash would have 10,095, against 12,000 for the buyer.

**Touched, not filled.** The day's low is exactly 95 and the bid is still open at the close. Other orders at 95 may have been ahead of it in the queue. The price recovers and the investor pays 104. A backtest that treats the daily low as a fill would report 11,802 here. The rule we set in advance gives 10,801.

**It falls through.** Bad news arrives overnight. The share opens at 88 and the bid is filled there, below its limit. The order was sized for 95, so 737 stays in cash. Waiting beats buying at once by 1,175, and still loses money. A standing bid is most certain to be filled when something has gone wrong, which is also when the original decision deserves a second look [[2]](#references). In a study of private investors in Finland, much of what looked like bad timing could be traced to their use of such orders [[3]](#references).

Four paths prove nothing about how often each happens. They show what has to be counted.

## Why the discount is not free

To see the averages, we drew 400,000 invented price paths with no trend and daily moves of about 1.5%. Each was checked once a day, at the close. Whoever had not bought by day 20 bought then.

<picture><source media="(max-width: 600px)" srcset="assets/wait-fill-rates-mobile.png"><img src="assets/wait-fill-rates.png" alt="Chance that a bid is reached within 20 days: 78% for a bid 1% lower, 68% for 2%, 57% for 3%, 39% for 5% and 10% for 10%. The average price paid over all cases is 100.0 for every bid." width="100%"></picture>

Take the bid 5% lower. It was reached 39% of the time, at an average price of 94.2. In the other 61% the price had tended to move away, and the average purchase cost 103.6. Together they come to 100.0. A closer bid is filled more often and saves less. A lower one saves more and is filled less. No choice of level escapes the sum, because in a market without trend or pattern no rule for picking the day can change the average price.

Prices of risky assets are usually expected to rise a little over time, and then waiting costs something. With a trend of 8% a year, the same 5% bid paid 100.5 on average. Interest on the waiting cash returned about half of the difference.

A bid may still be useful. While it stands, it caps the price you can pay, and it may save part of the trading spread. Those are reasons about execution, which is a separate matter from expecting a dip.

## A calmer market is not a cheaper one

Some rules wait for quiet instead of for a price. The purchase is put off until daily swings have settled, and afterwards the entry looks better, because the worst fall that follows is smaller.

It would be smaller whatever the price did. We simulated a market that starts rough, with daily moves of 3%, and at some point turns calm, with moves of 1.5%. There is no trend, so neither moment is a bargain.

| Over the 20 days after buying | Price paid | Average worst fall | Average best rise |
|---|---:|---:|---:|
| **Buy now, in the rough market** | 100.0 | −6.8% | +7.1% |
| **Wait for calm, up to 20 days** | 100.0 | −5.2% | +5.4% |
| **Buy half now** | 100.0 | −3.4% | +3.5% |

*200,000 invented paths. The last row is measured against the full amount intended.*

Waiting reduced the worst fall and the best rise by about the same proportion. Nothing was gained on price. The investor held the share in a quieter period, which is a choice about risk, and one that buying a smaller amount makes on the first day. To claim a better *entry*, a rule has to improve the price paid, or shrink the falls by more than it shrinks the rises.

## Check your own rule

This program repeats the simulation for one bid. Change the bid, the deadline or the trend.

```python
import numpy as np
bid, days, daily, trend = 95, 20, 0.015, 0.00
z = np.random.default_rng(20261226).standard_normal((400_000, days))
price = 100 * np.exp(np.cumsum(daily * z + np.log1p(trend) / 252 - daily**2 / 2, axis=1))
hit = price <= bid
filled = hit.any(axis=1)
day = np.where(filled, hit.argmax(axis=1), days - 1)
paid = price[np.arange(len(price)), day]
print(f"filled {filled.mean():.0%}, paid {paid[filled].mean():.1f} if filled, "
      f"{paid[~filled].mean():.1f} if not, {paid.mean():.1f} overall")
```

It prints `filled 39%, paid 94.2 if filled, 103.6 if not, 100.0 overall`.

With real orders, keep a list of every decision, filled or not. Record the price on the day you decided, the price you finally paid, and the date on which both choices will be valued. The orders that never filled are the most useful lines on it.

## What this does not show

The simulation has no pattern in it by design, so it cannot tell you whether real shares have one. Some may rebound after a sharp fall, and a rule that exploited this could earn a real advantage. Pantheon has tested a rule that waits for calmer trading. The history available was too short to decide the matter, and we draw no conclusion from it in either direction.

Real markets also have wider spreads in rough periods, taxes, and orders too large to fill at one price. We left them out so that the effect of waiting could be seen alone.

## What would change our view

A comparison on real prices in which every decision is counted, fills are judged conservatively, and the waiting investor still pays less on average than the one who bought at once. It would need many separate episodes, since a hundred shares bought in the same week share one market.

## Read next

[Does Keeping Cash for a Crash Pay?](keeping-cash-for-a-crash.md) asks the same about a standing cash reserve. [The Hardest Investment Decision Is When to Sell](when-to-sell-a-stock.md) puts the same kind of question to sales. [Bitcoin's 200-Day Moving Average](bitcoin-200-day-moving-average.md) compares a timing rule with simply holding less. [How Much Backtest History Is Enough?](how-much-backtest-history-is-enough.md) explains why a few weeks of good entries settle very little.

## References

1. Perold, A. F. (1988). The implementation shortfall: Paper versus reality. *The Journal of Portfolio Management*, 14(3), 4–9. [doi.org/10.3905/jpm.1988.409150](https://doi.org/10.3905/jpm.1988.409150). The case for measuring a trade from the moment of decision, missed purchases included.
2. Handa, P. and Schwartz, R. A. (1996). Limit order trading. *The Journal of Finance*, 51(5), 1835–1861. [doi.org/10.1111/j.1540-6261.1996.tb05228.x](https://doi.org/10.1111/j.1540-6261.1996.tb05228.x). The two risks of a standing bid: being filled on bad news and not being filled at all.
3. Linnainmaa, J. T. (2010). Do limit orders alter inferences about investor performance and behavior? *The Journal of Finance*, 65(4), 1473–1506. [doi.org/10.1111/j.1540-6261.2010.01576.x](https://doi.org/10.1111/j.1540-6261.2010.01576.x). How standing orders shape the trading records of individual investors in Finland.

---

**Cite as:** Pantheon Research (2026). “Is Waiting for a Better Entry Worth It?” *Pantheon Open Research*, OR-13, 26 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/waiting-for-a-better-entry.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
