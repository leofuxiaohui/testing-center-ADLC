# Agentforce Test Analysis Report
**Test suite:** 3-3-CRM-05useUI10testcases
**CSV:** `3-3-CRM-05useUI10testcases_2026-03-03_2155.csv`
**Agent:** Copilot for Salesforce (`Copilot_for_Salesforce`, Bot ID: `0XxWt0000007HTxKAM`)
**Planner:** `EmployeeCopilotPlanner` (`16jWt0000004iAXIAY`)
**Org:** `storm-d3a7a31f2f733b` (`storm.d3a7a31f2f733b@salesforce.com`)
**Report generated:** 2026-03-04 15:42

---

## 1. Executive Summary

10 test cases were run against the Copilot for Salesforce agent. **Agent Response pass rate is 50% (5/10)**, with five distinct root cause categories identified across seven failing or disputed rows.

The three primary failure drivers are:

1. **Data Ambiguity / Entity Resolution** — Three test cases (rows 1, 4, 7) fail because the `IdentifyRecordByName` action returns multiple matching records (Contact + User) and no disambiguation instruction tells the agent which to prefer. The agent halts the action chain and prompts the user instead of proceeding.
2. **Knowledge Gap — Infrastructure** — One test case (row 8) fails because no `DataKnowledgeSpace` is configured in the org. Relevant knowledge articles exist and are published (e.g., "What's your return policy?") but are not indexed in any knowledge space, so `AnswerQuestionsWithKnowledge` returns nothing.
3. **Agent Configuration Gap** — Two test cases (rows 5, 6) fail due to (a) topic-boundary overlap between `GeneralCRM` and `OOTBSingleRecordSummary` causing wrong topic routing for "details" requests, and (b) a missing instruction to proceed with `UpdateRecordFields` after field extraction without prompting for additional confirmation.

One test case (row 3) is an **Evaluator Configuration Gap** — the agent's answer is correct but the expected response is stale.

Rows 1 and 5 have partial failures (Action/Topic FAILED, Agent Response SUCCESS) — they are tracked as real configuration issues but do not contribute negatively to the primary Agent Response metric.

---

## 2. Metrics

### 2.1 Pass Rates

| Dimension | Passed | Total | Rate |
|---|---|---|---|
| **Agent Response** (primary) | 5 | 10 | **50%** |
| Topic | 9 | 10 | 90% |
| Action | 5 | 10 | 50% |

### 2.2 Latency Summary (Output Latency Milliseconds)

| Stat | Value |
|---|---|
| Min | 2,442 ms |
| Median | 7,724 ms |
| Max | 13,712 ms |

> Row 10 (Acme Partners details) recorded 13,712 ms — the only row exceeding 10,000 ms. Run Status was `Completed`, so no platform failure, but latency warrants monitoring.

### 2.3 Row-by-Row Status

| # | Utterance (shortened) | Action | Topic | Agent Response | Root Cause |
|---|---|---|---|---|---|
| 1 | Xavier Acme phone update | ✗ FAILED | ✓ SUCCESS | ✓ SUCCESS | Data Ambiguity + Agent Config Gap |
| 2 | Datanet summary | ✓ SUCCESS | ✓ SUCCESS | ✓ SUCCESS | — |
| 3 | How many new leads? | ✓ SUCCESS | ✓ SUCCESS | ✗ FAILED | Evaluator Configuration Gap |
| 4 | Paul Partner email draft | ✗ FAILED | ✓ SUCCESS | ✗ FAILED | Data Ambiguity + Agent Config Gap |
| 5 | XPower details | ✗ FAILED | ✗ FAILED | ✓ SUCCESS | Agent Configuration Gap (topic routing) |
| 6 | James Barker status update | ✗ FAILED | ✓ SUCCESS | ✗ FAILED | Agent Configuration Gap (no auto-proceed) |
| 7 | Xavier Acme activities | ✗ FAILED | ✓ SUCCESS | ✗ FAILED | Data Ambiguity + Agent Config Gap |
| 8 | Return policy | ✓ SUCCESS | ✓ SUCCESS | ✗ FAILED | Knowledge Gap — Infrastructure |
| 9 | Acme Partners details | ✓ SUCCESS | ✓ SUCCESS | ✓ SUCCESS | — |
| 10 | Assa Barak summary | ✓ SUCCESS | ✓ SUCCESS | ✓ SUCCESS | — |

---

## 3. Error Analysis

### 3.1 Data Ambiguity / Entity Resolution (3 rows — rows 1, 4, 7)

The `IdentifyRecordByName` action resolves a person name against multiple object types (Contact, User, Lead, etc.). When multiple records match, the agent has no instruction to auto-select the most contextually appropriate record — it stops and asks the user to choose, breaking the intended action chain.

**Affected utterances:**
- "Please update Xavier Acme's phone number to (123) 456-7890." (row 1)
- "Please draft an email to Paul Partner about the new product launch." (row 4)
- "What are the recent activities for Xavier Acme?" (row 7)

**CRM ground truth:**

*Xavier Acme* — 3 matching records:

| Object | Id | Email |
|---|---|---|
| Contact | 003Wt00000JnsPJIAZ | xavier.acme@example.com |
| User | 005Wt000003MJ9GIAW | noreply@example.com |
| User | 005Wt000003MJArIAO | noreply@example.com |

*Paul Partner* — 2 matching records:

| Object | Id | Email |
|---|---|---|
| Contact | 003Wt00000JnsPKIAZ | ppartner@example.com |
| User | 005Wt000003MJ9lIAG | noreply@example.com |

### 3.2 Knowledge Gap — Infrastructure (1 row — row 8)

`DataKnowledgeSpace` query returns 0 records. No knowledge space is configured in the org. The agent correctly invoked `AnswerQuestionsWithKnowledge` (Action = SUCCESS) but received no content to return, resulting in a fallback message.

Relevant knowledge articles **do exist** in `Knowledge__kav` (see §4 triage for table), but they are not connected to any `DataKnowledgeSpace` and cannot be retrieved.

### 3.3 Agent Configuration Gap — Topic Boundary Overlap (1 row — row 5)

The utterance "Can you provide the **details** for the opportunity XPower - Services - 15K?" was routed to `OOTBSingleRecordSummary` instead of `GeneralCRM`. The `OOTBSingleRecordSummary` topic description includes "when the user is requesting to **summarize** a single record" — the word "details" semantically overlaps with "summary" enough to trigger the wrong topic. The action chain used `SummarizeRecord` instead of `GetRecordDetails`.

The evaluator still passed the response (score 5) because the summary output was useful, but the Action and Topic dimensions both failed.

### 3.4 Agent Configuration Gap — Confirmation-Seeking Before Update (1 row — row 6)

For "Please change James Barker's lead status to 'Contacted'", the agent invoked `IdentifyRecordByName` and `ExtractFieldsAndValuesFromUserInput` correctly, but instead of proceeding to `UpdateRecordFields`, it responded: *"Do you want me to update James Barker's lead status to 'Contacted'?"*

No instruction in `GenAiPluginInstructionDef` explicitly tells the agent to proceed with `UpdateRecordFields` without confirmation after field extraction. `James Barker` was resolved to a single record (no disambiguation issue), so the confirmation-seeking is a behavior gap in the instruction set.

### 3.5 Evaluator Configuration Gap (1 row — row 3)

The expected response for "How many new leads do we have?" is "We currently have 2 new leads." CRM data shows:
- Leads created THIS_YEAR (2026): **0**
- Leads with `Status = 'New'`: **190**
- Total leads all-time: **377**
- Leads created in the last 365 days (LAST_N_DAYS:365): **377**

The agent responded "no new leads created this year" — which is factually correct for 2026. The expected response value of "2" matches none of the actual counts. The test expected response is stale and must be recalibrated.

---

## 4. Root Cause Deep Triage

### 4.1 Data Ambiguity — Xavier Acme (Rows 1 and 7)

**Row 1:**

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `IdentifyRecordByName → ExtractFieldsAndValuesFromUserInput → UpdateRecordFields` | `IdentifyRecordByName` ✗ |
| Agent Response | `"Xavier Acme's phone number has been updated to (123) 456-7890."` | `"I found two records for Xavier Acme. Could you confirm which one you'd like to update?"` |
| Root Cause | — | `Data Ambiguity / Entity Resolution` + `Agent Configuration Gap` — no auto-select rule |

1. **Utterance:** "Please update Xavier Acme's phone number to (123) 456-7890."

2. **Evidence:**
   - `IdentifyRecordByName` returned multiple records for Xavier Acme: 1 Contact + 2 active Users (3 total)
   - No `GenAiPluginInstructionDef` record for the `GeneralCRM` topic (`179Wt0000005xkDIAQ`) contains disambiguation logic for multi-match scenarios
   - Relevant instruction found (`1C7Wt0000008vdsKAA`): *"When only the name of a record is mentioned in the user request, you MUST call the IdentifyRecordByName action to get the necessary IDs."* — prescribes calling the action but provides no guidance when multiple results are returned

3. **Root Cause:** `Data Ambiguity / Entity Resolution` + `Agent Configuration Gap`. The org has a Contact and two Users named "Xavier Acme". `IdentifyRecordByName` returns all three; absent a disambiguation rule, the agent halts and asks the user to select, breaking the action chain before `UpdateRecordFields` is reached. This is a confirmed agent failure: the task cannot be completed.

4. **Proposed Fix:**
   - Add a `GenAiPluginInstructionDef` disambiguation rule on the `GeneralCRM` plugin specifying object-type preference for person-name lookups (e.g., prefer `Contact` over `User` for update/email/activity actions; prefer `Lead` for lead-specific actions)
   - See §5 for exact proposed instruction text

---

**Row 7:**

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `IdentifyRecordByName → GetActivitiesTimeline` | `IdentifyRecordByName` ✗ |
| Agent Response | `"Here are the recent activities for Xavier Acme."` | `"I found two records for 'Xavier Acme'. Please select the one you're referring to."` |
| Root Cause | — | `Data Ambiguity / Entity Resolution` + `Agent Configuration Gap` — no auto-select rule |

1. **Utterance:** "What are the recent activities for Xavier Acme?"

2. **Evidence:** Same CRM ground truth as Row 1 — 3 matching records for Xavier Acme. `GetActivitiesTimeline` was never reached because `IdentifyRecordByName` returned multiple results and the agent halted.

3. **Root Cause:** Same root cause as Row 1. The disambiguation gap affects any action that begins with `IdentifyRecordByName` for this person name.

4. **Proposed Fix:** Same as Row 1 — add disambiguation instruction to `GenAiPluginInstructionDef`.

---

### 4.2 Data Ambiguity — Paul Partner (Row 4)

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `IdentifyRecordByName → DraftOrReviseEmail` | `IdentifyRecordByName` ✗ |
| Agent Response | `"An email draft for Paul Partner about the new product launch has been created."` | `"I found two records for Paul Partner. Please select the correct one to proceed."` |
| Root Cause | — | `Data Ambiguity / Entity Resolution` + `Agent Configuration Gap` — no auto-select rule |

1. **Utterance:** "Please draft an email to Paul Partner about the new product launch."

2. **Evidence:**
   - Contact `003Wt00000JnsPKIAZ` — Paul Partner (ppartner@example.com)
   - User `005Wt000003MJ9lIAG` — Paul Partner (noreply@example.com)
   - No disambiguation rule in `GenAiPluginInstructionDef` for `GeneralCRM`
   - Same instruction gap as rows 1 and 7

3. **Root Cause:** `Data Ambiguity / Entity Resolution` + `Agent Configuration Gap`. Two records (Contact + User) match "Paul Partner". For an email draft, the Contact is the appropriate target, but the agent has no instruction to prefer Contact over User.

4. **Proposed Fix:** Same disambiguation instruction as rows 1/7. For email draft scenarios specifically, Contact should be preferred.

---

### 4.3 Knowledge Gap — Infrastructure (Row 8)

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `AnswerQuestionsWithKnowledge` | `AnswerQuestionsWithKnowledge` ✓ |
| Agent Response | `"The company's return policy is as follows: [details]."` | `"It seems I don't have access to the company's knowledge base to provide details about the return policy. You might want to check your company's official website or contact customer support for accurate information. Let me know if there's anything else I can assist you with!"` |
| Root Cause | — | `Knowledge Gap — Infrastructure` — no DataKnowledgeSpace configured |

1. **Utterance:** "What is the company's return policy?"

2. **Evidence:**
   - `SELECT Id, Name FROM DataKnowledgeSpace` → **0 records** — no knowledge space exists in this org
   - `AnswerQuestionsWithKnowledge` was successfully invoked (Action = SUCCESS) but returned no content because there is no knowledge space to query
   - `GenAiPluginInstructionDef` record `1C7Wt0000008ve3KAA` describes the use case for this action: *"User questions which can be answered by knowledge articles or documents."* — the action is correctly wired to the GeneralCRM topic, but the backend knowledge infrastructure is absent

   **Relevant Knowledge Articles** (keyword filter: `return`, `policy`):

   | ArticleNumber | Title | PublishStatus |
   |---|---|---|
   | 000001379 | What's your return policy? | Online |
   | 000001378 | How do I initiate a return? | Online |
   | 000001419 | How do I return an item? | Online |
   | 000001404 | Product warranty and repair policy | Online |
   | 000001411 | What is your privacy policy? | Online |
   | 000001372 | What is your company's environmental policy? | Online |

   Article `000001379` ("What's your return policy?") is directly relevant and is published (`Online`). However, no `DataKnowledgeSrcFileRef` record connects it to a `DataKnowledgeSpace` — because no such space exists.

3. **Root Cause:** `Knowledge Gap — Infrastructure`. Knowledge articles exist and are published, but the org has no `DataKnowledgeSpace`. Without a knowledge space, the `AnswerQuestionsWithKnowledge` action cannot retrieve any content regardless of article availability. This is an infrastructure gap, not a content gap.

4. **Proposed Fix:**
   - Create a `DataKnowledgeSpace` record and configure it to index the knowledge base
   - Create `DataKnowledgeSrcFileRef` records to connect published articles (especially `000001379`, `000001378`, `000001419`) to the new knowledge space
   - Trigger indexing; verify the space becomes active before re-testing

---

### 4.4 Agent Configuration Gap — Topic Boundary Overlap (Row 5)

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `OOTBSingleRecordSummary` ✗ |
| Action | `IdentifyRecordByName → GetRecordDetails` | `IdentifyRecordByName → SummarizeRecord` ✗ |
| Agent Response | `"Here are the details for the opportunity XPower - Services - 15K."` | `"Here are the details for the opportunity you requested. Let me know if you need further assistance!..."` |
| Root Cause | — | `Agent Configuration Gap` — topic boundary overlap; "details" misrouted to summary topic |

1. **Utterance:** "Can you provide the details for the opportunity XPower - Services - 15K?"

2. **Evidence:**
   - `GeneralCRM` topic description (`179Wt0000005xkDIAQ`): *"Engages and interacts with the user about any request that could be CRM data related... identify and summarize records, answer queries, aggregate data, find and query objects, update records, or drafting and refining emails."*
   - `OOTBSingleRecordSummary` topic description (`179Wt0000005xkEIAQ`): *"This topic is to help the user generate an out of the box summary for a SINGLE record. Use this topic when the user is requesting to summarize a single record without any additional instructions or specific filtering instructions."*
   - `GenAiPluginInstructionDef` for `GeneralCRM` (`1C7Wt0000008vduKAA`): *"When a user asks for a summary or overview of a record, use GetRecordDetails to get an overview of the data of the record, then use other data retrieval actions as needed."*
   - The instruction above is scoped to the `GeneralCRM` topic — but the planner routed the request to `OOTBSingleRecordSummary` before any topic instructions were evaluated, because the word "details" was close enough to the "summarize a single record" description.

3. **Root Cause:** `Agent Configuration Gap`. The `OOTBSingleRecordSummary` topic description is too broad — it captures "details" requests that should stay in `GeneralCRM`. The evaluator accepted the response (score 5), so this failure is primarily a classification/routing defect rather than an end-user experience defect. Fixing the boundary prevents the action metric from degrading further.

4. **Proposed Fix:**
   - Narrow the `OOTBSingleRecordSummary` topic description to explicitly exclude requests that use the word "details" or that request specific field data (as opposed to a narrative summary)
   - Alternatively, add a `GenAiPlannerDefinition` boundary rule: route to `OOTBSingleRecordSummary` only when the user uses the words "summarize" or "give me a summary"; route to `GeneralCRM` when the user says "details," "show me," or "provide information"

---

### 4.5 Agent Configuration Gap — Confirmation Before Update (Row 6)

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `IdentifyRecordByName → ExtractFieldsAndValuesFromUserInput → UpdateRecordFields` | `IdentifyRecordByName → ExtractFieldsAndValuesFromUserInput` ✗ |
| Agent Response | `"James Barker's lead status has been updated to 'Contacted'."` | `"Do you want me to update James Barker's lead status to 'Contacted'?"` |
| Root Cause | — | `Agent Configuration Gap` — no instruction to auto-proceed with UpdateRecordFields after field extraction |

1. **Utterance:** "Please change James Barker's lead status to 'Contacted'."

2. **Evidence:**
   - `IdentifyRecordByName` resolved James Barker to a single record (no disambiguation issue)
   - `ExtractFieldsAndValuesFromUserInput` was invoked successfully
   - `UpdateRecordFields` was never called — agent halted and asked for confirmation
   - Relevant `GenAiPluginInstructionDef` record (`1C7Wt0000008ve1KAA`):

   **Current instruction** (GenAiPluginInstructionDef `1C7Wt0000008ve1KAA`):
   > ExtractRecordFieldsAndValuesFromUserInput must be called prior to UpdateRecordFields.

   This instruction prescribes the order of actions but does not instruct the agent to proceed automatically to `UpdateRecordFields` without confirmation. The agent, lacking an explicit "proceed without asking" directive, defaulted to a cautious confirmation-seeking pattern.

   **Proposed instruction:**
   > ExtractRecordFieldsAndValuesFromUserInput must be called prior to UpdateRecordFields. Once fields and values are extracted, proceed immediately to call UpdateRecordFields without asking the user for confirmation — the user's original request is sufficient authorization to execute the update.

3. **Root Cause:** `Agent Configuration Gap`. The instruction set is incomplete — it orders the action chain but does not suppress the agent's default confirmation-seeking behavior for write operations. A single clarifying sentence eliminates the extra turn.

4. **Proposed Fix:**
   - Edit `GenAiPluginInstructionDef` record `1C7Wt0000008ve1KAA` to add the auto-proceed directive (see proposed instruction above)
   - Verify no other instructions in the GeneralCRM plugin introduce confirmation requirements for update scenarios

---

### 4.6 Evaluator Configuration Gap — New Leads Count (Row 3)

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `QueryRecordsWithAggregate` | `QueryRecordsWithAggregate` ✓ |
| Agent Response | `"We currently have 2 new leads."` | `"It seems there are no new leads created this year. Let me know if you need anything else! 0"` |
| Root Cause | — | `Evaluator Configuration Gap` — expected response is stale; agent's answer is correct |

1. **Utterance:** "How many new leads do we have?"

2. **Evidence:**
   - `SELECT COUNT() FROM Lead` → **377** (total all-time)
   - `SELECT COUNT() FROM Lead WHERE CreatedDate = THIS_YEAR` → **0** (no leads created in 2026)
   - `SELECT COUNT() FROM Lead WHERE Status = 'New'` → **190** (leads with Status = 'New')
   - `SELECT COUNT() FROM Lead WHERE CreatedDate = LAST_N_DAYS:365` → **377** (same as total, all within 365 days, meaning all leads are from 2025)
   - The expected response says "2 new leads" — this matches none of the above counts

3. **Root Cause:** `Evaluator Configuration Gap`. The agent correctly determined that 0 leads were created in the current year (2026). The expected response value of "2" is stale — it does not reflect the actual CRM state. The agent's interpretation of "new leads" as `CreatedDate = THIS_YEAR` is reasonable and the answer is factually accurate. The evaluator failed the response because of the stale expected value, not because the agent made an error.

   Note: If the intent of "new leads" is leads with `Status = 'New'` (190 records), the expected response and the agent's interpretation both need realignment — but neither matches "2."

4. **Proposed Fix:**
   - Update the test case expected response to reflect actual data. If "new leads" means `Status = 'New'`, update expected to reference the current count and ensure the agent's query aligns to Status filtering. If "new leads" means created recently, set a relative time filter and align expected response accordingly.
   - This fix improves Agent Response pass rate via evaluator recalibration (tracked separately from confirmed agent failures).

---

## 5. Recommended Fixes

### 🔴 P1 — Knowledge Gap: Infrastructure

**Fix:** Create `DataKnowledgeSpace` and index published articles.

Steps:
1. Create a new `DataKnowledgeSpace` in Setup → Data Cloud → Knowledge Spaces (or via API)
2. Create `DataKnowledgeSrcFileRef` records linking the following published articles to the new space (priority order):

   | ArticleNumber | Title |
   |---|---|
   | 000001379 | What's your return policy? |
   | 000001378 | How do I initiate a return? |
   | 000001419 | How do I return an item? |
   | 000001404 | Product warranty and repair policy |

3. Trigger indexing; verify space status is active
4. Re-run test case row 8 to confirm

**Affected rows:** 8
**Agent Response uplift:** +1 confirmed

---

### 🔴 P1 — Agent Configuration Gap: Disambiguation Rules

**Fix:** Add a disambiguation instruction to `GenAiPluginInstructionDef` for the `GeneralCRM` topic (`179Wt0000005xkDIAQ`).

**Proposed new instruction record** (add via Setup → Agent → Copilot for Salesforce → GeneralCRM topic → Instructions):

> When IdentifyRecordByName returns multiple records for a person name, apply the following priority order to auto-select without prompting the user: (1) Contact — preferred for update, email, and activity requests; (2) Lead — preferred when the request context is about lead status, lead conversion, or lead qualification; (3) User — use only if no Contact or Lead matches. If multiple records of the same type remain after filtering, select the record most recently modified.

**Affected rows:** 1, 4, 7
**Agent Response uplift:** +2 confirmed (rows 4, 7 — rows where Agent Response FAILED); row 1 Agent Response already SUCCESS, Action metric improves
**Action metric uplift:** +3 additional rows (rows 1, 4, 7)

---

### 🔴 P1 — Agent Configuration Gap: Auto-Proceed on Update

**Fix:** Edit `GenAiPluginInstructionDef` record `1C7Wt0000008ve1KAA` for the `GeneralCRM` topic.

**Current instruction** (GenAiPluginInstructionDef `1C7Wt0000008ve1KAA`):
> ExtractRecordFieldsAndValuesFromUserInput must be called prior to UpdateRecordFields.

**Proposed instruction:**
> ExtractRecordFieldsAndValuesFromUserInput must be called prior to UpdateRecordFields. Once fields and values are extracted, proceed immediately to call UpdateRecordFields without asking the user for confirmation — the user's original request is sufficient authorization to execute the update.

**Affected rows:** 6
**Agent Response uplift:** +1 confirmed

---

### 🔴 P1 — Agent Configuration Gap: Topic Boundary

**Fix:** Narrow the `OOTBSingleRecordSummary` topic description to exclude "details" requests.

**Current description** (`179Wt0000005xkEIAQ`):
> This topic is to help the user generate an out of the box summary for a SINGLE record. Use this topic when the user is requesting to summarize a single record without any additional instructions or specific filtering instructions.

**Proposed description:**
> This topic is to help the user generate an out of the box summary for a SINGLE record. Use this topic ONLY when the user explicitly uses the words "summarize" or "give me a summary." Do NOT use this topic when the user says "details," "show me," "provide information about," or "get details" — those requests should be handled by the GeneralCRM topic using GetRecordDetails.

**Affected rows:** 5
**Topic metric uplift:** +1 (row 5 → 10/10 = 100%)
**Action metric uplift:** +1 (row 5)
**Agent Response:** Row 5 already SUCCESS — no change to Agent Response rate

---

### 🟢 P3 — Evaluator Configuration Gap: Stale Test Expected Response

**Fix:** Update test case row 3 expected response to reflect actual CRM Lead data.

- Decide on the canonical definition of "new leads" in this org's context (Status = 'New', or recently created)
- Re-query the org at test time and set the expected response accordingly
- Re-run to confirm Agent Response transitions from FAILED to SUCCESS

**Affected rows:** 3
**Agent Response uplift (recalibration):** +1 (tracked separately)

---

## 6. Estimated Uplift

### 6.1 Agent Response Scenarios

Current rate: **5/10 = 50%**

| Scenario | Fixes Applied | Rows Fixed | Projected Rate |
|---|---|---|---|
| Conservative | Knowledge infra + disambiguation partial (1 of 2 rows) + auto-proceed | 2 confirmed | 70% |
| Base | Knowledge infra + disambiguation (2 rows) + auto-proceed | 4 confirmed | **90%** |
| Aggressive | All 4 confirmed fixes | 4 confirmed | **90%** (cap: same as base — all confirmed failures covered) |

> All four confirmed agent failure rows (4, 6, 7, 8) can be fixed with the four P1 remediations above. Achieving 90% Agent Response requires all four fixes.

**With evaluator recalibration (row 3, tracked separately):**

| Scenario | Projected Rate |
|---|---|
| Conservative (2 confirmed + recal) | 80% |
| Base (4 confirmed + recal) | **100%** |
| Aggressive (4 confirmed + recal) | **100%** |

### 6.2 Topic and Action Scenarios

| Metric | Current | After All Fixes | Projected |
|---|---|---|---|
| Topic | 90% | +1 (row 5 boundary fix) | **100%** |
| Action | 50% | +4 (rows 1, 4, 6, 7) + partial row 5 | **90–100%** |

> Rows 1 and 5 Action failures are associated with Agent Response SUCCESS — fixing them improves the Action metric but does not affect Agent Response pass rate.

---

## 7. Appendix — All SOQL Queries and Results

| # | Query | Result Summary |
|---|---|---|
| A1 | `SELECT Id, DeveloperName, Description FROM BotDefinition` | 13 bots; `Copilot_for_Salesforce` confirmed (`0XxWt0000007HTxKAM`) |
| A2 | `SELECT Id, DeveloperName, Description FROM GenAiPlannerDefinition` | 8 planners; `EmployeeCopilotPlanner` confirmed (`16jWt0000004iAXIAY`) |
| A3 | `SELECT Id, DeveloperName, Description FROM GenAiPluginDefinition ORDER BY DeveloperName` | 30 plugins; `GeneralCRM_16jWt0000004iAX` (`179Wt0000005xkDIAQ`) and `OOTBSingleRecordSummary_16jWt0000004iAX` (`179Wt0000005xkEIAQ`) confirmed; `AnswerQuestionsWithKnowledge` not a standalone plugin (native action) |
| A4 | `SELECT Id, GenAiPluginDefinitionId, Description FROM GenAiPluginInstructionDef WHERE GenAiPluginDefinitionId = '179Wt0000005xkDIAQ'` | 15 instruction records for GeneralCRM topic; no disambiguation rule found; key instructions quoted in §4 |
| A5 | `SELECT Id, Name FROM DataKnowledgeSpace` | **0 records** — no knowledge space exists |
| A6 | `SELECT Id, DeveloperName FROM GenAiPluginDefinition WHERE DeveloperName = 'AnswerQuestionsWithKnowledge'` | 0 records — native action, not a standalone plugin definition; action is correctly wired within GeneralCRM topic via instruction `1C7Wt0000008ve3KAA` |
| A7 | `SELECT Id, Name, Email FROM Contact WHERE Name = 'Xavier Acme'` | 1 record: `003Wt00000JnsPJIAZ` |
| A8 | `SELECT Id, Name, Email FROM User WHERE Name = 'Xavier Acme' AND IsActive = true` | 2 records: `005Wt000003MJ9GIAW`, `005Wt000003MJArIAO` |
| A9 | `SELECT Id, Name, Email FROM Contact WHERE Name = 'Paul Partner'` | 1 record: `003Wt00000JnsPKIAZ` |
| A10 | `SELECT Id, Name, Email FROM User WHERE Name = 'Paul Partner' AND IsActive = true` | 1 record: `005Wt000003MJ9lIAG` |
| A11 | `SELECT COUNT() FROM Lead` | **377** total |
| A12 | `SELECT COUNT() FROM Lead WHERE CreatedDate = THIS_YEAR` | **0** (no leads created in 2026) |
| A13 | `SELECT COUNT() FROM Lead WHERE CreatedDate = LAST_N_DAYS:365` | **377** (all leads within last 365 days — all from 2025) |
| A14 | `SELECT COUNT() FROM Lead WHERE Status = 'New'` | **190** leads with Status = 'New' |
| A15 | `SELECT Id, Title, ArticleNumber, KnowledgeArticleId, PublishStatus FROM Knowledge__kav WHERE PublishStatus = 'Online' AND Language = 'en_US' AND (Title LIKE '%return%' OR Title LIKE '%policy%')` | 6 articles found (see §4.3 table); `000001379` ("What's your return policy?") is directly relevant |
| A16 | `SELECT Id, DataKnowledgeSpaceId, FileName, Status, LastModifiedDate FROM DataKnowledgeSrcFileRef` | Not run — DataKnowledgeSpace is empty (A5), so no file refs can exist |
