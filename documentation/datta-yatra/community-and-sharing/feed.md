# Community feed

## At a glance

Visual summary of the documented behavior; see the requirements and acceptance details below.

```mermaid
graph TD
 A[Eligible followed journeys] --> B[Relevant public journeys]
 B --> C[Wider public journeys]
 C --> D[Authorized deduplicated page]
 D --> E[Open card]
 E --> F{Access still allowed?}
 F -->|Yes| G[Read-only detail]
 F -->|No| H[Deny]
```

## Approved behavior

- **FEED-001** — Eligible followed accounts take precedence, followed by geographically relevant public journeys and wider public fallback. Geographic ranking uses self-declared location. Approval: Social Sharing PRD, feed.
- **FEED-002** — The feed returns authorized pilgrimages with stable pagination and deduplication. Opening a card rechecks access. Approval: Social Sharing PRD, feed and acceptance scenarios.

## Use case and acceptance

A signed-in pilgrim scrolls compact cards and opens a read-only pilgrimage. Cards can show a cover, title, author, place and photo counts, and the authorized aggregate count.

- [req:FEED-001] When viewer location is absent, continue from followed journeys to eligible public journeys.
- [req:FEED-002] If authorization changes between pages, exclude entries the viewer can no longer access. Recheck [req:SHARE-002] on open.
