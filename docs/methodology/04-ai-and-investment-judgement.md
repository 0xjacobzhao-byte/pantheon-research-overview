# AI Research and the Guru Council: Reading, Disagreeing and Staying in Bounds

*Pantheon Research · Investment Research Methodology, Volume I, Version 1 · Chapter 4 of 10 · December 2026 · Evidence to 24 December 2026*

Pantheon uses language models as readers who must show their sources, and rule-based investment styles as critics who must show their arithmetic. The first can find what a ratio misses. The second reveals which philosophy a company satisfies and which it fails. Neither sets a fair value, and neither can set a rating alone. Where an assessment qualifies, a written rule admits it as a small, capped input.

## What are the models asked?

Each model receives the same dated evidence file. It has no browser, may not rely on memory, and must quote the passage behind every answer. An early design asked 34 qualitative questions. Five survived, because a filing can answer them and the valuation work does not already measure them.

**Table 4.1.** The five factors of AI Research

| Factor and question | Evidence sought | Common mistake | What weakens confidence |
|---|---|---|---|
| **Moat.** What protects this business, and is it holding? | A named mechanism (switching costs, network, scale, licence, patent) with consistent facts | Accepting management's praise of itself | Scale without proof of durability |
| **Red flags.** What specific adverse fact is disclosed? | Concentration, litigation, impairment, dilution, control failures | Treating silence as reassurance | A risk named but not measured |
| **Pricing power.** Can it raise prices and keep its customers? | Price rises that held, and volumes that survived them | Inferring price from revenue growth | Price, mix and currency reported together |
| **Capital allocation.** What was done with the money, and what came of it? | Affordable use of capital with a visible outcome | Mistaking a plan for a result | An authorised buyback not yet made, which present grading does not always separate |
| **Business quality.** Do the numbers describe a sound business? | More than one period and more than one measure in agreement | Judging on one good quarter | Results dominated by one-off items |

*Insufficient* is a permitted answer, and the model must then name the disclosure that would settle the question. The answers are never added into a score, because one fact can weaken pricing power and also be a red flag.

A second, separate task is the **At-Price Assessment**. A report on a business says nothing about its shares. Here the model asks whether, at this price, the evidence clearly points one way. It is not shown Pantheon's fair value or rating, since it might only echo them. Software checks can lower or remove a verdict, and never raise one. Qualified assessments expire with time, a new filing or a large price move.

## Can a genuine quotation support a wrong conclusion?

It can, and this is the least appreciated weakness of cited AI research. The open-source Pantheon Research Lab contains a teaching case about a fictitious company [[34]](references.md#pantheon-research-and-related-public-material).

![Table of three checks applied to two AI answers. The first answer passes the quotation check and fails the figure check; the second answer does the reverse. A third check needs a person.](assets/claim-verification.png)

*Figure 4.1. A real quotation can sit beside a wrong number, and a right number beside an invented quotation. Synthetic example; source: Pantheon Research Lab.*

A third kind of error is harder to catch. In one pilot a draft reported that a company borrowed at 9% to 15%. Every figure was in the filing. The draft had left out cheaper loans, and the weighted cost was about 8%. Nothing was invented, and the reader would still have been misled. A checker built for research, after several repairs, caught all 48 planted errors and 125 attempts to evade it, most of which had passed earlier versions. The filters in the live product were not the ones tested. Errors of omission still need a person who knows what ought to be there.

## What happens when three models read the same company?

Claude, ChatGPT and DeepSeek each read Visa's fiscal 2026 filings in December 2026. Net revenue was USD 45.9 billion, up 15% [[28]](references.md#company-disclosures).

![Matrix of findings on Visa by three AI model families across five business factors and the at-price assessment. All three called business quality positive. They differed on moat, red flags, pricing power, capital allocation and the price.](assets/model-disagreement.png)

*Figure 4.2. Three readings of Visa, December 2026. Verdicts are those recorded by Pantheon; the reasons are editorial summaries. Not a current view.*

The disagreements are instructive. On pricing power, revenue grew faster than payment volume, but nothing in the filings separated price from mix and currency, so two families declined to answer. On red flags, two saw a litigation provision and a large client. The third noted that the share structure passes much of the litigation cost to another class of holder. All three admired the business. None gave a positive view at the price, and the positive business findings do not contradict that.

Agreement would have proved less than it seems. Models that read the same documents after training on overlapping text tend to share mistakes. In one large study, on one set of test questions, pairs of models gave the same wrong answer in 60% of the cases in which both were wrong [[17]](references.md#academic-research). Temperament differs as well: across 303 American companies, model families differed widely in how often they reported a red flag.

> **How disagreement is used.** It is shown on the page, lowers what the AI component can contribute, and names the assumption that needs work. When models point in opposite directions, no winner is declared: the AI component is left open and the rating is tested against either answer. Milder differences are resolved by a written rule, and every reading stays visible.

## What does the Guru Council add?

The **Guru Council** reads a company through eleven rule-based methods. Each is an investment philosophy written as explicit tests on reported figures. No language model takes part. Several methods draw on the published ideas of well-known investors. They are styles, not the opinions of those people, and no investor has endorsed them.

**Table 4.2.** The styles of the Guru Council

| Group | Methods | The question it asks | Where it tends to be wrong |
|---|---|---|---|
| Deep value | 3 | Is the price below a conservative floor, with a balance sheet that can wait? | Declining businesses that stay cheap |
| Quality compounding | 3 | Does it earn high returns, predictably, at a price that leaves room? | Excellent companies it calls too dear for years |
| Growth, including growth at a reasonable price | 3 | Is growth durable, and is the multiple sensible for it? | Growth that ends sooner than the record suggests |
| Intrinsic value | 1 | Is the price above or below a blend of cash-flow and multiple values? | Whatever its discount rate assumes |
| Fundamental baseline | 1 | How does the company rank on ordinary ratios? | Industries in which those ratios mean something else |

Counting favourable names would let three growth methods that read the same revenue outvote one careful valuation. Styles in one group are therefore discounted before their views are combined. Measured on American companies in November 2026, the eleven methods behaved like about four independent ones, and in Mainland China like three or four. Each style also has a habitual direction: in December one quality method was bearish on about half of large American companies and bullish on very few, while one growth method was bullish on about half. A verdict that is unusual *for that style* carries more information.

Banks, insurers and property trusts do not fit these tests, so they receive separate readings of franchise, price and resilience, without a vote in the rating.

## What is known about their value?

No completed study shows that AI Research or the Guru Council improves returns, and we do not claim it. One study is fixed in advance: whether negative red flags on a set of American companies foresee falling profits. Its outcome is due after 31 July 2027. In December 2026 the two components changed only a handful of ratings. The present benefit is practical. More documents are read, more objections raised, and the reader can see which fact each side is relying on.

*Explore: [Ticker Research](https://pantheon-research.com/stock) · [Pantheon Research Lab](https://github.com/0xjacobzhao-byte/pantheon-research-lab)*

## References

Correlated model errors: entry [17]. Risks of generative AI: entry [19]. Verification example: entry [34]. Visa: entry [28]. See the [reference list](references.md).

## Related chapters

[Equity Research and Valuation](03-equity-research.md) shows where these assessments enter a rating. [Research Agent and Product Delivery](09-research-agent-and-delivery.md) explains how AI is bounded when it answers questions.

---

*For research and education only; not investment advice. [Contents](README.md) · [References and evidence conventions](references.md)*
