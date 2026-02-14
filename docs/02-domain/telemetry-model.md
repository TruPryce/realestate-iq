# Data Model

RealEstateIQ works with two primary data domains.

## NAR Knowledge Schema (Elasticsearch)

- designation_code (string, e.g., "PSA", "CRS", "ABR", "MRP")
- designation_name (string)
- category (string: pricing, residential, commercial, military, etc.)
- description (text)
- requirements (text)
- methodology (text, for pricing-related designations)
- compliance_notes (text)

---

## MLS Market Data (via MCP / TruPryce)

- listing_id (string)
- address / zip_code
- price (float)
- status (active, pending, sold)
- days_on_market (int)
- property_type (string)
- demographics (Census ACS data)
- valuation estimates
- price_history

---

## Design Principle

Data retrieval must be:

- Traceable to source (Elasticsearch index or MCP tool call)
- Structured for agent reasoning
- Cacheable for latency optimization
