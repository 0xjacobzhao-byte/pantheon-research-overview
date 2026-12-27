# Can a Good Ranking Pick the Wrong Stocks?

**Yes. The two invented models below earn exactly the same score for ranking twelve shares. Buy each one's two favourites, and one pair gains 5.5% while the other loses 1.5%.**

*[Pantheon Open Research](README.md) · OR-29 · 27 December 2026 · Invented companies and returns only · Worked example with code to run*

A model that ranks shares is often judged by one number: how closely its order matched what happened next. An investor does something narrower. They buy a few names from the top. Those are two different tests, and a model can pass the first and fail the second.

The twelve companies here are invented, and so are their returns. The example shows what is possible. It does not show how often it happens.

## What the score measures

Give each company a predicted rank, from 1 for the one the model likes least to 12 for its favourite. A year later, rank the companies again by what they returned, from 1 for the worst to 12 for the best.

**Rank correlation** compares the two lists. It is +1 if the order is the same and −1 if it is exactly reversed. It averages zero for a model that is only guessing. To work it out, take the gap between the two ranks of each company and square it. With twelve companies and no ties:

> **Rank correlation = 1 − 6 × (sum of squared gaps) ÷ (12 × 143)**

The 143 is 12 × 12 − 1. This is Spearman's version, and it uses only the order. The better-known Pearson correlation uses the returns themselves, so one very large return can change it.

In each of our models, two companies are six places out and six are two places out. The squared gaps add up to 2 × 36 + 6 × 4 = 96, and the score is **0.66**.

## Same score, different portfolio

Fix the decision before looking at the outcome. Put equal money into the model's two highest-ranked shares, hold them for one year, and compare that with equal money in all twelve over the same year.

The twelve returns are −6%, −5%, −4%, −3%, −2%, −1%, +1%, +2%, +3%, +4%, +5% and +6%. Owning everything therefore returns exactly 0%.

<picture><source media="(max-width: 600px)" srcset="assets/ranking-same-score-mobile.png"><img src="assets/ranking-same-score.png" alt="Two scatter charts of return against predicted rank for twelve invented companies. Both models have a rank correlation of 0.66. Model A orders ten companies perfectly, but its two favourites return minus 2% and minus 1%, so buying them loses 1.5%. Model B orders ten companies perfectly, but its two least-liked companies return 1% and 2%. Its two favourites return 5% and 6%, so buying them gains 5.5%. All twelve companies average 0%." width="100%"></picture>

Model A puts ten of the companies in perfect order among themselves. Its mistake is its two favourites, which belonged in the middle. They return −2% and −1%.

Model B makes the mirror image of that mistake. The two companies it likes least belonged in the middle. Its favourites return +5% and +6%.

## Where the mistakes fall

There is another way to judge a ranking. Take the companies two at a time and ask whether the one ranked higher did better. Twelve companies make 66 pairs. Both models get 54 pairs right and 12 wrong.

- In Model A, **all 12** wrong pairs include a share you bought.
- In Model B, **none** of them does.

The score cannot see this, because a gap between two ranks counts the same wherever it falls in the list. Your money sits at one end of the list. Here 45 of the 66 pairs are between two companies you did not buy. Pick 25 shares from a list of 500, and that is true of 90% of the pairs.

How far can this go? With 500 shares, a model could put the 25 worst of the year at the very top, order the other 475 perfectly, and still score 0.71. That case was built to show the limit. It is not a guess at what real models do.

## The better model depends on the decision

Model A looks like the poor one. Change what you do with the ranking, and that changes too. All holdings below are equal in size.

| You buy | Model A | Model B |
|---|---:|---:|
| Top two | −1.5% | **+5.5%** |
| Top four | +2.0% | **+4.5%** |
| Top six | +2.5% | +2.5% |
| All but the bottom four | **+2.25%** | +1.0% |
| All twelve | 0.0% | 0.0% |

Buy six, and the two are level. Use the ranking only to avoid the four lowest names, and Model A is the better one. Neither deserves to be called better until you say how it will be used.

Weights matter in the same way. Put three quarters of the money into Model A's favourite and a quarter into its second choice, and the loss is 1.25% instead of 1.5%.

The table is not a menu. If you choose the row after seeing the results, you are searching for a winner, and [a search can find one in pure luck](winning-strategy-no-alpha.md).

```python
def score(ranks):                          # ranks by result, least-liked company first
    n = len(ranks)
    gaps = sum((predicted - actual) ** 2 for predicted, actual in enumerate(ranks, 1))
    return 1 - 6 * gaps / (n * (n * n - 1))

# returns in %, from the company each model likes least to its favourite
model_a = [-6, -5, -4, -3, 1, 2, 3, 4, 5, 6, -2, -1]
model_b = [1, 2, -6, -5, -4, -3, -2, -1, 3, 4, 5, 6]

for returns in (model_a, model_b):
    ranks = [sorted(returns).index(r) + 1 for r in returns]
    print(round(score(ranks), 2), [sum(returns[-k:]) / k for k in (2, 4, 6, 8, 12)])
# 0.66 [-1.5, 2.0, 2.5, 2.25, 0.0]
# 0.66 [5.5, 4.5, 2.5, 1.0, 0.0]

worst_25_on_top = list(range(26, 501)) + list(range(1, 26))
print(round(score(worst_25_on_top), 2))
# 0.71
```

## Two things a rank leaves out

**Size.** Suppose the best company had returned 60% instead of 6%. No rank changes, so both scores stay at 0.66. But owning all twelve now returns 4.5%. Model B's pair returns 32.5%, and Model A's pair still loses 1.5%.

**The market.** Go back to the original returns and add 10 points to every one. Again no rank changes. Model A's pair now *gains* 8.5%, while all twelve gain 10%. The loss has gone, but the pair still trails by 1.5 points. That gap is the test of selection, and it needs a fair comparison: the same list of companies, over the same dates, weighted in the same way.

## So is the score useless?

No. A positive rank correlation, measured honestly over many periods, is evidence that a model knows something about the list as a whole. The more closely a portfolio follows the entire ranking, with more in the higher names and less in the lower ones, the more of that knowledge can reach it. Equal money in everything uses none of it.

What the score cannot tell you is how much of it reaches a portfolio of a few names. Research on portfolio construction measures a related gap. The *transfer coefficient* describes how closely a portfolio's actual weights follow the manager's forecasts, once there are rules such as no short selling [[1]](#references). A model can forecast well and still pass little of that on.

## Test your own ranking

1. **Write the decision down first.** How many names, what weights, how long, and compared with what.
2. **Look at every group.** Split the list into, say, five groups and compare their returns from bottom to top. One number hides where the ranking works.
3. **Measure the group you would buy** against the whole list, over the same dates.
4. **Repeat it over many separate periods.** One year and two shares prove nothing in either direction. Here is [how much history that can take](how-much-backtest-history-is-enough.md).
5. **Subtract [the cost of trading](how-much-alpha-survives-trading-costs.md).**

## What this does not show

It does not show that highly ranked shares tend to disappoint, or that a positive score is a warning. We placed the mistakes by hand. We also chose a score high enough to make the picture clear. Do not expect 0.66 from a real model of share returns. One invented year says nothing about expected returns.

## What would change the conclusion

The arithmetic will not change. Evidence can show whether the gap matters for your model. If the names you would buy beat the whole list over many separate periods, after costs, the ranking works for your purpose. If only the score is good, you have a ranking and do not yet have a portfolio.

## Read next

[How Much of Your Portfolio Actually Earns the Alpha?](portfolio-share-that-earns-alpha.md) takes the next step, from the chosen shares to the whole account. [The Cost of Avoiding Bad Companies](cost-of-avoiding-bad-companies.md) looks at the other end of the list.

## References

1. Clarke, R., de Silva, H. and Thorley, S. (2002). Portfolio constraints and the fundamental law of active management. *Financial Analysts Journal*, 58(5), 48–66. [doi.org/10.2469/faj.v58.n5.2468](https://doi.org/10.2469/faj.v58.n5.2468)

---

**Cite as:** Pantheon Research (2026). “Can a Good Ranking Pick the Wrong Stocks?” *Pantheon Open Research*, OR-29, 27 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/good-ranking-wrong-stocks.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
