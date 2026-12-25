# Research architecture & data contracts

[Overview](../README.md) · [Research frameworks and validation](research-methodology.md) · [Live platform](https://pantheon-research.com/)

Pantheon is a governed, multi-asset investment research system. This document explains the public technical design: the boundary between financial evidence, research computation, AI interpretation, publication and external consumption. It describes implemented design patterns without exposing proprietary code, model parameters, deployment credentials or licensed data.

## Research system

<a href="../assets/architecture.webp"><img src="../assets/architecture.webp" alt="Pantheon research production and validation architecture" width="100%" /></a>

The research engines share evidence and publication principles while retaining asset-specific methods. A macro regime assessment, equity valuation and Bitcoin cycle assessment are different research problems; they should not be forced into a single universal model.

```mermaid
flowchart TD
    A["Market and official evidence"] --> B["Governed data and snapshots"]
    B --> C["Domain research engines"]
    B --> D["Evidence-grounded AI"]
    C --> E["Deterministic publication policy"]
    D --> E
    E --> F["Published research"]
    F --> G["Dashboards"]
    F --> H["Authorized integrations"]
    F --> I["Research delivery"]
```

This is a conceptual view of the research flow, not a live infrastructure map. Scientific validation evaluates research hypotheses separately; it does not confer trading authority.

## Governed data and evidence

The system ingests observations from market data, issuer disclosures, official economic releases and other admitted evidence sources. Normalization establishes coherent instrument identity, field meaning and reporting dates. Provider availability, data rights and freshness can differ across assets.

A reported value is not equivalent to reliable evidence. A source may be delayed, the corresponding observation may belong to an earlier period, or the field may not apply to the asset at all.

| Data concern | Research behavior |
| --- | --- |
| Source provenance | Retain source references where available and permitted. |
| Observation vintage | Distinguish the underlying data date from the research generation date. |
| Missing evidence | Identify absent, insufficient, stale and structurally inapplicable inputs rather than treating them as zeros. |
| Coverage & confidence | Describe the quality of available inputs without implying uniform coverage across instruments. |
| Research lifecycle | Preserve durable research snapshots and versioned methods so a subsequent assessment can be compared with earlier observations. |
| Data rights | Distribute only research and source references admitted for the relevant consumer. |

### Illustrative research metadata

The cross-asset data contract includes common concepts such as the engine and schema version, generation time, observation time, coverage, confidence, source provenance and missing or stale fields. Adoption and completeness of these metadata vary by producer.

The following is an illustrative fragment showing why a consumer needs context as well as a research value. It is not an API response, a real instrument assessment or an integration schema.

```json
{
  "meta": {
    "dataAsOf": null,
    "coverage": null,
    "confidence": "LOW",
    "sourceProvenance": [],
    "missingFields": ["required_financial_evidence"]
  }
}
```

When a required input is missing, the consumer should be able to see that uncertainty instead of receiving a fabricated financial observation.

## Research engines and decision authority

Domain computation and product presentation play separate roles.

| Research component | Role |
| --- | --- |
| Macro | Growth and inflation regimes, liquidity, credit stress and risk context |
| Equity | Business quality, business-model-aware valuation, technical timing and narrative discovery |
| FICC | Rates and credit, currency and commodity research, economic states and scenario assessment |
| Digital assets | Bitcoin cycle and risk, Ethereum investment framework, market structure and on-chain research |
| Strategy research | Historical and prospective testing of specific investment hypotheses |

Deterministic research frameworks apply explicit, versioned rules to eligible inputs. For example, Ticker Research V2 can combine a qualified fundamental assessment with qualified AI at-price and Guru Council assessments under a canonical equity decision policy. Evidence eligibility matters; a missing component is not silently assigned a neutral value or shifted into another component's weight.

A rating, valuation and timing assessment are distinct outputs. AI can contribute structured research evidence to the rating policy without independently setting the final canonical rating, fair value or timing state.

## Evidence-grounded AI & research lifecycle

Language models support qualitative analysis such as competitive dynamics, changes in expectations, potential catalysts, contradictory evidence and risks that need further investigation. The research process includes structured outputs, source binding, qualification and publication controls, with model comparison where available.

Research generation is separated from product reads:

- Domain computation and eligible AI research can be refreshed by scheduled or event-driven work.
- Research results are persisted, with lifecycle and evidence-quality information.
- Ticker Profile V2 reorganizes already-persisted research and scan observations into a research cockpit; it does not fetch new provider or model data for that projection.
- Consumers read the appropriate qualified or published research view and see missingness rather than silently generating substitutes.

This enables historical comparison and consistent distribution without requiring a new model call for every dashboard view. It also keeps model choice, research policy and cost-aware scheduling distinct.

## Product and delivery boundaries

| Consumer | Research access |
| --- | --- |
| Public terminal | Market and ticker research published for public consumption |
| Research monitoring & delivery | Watchlists, briefs and alerts subject to feature, plan and channel availability |
| Portfolio research | Restricted portfolio context, exposure, risk and allocation research |
| Research assistant | Tool-assisted Q&A and investigation subject to account and runtime authority |
| External AI clients | Authorized, admitted, read-only research projections |

The existence of an internal capability does not establish external entitlement, general availability or investment performance. Private portfolio context is subject to its own access boundary.

## Developer integration

Pantheon implements Remote MCP through the existing research backend. Delegated authorization gives compatible external clients access to four admitted research tools. It is a controlled research interface, not a replacement for the complete platform or a market-data redistribution service.

| Tool | Semantics |
| --- | --- |
| `pantheon_get_latest_module_state` | Latest permitted module research projection |
| `pantheon_get_ticker_profile` | Normalized listing identity and dated canonical research for supported markets |
| `pantheon_get_changes_since` | Comparison of the two latest persisted research projections; the supplied time is a hint, not an arbitrary historical baseline |
| `pantheon_get_data_confidence` | Research freshness, confidence and evidence gaps without the full research payload |

Responses retain dated evidence and source references where permitted; missing coverage or unadmitted projections return explicit unavailability. Raw provider data, private operational evidence, trading actions and account mutations are not exposed by these tools.

Start with the [Connect AI page](https://pantheon-research.com/connect/mcp) for current connection options and authorization. Client availability depends on supported integrations and research release scope.

## Engineering foundations

The main product uses a React/TypeScript/Vite frontend, a Python/FastAPI backend and PostgreSQL persistence. Vercel and Railway support the primary deployment path. Research API serving, scheduled processing and equity research work are separated by runtime responsibility. MCP extends the same research core rather than creating a second decision system.

For the investment methods and evidence behind research conclusions, continue to [Research frameworks & validation](research-methodology.md) or the complete [Investment Research Methodology](methodology/README.md).

---

[Back to overview](../README.md) · [Live platform](https://pantheon-research.com/)

Research only, not personalized investment advice. This document describes public architecture, not proprietary implementation details or a guarantee of data quality, predictive performance or institutional availability.
