# Faster media publication

Status: Proposed

## At a glance

Proposed workflow only; not a claim of deployed behavior.

```mermaid
graph TD
 A[Share intent] --> B[Durable commit]
 B --> C[Prompt dispatch]
 C --> D[Verify copy]
 D --> E[Recheck publication]
 E --> F{All ready and still eligible?}
 F -->|Yes| G[Confirm Shared]
 F -->|No| H[Remain Personal]
 I[Scheduled recovery] --> C
 I --> E
```

## Proposed behavior and design

On Share, record publication intent and required copy work durably. Dispatch promptly after the commit. Once a copy is verified, promptly check affected publication intents. Retain scheduled recovery for interruptions and missed events. Treat duplicate deliveries as retries of existing work.

## UX

Keep audience, progress and retry together in the existing visibility control. Show accepted work and verified progress using authoritative status. Refresh that status after reconnect or reopening the page. Signify Shared after publication confirmation, subject to [req:MEDIA-002]. The client status transport remains a design choice.

## Acceptance

Measure Share-to-dispatch and last-copy-to-publication latency. Exercise multiple copies, duplicate completion, interruption before dispatch, resume after restart and unshare while preparation is pending. The authorization and media invariants in [req:SHARE-004] and [req:MEDIA-003] continue to apply.
