# Recommendation Rationale Model

Each agent response contains a structured rationale.

Purpose:
Make real estate recommendations explainable and data-backed.

## Structure

- query_intent
- timestamp
- knowledge_sources:
  - source_document
  - relevant_section
  - confidence
- market_data_points:
  - metric_name
  - value
  - context
- recommendation
- confidence
- supporting_evidence

## Design Principle

Every recommendation must be traceable to specific knowledge sources and market data.

The LLM synthesizes but does not fabricate the underlying reasoning.
