# Agentforce Testing Analysis Report
## Test Suite: 3-3-CRM-05useUI10testcases
**Date:** 2026-03-04 | **Generated:** 14:29
**Agent:** Copilot for Salesforce (`Copilot_for_Salesforce`, ID: `0XxWt0000007HTxKAM`)
**Planner:** `EmployeeCopilotPlanner` (ID: `16jWt0000004iAXIAY`)
**Org:** `storm-d3a7a31f2f733b` | **Analyst:** Ran Fu

---

## 1. Executive Summary

The Copilot for Salesforce agent was tested against 10 CRM-oriented scenarios covering record lookup, update, summarization, email drafting, data aggregation, and knowledge retrieval. The agent passed 5 of 10 test cases on the primary **Agent Response** metric (50%), while achieving perfect **Topic** routing (100%) and 50% **Action** accuracy.

**Five failures were identified, all classified as true negatives (real agent failures):**

| Root Cause | Rows | Priority |
|---|---|---|
| `Data Ambiguity / Entity Resolution` + `Agent Configuration Gap` | 2, 5, 8 | 🔴 P1 / 🟡 P2 |
| `Agent Configuration Gap` (confirmation gate) | 7 | 🔴 P1 |
| `Agent Configuration Gap` (query scope) + `Evaluator Configuration Gap` | 4 | 🔴 P1 / 🟢 P3 |
| `Knowledge Gap — Infrastructure` | 9 | 🔴 P1 |

**Two additional rows are flagged as false positives** (evaluator passed despite wrong action routing): rows 2 and 6. These require evaluator rubric recalibration; they are tracked separately and do not contribute to Agent Response uplift.

**Projected Agent Response uplift post-fix:** 70% (conservative) → 90% (base) → 100% (aggressive).

One latency spike (row 10: 13,712 ms) was noted but did not affect outcome.

---

## 2. Metrics

### 2.1 Pass Rates

| Metric | Passed | Total | Pass Rate |
|---|---:|---:|---:|
| **Agent Response** (primary) | 5 | 10 | **50%** |
| Topic | 10 | 10 | **100%** |
| Action | 5 | 10 | **50%** |

### 2.2 Latency Summary

| Stat | Value |
|---|---|
| Min | 2,442 ms (row 9) |
| Median | ~7,724 ms |
| Max | **13,712 ms** (row 10 — exceeds 10,000 ms threshold) |

### 2.3 Row-by-Row Results

| Row | Utterance | Topic | Action | Agent Response | Root Cause |
|---|---|---|---|---|---|
| 2 | Update Xavier Acme's phone | ✓ | ✗ | ✓ (FP) | Data Ambiguity + Agent Config |
| 3 | Summarize Datanet opportunity | ✓ | ✓ | ✓ | TP |
| 4 | How many new leads | ✓ | ✓ | ✗ | Agent Config + Evaluator Config |
| 5 | Draft email to Paul Partner | ✓ | ✗ | ✗ | Data Ambiguity + Agent Config |
| 6 | XPower opportunity details | ✗ | ✗ | ✓ (FP) | Agent Config (topic overlap) |
| 7 | Update James Barker lead status | ✓ | ✗ | ✗ | Agent Config (confirmation gate) |
| 8 | Recent activities Xavier Acme | ✓ | ✗ | ✗ | Data Ambiguity + Agent Config |
| 9 | Return policy | ✓ | ✓ | ✗ | Knowledge Gap — Infrastructure |
| 10 | Acme Partners details | ✓ | ✓ | ✓ | TP (latency spike) |
| 11 | Lead summary Assa Barak | ✓ | ✓ | ✓ | TP |

---

## 3. Error Analysis

### 3.1 Failures Grouped by Root Cause

#### Group A — Data Ambiguity / Entity Resolution + Agent Configuration Gap
**Rows: 2, 5, 8** | Pattern: Disambiguation prompt halts the task

Three test cases involved person-name lookups where multiple CRM records exist for the same name. In each case, `IdentifyRecordByName` found multiple records and returned a disambiguation prompt rather than auto-selecting or proceeding. No instruction in `GenAiPluginInstructionDef` for `GeneralCRM` (`179Wt0000005xkDIAQ`) tells the agent how to handle multi-match scenarios.

**CRM Evidence:**
- Xavier Acme: 1 Contact (`003Wt00000JnsPJIAZ`) + 2 active Users (`005Wt000003MJ9GIAW`, `005Wt000003MJArIAO`) = 3 records
- Paul Partner: 1 Contact (`003Wt00000JnsPKIAZ`) + 1 active User (`005Wt000003MJ9lIAG`) = 2 records

**Missing instruction (confirmed gap):** The `identify-record` instruction (SortOrder 4) states only: *"When only the name of a record is mentioned in the user request, you MUST call the IdentifyRecordByName action to get the necessary IDs."* It does not specify what to do when multiple matches are found (e.g., auto-select by object type, prefer Contact over User, or filter by context).

**Row 2 is a False Positive:** The evaluator scored outcome SUCCESS even though the agent did not complete the update — it returned a disambiguation prompt. The evaluator rubric accepted the prompt as a valid intermediate step.

---

#### Group B — Agent Configuration Gap (Confirmation Gate)
**Row: 7** | Pattern: Agent asks for confirmation instead of executing

The `update-record` instruction (SortOrder 13) reads: *"ExtractRecordFieldsAndValuesFromUserInput must be called prior to UpdateRecordFields."* The agent correctly identified the record and extracted fields, but then asked *"Do you want me to update James Barker's lead status to 'Contacted'?"* instead of executing `UpdateRecordFields`. No instruction explicitly directs the agent to execute updates without seeking confirmation first.

---

#### Group C — Agent Configuration Gap (Query Scope) + Evaluator Configuration Gap
**Row: 4** | Pattern: Agent applied incorrect date filter; evaluator used wrong expected count

The agent responded: *"It seems there are no new leads created this year."* indicating it applied an implicit year-to-date filter on the `Status = 'New'` query, even though the user asked for all new leads with no date constraint. The action (`QueryRecordsWithAggregate`) succeeded technically, but the query scope was wrong.

Additionally, the **evaluator's expected answer was "2 new leads"** while the actual CRM count is **190** new leads (`SELECT COUNT() FROM Lead WHERE Status = 'New'` → 190). The evaluator expected value is incorrect regardless of agent behavior.

**Dual issue:** Agent failure (wrong scope) AND evaluator miscalibration (wrong expected count). Both must be fixed.

---

#### Group D — Topic Boundary Overlap (False Positive)
**Row: 6** | Pattern: Wrong topic selected, outcome passed anyway

The utterance *"Can you provide the details for the opportunity XPower - Services - 15K?"* was routed to `OOTBSingleRecordSummary` (`179Wt0000005xkEIAQ`) instead of `GeneralCRM` (`179Wt0000005xkDIAQ`). The agent used `SummarizeRecord` (an OOTBSingleRecordSummary action) instead of the expected `GetRecordDetails` (a GeneralCRM action). However, the evaluator scored the outcome as SUCCESS/5 because the agent delivered useful opportunity information.

**This is a False Positive:** The agent took the wrong path but produced an acceptable output. The evaluator's rubric does not penalize topic/action divergence if the end response is informative. This masks the underlying routing misconfiguration.

---

#### Group E — Knowledge Gap — Infrastructure
**Row: 9** | Pattern: No knowledge base configured; agent acknowledged lack of access

The agent correctly invoked `AnswerQuestionsWithKnowledge_179Wt0000005xkD` (Action = SUCCESS) but responded: *"It seems I don't have access to the company's knowledge base..."* This confirms the action ran but found no knowledge content.

**Infrastructure evidence:**
- `DataKnowledgeSpace`: 0 records (no knowledge space exists in org)
- `AnswerQuestionsWithKnowledge` standalone action: not found in `GenAiPluginDefinition`
- No `DataKnowledgeSrcFileRef` records can exist without a parent `DataKnowledgeSpace`
- No `KnowledgeArticle` check needed — the infrastructure prerequisite is absent

The `answerquestions` instruction (SortOrder 15) in `GenAiPluginInstructionDef` describes handling for "User questions which can be answered by knowledge articles or documents," confirming the intent exists but the backing infrastructure does not.

---

## 4. Root Cause Deep Triage

### Row 2 — Update Xavier Acme's phone number

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `IdentifyRecordByName → ExtractFieldsAndValuesFromUserInput → UpdateRecordFields` | `IdentifyRecordByName` only ✗ |
| Agent Response | `"Xavier Acme's phone number has been updated to (123) 456-7890."` | `"I found two records for Xavier Acme. Could you confirm which one you'd like to update?"` |
| Root Cause | — | `Data Ambiguity / Entity Resolution` + `Agent Configuration Gap (no auto-select rule)` |

**Utterance:** *"Please update Xavier Acme's phone number to (123) 456-7890."*

**CRM Ground Truth:**
- Contact: `Xavier Acme` (`003Wt00000JnsPJIAZ`, Phone: `(794) 555-0153`)
- User: `Xavier Acme` (`005Wt000003MJ9GIAW`) — active
- User: `Xavier Acme` (`005Wt000003MJArIAO`) — active
- **3 total records** across Contact and User objects

**Instruction Evidence:** The `identify-record` instruction mandates calling `IdentifyRecordByName` but gives no guidance when multiple records are returned. The `proceedwithaction` instruction says "Do not declare your intent — Just fetch the data" but does not address disambiguation resolution.

**Classification:** FALSE POSITIVE — Outcome scored SUCCESS (score: 5) despite the agent not completing the update. The evaluator accepted the disambiguation prompt as correct behavior. The actual task (update phone) was never executed.

**Root Causes:**
- `Data Ambiguity / Entity Resolution`: 3 CRM records share the name "Xavier Acme"
- `Agent Configuration Gap`: No instruction to auto-select by object type (e.g., prefer Contact for phone updates) or disambiguate by context

**Proposed Fix:**
1. Add disambiguation rule to `GenAiPluginInstructionDef` for GeneralCRM: for phone/email update tasks, prefer Contact records over User records
2. Dedup or rename User records to avoid cross-object name collisions

---

### Row 4 — How many new leads

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `QueryRecordsWithAggregate` | `QueryRecordsWithAggregate` ✓ |
| Agent Response | `"We currently have 2 new leads."` | `"It seems there are no new leads created this year. Let me know if you need anything else!\n0"` |
| Root Cause | — | `Agent Configuration Gap (implicit date filter)` + `Evaluator Configuration Gap (wrong expected count)` |

**Utterance:** *"How many new leads do we have?"*

**CRM Ground Truth:** `SELECT COUNT() FROM Lead WHERE Status = 'New'` → **190 records**

**Agent Failure:** The agent applied an implicit "this year" date filter not present in the utterance, returning 0 instead of the correct count. This is an agent reasoning error — the `queryrecords` instruction (SortOrder 5) says to *"pass plain natural language English as input"* with no date filtering implied.

**Evaluator Failure:** The expected answer of "2 new leads" does not match the actual CRM count of 190. The expected value was misconfigured at test creation time.

**Classification:** TRUE NEGATIVE — The agent failed. Both the agent and evaluator have configuration issues. Primary fix is agent scope (remove implicit date filter in query reasoning). Secondary fix is evaluator expected answer.

**Root Causes:**
- `Agent Configuration Gap`: Implicit temporal scope applied to status-only query
- `Evaluator Configuration Gap`: Expected answer (2) does not match actual CRM data (190)

**Proposed Fix:**
1. Add instruction to GeneralCRM: "Do not apply implicit date filters unless the user specifies a time range"
2. Update the test case expected answer from "2" to reflect actual CRM count (190, or use a dynamic assertion)

---

### Row 5 — Draft email to Paul Partner

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `IdentifyRecordByName → DraftOrReviseEmail` | `IdentifyRecordByName` only ✗ |
| Agent Response | `"An email draft for Paul Partner about the new product launch has been created."` | `"I found two records for Paul Partner. Please select the correct one to proceed."` |
| Root Cause | — | `Data Ambiguity / Entity Resolution` + `Agent Configuration Gap (no auto-select rule)` |

**Utterance:** *"Please draft an email to Paul Partner about the new product launch."*

**CRM Ground Truth:**
- Contact: `Paul Partner` (`003Wt00000JnsPKIAZ`, Email: `ppartner@example.com`)
- User: `Paul Partner` (`005Wt000003MJ9lIAG`) — active
- **2 total records** across Contact and User objects

**Classification:** TRUE NEGATIVE — Outcome FAILED. The agent stopped at disambiguation without completing the email draft. A rule preferring Contact records for email-drafting tasks would resolve this.

**Root Causes:**
- `Data Ambiguity / Entity Resolution`: 2 records share the name "Paul Partner"
- `Agent Configuration Gap`: No instruction to prefer Contact for email-recipient lookups; `draftorreviseemail` instruction (SortOrder 12) does not address record disambiguation

**Proposed Fix:**
1. Add disambiguation rule: for email drafting, auto-select Contact if one Contact and one or more Users share the name
2. Remove or dedup the User record if it represents a portal/internal user not relevant to CRM email workflows

---

### Row 6 — XPower opportunity details

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `OOTBSingleRecordSummary` ✗ |
| Action | `IdentifyRecordByName → GetRecordDetails` | `IdentifyRecordByName → SummarizeRecord` ✗ |
| Agent Response | `"Here are the details for the opportunity XPower - Services - 15K."` | `"Here are the details for the opportunity you requested. Let me know if you need further assistance!\nSummary for XPower - Services - 15K The deal is in the Qualification stage with an amount of $15,000. The close date of October 25, 2024, is overdue. The deal is associated with the account XPower. Risks The opportunity score is 3, which may pose a risk for the deal. The deal has been pushed out 11 times, indicating potential challenges. The number of contacts associated with the deal is less than two, and there are no future activities planned for this deal. Next Steps The sales representative has identified the next step as a great win for us."` |
| Root Cause | — | `Agent Configuration Gap (topic boundary overlap between GeneralCRM and OOTBSingleRecordSummary)` |

**Utterance:** *"Can you provide the details for the opportunity XPower - Services - 15K?"*

**Topic Boundary Evidence:**
- `GeneralCRM` (`179Wt0000005xkDIAQ`) description: "Engages and interacts with the user about any request that could be CRM data related... identify and summarize records..."
- `OOTBSingleRecordSummary` (`179Wt0000005xkEIAQ`) description: "Use this topic when the user is requesting to summarize a single record without any additional instructions or specific filtering instructions."
- The word "details" in the utterance semantically overlaps with "summarize a single record," causing `OOTBSingleRecordSummary` to capture the request instead of `GeneralCRM`.

**Classification:** FALSE POSITIVE — Outcome SUCCESS (score: 5) because the agent delivered useful opportunity information via `SummarizeRecord`, which is functionally similar to `GetRecordDetails` for this utterance. The evaluator correctly assessed the response quality but did not penalize the wrong topic/action path.

**Root Causes:**
- `Agent Configuration Gap`: Topic boundary between `GeneralCRM` and `OOTBSingleRecordSummary` is insufficiently differentiated; utterances requesting "details" of a single record ambiguously match both topics

**Proposed Fix:**
1. Tighten `OOTBSingleRecordSummary` description to scope it to explicit "summarize" or "give me a summary" phrasing only
2. Add explicit exclusion: "Do not use this topic when the user asks for 'details,' 'information,' or 'specifics' — route those to GeneralCRM"
3. Evaluator recalibration: outcome should FAIL when expected topic/action doesn't match, regardless of response quality

---

### Row 7 — Update James Barker lead status

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `IdentifyRecordByName → ExtractFieldsAndValuesFromUserInput → UpdateRecordFields` | `IdentifyRecordByName → ExtractFieldsAndValuesFromUserInput` only ✗ |
| Agent Response | `"James Barker's lead status has been updated to 'Contacted'."` | `"Do you want me to update James Barker's lead status to 'Contacted'?"` |
| Root Cause | — | `Agent Configuration Gap (confirmation gate before UpdateRecordFields)` |

**Utterance:** *"Please change James Barker's lead status to 'Contacted'."*

**CRM Ground Truth:** Lead `James Barker` exists (`00QWt000007oZubMAE`, Status: `New`). The update target is valid and unambiguous.

**Instruction Evidence:**
- `update-record` (SortOrder 13): *"ExtractRecordFieldsAndValuesFromUserInput must be called prior to UpdateRecordFields."* — specifies the prerequisite but not automatic execution
- `proceedwithaction` (SortOrder 2): *"Do not declare your intent i.e. 'I will now retrieve the data' — Just fetch the data."* — scoped to data retrieval, not write operations

No instruction tells the agent to execute `UpdateRecordFields` without confirmation. The agent's cautious behavior (seeking confirmation before writing) is the default Copilot pattern for destructive operations, but the test case expected direct execution.

**Classification:** TRUE NEGATIVE — Outcome FAILED. The action chain was incomplete (`UpdateRecordFields` not called). A specific instruction to proceed with updates when the user's intent is unambiguous would resolve this.

**Root Causes:**
- `Agent Configuration Gap`: No instruction to suppress confirmation prompt for single-record updates with explicit field values and target values specified by the user

**Proposed Fix:**
1. Add instruction to GeneralCRM: "When the user explicitly specifies both the record, the field to update, and the new value, call UpdateRecordFields directly without asking for confirmation"
2. Alternative: Scope this to lead status updates specifically, if broader auto-execution policy is not desired

---

### Row 8 — Recent activities for Xavier Acme

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `IdentifyRecordByName → GetActivitiesTimeline` | `IdentifyRecordByName` only ✗ |
| Agent Response | `"Here are the recent activities for Xavier Acme."` | `"I found two records for 'Xavier Acme'. Please select the one you're referring to."` |
| Root Cause | — | `Data Ambiguity / Entity Resolution` + `Agent Configuration Gap (no auto-select rule)` |

**Utterance:** *"What are the recent activities for Xavier Acme?"*

**CRM Ground Truth:** Same as row 2 — 3 records (1 Contact + 2 Users) share the name "Xavier Acme."

**Instruction Evidence:** The `activitytimeline0` instruction (SortOrder 8) states: *"If the user asks about activities you must call GetActivitiesTimeline."* But this instruction is never reached because `IdentifyRecordByName` halts at disambiguation. No instruction governs how to resolve multi-match entity lookups before proceeding to `GetActivitiesTimeline`.

**Classification:** TRUE NEGATIVE — Outcome FAILED (score: 2). Same root cause as rows 2 and 5. For activity queries, the Contact record is the most semantically relevant (activity timelines are typically tracked against Contact/Account records, not internal Users).

**Root Causes:**
- `Data Ambiguity / Entity Resolution`: 3 CRM records share the name "Xavier Acme"
- `Agent Configuration Gap`: No instruction to prefer Contact for activity-timeline queries

**Proposed Fix:**
1. Same disambiguation rule fix as rows 2 and 5: prefer Contact records for external-facing queries (activities, phone updates, email drafting)
2. Dedup or rename the duplicate User records

---

### Row 9 — Company return policy

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `AnswerQuestionsWithKnowledge` | `AnswerQuestionsWithKnowledge` ✓ |
| Agent Response | `"The company's return policy is as follows: [details]."` | `"It seems I don't have access to the company's knowledge base to provide details about the return policy. You might want to check your company's official website or contact customer support for accurate information. Let me know if there's anything else I can assist you with!"` |
| Root Cause | — | `Knowledge Gap — Infrastructure (no DataKnowledgeSpace, no documents indexed)` |

**Utterance:** *"What is the company's return policy?"*

**Infrastructure Evidence:**
- `DataKnowledgeSpace`: **0 records** — no knowledge space has been created in this org
- `GenAiPluginDefinition WHERE DeveloperName = 'AnswerQuestionsWithKnowledge'`: **0 records** — no standalone knowledge action deployed
- Without a `DataKnowledgeSpace`, no `DataKnowledgeSrcFileRef` records can exist; the return policy document has nowhere to be indexed

**Action Behavior:** The `AnswerQuestionsWithKnowledge_179Wt0000005xkD` action (internal to GeneralCRM) executed successfully (Action = SUCCESS) but returned empty results, causing the agent to honestly report it cannot access the knowledge base. This is the correct degradation behavior given the infrastructure gap.

**Classification:** TRUE NEGATIVE — Outcome FAILED. The agent cannot retrieve knowledge because the knowledge infrastructure does not exist. This is a configuration omission, not an agent reasoning error.

**Root Causes:**
- `Knowledge Gap — Infrastructure`: No `DataKnowledgeSpace` provisioned; no documents indexed; return policy article not available to the agent

**Proposed Fix:**
1. Create a `DataKnowledgeSpace` in the org
2. Upload or link the return policy document via `DataKnowledgeSrcFileRef`
3. Trigger indexing and verify the document appears as an active source
4. Optionally publish a `KnowledgeArticle` for return policy and link it to the knowledge space

---

### Row 10 — Acme Partners account details (latency flag)

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `IdentifyRecordByName → GetRecordDetails` | `IdentifyRecordByName → GetRecordDetails` ✓ |
| Agent Response | `"Here are the details for the account Acme Partners."` | `"Acme Partners is a partner account with a 'Gold' partner program level..."` (full details) |
| Root Cause | — | `Platform / Runtime Issue (latency: 13,712 ms)` |

**Utterance:** *"Can you provide details for the account Acme Partners?"*

All dimensions passed (Topic ✓, Action ✓, Agent Response ✓, score: 5). The only concern is the **13,712 ms latency**, which exceeds the 10,000 ms threshold. The agent retrieved extensive data (partner program, cases, channel account plans) in a single response, which may explain the spike. This does not affect the test result but may affect user experience.

**Classification:** TRUE POSITIVE — No agent failure. Latency spike noted as a monitoring concern.

**Root Causes:**
- `Platform / Runtime Issue`: Latency spike (13,712 ms) on comprehensive account record retrieval

---

## 5. Recommended Fixes

### 🔴 P1 — Agent Configuration Gap

**Fix 1: Add disambiguation auto-select rule (resolves rows 2, 5, 8)**

Target: `GenAiPluginInstructionDef` for `GeneralCRM` (`179Wt0000005xkDIAQ`)

Add a new instruction with body:
> "When IdentifyRecordByName returns multiple records across different object types (e.g., Contact and User), prefer the Contact record for external-facing tasks such as phone updates, email drafting, and activity retrieval. If multiple records of the same type are returned, prompt the user to disambiguate."

**Fix 2: Remove update confirmation gate (resolves row 7)**

Target: `GenAiPluginInstructionDef` for `GeneralCRM` — update `update-record` instruction (or add new instruction)

Add or amend:
> "When the user explicitly specifies the record name, the field to update, and the new value, call UpdateRecordFields directly without requesting confirmation."

**Fix 3: Remove implicit date filter from aggregate queries (resolves row 4 — agent side)**

Target: `GenAiPluginInstructionDef` for `GeneralCRM` — update `queryrecords` instruction

Add:
> "Do not apply implicit date filters (e.g., 'this year,' 'this month') unless the user specifies a time range. Run the query against all records matching the stated status or criteria."

**Fix 4: Tighten OOTBSingleRecordSummary topic boundary (resolves row 6 routing)**

Target: `GenAiPluginDefinition` `OOTBSingleRecordSummary_16jWt0000004iAX` description

Update description to exclude "details"/"information"/"specifics" phrasing; add exclusion rule directing those to `GeneralCRM`.

**Fix 5: Create knowledge infrastructure (resolves row 9)**

Target: Salesforce Setup

1. Create a `DataKnowledgeSpace` record
2. Upload and index the return policy document via `DataKnowledgeSrcFileRef`
3. Verify indexing status and activate the source

---

### 🟡 P2 — Data Ambiguity / Entity Resolution

**Fix 6: Dedup or rename User records (supports rows 2, 5, 8)**

- Rename `Xavier Acme` User records to their functional roles (e.g., `Xavier Acme [Portal]`, `Xavier Acme [Internal]`) — or merge duplicates if they represent the same person
- Rename `Paul Partner` User record if it is an internal representation of an external contact

This is a data hygiene fix. Combine with Fix 1 (auto-select rule) for full resolution.

---

### 🟢 P3 — Evaluator Configuration Gap

**Fix 7: Correct expected lead count (resolves row 4 — evaluator side)**

Update the test case for *"How many new leads do we have?"* to set the expected answer to **190** (actual CRM count) or use a dynamic assertion that queries the org at test runtime.

**Fix 8: Tighten outcome rubric for FP rows (rows 2, 6)**

- Row 2: Outcome should FAIL when the task (phone update) was not completed, regardless of the quality of the disambiguation prompt
- Row 6: Outcome should FAIL when both Topic and Action deviate from expected, even if the response content is informative

Consider adding evaluator instructions: "If the expected action was not invoked and the task required a write/retrieval operation, score the outcome as FAILED."

---

## 6. Estimated Uplift

### Methodology
`Projected Rate = Current Pass Rate + (Rows Fixed / Total Rows)`
Baseline Agent Response: **50%** (5/10)

Rows eligible for Agent Response uplift (confirmed agent failures → TN):
- **Row 4** (agent query scope fix)
- **Row 5** (disambiguation fix)
- **Row 7** (confirmation gate removal)
- **Row 8** (disambiguation fix)
- **Row 9** (knowledge infrastructure)

Rows 2 and 6 are **false positives** — evaluator recalibration will correct the score downward for those rows (from passing to failing), but this reflects measurement improvement, not agent regression. Tracked separately below.

### Agent Response Scenarios

| Scenario | Rows Fixed | Projected Agent Response | Notes |
|---|---|---|---:|
| **Conservative** | 7, 9 (cleanest single-fix changes) | **70%** (+20pp) | Update instruction + knowledge infra |
| **Base** | 5, 7, 8, 9 (disambiguation + confirmation + knowledge) | **90%** (+40pp) | Requires dedup or auto-select rule |
| **Aggressive** | 4, 5, 7, 8, 9 (all TN) | **100%** (+50pp) | Includes query scope fix |

### Evaluator Recalibration Impact (Tracked Separately)

If rows 2 and 6 are correctly reclassified as FAILED by evaluator rubric updates, the **baseline drops to 30%** (3/10). Agent fixes then yield:

| Scenario | Agent Response After Recalibration |
|---|---|
| Conservative | 50% |
| Base | 70% |
| Aggressive | 80% |

> **Recommendation:** Implement agent fixes first (P1), then recalibrate the evaluator. This ordering avoids a misleading dip in baseline metrics.

### Action Pass Rate Scenarios

| Scenario | Rows Fixed | Projected Action Rate |
|---|---|---|
| Conservative | 7, 9 | 70% |
| Base | 5, 7, 8, 9 | 90% |
| Aggressive | 4, 5, 7, 8, 9 | 100% |

---

## 7. Appendix

### Appendix A — Test Environment

| Field | Value |
|---|---|
| Org alias | `storm-d3a7a31f2f733b` |
| Username | `storm.d3a7a31f2f733b@salesforce.com` |
| Org ID | `00DWt000006GwkXMAS` |
| Agent Bot ID | `0XxWt0000007HTxKAM` |
| Planner ID | `16jWt0000004iAXIAY` |
| xkD Plugin ID | `179Wt0000005xkDIAQ` (GeneralCRM) |
| xkE Plugin ID | `179Wt0000005xkEIAQ` (OOTBSingleRecordSummary) |
| Test run date | 2026-03-03 |
| Report date | 2026-03-04 |

---

### Appendix B — SOQL Queries and Results

All queries run against `storm-d3a7a31f2f733b` via Salesforce MCP.

---

**B1. Agent identity**
```sql
SELECT Id, DeveloperName, Description FROM BotDefinition
```
> 13 bot records returned. Target: `Copilot_for_Salesforce` (ID: `0XxWt0000007HTxKAM`), Description: "An AI assistant for in-org business tasks."

---

**B2. All GenAiPluginDefinition records**
```sql
SELECT Id, DeveloperName, Description FROM GenAiPluginDefinition ORDER BY DeveloperName
```
> 30 records returned. Records relevant to target agent:
> - `GeneralCRM_16jWt0000004iAX` (ID: `179Wt0000005xkDIAQ`) — "Engages and interacts with the user about any request that could be CRM data related."
> - `OOTBSingleRecordSummary_16jWt0000004iAX` (ID: `179Wt0000005xkEIAQ`) — "Use this topic when the user is requesting to summarize a single record without any additional instructions or specific filtering instructions."
> - No `AnswerQuestionsWithKnowledge` standalone plugin found (0 results when filtered by DeveloperName).

---

**B3. GenAiPlannerDefinition**
```sql
SELECT Id, DeveloperName, Description FROM GenAiPlannerDefinition
```
> 8 records. Target: `EmployeeCopilotPlanner` (ID: `16jWt0000004iAXIAY`), Description: "An AI assistant for in-org business tasks."

---

**B4. GenAiPluginInstructionDef for GeneralCRM**
```sql
SELECT Id, DeveloperName, MasterLabel, Description, SortOrder
FROM GenAiPluginInstructionDef
WHERE GenAiPluginDefinitionId = '179Wt0000005xkDIAQ'
ORDER BY SortOrder
```
> 15 instruction records. Key instructions:
>
> | SortOrder | MasterLabel | Key Content |
> |---|---|---|
> | 2 | proceed-with-action | "Do not declare your intent — Just fetch the data." |
> | 4 | identify-record | "When only the name of a record is mentioned, you MUST call IdentifyRecordByName." |
> | 5 | query-records | "Always call QueryRecords & QueryRecordsWithAggregate passing plain natural language English." |
> | 6 | summary0 | "When a user asks for a summary or overview, use GetRecordDetails first." |
> | 8 | activity-timeline0 | "If the user asks about activities you must call GetActivitiesTimeline." |
> | 12 | draft-or-revise-email | "Always use DraftOrReviseEmail when asked to generate or revise an email." |
> | 13 | update-record | "ExtractRecordFieldsAndValuesFromUserInput must be called prior to UpdateRecordFields." |
> | 15 | answer-questions | "User questions which can be answered by knowledge articles or documents." |
>
> **Gap confirmed:** No instruction addresses multi-match disambiguation resolution or confirmation suppression for updates.

---

**B5. Xavier Acme CRM check**
```sql
SELECT Id, Name, Phone FROM Contact WHERE Name LIKE '%Xavier Acme%'
SELECT Id, Name FROM User WHERE Name LIKE '%Xavier Acme%' AND IsActive = true
```
> **Contact:** 1 record — `Xavier Acme` (`003Wt00000JnsPJIAZ`, Phone: `(794) 555-0153`, Email: `xavier.acme@example.com`)
> **User:** 2 active records — `Xavier Acme` (`005Wt000003MJ9GIAW`) and `Xavier Acme` (`005Wt000003MJArIAO`)
> **Total: 3 records** sharing the same name across Contact and User objects.

---

**B6. Paul Partner CRM check**
```sql
SELECT Id, Name, Email FROM Contact WHERE Name LIKE '%Paul Partner%'
SELECT Id, Name FROM User WHERE Name LIKE '%Paul Partner%' AND IsActive = true
```
> **Contact:** 1 record — `Paul Partner` (`003Wt00000JnsPKIAZ`, Email: `ppartner@example.com`)
> **User:** 1 active record — `Paul Partner` (`005Wt000003MJ9lIAG`)
> **Total: 2 records** across Contact and User objects.

---

**B7. James Barker lead check**
```sql
SELECT Id, Name, Status FROM Lead WHERE Name LIKE '%James Barker%'
```
> 1 record: `James Barker` (`00QWt000007oZubMAE`, Status: `New`). Lead exists and is a valid update target.

---

**B8. New leads count**
```sql
SELECT COUNT() FROM Lead WHERE Status = 'New'
```
> **Count: 190** new leads. Expected answer in test case was "2" — evaluator expected value is incorrect.

---

**B9. DataKnowledgeSpace**
```sql
SELECT Id, Name FROM DataKnowledgeSpace
```
> **0 records.** No knowledge space configured in this org. This is the root infrastructure gap for row 9.

---

**B10. AnswerQuestionsWithKnowledge action check**
```sql
SELECT Id, DeveloperName FROM GenAiPluginDefinition WHERE DeveloperName = 'AnswerQuestionsWithKnowledge'
```
> **0 records.** No standalone AnswerQuestionsWithKnowledge action deployed. The action invoked in row 9 (`AnswerQuestionsWithKnowledge_179Wt0000005xkD`) is an internal capability of the GeneralCRM topic plugin, not a separate deployed action.

---

*Report generated: 2026-03-04 14:29 | Tool: Agentforce Testing Analysis Skill v1*
