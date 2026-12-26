# What Interest Rate Is Hidden in Four Options?

**About 4% a year, if the four together cost 99 today and pay 100 in 91 days. Pay 0.25 more to trade them and it is about 3%.**

*[Pantheon Open Research](README.md) · OR-27 · 27 December 2026 · Invented prices only · Worked example with code to run*

Options are usually a way to bet on where a price will go, or to insure against it. Yet four of them can be combined so that the price no longer matters. What is left is a fixed payment on a fixed date. Something that costs 99 now and pays 100 later is a loan, and every loan has an interest rate.

## Two kinds of option, four positions

A **call** pays the amount by which the price ends *above* a chosen level, called the strike. A **put** pays the amount by which it ends *below*. If the price ends on the wrong side, the option pays nothing. If you *sell* an option, you make that payment instead of receiving it.

Take an invented share index and two strikes, 400 and 500. All four options end on the same day:

- buy a call at 400, and sell a call at 500
- buy a put at 500, and sell a put at 400

This combination is called a **box spread**. Here is what each part pays on the last day:

| Index | Buy call 400 | Sell call 500 | Buy put 500 | Sell put 400 | Sum |
|---:|---:|---:|---:|---:|---:|
| 350 | 0 | 0 | 150 | −50 | **100** |
| 450 | 50 | 0 | 50 | 0 | **100** |
| 550 | 150 | −50 | 0 | 0 | **100** |

There is a simple reason. Between the strikes, the two calls pay the distance the index has climbed above 400. The two puts pay the distance still left to 500. Those distances always add up to 100. Beyond either strike, one pair pays the full 100 and the other pays nothing.

<picture><source media="(max-width: 600px)" srcset="assets/option-box-payoffs-mobile.png"><img src="assets/option-box-payoffs.png" alt="Payoffs on the last day for index levels from 300 to 600. The bought call at 400 rises from 0 to 200. The sold call at 500 falls from 0 to minus 100. The bought put at 500 falls from 200 to 0. The sold put at 400 rises from minus 100 to 0. Added together they pay 100 at every index level." width="100%"></picture>

## From a price to a rate

Suppose the four together cost 99.00, and 91 days pass between paying and being paid. The gain is 1.00 on 99.00, or 1.01% for the period. To state it as a yearly rate, scale it by the calendar:

> **(100 ÷ price − 1) × 365 ÷ 91**

At 99.00 that gives 4.05% a year. This is a *simple* rate on a 365-day year. If you could repeat the deal at the same price all year, compounding would give 4.11%. Compare it only with other rates stated in the same way.

```python
for price in (98.90, 99.00, 99.10, 99.20, 99.25):
    gain = 100 / price - 1
    print(f"{price:.2f}  {gain:.3%}  {gain * 365 / 91:.2%}")
# 98.90  1.112%  4.46%
# 99.00  1.010%  4.05%
# 99.10  0.908%  3.64%
# 99.20  0.806%  3.23%
# 99.25  0.756%  3.03%
```

## A small price difference is a large rate difference

A change of 0.10 in the price sounds trivial. It is a tenth of one percent. But the whole gain is only 1.00, so 0.10 is a tenth of everything you earn. It moves the yearly rate by 0.41 points.

<picture><source media="(max-width: 600px)" srcset="assets/option-box-implied-rate-mobile.png"><img src="assets/option-box-implied-rate.png" alt="Line chart of the yearly rate implied by the price paid for a payment of 100 in 91 days. The rate falls as the price rises: 4.46% at 98.90, 4.05% at 99.00, 3.64% at 99.10 and 3.03% at 99.25." width="100%"></picture>

This matters because there are four options to trade, and each has its own gap between the buying and selling price. Suppose that the midpoints of those gaps add up to 99.00:

| What you pay | Price | Yearly rate |
|---|---:|---:|
| The midpoint, which nobody has offered you | 99.00 | 4.05% |
| Plus 0.05 on each of the four options | 99.20 | 3.23% |
| Plus 0.05 in total fees | 99.25 | 3.03% |

A full point has gone, and the payment at the end is still exactly 100.

Quotes taken at different moments cause a worse error. If the index moves by one point between reading the prices at one strike and those at the other, the calculated cost is wrong by about 1. The yearly rate is then wrong by about four points. An unusually high rate can be two prices that never existed together.

## A fixed payment is not a guaranteed return

- **Exercise.** The table works for *European* options, which can be used only on the last day. *American* options can be used earlier. If someone uses one you sold, you must settle it at once, and what remains is no longer a box.
- **Settlement.** All four must be settled against the same index value. If two use the opening price and two the closing price, the total is not fixed.
- **Leaving early.** Before the last day the box is worth whatever the market pays. If interest rates have risen, that can be less than you paid.
- **Every option must be filled.** With three of the four you have a bet on the index.
- **Someone must pay.** The payment depends on the clearing house and on your broker.
- **Your own cost of money.** Borrow at 5% to buy a box that yields 4%, and you lose. Tax can also change the comparison.

## The other side is a borrower

Whoever sells the box receives 99 now and owes 100 in 91 days. They are borrowing at the same 4.05%, before their own costs. They must also leave collateral with the broker, so the 99 may not be free to spend. The seller faces the same problem as [the investor whose hedge was closed](how-a-hedged-trade-can-lose.md): having enough money is different from having it in the right account.

## Why anyone looks at this

Because the payment does not depend on the index, a box price isolates the cost of money. Researchers have used boxes on index options to estimate an interest rate without relying on government bonds, which investors also value for their safety and ease of sale [[1]](#references). The options industry's own educational material describes the buyer as a lender and the seller as a borrower [[2]](#references). The idea is not new. A study published in 1989 tested box prices on a US options exchange against the values that theory allows [[3]](#references).

## What this does not show

No real option price was used, and nothing here says whether boxes pay more or less than a deposit or a government bill. The example assumes European options, one settlement value and full payment up front.

## What would change the conclusion

Nothing would change the constant payment under those assumptions. The rate depends entirely on the price. One firm quote for all four options together would tell you more than any set of separate midpoints.

## Read next

[Where Does the Higher Foreign Yield Go?](where-the-foreign-yield-goes.md) finds another interest rate inside a price. [Your Strategy Makes 3% Alpha. How Much Can You Actually Keep?](how-much-alpha-survives-trading-costs.md) shows the same effect of small costs on short holding periods.

## References

1. van Binsbergen, J. H., Diamond, W. F. and Grotteria, M. (2022). Risk-free interest rates. *Journal of Financial Economics*, 143(1), 1–29. [doi.org/10.1016/j.jfineco.2021.06.012](https://doi.org/10.1016/j.jfineco.2021.06.012)
2. The Options Industry Council (2025). [Option Box Spreads for Investors](https://www.optionseducation.org/getmedia/1dcd759e-d52b-4323-8095-c3a343cab824/Box-Spreads-Paper_2025.pdf).
3. Ronn, A. G. and Ronn, E. I. (1989). The box spread arbitrage conditions: theory, tests, and investment strategies. *The Review of Financial Studies*, 2(1), 91–108. [doi.org/10.1093/rfs/2.1.91](https://doi.org/10.1093/rfs/2.1.91)

---

**Cite as:** Pantheon Research (2026). “What Interest Rate Is Hidden in Four Options?” *Pantheon Open Research*, OR-27, 27 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/interest-rate-hidden-in-options.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
