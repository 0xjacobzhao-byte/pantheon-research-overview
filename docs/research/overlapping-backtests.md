# How 25 Backtests Became 11 Years of Evidence

**Twenty-five overlapping tests covered only 11 years. Counting each quarter once, as we had planned, cut one result from 1.3 points a year to 0.1.**

*[Pantheon Open Research](README.md) · OR-28 · 27 December 2026 · Correcting an unpublished study of our own, US shares, 2015 to 2026 · Historical simulation, with a synthetic example to run*

We wanted to know whether a rule for choosing shares worked over five years. So we tested it from 25 starting dates, one each quarter, and held every portfolio for five years. That gave 25 portfolios with 20 quarters each, or 500 quarterly results.

Five hundred sounds like a lot. It is the wrong number to be impressed by, and a mistake in how we averaged it made the rule look better than it was. We found the mistake before anything from the study was published.

## Count the calendar

Each portfolio starts only three months after the one before. The first and the second share 19 of their 20 quarters.

<picture><source media="(max-width: 600px)" srcset="assets/overlapping-cohorts-mobile.png"><img src="assets/overlapping-cohorts.png" alt="Timeline of 25 five-year portfolios, each starting one quarter after the last. Together they span 44 calendar quarters, or 11 years. At most two of the portfolios fit without overlapping, such as the two highlighted, and one year is left over." width="100%"></picture>

Put them on one timeline and the 500 results fall in just **44 calendar quarters, or 11 years**. Only two five-year periods fit into that without overlapping. Twenty-five starting dates still have a use: they show that a result does not hang on one lucky day. But they are not 25 separate tests.

Nor are the 44 quarters 44 independent pieces of evidence. The portfolios in neighbouring quarters hold mostly the same shares and live through the same market.

## Some quarters count twenty times

Overlap has a second effect, which is easier to miss. In the first quarter only one portfolio exists. In the middle, twenty do. In the last quarter there is one again.

Take a plain average of all 500 results, and each middle quarter counts twenty times as much as the first or the last.

<picture><source media="(max-width: 600px)" srcset="assets/calendar-weights-mobile.png"><img src="assets/calendar-weights.png" alt="Weight of each of the 44 quarters in the average. When all 500 results count equally, the weight climbs from 0.2% in the first quarter to 4% in the middle and falls back to 0.2%. When each quarter counts once, every weight is 2.3%. The middle 20 quarters carry 69% of the first average and 45% of the second." width="100%"></picture>

If the rule did well in the middle years and badly at the ends, the plain average hides it. This program uses invented results, two points ahead in the middle 20 quarters and two points behind in the other 24:

```python
from collections import Counter

live = Counter(start + age for start in range(25) for age in range(20))
gain = {q: 2.0 if 12 <= q < 32 else -2.0 for q in live}

every_result = sum(gain[q] * n for q, n in live.items()) / sum(live.values())
every_quarter = sum(gain.values()) / len(live)
print(len(live), "quarters,", sum(live.values()), "results")
print(f"each result once {every_result:+.2f}, each quarter once {every_quarter:+.2f}")
```

It prints:

```
44 quarters, 500 results
each result once +0.75, each quarter once -0.18
```

The same returns give a gain or a loss, depending only on how they are averaged.

## What happened to our result

Our written plan said to average the portfolios *within* each quarter first, so that every quarter would count once. Our code averaged all 500 results in one step. It ran without an error, and the output looked reasonable.

The plan and the code had both been fixed before we saw any result, so nobody had picked the kinder version. A second reader, rebuilding the study from the written plan and not from the code, got a different number. That is how the mistake was found.

| The rule's lead, points a year | Each result once (our code) | Each quarter once (our plan) |
|---|---:|---:|
| **Against similar companies** | +1.3 (−0.6 to +3.1) | **+0.1** (−1.9 to +2.2) |
| **Against all companies tested** | +1.4 (−0.6 to +3.4) | **+0.8** (−0.9 to +2.5) |

*90% ranges in brackets. “Similar” means the same industry, size and recent price performance. After trading costs of 0.25% each way.*

The rule had done better against similar companies in the middle years than at either end. With each quarter counted once, almost nothing was left of that lead.

The correction did not turn a proven result into an unproven one. All four ranges include zero, so neither version was good evidence. It changed the story we might have told: a lead of more than a point invites more work, and one of 0.1 does not. We did not adopt the rule.

## Neither average is wrong

Counting each result once answers the question “how did the average portfolio do?” Counting each quarter once answers “how did the rule do over these years?” Researchers disagree about which is better. Fama argues for following portfolios through calendar time [[1]](#references). Loughran and Ritter reply that counting every period equally can hide a real effect that is concentrated in busy periods [[2]](#references). Averaging overlapping portfolios within each period is itself an old and respectable method [[3]](#references).

The fault was to plan one and compute the other. When the two disagree this much, a reader should be told both.

## Before you trust a backtest with many starting dates

1. **How many calendar years does it cover?** Divide by the holding period. Ours gave 2.2, so barely two separate five-year periods.
2. **How often does each period count?** Ask for the weights, or for the result with each period counted once.
3. **Do the error ranges allow for the overlap?** Treating 500 linked results as separate makes a range far too narrow [[4]](#references).
4. **Has someone rebuilt it from the description alone?** Running the same code twice repeats the same mistake.

## What this does not show

We do not describe the rule, so you cannot rebuild the table. You can check the overlap, the weights and the invented example completely. The company records were reconstructed from public filings and quarter-end prices, and had been used in earlier work. One correction in one study says nothing about how common the error is. The second reader was an AI system within the programme and not an outside reviewer.

## What would change our view

On this rule, a lead over similar companies in years or countries that we have not used. On the method, nothing is likely to: 11 years stay 11 years however many starting dates are drawn from them.

## Read next

[How Much Backtest History Is Enough?](how-much-backtest-history-is-enough.md) works out how many years a test needs. [How to Find a Winning Trading Strategy in a Market With No Alpha](winning-strategy-no-alpha.md) deals with trying many rules, which is a different way to be fooled. [The Cost of Avoiding Bad Companies](cost-of-avoiding-bad-companies.md) also follows overlapping five-year groups.

## References

1. Fama, E. F. (1998). Market efficiency, long-term returns, and behavioral finance. *Journal of Financial Economics*, 49(3), 283–306. [doi.org/10.1016/S0304-405X(98)00026-9](https://doi.org/10.1016/S0304-405X%2898%2900026-9)
2. Loughran, T. and Ritter, J. R. (2000). Uniformly least powerful tests of market efficiency. *Journal of Financial Economics*, 55(3), 361–389. [doi.org/10.1016/S0304-405X(99)00054-9](https://doi.org/10.1016/S0304-405X%2899%2900054-9)
3. Jegadeesh, N. and Titman, S. (1993). Returns to buying winners and selling losers: implications for stock market efficiency. *The Journal of Finance*, 48(1), 65–91. [doi.org/10.1111/j.1540-6261.1993.tb04702.x](https://doi.org/10.1111/j.1540-6261.1993.tb04702.x)
4. Hansen, L. P. and Hodrick, R. J. (1980). Forward exchange rates as optimal predictors of future spot rates: an econometric analysis. *Journal of Political Economy*, 88(5), 829–853. [doi.org/10.1086/260910](https://doi.org/10.1086/260910)

Historical figures: company accounts filed with the US Securities and Exchange Commission.

---

**Cite as:** Pantheon Research (2026). “How 25 Backtests Became 11 Years of Evidence.” *Pantheon Open Research*, OR-28, 27 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/overlapping-backtests.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
