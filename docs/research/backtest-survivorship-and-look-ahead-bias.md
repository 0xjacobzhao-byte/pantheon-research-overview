# The 5.6-Point Backtest Illusion

**Survivorship bias, look-ahead bias, and how a list of US shares can look like a winning strategy**

*[Pantheon Open Research](README.md) · OR-01 · 26 December 2026 · Returns to mid-2026 · Historical simulation, with a synthetic demonstration*

We ran a backtest with nothing in it. It had no signal, no forecast and no ranking. Each quarter from mid-2013 to mid-2026 it bought equal amounts of every US company on our own current coverage list that was eligible at the time, and held them for a year.

It beat an equal holding of about a thousand companies that an investor could have chosen from at the time by 5.6 percentage points a year.

Nobody in 2013 could have known to hold that list. It was drawn up in October 2026. A strategy that picked from it at random would, on average, have looked about 5.6 points a year better than the wider group, before it had shown any skill.

<picture><source media="(max-width: 600px)" srcset="assets/list-bias-mobile.png"><img src="assets/list-bias.png" alt="Two bars. Buying today's coverage list earned 5.6 points a year more than buying every company available at the time. Buying only companies still trading today earned 0.9 points a year more." width="100%"></picture>

## Two biases that are often called one

**Survivorship bias** comes from leaving out the companies that disappeared. A database that holds only live tickers has quietly removed every bankruptcy, takeover and delisting. The problem is old and well documented in fund performance [[1]](#references) and in delisting returns [[2]](#references).

**Look-ahead bias** comes from using information before it existed. Choosing the companies is one way to do it. A list compiled today contains businesses that *became* large, liquid and interesting. In 2013 some of them were none of those things.

Most discussion of backtesting concentrates on the first. In our test the first was the smaller problem. When we kept only companies that were still trading at the end, the advantage was 0.9 points a year. When we kept only companies on today's coverage list, it was 5.6.

These are two separate comparisons, and they do not split 5.6 into exact parts. The order of magnitude is still clear. **Adding back the dead companies would not have repaired this backtest.** Most of the vanished companies had been taken over and had not failed, which probably explains why leaving them out changed little. Among smaller companies, where failure is commoner, survivorship may matter more. Knowing in advance which companies would become important changed a great deal.

Others have found the same effect elsewhere. Daniel, Sornette and Woehrmann studied portfolios chosen from the S&P 500 as it stood at the end of a test, and reported overstated returns of up to 8% a year [[3]](#references).

## What exactly was measured

| Item | Detail |
|---|---|
| **Portfolio A** | Companies on Pantheon's US coverage list of October 2026, bought whenever they were eligible |
| **Portfolio B** | All eligible companies at each date: about a thousand of the largest US filers, rebuilt each quarter from what had been filed by then |
| **Construction** | Equal weight, quarterly formation, 12-month holding, after trading costs |
| **Period** | Mid-2013 to mid-2026, 13 years |
| **Returns** | Including dividends |
| **Sources** | Company accounts and institutional holdings reports filed with the US Securities and Exchange Commission |
| **The 5.6 points** | Annual growth of A's wealth *relative to* B's. Subtracting one compound return from the other gives a slightly larger number |

A second reader inside the programme, an AI system working with its own code, rebuilt the comparison and obtained the same 5.6. It found that some spin-offs and share-class distributions had been missed, added them, and the figure did not move at one decimal place.

The result is not a law about American shares. It describes one list, one period and one way of building portfolios. Our list is weighted towards companies that attract research, which is precisely the sort of list most investors would use. Another list would give another number. Prices were reconstructed from quarterly filings and are approximate, and some foreign filers and some banks are missing. Both portfolios hold equal amounts of each company. Against an index weighted by company size, the figure would probably have been smaller, because the largest companies led the market in these years.

Nor does it say anything about whether those companies were good investments *after* the list was made.

## You can build the illusion in thirty lines

The mechanism needs no real data. The program below invents 1,000 companies. Every one draws its yearly return from the same distribution, so there is no skill to find and no company is better than another. A few fail each year. After 13 years we look back.

```python
import random, statistics as st

def history(seed, companies=1000, years=13, listed_today=500):
    r = random.Random(seed)
    firms = []
    for _ in range(companies):
        value, path, alive = 1.0, [], True
        for _ in range(years):
            if not alive:
                break
            ret = r.lognormvariate(0.045, 0.30) - 1   # the same odds for everyone
            if r.random() < 0.015:                    # 1.5% a year fail
                ret, alive = -0.90, False
            value *= 1 + ret
            path.append(ret)
        firms.append((value, path, alive))

    def annual_return(group):                         # equal weight, rebalanced yearly
        wealth = 1.0
        for y in range(years):
            wealth *= 1 + st.mean(p[y] for _, p, _ in group if len(p) > y)
        return 100 * (wealth ** (1 / years) - 1)

    alive = [f for f in firms if f[2]]
    today = sorted(alive, key=lambda f: f[0], reverse=True)[:listed_today]
    return annual_return(firms), annual_return(alive), annual_return(today)

runs = [history(seed) for seed in range(200)]
for name, values in zip(("Everyone", "Still alive", "Today's largest 500"), zip(*runs)):
    print(f"{name:20} {st.mean(values):5.1f}% a year")
```

```text
Everyone               7.9% a year
Still alive            9.4% a year
Today's largest 500   15.1% a year
```

<picture><source media="(max-width: 600px)" srcset="assets/synthetic-list-mobile.png"><img src="assets/synthetic-list.png" alt="Three bars from a synthetic simulation. Every company that existed returned 7.9% a year, those still alive 9.4%, and today's largest 500 returned 15.1%." width="100%"></picture>

The gap here is larger than in our real test because the invented world is cruder, so only its direction means anything. **An ordinary list became a market-beating one because it was written at the end.**

## Why this matters more than the signal

Suppose a rule has no value whatever. Test it on today's list, compare it with every company available at the time, and it inherits the list's advantage. It will look like a strategy. A rule that does real harm, costing three points a year, will also look like a strategy.

The usual defences do not help. A longer sample contains more of the bias. Statistical significance can get *stronger*, because the advantage is built into every year of the test. Out-of-sample testing fails too if the later period uses the same list.

There is one partial remedy when the historical membership cannot be rebuilt. Compare the rule with an equal-weight holding of *the same list*, never with an outside index. Both sides then carry the same hindsight. It is only a partial fix, because the rule may still be exploiting which names were on the list.

## Seven questions to ask of any equity backtest

1. **Who was eligible on each date?** Ask for the membership rule and the date of the list. "Current constituents" ends the conversation.
2. **How many companies in the first year no longer exist?** If the answer is none, the history has been cleaned.
3. **What happens to money in a company that is taken over or delisted?** It should receive the final price and then earn a stated return.
4. **Are spin-offs and special distributions counted?** Omitting them records a gift to shareholders as a loss.
5. **When did each figure become public?** A year-end profit is not known at the year end.
6. **What does the list earn with no signal at all?** This is the cheapest test available, and the one we now run first.
7. **Is the benchmark drawn from the same list, on the same dates, with the same costs?**

The sixth question is the reason this note exists. Had we skipped it, any rule tested on that list could have looked like a discovery.

## What would change our view

If a coverage list saved in 2013 and never edited had also beaten the wider group by several points a year, hindsight would not be the main explanation. Companies that attract research would simply have done better. A dated list kept from now on would allow that test. A rebuild with daily prices and complete delisting records could also move both figures.

## Read next

[How much backtest history is enough?](how-much-backtest-history-is-enough.md) asks how long an honest test must run. [What we learned from 85 investment research claims](what-we-learned-from-85-research-claims.md) places this finding among the others. The shorter published account is in [Chapter 8 of the Investment Research Methodology](../methodology/08-scientific-validation.md). An earlier version of that chapter described the 0.9 as part of the 5.6. It was corrected in December 2026 and now treats them as separate comparisons, as here.

## References

1. Elton, E. J., Gruber, M. J. and Blake, C. R. (1996). Survivor bias and mutual fund performance. *The Review of Financial Studies*, 9(4), 1097–1120. [doi.org/10.1093/rfs/9.4.1097](https://doi.org/10.1093/rfs/9.4.1097)
2. Shumway, T. (1997). The delisting bias in CRSP data. *The Journal of Finance*, 52(1), 327–340. [doi.org/10.1111/j.1540-6261.1997.tb03818.x](https://doi.org/10.1111/j.1540-6261.1997.tb03818.x)
3. Daniel, G., Sornette, D. and Woehrmann, P. (2009). Look-ahead benchmark bias in portfolio performance evaluation. *The Journal of Portfolio Management*, 36(1), 121–130. [doi.org/10.3905/JPM.2009.36.1.121](https://doi.org/10.3905/JPM.2009.36.1.121) · [arXiv:0810.1922](https://arxiv.org/abs/0810.1922)

The result reported here is internal Pantheon research, rebuilt within the programme as described above and not externally audited. The coverage list and company-level returns are not published, so outside readers can reproduce the mechanism but not the 5.6-point figure.

---

**Cite as:** Pantheon Research (2026). “The 5.6-Point Backtest Illusion.” *Pantheon Open Research*, OR-01, 26 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/backtest-survivorship-and-look-ahead-bias.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
