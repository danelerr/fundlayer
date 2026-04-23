# Roadmap

## Phase 1: Foundation (Weeks 1–3)
- [x] Schema v0.1 (JSON Schema + examples + validators)
- [x] Repository structure
- [x] Architecture and governance documentation
- [ ] CI setup
- [ ] Prisma data model and migrations
- [ ] Database schema with provenance support

## Phase 2: Core API (Weeks 4–7)
- [ ] Public REST API (GET /rfps, GET /rfps/:id, filters, pagination)
- [ ] Submission endpoint (POST /submissions)
- [ ] EF/ESP source connector (first ingestion)
- [ ] Worker: polling, normalization, schema validation
- [ ] Export jobs: JSON/CSV snapshots with manifests
- [ ] OpenAPI documentation auto-generation

## Phase 3: Governance & Data Quality (Weeks 8–10)
- [ ] Review/moderation queue (approve, reject, merge, request correction)
- [ ] Verified publisher lifecycle (apply, verify, publish, claim, revoke)
- [ ] Deduplication pipeline (URL, title similarity, deadline proximity)
- [ ] Stale detection rules
- [ ] Admin dashboard for reviewers

## Phase 4: Frontend & Docs (Weeks 11–13)
- [ ] Reference frontend: search, filters, detail, source links
- [ ] Community submission form
- [ ] Publisher onboarding documentation
- [ ] Integrator quickstart guide
- [ ] API client sample (TypeScript)

## Phase 5: Pilot & Launch (Weeks 14–16)
- [ ] Onboard ≥2 external sources with continuous sync
- [ ] Pilot hardening and performance testing
- [ ] Metrics dashboard (API uptime, entry count, review times)
- [ ] Public launch announcement
- [ ] Handoff report and post-pilot maintenance plan
