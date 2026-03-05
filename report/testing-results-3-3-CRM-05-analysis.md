# Testing Result Summary - 3-3-CRM-05useUI10testcases

## Executive Summary
- Agent Name: CRM-only-agent
- Agent API Name: Copilot_for_Salesforce
- Total Cases: 10
- Overall Assessment: Topic routing is strong (90%), but Action and Agent Response pass rates are both 50%, concentrated in GeneralCRM execution and disambiguation/update flows.
- Highest Risk Area: Action execution/completion behavior in GeneralCRM (5 action failures out of 10 cases).

## Metrics
| Metric | Passed | Total | Pass Rate |
|---|---:|---:|---:|
| Topic | 9 | 10 | 90.0% |
| Action | 5 | 10 | 50.0% |
| Agent Response | 5 | 10 | 50.0% |

Additional diagnostics:
- Completeness: 3 pass / 10 (30%)
- Coherence: 8 pass / 10 (80%)
- Conciseness: 3 pass / 10 (30%)
- Latency: avg 7605 ms, median 7724.5 ms, min 2442 ms, max 13712 ms

## Error Analysis (False Positives / False Negatives)
Assumption: The CSV does not include explicit expected fail labels per case; FP/FN below are triage hypotheses based on evaluator consistency and business intent.

| Group | Type (FP/FN) | Count | Pattern | Evidence |
|---|---|---:|---|---|
| Action strictness on disambiguation-first behavior | FP (likely) | 3 | Agent used `IdentifyRecordByName` and asked for clarification when duplicate names existed; action evaluator marked fail due missing downstream update/activity action | Rows 1, 4, 7 |
| Topic/action taxonomy mismatch | FP (likely) | 1 | Request for opportunity details was fulfilled, but action expected `GetRecordDetails` while actual used `SummarizeRecord`; topic also failed | Row 5 |
| Retrieval or data correctness miss | FN not observed in this dataset | 0 | No case where obviously wrong response was marked pass by primary outcome evaluator | N/A |

## True Negative Deep Triage
(TN interpreted here as rows with successful primary outcome and no critical contradiction in topic/action intent.)

| Case | Primary Root Cause | Secondary Root Cause | Evidence | Notes |
|---|---|---|---|---|
| Row 2 | None (expected behavior) | N/A | Topic/Action/Outcome all SUCCESS | Good reference case for OOTB single-record summary pattern |
| Row 9 | None (expected behavior) | N/A | Topic/Action/Outcome all SUCCESS | Good reference case for account detail retrieval |
| Row 10 | Evaluator Configuration Gap (optional metric calibration) | Data Ambiguity / Entity Resolution (possible) | Topic/Action/Outcome SUCCESS, but Completeness marked Fail | Primary objective succeeded; optional metric appears stricter than outcome rubric |

## Recommended Fixes
| Fix ID | Root Cause Category | Proposed Change | Owner | Effort (S/M/L) | Efficacy (0-1) | ETA |
|---|---|---|---|---|---:|---|
| F1 | Agent Configuration Gap | Add explicit disambiguation policy: when duplicate records exist, allow clarification turn without failing action sequence for update/email/activity tasks | Agent Builder owner | M | 0.7 | 1 week |
| F2 | Evaluator Configuration Gap | Relax action pass criteria to accept valid partial plans in disambiguation-first flows (or add alternate expected action paths) | Eval owner | S | 0.8 | 3 days |
| F3 | Data Ambiguity / Entity Resolution | Add deterministic entity resolution rules (e.g., prefer Contact for email drafting unless user specifies User) and confidence threshold prompts | Agent Builder owner | M | 0.6 | 1 week |
| F4 | Knowledge Gap | Improve policy answer coverage/grounding so FAQ responses return policy content directly instead of redirection | Knowledge owner | M | 0.7 | 1 week |
| F5 | Runtime/Execution Gap | Ensure update flows execute `UpdateRecordFields` after extraction when no ambiguity remains; add regression tests for lead/account updates | Agent + QA owner | M | 0.6 | 1 week |

## Estimated Uplift
Formula: `Projected Pass Rate = Current + (Fixable_Failures * Expected_Fix_Efficacy / Total_Cases)`

Assumed fixable failures (base):
- Topic: 1 failure, fixable 0.8
- Action: 5 failures, fixable 0.7
- Agent Response: 5 failures, fixable 0.6

| Metric | Current | Conservative | Base | Aggressive |
|---|---:|---:|---:|---:|
| Topic | 90.0% | 95.0% | 98.0% | 100.0% |
| Action | 50.0% | 68.0% | 85.0% | 92.0% |
| Agent Response | 50.0% | 65.0% | 80.0% | 90.0% |

## Appendix
### A. Data Sources
- CSV: `C:/Users/ran.fu/Desktop/project-Indeed-proxy/downloaded-testing-results/3-3-CRM-05useUI10testcases_2026-03-03_2155.csv`
- Target Org (CLI): `my-org`
- Testing Job URL: not provided
- Agent Name: `CRM-only-agent`
- Agent API Name: `Copilot_for_Salesforce`

### B. Evidence Queries
```bash
# org auth check
sf org list --json

# metadata discovery pattern used in SOP
sf data query --target-org <target_org> --use-tooling-api \
  --query "SELECT QualifiedApiName FROM EntityDefinition WHERE QualifiedApiName LIKE 'Bot%' OR QualifiedApiName LIKE 'AiEval%' OR QualifiedApiName LIKE 'GenAi%' ORDER BY QualifiedApiName"
```

### C. Assumptions
- FP/FN classification is hypothesis-driven here because explicit expected fail labels are not present in this CSV.
- Action evaluator appears strict on multi-turn disambiguation behavior.
