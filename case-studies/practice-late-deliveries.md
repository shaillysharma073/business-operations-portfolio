# Practice case: an agency keeps missing deadlines

**Type:** Hypothetical scenario with invented numbers.

## Problem and context
A 10-person team serves 15 clients. 4 in 10 deliverables are late. Leadership proposes hiring.

## Diagnosis: where do 100 late items wait?
| Step | Late items | Share |
|---|---|---|
| Unclear brief | 42 | 42% |
| Client approval | 31 | 31% |
| Internal review | 18 | 18% |
| Production capacity | 9 | 9% |

Capacity explains only 9%, so hiring would not fix most of the problem.

```mermaid
flowchart TD
  L[Late delivery] --> B[Unclear brief] --> B1[No required fields]
  L --> A[Slow approval] --> A1[No date agreed]
  L --> R[Review queue] --> R1[One reviewer]
```

```mermaid
pie showData
  title Where 100 late items waited (invented data)
  "Unclear brief" : 42
  "Client approval" : 31
  "Internal review" : 18
  "Production capacity" : 9
```

## Options
| Option | Cost | Speed | Verdict |
|---|---|---|---|
| Hire two people | High | Slow | Addresses 9% |
| New project tool | Medium | Medium | Does not fix briefs by itself |
| Brief template, approval dates, second reviewer | Low | Fast | **Recommended** |

**Status:** recommendation, not approved.

## Rollout and measures
Pilot with 3 clients for 4 weeks. Measure late rate, rework rounds and approval days. Expand only if the late rate falls; review the template if teams skip fields.

## Risks
Extra admin (keep the brief to one page) · client resistance (agree a default review window).
