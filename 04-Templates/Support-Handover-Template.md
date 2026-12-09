# Support Handover – ABSLI Customer Care Hub (Lab 08)

## Ownership
| Role | Name | Contact |
|---|---|---|
| Business owner | | |
| Product / agent owner | | |
| L1 support (service desk) | | |
| L2 support (CoE makers) | | |
| L3 support (platform / Microsoft) | | |
| Credit budget owner | | |

## Components
| Component | Environment | Owner | Monitoring link |
|---|---|---|---|
| Hub + 3 specialist agents | | | |
| Workflow Register Claim Intimation | | | |
| Dataverse tables | | | |
| Policy Status API / APIM | | | |

## Runbook – common failures
| Symptom | Likely cause | First action | Escalate to |
|---|---|---|---|
| Agent says it can't look up the policy | Connection expired / permissions | Check connection reference in PROD | L2 |
| Wrong agent answers | Description overlap after a change | Compare with last evaluation run | L2 |
| Workflow failed | Invalid input / connector outage | Workflow Activity > failed run | L2 |
| Credit alert at 80% | Usage spike / loop | Check top agents by consumption | Budget owner |

## Policies and exceptions
| Item | Value |
|---|---|
| DLP policy applied | |
| DLP exceptions approved | |
| Transcript retention | |
| Known issues at handover | |
