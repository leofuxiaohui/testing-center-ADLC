# Agentforce Testing Analysis Report
**Test file:** `3-3-CRM-05useUI10testcases_2026-03-03_2155.csv`
**Report generated:** 2026-03-04 15:08
**Agent:** Copilot for Salesforce (`Copilot_for_Salesforce`) · Bot ID `0XxWt0000007HTxKAM` · Planner `EmployeeCopilotPlanner` (`16jWt0000004iAXIAY`)

---

## 1. Executive Summary

10 test cases executed against the `GeneralCRM` and `OOTBSingleRecordSummary` topics. **Agent Response pass rate: 50% (5/10).** Action pass rate is also 50%, driven primarily by a missing disambiguation auto-select rule that halts the action chain whenever a name resolves to multiple records. A missing knowledge space completely blocks the `AnswerQuestionsWithKnowledge` action. Four rows have evaluator calibration issues that distort the raw pass rates.

**Top three remediation targets:**
1. 🔴 Add a cross-object disambiguation rule in `GenAiPluginInstructionDef` for `GeneralCRM` (fixes rows 1, 4, 7 — currently blocks 3 action chains).
2. 🔴 Create a `DataKnowledgeSpace` and index knowledge articles (fixes row 8 — currently completely breaks knowledge queries).
3. 🔴 Investigate and fix `UpdateRecordFields` confirmation-loop behavior for `GeneralCRM` (fixes row 6).

Plus four evaluator calibration corrections tracked separately.

---

## 2. Metrics

### 2.1 Pass Rates

| Dimension | Passed | Failed | Pass Rate |
|---|---|---|---|
| **Agent Response** (primary) | 5 | 5 | **50%** |
| Topic | 9 | 1 | 90% |
| Action | 5 | 5 | 50% |

### 2.2 Latency Summary (`Output Latency Milliseconds`)

| Stat | Value |
|---|---|
| Min | 2,442 ms |
| Median | 7,725 ms |
| Max | 13,712 ms |

> **Note:** Row 8 (return policy) had the lowest latency at 2,442 ms — consistent with a fast failure where the agent immediately reported no knowledge access rather than performing a retrieval attempt. Row 9 (Acme Partners details) had the highest at 13,712 ms.

### 2.3 Row-Level Status Summary

| # | Utterance (abbreviated) | Action | Topic | Agent Response |
|---|---|---|---|---|
| 1 | Update Xavier Acme phone | ✗ | ✓ | ✓ (5) |
| 2 | Summarize Datanet opportunity | ✓ | ✓ | ✓ (5) |
| 3 | How many new leads? | ✓ | ✓ | ✗ (0) |
| 4 | Draft email to Paul Partner | ✗ | ✓ | ✗ (2) |
| 5 | Details for XPower opportunity | ✗ | ✗ | ✓ (5) |
| 6 | Update James Barker lead status | ✗ | ✓ | ✗ (2) |
| 7 | Recent activities for Xavier Acme | ✗ | ✓ | ✗ (2) |
| 8 | Company return policy | ✓ | ✓ | ✗ (0) |
| 9 | Details for Acme Partners | ✓ | ✓ | ✓ (5) |
| 10 | Summarize lead Assa Barak | ✓ | ✓ | ✓ (3) |

---

## 3. Error Analysis — Failures Grouped by Root Cause

### 3A. Data Ambiguity / Entity Resolution + Agent Configuration Gap
**Rows: 1 (partial), 4, 7**

All three share the same pattern: the agent's `IdentifyRecordByName` step finds multiple records across object types for the same name and presents a disambiguation prompt, halting the action chain. No auto-select rule is in place to prefer one object type or the canonical record for CRM write/read operations.

- **Xavier Acme** (rows 1, 7): 1 Contact + 2 Users = 3 records total. Agent reports "two records" (possibly querying only one object type per lookup).
- **Paul Partner** (row 4): 1 Contact + 1 User = 2 records.

### 3B. Knowledge Gap — Infrastructure
**Row: 8**

`AnswerQuestionsWithKnowledge` was invoked but immediately failed. `DataKnowledgeSpace` has 0 records — no knowledge space is configured. `KnowledgeArticle` objects exist (5+ records confirmed) but are not connected to any Data Cloud knowledge space. The agent has nowhere to retrieve knowledge from.

### 3C. Agent Configuration Gap — Topic Boundary Overlap
**Row: 5**

"Can you provide the details for the opportunity XPower - Services - 15K?" routed to `OOTBSingleRecordSummary` and executed `SummarizeRecord` instead of routing to `GeneralCRM` and executing `GetRecordDetails`. Both topics accept single-record queries; the `OOTBSingleRecordSummary` topic boundary is too broad and captures detail requests that should go to `GeneralCRM`.

### 3D. Agent Configuration Gap — UpdateRecordFields Confirmation Loop
**Row: 6**

`IdentifyRecordByName` and `ExtractFieldsAndValuesFromUserInput` ran successfully (James Barker uniquely identified, field/value extracted), but `UpdateRecordFields` was not executed. Instead, the agent asked "Do you want me to update James Barker's lead status to 'Contacted'?" — a confirmation request not in the expected flow. The `GeneralCRM` topic instructions or action wiring appears to require explicit user confirmation before committing writes.

### 3E. Evaluator Configuration Gap
**Rows: 1, 3, 5, 10** (tracked separately — do not contribute to Agent Response uplift estimates)

| Row | Issue |
|---|---|
| 1 (Xavier Acme phone) | Evaluator scored SUCCESS (5) for a disambiguation response that left the task incomplete. Rubric should penalize non-completion of the requested update. |
| 3 (New leads count) | Agent correctly reported 0 leads created this year (CRM confirms: 377 total, 0 this year). Expected response of "2 new leads" is stale/incorrect. Recalibrate expected response. |
| 5 (XPower details) | Evaluator scored Outcome SUCCESS (5) despite Action FAILED + Topic FAILED. Wrong topic and wrong action executed; evaluator accepted the summary output as equivalent to a details fetch. Rubric should require correct action execution for pass. |
| 10 (Assa Barak summary) | Evaluator scored SUCCESS (3) but Completeness FAIL. "No Qualification Result found" is technically accurate (lead has Status=New with no qualification data) but is not a full summary. Rubric should require at minimum Name, Status, Company in summary output. |

---

## 4. Root Cause Deep Triage

### T-01: Disambiguation halts action chain — Xavier Acme (Phone Update)

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `IdentifyRecordByName → ExtractFieldsAndValuesFromUserInput → UpdateRecordFields` | `IdentifyRecordByName` ✗ |
| Agent Response | `"Xavier Acme's phone number has been updated to (123) 456-7890."` | `"I found two records for Xavier Acme. Could you confirm which one you'd like to update?"` |
| Root Cause | — | `Data Ambiguity / Entity Resolution` + `Agent Configuration Gap` (no cross-object auto-select rule) |

**Utterance:** "Please update Xavier Acme's phone number to (123) 456-7890."

**Instruction evidence:** `GenAiPluginInstructionDef` has 15 instruction records for `GeneralCRM_16jWt0000004iAX` (field content not queryable via SOQL). No canonical disambiguation rule is confirmed to exist in those instructions.

**CRM ground truth — Xavier Acme:**

| Object | Id | Name | Email |
|---|---|---|---|
| Contact | 003Wt00000JnsPJIAZ | Xavier Acme | xavier.acme@example.com |
| User | 005Wt000003MJ9GIAW | Xavier Acme | noreply@example.com |
| User | 005Wt000003MJArIAO | Xavier Acme | noreply@example.com |

3 records total across objects. For a phone update, the Contact record is the canonical target; the two User records are internal system users with placeholder emails, not external contacts. The agent surfaced "two records" (likely finding the two User records in one lookup) and stopped.

**Proposed fix:** Add a disambiguation instruction to `GenAiPluginInstructionDef` scoped to the `IdentifyRecordByName` action within `GeneralCRM`: for name searches involving CRM write operations (UpdateRecordFields), prefer Contact over User; if multiple Contact records match, then prompt. Also note that the two User records with `noreply@example.com` may be duplicates that should be deactivated or merged.

**Root causes:**
- `Data Ambiguity / Entity Resolution` — 3 records across Contact + User for "Xavier Acme"
- `Agent Configuration Gap` — no auto-select rule to prefer Contact for update operations
- `Evaluator Configuration Gap` — Outcome scored SUCCESS (5) for an incomplete task

---

### T-02: New leads count — Agent correct, expected answer stale

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `QueryRecordsWithAggregate` | `QueryRecordsWithAggregate` ✓ |
| Agent Response | `"We currently have 2 new leads."` | `"It seems there are no new leads created this year. Let me know if you need anything else!\n0"` |
| Root Cause | — | `Evaluator Configuration Gap` — expected response is incorrect; agent answer is factually accurate |

**Utterance:** "How many new leads do we have?"

**CRM lead counts (two-count check):**

| Query | Count |
|---|---|
| `SELECT COUNT() FROM Lead` (all-time) | **377** |
| `SELECT COUNT() FROM Lead WHERE CreatedDate = THIS_YEAR` (2026 YTD) | **0** |

**Analysis:** The agent queried `THIS_YEAR` and correctly returned 0. The expected response of "2 new leads" does not match current CRM data — 377 leads exist all-time but none were created in 2026. The expected answer was likely set against a different dataset or time filter (perhaps a previous sandbox state or a different date range).

**Proposed fix:** Update the expected response in the test case to reflect actual current data: `"It seems there are no new leads created this year."` If the intent was to test a count of leads in a specific status (e.g., Status = 'New'), the utterance and expected response should be clarified accordingly.

**Root causes:**
- `Evaluator Configuration Gap` — expected response contains stale/incorrect data; agent answer is correct

---

### T-03: Disambiguation halts action chain — Paul Partner (Email Draft)

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `IdentifyRecordByName → DraftOrReviseEmail` | `IdentifyRecordByName` ✗ |
| Agent Response | `"An email draft for Paul Partner about the new product launch has been created."` | `"I found two records for Paul Partner. Please select the correct one to proceed."` |
| Root Cause | — | `Data Ambiguity / Entity Resolution` + `Agent Configuration Gap` (no cross-object auto-select rule) |

**Utterance:** "Please draft an email to Paul Partner about the new product launch."

**CRM ground truth — Paul Partner:**

| Object | Id | Name | Email |
|---|---|---|---|
| Contact | 003Wt00000JnsPKIAZ | Paul Partner | ppartner@example.com |
| User | 005Wt000003MJ9lIAG | Paul Partner | noreply@example.com |

2 records across objects. For email drafting, the Contact (ppartner@example.com) is the correct target — the User's `noreply@example.com` is a system placeholder.

**Proposed fix:** Same disambiguation rule as T-01: for email drafting operations, prefer Contact records. Add explicit instruction in `GenAiPluginInstructionDef` for `DraftOrReviseEmail` action: when both Contact and User match a name, select Contact; only prompt user if multiple Contact records match.

**Root causes:**
- `Data Ambiguity / Entity Resolution` — 2 records across Contact + User for "Paul Partner"
- `Agent Configuration Gap` — no auto-select rule to prefer Contact for email operations

---

### T-04: Topic boundary overlap — XPower opportunity (Details vs. Summary)

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `OOTBSingleRecordSummary` ✗ |
| Action | `IdentifyRecordByName → GetRecordDetails` | `IdentifyRecordByName → SummarizeRecord` ✗ |
| Agent Response | `"Here are the details for the opportunity XPower - Services - 15K."` | `"Here are the details for the opportunity you requested. Let me know if you need further assistance!\nSummary for XPower - Services - 15K The deal is in the Qualification stage with an amount of $15,000..."` |
| Root Cause | — | `Agent Configuration Gap` — topic boundary overlap; OOTBSingleRecordSummary captured a details request |

**Utterance:** "Can you provide the details for the opportunity XPower - Services - 15K?"

**Topic boundary evidence:**
- `OOTBSingleRecordSummary` description: *"when the user is requesting to summarize a single record without any additional instructions or specific filtering instructions"*
- `GeneralCRM` description: *"identify and summarize records, answer queries, aggregate data, find and query objects, update records, or drafting and refining emails"*

The word "details" should map to `GetRecordDetails` under `GeneralCRM`. However, `OOTBSingleRecordSummary`'s broad boundary ("any single record request without additional instructions") captured the utterance first. The agent delivered a SummarizeRecord output, which the evaluator accepted — masking the mismatch.

**Proposed fix:** Tighten `OOTBSingleRecordSummary` description and planner instructions to only trigger on explicit summary-intent language ("summarize", "give me a summary of"). Utterances using "details", "information", "tell me about" should route to `GeneralCRM`.

**Root causes:**
- `Agent Configuration Gap` — `OOTBSingleRecordSummary` topic boundary too broad; captures detail requests
- `Evaluator Configuration Gap` — Outcome SUCCESS (5) despite Action FAILED + Topic FAILED; rubric should require action-level accuracy for detail-fetch tests

---

### T-05: UpdateRecordFields confirmation loop — James Barker lead status

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `IdentifyRecordByName → ExtractFieldsAndValuesFromUserInput → UpdateRecordFields` | `IdentifyRecordByName → ExtractFieldsAndValuesFromUserInput` ✗ |
| Agent Response | `"James Barker's lead status has been updated to 'Contacted'."` | `"Do you want me to update James Barker's lead status to 'Contacted'?"` |
| Root Cause | — | `Agent Configuration Gap` — UpdateRecordFields requires implicit confirmation; action chain stalled before write |

**Utterance:** "Please change James Barker's lead status to 'Contacted'."

**CRM ground truth — James Barker:**

| Object | Id | Name | Status | Company |
|---|---|---|---|---|
| Lead | 00QWt000007oZubMAE | James Barker | New | Test |

1 record — uniquely identified. No disambiguation issue. `IdentifyRecordByName` and `ExtractFieldsAndValuesFromUserInput` ran successfully. The agent correctly identified the record and extracted `{LeadStatus: 'Contacted'}`. `UpdateRecordFields` was not invoked; instead the agent asked for confirmation.

**Analysis:** The `GeneralCRM` topic instructions (15 `GenAiPluginInstructionDef` records, content not queryable) likely contain a confirmation step for write operations, or the `UpdateRecordFields` action itself is configured with a confirmation prompt. The test expects direct execution without a confirmation round-trip.

**Proposed fix:** Review `GenAiPluginInstructionDef` instructions for `GeneralCRM` in the Setup UI. If there is a "confirm before update" instruction, evaluate whether it is needed for all update types or can be scoped to high-risk field changes only. For standard field updates like status changes, consider removing the confirmation step or configuring it to bypass for single unambiguous records.

**Root causes:**
- `Agent Configuration Gap` — `UpdateRecordFields` requires or triggers a confirmation step before executing the write; topic instructions should be revised to allow direct execution for unambiguous single-record updates

---

### T-06: Disambiguation halts action chain — Xavier Acme (Activities)

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `IdentifyRecordByName → GetActivitiesTimeline` | `IdentifyRecordByName` ✗ |
| Agent Response | `"Here are the recent activities for Xavier Acme."` | `"I found two records for 'Xavier Acme'. Please select the one you're referring to."` |
| Root Cause | — | `Data Ambiguity / Entity Resolution` + `Agent Configuration Gap` (no cross-object auto-select rule) |

**Utterance:** "What are the recent activities for Xavier Acme?"

**CRM ground truth:** Same as T-01 — 1 Contact + 2 Users (see T-01 table). Same disambiguation failure.

**Proposed fix:** Same as T-01 — add cross-object preference rule for Contact in `GenAiPluginInstructionDef`. This fix also resolves T-01 and T-03 patterns when applied at the topic level.

**Root causes:**
- `Data Ambiguity / Entity Resolution` — 3 records across objects for "Xavier Acme"
- `Agent Configuration Gap` — no auto-select rule for read operations

---

### T-07: Knowledge infrastructure missing — Return policy

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `AnswerQuestionsWithKnowledge` | `AnswerQuestionsWithKnowledge` ✓ |
| Agent Response | `"The company's return policy is as follows: [details]."` | `"It seems I don't have access to the company's knowledge base to provide details about the return policy. You might want to check your company's official website or contact customer support for accurate information. Let me know if there's anything else I can assist you with!"` |
| Root Cause | — | `Knowledge Gap — Infrastructure` — no DataKnowledgeSpace configured; AnswerQuestionsWithKnowledge has no knowledge source |

**Utterance:** "What is the company's return policy?"

**Knowledge infrastructure check:**

| Check | Result |
|---|---|
| `SELECT Id, Name FROM DataKnowledgeSpace` | **0 records — none configured** |
| `SELECT Id, DeveloperName FROM GenAiPluginDefinition WHERE DeveloperName = 'AnswerQuestionsWithKnowledge'` | 0 results (it's a standard action within GeneralCRM, not a topic record) |
| `SELECT Id FROM KnowledgeArticle LIMIT 5` | **5+ records exist** |

The `AnswerQuestionsWithKnowledge` action was correctly invoked (Action SUCCESS), but the agent immediately reported no knowledge access. The action has nowhere to query: there is no `DataKnowledgeSpace` to connect knowledge articles to Data Cloud. `KnowledgeArticle` records exist in the org but are not indexed.

**Important:** Per the triage protocol — the `KnowledgeArticle` records with `PublishStatus = 'Online'` (field not queryable in this org's schema) do not guarantee Data Cloud indexing. Even if articles are published, the absence of any `DataKnowledgeSpace` record means they cannot be reached by `AnswerQuestionsWithKnowledge`. This is a `Knowledge Gap — Infrastructure` issue, not a content gap.

**Proposed fix:**
1. Create a `DataKnowledgeSpace` record in Salesforce Setup → Data Cloud Knowledge.
2. Connect existing `KnowledgeArticle` records by creating `DataKnowledgeSrcFileRef` records linking them to the new space.
3. Re-trigger indexing and verify `DataKnowledgeSrcFileRef.Status` = Active before re-testing.

**Root causes:**
- `Knowledge Gap — Infrastructure` — no `DataKnowledgeSpace` configured; `KnowledgeArticle` records exist but are not connected to Data Cloud

---

### T-08: Assa Barak lead summary — Incomplete response

| Field | Expected | Actual |
|---|---|---|
| Topic | `OOTBSingleRecordSummary` | `OOTBSingleRecordSummary` ✓ |
| Action | `IdentifyRecordByName → SummarizeRecord` | `IdentifyObjectByName → IdentifyRecordByName → SummarizeRecord` ✓ |
| Agent Response | `"Here is the summary for the lead Assa Barak."` | `"Here's the summary for the lead Assa Barak.\nNo Qualification Result found on the record."` |
| Root Cause | — | `Evaluator Configuration Gap` — expected response implies full summary; agent response is technically accurate for a lead with no qualification data |

**Utterance:** "Can you give me a summary of the lead Assa Barak?"

**CRM ground truth — Assa Barak:**

| Object | Id | Name | Status | Company |
|---|---|---|---|---|
| Lead | 00QWt000007oZucMAE | Assa Barak | New | Salesforce Demo2 |

1 record — uniquely identified. The lead has Status=New and Company=Salesforce Demo2 but the agent only reported "No Qualification Result found." This is technically accurate if the lead record's qualification result field is empty, but a full summary should include at minimum Name, Status, and Company.

**Analysis:** The evaluator scored Outcome SUCCESS (3) despite Completeness FAIL. The expected response is under-specified — it only states "Here is the summary" without listing required fields. Two possible root causes: (a) the `SummarizeRecord` action returned only the qualification result field and nothing else (agent configuration), or (b) the evaluator rubric does not specify minimum required fields.

**Proposed fix:** Update the expected response in the test case to include the minimum fields that should appear in a lead summary (e.g., Name, Status, Company, Lead Source). If the `SummarizeRecord` action is only returning qualification result, review whether the OOTB summary template includes all standard lead fields.

**Root causes:**
- `Evaluator Configuration Gap` — expected response under-specified; evaluator accepted partial summary as passing despite Completeness FAIL

---

## 5. Recommended Fixes

### 🔴 P1 — Agent Configuration Gap: Cross-object disambiguation rule

**Target:** `GenAiPluginInstructionDef` records for `GeneralCRM_16jWt0000004iAX` (topic `179Wt0000005xkDIAQ`)

Add a disambiguation instruction scoped to `IdentifyRecordByName`:
- For CRM operations (read or write), when a name matches records across multiple object types, prefer **Contact** over User/Lead unless the utterance specifically references an internal user or employee.
- Only prompt the user to disambiguate if multiple **Contact** records match, or if no Contact matches and multiple records exist within the same object type.

**Rows fixed:** 1 (partially — avoids halt), 4, 7
**Confidence:** High — CRM ground truth confirms Contact is the canonical target in all three cases.

Also investigate deactivating or merging the two duplicate Xavier Acme User records (both with `noreply@example.com`):
- `005Wt000003MJ9GIAW`
- `005Wt000003MJArIAO`

---

### 🔴 P1 — Agent Configuration Gap: UpdateRecordFields confirmation step

**Target:** `GenAiPluginInstructionDef` instructions for `GeneralCRM_16jWt0000004iAX` (review in Setup UI)

Identify and remove or scope the confirmation step that prevents `UpdateRecordFields` from executing on single unambiguous records. Options:
- Remove the confirmation instruction entirely for standard field updates (status, phone, etc.).
- Keep confirmation only for high-risk operations (e.g., record deletion, bulk updates).

**Rows fixed:** 6
**Confidence:** High — James Barker uniquely identified, field/value correctly extracted; only UpdateRecordFields stalled.

---

### 🔴 P1 — Knowledge Gap — Infrastructure: Create DataKnowledgeSpace

**Target:** Salesforce Setup → Data Cloud → Knowledge

Steps:
1. Create a new `DataKnowledgeSpace` record.
2. Create `DataKnowledgeSrcFileRef` records for each relevant `KnowledgeArticle` to index them into the space.
3. Verify indexing completes (check `DataKnowledgeSrcFileRef.Status` = Active).
4. Confirm `AnswerQuestionsWithKnowledge` action is associated with the new knowledge space in the `GeneralCRM` topic configuration.

**Rows fixed:** 8
**Confidence:** High — DataKnowledgeSpace is confirmed empty; KnowledgeArticle records exist and are ready to be indexed.

---

### 🔴 P1 — Agent Configuration Gap: OOTBSingleRecordSummary topic boundary

**Target:** `GenAiPlannerDefinition` boundary instructions for `EmployeeCopilotPlanner` (`16jWt0000004iAXIAY`)

Tighten `OOTBSingleRecordSummary` to only activate for explicit summary-intent language. Add boundary instruction: "Only use this topic when the user explicitly requests a summary (using words like 'summarize', 'give me a summary', 'summary of'). Requests using 'details', 'information about', 'tell me about', or 'provide details' should route to GeneralCRM."

**Rows fixed:** 5
**Confidence:** High — topic boundary overlap confirmed via GenAiPluginDefinition descriptions.

---

### 🟢 P3 — Evaluator Configuration Gap: Test case corrections

| Row | Current Expected | Corrected Expected / Action |
|---|---|---|
| 3 (new leads) | "We currently have 2 new leads." | Update to "There are no new leads created this year." (CRM: 0 leads YTD out of 377 total) |
| 1 (Xavier Acme phone) | Agent Response scored SUCCESS (5) for incomplete task | Recalibrate rubric: disambiguation response without task completion should not score above 2 |
| 5 (XPower details) | Outcome SUCCESS (5) despite Action FAILED + Topic FAILED | Add rubric criterion: correct action chain execution required for full score on details-fetch tests |
| 10 (Assa Barak summary) | Outcome SUCCESS (3) despite Completeness FAIL | Update expected response to list minimum required fields; add rubric criterion for minimum field inclusion |

---

## 6. Estimated Uplift

### 6.1 Confirmed Agent Failures → Agent Response Uplift

Current Agent Response pass rate: **5/10 = 50%**

Rows with confirmed agent failures (evaluator correctly failed these):

| Row | Root Cause | Fix |
|---|---|---|
| 4 (Paul Partner email) | Data Ambiguity + Agent Config | Disambiguation rule |
| 6 (James Barker status) | Agent Config | Remove confirmation step |
| 7 (Xavier Acme activities) | Data Ambiguity + Agent Config | Disambiguation rule |
| 8 (Return policy) | Knowledge Infrastructure | Create DataKnowledgeSpace |

Additionally, row 5 (XPower details) is currently PASSING but represents a confirmed agent failure (wrong topic + wrong action). Fixing the topic boundary overlap will cause this row to pass correctly; it may also temporarily reduce the raw pass count if rubric is recalibrated simultaneously.

| Scenario | Rows Fixed | Projected Agent Response Rate |
|---|---|---|
| Conservative (1 of 4) | 1 | 6/10 = **60%** |
| Base (3 of 4) | 3 | 8/10 = **80%** |
| Aggressive (all 4) | 4 | 9/10 = **90%** |

> Cap: 100%. Base scenario assumes disambiguation rule + DataKnowledgeSpace fixes deploy successfully; aggressive adds the UpdateRecordFields fix.

### 6.2 Evaluator Recalibration (Tracked Separately)

These rows are currently distorting the raw 50% baseline and should not be counted in the Agent Response uplift calculation:

| Row | Current | After Recalibration | Net |
|---|---|---|---|
| 1 (Xavier Acme phone) | SUCCESS (evaluator too lenient) | → FAILED (task not completed) | −1 |
| 3 (new leads) | FAILED (evaluator wrong) | → SUCCESS (agent was correct) | +1 |
| 5 (XPower details) | SUCCESS (evaluator too lenient) | → FAILED (wrong action) | −1 |
| 10 (Assa Barak) | SUCCESS / weak | Borderline; rubric update needed | 0 |

**Recalibrated true baseline:** 4/10 = **40%** (rows 1 and 5 reclassified as failures, row 3 as pass).
**Recalibrated target after all fixes:** 9/10 = **90%** (same aggressive ceiling — agent fixes apply equally to both baselines).

---

## 7. Appendix — SOQL Queries and Results

| Query | Result |
|---|---|
| `SELECT Id, DeveloperName, Description FROM BotDefinition` | 13 bots; `Copilot_for_Salesforce` (`0XxWt0000007HTxKAM`) confirmed |
| `SELECT Id, DeveloperName, Description FROM GenAiPlannerDefinition` | 8 planners; `EmployeeCopilotPlanner` (`16jWt0000004iAXIAY`) confirmed |
| `SELECT Id, DeveloperName, Description FROM GenAiPluginDefinition ORDER BY DeveloperName` | 30 topics; `GeneralCRM_16jWt0000004iAX` (`179Wt0000005xkDIAQ`) + `OOTBSingleRecordSummary_16jWt0000004iAX` (`179Wt0000005xkEIAQ`) confirmed for `EmployeeCopilotPlanner` |
| `SELECT Id, GenAiPluginDefinitionId FROM GenAiPluginInstructionDef WHERE GenAiPluginDefinitionId = '179Wt0000005xkDIAQ'` | 15 instruction records for GeneralCRM; field content not queryable via SOQL |
| `SELECT Id, Name FROM DataKnowledgeSpace` | **0 records — none configured** |
| `SELECT Id, DeveloperName FROM GenAiPluginDefinition WHERE DeveloperName = 'AnswerQuestionsWithKnowledge'` | 0 results (standard action, not a topic record) |
| `SELECT Id FROM KnowledgeArticle LIMIT 5` | 5 records returned (`kA0Wt...`); `Title` and `PublishStatus` fields not available on this object |
| `SELECT Id, Name, Email FROM Contact WHERE Name = 'Xavier Acme'` | 1 Contact: `003Wt00000JnsPJIAZ`, xavier.acme@example.com |
| `SELECT Id, Name, Email FROM User WHERE Name = 'Xavier Acme' AND IsActive = true` | 2 Users: `005Wt000003MJ9GIAW`, `005Wt000003MJArIAO` (both noreply@example.com) |
| `SELECT Id, Name, Email FROM Contact WHERE Name = 'Paul Partner'` | 1 Contact: `003Wt00000JnsPKIAZ`, ppartner@example.com |
| `SELECT Id, Name, Email FROM User WHERE Name = 'Paul Partner' AND IsActive = true` | 1 User: `005Wt000003MJ9lIAG`, noreply@example.com |
| `SELECT COUNT() FROM Lead` | **377** (total all-time) |
| `SELECT COUNT() FROM Lead WHERE CreatedDate = THIS_YEAR` | **0** (none created in 2026 YTD) |
| `SELECT Id, FirstName, LastName, Status, Company FROM Lead WHERE Name = 'James Barker'` | 1 Lead: `00QWt000007oZubMAE`, Status=New, Company=Test |
| `SELECT Id, FirstName, LastName, Status, Company FROM Lead WHERE Name = 'Assa Barak'` | 1 Lead: `00QWt000007oZucMAE`, Status=New, Company=Salesforce Demo2 |

**Schema corrections noted during triage:**
- `BotDefinition.Status` — does not exist (removed from query)
- `DataKnowledgeSpace.Status` — does not exist (removed from query)
- `KnowledgeArticle.Title` — does not exist on this object
- `KnowledgeArticle.PublishStatus` — does not exist on this object
- `GenAiPluginInstructionDef.Instruction` — does not exist (field content not queryable)
