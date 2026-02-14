# Agent Architecture

RealEstateIQ follows a multi-step agent architecture with tool selection reasoning.

## Tool Types

### 1. Search Tool

Responsibility:
- Semantic retrieval across NAR knowledge documents
- Find relevant certifications, designations, and methodology
- Surface compliance guidelines and best practices

Output:
- Relevant knowledge passages with confidence scores

---

### 2. ES|QL Tool

Responsibility:
- Structured market queries and aggregations
- Compare zip codes, price bands, inventory trends
- Query days-on-market, comps, and market stats

Output:
- Structured market data results

---

### 3. Elastic Workflows Tool

Responsibility:
- Multi-step orchestration
- Chain: fetch credentials → analyze market → synthesize recommendation
- Coordinate between knowledge retrieval and live data

Output:
- Orchestrated multi-source responses

---

## MCP Integration (TruPryce)

Live market data served through MCP server:
- MLS listings and property details
- Market analytics and price history
- Demographics and Census data
- Valuations and comparables
- Property skip tracing and verification

---

## Reflection Pattern

The agent evaluates its own responses for:
- Completeness of answer
- Appropriate tool selection
- Data-backed reasoning
- Actionable recommendations
