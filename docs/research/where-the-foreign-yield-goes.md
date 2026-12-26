# Where Does the Higher Foreign Yield Go?

**Into the price of the hedge. At the exchange rate that the two interest rates imply, 5% abroad turns back into the 2% you could have had at home.**

*[Pantheon Open Research](README.md) · OR-26 · 27 December 2026 · Invented currencies, rates and costs · Worked example with code to run*

A one-year deposit at home pays 2%. The same deposit in another country pays 5%. You have no wish to gamble on the exchange rate, so you decide to hedge it. Do you keep the extra 3 points?

At the benchmark price, no. You keep nothing extra, and after dealing costs you end up slightly behind.

## One hundred thousand, followed both ways

All numbers are invented. One unit of the foreign currency costs 1.25 of yours today. Both deposits last exactly one year and pay interest once, at the end.

**At home.** 100,000 grows by 2% to **102,000**.

**Abroad.** You exchange 100,000 at 1.25 and receive 80,000 in foreign currency. It grows by 5% to 84,000. What that is worth to you depends on the exchange rate in a year:

| Foreign currency in a year | You receive | Return |
|---|---:|---:|
| Rises 5%, to 1.3125 | 110,250 | 10.25% |
| Unchanged, at 1.25 | 105,000 | 5.00% |
| Falls 2.86%, to 1.2143 | 102,000 | 2.00% |
| Falls 5%, to 1.1875 | 99,750 | −0.25% |

To remove that uncertainty you sell the 84,000 today, for delivery in a year, at a price fixed now. This is a *forward* contract. If the price is 1.2143, your 84,000 brings back **102,000**. That is the home deposit again. (1.2143 is rounded. The exact price, 1.275 ÷ 1.05, gives exactly 102,000.)

<picture><source media="(max-width: 600px)" srcset="assets/foreign-yield-two-routes-mobile.png"><img src="assets/foreign-yield-two-routes.png" alt="Two routes for 100,000 of home currency over one year. At home it earns 2% and becomes 102,000. Abroad it is exchanged at 1.25 into 80,000 of foreign currency, earns 5% to become 84,000, and is exchanged back at the forward price of 1.2143 agreed on the first day, which also gives 102,000." width="100%"></picture>

## Why 1.2143?

It is the price at which the two routes tie:

> **Forward = today's rate × (1 + home interest) ÷ (1 + foreign interest)** = 1.25 × 1.02 ÷ 1.05 = 1.2143

Suppose the forward were still 1.25. Anyone who could borrow at home at 2% could deposit abroad at 5%, sell the proceeds forward and lock in 3% on borrowed money. In theory, banks doing exactly that push the prices back into line until the gain is gone. This benchmark is called *covered interest parity*.

The lower forward price is not a forecast that the foreign currency will fall. It is the interest gap, expressed as an exchange rate.

## Three ways to get the sum wrong

**Hedging only what you sent.** You will have 84,000 to bring back, and not 80,000. Sell only 80,000 forward and the 4,000 of interest is still exposed to the exchange rate.

**Mixing a yearly rate with a shorter period.** For a 91-day deposit, 5% a year earns about 1.25%, and the matching forward is only 0.74% below today's rate. What remains is 0.50%, which is 2% a year for 91 days. Take the full 3 points from the 1.25% and you would wrongly expect a loss.

**Reading the quote backwards.** Here a price is home money per foreign unit, so the forward is *lower* than today's rate. Quoted the other way, today's rate is 0.8000 and the forward is 0.8235, which is *higher*. It is the same contract.

## Then come the costs

Suppose each exchange costs 0.1% of the amount. You make two, one today and one through the forward. The hedged route then ends at 101,796, a return of 1.80%.

A short hedge pays those costs more often. Over 91 days the same two charges take the return from 0.50% to 0.30%. In yearly terms, 2% becomes about 1.2%.

```python
spot, home, abroad, cost = 1.25, 0.02, 0.05, 0.001
for days in (365, 91):
    h, a = 1 + home * days / 365, 1 + abroad * days / 365
    forward = spot * h / a
    hedged = (1 - cost) / spot * a * forward * (1 - cost)
    print(days, round(forward, 4), f"{h - 1:.2%} {hedged - 1:.2%}")
# 365 1.2143 2.00% 1.80%
# 91 1.2408 0.50% 0.30%
```

## A calculated forward proves nothing

We worked out 1.2143 *from* the two interest rates. The two routes had to tie, because we chose the price that makes them tie. A calculation like this cannot show that a market is fair, or that it offers a bargain. For that you need a price someone will actually trade with you.

<picture><source media="(max-width: 600px)" srcset="assets/foreign-yield-forward-price-mobile.png"><img src="assets/foreign-yield-forward-price.png" alt="Line chart of the hedged return against the forward price you are quoted, from 1.200 to 1.225. Before costs the return equals the 2% home deposit at a forward of 1.2143. After costs of 0.1% on each exchange it needs 1.2167. At 1.22 the return is 2.48% before costs and 2.28% after." width="100%"></picture>

If a bank offered you 1.22, the hedged route would end at 102,480 before costs and 102,275 after. That would beat the home deposit. With these costs, any quote below 1.2167 would not.

Real markets do depart from the benchmark. Economists at the Bank for International Settlements found persistent gaps after the 2008 financial crisis, which they linked to demand for hedges and the cost of banks' balance sheets [[1]](#references). Other researchers found them among the major currencies and tied them to bank regulation [[2]](#references). Those gaps were measured with wholesale market rates. They do not tell you what a small investor would be offered.

## What the hedge leaves behind

- **Credit.** The foreign bank must repay you, and the other side of the forward must perform. If one deposit pays more because its bank is weaker, the extra yield is payment for that risk.
- **Collateral.** If the foreign currency rises, the forward shows a loss before the deposit matures. You may be asked for cash in the meantime. [That is how a hedged trade can fail](how-a-hedged-trade-can-lose.md).
- **An uncertain amount.** A deposit pays a known sum. Shares, or a bond you may sell early, do not, so the hedge will be too large or too small.
- **Borrowed money.** If you borrow at home at 3% to do this, a hedged 2% is a loss.

## Before you hedge a foreign yield

1. Ask for the forward price for your exact amount and date.
2. Convert principal and interest at that price, after costs.
3. Compare the result with a home deposit of the same length and the same safety.

If the result is higher, ask which risk you are being paid for.

## What this does not show

The example describes no real currency pair and says nothing about whether hedged yields are attractive today. It leaves out tax. Interest is simple, on a 365-day year. Real deposits may use a 360-day year, and the two must be converted before they are compared.

## What would change the conclusion

A forward price that someone will actually trade, far enough above the calculated one to cover your costs, on deposits of equal safety. The calculation tells you where that line is. It cannot tell you whether the market is above it.

## Read next

[Can Currency Models Beat a No-Change Forecast?](currency-forecasts-versus-no-change.md) covers the choice not to hedge. [When Cash Pays More Than Bonds](when-cash-pays-more-than-bonds.md) compares two yields with different dates instead of different currencies.

## References

1. Borio, C., McCauley, R., McGuire, P. and Sushko, V. (2016). Covered interest parity lost: understanding the cross-currency basis. *BIS Quarterly Review*, September 2016, 45–64. [bis.org](https://www.bis.org/publ/qtrpdf/r_qt1609e.htm)
2. Du, W., Tepper, A. and Verdelhan, A. (2018). Deviations from covered interest rate parity. *The Journal of Finance*, 73(3), 915–957. [doi.org/10.1111/jofi.12620](https://doi.org/10.1111/jofi.12620)

---

**Cite as:** Pantheon Research (2026). “Where Does the Higher Foreign Yield Go?” *Pantheon Open Research*, OR-26, 27 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/where-the-foreign-yield-goes.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
