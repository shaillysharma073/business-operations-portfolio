# Bottleneck diagnosis and quality checks

**Type:** Proposed.

Track how long work **waits** at each step, not only how long it takes.

```mermaid
flowchart LR
  A[Brief] --> B[Build] --> C[Internal review] --> D[Client approval] --> E[Live]
```

| Work waits at | Likely cause | First test |
|---|---|---|
| Brief | Unclear request | Required intake fields |
| Internal review | One reviewer | Checklist and second reviewer |
| Client approval | No agreed date | Set the date at planning |

## Five whys (illustrative)
Email went out late → approval was late → sent late for review → copy was incomplete → no required brief fields. **Fix the brief, not the person.**

## Quality check before delivery
Matches the brief · links and tracking work · offer is correct · approver named.
