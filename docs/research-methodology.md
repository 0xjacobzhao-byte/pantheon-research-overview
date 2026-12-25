# Research frameworks & validation

[Overview](../README.md) · [Full methodology](methodology/README.md) · [Architecture](architecture.md) · [Live platform](https://pantheon-research.com/)

> **This page is an introduction.** The complete public account is [Investment Research Methodology, Volume I, Version 1](methodology/README.md) (December 2026, evidence to 24 December 2026), also available [online](https://pantheon-research.com/methodology) and as a [37-page PDF](https://pantheon-research.com/methodology/Pantheon_Research_Methodology_Whitepaper_v1_public.pdf). Where this page is less detailed, the publication is the fuller statement of the method.
>
> Chapters: [Evidence](methodology/01-research-philosophy-and-evidence.md) · [Macro](methodology/02-global-macro.md) · [Equity](methodology/03-equity-research.md) · [AI and Guru Council](methodology/04-ai-and-investment-judgement.md) · [FICC](methodology/05-ficc-and-commodities.md) · [Digital assets](methodology/06-digital-assets.md) · [Cross-asset and portfolio](methodology/07-cross-asset-and-portfolio.md) · [Validation](methodology/08-scientific-validation.md) · [Research Agent and delivery](methodology/09-research-agent-and-delivery.md) · [Lessons](methodology/10-research-lessons.md) · [References](methodology/references.md)

Pantheon uses one governed research core with distinct investment frameworks for global macro, equities, FICC and digital assets. The aim is a defensible research view: state the question, organize the relevant evidence, apply appropriate methods, explain uncertainty and preserve the distinction between research and an investment decision.

<a href="../assets/research-framework.webp"><img src="../assets/research-framework.webp" alt="Investment research lenses and domain framework illustration" width="100%" /></a>

## Global macro — read the economic regime

Growth and inflation describe the economic regime. Liquidity, interest rates, credit conditions and market-risk observations provide additional context.

| Regime | Growth backdrop | Inflation backdrop |
| --- | --- | --- |
| Reflation | Stronger | Lower |
| Overheat | Stronger | Higher |
| Stagflation | Weaker | Higher |
| Deflation | Weaker | Lower |

The table is a conceptual regime framework, not a complete classifier or a claim about current economic conditions. Multiple observations, data vintages and uncertainty matter.

The resulting macro view provides context for capital-market research across assets rather than a universal allocation rule. [Explore Macro](https://pantheon-research.com/macro).

## Equity — quality, valuation, timing and research

Pantheon organizes equity research around two complementary paths.

- **Fundamental research:** business quality, sector-aware fair value and market timing. The goal is to understand whether the evidence supports a potentially attractive valuation and what risks qualify that assessment.
- **Narrative research:** emerging themes, changing expectations, company narratives and market trend confirmation. Narrative-driven research has a different evidential basis from fundamental valuation.

### A ticker research walkthrough

An analyst starts with a listing and its available financial and market observations. Instead of applying identical multiples to every company, the research framework uses the instrument's market, business model and available evidence to determine which lenses are relevant.

| Investment lens | Research considerations |
| --- | --- |
| Company quality | Earnings, cash generation, balance sheet, business economics and material risks |
| Fair value | Valuation methods appropriate to the sector, estimates of value and uncertainty |
| Timing | Trend, pullback, technical structure and the distinction between valuation and entry timing |
| AI Research | Qualitative risks, expectations, catalysts, evidence contradictions and interpretation |
| Guru Council | Cross-checks from several explicit investment philosophies |

Consider a bank and an S-REIT. A bank's capital position and profitability matter to its valuation framework; an S-REIT requires attention to distribution, property economics and financing. For a growth-oriented software company, recurring-revenue economics, profitability, cash-flow potential and expectations may matter more. A missing or inappropriate metric is not evidence of a poor business, nor should it be replaced with zero.

Guru Council offers multiple rule-based lenses: deep value, quality compounders, growth at a reasonable price and intrinsic value. These are research perspectives, not simulations of real investors' personal recommendations.

In eligible fundamental assessments, the canonical rating policy combines fundamental, qualified AI at-price and qualified Guru inputs. Qualification, confidence and missing-evidence handling belong to the method. The timing and valuation frameworks retain their own authority. The system never turns a language model's unconstrained opinion into a canonical rating or trade.

Relevant published outputs can include a rating, fair-value range, timing state, AI perspectives and dated evidence, where the data and method support them.

Explore [US Equity](https://pantheon-research.com/stock), [Hong Kong](https://pantheon-research.com/hk-stock), [Mainland China](https://pantheon-research.com/cn-stock) and [Singapore & REITs](https://pantheon-research.com/sg-stock).

## FICC — rates, credit, FX and commodities

FICC research requires distinct asset-class evidence rather than repurposing an equity valuation model.

| Domain | Research questions |
| --- | --- |
| Fixed income & credit | What do rates, yield curves, credit spreads and economic conditions imply about risk? |
| Foreign exchange | How do relative growth, rates, policy and currency-market conditions interact? |
| Commodities | What do supply, demand, inventories, trade flows and financial-market context imply for economic states and scenarios? |

The FICC research framework distinguishes economic-state observations and conditional scenarios from predictions or execution instructions. For example, gold research can examine monetary conditions and real-yield sensitivity, while energy research can incorporate supply-demand balances and institutionally published forecasts. Evidence rights and data coverage limit which research can be published.

[Rates & Credit](https://pantheon-research.com/fi) · [FX](https://pantheon-research.com/forex) · [Commodities](https://pantheon-research.com/commodity).

## Digital assets — cycle, structure and valuation

Digital assets require both market evidence and asset-specific economic research.

| Framework | Primary focus |
| --- | --- |
| Bitcoin | Long-term cycle and relative valuation context, market direction and risk |
| Ethereum | Investment framework incorporating security, monetary economics, fee activity and network evidence |
| Crypto market structure | Trends, breadth, relative strength and positioning |
| DeFi | Protocol and yield research, evidence quality and risks |

A cycle assessment is not the same as a short-term directional signal. Network economics are not interchangeable with a company's financial statements. On-chain data, exchange observations and financial inputs need their own source and freshness context.

[Bitcoin](https://pantheon-research.com/bitcoin) · [Ethereum](https://pantheon-research.com/eth) · [Crypto](https://pantheon-research.com/crypto) · [DeFi](https://pantheon-research.com/defi).

## Scientific validation

The platform separates the engineering of research from the empirical evaluation of investment hypotheses. A deployed model is not proof of predictive ability.

```mermaid
flowchart TD
    A["Defined research hypothesis"] --> B["Historical backtesting"]
    B --> C["Walk-forward and holdout"]
    C --> D["Freeze method and protocol"]
    D --> E["Prospective observations"]
    E --> F["Supported"]
    E --> G["Rejected"]
    E --> H["Insufficient evidence"]
```

The sequence describes a scientific research approach. Actual research maturity depends on the protocol, available inputs and the quantity and quality of observations.

| Stage | What it establishes | What it does not establish |
| --- | --- | --- |
| Historical evaluation | Behavior over an identified historical sample under stated assumptions | Live performance |
| Walk-forward evaluation | Sensitivity to time-ordered, out-of-sample tests | Future persistence |
| Method and protocol freeze | A specified version and hypothesis for subsequent tests | Predictive effectiveness |
| Prospective validation | Outcomes captured after the research assessment | Proof of alpha without sufficient statistical evidence |

### Evidence and reproducibility

Where applicable, research protocols account for point-in-time data, data vintage, benchmark choice, sample size, costs, drawdown, survivorship bias, overlapping observations and model version. Reconstructed historical series, live-forward observations and simulated or actual execution records are different evidence classes and should not be conflated.

The internal Strategy Lab keeps a read-only view of registered research families and recorded evidence, preserving rejected and inconclusive findings as well as supported ones. Access is restricted; this is not a public performance leaderboard. The [Research Record](https://pantheon-research.com/research-record) is the public entry point to released records and their stated limitations.

Research findings must remain bounded by their protocol. An interesting result in one market or sample is not proof that a different asset, investment horizon or portfolio will behave similarly.

## From research to portfolio context

Cross-asset research can provide inputs for portfolio exposure, risk and allocation investigation. The Portfolio Intelligence and Lens capabilities are restricted research workflows, not a generally available personalized advisory service. Institutional adaptation and delivery arrangements are scoped with partners.

A research output is distinct from a portfolio decision, an order and a verified execution outcome. Live autonomous execution is not enabled.

---

[Back to overview](../README.md) · [Full methodology, Volume I](methodology/README.md) · [Research Record methodology](https://pantheon-research.com/research-record/methodology)

Research only, not personalized investment advice. Individual research conclusions have different evidence maturity and limitations. No validated alpha, guaranteed returns or universal asset coverage are claimed.
