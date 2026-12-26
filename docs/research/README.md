<picture><source media="(max-width: 600px)" srcset="assets/masthead-mobile.png"><img src="assets/masthead.png" alt="Pantheon Open Research. What the evidence supports, what it rejects, and how to tell the difference. A grid shows 85 research entries: 8 supported, 24 rejected, 25 that could not be decided and 28 without a verdict." width="100%"></picture>

# Pantheon Open Research

Short research notes for people who make or question investment decisions. Some report our own tests, including the ones that went against us. Others explain a method with invented numbers that you can check by hand.

Start with [the 5.6-point backtest illusion](backtest-survivorship-and-look-ahead-bias.md) if you invest, or with [verifying AI research](how-to-verify-ai-financial-research.md) if you use an AI assistant.

## The notes

**01 · [The 5.6-Point Backtest Illusion](backtest-survivorship-and-look-ahead-bias.md)**<br>
*How can a backtest win with no strategy?* In a test from 2013, today's list of US companies beat about a thousand companies available at the time by 5.6 points a year. Keeping only the companies that survived added 0.9.<br>
<sub>Historical simulation, with a synthetic program to run</sub>

**02 · [Bitcoin's 200-Day Moving Average](bitcoin-200-day-moving-average.md)**<br>
*Does the rule time the market?* At best it cut the worst fall from 77% to 53%. Always holding a smaller amount cut it to 47%.<br>
<sub>Historical simulation</sub>

**03 · [What We Learned from 85 Investment Research Claims](what-we-learned-from-85-research-claims.md)**<br>
*What survives when failures are counted?* Eight were supported. None of them claims to beat a simple alternative.<br>
<sub>Review of our own record</sub>

**04 · [Can AI Financial Research Be Trusted?](how-to-verify-ai-financial-research.md)**<br>
*How do you check an AI answer?* A genuine quotation can sit beside a wrong number. Check them separately, and count what was never checked.<br>
<sub>Synthetic demonstration with open-source code</sub>

**05 · [Why Did Gold Rise While Real Interest Rates Rose?](gold-and-interest-rates.md)**<br>
*Has the old link broken?* Not over two days. Over a month it depends on how the dollar is treated. Over nearly five years other forces were larger, and we cannot say which.<br>
<sub>Empirical estimate</sub>

**06 · [How Much Backtest History Is Enough?](how-much-backtest-history-is-enough.md)**<br>
*How long before a test means something?* About 25 years for a very good strategy and 155 for a modest one.<br>
<sub>Calculation</sub>

**07 · [A 7% Dividend Yield Can Mean Two Very Different Things](how-to-read-a-dividend-yield.md)**<br>
*Is a high dividend safe?* Two companies with the same yield and similar payout ratios can differ entirely in cash.<br>
<sub>Framework with invented companies</sub>

**08 · [How to Analyse a Singapore REIT](how-to-analyse-a-singapore-reit.md)**<br>
*What do higher rates do to a property trust?* In our invented example, refinancing at 4.5% instead of 3% cuts the distribution by 16% with every tenant in place.<br>
<sub>Framework with an invented trust</sub>

**09 · [When Good Earnings Meet a Falling Stock Price](good-earnings-falling-stock-price.md)**<br>
*Are improving companies with weak shares a bargain?* Not in our test of large US companies. They trailed by 2.7 points a year, and by 0.8 against companies with a similar past price change. Neither gap is statistically established.<br>
<sub>Historical simulation</sub>

**10 · [When Cash Pays More Than Bonds](when-cash-pays-more-than-bonds.md)**<br>
*Is a 5% deposit better than a 4% bond?* It depends on when you need the money. Over one year, a fall of 0.27 of a point in the bond's yield is enough to make them equal.<br>
<sub>Worked example, with one check on US yields</sub>

**11 · [Can Currency Models Beat a No-Change Forecast?](currency-forecasts-versus-no-change.md)**<br>
*Can a model say where a currency will be?* None of six models improved reliably on forecasting no change. Five of them looked good against an easier rival.<br>
<sub>Historical simulation</sub>

**12 · [The Hidden Bias in Measuring Business Quality](missing-loss-years-in-business-quality.md)**<br>
*What is missing from an average return on capital?* Sometimes the loss years. In our invented company, leaving them out turns 6% into 18%.<br>
<sub>Synthetic demonstration, with a correction to our own study</sub>

**13 · [Is Waiting for a Better Entry Worth It?](waiting-for-a-better-entry.md)**<br>
*Should you bid below the market and wait?* Only with a reason to expect a dip. In a simulated market with no trend, the average price paid was the same for every bid.<br>
<sub>Synthetic demonstration with code to run</sub>

**14 · [Does Cheap Oil Have to Get Expensive Again?](oil-price-mean-reversion.md)**<br>
*Does a price below its average have to recover?* We found no evidence of it in 35 years of Brent crude beyond what chance produces. The test was weak, so that does not settle the matter.<br>
<sub>Empirical estimate and synthetic demonstration</sub>

**15 · [Why Low Inventories Do Not Guarantee Higher Prices](oil-inventories-and-future-prices.md)**<br>
*Does scarce oil mean a rising price?* Low stocks go with a high price today. They gave no reliable sign of what a futures position would earn over the next three months.<br>
<sub>Empirical estimate and synthetic demonstration</sub>

**16 · [Does the Bitcoin Halving Really Predict Returns?](bitcoin-halving-cycles.md)**<br>
*Can three cycles prove a calendar?* No. In invented histories with no cycle in them, a search through 175 calendars nearly always found one that had been right three times.<br>
<sub>Calculation and synthetic demonstration</sub>

*Published 26 December 2026. Each note states the date of any evidence it uses.*

## Code you can run

[Build the backtest illusion](backtest-survivorship-and-look-ahead-bias.md#you-can-build-the-illusion-in-thirty-lines) · [Check an AI answer against its source](how-to-verify-ai-financial-research.md#run-the-check-yourself) · [Work out how much history you need](how-much-backtest-history-is-enough.md#try-your-own-numbers) · [Test the cost of waiting for a dip](waiting-for-a-better-entry.md#check-your-own-rule)

## How this fits with the rest of Pantheon

- **[Investment Research Methodology](../methodology/README.md)** is the public account of how Pantheon's research works. These notes each take up one question.
- **[pantheon-research.com](https://pantheon-research.com/)** is the platform, with current research on markets and companies.
- **[Pantheon Research Lab](https://github.com/0xjacobzhao-byte/pantheon-research-lab)** is open-source software for checking claims against sources. It includes a free [verification Skill](https://github.com/0xjacobzhao-byte/pantheon-research-lab/blob/main/skills/financial-claim-verification/SKILL.md), an instruction file that gives an AI assistant a similar routine.

## Corrections

If a number looks wrong, please [open an issue](https://github.com/0xjacobzhao-byte/pantheon-research-overview/issues) naming the note and the passage. Material corrections will be dated in the note itself.

## Important information

These notes are for research and education. They are not investment advice, an offer or a recommendation, and they take no account of anyone's circumstances. Historical simulations are not the results of real accounts, and past results do not indicate future ones. Examples labelled synthetic or invented describe no real company, trust or AI provider.

Pantheon's main empirical results were rebuilt with separate code by a second reader within the programme, in most cases an AI system. Each note was reviewed internally before publication, by AI systems working independently of the drafting. None has been externally peer reviewed or audited.

Pantheon Research and its founder may hold positions in the markets and instruments discussed. Sources and rules were checked on the dates shown and may have changed.

© 2026 Pantheon Research. All rights reserved. The notes and figures are proprietary publications that anyone may read, link to and quote briefly with attribution. They are not open-source, and no right to redistribute text, figures or data is granted. The Apache-2.0 licence of Pantheon Research Lab does not apply to them. Names of companies, exchanges, institutions and products belong to their owners, and their use implies no endorsement. Third-party data remain subject to their own rights, and rights already granted by those licences or by law are unaffected.
