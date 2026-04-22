# Publisher Onboarding Guide

## What is a verified publisher?

A verified publisher is an organization that has been approved to directly publish and update funding opportunities in the FundLayer hub without going through the community review queue.

## Benefits
- **Direct publishing**: create and update entries without review delay.
- **Claim existing entries**: take ownership of community-submitted entries for your opportunities.
- **Provenance badge**: your entries display `verified_publisher` status.
- **Priority sync**: your updates are reflected immediately.

## How to become a verified publisher

### 1. Apply
Open a GitHub Issue using the "Publisher Verification Request" template, or contact the maintainers directly. Include:
- Organization name and website
- Contact person and email
- List of programs/opportunities you want to publish
- Preferred sync method (API, feed, snapshot, or manual)

### 2. Verification
Maintainers will verify your identity through:
- Domain ownership confirmation (DNS TXT record or email from organizational domain)
- Cross-reference with publicly known organizational identity
- Scope definition (which programs you are authorized to publish for)

### 3. Onboarding
Once approved, you receive:
- Publisher ID and API credentials (for authenticated write access)
- Documentation for the submission API
- Example payloads matching your programs
- Support for initial data import

### 4. Ongoing
- Publish and update entries within your authorized scope
- Entries outside your scope go through community review
- Verification may be revoked for abuse, repeated inaccuracies, or prolonged inactivity

## Sync methods

| Method | Best for | How it works |
|--------|----------|-------------|
| Direct API | Active programs with frequent updates | Publisher calls POST/PUT endpoints |
| Feed | Programs with RSS/Atom feeds | Worker polls your feed on schedule |
| Snapshot | Periodic bulk updates | Publisher uploads structured JSON; worker diffs |
| Manual | Low-volume publishers | Publisher uses the frontend submission form |

## Questions?
Open a GitHub Issue or reach out to the maintainers.
