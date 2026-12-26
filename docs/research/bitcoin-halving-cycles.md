# Does the Bitcoin Halving Really Predict Returns?

**Three completed cycles can inspire a calendar rule. They cannot test it.**

*[Pantheon Open Research](README.md) · OR-16 · 26 December 2026 · Halving dates from the blockchain, no Bitcoin prices used · Calculation and synthetic demonstration*

About every four years, the number of new bitcoins paid to miners [[1]](#references) is cut in half. Around that date a popular calendar has grown up: buy near the halving, sell some fixed number of months later, wait for the next one.

The halving itself is real, scheduled and visible to all. The calendar is a different matter. Only three full cycles have been completed since the first halving, and most rules of this kind were written after those cycles had been seen. A rule fitted to three events will match them. That tells us almost nothing about the fourth.

Pantheon wrote a halving rule of its own in 2026, knowing how the earlier cycles had gone. We class it as having insufficient evidence. This note explains why, using dates, counting and invented prices. It does not say that the halving has no effect.

## What we know for certain

Bitcoin's software halves the reward every 210,000 blocks [[2]](#references). These are the four halvings so far [[3]](#references).

| Halving | Date (UTC) | New bitcoins per block | Days since the last |
|---|---|---|---:|
| **1** | [28 November 2012](https://mempool.space/block/000000000000048b95347e83192f69cf0366076336c639f9b7228e9ba171342e) | 50 to 25 | |
| **2** | [9 July 2016](https://mempool.space/block/000000000000000002cce816c0ab2c5c269cb081896b7dcb34b8422d6b74ffa1) | 25 to 12.5 | 1,319 |
| **3** | [11 May 2020](https://mempool.space/block/000000000000000000024bead8df69990852c202db0e0097c1a12ea637d7e96d) | 12.5 to 6.25 | 1,402 |
| **4** | [20 April 2024](https://mempool.space/block/0000000000000000000320283a032748cef8227873ff4872689bf23f1cda83a5) | 6.25 to 3.125 | 1,440 |

Four halvings give three completed gaps between them. The fourth cycle is not over. There are thousands of daily prices in this period, but a claim about cycles has to be counted in cycles.

Even the length is not fixed. The first gap was 121 days shorter than the third. A rule stated in months after the halving, one stated in months *before the next*, and one that repeats every four years point to different days.

## Ask first when the rule was written

Suppose somebody names a calendar in advance, and it is then right three times in a row. If it had no merit, and each result were a coin toss, that would still happen one time in eight, or 12.5%. Encouraging, and well short of proof.

Now suppose the calendar was chosen *after* looking. We made 20,000 histories of invented monthly returns with no cycle in them at all. For each, we tried 175 calendars: different starting months, and holding periods from 6 to 42 months out of 48. We called a calendar right in a cycle if the months it held beat the months it did not.

<picture><source media="(max-width: 600px)" srcset="assets/halving-calendar-search-mobile.png"><img src="assets/halving-calendar-search.png" alt="In 20,000 invented histories with no cycle, one calendar fixed in advance was right in all three past cycles 12.5% of the time. At least one of 175 calendars was right in all three over 99% of the time. The best of those calendars was right in the next cycle 50% of the time." width="100%"></picture>

In more than 99% of these meaningless histories, at least one calendar was right in all three cycles. Typically 17 were. Whoever picked the best of them went on to be right in the next cycle half the time, which is what a coin would do.

Nobody has to run 175 tests for this to apply. Anyone who draws a line on a chart of past cycles has looked at many calendars at once.

## Move the calendar and see what happens

A rule about a four-year event should not care much about the exact month. If the reason is a slow change in supply, starting four months later ought to give a similar answer.

The figure uses an invented asset with an event every 40 months. The first rule buys at the event and holds for 26 months. The second does the same, four months later.

<picture><source media="(max-width: 600px)" srcset="assets/halving-calendar-shift-mobile.png"><img src="assets/halving-calendar-shift.png" alt="An invented price rises from 100 to 200 by month 26, drops to 110 by month 30 and returns to 100 by month 40. Holding from month 0 to 26 gains 100%. Holding from month 4 to 30 gains 0%." width="100%"></picture>

One doubles the money. The other makes nothing. Nearly all of the difference comes from a single fall, between months 26 and 30, that the first rule avoids and the second does not. The rule has not discovered a cycle here. It has found one date on which to be absent.

The example was built to make that point, and it copies neither Bitcoin's history nor any rule of ours. An average over three cycles can hide a failure in one of them. Ask to see each cycle separately, and the rule moved by a few months in both directions.

## Four years is a crowded cycle

Suppose a calendar does survive. Was it the halving?

All four halvings fell in the year of a presidential election in the United States: 2012, 2016, 2020 and 2024. A calendar based on elections would have picked almost the same periods. Interest rates, the supply of credit and investors' appetite for risk also move in waves that last several years. So does the memory of the last crash. With three cycles, these explanations cannot be told apart by looking at prices.

Bitcoin has changed as well. Each halving removes fewer new coins than the one before, from 25 per block in 2012 to 3.125 in 2024, while the market has grown and its owners have changed. The cycles are hardly repeated draws from the same experiment, so even “three” overstates how much we have.

There is also a reason to doubt an easy profit. The schedule has been public from the start. If everyone knows that supply will slow on a certain date, buyers need not wait for the date. This does not rule out an effect, since markets can be slow and demand can surprise. It puts the burden on whoever claims that a known event is still not in the price.

## How long would a proper test take?

Say a calendar is truly right in three cycles out of four, a remarkable rule. To have an 80% chance of telling it from a coin toss, at the usual 5% standard, would take about 28 completed cycles. At four years each, that is more than a century. If it were right nine times in ten, about 11 cycles would do.

Waiting is therefore not a practical answer, and neither are more daily data. The better course is to test the *mechanism*, where there is more to observe: what miners sell, how much new supply matters beside ordinary trading, and whether demand responds when the supply slows. Such evidence can accumulate between halvings.

## What this does not show

We have not shown that the halving is irrelevant, that Bitcoin's price has no cycles, or that any particular rule will fail. The simulated returns were independent from month to month. Real ones come in stretches of calm and turmoil, so the exact percentages would differ. The coin-toss sums treat cycles as separate and alike, which is generous to the rule.

We used no Bitcoin prices, and nothing here is a view on what Bitcoin will do next.

## What would change our view

A rule written down before the cycle it is judged on, right in several cycles that follow, and little affected by moving it a few months. Or direct evidence that slower supply moves the price, measured separately from interest rates and appetite for risk. The first will take decades. The second might not.

## Read next

[Bitcoin's 200-Day Moving Average](bitcoin-200-day-moving-average.md) tests a rule that trades far more often, and finds that the day of the trade matters there too. [How Much Backtest History Is Enough?](how-much-backtest-history-is-enough.md) works out how long a record must be before it can settle an argument.

## References

1. Nakamoto, S. (2008). Bitcoin: A peer-to-peer electronic cash system. [bitcoin.org/bitcoin.pdf](https://bitcoin.org/bitcoin.pdf). Describes the payment of new coins to miners. The halving schedule itself is in the software.
2. Bitcoin Core. [Source code](https://github.com/bitcoin/bitcoin). The halving interval of 210,000 blocks is set in the network parameters.
3. Block times for heights 210,000, 420,000, 630,000 and 840,000, read from two public block explorers on 26 December 2026: [mempool.space](https://mempool.space/) and [blockstream.info](https://blockstream.info/). The fourth was stamped nine minutes after midnight UTC, so it fell on 19 April in the Americas.

---

**Cite as:** Pantheon Research (2026). “Does the Bitcoin Halving Really Predict Returns?” *Pantheon Open Research*, OR-16, 26 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/bitcoin-halving-cycles.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
