# Did Momentum Work, or Was It Gold?

**Our momentum rule beat an equal mix of the same assets by two points a year. It did not reliably beat fairer rivals, and without gold it had no lead at all.**

*[Pantheon Open Research](README.md) · OR-23 · 27 December 2026 · Reconstructed returns on US-dollar assets over about fifty years · Historical simulation*

Momentum means holding what has recently done better than the alternatives. We tested one such rule on US shares, US government bonds and gold, over about fifty years. After assumed trading costs and fund fees, it beat an equal mix of the same assets by 2.0 percentage points a year.

That was our main comparison, fixed before we saw any result, and the rule passed it. Many backtests stop there. We had planned three more questions. Did the rule simply take more risk? Did it depend on one asset? And did it beat a portfolio that an ordinary investor might hold anyway?

## One rule, three comparisons

<picture><source media="(max-width: 600px)" srcset="assets/momentum-comparisons-mobile.png"><img src="assets/momentum-comparisons.png" alt="Lead of a momentum rule in points a year, with 90% ranges. Against an equal mix of the same assets: plus 2.0, range 0.4 to 3.7. Against the same mix at equal volatility: plus 0.5, range minus 0.9 to 1.9. Rule without gold against a mix without gold: minus 0.1, range minus 1.5 to 1.2. Only the first range lies wholly above zero, and it does not allow for the other ideas we tested." width="100%"></picture>

**Against the equal mix: +2.0.** The range is a rough 90% interval. It shows how far the result might move if history had dealt the same kinds of years in another order.

**At equal volatility: +0.5.** The rule's value swung more than the mix's did. So we combined it with enough Treasury bills to make the swings equal, and compared again.

**Without gold: −0.1.** We took gold out of the rule *and* out of the mix, and ran both again. So this row has a different yardstick from the first two. We repeated the test for each of the other assets in turn, as planned from the start. Only taking out gold ended the lead.

These are separate tests and not steps in a sum. Nobody can subtract one row from another and say how much of the lead came from risk and how much from gold.

The third question needs no chart. Against a conventional portfolio of 60% shares and 40% bonds, the rule's lead was small and well inside what chance can produce.

The first range does lie above zero, but it treats this rule as our only idea. We were testing several at the time. Widened to allow for that, the range includes zero. The ranges in the other two rows were worked out after we had seen the results.

## Why equal risk changes the picture

Invented numbers show the step. Volatility is the usual size of the yearly swings.

| | Return a year | Volatility |
|---|---:|---:|
| **Equal mix** | 8.0% | 10% |
| **Momentum rule** | 11.0% | 15% |
| **Treasury bills** | 3.0% | about 0% |
| **Two-thirds rule, one-third bills** | **8.3%** | **10%** |

The rule leads by three points. Held at the same risk as the mix, it leads by about 0.3. Most of the lead was payment for bigger swings.

This check has a weakness of its own. The right share of bills is known only when the whole period is over, so the matched account is a yardstick and not something that anyone could have held.

## What the gold test says

It says that this result depended on having gold on the list.

It does not say that gold caused the return. Taking an asset away changes every later choice the rule makes, and it changes the equal mix as well. Nor does it say that momentum fails. Published studies report it across many markets and countries [[1]](#references).

What it does is shrink the claim. “Buying recent winners works” is a statement about markets. “Buying recent winners worked on a list that included gold” is a statement about one list in one half-century. Nobody at the start could have known which asset would matter.

## How much fifty years can prove

Less than it seems. A small lead can need [far more than fifty years](how-much-backtest-history-is-enough.md#one-number-for-the-size-of-an-advantage) of data to confirm. So these results do not prove that the rule is worthless. They show that its most impressive number came from its easiest comparison.

Ask four things of any impressive backtest:

1. What is left at equal risk?
2. What is left without any one asset?
3. Does it beat a simple portfolio you could really hold?
4. How many other ideas were tried?

## What this does not show

- **You cannot rebuild it.** We do not publish the rule's settings or its full list of assets. You can check the reasoning here, but you have to take the figures as our report. Within the programme they were rebuilt with separate code, by AI systems.
- **These are stand-ins and not funds.** The returns were reconstructed from published data [[2]](#references) [[3]](#references) [[4]](#references). Bond returns are modelled from yields, and gold prices are monthly averages. Nobody could have traded at them, and no account earned them.
- **The history was not new.** Others had studied these decades before us, and so had we. A rule can fail on such data, but it cannot be confirmed there.
- **One country, before tax.** The shares and bonds are American, and nothing here shows that the result holds elsewhere. Tax is not counted.

## What would change our view

A lead that survives at equal risk, does not hang on a single asset, and appears in data that played no part in choosing the rule.

## Read next

[Bitcoin's 200-Day Moving Average](bitcoin-200-day-moving-average.md) compares a trend rule with simply holding less. [How to Find a Winning Trading Strategy in a Market With No Alpha](winning-strategy-no-alpha.md) shows why the number of ideas tried matters so much. [Does Keeping Cash for a Crash Pay?](keeping-cash-for-a-crash.md) applies the same matched comparison to a cash reserve.

## References

1. Asness, C. S., Moskowitz, T. J. and Pedersen, L. H. (2013). Value and momentum everywhere. *The Journal of Finance*, 68(3), 929–985. [doi.org/10.1111/jofi.12021](https://doi.org/10.1111/jofi.12021)
2. Chen, A. Y. and Zimmermann, T. (2022). Open source cross-sectional asset pricing. *Critical Finance Review*, 11(2), 207–264. [doi.org/10.1561/104.00000112](https://doi.org/10.1561/104.00000112). Data release of October 2026, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Used in changed form.
3. Board of Governors of the Federal Reserve System. *Selected Interest Rates (H.15)*. [federalreserve.gov/releases/h15](https://www.federalreserve.gov/releases/h15/). Downloaded December 2026.
4. The World Bank. *Commodity Price Data (The Pink Sheet)*. [worldbank.org/en/research/commodity-markets](https://www.worldbank.org/en/research/commodity-markets). [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Used in changed form.

---

**Cite as:** Pantheon Research (2026). “Did Momentum Work, or Was It Gold?” *Pantheon Open Research*, OR-23, 27 December 2026. <https://github.com/0xjacobzhao-byte/pantheon-research-overview/blob/main/docs/research/did-momentum-work-or-was-it-gold.md>

*© 2026 Pantheon Research. All rights reserved. Pantheon Research is an investment research platform built in Singapore. This note is for research and education and is not investment advice. Pantheon Research and its founder may hold positions in the markets discussed. See [important information](README.md#important-information). More notes: [Pantheon Open Research](README.md).*
