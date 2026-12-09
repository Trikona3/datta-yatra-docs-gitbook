# From Share to Feed

## At a glance

Visual summary of the documented behavior; see the requirements and acceptance details below.

```mermaid
sequenceDiagram
 participant O as Owner
 participant P as Publication
 participant M as Media
 participant V as Viewer
 O->>P: Confirm Share
 P->>M: Prepare eligible photos
 M-->>P: All required copies verified
 P-->>O: Shared confirmed
 V->>P: Open eligible feed card
 P->>P: Recheck authorization
 P-->>V: Authorized detail and aggregate
```

1. The owner confirms sharing from pilgrimage Details under [req:SHARE-001].
2. Eligible photos are prepared under [req:MEDIA-001] and publication waits under [req:MEDIA-002]. The visibility control gives the owner feedback at the point of action.
3. The feed discovers eligible journeys using [req:FEED-001]. Feed access and successful detail opens follow [req:SHARE-002] and [req:FEED-002].
4. Intentional authorized detail opens affect the aggregate under [req:VIEW-001].
5. If the owner unshares or viewer authorization changes, subsequent reads follow [req:SHARE-004] and [req:MEDIA-003].
