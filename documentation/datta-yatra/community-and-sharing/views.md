# View counts

## Approved behavior

- **VIEW-001** — Count intentional authorized non-owner detail opens, including repeat opens. Retries, feed impressions, rebuilds, media requests and owner opens do not add views. Approval: Social Sharing PRD and Phase 5 acceptance scope.
- **VIEW-002** — Show only the aggregate to owners and currently authorized viewers. Viewer identities remain private. Approval: Social Sharing PRD, view-count visibility.

## Acceptance

- [req:VIEW-001] Open the shared detail twice intentionally from a viewer account. Retry the second request and verify the aggregate gained two views.
- [req:VIEW-002] Remove the viewer's authorization and verify the previous feed or detail link cannot fetch the aggregate.
