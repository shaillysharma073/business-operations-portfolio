![Business Operations](assets/banner.svg)

# Business Operations & Process Improvement

**Type:** Proposed frameworks and a practice case, informed by agency and operations work. They are not records of an implemented system.

## The problem
When many client brands share one team, requests arrive through many channels, priorities collide and delays surface late.

```mermaid
flowchart TD
  I[Request] --> L[One intake list] --> C{Complete?}
  C -->|No| Q[Ask for detail] --> C
  C -->|Yes| U{Urgent?}
  U -->|Yes| E[Escalate and re-plan] --> D[Deliver]
  U -->|No| P[Weekly planning] --> D
  D --> R[Quality check]
  R -->|Rework| D
  R -->|Pass| S[Send to client]
```

| Document | Covers |
|---|---|
| [Practice case: late deliveries](case-studies/practice-late-deliveries.md) | Diagnosis to measured fix |
| [Request intake SOP](playbooks/intake-sop.md) | Standard procedure |
| [Escalation and continuity](playbooks/escalation-and-continuity.md) | Who acts, and backups |
| [Bottlenecks and quality](playbooks/bottlenecks-and-quality.md) | Root cause and checks |

## Conclusion
One place to see work, one rule for urgency, one check before delivery.
