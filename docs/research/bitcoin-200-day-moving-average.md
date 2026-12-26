# Bitcoin's 200-Day Moving Average: Market Timing, or Simply Less Bitcoin?

**At best, a famous rule cut Bitcoin's worst fall by about a third. Simply holding less cut it by more.**

*[Pantheon Open Research](README.md) · OR-02 · 26 December 2026 · Prices to 31 December 2022 · Historical simulation*

Hold Bitcoin while its price is above its average of the last 200 days. Otherwise hold cash. Few trading rules are simpler or more often quoted, and between April 2018 and December 2022 it seemed to work. Bitcoin fell 77% from peak to trough. At its worst, an account following the rule was 53% below its previous peak, in the most favourable of the five versions we ran.

It is natural to credit the rule with seeing trouble coming. But the rule did something else as well. Over the whole period it kept, on average, only about 47% of its money in Bitcoin. (That average is weighted by the size of the account. Counted by days, the rule was invested about 42% of the time.) So we asked what would have happened to someone who had no rule, no chart and no opinion, and simply kept 47% in Bitcoin throughout.

At its worst, that account was 47% below its peak.

<picture><source media="(max-width: 600px)" srcset="assets/btc-drawdown-mobile.png"><img src="assets/btc-drawdown.png" alt="Largest falls from a peak. Full holding 77%. The 200-day rule between 53% and 72% across five execution timings. A constant mix of about 47% Bitcoin, 47%." width="100%"></picture>

This note is about the claim that the rule protects against large losses. It does not settle which made more money. We regard any return advantage of the rule as unproven, for reasons given below.

## What the rule is, and what it assumes

A 200-day moving average is the mean of the last 200 daily closing prices. It describes the past smoothly and slowly. Prices above it have been rising for some months, prices below it falling. The rule bets that such trends persist, an idea with serious evidence behind it across many markets [[1]](#references) [[2]](#references).

| Item | Detail |
|---|---|
| **Signal** | Daily close (UTC) above or below the 200-day average |
| **Position** | 100% Bitcoin or 100% cash. No borrowing, no short selling |
| **Trading** | After the signal is known, with costs on every trade |
| **Cash** | Earns nothing, which is slightly unkind to the rule |
| **Constant mix** | About 47% Bitcoin, rebalanced regularly, with the same costs |
| **Period** | 1 April 2018 to 31 December 2022 |
| **Loss measure** | Largest fall from a previous peak, using daily closes |

## The first problem: which day did you trade?

The figure of 53% is the best of five. We repeated the simulation with the trade placed at each of five daily openings after the signal. The worst loss ranged from 53% to 72%. (One of the five, the very first opening, is a diagnostic only. It falls at almost the same moment as the closing price that creates the signal, so nobody could be sure of trading at it. The 53% figure uses the opening after that.)

At 72%, the protection has almost gone, although only the day of the trade had changed. That version traded three days later than the 53% one, and in this period it failed our own risk test.

This is what a small number of decisions looks like from the inside. The rule made 28 trades in almost five years, or 14 round trips. A few of them carried the result, and shifting those few by a day or two moved it a long way. The order of the five results is not even tidy. A later trade was sometimes better than an earlier one, which no theory of trend-following predicts and which chance explains easily.

If a rule is quoted with one drawdown figure, ask for the neighbouring days.

## The second problem: less exposure is not foresight

Any rule that spends half its time in cash will usually fall less than Bitcoin. So would a rule that chose at random.

<picture><source media="(max-width: 600px)" srcset="assets/btc-exposure-mobile.png"><img src="assets/btc-exposure.png" alt="Schematic of two ways to hold 47% on average. A timing rule switches between fully in and fully out. A constant mix always holds 47%." width="100%"></picture>

The fair question is whether the rule fell less than something with *the same average amount at risk*. This is a matched control. It separates two effects that a comparison with full Bitcoin mixes together:

- **Exposure:** how much was held on average. Anyone can choose this in advance, free of charge.
- **Timing:** when it was held. This is the part that would deserve the word skill.

On the largest loss, the matched control won in this period at every one of the five timings. An investor could have had a smaller fall simply by holding less.

That does not prove that the rule had no timing skill. Any rule that jumps between all and nothing takes a rougher path than a steady mix, so a second check is needed. We also slid the rule's whole pattern of switches to 241 other starting points in the same period. Most of those versions fell further than the rule did at its best timing, but not quite the 95% that is a common standard of proof. The other timings were less impressive. **Timing is unproven here. It has not been disproved.**

There is a quick check that anyone can apply to a similar claim. If an asset falls by *D* and you hold a constant, rebalanced fraction *w*, your loss is roughly

$$1-(1-D)^{w}$$

With *D* = 77% and *w* = 0.47 this gives about 50%, close to the simulated 47%. If a timing rule with average exposure *w* does not beat that number, holding less would have done the job as well. (That a 47% holding fell 47% at worst is a coincidence. The two numbers measure different things.)

## What the evidence does not show

**It does not show that the rule is useless.** Loss is one measure. Any return advantage of the rule in this window rests on the same handful of trades, and on a period that ends near a market low, which flatters any rule that was out at the time. We regard it as unproven, and our return figures for the rule have not been cleared for publication. Nor can one window settle the question of losses. [Chapter 6 of the methodology](../methodology/06-digital-assets.md#did-a-trend-rule-reduce-bitcoin-risk) records the limits of the comparison.

**It does not show that trend-following fails.** One asset, one rule and one complete bear market cannot settle a question that others have studied across dozens of markets.

**The matched mix was not a strategy you could have chosen in advance.** The 47% is known only after the rule has run. We use it only as a yardstick. An investor deciding in 2018 would have picked 30% or 60% on other grounds.

**Rebalancing matters.** A 47% holding left alone does not stay at 47%. It grows with every rally and arrives at the next crash much larger.

**Bitcoin itself was chosen with hindsight.** We study it because it survived. The same rule on the digital assets of 2018 that did not survive would tell a different story.

Our internal classification is *supported, with limits*. The rule reduced the worst fall compared with holding everything. The failed risk test and the doubt about timing are the limits.

## Why you might still use it

A rule can be worth having without being clever. Some people cannot hold a fixed 47% through a crash, and a mechanical exit may keep them from a worse decision. That is a sound reason, and it is a reason about people. It should be judged against the plain alternative of owning less, which needs no signal, trades less often on impulse and cannot be a day late.

An investor who wants smaller losses should consider holding less before adopting a rule.

## What would change our view

The study was fixed in advance to end in December 2022. We have not measured this rule's results on later prices, for this note or before. Those years are not untouched, because other Pantheon research has used Bitcoin prices from them, so a later test would be informative without being pristine. Where the methodology calls these prices unopened, it means unopened for this rule. To count as timing, the rule would need to lose less than a constant mix of the same average size in several separate declines, and to do so whichever day the trade is placed.

*Correction, 26 December 2026. An earlier version of this note referred to results from a period before April 2018. They used price data licensed for non-commercial use, so the references have been withdrawn. The numbers and charts in this note are unchanged.*

## Read next

[How much backtest history is enough?](how-much-backtest-history-is-enough.md) explains why a few years of data can settle so little. The wider framework is in [Reading Bitcoin](../methodology/06-digital-assets.md#how-does-pantheon-read-bitcoin), and the live research is at [pantheon-research.com/bitcoin](https://pantheon-research.com/bitcoin).

## References

1. Moskowitz, T. J., Ooi, Y. H. and Pedersen, L. H. (2012). Time series momentum. *Journal of Financial Economics*, 104(2), 228–250. [doi.org/10.1016/j.jfineco.2011.11.003](https://doi.org/10.1016/j.jfineco.2011.11.003)
2. Faber, M. T. (2007). A quantitative approach to tactical asset allocation. *The Journal of Wealth Management*, 9(4), 69–79. [doi.org/10.3905/jwm.2007.674809](https://doi.org/10.3905/jwm.2007.674809)
3. Pantheon Research (2026). *Investment Research Methodology*, Volume I, [Chapter 6](../methodology/06-digital-assets.md#did-a-trend-rule-reduce-bitcoin-risk).

Source of the simulation: Pantheon analysis of daily BTC/USDT prices from Binance's publicly accessible market data. The prices are not reproduced, and Binance has not reviewed or endorsed this note. Rebuilt with separate code by a second reader within the programme, an AI system. Not externally audited.

---

**Cite as:** Pantheon Research (2026). “Bitcoin's 200-Day Moving Average: Market Timing, or Simply Less Bitcoin?” *Pantheon Open Research*, OR-02, 26 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/bitcoin-200-day-moving-average.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
