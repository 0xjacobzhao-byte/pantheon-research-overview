# The Hidden Bias in Measuring Business Quality

**A "five-year average return" may contain only the good years. We found the error in our own test.**

*[Pantheon Open Research](README.md) · OR-12 · 26 December 2026 · Company accounts filed to June 2025 · Synthetic demonstration, with a correction to our own study*

Return on invested capital is a favourite measure of business quality. It divides a company's operating profit by the money tied up in the business. A high figure, sustained for years, suggests something that competitors find hard to copy.

Most definitions use profit *after tax*. That small refinement hides a trap. The tax rate is worked out as tax divided by profit before tax, and in a loss-making year it means nothing. A careful program sees a meaningless tax rate and returns a blank. The next line of the program averages whatever is left.

**No rule says "ignore the losses". They vanish anyway.** It happened in one of our own tests, along with something worse.

## Five years of an invented company

Damson does not exist. It has 100 million invested in the business every year, and it swings between good years and bad ones.

<picture><source media="(max-width: 600px)" srcset="assets/quality-loss-years-mobile.png"><img src="assets/quality-loss-years.png" alt="Bar chart of the yearly return on invested capital of an invented company, Damson: 18%, minus 14%, 16%, minus 10% and 20%. The two loss years are marked as dropped. The average of all five years is 6%. The average of the three years that remain is 18%." width="100%"></picture>

| | Operating profit, millions | Return, all years | Return, loss years blank |
|---|---:|---:|---:|
| Year 1 | 18 | 18% | 18% |
| Year 2 | −14 | −14% | – |
| Year 3 | 16 | 16% | 16% |
| Year 4 | −10 | −10% | – |
| Year 5 | 20 | 20% | 20% |
| **Average** | 6 | **6%** | **18%** |

*To keep the arithmetic clear, returns are before tax. Removing tax from the three good years would lower the 18% but would not bring back the losses.*

Now put Damson beside Elder, a dull business that earns 8% every year. On the full record Elder is better, 8% against 6%. With the blanks, Damson is more than twice as good. **The ranking has reversed, and the more often a company loses money, the more the error flatters it.**

Taking the middle value in place of the average reduces the damage here, from 16% to 18%, but it is no cure. A company with three loss years in five has a true middle value below zero. Drop the losses and the middle value becomes the average of its two good years.

The average in the table is an average of yearly ratios. Because Damson's capital never changes, it equals total profit divided by total capital: 30 on 500, or 6%. When capital changes from year to year the two differ, and the second is usually the better summary of what the business earned.

## This is not survivorship bias

[Our first note](backtest-survivorship-and-look-ahead-bias.md) was about *companies* missing from a list. Here the company is present. Its name is in the table and its row looks complete. What is missing is part of its history, and it was removed for a reason connected with the very thing being measured.

It helps to separate three kinds of gap:

- **A missing year.** One company, one blank. The average is taken over what remains.
- **A missing company.** So many years are blank that the company has too few to be scored, and it leaves the results.
- **A missing universe.** Companies that failed were never in the data.

The first two happen *inside* a dataset that has passed every check for the third. Statisticians have long distinguished data lost at random from data lost because of their own value [[1]](#references). Only the random kind can be safely ignored.

## What happened in our own test

In November 2026 we tested whether a detailed measure of business quality, built from many items in the accounts, could tell which American companies would go on to earn high returns. We scored each company on what was known in June 2021, then took its middle return on capital, after tax, over the next three financial years. The method was fixed before we saw any outcome. A company needed at least two usable years.

An independent review found the trap. **Blank tax rates had removed the outcome of about 116 companies altogether.** The remedy was to measure returns before tax, so that a loss year could be counted like any other. The number of companies in the main test rose from 317 to 419.

The first account of this blamed the loss years. Checking it again for this note, we found that they were the smaller part. For more than 200 companies, the program had been dividing tax by the *domestic* part of the profit when it should have used the whole. For a company that earns much of its money abroad, that gives an absurd tax rate, and absurd rates were blanked too. Of 30 missing companies that we looked up (not a random sample), 22 showed a profit in every year we could check. With that fault repaired, only about 24 were still missing because of a blank tax rate.

So one rule had hidden two faults. It turned anything strange into a blank, and nobody was told how many blanks there were or why. **A blank is a decision, and somebody should have to look at it.**

## Did the correction rescue the measure?

No. We had asked for a clear advantage whether companies began with low, middling or high returns, and neither version showed one. Among companies that began with low returns, a better quality score made no visible difference. After the correction one of the groups held only eight companies, too few to judge.

There was a simpler rival all along: the latest year's return on capital. Ranking companies on that one number agreed more closely with their later returns (rank correlation 0.68, where 1 is perfect) than our detailed measure did (0.50). Before the correction the figures were 0.67 and 0.41. The repair helped the detailed measure more, and it still came second.

So we do not claim that it predicts anything. The test has a single starting date, and it concerns later business returns, not share prices. We designed the repair after seeing the first results, so we report it beside them and not in their place. The companies were also taken from our list of 2026, which brings in the bias described in our first note.

## Four checks for any quality figure

1. **Count the years.** "Five-year average" should come with the number of years in it. If the count is missing, ask.
2. **Look up the worst year.** Find a year in which the company lost money, and see whether it is in the figure.
3. **Read the rule for blanks.** Price-to-earnings ratios, tax rates, payout ratios and interest cover all break down when profit is negative. So does any average built on them.
4. **Prefer a measure that survives a loss.** Operating profit before tax, divided by invested capital, works in every year in which capital is positive. Researchers often prefer operating income for a related reason: it is less disturbed by one-off items and tax [[2]](#references).

The same questions apply when an AI assistant or a data service supplies the number. The figure will arrive without a warning, because no step in the calculation failed.

## What would change our view

On the measure: a new test, with loss years included from the start and on companies chosen as of the time, in which the detailed score beats last year's return. The bias itself follows from arithmetic. Its size does not: it depends on how many companies lose money, and in our test it was smaller than we first believed.

## Read next

[Can AI Financial Research Be Trusted?](how-to-verify-ai-financial-research.md) shows how to count what was never checked. [What We Learned from 85 Investment Research Claims](what-we-learned-from-85-research-claims.md) sets out how often a more elaborate method failed to beat a simple one. The role of business quality in our work is in [Chapter 3 of the methodology](../methodology/03-equity-research.md).

## References

1. Rubin, D. B. (1976). Inference and missing data. *Biometrika*, 63(3), 581–592. [doi.org/10.1093/biomet/63.3.581](https://doi.org/10.1093/biomet/63.3.581)
2. Barber, B. M. and Lyon, J. D. (1996). Detecting abnormal operating performance: the empirical power and specification of test statistics. *Journal of Financial Economics*, 41(3), 359–399. [doi.org/10.1016/0304-405X(96)84701-5](https://doi.org/10.1016/0304-405X%2896%2984701-5).

Company accounts are those filed with the US Securities and Exchange Commission. The company figures were checked by a separate reviewer within the programme, an AI system, by running the same program again. They have not been rebuilt with separate code or externally audited. Company-level scores and the scoring method are not published.

---

**Cite as:** Pantheon Research (2026). “The Hidden Bias in Measuring Business Quality.” *Pantheon Open Research*, OR-12, 26 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/missing-loss-years-in-business-quality.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
