# Your Strategy Makes 3% Alpha. How Much Can You Actually Keep?

**It depends on two numbers the headline leaves out: how long you hold, and what each trade costs.**

*[Pantheon Open Research](README.md) · OR-20 · 26 December 2026 · Invented inputs only · Worked example with code to run*

A backtest says that your strategy beats its benchmark by 3 points a year before costs. Those 3 points are its alpha. How much of it reaches you?

The 3 points are an assumption, chosen to make the arithmetic easy. Nothing below shows that such an advantage exists, and no figure here comes from real trading. The purpose is to show how quickly an advantage of that size can disappear, and which numbers to ask for before you trade.

## One position, two trades

Every position is bought once and sold once. Suppose each trade costs 0.25% of its value, including commission, half the bid-ask spread and slippage (the price moving before your order is filled). Then the position must earn 0.50% more than the benchmark before you keep anything. That is true whether you hold it for a week or for five years.

A 3% yearly advantage produces 0.50% in two months. So there is a break-even holding period:

> **Break-even holding period, in years = 2 × cost per trade ÷ yearly advantage**

Here it is 2 × 0.25% ÷ 3% = one sixth of a year. Hold for less than two months on average, and a real 3% advantage becomes a loss.

<picture><source media="(max-width: 600px)" srcset="assets/alpha-after-costs-mobile.png"><img src="assets/alpha-after-costs.png" alt="Points a year kept from an assumed 3-point advantage, by average holding period. At 0.10% a trade: 2.9 for two years, 2.8 for one year, 2.6 for six months, 2.4 for four months, 1.8 for two months and 0.6 for one month. At 0.25%: 2.75, 2.5, 2.0, 1.5, 0 and minus 3.0. At 0.40%: 2.6, 2.2, 1.4, 0.6, minus 1.8 and minus 6.6." width="100%"></picture>

| Average holding period | Portfolio replaced each year | Cost per trade that leaves nothing |
|---|---:|---:|
| 2 years | 0.5 times | 3.00% |
| 1 year | once | 1.50% |
| 6 months | 2 times | 0.75% |
| 4 months | 3 times | 0.50% |
| 2 months | 6 times | 0.25% |
| 1 month | 12 times | 0.125% |

*Compounding changes the figures in the chart by less than 0.2 points.*

You can rebuild both with this:

```python
alpha = 3.0                                   # points a year, assumed
for replaced in (0.5, 1, 2, 3, 6, 12):        # times the portfolio is replaced in a year
    kept = [alpha - 2 * replaced * cost for cost in (0.10, 0.25, 0.40)]
    print(replaced, [round(k, 2) for k in kept], "break-even", alpha / (2 * replaced))
```

Three mistakes are common here.

- **Counting one side.** Replacing the whole portfolio means selling it and buying another. That is two trades.
- **Counting the spread twice.** If your cost per trade already includes half the spread, do not subtract the spread again.
- **Forgetting the benchmark.** If the benchmark also trades, compare the two after both have paid.

## Small orders are expensive orders

Percentages hide minimum fees. Suppose a broker charges at least $5 per order. On an order of $500 that is 1%, four times the 0.25% above. A 3% advantage then needs an average holding period of eight months just to break even.

A portfolio of $10,000 split into 20 positions places orders of exactly that size. Replace it twice a year and the 80 orders cost $400, or 4% of the portfolio. If the same $5 still covers each order, a portfolio of $100,000 pays 0.4%. Only the size of the account changed.

Currency conversion works the same way. If converting costs 0.50% and you convert on every trade, replacing the portfolio twice a year costs 2 points a year. Convert once and keep the foreign currency between trades, and you pay it once.

## Being late: a cost, and a source of noise

Suppose you act five trading days after the signal. Hold for six months, trade at 0.25%, and change only how quickly the advantage fades:

| Half of the advantage is gone after | Kept, out of 3 points |
|---|---:|
| (You act at once, for comparison) | 2.0 |
| 63 trading days | 1.8 |
| 21 trading days | 1.5 |
| 5 trading days | 0.5 |
| 1 trading day | −0.9 |

A slow idea forgives a slow investor. A fast one does not. If you have already used the later price in your test, do not subtract a further "delay cost". That counts the same loss twice.

There is a second effect, and it is easy to misread. Take a rule that moves between shares and cash six times a year, in a market with 18% volatility. Assume it has **no skill whatsoever**. Acting three days late still moves its result for the year, by about 4.8 points up or down. That is one standard deviation, so about one year in three moves by more. The average change is zero.

So if a backtest looks good on Tuesday's price and poor on Friday's, that alone does not prove that the signal faded over three days. The result may have been partly luck on either day. Real fading should get steadily worse with each day of delay, across many separate signals.

## The trades you miss

Orders do not always fill. If a quarter of your orders fail at random and that money sits in cash, you lose a quarter of the advantage and also whatever the market earned over cash. If the market earns 5 points more than cash, the 2.0 points kept in the six-month case fall to 0.25: three quarters of 2.0 is 1.5, less a quarter of 5.

Misses are not always random. If the orders that fail are the ones where the price ran away because the idea was right, you keep the weaker trades. The gap between a strategy on paper and the same strategy in an account, missed trades included, has long been called implementation shortfall [[1]](#references).

At some size, your own orders move the price. A common rule of thumb says that this cost grows with the square root of the order. Research on large US orders found that the rule fits well only over a limited range of sizes [[2]](#references). How much money a strategy can hold depends on a number you would have to measure with your own trades. Without that measurement, a capacity figure is a guess.

## The least certain number

In the six-month example, 2.0 points survive. Replacing the portfolio six times a year instead of twice removes them all. So does an advantage of 1 point instead of 3.

These inputs differ in how well you can know them. You can count your turnover and measure your costs. The advantage itself is much harder to check. If a strategy's return differs from its benchmark by 6 points in a typical year, ten years of data leave a 90% interval of about 3 points on either side of the measured advantage. A 3-point lead after ten years can still be nothing.

You will certainly pay costs. The advantage is only an estimate. That is the reason to do this calculation first.

## Before you trade a backtest

Write down four numbers:

1. The average holding period.
2. The full cost of one trade at your order size, minimum fee included.
3. The break-even holding period: 2 × cost ÷ advantage.
4. What is left if you are a few days late and a quarter of the orders fail.

If the answer survives only when every number is favourable, the strategy depends on its execution, and you have not tested that yet.

## What this does not show

All figures are arithmetic on invented inputs. They say nothing about what any real strategy earns or what Pantheon pays to trade. The delay table assumes that the advantage fades at a constant rate over a holding period of 126 trading days with an unchanged exit date. The noise figure assumes independent daily returns. Taxes, borrowing and fund fees are left out, and all three would lower the result.

## What would change the conclusion

Measured costs well below the ones used here would shorten the break-even period in proportion. Nothing removes it, because a position that is closed has always been traded twice.

## Read next

[How Much of Your Portfolio Actually Earns the Alpha?](portfolio-share-that-earns-alpha.md) follows what is left into the whole account. [Should You Trade Every Stock Rating Change?](trading-on-rating-changes.md) applies this arithmetic to one decision. [How Much Backtest History Is Enough?](how-much-backtest-history-is-enough.md) explains why the advantage is the hardest number to know.

## References

1. Perold, A. F. (1988). The implementation shortfall: Paper versus reality. *The Journal of Portfolio Management*, 14(3), 4–9. [doi.org/10.3905/jpm.1988.409150](https://doi.org/10.3905/jpm.1988.409150)
2. Zarinelli, E., Treccani, M., Farmer, J. D. and Lillo, F. (2015). Beyond the square root: evidence for logarithmic dependence of market impact on size and participation rate. *Market Microstructure and Liquidity*, 1(2), 1550004. [arxiv.org/abs/1412.2152](https://arxiv.org/abs/1412.2152)

---

**Cite as:** Pantheon Research (2026). “Your Strategy Makes 3% Alpha. How Much Can You Actually Keep?” *Pantheon Open Research*, OR-20, 26 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/how-much-alpha-survives-trading-costs.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
