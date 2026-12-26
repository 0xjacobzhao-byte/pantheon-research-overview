# The Cost of Avoiding Bad Companies

**A filter that removes failures can also remove the few companies that pay for everything else.**

*[Pantheon Open Research](README.md) · OR-22 · 26 December 2026 · Invented examples, and approximate records of US companies from 2013 to 2026 · Historical simulation*

Avoiding bad companies sounds free. It may not be. The companies most likely to collapse are sometimes the ones that rise tenfold, and a rule that removes the first group can remove the second. When does avoiding losers cost more than it saves?

The answer depends on whose result you mean. Line up all investors by result. A filter can help the one in the middle and still lower the average. This note shows how with an invented example, then with a simulation, and then looks at what happened to large US companies.

## One hundred invented companies

Put one dollar into each of 100 companies and wait. A failure leaves 10 cents. An ordinary company turns the dollar into $1.50. A winner turns it into $10.

Eighty companies look safe: 4 fail, 75 are ordinary and 1 wins. Twenty look risky: 7 fail, 12 are ordinary and 1 wins. A careful investor buys only the safe ones.

Start with the price of a mistake:

- Avoiding a failure and holding an ordinary company instead saves $1.50 − $0.10 = **$1.40**.
- Missing a winner and holding an ordinary company instead costs $10.00 − $1.50 = **$8.50**.
- So 8.50 ÷ 1.40 = **6.1 failures must be avoided to pay for one winner missed**.

The risky group has seven failures and one winner, so the filter just pays. The average dollar becomes $1.536 instead of $1.516.

Now change one company. Let the risky group hold two winners and eleven ordinary companies. The average dollar in all 100 becomes $1.601, and the filter lowers it to $1.536. The failures did not change. One company did.

## The average investor and the middle one

Few people hold 100 companies. Suppose you pick ten at random from the second version.

| Ten companies picked from | Average | Middle | Chance of no winner |
|---|---:|---:|---:|
| **All 100** | $1.60 | $1.36 | 73% |
| **The 80 that look safe** | $1.54 | $1.50 | 88% |

The filter raised the middle result and lowered the average. Both are right. The average is pulled up by the few portfolios that held a winner. This program works out every line of the table exactly:

```python
from math import comb

def portfolios(failures, ordinary, winners, held=10):
    ways = {}
    for f in range(min(failures, held) + 1):
        for w in range(min(winners, held - f) + 1):
            o = held - f - w
            value = (f * 0.10 + o * 1.50 + w * 10) / held
            ways[value] = ways.get(value, 0) + comb(failures, f) * comb(winners, w) * comb(ordinary, o)
    total, running = sum(ways.values()), 0
    for middle in sorted(ways):
        running += ways[middle]
        if running >= total / 2:
            break
    average = sum(v * n for v, n in ways.items()) / total
    return round(average, 3), round(middle, 2), round(comb(failures + ordinary, held) / total, 2)

print("all 100", portfolios(11, 86, 3))
print("80 safe", portfolios(4, 75, 1))
```

## Where the balance tips

The chart repeats this with 500 invented companies over ten years. A quarter of them are risky. Each year some fail and some triple. Here the "typical" holder is measured by the average *logarithm* of final wealth, which counts a halving as heavily as a doubling and so gives less weight to a few enormous results.

<picture><source media="(max-width: 600px)" srcset="assets/filter-break-even-mobile.png"><img src="assets/filter-break-even.png" alt="Simulated chart. Across: share of risky companies that fail each year, 0 to 10%. Up: share that triple in a year. Two rising lines show where excluding the risky group changes nothing. At 5% failures the line for average wealth is at 2.7% and the line for the typical holder of 20 companies is at 4.0%. Between the lines the filter helps the typical holder and lowers the average." width="100%"></picture>

If 5% of the risky companies fail each year, the filter raises average wealth when fewer than 2.7% triple. It helps the typical holder of 20 companies up to 4.0%. Between the two lines, the answer depends on whose result you mean.

## What large US companies did

Real companies do not come labelled. We took the 1,000 largest US companies at the end of each quarter from June 2013 to June 2021 and followed each group for five years, including companies that were bought or went bankrupt. "Weak" meant negative profit or negative operating cash flow over the past year, using reports already filed.

**The gains were uneven.** On average across the groups, one dollar became $1.63 in the average company and $1.42 in the middle one. The best ten companies in 1,000 supplied 14% of the net gain above Treasury bills. Leaving them out would have lowered the return by 0.9 points a year. Leaving out the worst ten would have raised it by 0.2. Nobody could have chosen either list in advance, so this is a description and not a strategy.

**The weak companies sat at both ends.** They were 13% of the list. They lost half their value or more 20% of the time, against 7% for the others. They also made up 23% of the best ten.

**The filter's net effect was too small to see.** Excluding weak companies, a rule that could have been followed at the time, added 0.2 points a year after costs. The 90% range runs from −0.9 to +1.3, and a stricter method gives about −1.4 to +1.9. That fits a filter that helps, a filter that hurts and one that does nothing.

## Trimming winners raises the same question

Trimming shrinks the largest holdings. If those companies keep growing faster than the rest, the average falls. It also spreads a small portfolio more evenly, which can help the middle holder.

In the same records, restoring equal weights once a year changed the five-year return by −0.2 points a year, with a 90% range from −2.0 to +1.9. We also drew random portfolios of 20 companies and followed them for ten years.

<picture><source media="(max-width: 600px)" srcset="assets/trimming-average-and-middle-mobile.png"><img src="assets/trimming-average-and-middle.png" alt="Final value of 1 dollar after ten years in random portfolios of 20 large US companies. Average: 3.12 left alone and 2.85 trimmed yearly. Middle portfolio: 2.79 and 2.74. Average with one company removed from the data: 2.89 and 2.81." width="100%"></picture>

Left alone, one dollar became $3.12 on average. Trimmed, it became $2.85. The middle portfolio hardly moved: $2.79 against $2.74. Then we removed one company from the data, and the averages became $2.89 and $2.81. Most of the apparent cost of trimming came from a single company in a single decade.

## What to take from it

1. **Work out your own break-even number.** Divide what a missed winner costs by what an avoided failure saves. If the answer is six, a filter that avoids three failures for every winner it misses is losing money on average.
2. **Say whose result you mean.** "This rule improves returns" can be true in the middle and false on average, or the reverse.
3. **Treat weak accounts as a sign of a wider range.** In this sample they pointed to more large losses, but not reliably to a lower average.
4. **Do not drop a safety rule because of a famous winner.** The evidence here does not show that filters or limits were costly, or that they helped. It shows how little one decade can prove.

## What the research says

That a few companies create most stock market wealth is not a new finding. Bessembinder found that the best 4% of listed US companies account for the whole net gain of the US stock market since 1926 [[1]](#references). Heaton, Polson and Witte showed why this leaves most randomly chosen portfolios behind the average [[2]](#references). Farago and Hjalmarsson studied rebalanced portfolios over long horizons [[3]](#references).

## What this does not show

The historical prices are reconstructed from institutional holdings reports, so they are approximate and exist only at quarter ends. The groups overlap heavily. They hold fewer than three separate five-year periods, all from one mostly rising market, and drawing thousands of random portfolios does not create more history. We had studied this period before, so this is a check and not a fresh test. Some companies left the data before their shares became worthless, which makes the losses look a little milder than they were. Taxes are ignored. The ten-year comparison was added after the five-year results were known. A second reader within the programme, an AI system, rebuilt the five-year filter and trimming results and the ten-year trimming comparison with separate code, from the same reconstructed prices. The ten-year figures agreed to within 3 cents.

## What would change our view

Several more separate decades, or several more markets, in which the same filter moved the average result in the same direction by more than its margin of error.

## Read next

[The Hardest Investment Decision Is When to Sell](when-to-sell-a-stock.md) looks at single sales, where the same few winners decide the result. [The Hidden Bias in Measuring Business Quality](missing-loss-years-in-business-quality.md) shows how accounts can hide the losses a filter looks for.

## References

1. Bessembinder, H. (2018). Do stocks outperform Treasury bills? *Journal of Financial Economics*, 129(3), 440–457. [doi.org/10.1016/j.jfineco.2018.06.004](https://doi.org/10.1016/j.jfineco.2018.06.004)
2. Heaton, J. B., Polson, N. G. and Witte, J. H. (2015). Why indexing works. [arXiv:1510.03550](https://arxiv.org/abs/1510.03550)
3. Farago, A. and Hjalmarsson, E. (2023). Small rebalanced portfolios often beat the market over long horizons. *The Review of Asset Pricing Studies*, 13(2), 307–342. [doi.org/10.1093/rapstu/raac020](https://doi.org/10.1093/rapstu/raac020)

Historical figures: company accounts and institutional holdings reports filed with the US Securities and Exchange Commission; Treasury bill rates from the Federal Reserve.

---

**Cite as:** Pantheon Research (2026). “The Cost of Avoiding Bad Companies.” *Pantheon Open Research*, OR-22, 26 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/cost-of-avoiding-bad-companies.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
