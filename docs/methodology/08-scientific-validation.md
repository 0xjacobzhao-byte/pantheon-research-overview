# Strategy Research and Scientific Validation: How Ideas Are Tested, and Usually Rejected

*Pantheon Research · Investment Research Methodology, Volume I, Version 1 · Chapter 8 of 10 · December 2026 · Evidence to 24 December 2026*

A model can be useful, clearly explained and running in production without having been shown to predict anything. Pantheon keeps those facts apart. Every rule carries two labels, one for whether it is switched on and one for what the evidence says.

## What path does an idea follow?

![Validation lifecycle: hypothesis, investment mechanism, historical design, simulation, walk-forward and holdout, robustness, method freeze, forward validation and evidence assessment, ending in supported, rejected or insufficient. A separate gate shows the adoption decision taken by a named person.](assets/validation-lifecycle.png)

*Figure 8.1. The validation lifecycle. Adoption is a separate decision, and most findings in this volume have completed only the historical stages.*

Looking uses up data. Once a researcher has seen how a rule behaved in 2020, that year can no longer test it. *Walk-forward* testing chooses a rule on earlier data and judges it on later data. *Forward validation* goes further and stores each view before its outcome exists. A change to the method returns it to the start of its forward record.

## What does the evidence register contain?

On 24 December 2026 it held 85 research programmes and rules.

![Stacked bar chart of 85 research entries by desk and evidence status. Totals: 8 supported, 24 rejected, 25 insufficient, 28 other.](assets/evidence-inventory.png)

*Figure 8.2. Research evidence inventory, 24 December 2026. The 28 other entries are exploratory (2), accumulating a forward record (6), untested (14) or blocked by missing data (6).*

These are not 85 trading strategies, and the counts are not a success rate. *Supported* means that a claim passed its own test. All eight supported claims concern description, the size of moves, or the reduction of loss. None is a claim to beat a simple alternative. The counts are Pantheon's own and have not been audited.

**Table 8.1.** Selected findings, and what would change them

| Question | Standing | What may be said | What would change it |
|---|---|---|---|
| Does gold respond to interest-rate surprises? | Supported | Over two days; not over a month | Enough announcements since 2022 to show that the response has gone |
| Does weak quality mark wider outcomes? | Supported, with limits | A warning of width, in both directions | Failure of the rebuilt label on new data |
| Does a 200-day rule reduce Bitcoin's losses? | Supported, with limits | Against a full holding, not a smaller constant one | Prices since 2023, which have not been opened for this rule |
| Can macro regimes set portfolio weights? | Rejected | Context only | A new rule, fixed first, that beats equal weights forward |
| Does fair value rank American shares? | Insufficient | A structured estimate | Many more independent years |
| Do published ratings lead to better returns? | Awaiting evidence | Early version rejected; first full year of the present one ends December 2027 | Several windows under an unchanged method |

## How can a good-looking test be wrong?

**The rule was not there when it mattered.** A macro allocation candidate had passed its performance tests. A coverage check then found that its signal was missing in 61 of the 260 months, including the whole of the 2008 crisis. The candidate was withdrawn, and a test now has to show that its signal existed when it was needed.

**The list was drawn up afterwards.** In a simulation with no selection rule, the American shares on Pantheon's list today beat a wider group, chosen as of each date, by 5.6 percentage points a year. In a separate test, keeping only companies that survived, the usual *survivorship bias* [[5]](references.md#academic-research), added 0.9. Hindsight in the list was the larger error.

**Only the good days were counted.** A strategy based on earnings surprises appeared to earn more than 5% a year. It had been invested in about one week in eight, and its return had been annualised over those weeks alone. Over the whole period the return was slightly negative, and the claim was withdrawn.

**Many ideas were tried.** Test twenty worthless rules at the usual 5% standard and one is expected to pass. Corrections exist [[6]](references.md#academic-research) [[9]](references.md#academic-research) [[13]](references.md#academic-research), and they need an honest count of everything tried, including the failures. Published market patterns often weaken once known [[14]](references.md#academic-research) [[15]](references.md#academic-research).

## Why do so many results stay insufficient?

Proof is slow. With a one-sided 5% test and an 80% chance of success, the years needed are about (2.49 ÷ information ratio)², where the information ratio is excess return divided by its variability. An exceptional ratio of 1.0 needs about 6 years, a good one of 0.5 about 25, and a modest 0.2 about 155. Forward evidence also belongs to the exact version that produced it, so part of governance is deciding when to leave a method alone.

## Who decides?

Under the present rules each change to a method needs a stated reason, a new version, a way back and approval by a named person. Some older components do not yet fully match their written rules, and this remains to be resolved. Approval rests with the founder, without an independent second approver. No Pantheon model has authority over money. Important results are rebuilt by a second reader with separate code. Most of these readers are AI systems in the same programme, and no external audit has yet been carried out.

*Correction, December 2026. An earlier version of this chapter presented the 0.9 points as part of the 5.6. They come from separate comparisons. The Bitcoin prices since 2023 are now described as unopened for that rule only, and the evidence counts as unaudited. The numbers are unchanged.*

*Explore: [Research Record](https://pantheon-research.com/research-record) · [Record methodology](https://pantheon-research.com/research-record/methodology)*

## References

Survivorship: entry [5]. Multiple testing and overfitting: entries [6], [9], [13] and [14]. Decay after publication: entry [15]. See the [reference list](references.md).

## Related chapters

[Research Philosophy and Governed Evidence](01-research-philosophy-and-evidence.md) covers dated evidence. [What We Have Learned and How to Use It](10-research-lessons.md) draws the wider conclusions.

---

*For research and education only; not investment advice. [Contents](README.md) · [References and evidence conventions](references.md)*
