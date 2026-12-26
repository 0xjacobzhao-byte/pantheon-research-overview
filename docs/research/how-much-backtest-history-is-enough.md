# How Much Backtest History Is Enough?

**A very good strategy needs about 25 years. A modest one needs about 155, longer than almost any clean market record.**

*[Pantheon Open Research](README.md) · OR-06 · 26 December 2026 · Standard statistics, with worked calculations · No market data used*

A strategy is tested on ten years of returns and does not reach statistical significance. Was it a bad strategy?

Suppose we know, by magic, that it was a very good one, on a scale explained below. Its chance of failing an ordinary one-sided test at the 5% level was still 53%.

This is an uncomfortable result, and it needs only a line of algebra. It explains why honest researchers so often say "we cannot tell", why a short, brilliant record deserves suspicion, and why most arguments about whether a strategy "works" cannot be settled by looking at the strategy.

## One number for the size of an advantage

The *information ratio* is the average extra return over a benchmark, divided by the volatility of that extra return, both per year. A strategy that beats its benchmark by 2% a year, with a yearly variation of 4%, has an information ratio of 0.5.

It is a demanding scale. A ratio of 0.5 sustained for many years is very good. A ratio of 1.0 is exceptional, and usually a reason to look for the mistake. A ratio of 0.3 is respectable, and many useful ideas would reach only 0.2.

Now fix the standard of proof. We want at most a 5% chance of approving a strategy with no advantage, and at least an 80% chance of recognising one that has it. Those are ordinary requirements. For independent, normally distributed returns, the years needed are roughly

$$\text{years}\approx\left(\frac{1.645+0.842}{\text{information ratio}}\right)^2$$

The two numbers on top are the points on the normal curve for 5% and 80%.

<picture><source media="(max-width: 600px)" srcset="assets/power-years-mobile.png"><img src="assets/power-years.png" alt="Curve of years needed against the information ratio. About 6 years at 1.0, 25 years at 0.5, 69 years at 0.3 and 155 years at 0.2." width="100%"></picture>

Because of the square, **halving the advantage quadruples the evidence required.** At 0.5 the answer is about 25 years. At 0.2 it is 155, and few markets have clean records that long. Those that do have passed through world wars, a gold standard and fixed commissions, so the early years describe a different place.

## What a short test can see

Researchers rarely choose the length of their data. The practical question runs the other way: given the years available, how likely is a real advantage to show?

<picture><source media="(max-width: 600px)" srcset="assets/power-chance-mobile.png"><img src="assets/power-chance.png" alt="Table of the chance that a genuine edge passes a one-sided 5% test after 5, 10, 20 and 50 years. An information ratio of 1.0 passes 72%, 94%, over 99% and over 99% of the time. A ratio of 0.5 passes 30%, 47%, 72% and 97%. A ratio of 0.3 passes 17%, 24%, 38% and 68%. A ratio of 0.2 passes 12%, 16%, 23% and 41%. No edge passes 5% of the time throughout." width="100%"></picture>

Read the second row. A very good strategy, tested on ten years, passes 47% of the time. The test does slightly worse than a coin toss.

Now the bottom two rows together. With five years of data, a modest advantage passes 12% of the time and *no advantage at all* passes 5%. If you test a hundred ideas, of which ten have a modest advantage and ninety have none, you should expect about one genuine success and between four and five false ones. **Most of what passes will be wrong,** and nobody has cheated.

A failed test has three possible explanations: there was nothing to find, the test was too weak to find it, or it was missed by chance. The power calculation shows how much weight to give the last two, and it can be done before a single return is examined.

## Three things that seem to help, and one that hurts

**Daily data.** Switching from monthly to daily returns multiplies the observations by about twenty and adds almost nothing about the *average* return. Years are what count. Daily data do improve estimates of risk, which is one reason risk is easier to study than return.

**Overlapping windows.** Ten years contain only two separate five-year periods. A chart of "rolling five-year returns, updated monthly" shows more than sixty points and still holds about two pieces of information. As a rough rule, divide the length of the sample by the length of the window.

**More stocks.** Five hundred shares feel like five hundred experiments. They fall together. If the noise in each pair has a correlation of 0.2, the number of independent bets is close to

$$\frac{500}{1+499\times0.2}\approx 5$$

With three thousand shares it is still about 5. A wider list helps only if it adds noise that is *not* shared, which depends on how the test is designed.

**Persistent returns.** If good months tend to follow good months, each new month says less. A monthly correlation of 0.2 raises the years needed by about half [[1]](#references).

What does help is a better experiment. Comparing a strategy with a close, matched alternative removes the noise that both share. If the advantage itself is kept, this raises the information ratio of the *difference*, and halving that noise is worth four times as much history. [Our note on Bitcoin's moving average](bitcoin-200-day-moving-average.md) shows a matched comparison, though of losses and not of average returns.

## Trying more ideas raises the bar

Everything so far assumes one idea, stated in advance and tested once. That is rare.

If you test 20 ideas and keep the best, and all 20 are useless and unrelated, the chance that at least one passes at 5% is about 64%. The simplest repair divides the 5% by the number of trials. With 20 trials, the history needed at a ratio of 0.5 rises from about 25 years to about 53. With 100 it is about 68.

That repair is blunt, and too severe when the ideas resemble one another. Better ones exist [[2]](#references) [[3]](#references). They all need the same input, which is an honest count of what was tried, including the versions nobody wrote down. A backtest shown without that count is hard to judge.

## Try your own numbers

```python
from math import sqrt
from statistics import NormalDist

n = NormalDist()

def years_needed(ir, false_alarm=0.05, power=0.80, trials=1):
    return ((n.inv_cdf(1 - false_alarm / trials) + n.inv_cdf(power)) / ir) ** 2

def chance_of_passing(ir, years, false_alarm=0.05):
    return 1 - n.cdf(n.inv_cdf(1 - false_alarm) - ir * sqrt(years))

print(round(years_needed(0.5), 1))              # 24.7
print(round(years_needed(0.5, trials=20), 1))   # 53.3
print(round(chance_of_passing(0.5, 10), 2))     # 0.47
```

Change `false_alarm` to 0.025 for the usual two-sided test. At a ratio of 0.5 the answer rises from about 25 years to about 31.

## If you cannot wait 155 years

**Do the calculation first.** Before running a backtest, write down the smallest advantage that would matter to you and work out whether the data could show it. If not, the result will tell you little.

**Use three verdicts.** Supported, rejected and *insufficient*. A test with a 16% chance of success has not rejected anything when it fails. Of [the 85 entries in our own inventory](what-we-learned-from-85-research-claims.md), 25 carry the third label.

**Report the range.** "Between −1% and +5% a year" tells a reader more than "not significant".

**Ask for a reason.** Where data are weak, more weight falls on why the advantage should exist, who is on the other side, and why they continue. A mechanism is not proof. It narrows the field of ideas worth testing.

**Begin a forward record today.** Views stored before the outcome cannot be fitted to it. They accumulate slowly, so it is worth starting early.

**Size positions accordingly.** An advantage that cannot be demonstrated may still exist. It should not be allowed to do much damage if it does not.

## Limits of the arithmetic

The formula is approximate and generous. Real returns have fat tails and changing volatility, which usually makes matters worse. It assumes the advantage is constant, although advantages may fade once they are known. It treats the information ratio as if it could be known, when it is the very thing in doubt.

It covers one decision, whether an average is above zero. A claim about the size of price moves can be settled much faster, because risk leaves more evidence than return does. That is part of the reason why our own supported findings are about risk and description and not about beating the market.

The 5% and 80% are conventions. A person deciding whether to spend a week on an idea needs less than a person deciding where to put a pension.

## What would change the conclusion

A test with much less noise, or evidence that many of its bets are truly separate. Either raises the information ratio, and the years fall with its square. A finer record of the same noisy comparison does not help, and a longer one helps only as slowly as shown above.

## Read next

[How 25 Backtests Became 11 Years of Evidence](overlapping-backtests.md) shows what overlapping windows did to one of our own results. [How to Find a Winning Trading Strategy in a Market With No Alpha](winning-strategy-no-alpha.md) shows what happens when the search learns from its own results, so that counting the tries is no longer enough. [The 5.6-Point Backtest Illusion](backtest-survivorship-and-look-ahead-bias.md) shows why a long history does not rescue a flawed list of companies. Pantheon's own use of this calculation is described in [Chapter 8 of the methodology](../methodology/08-scientific-validation.md).

## References

1. Lo, A. W. (2002). The statistics of Sharpe ratios. *Financial Analysts Journal*, 58(4), 36–52. [doi.org/10.2469/faj.v58.n4.2453](https://doi.org/10.2469/faj.v58.n4.2453)
2. Harvey, C. R. and Liu, Y. (2015). Backtesting. *The Journal of Portfolio Management*, 42(1), 13–28. [doi.org/10.3905/jpm.2015.42.1.013](https://doi.org/10.3905/jpm.2015.42.1.013)
3. Bailey, D. H., Borwein, J. M., López de Prado, M. and Zhu, Q. J. (2016). The probability of backtest overfitting. *Journal of Computational Finance*, September 2016. [doi.org/10.21314/JCF.2016.322](https://doi.org/10.21314/JCF.2016.322)
4. Cohen, J. (1988). *Statistical Power Analysis for the Behavioral Sciences*, 2nd edition. Lawrence Erlbaum.

---

**Cite as:** Pantheon Research (2026). “How Much Backtest History Is Enough?” *Pantheon Open Research*, OR-06, 26 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/how-much-backtest-history-is-enough.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
