# The Hardest Investment Decision Is When to Sell

**A selling rule can be right on six sales out of ten and still add nothing.**

*[Pantheon Open Research](README.md) · OR-18 · 26 December 2026 · Invented prices, with one check on US companies from 2013 to 2026 · Simulation with code to run*

You sold, and the share then did worse than whatever you bought instead. It feels like skill. Do that on six sales out of ten and it looks like a method.

It may be neither. In a simulated market where nothing can be predicted, a common stop-loss rule was right on 62% of its sales and added nothing to the result. Sales made at random were right 62% of the time as well.

Professionals find selling hard too. In a study of institutional investors, their purchases showed skill, while their sales did substantially worse than selling other holdings at random [[1]](#references).

To find out whether a selling rule is any good, do not count its good sales. Compare it with a sale that moved the same money on the same day *without choosing* which share to sell.

## A stop-loss that is right 62% of the time

We simulated 20,000 stocks for five years. Each had the same average growth, 7% a year compounded continuously, which turns $1 into about $1.42 in five years. Each had a volatility of about 35%, which is typical for a single stock. Past prices said nothing about future ones. Prices are weekly, and each sale is filled one week after the signal. We put $1 into every stock and sold any that fell 25% below its purchase price. The money from each sale went into an index growing at the same 7%. Each trade cost 0.25%.

<picture><source media="(max-width: 600px)" srcset="assets/sales-that-look-right-mobile.png"><img src="assets/sales-that-look-right.png" alt="Two panels for simulated stocks with no pattern. Share of sales that beat keeping the stock: 62% for a stop 25% below purchase and 62% for the same number of sales made at random. Average value of 1 dollar after five years: 1.42 if held, 1.41 with the stop, 1.41 with random sales." width="100%"></picture>

The stop sold 68% of the stocks, and 62% of those sales beat keeping the stock. Yet the average stock ended at $1.42 if held and $1.41 with the stop. The difference is about the size of the trading costs.

How can a rule be right so often and gain nothing? Stock returns are lopsided. Most stocks end behind the average, and a few end far ahead. Sell any stock at random, buy the average, and you will usually look clever. The minority of sales that go wrong include the stocks that multiply several times, and those cost as much as all the small wins put together.

So a list of good sales is not evidence. You can repeat this in a second or two, here without trading costs:

```python
import numpy as np

rng = np.random.default_rng(7)
stocks, weeks = 100_000, 260                          # five years
growth, swing = 0.07 / 52, 0.35 / np.sqrt(52)         # 7% a year on average, 35% volatility
steps = rng.normal(growth - swing**2 / 2, swing, (weeks, stocks)).astype("float32")
price = np.exp(np.cumsum(steps, axis=0))
index = np.exp(growth * np.arange(1, weeks + 1))      # same average return, no risk

hit = price <= 0.75                                   # 25% below purchase
sold = hit[:-1].any(axis=0)
week = np.where(sold, hit.argmax(axis=0) + 1, weeks - 1)   # filled one week later
fill = price[week, np.arange(stocks)]
rule = fill * index[-1] / index[week]
hold = price[-1]

print("hold %.2f   stop %.2f" % (hold.mean(), rule.mean()))
print("sales that beat holding: %.0f%%" % (100 * (rule > hold)[sold].mean()))
```

It prints `hold 1.41   stop 1.41` and `sales that beat holding: 63%`. The small differences from the figure are chance and trading costs.

## Two rules in three worlds

A sale helps only if the stock would have done worse than what replaces it. So we ran two opposite rules in three worlds with the same average return. In one, past prices mean nothing. In another, trends tend to continue. In the third, prices tend to return to a normal level.

The control sells the same amount of money on the same days, spread over every stock still held. It has the rule's timing and costs, and no opinion about stocks. This is stricter than the random sales in the figure, which matched only the number of sales and their dates.

| World | Sell 25% below purchase | Sell after doubling | Same money, no choice |
|---|---:|---:|---:|
| Past prices mean nothing | 1.41 | 1.40 | 1.41 |
| Trends continue | **1.49** | **1.29** | 1.41 |
| Prices return to normal | **1.20** | **1.61** | 1.41 |

*Average value of $1 after five years. Each rule has its own control, and both controls round to 1.41 in every world. Holding gives 1.42 in all three. Proceeds go into the index. Differences of about 0.01 are noise.*

**Cutting losers and taking profits are opposite bets.** The world that rewards one punishes the other. "Cut your losses" and "nobody goes broke taking a profit" cannot both be general rules for the same stocks. Each is a claim about how prices behave *after* the signal. Kaminski and Lo reach a matching conclusion for simple stop-loss rules that move the money into a safer asset. If prices follow a random walk, the rule lowers the expected return, because the money then earns less. If there is momentum, it can add value [[2]](#references).

## What happened with real companies

We replayed buying about 600 large, profitable US companies outside finance at each quarter-end from mid-2013 to mid-2021, and followed each purchase for five years. Prices and accounts were rebuilt, approximately, from company accounts and institutional holdings reports filed with the US Securities and Exchange Commission. We had studied this history before, so this is a check and not a fresh test. Six simple rules decided when to sell: falling operating profit, a loss, a price that had outrun earnings, a falling price, a fixed stop and a trailing stop.

- **Most sales looked right.** Between 54% and 57% beat keeping the stock when the proceeds went into an equal mix of similar companies.
- **With the proceeds spread equally, no rule beat holding.** All six ended slightly behind, by 0.2 to 0.8 points a year after costs of 0.40% a trade. That is within the margin of error, once we allow for the twelve combinations of rule and destination that we tried.
- **None showed that it could choose.** Against the same money sold without choosing, the gaps ran from −0.1 to +0.3 points a year, all within the margin of error. The test could have missed an advantage of up to about 1 point a year for the three price-based rules, and about 0.4 for the others.
- **The destination changed the answer.** With the proceeds in a mix weighted towards the largest companies, which did better in those years, all six ended ahead, again within the margin of error. The sales were the same.

This says little about real stop orders. We saw prices only at quarter-ends, in one mostly rising period, so nothing here shows how a stop works from day to day or in a long bear market.

## Where the money goes matters as much as the sale

Put the simulated stop's proceeds in cash at 3% instead of the index. In the first world the average falls from $1.41 to $1.33. The choice of stocks did not get worse. The investor simply owned less of a market that rose. In a falling market the opposite happens, and any rule that raises cash looks wise. So the control must keep its proceeds in the same place, for the same time.

## Three things a stop does not do

**It does not guarantee the price.** Suppose a stock closes at $1.15 and opens at $0.55 after bad news. A stop at $0.75 is filled at $0.55.

**It does not tell a decline from a crash that recovers.** In one invented path a stock slides steadily from $1 to $0.25, and the stop leaves $0.83 in cash after five years. In another the stock crashes and then recovers to $1.90. The same stop leaves the same $0.83.

**It does not tell you when to return.** After a year in cash at 3%, buying back pays only if the price is no more than about 2.5% above the sale price, after paying for both trades.

Tax raises the bar. Suppose a stock has doubled, gains are taxed at 20%, and it would grow another 40%. Sell now, and the replacement must grow by 44% to leave you with as much, once both are sold and taxed.

## Before you sell

1. **What do I expect to happen after this signal, and why?** Without an answer, the rule is a habit.
2. **Where will the money go, and is that better?** Selling is half of a decision.
3. **What would bring me back?** Decide before the sale, with a price.
4. **Is the business worse, or only the price higher?** They are different claims and need different evidence.
5. **Better than what?** Compare with moving the same money without choosing. Count money, not wins.

Holding needs the same scrutiny. In the first simulated world 18% of the stocks lost more than half their value, and the stop prevented every one of those outcomes. That is a real benefit for someone who owns three stocks. It narrows the range of results without raising the average, and owning more stocks narrows the range too.

## What this does not show

The simulated worlds were built to show a mechanism. We do not know which of them real shares resemble, and it may change. How far 1.49 and 1.20 lie from 1.41 depends on how strong we made the patterns. Averages carry a sampling error of about 0.01. The 62% for random sales comes from a larger run of 400,000 stocks. In the run of 20,000 it was 63%. In the historical check the margin of error is a 90% interval that treats each calendar year as one observation, and the five-year periods overlap heavily. Its main results were rebuilt with separate code by a second reader within the programme, an AI system.

## What would change our view

A rule, fixed in advance, that beats the same money sold without choosing by more than its margin of error, on daily prices and through at least one long decline.

## Read next

[Is Waiting for a Better Entry Worth It?](waiting-for-a-better-entry.md) asks the same question of purchases. [Bitcoin's 200-Day Moving Average](bitcoin-200-day-moving-average.md) compares a selling rule with simply owning less.

## References

1. Akepanidtaworn, K., Di Mascio, R., Imas, A. and Schmidt, L. (2023). Selling fast and buying slow: heuristics and trading performance of institutional investors. *The Journal of Finance*, 78(6), 3055–3098. [doi.org/10.1111/jofi.13271](https://doi.org/10.1111/jofi.13271)
2. Kaminski, K. M. and Lo, A. W. (2014). When do stop-loss rules stop losses? *Journal of Financial Markets*, 18, 234–254. [doi.org/10.1016/j.finmar.2013.07.001](https://doi.org/10.1016/j.finmar.2013.07.001). The result is stated in the abstract of the [working paper](https://ideas.repec.org/p/hhs/sifrwp/0063.html).

---

**Cite as:** Pantheon Research (2026). “The Hardest Investment Decision Is When to Sell.” *Pantheon Open Research*, OR-18, 26 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/when-to-sell-a-stock.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
