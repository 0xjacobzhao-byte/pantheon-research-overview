# Should You Trade Every Stock Rating Change?

**Acting costs money and so does waiting. Both can be estimated before you trade.**

*[Pantheon Open Research](README.md) · OR-21 · 26 December 2026 · Invented companies only · Synthetic demonstration with code to run*

A stock you own was rated Buy last week. This week it is Hold. Should you sell?

Most advice answers with temperament: be disciplined, or be patient. A calculation does better. Trading on a change has a known cost. Waiting has an uncertain one, because the share may fall behind while you wait. This note compares the two with five invented companies and arithmetic you can check. It reports nothing about how any real rating performed.

## Five shares, twelve weeks

You hold $20,000 in each of five shares, all rated Buy. Every trade costs 0.25% of the amount, or $50. A share you sell stays in cash until it is bought back. To isolate the cost of trading, no price moves for now.

Four rules treat the same ratings differently. All of them sell at once on a Sell. They differ only in what they do about a Hold.

- **Follow every change.** Own a share only while it is rated Buy.
- **Look once every four weeks.** Act on whatever the rating is then.
- **Wait for a second week.** Act only if the new rating is still there a week later.
- **Keep anything rated Hold.** Buy on Buy, but sell only on Sell.

After twelve weeks every portfolio is brought into line with the final ratings, and pays for it.

<picture><source media="(max-width: 600px)" srcset="assets/rating-changes-four-rules-mobile.png"><img src="assets/rating-changes-four-rules.png" alt="Weekly ratings of five invented shares over twelve weeks. Larch and Pine waver between Buy and Hold and return to Buy. Maple falls to Hold in week 5 and stays there. Oak falls to Sell in week 7. Quince stays at Buy. Following every change takes 10 trades and costs 500 dollars. Looking every four weeks, waiting for a second week or keeping every Hold each takes 2 trades and costs 100 dollars." width="100%"></picture>

| Rule | Trades | Cost | Share-weeks spent owning a Hold |
|---|---:|---:|---:|
| **Follow every change** | 10 | $500 | 0 |
| **Look once every four weeks** | 2 | $100 | 7 |
| **Wait for a second week** | 2 | $100 | 5 |
| **Keep anything rated Hold** | 2 | $100 | 11 |

*One share owned for one week while rated Hold is one share-week.*

The patient rules save $400, or 0.4% of the portfolio, in three months. Eight of the ten trades achieved nothing: Larch and Pine were sold and bought back, twice each.

## What the saving has to pay for

The last column is the price of patience. Look at Maple. Its downgrade was real, and the four-weekly rule sold it three weeks late.

Leave Larch and Pine aside for a moment, and let Maple's price move. If it did no worse than cash in those three weeks, you kept the whole $400. If it fell 2%, you lost $400 on a position of $20,000 and the saving was gone. If it fell 10%, you lost $2,000 to save $400.

So **a drop in turnover is not a gain**. It is a known saving set against an unknown cost. A report that shows only the first half has not answered the question.

There is a second trap. Suppose we had stopped the clock without the final adjustment. The last rule would still own Maple and would show one trade instead of two. That sale was postponed, not avoided. A comparison of trading rules should end with every portfolio in the same place.

## A rule you can use

Suppose you would replace a downgraded share with another one. Let *p* be the chance that the change is reversed before you next look, and *c* the cost of one trade.

- **Act now:** two trades, plus two more if the change is reversed.
- **Wait:** no trades if it is reversed, two if it is not.

On average waiting saves 4 × *p* trades. It pays when

> **the lag you expect while waiting is smaller than 4 × *p* × *c***

The lag is how far you expect the downgraded share to fall behind its replacement before you next look.

| Chance of reversal | Trade costs 0.10% | 0.25% | 0.40% |
|---|---:|---:|---:|
| 10% | 0.04% | 0.10% | 0.16% |
| 25% | 0.10% | **0.25%** | 0.40% |
| 50% | 0.20% | 0.50% | 0.80% |

Take the middle cell. A share expected to lag by 3% a year lags by about 0.25% in a month. With one change in four reversed and trades at 0.25%, waiting a month costs about as much as it saves. If you trade more cheaply, act. If ratings often flip back, wait.

If you sell into cash and do not buy a replacement, halve the figures.

## When not to wait

The table also shows what patience cannot do. No cell reaches 1%. News that could move a share by 10% in a month, such as doubtful accounts, a broken loan agreement or a withdrawn dividend, is far outside it. That is why every rule above sells at once on a Sell.

It helps to sort changes by cause.

- **The company changed.** Results, debt or management are worse. The lag may be large. Act.
- **The price changed.** The share rose past its estimated value, and a small fall would restore the Buy. Reversals are likely, and waiting often makes sense.
- **The method changed.** If many ratings move on the same day, ask whether the companies changed or the publisher's formula did. The old opinion is gone, so do not ignore it, but there is rarely a reason to hurry.
- **The rating vanished.** Missing data is not a Hold. The reason for owning the share has been withdrawn, and carrying on as before is a decision you should make openly.

## Four ways a waiting rule goes wrong

**Short lists.** Suppose that 19 of 20 shares lose their Buy and only one remains acceptable. A rule that stays fully invested in acceptable shares puts everything into that one. Set a limit for each position and let the rest sit in cash.

**Drift.** Keeping every Hold fills a portfolio with shares nobody would buy today. Check now and then how much of your money is in current Buys.

**Unlucky dates.** A monthly check on the first Friday can miss what a check on the third would catch. If your result depends on the date, you have learned about the calendar.

**One wild month.** If a single burst of changes supplies most of the saving, expect less in a quiet year. Do not multiply that month by twelve.

## What the research says

A study of American analyst recommendations found that buying the best-rated shares and selling the worst-rated short, with daily rebalancing, earned over 4% a year more than its risks would explain, before costs. Reacting later or trading less often reduced them. The trading needed was so heavy that returns after costs were not reliably above zero [[1]](#references). Both sides of our calculation appear in that one result: delay had a cost, and so did speed.

Work on many other stock signals found that the most effective simple way to cut costs was a stricter test for buying than for keeping [[2]](#references). That is our fourth rule. It came from signals with a fine-grained ranking. A rating with three or four steps is much coarser, so do not assume that the result carries over. Theory adds that slowly fading signals deserve more weight than fast ones when trading is costly [[3]](#references).

## What this does not show

The five shares were built to make the point, with two that waver and one that truly weakens. A different set would favour a different rule. We have not shown that any of these rules improves returns, and we make no claim about Pantheon's own ratings. Taxes, spreads that widen in stress, and the effect of your own orders on the price are left out.

## What would change the conclusion

Evidence that shares keep falling quickly after a downgrade would favour acting at once. Evidence that most changes are undone within weeks would favour waiting. You can collect the second kind yourself: write down each change for six months and count how many are reversed.

## Check the arithmetic

B is Buy, H is Hold, S is Sell. The first letter is the day you bought.

```python
RATINGS = {"Larch": "BHBHBBBBBBBBB", "Maple": "BBBBBHHHHHHHH", "Oak": "BBBBBBBSSSSSS",
           "Pine": "BBHBBBBBBHBBB", "Quince": "BBBBBBBBBBBBB"}

def follow(ratings, rule):
    own, trades, weeks_on_hold = True, 0, 0
    for week in range(1, len(ratings)):
        now, before, last = ratings[week], ratings[week - 1], week == len(ratings) - 1
        want = own
        if now == "S":
            want = False
        elif last or rule == "every change":
            want = now == "B"
        elif rule == "four weeks" and week % 4 == 0:
            want = now == "B"
        elif rule == "second week" and now == before:
            want = now == "B"
        elif rule == "keep hold":
            want = now == "B" or own
        trades += want != own
        own = want
        weeks_on_hold += own and now == "H"
    return trades, weeks_on_hold

for rule in ("every change", "four weeks", "second week", "keep hold"):
    results = [follow(r, rule) for r in RATINGS.values()]
    trades = sum(t for t, _ in results)
    print(rule, trades, trades * 20000 * 0.0025, sum(w for _, w in results))
```

## Read next

[Your Strategy Makes 3% Alpha. How Much Can You Actually Keep?](how-much-alpha-survives-trading-costs.md) explains what belongs in the cost of a trade. [The Hardest Investment Decision Is When to Sell](when-to-sell-a-stock.md) asks how to tell whether a sale was a good one.

## References

1. Barber, B., Lehavy, R., McNichols, M. and Trueman, B. (2001). Can investors profit from the prophets? Security analyst recommendations and stock returns. *The Journal of Finance*, 56(2), 531–563. [doi.org/10.1111/0022-1082.00336](https://doi.org/10.1111/0022-1082.00336)
2. Novy-Marx, R. and Velikov, M. (2016). A taxonomy of anomalies and their trading costs. *The Review of Financial Studies*, 29(1), 104–147. [doi.org/10.1093/rfs/hhv063](https://doi.org/10.1093/rfs/hhv063)
3. Gârleanu, N. and Pedersen, L. H. (2013). Dynamic trading with predictable returns and transaction costs. *The Journal of Finance*, 68(6), 2309–2340. [doi.org/10.1111/jofi.12080](https://doi.org/10.1111/jofi.12080)

---

**Cite as:** Pantheon Research (2026). “Should You Trade Every Stock Rating Change?” *Pantheon Open Research*, OR-21, 26 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/trading-on-rating-changes.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
