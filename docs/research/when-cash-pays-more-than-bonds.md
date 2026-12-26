# When Cash Pays More Than Bonds

**Cash at 5% against a bond at 4% looks like an easy choice. It depends on a number that neither yield shows.**

*[Pantheon Open Research](README.md) · OR-10 · 26 December 2026 · Worked example, with one check on US yields from 1982 to 2026 · Calculation*

A one-year deposit pays 5%. A five-year government bond pays 4%. Why would anyone buy the bond?

If yields stay where they are, nobody should, for one year at least. The deposit turns 100 into 105 and the bond turns it into 104. But the bond can be sold after a year at a price that nobody knows today. If its yield has slipped from 4% to 3.73%, the two investments finish level. If it has fallen to 3%, the bond wins by almost three points.

**The extra point on cash is a cushion against being wrong about bonds, and here the cushion is about a quarter of a point wide.**

## One hundred, invested two ways

The figures are invented so that you can check them. Both investments start at 100 and there is no tax, dealing cost or risk of default.

- **Cash** pays 5% for one year. It ends at 105, whatever happens.
- **The bond** is bought at 100. It pays 4 a year for five years and then returns 100. After one year the owner collects the first 4 and sells. The buyer receives four more payments of 4, and the 100.

What the buyer will pay depends on the yield available on four-year bonds that day. At a yield of 3%:

> 4 ÷ 1.03 + 4 ÷ 1.03² + 4 ÷ 1.03³ + 104 ÷ 1.03⁴ = 103.72

Add the 4 already collected and the bond has turned 100 into 107.72.

<picture><source media="(max-width: 600px)" srcset="assets/cash-bond-breakeven-mobile.png"><img src="assets/cash-bond-breakeven.png" alt="Line chart of the value of 100 after one year against the bond's yield when it is sold. Cash is a flat line at 105. The bond slopes down from 111.6 at a yield of 2% to 97.1 at 6%. The lines cross at a yield of 3.73%, just below the 4% at which the bond was bought." width="100%"></picture>

| Bond's yield after one year | Sale price | Bond, with coupon | Cash | Better |
|---:|---:|---:|---:|---|
| 2.00% | 107.62 | 111.62 | 105.00 | Bond, by 6.62 |
| 3.00% | 103.72 | 107.72 | 105.00 | Bond, by 2.72 |
| **3.73%** | **101.00** | **105.00** | **105.00** | **Level** |
| 4.00% | 100.00 | 104.00 | 105.00 | Cash, by 1.00 |
| 5.00% | 96.45 | 100.45 | 105.00 | Cash, by 4.55 |
| 6.00% | 93.07 | 97.07 | 105.00 | Cash, by 7.93 |

*The tie is at 3.726%, shown as 3.73% here and below.*

A yield is what you earn if you hold a bond to the end. Over any shorter period you earn the *total return*, which is the income plus the change in price. For cash the two are the same. For a bond they can be very different.

## Where the cushion comes from

A bond's price moves against its yield, and *duration* says by how much. With four years left, this bond has a duration of about 3.6, so a fall of one point in its yield raises the price by roughly 3.6%.

Cash starts one point ahead. To close that gap the price must rise by one point, which takes a fall in yield of about 1 ÷ 3.6, or 0.28 of a point. The exact answer is 0.27.

This gives a quick test for any such choice. **Divide cash's lead by the bond's duration at the end of the period.** The answer is how far the bond's yield must fall for the two to tie. A thirty-year bond has a much longer duration, so its cushion is thinner still, and its losses when yields rise are far larger.

The test says how much must change. It does not say whether it will.

## The second risk is on the cash side

Cash looks like the safe choice because its value does not move. Its *income* does. The 5% lasts for a year. An investor who needs the money in five years must then accept whatever deposits pay, four times over.

Suppose that after the first year cash pays a steady rate for four years, and that the bond's coupons are reinvested at that same rate.

| Rate on cash in years two to five | 100 in cash after five years | 100 in the bond after five years |
|---:|---:|---:|
| 2% | 113.66 | 120.82 |
| 3% | 118.18 | 121.24 |
| **3.73%** | **121.55** | **121.55** |
| 4% | 122.84 | 121.67 |
| 5% | 127.63 | 122.10 |

The same 3.73% appears, and that is no coincidence. It is the market's implied price for money over years two to five. A one-year investor meets it as the yield at which the bond can be sold. A five-year investor meets it as the average rate that cash must go on paying.

So the two choices carry different risks. The bond has an uncertain price next year and an almost certain result in five years. Cash has a certain result next year and an uncertain one in five years. **The safer asset is the one whose date matches yours.**

## Is an inverted curve a signal to hold cash?

When short rates stand above long ones, the yield curve is said to be *inverted*. A simple rule follows: move from bonds to cash until it turns back. We tested one version, fixed in advance, on yields published by the Federal Reserve [[3]](#references).

Of 537 months from 1982 to 2026, 60 began with the ten-year Treasury yield below the three-month one. In those months a five-year Treasury, with its return modelled from published yields, beat bills by 0.22 points on average. In the other months it beat them by 0.17. For the rule to work, the bond had to do worse than bills after an inversion. It did not.

Nor does this show that inversions are good for bonds. Measure the short rate slightly differently, with monthly averages of the three-month bill, and the bond still beats bills after an inversion, but by *less* than in other months (0.10 against 0.18). Neither difference can be told apart from chance. The 60 months belong to only 11 episodes, and yields fell for most of the period, which helped bonds throughout. The test supports only a modest statement: a higher yield on cash did not reliably mean a higher return on cash over the next month.

Why might that be? An inverted curve usually means that investors already expect short rates to fall. The bond's lower yield contains that expectation. Research on American yields has found that such expectations are only partly borne out, and that how well they do depends on the horizon [[1, 2]](#references).

## Using this

1. **Write down when you need the money.** For a bill due next year, cash wins on certainty and the forecast is irrelevant.
2. **Work out the tie.** Cash's lead, divided by duration, gives the fall in yield you would be betting on or against.
3. **Ask what else must be true.** To prefer the bond for a year you need yields to fall by more than that. To prefer cash for five you need short rates to stay above the tie on average.
4. **Do not count the yield twice.** "Cash pays more" and "rates will fall soon" are both reasonable statements. Acting on both at once means deciding which matters more over *your* period.

A corporate bond adds the risk of default, and a foreign one the risk of currency. Inflation affects both choices, and tax may treat income and gains differently. None of these is in the example.

## What would change the conclusion

Nothing would change the arithmetic. On the signal, our view would move if holding cash after inversions beat bonds by a clear margin across many separate episodes, including decades in which yields were rising. The period we used contains few of those.

## Read next

[What Interest Rate Is Hidden in Four Options?](interest-rate-hidden-in-options.md) finds a borrowing rate in option prices. [Why Did Gold Rise While Real Interest Rates Rose?](gold-and-interest-rates.md) shows how the answer to a question about yields can change with the horizon. [How to Analyse a Singapore REIT](how-to-analyse-a-singapore-reit.md) follows higher rates through to a distribution. Treasury research is in [Chapter 5 of the methodology](../methodology/05-ficc-and-commodities.md).

## References

1. Fama, E. F. and Bliss, R. R. (1987). The information in long-maturity forward rates. *The American Economic Review*, 77(4), 680–692. [ideas.repec.org](https://ideas.repec.org/a/aea/aecrev/v77y1987i4p680-92.html)
2. Campbell, J. Y. and Shiller, R. J. (1991). Yield spreads and interest rate movements: a bird's eye view. *The Review of Economic Studies*, 58(3), 495–514. [doi.org/10.2307/2298008](https://doi.org/10.2307/2298008)
3. Data: Board of Governors of the Federal Reserve System, [H.15 Selected Interest Rates](https://www.federalreserve.gov/releases/h15/). Month-end ten-year and three-month constant-maturity yields set the signal. The next month's return on a five-year par bond is modelled from the five-year yield, less the three-month bill rate. Signals run from January 1982 to September 2026.

---

**Cite as:** Pantheon Research (2026). “When Cash Pays More Than Bonds.” *Pantheon Open Research*, OR-10, 26 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/when-cash-pays-more-than-bonds.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
