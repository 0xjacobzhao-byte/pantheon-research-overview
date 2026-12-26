# When Good Earnings Meet a Falling Stock Price

**Rising profit, rising cash flow and a lagging share price look like an opportunity. We tested the idea and found no advantage.**

*[Pantheon Open Research](README.md) · OR-09 · 26 December 2026 · Returns from December 2013 to June 2026 · Historical simulation*

A company reports higher profit. Its cash flow has risen too, so the profit is not an accounting trick. Yet over the past six months the shares have done worse than those of most companies in the same industry. It is natural to think that the market has not noticed.

We wrote that idea down as a rule, fixed it before calculating any return, and ran it on large American companies. The companies it chose trailed an equal holding of every eligible company by 2.7 percentage points a year. Allowing for the 38 versions we tried, that could be chance. What it cannot be is evidence for the idea.

A second comparison, made after we had seen the first, is more useful. We set the same companies against others whose shares had moved by a similar amount, *whatever their accounts said*. Most of the gap went away. **On that comparison, the rule was mainly a way of buying weak prices, and the good accounts did not make up for them.**

## Why the idea was reasonable

Investors are slow to absorb some kinds of news. After a surprisingly good earnings report, share prices have tended to go on drifting upwards for months, a pattern documented since the 1980s [[1]](#references). Someone who finds good accounts beside a poor share price might hope to be early.

Asking for cash as well as profit seemed to make the idea safer. Profit contains estimates. Cash from operations is harder to flatter.

There was always a rival explanation. Shares that have done badly over several months have often gone on doing badly for a while, and those that have done well have gone on doing well. This is called *momentum*. A study of American shares published in 1996 found that past returns and earnings surprises each helped to predict later returns, and that neither made the other redundant [[2]](#references). Our rule put the two in opposition. It bought the good news and the bad price together.

## What happened

<picture><source media="(max-width: 600px)" srcset="assets/earnings-price-momentum-mobile.png"><img src="assets/earnings-price-momentum.png" alt="Bar chart of return a year against two comparisons. Improving companies whose price lagged earned 2.7 points a year less than all eligible companies, and 0.8 less than companies with a similar past price change. Improving companies whose price had already risen earned 1.6 more than all eligible companies, and 0.4 more than companies with a similar past price change." width="100%"></picture>

| Companies with improving profit and cash flow | Against all eligible companies | Against companies with a similar past price change |
|---|---:|---:|
| **Share price lagging** (the idea we tested) | **−2.7** | **−0.8** |
| Share price already ahead (a comparison) | +1.6 | +0.4 |

*Percentage points a year, after assumed trading costs of 0.25% on each purchase and sale.*

Read the first column alone and there seem to be two discoveries: avoid improving companies with weak shares, and buy those with strong ones. Read the second and both shrink towards nothing. Good accounts were common to both groups. What separated them was the price.

One more figure points the same way. *All* companies with lagging prices, whatever their accounts, trailed by about 1.6 points. The rule started from a weak group, and selecting the improving companies within it did not help.

## How sure are we?

Less sure than the chart looks.

**The loss itself could be chance.** We tried 38 versions of this and a related idea. After allowing for that many attempts, the 90% range for the main result runs from −6.2 to +0.9 points a year. That includes zero, so it does not prove that the rule destroys value. We had asked in advance for a gain of at least one point a year, and the range leaves little room for one.

**The price explanation is not settled.** One method explains most of the gap and another explains none of it. The comparison above was made after the main result was known, and its group of similar companies includes the chosen ones, which pulls the gap towards zero. The other method removes the influence of broad market factors, including a published momentum portfolio. It left a shortfall of 2.8 points and found almost no link with momentum. We lean towards the first, because it matches companies directly on the thing we suspected. We would not call it proven.

**The winning group is not a strategy either.** It was a comparison and not the idea under test. Its 90% range is −2.2 to +5.8, and the 0.4 points left after matching on price cannot be told apart from zero. Turning a failed rule upside down after seeing the result is one of the easiest ways to fool oneself.

## Why might a price know more than the accounts?

Suppose that two invented companies, Hazel and Rowan, each report profit and cash flow up 20% over the past twelve months. Hazel's shares have risen by 15%. Rowan's have fallen by 15%.

On the accounts they are twins. But accounts describe a year that has ended. In Rowan's case, the customer who bought a third of its output has announced that it will not renew. Every shareholder can read that. It will not appear in reported profit for another two or three quarters.

A screen that sorts on profit growth and a weak price will find Rowan every time. It will also find the company that the market has misjudged, and it cannot tell them apart. If the first kind is commoner than the second, the screen loses.

That is an explanation of how the result *could* arise. We did not examine why each company's shares had lagged, so we cannot say how many were Rowans.

## Using this

A gap between accounts and price is a good reason to begin work and a poor reason to finish it. Four questions are worth asking before calling it an opportunity.

1. **What does the price know?** Look for news since the last accounts: guidance, contracts, regulation, a competitor, a refinancing.
2. **Has the whole industry moved, or only this company?** The second needs a specific explanation.
3. **What would the next two reports have to show?** Write it down. If they disappoint, the market was early and you were not.
4. **If someone shows you a test of the idea, what was it compared with?** Any rule that buys weak prices should be set against other companies with equally weak prices. Otherwise it is being credited, or blamed, for something else.

The last question goes beyond this rule. A backtest usually answers "did it beat the market?" The better question is "did it beat something simpler that owned the same kind of share?"

## Limits

The test covers about a thousand of the largest American companies, leaving out banks, insurers and other financial firms. It uses share prices at quarter ends, reconstructed from regulatory filings, so nothing that happened within a quarter is visible. Holdings were kept for six months in equal amounts. Earlier Pantheon and published work had already looked at these years, so this is not a test on untouched data. When a company disappeared from the records without a clear outcome, we had to assume one, and the shortfall runs from 1.1 to 3.1 points depending on that assumption. Smaller companies, other countries and shorter holding periods could behave differently. With 13 years of returns, a genuine advantage would need to be about 3.4 points a year to be found reliably. A small one could have been missed.

## What would change our view

A gain of a point or more a year over companies *with the same past price change*, in years or markets we have not looked at, with the rule fixed beforehand. A test that recorded why each price had lagged would be better still, because it could separate neglect from bad news.

## Read next

[The 5.6-Point Backtest Illusion](backtest-survivorship-and-look-ahead-bias.md) explains why this test used the companies that could have been bought at the time. [How Much Backtest History Is Enough?](how-much-backtest-history-is-enough.md) shows why 13 years settles so little. [The Hidden Bias in Measuring Business Quality](missing-loss-years-in-business-quality.md) is about accounts that look better than they should.

## References

1. Bernard, V. L. and Thomas, J. K. (1989). Post-earnings-announcement drift: delayed price response or risk premium? *Journal of Accounting Research*, 27 (Supplement), 1–36. [doi.org/10.2307/2491062](https://doi.org/10.2307/2491062)
2. Chan, L. K. C., Jegadeesh, N. and Lakonishok, J. (1996). Momentum strategies. *The Journal of Finance*, 51(5), 1681–1713. [doi.org/10.1111/j.1540-6261.1996.tb05222.x](https://doi.org/10.1111/j.1540-6261.1996.tb05222.x)

Company accounts and institutional holdings reports are those filed with the US Securities and Exchange Commission. The result was rebuilt with separate code by a second reader within the programme, an AI system, and has not been externally audited. That rebuild added spin-offs that the first run had missed, and its figures are the ones shown; the 90% ranges come from the first run, whose results were within 0.1 points. Company-level results are not published.

---

**Cite as:** Pantheon Research (2026). “When Good Earnings Meet a Falling Stock Price.” *Pantheon Open Research*, OR-09, 26 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/good-earnings-falling-stock-price.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
