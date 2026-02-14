# RealEstateIQ — Project Brief

## What We Are Building

RealEstateIQ is a multi-step AI agent that combines NAR professional knowledge (designations, certifications, pricing methodology, compliance guidelines) indexed in Elasticsearch with live MLS market data served through a Model Context Protocol (MCP) server.

The agent reasons through complex real estate queries by deciding at each step whether to search the knowledge base, query market analytics, or combine both — bridging the gap between professional development and live market intelligence.

---

## Problem Statement

Real estate professionals juggle fragmented information daily:

- Market data lives in MLS systems
- Professional development guidance sits on NAR's website
- Demographic insights require Census lookups
- Pricing methodology comes from certification training

There is no single tool that connects professional knowledge with live market intelligence. RealEstateIQ bridges that gap.

---

## Core Capabilities (MVP)

1. Semantic search across NAR knowledge documents (designations, certifications, compliance)
2. Live MLS market data queries (listings, analytics, demographics, valuations) via MCP
3. Multi-step agent reasoning with tool selection (Search, ES|QL, Elastic Workflows)
4. Reflection pattern for response completeness evaluation
5. Component-level evaluations for retrieval quality, tool selection accuracy, and latency
6. Data-backed recommendations combining knowledge and market context

---

## Architectural Principles

- Agent-first with multi-step reasoning
- Explainability over black-box AI
- Knowledge retrieval + live data combined per query
- ES|QL for structured market queries and aggregations
- Elastic Workflows for multi-step orchestration
- Local-first development with AWS deployment for demo

---

## Tool Model

The agent uses three tool types:

1. **Search**
   - Semantic retrieval across NAR knowledge documents
   - Certifications, designations, pricing methodology, compliance

2. **ES|QL**
   - Structured market queries and aggregations
   - Comps, price bands, inventory trends, days-on-market

3. **Elastic Workflows**
   - Multi-step orchestration
   - Chain: fetch credentials → analyze market → synthesize recommendation

4. **MCP Server (TruPryce)**
   - Live MLS listings, analytics, demographics, valuations
   - Property details, skip tracing, phone verification

---

## Example Workflows

- "What certifications should I pursue given my local market?" — analyzes local inventory, price bands, and demographics, then maps conditions to relevant NAR credentials with data-backed rationale.
- "Help me prepare a pricing analysis for 75071 using PSA methodology" — pulls Pricing Strategy Advisor best practices from Elasticsearch, then fetches comps, trends, and days-on-market from live MLS data.
- "Show me military relocation opportunities near DFW" — combines MRP certification knowledge with active listings and demographic data near military installations.

---

## Non-Goals (MVP Boundaries)

- Full ML training pipelines
- Multi-tenant SaaS architecture
- Enterprise SSO integrations
- Long-term historical analytics warehouse

This repository focuses on delivering a polished, demo-ready real estate AI agent for the Elastic Agent Builder competition.
