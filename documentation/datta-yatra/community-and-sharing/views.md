# View counts

## At a glance

Visual summary of the documented behavior; see the requirements and acceptance details below.

```mermaid
graph TD
 A[Detail open] --> B{Authorized non-owner intentional open?}
 B -->|No| X[No increment]
 B -->|Yes| C{Retry of same open?}
 C -->|Yes| X
 C -->|No| D[Increment aggregate]
 D --> E[Show aggregate only to authorized viewers]
```

## Approved behavior

- **VIEW-001** — Count intentional authorized non-owner detail opens, including repeat opens. Retries, feed impressions, rebuilds, media requests and owner opens do not add views. Approval: Social Sharing PRD and Phase 5 acceptance scope.
- **VIEW-002** — Show only the aggregate to owners and currently authorized viewers. Viewer identities remain private. Approval: Social Sharing PRD, view-count visibility.

## Acceptance

- [req:VIEW-001] Open the shared detail twice intentionally from a viewer account. Retry the second request and verify the aggregate gained two views.
- [req:VIEW-002] Remove the viewer's authorization and verify the previous feed or detail link cannot fetch the aggregate.
