# Profiles and connections

## At a glance

Visual summary of the documented behavior; see the requirements and acceptance details below.

```mermaid
graph TD
 A[Follow account] --> B{Public account?}
 B -->|Yes| C[Following]
 B -->|No| D[Pending request]
 D -->|Accepted| C
 D -->|Rejected| E[No follower access]
```

## Approved behavior

- **PROFILE-001** — Account visibility defaults to Private. Public accounts can be followed immediately. Approval is required to follow Private accounts. Approval: Social Sharing PRD, visibility and connections.
- **PROFILE-002** — Followers and Following are directional. A pending request grants no follower access. Approval: Social Sharing PRD, connections.
- **PROFILE-003** — The profile header shows the profile photo, display name, total pilgrimages and connection counts. The Followers and Following counts open their respective lists. Approval: profile UI review.
- **PROFILE-004** — Profiles expose display name, photo and eligible self-declared location. Email addresses are excluded from profile responses. Approval: Social Sharing PRD, connections.

## Use case and acceptance

- [req:PROFILE-002] A Private account owner opens follow requests and accepts or rejects a request. After accepting it, Shared pilgrimage access follows [req:SHARE-002].
- [req:PROFILE-003] Tap each connection count and verify it opens the matching list. The pilgrimage total includes Personal pilgrimages in the owner's profile.
- [req:PROFILE-004] Inspect the profile response and confirm it omits email addresses.
