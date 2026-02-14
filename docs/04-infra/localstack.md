# Local Development Architecture

RealEstateIQ is developed locally using:

- Terraform
- LocalStack Ultimate
- pnpm (JS/TS services)
- uv (Python services)

## Local Components

- Elasticsearch (NAR knowledge base)
- Lambda
- DynamoDB
- API Gateway
- S3

MCP server connects to TruPryce API for live MLS data.

## Deployment Modes

LocalStack:
- Local Elasticsearch indices
- Stub MCP responses for offline dev

AWS Sandbox:
- Managed Elasticsearch
- Live MCP/TruPryce integration
- Final demo deployment
