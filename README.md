# FundLayer: Open RFP Hub

> Open, neutral aggregation layer for funding opportunities across the Ethereum ecosystem and broader web3 space.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Standard: JSON Schema 2020-12](https://img.shields.io/badge/Schema-JSON%20Schema%202020--12-orange.svg)](packages/schema/rfp-object.schema.json)

## What is this?

FundLayer is **infrastructure for funding discovery**, not another grants directory. It provides:

- 📐 A **versioned standard RFP object** (JSON Schema + TypeScript types + validators)
- 🔌 A **public, unauthenticated REST API** with search, filtering, and pagination
- 📦 **Documented dataset exports** (JSON/CSV snapshots with manifests)
- 🏛️ **Transparent governance** for community submissions, verified publishers, and data quality
- 🖥️ A **minimal reference frontend** for discovery (always links back to the original source)

The hub **never replaces the source**. It always links users back to the original program to apply.

## Repository layout

```
├── apps/
│   ├── api/          # Public REST API + admin endpoints (NestJS)
│   ├── web/          # Reference frontend (Next.js)
│   └── worker/       # Ingestion, normalization, snapshots
├── packages/
│   └── schema/       # Canonical RFP object schema and validators
│       ├── rfp-object.schema.json
│       └── examples/
├── docs/
│   ├── architecture.md
│   ├── governance.md
│   └── publisher-onboarding.md
├── openapi.yaml
├── roadmap.md
└── CONTRIBUTING.md
```

## Stack

| Component | Technology |
|-----------|-----------|
| Monorepo | pnpm workspaces + Turborepo |
| Backend/API | NestJS (TypeScript) |
| Database | PostgreSQL + Prisma |
| Validation | JSON Schema (2020-12) + Ajv |
| Frontend | Next.js |
| Infra | Docker + managed Postgres + object storage |

## Quick start

```bash
# Clone the repo
git clone https://github.com/[username]/fundlayer.git
cd fundlayer

# Validate the schema
npx ajv validate -s packages/schema/rfp-object.schema.json -d packages/schema/examples/ef-rfp-hub.json
```

## API overview

See [openapi.yaml](openapi.yaml) for the full specification.

| Method | Path | Description |
|--------|------|-------------|
| GET | /rfps | List opportunities (paginated, filterable) |
| GET | /rfps/:id | Get single opportunity with provenance |
| POST | /submissions | Submit an opportunity for review |
| GET | /snapshots/latest | Latest dataset snapshot metadata |

## Status

🔨 **Proposal stage** — This repository was created for the [EF ESP RFP Hub](https://esp.ethereum.foundation/applicants/rfp/rfp_hub) submission. Active development begins upon grant approval.

## License

MIT — See [LICENSE](LICENSE) for details. Dataset outputs are published under CC0.
