# What We Learned from 85 Investment Research Claims

**Eight were supported. None of the eight says we can beat the market.**

*[Pantheon Open Research](README.md) · OR-03 · 26 December 2026 · Inventory of 24 December 2026 · Review of the research record*

Investment research is usually published one success at a time. The reader sees the idea that worked and has no way of knowing how many others were tried. A fund with one brilliant backtest and a fund with one brilliant backtest *and forty failures* look identical from outside.

We keep an inventory of what we have examined, including what failed. On 24 December 2026 it held 85 research programmes and rules. We call them claims for short, although some are broad programmes and others single rules. This note explains what is in the inventory, and what keeping it has taught us.

<picture><source media="(max-width: 600px)" srcset="assets/inventory-85-mobile.png"><img src="assets/inventory-85.png" alt="Unit chart of 85 research entries: 8 supported, 24 rejected, 25 insufficient, 6 accumulating a forward record, 14 untested, 6 blocked by missing data and 2 exploratory." width="100%"></picture>

## Read the denominator first

Eighty-five is a count of entries, and the entries are not alike. A whole study of currencies counts once. So does a single rule. Several rules that were tried in many versions appear once.

So **8 out of 85 is not a success rate**. Twenty-eight entries have no verdict at all. Of the 57 that do, 25 say only that the test could not decide. And because versions are not counted separately, 85 understates how many things were tried. Anyone correcting our results for multiple testing should use a larger number.

| Label | What it means | What it does not mean |
|---|---|---|
| **Supported** (8) | The claim passed its own test, over a stated horizon and sample | An investor would have profited |
| **Rejected** (24) | The evidence went against the idea *as tested* | Every version of the idea is wrong |
| **Insufficient** (25) | The test could not decide | There is no effect |
| **Accumulating** (6) | Views are being recorded before outcomes are known | Early signs are good |
| **Untested** (14) | No study has been completed | Presumed sound |
| **Blocked** (6) | The data needed are missing | Presumed sound |
| **Exploratory** (2) | An early look, useful for forming a question | Evidence |

## What "supported" turned out to mean

All eight supported claims concern description, the size of moves, or the reduction of loss. Two examples:

- Gold falls over the two days around Federal Reserve announcements that push real yields up. That is a fact about how gold responds. It does not say where gold is going, and [a separate note](gold-and-interest-rates.md) explains why.
- Holding Bitcoin only above its 200-day average reduced the largest loss compared with holding it always. A constant smaller holding [had a smaller worst fall still](bitcoin-200-day-moving-average.md).

**None of the eight is a claim to beat a simple alternative.** On the evidence so far, no part of Pantheon has been shown to give an investment advantage.

## Four ways a test fooled us

Good-looking results went wrong for ordinary reasons. We suspect they are common ones.

**1. The signal was missing on the days that mattered.** A macroeconomic allocation rule passed its performance tests over 260 months. A later check asked a duller question: in how many of those months did the signal exist? In 61 it did not, and those included the whole of the 2008 crisis. It was withdrawn for lack of coverage, which is not the same as being shown to be wrong. We now count the dates on which a signal was available before looking at any returns.

**2. The good weeks were annualised.** A strategy based on earnings surprises appeared to earn more than 5% a year. It had been invested in roughly one week in eight, and the average of those weeks had been multiplied up as if it applied to all of them. Counting the whole calendar removed most of the return. Correcting a second mistake, in how long positions were counted as held, turned the rest slightly negative. The question to ask is what the money was doing the rest of the time.

**3. The universe knew the future.** A list of US companies drawn up in 2026 and tested from 2013 beat a group of companies chosen as of each date by 5.6 points a year, with no strategy applied. [The full account](backtest-survivorship-and-look-ahead-bias.md) includes a program that reproduces the effect. We now test the list before testing the idea.

**4. The comparison was too easy.** The Bitcoin rule looked skilful beside a full holding and ordinary, in that period, beside a smaller one. Portfolio weights driven by economic regimes looked sensible until they were set against equal weights, which none of them beat once risk was counted. The simplest rival, carrying the same risk, should be chosen before the test begins.

## Description, usefulness, advantage

The inventory forces three ideas apart that are easily run together.

A model can be **operational**: it runs, on time, and does what its specification says. It can be a **useful description**: it organises evidence so that a reader sees something they would have missed. And it can carry a **demonstrated advantage**: it improves decisions, after costs, against a simple alternative.

Economic regimes show why the distinction matters. They are a clear way to describe the last forty years. As a rule for setting portfolio weights, they failed our tests. Both statements are true, and the first is why the second was so tempting to ignore.

A good description is worth having, but it should not be presented as an investment advantage.

## Why so many answers are "we cannot tell"

Twenty-five entries are marked insufficient, the largest group. This is mostly arithmetic. Even a very good strategy may need about 25 years of evidence for a reliable verdict, as [How much backtest history is enough?](how-much-backtest-history-is-enough.md) shows. "Insufficient" means that the available history cannot answer the question. We leave the label in place and resist the temptation to call such entries promising.

## How far to trust this inventory

It is a record that we keep about ourselves, and it should be read as one.

- **Checking is internal.** Important results are rebuilt by a second reader with separate code. Most of those readers are AI systems working in the same programme. They share our data and written definitions, and may share our blind spots. There has been no external audit.
- **Approval rests with one person,** the founder, without an independent second approver.
- **The entry-level list is not public.** Readers can see the totals, the definitions and the examples in our publications. They cannot recount the 85 entries from this page.
- **We chose the questions.** An inventory records what was examined. It is silent about what we never thought to ask.

## If you want to keep one

You do not need software. You need a row for every idea *before* its result is known, and five columns: the claim in one sentence, the simplest rival, the test that would reject it, the verdict, and the date. Then add two rules. Nothing is deleted. A change to the method starts a new row.

The value arrives slowly. After a year or so you will know your own habits: which mistakes recur, which kinds of idea always disappoint, how often "nearly significant" came to anything. No single backtest can tell you that.

## What would change the picture

Six entries are gathering forward evidence, with views stored before outcomes exist. If any part of Pantheon does carry an advantage, that is where it should first appear, and the first full year of our present equity ratings closes only in December 2027. One year will not settle it. An outside replication, favourable or not, would be worth more to us than another internal review.

*Sources: [Investment Research Methodology, Chapter 8](../methodology/08-scientific-validation.md) and its [evidence conventions](../methodology/references.md#how-to-read-the-evidence-in-this-volume). On counting everything that was tried: Harvey, C. R. and Liu, Y. (2015), Backtesting, The Journal of Portfolio Management, 42(1), 13–28, [doi.org/10.3905/jpm.2015.42.1.013](https://doi.org/10.3905/jpm.2015.42.1.013). Dated changes to live research appear in the public [Research Record](https://pantheon-research.com/research-record).*

---

**Cite as:** Pantheon Research (2026). “What We Learned from 85 Investment Research Claims.” *Pantheon Open Research*, OR-03, 26 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/what-we-learned-from-85-research-claims.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
