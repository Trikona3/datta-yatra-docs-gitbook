# Sharing and visibility

## At a glance

Visual summary of the documented behavior; see the requirements and acceptance details below.

```mermaid
graph TD
 A[Viewer requests pilgrimage] --> B{Owner?}
 B -->|Yes| C[Owner access]
 B -->|No| D{Shared?}
 D -->|No| X[Deny]
 D -->|Yes| E{Account public?}
 E -->|Yes| F{Signed in?}
 E -->|No| G{Approved follower?}
 F -->|Yes| H[Read-only access]
 F -->|No| X
 G -->|Yes| H
 G -->|No| X
```

## Approved behavior

- **SHARE-001** — Pilgrimages start Personal and only the owner can initiate sharing. Approval: Social Sharing PRD, sharing lifecycle.
- **SHARE-002** — A Shared pilgrimage from a Private account is available to approved followers. A Shared pilgrimage from a Public account is available to signed-in community members. Owners retain access to their Personal pilgrimages. Approval: Social Sharing PRD, visibility matrix.
- **SHARE-003** — Shared content reflects current ordered places, including repeated stops, and explicitly linked visits. Approval: Social Sharing PRD, sharing lifecycle.
- **SHARE-004** — Returning to Personal, deletion or loss of authorization ends subsequent viewer access. Restored pilgrimages return as Personal. Approval: Social Sharing PRD, sharing lifecycle.

## Owner use case

In Details, the owner uses the visibility control to confirm sharing and see the audience, preparation progress or the contextual recovery action. The audience follows account privacy. Viewers open a read-only detail page.

## Acceptance

- [req:SHARE-002] A pending follower cannot open a Private account's Shared pilgrimage. An authorized follower can open it.
- [req:SHARE-003] A second stop at the same place appears in its own position with its linked visit.
- [req:SHARE-004] After unsharing, a viewer following a previously available feed card is denied.
