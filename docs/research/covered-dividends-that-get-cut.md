# Why Companies With Fully Covered Dividends Still Cut Them

**About half of the cuts we found came from companies that had recently covered the dividend in full.**

*[Pantheon Open Research](README.md) · OR-19 · 26 December 2026 · US company accounts for fiscal years 2010–2014 and 2020–2023 · Reconstructed records, descriptive*

A company earns enough cash to pay its dividend, with some to spare. The dividend looks safe. How often is it cut anyway?

We rebuilt the dividend records of 822 US companies from annual accounts filed with the US Securities and Exchange Commission, and looked for cuts in the two years that followed. We counted by company-year, meaning one company in one year. A cut followed in 191 of 3,786 company-years, and in 98 of those the company's cash flow had covered the dividend in full.

There were two surprises on the way. The first is that "the dividend fell" is often not true, even when the accounts seem to say so. The second is that knowing more about the company did not help us much.

## First, what is a cut?

In this note a cut is a fall of 25% or more in the *ordinary* dividend per share, compared with the rate the company had been paying. A special dividend that ends, a share buyback and a share split are not cuts.

It sounds like a matter of looking it up. Take four companies that do not exist. Last year each had 100 million shares and paid an ordinary dividend of 0.25 a quarter.

- **Dogwood** also paid a one-off 1.00 after selling a building. This year it raised its quarterly payment to 0.26.
- **Elm** bought back 30 million of its shares, then raised its quarterly payment to 0.26.
- **Fir** paid 0.25 twice, then lowered the payment to 0.15.
- **Gorse** issued 60 million new shares to buy a rival and lowered its payment to 0.15 from the first quarter.

| Change on last year | Dogwood | Elm | Fir | Gorse |
|---|---:|---:|---:|---:|
| Total cash paid | −48% | −27% | −20% | −4% |
| Per share, full year | −48% | +4% | −20% | −40% |
| **Ordinary rate per share, latest quarter** | **+4%** | **+4%** | **−40%** | **−40%** |
| Was it a cut? | No | No | Yes | Yes |

A rule that looks for a 25% fall in total cash gets all four wrong. Dogwood's holders lost nothing they had been promised. Elm's holders each receive more. Fir's cut is real, but half a year of the old rate hides it. Gorse's is hidden by the new shares. Only the third line is right every time, and few data screens show it.

You can check the arithmetic, or put in a company of your own:

```python
def change(old, new):
    return f"{new / old - 1:+.0%}"

# name: (last year's quarters, one-off, this year's quarters, shares now in millions)
companies = {
    "Dogwood": ([.25] * 4, 1.00, [.26] * 4, 100),
    "Elm":     ([.25] * 4, 0.00, [.26] * 4, 70),
    "Fir":     ([.25] * 4, 0.00, [.25, .25, .15, .15], 100),
    "Gorse":   ([.25] * 4, 0.00, [.15] * 4, 160),
}
for name, (before, one_off, now, shares) in companies.items():
    paid = sum(before) + one_off
    print(name, change(paid * 100, sum(now) * shares),  # total cash
          change(paid, sum(now)),                       # per share, full year
          change(before[-1], now[-1]))                  # ordinary rate
```

The same thing happens in real filings.

<picture><source media="(max-width: 600px)" srcset="assets/dividend-cut-definitions-mobile.png"><img src="assets/dividend-cut-definitions.png" alt="Of 324 settled cases in which total cash dividends fell by at least 25%, 164 were real cuts in the ordinary dividend and 160 were not. Of 184 real cuts that could be checked, total cash showed 164 and missed 20." width="100%"></picture>

Total cash dividends fell by at least 25% over two years in 324 company-years that could be settled. Only 164 of them, 51%, were real cuts. Most of the others were one-off payments that did not come back.

Even a careful rule was not enough. Ours worked per share, allowed for share splits and set aside unusual quarters. When AI readers then searched for what each company had announced, 57 of the 197 falls it had called cuts turned out to be something else.

## Covered, and cut anyway

We called a dividend covered when cash from operations, less capital spending, was at least as large as all the dividends paid that year. Then we looked at the next two fiscal years.

<picture><source media="(max-width: 600px)" srcset="assets/dividend-cover-and-cuts-mobile.png"><img src="assets/dividend-cover-and-cuts.png" alt="Dividends not covered by cash: 15% were cut within two years, 93 of 628 company-years were followed by a cut. Dividends covered by cash: 3% were cut, 98 of 3,158 company-years were followed by a cut. The low rate in the large group gives as many cuts as the high rate in the small one." width="100%"></picture>

- **Not covered:** 15% cut the dividend (90% interval 12% to 18%).
- **Covered:** 3% cut it (2.5% to 3.7%).

So cover is worth checking. A company without it was nearly five times as likely to cut. But five in six company-years in the sample were covered, and a small risk spread over a large group produced as many cuts as a large risk in a small one.

One cut can follow two starting years, and is then counted twice. Counting each company once in each of the two periods, by its latest starting year before a cut, 67 of 135 had covered the dividend, which is again about half. By the earliest such year it was 79 of 135.

The reasons differ too. AI readers looked up why each company said it had cut, without being told its cover. Here each company counts once in each period. We looked up reasons for 134 of the 135. The last cut was added after this reading. Among companies whose dividend was *not* covered, the usual answer was weak results: 30 of 68. Among covered companies that was the main reason in only 9 of 66. They spoke instead of keeping cash in an emergency (17), reducing debt (13), or paying for investment or an acquisition (13).

That answers the question in the title. **Cover describes what last year's cash could pay for. A dividend is a decision about next year's cash.** A board can have the money and prefer another use for it. It can also have the money and fear that it will soon need it. It is seldom a casual choice: managers in a large survey were very reluctant to cut [[1]](#references).

One event weighs heavily here. All 17 of those emergency cases came from companies whose accounts for fiscal year 2020 came out as the pandemic began or during it. If we leave out every company-year that starts with fiscal 2020, covered companies made 46% of the cuts and not 51%. The point survives, but nobody should read it as a constant of nature.

## How often is a warning wrong?

Usually. If low cover is your alarm, it was wrong about 85% of the time. That is the share of uncovered dividends that were *not* cut within two years. Many companies with a bad cash year borrow, wait and recover. A warning here means a higher risk, and never that a cut is coming.

Could a better alarm be built? We wrote down four extra facts before looking at any result: how well profit covered the dividend, cash cover a year earlier, net debt, and the latest change in the dividend. We fitted the combination on one period and tested it on the other.

It was no better. The score is the chance that a company that cut was ranked as riskier than one that did not, so 0.50 is guessing and 1.00 is perfect. One year of cash cover alone scored 0.72 and the combination 0.71. The difference was −0.014, with an interval from −0.043 to +0.014 that allows for the several versions we tried. We had called 0.05 a useful improvement, and the data rule that out for this combination. When each flagged the riskiest tenth of companies in the later period, about one warning in seven was right for either.

This does not say that profits are irrelevant. In an older study of established American companies, half of those with an annual loss reduced the dividend, against 1% of the rest [[2]](#references). Our question was narrower: whether these facts, known *beforehand*, add to cash cover. Better data might still help, such as loan terms, board statements or a stated payout policy. We did not test those.

## What to do with this

1. **Before you call it a cut, find the ordinary rate.** Compare the latest normal payment per share with the same payment a year earlier. Remove one-offs, and check for splits and moved payment dates.
2. **Read cover as a question about risk.** It lowers the odds of a cut. It does not remove them.
3. **When cover is good, ask about intentions.** Is debt due? Is a large purchase planned? Is the payment set by a formula that will fall with profit?
4. **When cover is poor, do not assume the worst.** Most such dividends survived the next two years.
5. **Distrust any cut statistic that does not define a cut.** Ask what happened to one-off payments, and to companies that disappeared.

## What this does not show

Banks, insurers, property companies and utilities were left out, as were companies paying less than 10 million dollars a year, and the years 2015 to 2019. The later period follows an unusual shock. Companies that stopped reporting within two years, mostly because they were bought, are not counted as safe: there were 212 such company-years, and another 193 where the record was unclear.

The labels are good but not perfect. AI readers checked every flagged fall against public sources, but only 94 of the dividends that seemed not to have been cut, and one of those was judged a cut after all. A small share of cuts in the much larger remainder may be missing. We counted a cut when the ordinary dividends of a full fiscal year were at least 25% below the starting rate. We know of 38 possible cuts that came too late in the second year to show in annual totals. Some companies had already lowered their dividend during the starting year. If they then held the new rate, they count here as "not cut".

Cover here includes one-off payments, which can make a sound company look stretched. We did not look at share prices, so nothing here says that companies with good cover are better investments. A second reader within the programme, an AI system, recalculated cash cover from its own download and repeated the comparison of warnings with separate code. It used our labels of which dividends were cut, which it checked in part but did not rebuild. With a cruder definition of a cut, the four extra facts seemed to help a little.

## What would change our view

Records from other markets and calmer years in which covered companies almost never cut. Or a fact, available beforehand, that separates the few that do.

## Read next

[A 7% Dividend Yield Can Mean Two Very Different Things](how-to-read-a-dividend-yield.md) shows how to work out cash cover from a set of accounts. It subtracts only maintenance spending, which is less strict than the measure here. [The Hidden Bias in Measuring Business Quality](missing-loss-years-in-business-quality.md) is another case in which the definition decided the result.

## References

1. Brav, A., Graham, J. R., Harvey, C. R. and Michaely, R. (2005). Payout policy in the 21st century. *Journal of Financial Economics*, 77(3), 483–527. [doi.org/10.1016/j.jfineco.2004.07.004](https://doi.org/10.1016/j.jfineco.2004.07.004)
2. DeAngelo, H., DeAngelo, L. and Skinner, D. J. (1992). Dividends and losses. *The Journal of Finance*, 47(5), 1837–1863. [doi.org/10.1111/j.1540-6261.1992.tb04685.x](https://doi.org/10.1111/j.1540-6261.1992.tb04685.x). NYSE companies with established records, losses in 1980–1985.

Sources: company accounts filed with the US Securities and Exchange Commission. Cuts and their stated reasons were read from filings, company announcements and, in some cases, public news and dividend-history pages. Calculations are ours. Dogwood, Elm, Fir and Gorse are invented.

---

**Cite as:** Pantheon Research (2026). “Why Companies With Fully Covered Dividends Still Cut Them.” *Pantheon Open Research*, OR-19, 26 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/covered-dividends-that-get-cut.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
