# Testing Result Summary - <Agent/Test Name>

## Executive Summary
- Total Cases: <n>
- Overall Assessment: <1-2 lines>
- Highest Risk Area: <topic/action/response + reason>

## Metrics
| Metric | Passed | Total | Pass Rate |
|---|---:|---:|---:|
| Topic | <n> | <n> | <x%> |
| Action | <n> | <n> | <x%> |
| Agent Response | <n> | <n> | <x%> |

## Error Analysis (False Positives / False Negatives)
| Group | Type (FP/FN) | Count | Pattern | Evidence |
|---|---|---:|---|---|
| <group> | <FP/FN> | <n> | <pattern> | <row/query ref> |

## True Negative Deep Triage
| Case | Primary Root Cause | Secondary Root Cause | Evidence | Notes |
|---|---|---|---|---|
| <id> | <category> | <optional> | <row/query ref> | <summary> |

## Recommended Fixes
| Fix ID | Root Cause Category | Proposed Change | Owner | Effort (S/M/L) | Efficacy (0-1) | ETA |
|---|---|---|---|---|---:|---|
| <id> | <category> | <change> | <owner> | <S/M/L> | <0.x> | <date> |

## Estimated Uplift
Formula: `Projected Pass Rate = Current + (Fixable_Failures * Expected_Fix_Efficacy / Total_Cases)`

| Metric | Current | Conservative | Base | Aggressive |
|---|---:|---:|---:|---:|
| Topic | <x%> | <x%> | <x%> | <x%> |
| Action | <x%> | <x%> | <x%> | <x%> |
| Agent Response | <x%> | <x%> | <x%> | <x%> |

## Appendix
### A. Data Sources
- CSV: `<path>`
- Target Org (CLI): `<target_org>`
- Testing Job URL: `<testing_job_url>`
- Agent Name: `<agent_name>`

### B. Evidence Queries
```bash
# object discovery
sf data query --target-org <target_org> --use-tooling-api --query "<query>"

# evaluator/config query
sf data query --target-org <target_org> --use-tooling-api --query "<query>"

# knowledge/ADL evidence query
sf data query --target-org <target_org> --use-tooling-api --query "<query>"
```

### C. Assumptions
- <assumption 1>
- <assumption 2>
