# System Context

RealEstateIQ operates as a multi-step AI agent connecting professional knowledge with live market data.

User Query → Agent Reasoning → Tool Selection → Knowledge + Market Data → Synthesized Response

## High-Level Flow

1. User submits a real estate query.
2. Agent analyzes intent and plans tool usage.
3. Agent selects tools: Search (NAR knowledge), ES|QL (structured queries), or MCP (live MLS data).
4. If multi-step reasoning is needed:
   - Elastic Workflow orchestrates sequential tool calls.
   - Agent combines knowledge base results with live market data.
5. Reflection pattern evaluates response completeness.
6. Agent returns data-backed recommendation with rationale.

---

## Data Sources

### NAR Knowledge Base (Elasticsearch)
- Designations and certifications
- Pricing methodology (PSA, CRS, ABR, etc.)
- Compliance guidelines
- Professional development pathways

### Live MLS Data (MCP / TruPryce)
- Active listings and property details
- Market analytics and price history
- Demographics and Census data
- Valuations and comparables
- Inventory trends and days-on-market

---

## Core Design Goal

Make real estate intelligence:

- Data-backed and explainable
- Contextually aware of professional knowledge
- Connected to live market conditions
- Demonstrable within a single interaction
