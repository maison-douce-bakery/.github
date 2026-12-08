# maison douce bakery: data platform

A small data platform on AWS for a fictional bakery: daily business reports and an AI assistant that answers the owner's questions with charts.
It is a learning project in DevOps and platform engineering, built to enterprise practice at small scale.

## Architecture

```mermaid
flowchart LR
  api[Open-Meteo API] --> lambda[Lambda + dlt] --> s3[(S3 raw)]
  sim[commerce-api<br/>sales simulator] --> bakery
  s3 -->|load| raw
  subgraph rds[RDS PostgreSQL]
    bakery[(bakery)]
    raw[(raw)]
    marts[(marts)]
    bakery -->|dbt| marts
    raw -->|dbt| marts
  end
  dagu[Dagu] -.->|runs| lambda
  dagu -.->|runs| s3
  marts --> cube[Cube]
  bakery --> cube
  subgraph apps[AI and data apps on ECS Fargate]
    cube --> cubemcp[cube-mcp]
    dbhub[DBHub<br/>fixed reports]
    marmot[Marmot catalog]
    agent[AI agent<br/>LangGraph]
    ui[Chat UI]
    ui --> agent
    agent -->|MCP| dbhub
    agent -->|MCP| cubemcp
    agent -->|MCP| marmot
  end
  marts --> dbhub
  user((Owner)) -->|ALB + Cognito| ui
```

- **Ingestion.** Every day at 05:00 ICT, Dagu invokes a Lambda that writes weather data to S3, then loads it into `raw` with dlt.
- **Transformation.** dbt builds `staging`, `intermediate`, `marts` and `snapshots` from `bakery` and `raw`, with data tests.
- **Catalog.** Marmot holds table metadata, business definitions and lineage (OpenLineage).
- **Assistant.** The agent (OpenAI) uses fixed DBHub reports first, then the Cube semantic layer, with Marmot for context. Database access is read-only.

## Platform

- Terraform for AWS and GitHub, one state per stack; CI plans on pull requests and applies on `main`.
- ECS Fargate (ARM64), RDS, ALB, no NAT Gateway; images pinned by digest.
- Permission boundary for CI identities, CloudTrail, secrets in SSM Parameter Store.
- The chat, Dagu and Marmot are public behind a login; everything else is reached through SSM port forwarding.

## Repositories

| Repository | Content |
|---|---|
| [platform-aws-foundation](https://github.com/maison-douce-bakery/platform-aws-foundation) | State, guardrails, CI identities, audit, registry, DNS |
| [platform-github](https://github.com/maison-douce-bakery/platform-github) | Organization, repositories and rulesets as code |
| [platform-terraform-modules](https://github.com/maison-douce-bakery/platform-terraform-modules) | Versioned Terraform modules |
| [platform-infra-live](https://github.com/maison-douce-bakery/platform-infra-live) | Running infrastructure |
| [platform-deployments](https://github.com/maison-douce-bakery/platform-deployments) | GitOps for in-house apps |
| [platform-ci-workflows](https://github.com/maison-douce-bakery/platform-ci-workflows) | Reusable GitHub Actions workflows |
| [data-orchestration](https://github.com/maison-douce-bakery/data-orchestration) | Dagu DAGs and the dbt runtime image |
| [data-ingestion](https://github.com/maison-douce-bakery/data-ingestion) | Weather pipeline |
| [data-transform](https://github.com/maison-douce-bakery/data-transform) | dbt warehouse |
| [data-catalog](https://github.com/maison-douce-bakery/data-catalog) | Marmot image and metadata |
| [data-semantic](https://github.com/maison-douce-bakery/data-semantic) | Cube semantic model |
| [data-mcp](https://github.com/maison-douce-bakery/data-mcp) | MCP servers: Cube and DBHub |
| [data-assistant](https://github.com/maison-douce-bakery/data-assistant) | AI agent and chat UI |
| [commerce-api](https://github.com/maison-douce-bakery/commerce-api) | Sales simulator |
