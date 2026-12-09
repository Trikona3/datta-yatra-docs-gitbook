# Shared media

## At a glance

Visual summary of the documented behavior; see the requirements and acceptance details below.

```mermaid
graph TD
 A[Explicitly linked visits] --> B[Eligible photos]
 B --> C[Prepare and verify copies]
 C --> D{All verified?}
 D -->|No| E[Remain Personal]
 D -->|Yes| F[Publication may proceed]
 G[Owner Google Drive originals] -.-> B
```

## Approved behavior

- **MEDIA-001** — Share only eligible photos from explicitly linked visits. Personal originals remain in the owner's Google Drive. Approval: Social Sharing PRD, media constraints.
- **MEDIA-002** — Preparing a new share keeps it Personal until every eligible photo has a verified copy. Show preparation and any applicable recovery action with the visibility control. Approval: Social Sharing PRD and sharing UI review.
- **MEDIA-003** — Unsharing immediately ends subsequent viewer access through that pilgrimage. Verified copies may be reused, and access through other pilgrimages is evaluated independently. Approval: Social Sharing PRD, media constraints.

## Acceptance

- [req:MEDIA-001] Compare a linked visit with an unrelated visit and confirm only the linked visit contributes media.
- [req:MEDIA-002] Delay one required photo, then verify the share becomes available only after its copy is confirmed.
- [req:MEDIA-003] Unshare one pilgrimage and verify a separate, still-authorized pilgrimage can continue to show the same linked photo.
