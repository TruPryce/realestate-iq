# RealEstateIQ — Hydration Context

## System Identity

RealEstateIQ is a multi-step AI agent that combines NAR professional knowledge (designations, certifications, pricing methodology, compliance guidelines) indexed in Elasticsearch with live MLS market data served through a Model Context Protocol (MCP) server.

It reasons through complex real estate queries by deciding at each step whether to search the knowledge base, query market analytics, or combine both — bridging the gap between professional development and live market intelligence.

The project is optimized for:

- Elastic Agent Builder with Search, ES|QL, and Elastic Workflows
- Elasticsearch for NAR knowledge indexing and semantic retrieval
- MCP server integration with TruPryce real estate data platform
- pnpm workspaces (TypeScript services)
- uv-managed Python services
- Data-backed recommendations with explainable reasoning

---

# Core Objective

Deliver a polished, demo-ready real estate AI agent for the Elastic Agent Builder competition that demonstrates:

1. Semantic retrieval across NAR knowledge documents
2. Live MLS market data integration via MCP
3. Multi-step agent reasoning with tool selection
4. Reflection pattern for response completeness
5. Component-level evaluations for quality and latency

This is NOT a generic chatbot.  
This is a real estate intelligence system combining professional knowledge with live market data.

---

# Architectural Philosophy

- Agent-first with multi-step reasoning
- Explainability over black-box AI (trace every recommendation to source data)
- Knowledge retrieval + live data combined per query
- ES|QL for structured market queries and aggregations
- Elastic Workflows for multi-step orchestration
- Local-first development
- Clean separation of infra / domain / services
- Minimal over-engineering beyond MVP

---

# Tool Model

The agent uses three tool types within Elastic Agent Builder:

## 1. Search Tool
- Semantic retrieval across NAR knowledge documents
- Certifications, designations, pricing methodology, compliance
- Returns relevant passages with confidence scores

## 2. ES|QL Tool
- Structured market queries and aggregations
- Comps, price bands, inventory trends, days-on-market
- Requires well-structured Elasticsearch indices

## 3. Elastic Workflows Tool
- Multi-step orchestration
- Chain: fetch credentials → analyze market → synthesize recommendation
- Coordinates between knowledge retrieval and live data

## MCP Server (TruPryce)
- Live MLS listings, analytics, demographics, valuations
- Property details, skip tracing, phone verification
- Connected via Model Context Protocol

---

# Deployment Modes

## Local Mode (Primary Development Loop)

- Terraform
- LocalStack Ultimate
- Local Elasticsearch indices
- Lambda
- DynamoDB
- API Gateway
- Stub MCP responses

## AWS Sandbox Mode (Demo Phase)

- Managed Elasticsearch
- Live MCP/TruPryce integration
- Lambda
- DynamoDB
- API Gateway

Sandbox account must be fully tear-downable.

---

# Data Model

## NAR Knowledge Schema (Elasticsearch)

Each knowledge document contains:

- designation_code (e.g., PSA, CRS, ABR, MRP)
- designation_name
- category
- description
- requirements
- methodology
- compliance_notes

## MLS Market Data (via MCP)

- listing_id, address, zip_code
- price, status, days_on_market
- property_type, demographics
- valuation estimates, price_history

---

# Recommendation Rationale

Every response includes:

- query_intent
- knowledge_sources (documents, sections, confidence)
- market_data_points (metrics, values, context)
- recommendation
- confidence
- supporting_evidence

Rationale must be traceable to specific knowledge sources and market data.

---

# Repo Structure Principles

- /infra → Terraform modules + envs (localstack / aws-sandbox)
- /services → NestJS services
- /python/services → Python agents
- /packages → shared TypeScript packages
- /python/packages → shared Python domain logic
- /docs → authoritative architecture + article content
- /.claude → instructions + hydration
- /.kiro → workflow + scaffolding prompts

---

# Toolchain Policy

- JS tooling → pnpm
- Python tooling → uv
- No pipx
- Pre-commit enforced locally
- Biome for JS/TS formatting + lint
- Ruff for Python lint + format
- Detect-secrets + gitleaks for secrets protection

---

# Demo Narrative (Locked)

1. Ask: "What certifications should I pursue given my local market?"
2. Agent analyzes local inventory, price bands, and demographics
3. Agent maps market conditions to relevant NAR credentials
4. Agent returns data-backed rationale with confidence
5. Ask: "Help me prepare a pricing analysis for 75071 using PSA methodology"
6. Agent pulls PSA best practices + live comps and trends
7. Ask: "Show me military relocation opportunities near DFW"
8. Agent combines MRP knowledge with active listings and demographics

---

# Non-Goals (MVP Scope Guardrails)

- ML model training pipelines
- Multi-tenant SaaS
- Enterprise auth integrations
- Long-term analytics warehouse
- Complex event sourcing patterns

Focus: clean, impressive, knowledge + market data agent demo.

---

# Operating Instruction for Claude

When generating code:

- Preserve tool selection reasoning logic
- Do not bypass knowledge retrieval for direct LLM answers
- Keep Terraform modules minimal
- Respect localstack vs aws-sandbox separation
- Keep services small and focused
- Avoid over-abstracting prematurely
- Optimize for demo clarity
- Ensure recommendations trace to source data

This file exists to allow rapid hydration of system intent and architectural constraints.
