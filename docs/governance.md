# Governance

## Principles
- **Open by default**: all policies, criteria, and decisions are public.
- **Non-discriminatory**: inclusion criteria are applied consistently to all sources.
- **Transparent**: moderation actions are logged and auditable.
- **Community-driven**: governance evolves through public proposals.

## Community submissions
- Anyone may submit a funding opportunity via the API or frontend.
- New submissions enter a `pending` state and are invisible to the public API.
- Reviewers evaluate submissions against inclusion criteria:
  - Is this a real, active funding opportunity?
  - Does it target the Ethereum ecosystem or broader web3 space?
  - Is the source URL valid and accessible?
  - Does it comply with the standard RFP object schema?
- Review outcomes: **approve**, **reject** (with reason), **merge** (with existing), **request correction**.
- Target review time: median < 72 hours.

## Verified publishers
- Approved organizations may publish and update their own entries directly.
- Verification is granted through documented review (see [publisher onboarding](publisher-onboarding.md)).
- Publisher scope is defined at verification (which programs they can publish for).
- Verified publishers may claim existing community-submitted entries.
- Verification may be revoked for abuse, repeated inaccuracies, or prolonged inactivity.

## Data quality
- Duplicates are flagged using canonical URL, title similarity, source identity, and deadline proximity.
- Conflicts are resolved through review logs and source-of-record priority rules.
- Stale entries are flagged after deadline expiry or source URL invalidation.
- Every entry carries provenance metadata (who, when, verification status).

## Standard evolution
- Schema changes follow a public RFC process via GitHub Discussions.
- Minor versions (0.x) add optional fields; backward-compatible.
- Major versions introduce breaking changes; require community discussion.
- All changes documented with migration notes and changelog.

## Non-discrimination and ranking
- Inclusion criteria are public and consistently applied.
- No pay-to-play placement or preferential ranking.
- Default listing: relevance and recency.
- Any future ranking, featuring, or recommendation policy must be documented and auditable.

## Dispute resolution
1. Any party may flag an entry or policy decision via GitHub Issue.
2. Maintainers review within 7 days.
3. Resolution is documented publicly.
4. Escalation path: community vote on contested governance decisions.

## Moderation
- Maintainers may remove entries that violate inclusion criteria.
- All removal actions are logged with reason.
- Repeated violations by a publisher may lead to verification revocation.
