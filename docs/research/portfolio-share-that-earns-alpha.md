# How Much of Your Portfolio Actually Earns the Alpha?

**Only the part you give it. In our example, a 4-point advantage on 15% of a $200,000 account adds 0.60 percentage points to the whole, and a fixed bill of $1,500 a year takes back more than that.**

*[Pantheon Open Research](README.md) · OR-30 · 27 December 2026 · Invented inputs only · Worked example with code to run*

A strategy is described by what it earns on the money inside it. What it earns beyond a simple alternative, here an index fund, is called its *alpha*. We call it the advantage. You live with what happens to the whole account. Two things stand between them: how much of the account the strategy holds, and the bills that arrive whatever its size.

Every input here is invented. The 4 points are an assumption, and nothing below suggests that such an advantage exists. They are what is left *after* fund fees and after trading costs, which have [their own note](how-much-alpha-survives-trading-costs.md).

## One account, with and without the strategy

You have $200,000 in an index fund. You move 15% of it, $30,000, into an active strategy and leave the other $170,000 alone. Over the year the strategy returns 4 points more than the index fund. Running it costs $1,500 a year for data and software that you would not otherwise buy.

<picture><source media="(max-width: 600px)" srcset="assets/account-and-strategy-dollars-mobile.png"><img src="assets/account-and-strategy-dollars.png" alt="An account of 200,000 dollars: 170,000 in an index fund and 30,000, or 15%, in a strategy. The strategy's 4-point advantage adds 1,200 dollars, or 0.60 points of the whole account. The fixed bill takes 1,500 dollars, or 0.75 points. The result is minus 300 dollars, or minus 0.15 points." width="100%"></picture>

The strategy did exactly what we assumed. It beat the index fund by 4 points, which is $1,200 on $30,000. On the whole account that is 0.60 points. After the bill, you are **$300 behind** where you would have been without it, or 0.15 points.

Being behind is different from losing money. Suppose the index fund returned 6%:

- **Without the strategy:** $200,000 becomes $212,000.
- **With it:** $170,000 grows by 6%, $30,000 grows by 10%, and you pay the bill. You have $211,700.

Both accounts grew. A statement that shows only the second one would never reveal the $300.

## The account size that breaks even

> **Extra dollars = account × share × advantage − fixed cost**
>
> **Break-even account = fixed cost ÷ (share × advantage)**

Here that is $1,500 ÷ (0.15 × 0.04) = **$250,000**. The second formula works only if the advantage is above zero. If it is not, no account is large enough.

Now keep the share, the advantage and the bill the same, and change only the size of the account:

| Account | Extra dollars | Whole account, points |
|---:|---:|---:|
| $50,000 | −$1,200 | −2.40 |
| $100,000 | −$900 | −0.90 |
| $200,000 | −$300 | −0.15 |
| $250,000 | $0 | 0.00 |
| $500,000 | +$1,500 | +0.30 |
| $1,000,000 | +$4,500 | +0.45 |

<picture><source media="(max-width: 600px)" srcset="assets/account-size-break-even-mobile.png"><img src="assets/account-size-break-even.png" alt="Line chart of the change in the whole account's yearly return, by account size. It is minus 0.90 points at 100,000 dollars, minus 0.15 at 200,000, zero at the break-even size of 250,000, plus 0.30 at 500,000 and plus 0.45 at 1 million. A dashed line at 0.60 points marks the most the strategy can add at any size." width="100%"></picture>

The $50,000 account, at −2.40, is too low to fit on the chart. The same strategy costs a small account 2.4 points and adds almost half a point to a large one. The bill is 3% of $50,000 and 0.15% of $1 million.

The chart also has a ceiling. In dollars the benefit keeps growing with the account. As a share of the account it never passes **0.60 points**, because 15% of 4 points is 0.60. "Four points ahead" was never a statement about your whole portfolio.

```python
share, advantage, bill = 0.15, 0.04, 1500

print("break-even", round(bill / (share * advantage)))
# break-even 250000

for account in (50_000, 100_000, 200_000, 250_000, 500_000, 1_000_000):
    extra = round(account * share * advantage - bill)
    print(account, extra, f"{100 * extra / account:.2f} points")
# prints the six rows of the table

index = 0.06                             # what the rest of the account earns
without = 200_000 * (1 + index)
with_it = 170_000 * (1 + index) + 30_000 * (1 + index + advantage) - bill
print(round(without), round(with_it))
# 212000 211700
```

## The bill is certain, the advantage is not

Halve the advantage to 2 points, and the break-even account doubles to $500,000. Let the strategy *trail* by 4 points for a year, and you lose $1,200 against the index fund and still pay the bill. That is $2,700, or 1.35 points of the $200,000 account.

The bill comes every year. Whether the advantage is real can take [decades of results](how-much-backtest-history-is-enough.md) to establish.

**A larger share is not the cure.** At 30% of the account, the break-even falls to $125,000. But twice as much money now depends on one idea. If the strategy trails by 4 points, you are $3,900 behind instead of $2,700. First decide how much you can afford to have in a strategy that might be wrong. Then ask whether the bill makes sense at that share.

## What belongs in the bill

- **Only what you would stop paying** if you dropped the strategy. A data subscription bought for it counts. A computer you already own does not.
- **Nothing twice.** If trading costs and fund fees are already out of the advantage, leave them out here.
- **Your time.** We counted it as free, which flatters the result.

## When the bill is shared

Suppose ten accounts like this one used the same research and split the $1,500. Each pays $150 and is $1,050 ahead. Together they hold $2 million, far above the $250,000 needed.

Sharing divides the bill. It does nothing to make the advantage real.

Size can also work against a strategy, because large orders move prices. A study of US mutual funds found that as the whole active industry grew, a fund's ability to beat its benchmark declined. Its evidence on the size of a single fund was weaker [[1]](#references). We kept the advantage at 4 points for every account. For sums far larger than those in the table, that would be generous.

## Before you pay for a strategy

Write down four numbers:

1. The share of your whole account it will hold.
2. Its advantage over what that money would otherwise earn, after trading costs and fund fees. Try your cautious guess, then half of it.
3. The yearly cost that would disappear without it.
4. The break-even account: the third number divided by the first two multiplied together.

If your account is smaller than the fourth number, the strategy must do better than you assumed just to match leaving the money alone.

## What this does not show

Being above the break-even size does not make a strategy worth having. It says only that the assumed advantage would cover the assumed bill. It ignores tax, and it ignores risk: an equal return earned with larger swings is a worse result.

The arithmetic covers one year, with the bill paid at the end. Do not multiply 0.60 by ten to get a decade. The strategy's share drifts as returns differ, and gains compound.

## What would change the conclusion

Better evidence about the inputs. A lower bill lowers the break-even size in proportion. A larger advantage lowers it too, if it has been measured after costs and over many separate periods. You may also value what you learn from running a strategy. In that case $300 is the price of the lesson in this example, and it helps to know it.

## Read next

[Your Strategy Makes 3% Alpha. How Much Can You Actually Keep?](how-much-alpha-survives-trading-costs.md) covers the trading costs left out here. [Can a Good Ranking Pick the Wrong Stocks?](good-ranking-wrong-stocks.md) asks whether a promising signal becomes an advantage at all.

## References

1. Pástor, Ľ., Stambaugh, R. F. and Taylor, L. A. (2015). Scale and skill in active management. *Journal of Financial Economics*, 116(1), 23–45. [doi.org/10.1016/j.jfineco.2014.11.008](https://doi.org/10.1016/j.jfineco.2014.11.008)

---

**Cite as:** Pantheon Research (2026). “How Much of Your Portfolio Actually Earns the Alpha?” *Pantheon Open Research*, OR-30, 27 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/portfolio-share-that-earns-alpha.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
