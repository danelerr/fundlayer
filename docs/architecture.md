# Architecture

## Core principle
Schema-first, off-chain by default.

## Why off-chain
The RFP requirements—search, filtering, review, deduplication, provenance, exports, governance—are best served by a proven data architecture. On-chain storage would add latency, cost, and complexity without improving the core use case. Optional on-chain anchoring of snapshot hashes may be added post-pilot.

## System overview

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   Sources    │     │  Community   │     │  Verified    │
│  (APIs/feeds)│     │  Submissions │     │  Publishers  │
└──────┬───────┘     └──────┬───────┘     └──────┬───────┘
       │                    │                    │
       ▼                    ▼                    ▼
┌─────────────────────────────────────────────────────────┐
│                    Worker / Ingestion                    │
│  • Feed polling  • Normalization  • Schema validation   │
│  • Dedup check   • Stale detection                      │
└──────────────────────────┬──────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────┐
│                    PostgreSQL                            │
│  • Canonical records  • Provenance  • Moderation state  │
│  • Publishers         • Snapshots metadata              │
└──────────────────────────┬──────────────────────────────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
       ┌──────────┐ ┌──────────┐ ┌──────────┐
       │ REST API │ │ Frontend │ │ Exports  │
       │ (NestJS) │ │ (Next.js)│ │ (S3/JSON)│
       └──────────┘ └──────────┘ └──────────┘
```

## Components

### 1. `packages/schema`
- JSON Schema (draft 2020-12) as source of truth
- TypeScript types generated from schema
- Ajv validators
- Example payloads (valid and invalid)
- Changelog for schema versions

### 2. `apps/api` (NestJS)
- Public REST API (no auth for reads)
- Submission endpoint (write, rate-limited)
- Export/snapshot endpoints
- OpenAPI/Swagger auto-generated docs
- Admin endpoints (authenticated) for review/moderation

### 3. `apps/worker`
- Scheduled source polling (configurable per source)
- Feed/API/snapshot ingestion and normalization
- Dedup detection (canonical URL, title similarity, deadline proximity)
- Stale entry detection
- Snapshot generation (JSON + CSV + manifest)

### 4. `apps/web` (Next.js)
- Search and filter interface
- Opportunity detail pages with provenance
- Direct links to original source to apply
- Community submission form
- Responsive, accessible design

### 5. PostgreSQL
- Canonical opportunity records
- Provenance and change history
- Moderation state machine (pending → approved/rejected/merged)
- Publisher registry and scope
- Snapshot metadata and manifests

## Stack summary

| Layer | Technology |
|-------|-----------|
| Monorepo | pnpm workspaces + Turborepo |
| Backend | NestJS (TypeScript) |
| Database | PostgreSQL (managed) + Prisma ORM |
| Validation | JSON Schema + Ajv |
| Worker | NestJS scheduled jobs / Bull queues |
| Frontend | Next.js |
| Infra | Docker + managed Postgres + S3-compatible storage |
| Docs | Markdown + OpenAPI (auto-generated) |
