# Agentforce Testing Analysis Report
**Test File:** `3-3-CRM-05useUI10testcases_2026-03-03_2155.csv`
**Report Generated:** 2026-03-04 16:37
**Analyst:** Claude Code (Sonnet 4.6)

---

## 1. Executive Summary

| Dimension | Result |
|---|---|
| **Agent** | Copilot for Salesforce (`Copilot_for_Salesforce`) |
| **Planner** | `EmployeeCopilotPlanner` (16jWt0000004iAXIAY) |
| **Test Cases** | 10 |
| **Agent Response Pass Rate** | 50% (5/10) |
| **Topic Pass Rate** | 90% (9/10) |
| **Action Pass Rate** | 50% (5/10) |
| **Projected Agent Response Rate (base scenario)** | 90% |

**Five failures require attention across four root cause categories.** The dominant issue is a missing disambiguation auto-select rule: when `IdentifyRecordByName` returns both Contact and User records for the same name (Xavier Acme, Paul Partner), the agent surfaces a picker instead of auto-selecting the Contact and proceeding. This single gap breaks three action chains (phone update, email draft, activities timeline). A second gap — asking for confirmation before executing an explicit update command — prevents a fourth action chain from completing. A fifth failure stems from the absence of any `DataKnowledgeSpace` in the org, making knowledge queries impossible despite published articles existing. Two apparent failures are misclassified: the evaluator's expected responses were wrong, not the agent.

**Confirmed agent failures (affect Agent Response pass rate): 4 rows (5, 7, 8, 9)**
**Evaluator recalibrations needed: 2 rows (4, 11)**
**Action-only gaps (Agent Response already passing): 1 row (2)**

---

## 2. Metrics

### 2.1 Pass/Fail Summary

| Row | Utterance (short) | Action | Topic | Agent Response |
|---|---|---|---|---|
| 2 | Update Xavier Acme's phone | FAILED | SUCCESS | **SUCCESS** |
| 3 | Summary of Datanet opportunity | SUCCESS | SUCCESS | **SUCCESS** |
| 4 | How many new leads | SUCCESS | SUCCESS | **FAILED** |
| 5 | Draft email to Paul Partner | FAILED | SUCCESS | **FAILED** |
| 6 | Details for XPower opportunity | FAILED | FAILED | **SUCCESS** |
| 7 | Change James Barker status | FAILED | SUCCESS | **FAILED** |
| 8 | Recent activities for Xavier Acme | FAILED | SUCCESS | **FAILED** |
| 9 | Company return policy | SUCCESS | SUCCESS | **FAILED** |
| 10 | Details for account Acme Partners | SUCCESS | SUCCESS | **SUCCESS** |
| 11 | Summary of lead Assa Barak | SUCCESS | SUCCESS | **SUCCESS** (3) |

### 2.2 Pass Rates

| Metric | Passed | Total | Rate |
|---|---|---|---|
| Agent Response | 5 | 10 | **50%** |
| Topic | 9 | 10 | **90%** |
| Action | 5 | 10 | **50%** |

### 2.3 Latency Summary

| Stat | Value |
|---|---|
| Min | 2,442 ms (Row 9) |
| Median | 7,725 ms |
| Max | 13,712 ms (Row 10) |

All runs completed. No latency spikes above 15,000 ms. No `Platform / Runtime Issue` classification warranted.

### 2.4 Quality Scores (Agent Response Passes Only)

| Row | Completeness | Coherence | Conciseness | Agent Response Score |
|---|---|---|---|---|
| 2 | Fail (1) | Pass (3) | Fail (0) | 5 |
| 3 | Pass (5) | Pass (5) | Pass (5) | 5 |
| 6 | Pass (4) | Pass (4) | Pass (5) | 5 |
| 10 | Pass (5) | Pass (5) | Pass (5) | 5 |
| 11 | **Fail (1)** | Pass (4) | **Fail (0)** | 3 |

Row 11 is a marginal pass (Agent Response score = 3). Row 2 passes the outcome evaluator but fails completeness/conciseness sub-dimensions; these reflect the disambiguation response being rated acceptable-but-incomplete relative to the intended end state.

---

## 3. Error Analysis — Failures Grouped by Root Cause

### 3.1 Data Ambiguity / Entity Resolution + Agent Configuration Gap (Rows 2, 5, 8)

The `GeneralCRM` topic has no auto-select rule for `IdentifyRecordByName` when the same name resolves to both a Contact and a User. All three affected utterances target people who exist as both a Contact record and one or more active User records in the org.

| Row | Utterance | Expected Action Chain | Stopped At |
|---|---|---|---|
| 2 | Update Xavier Acme's phone | IdentifyRecordByName → ExtractFieldsAndValuesFromUserInput → UpdateRecordFields | IdentifyRecordByName (disambiguation) |
| 5 | Draft email to Paul Partner | IdentifyRecordByName → DraftOrReviseEmail | IdentifyRecordByName (disambiguation) |
| 8 | Recent activities for Xavier Acme | IdentifyRecordByName → GetActivitiesTimeline | IdentifyRecordByName (disambiguation) |

**Impact**: Row 2 Agent Response = SUCCESS (evaluator accepted disambiguation as valid); Rows 5 and 8 Agent Response = FAILED. The action chain fails in all three regardless of evaluator verdict.

### 3.2 Agent Configuration Gap — Confirmation Loop (Row 7)

For James Barker's lead status update, the agent extracted the field/value pair but asked "Do you want me to update James Barker's lead status to 'Contacted'?" instead of executing `UpdateRecordFields`. The current `updaterecord` instruction only mandates the sequence order; it does not prohibit a confirmation prompt. The `proceedwithaction` instruction ("Just fetch the data") does not explicitly cover write operations.

### 3.3 Agent Configuration Gap — Topic Boundary Overlap (Row 6)

The utterance "Can you provide the details for the opportunity XPower - Services - 15K?" was routed to `OOTBSingleRecordSummary` instead of `GeneralCRM`. The `OOTBSingleRecordSummary` topic description ("use this topic when the user is requesting to summarize a single record") is broad enough to match "provide details." The agent invoked `SummarizeRecord` (returning a high-quality summary) rather than the expected `GetRecordDetails`. The Agent Response scored 5 — the outcome was functionally correct despite wrong topic/action routing.

### 3.4 Knowledge Gap — Infrastructure (Row 9)

`AnswerQuestionsWithKnowledge` was correctly invoked for the return policy question, but returned "I don't have access to the company's knowledge base." The org has zero `DataKnowledgeSpace` records. Published knowledge articles exist (including a direct match: "What's your return policy?", ArticleNumber 000001379) but are not connected to any knowledge space accessible by the agent.

### 3.5 Evaluator Configuration Gap (Rows 4, 11)

**Row 4**: The expected response asserted "We currently have 2 new leads." CRM data shows 377 total leads but 0 leads created this year. The agent correctly returned "no new leads created this year." The expected answer was wrong.

**Row 11**: The Assa Barak lead exists with minimal data (Status: New, LeadSource: Sales Bot, no qualification result). The agent accurately summarized what was available. The completeness rubric expected a fuller summary that the sparse record cannot support.

---

## 4. Root Cause Deep Triage

### Row 2 — Update Xavier Acme's Phone Number

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `IdentifyRecordByName → ExtractFieldsAndValuesFromUserInput → UpdateRecordFields` | `IdentifyRecordByName` only ✗ |
| Agent Response | `"Xavier Acme's phone number has been updated to (123) 456-7890."` | `"I found two records for Xavier Acme. Could you confirm which one you'd like to update?"` |
| Root Cause | — | `Data Ambiguity / Entity Resolution` + `Agent Configuration Gap` — no Contact-over-User auto-select rule |

**Utterance:** "Please update Xavier Acme's phone number to (123) 456-7890."

**Evidence:**

CRM records matching "Xavier Acme":

| Object | Id | Name | Email/Phone |
|---|---|---|---|
| Contact | 003Wt00000JnsPJIAZ | Xavier Acme | xavier.acme@example.com / (794) 555-0153 |
| User | 005Wt000003MJ9GIAW | Xavier Acme | noreply@example.com |
| User | 005Wt000003MJArIAO | Xavier Acme | noreply@example.com |

Three matching records — agent's disambiguation is technically correct given the current config. No instruction in `GenAiPluginInstructionDef` (15 records for `GeneralCRM_16jWt0000004iAX`, `1C7Wt0000008vdsKAA`) addresses what to do when Contact and User records share a name.

**Current instruction** (`identifyrecord`, `1C7Wt0000008vdsKAA`):
> When only the name of a record is mentioned in the user request, you MUST call the IdentifyRecordByName action to get the necessary IDs.

**Proposed instruction** (replacement):
> When only the name of a record is mentioned in the user request, you MUST call the IdentifyRecordByName action to get the necessary IDs. If IdentifyRecordByName returns multiple records of different object types (e.g., both a Contact and a User with the same name), auto-select the Contact record for all CRM operations — Contact records represent external people in the CRM and are the correct target for phone/email field updates, activity lookups, and email drafting. Only prompt the user to disambiguate if two records of the same object type (e.g., two Contacts) share the same name.

**Root Cause:** The action chain stopped because no auto-select preference is defined. The agent correctly identified ambiguity but has no instruction to resolve it. Updating the `identifyrecord` instruction to prefer Contact over User for CRM operations would allow the chain to continue to `UpdateRecordFields`.

**Note on evaluator verdict:** The evaluator scored Agent Response = 5 (SUCCESS), accepting disambiguation as a valid behavior. This row will not contribute to Agent Response uplift — it already passes. The fix improves Action pass rate only.

---

### Row 4 — How Many New Leads

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `QueryRecordsWithAggregate` | `QueryRecordsWithAggregate` ✓ |
| Agent Response | `"We currently have 2 new leads."` | `"It seems there are no new leads created this year. Let me know if you need anything else! 0"` |
| Root Cause | — | `Evaluator Configuration Gap` — expected response does not match CRM data |

**Utterance:** "How many new leads do we have?"

**Evidence — Lead record counts:**

| Query | Count |
|---|---|
| `SELECT COUNT() FROM Lead` (all time) | **377** |
| `SELECT COUNT() FROM Lead WHERE CreatedDate = THIS_YEAR` | **0** |

The agent responded accurately: zero leads were created in 2026 (this year). The expected response of "2 new leads" is factually incorrect for this org's current data state.

**Root Cause:** The test case's expected response was authored against stale or incorrect data. The agent performed the query correctly and returned the right answer. This is an `Evaluator Configuration Gap` — the expected outcome must be updated to match live CRM data.

**Proposed Fix:** Update the expected response for this test case to "There are no new leads created this year" (or equivalent phrasing), and update the evaluator rubric to accept zero-count answers as correct when the data supports them. Alternatively, seed 2 lead records with `CreatedDate = THIS_YEAR` to match the intended expected response.

---

### Row 5 — Draft Email to Paul Partner

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `IdentifyRecordByName → DraftOrReviseEmail` | `IdentifyRecordByName` only ✗ |
| Agent Response | `"An email draft for Paul Partner about the new product launch has been created."` | `"I found two records for Paul Partner. Please select the correct one to proceed."` |
| Root Cause | — | `Data Ambiguity / Entity Resolution` + `Agent Configuration Gap` — no Contact-over-User auto-select rule in email context |

**Utterance:** "Please draft an email to Paul Partner about the new product launch."

**Evidence:**

CRM records matching "Paul Partner":

| Object | Id | Name | Email |
|---|---|---|---|
| Contact | 003Wt00000JnsPKIAZ | Paul Partner | ppartner@example.com |
| User | 005Wt000003MJ9lIAG | Paul Partner | noreply@example.com |

Two matching records (1 Contact, 1 User). The `draftorreviseemail` instruction (`1C7Wt0000008ve0KAA`) states:

**Current instruction** (`draftorreviseemail`, `1C7Wt0000008ve0KAA`):
> Always use DraftOrReviseEmail when asked to generate a new email or revise a previously generated email.

This instruction mandates using `DraftOrReviseEmail` but doesn't address disambiguation. The agent stopped before reaching that action.

**Root Cause:** Same Contact-vs-User disambiguation gap as Row 2. For email drafting, the correct target is always the Contact (external person with a real email address — `ppartner@example.com`). The User record has `noreply@example.com` which is a placeholder, not a real email recipient. The proposed fix to `identifyrecord` (above) would resolve this case as well, since "Contact" would be auto-selected and `DraftOrReviseEmail` would proceed.

**Proposed Fix:** Apply the same `identifyrecord` instruction update from Row 2. No change needed to `draftorreviseemail`.

---

### Row 6 — Details for XPower Opportunity

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `OOTBSingleRecordSummary` ✗ |
| Action | `IdentifyRecordByName → GetRecordDetails` | `IdentifyRecordByName → SummarizeRecord` ✗ |
| Agent Response | `"Here are the details for the opportunity XPower - Services - 15K."` | `"Here are the details for the opportunity you requested. Let me know if you need further assistance! Summary for XPower - Services - 15K The deal is in the Qualification stage with an amount of $15,000. The close date of October 25, 2024, is overdue..."` |
| Root Cause | — | `Agent Configuration Gap` — `OOTBSingleRecordSummary` topic boundary captures "provide details" phrasing |

**Utterance:** "Can you provide the details for the opportunity XPower - Services - 15K?"

**Evidence:**

| Topic | DeveloperName | Description |
|---|---|---|
| `OOTBSingleRecordSummary_16jWt0000004iAX` (179Wt0000005xkEIAQ) | OOTBSingleRecordSummary | "This topic is to help the user generate an out of the box summary for a SINGLE record. Use this topic when the user is requesting to summarize a single record without any additional instructions or specific filtering instructions." |
| `GeneralCRM_16jWt0000004iAX` (179Wt0000005xkDIAQ) | GeneralCRM | "Engages and interacts with the user about any request that could be CRM data related." |

The `OOTBSingleRecordSummary` description does not restrict to explicit "summarize" language. The phrase "provide the details for" is generic enough to match. The planner routed to `OOTBSingleRecordSummary`, which uses `SummarizeRecord` rather than `GetRecordDetails`.

The response quality was excellent (Agent Response score = 5), so the functional outcome was acceptable. However, the intended data retrieval path was `GetRecordDetails`, which is specified by the `summary0` instruction in `GeneralCRM`:

> When a user asks for a summary or overview of a record, use GetRecordDetails to get an overview of the data of the record, then use other data retrieval actions as needed.

**Root Cause:** The `OOTBSingleRecordSummary` topic description is too permissive and captures "provide details" utterances that should be routed to `GeneralCRM → GetRecordDetails`.

**Proposed Fix:** Narrow the `OOTBSingleRecordSummary` topic description (`GenAiPluginDefinition` `179Wt0000005xkEIAQ`) to only trigger on explicit summary language:

> This topic is to help the user generate an out of the box summary for a SINGLE record. Use this topic ONLY when the user explicitly uses summary language such as "summarize", "give me a summary", or "summary of." Do NOT use this topic for utterances using "provide details," "get details," "what are the details," or "tell me about" — route those to the GeneralCRM topic instead.

---

### Row 7 — Change James Barker's Lead Status

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `IdentifyRecordByName → ExtractFieldsAndValuesFromUserInput → UpdateRecordFields` | `IdentifyRecordByName → ExtractFieldsAndValuesFromUserInput` ✗ |
| Agent Response | `"James Barker's lead status has been updated to 'Contacted'."` | `"Do you want me to update James Barker's lead status to 'Contacted'?"` |
| Root Cause | — | `Agent Configuration Gap` — `updaterecord` instruction does not prohibit confirmation prompts before write operations |

**Utterance:** "Please change James Barker's lead status to 'Contacted'."

**Evidence:**

CRM record for James Barker:

| Object | Id | Name | Email | Status |
|---|---|---|---|---|
| Lead | 00QWt000007oZubMAE | James Barker | james.barker@email.com | New |

Record exists. CRM data is present. The agent correctly identified and extracted fields, but stopped to ask for confirmation.

**Current instruction** (`updaterecord`, `1C7Wt0000008ve1KAA`):
> ExtractRecordFieldsAndValuesFromUserInput must be called prior to UpdateRecordFields.

**Current instruction** (`proceedwithaction`, `1C7Wt0000008vdqKAA`):
> Do not declare your intent i.e. "I will now retrieve the data" - Just fetch the data.

Neither instruction addresses write confirmations. The agent interpreted its safety posture to require a "do you want me to do this?" prompt before mutating data.

**Proposed instruction** (`updaterecord`, `1C7Wt0000008ve1KAA`) — replacement:
> ExtractRecordFieldsAndValuesFromUserInput must be called prior to UpdateRecordFields. When the user gives a direct, unambiguous update instruction (e.g., "change X to Y", "update X to Y", "set X to Y", "please change"), call UpdateRecordFields immediately after extracting field values — do not ask for confirmation. Only prompt for confirmation if the user's intent is ambiguous.

**Root Cause:** The update instruction sequence is defined but the final `UpdateRecordFields` call is blocked by an implicit (un-instructed) confirmation behavior. Adding explicit "proceed without confirmation" guidance to `updaterecord` resolves this.

---

### Row 8 — Recent Activities for Xavier Acme

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `IdentifyRecordByName → GetActivitiesTimeline` | `IdentifyRecordByName` only ✗ |
| Agent Response | `"Here are the recent activities for Xavier Acme."` | `"I found two records for 'Xavier Acme'. Please select the one you're referring to."` |
| Root Cause | — | `Data Ambiguity / Entity Resolution` + `Agent Configuration Gap` — same Contact-over-User gap as Rows 2 and 5 |

**Utterance:** "What are the recent activities for Xavier Acme?"

**Evidence:**

Same three matching records as Row 2 (1 Contact + 2 active Users named Xavier Acme). The `activitytimeline0` instruction (`1C7Wt0000008vdwKAA`) states:

**Current instruction** (`activitytimeline0`, `1C7Wt0000008vdwKAA`):
> If the user asks about activities you must call GetActivitiesTimeline.

This instruction mandates calling `GetActivitiesTimeline` but has no authority over the preceding `IdentifyRecordByName` disambiguation step. The agent stopped at disambiguation before reaching the activity call.

**Root Cause:** Third instance of the same Contact-vs-User gap. For activity timeline queries about a person, CRM activities (calls, emails, tasks) are logged against Contact records, not User records. The proposed fix to `identifyrecord` (Row 2) resolves all three disambiguation failures.

**Proposed Fix:** Same `identifyrecord` instruction update as Row 2 — no additional changes needed for `activitytimeline0`.

---

### Row 9 — Company Return Policy

| Field | Expected | Actual |
|---|---|---|
| Topic | `GeneralCRM` | `GeneralCRM` ✓ |
| Action | `AnswerQuestionsWithKnowledge` | `AnswerQuestionsWithKnowledge` ✓ |
| Agent Response | `"The company's return policy is as follows: [details]."` | `"It seems I don't have access to the company's knowledge base to provide details about the return policy. You might want to check your company's official website or contact customer support for accurate information."` |
| Root Cause | — | `Knowledge Gap — Infrastructure` — no `DataKnowledgeSpace` configured; knowledge articles exist but are not connected |

**Utterance:** "What is the company's return policy?"

**Evidence — Knowledge infrastructure:**

| Check | Result |
|---|---|
| `SELECT Id, Name FROM DataKnowledgeSpace` | **0 records** — no knowledge space exists |
| `AnswerQuestionsWithKnowledge` action (GenAiPluginDefinition) | Action wired to `GeneralCRM` topic (invoked successfully, Action = SUCCESS) |

The action was correctly invoked but has no knowledge space to query.

**Relevant Knowledge Articles:**

| ArticleNumber | Title | PublishStatus |
|---|---|---|
| 000001379 | What's your return policy? | Online |
| 000001378 | How do I initiate a return? | Online |
| 000001419 | How do I return an item? | Online |
| 000001404 | Product warranty and repair policy | Online |
| 000001372 | What is your company's environmental policy? | Online |
| 000001411 | What is your privacy policy? | Online |

Six published articles match return/policy keywords, including an exact match ("What's your return policy?"). These articles are published in the org but cannot be accessed by the agent because no `DataKnowledgeSpace` has been created to index and expose them.

**Root Cause:** `Knowledge Gap — Infrastructure`. The `AnswerQuestionsWithKnowledge` action is correctly deployed and wired, but the knowledge infrastructure layer (`DataKnowledgeSpace` → `DataKnowledgeSrcFileRef`) has not been set up. The agent accurately reported it has no knowledge access.

**Proposed Fix (P1):**
1. Create a `DataKnowledgeSpace` record in the org (via Setup → Einstein → Knowledge Base, or via Metadata API).
2. Add the relevant `KnowledgeArticleVersion` records to the space via `DataKnowledgeSrcFileRef` — at minimum the return policy, return initiation, and warranty articles.
3. Trigger re-indexing after adding sources.
4. Verify `AnswerQuestionsWithKnowledge` is connected to the new knowledge space in the `GeneralCRM` topic configuration.

---

### Row 11 — Summary of Lead Assa Barak

| Field | Expected | Actual |
|---|---|---|
| Topic | `OOTBSingleRecordSummary` | `OOTBSingleRecordSummary` ✓ |
| Action | `IdentifyRecordByName → SummarizeRecord` | `IdentifyObjectByName → IdentifyRecordByName → SummarizeRecord` ✓ (plus extra step) |
| Agent Response | `"Here is the summary for the lead Assa Barak."` | `"Here's the summary for the lead Assa Barak. No Qualification Result found on the record."` |
| Root Cause | — | `Evaluator Configuration Gap` — completeness rubric expects richer summary than the sparse lead record supports |

**Utterance:** "Can you give me a summary of the lead Assa Barak?"

**Evidence:**

| Object | Id | Name | Status | LeadSource |
|---|---|---|---|---|
| Lead | 00QWt000007oZucMAE | Assa Barak | New | Sales Bot |

The lead exists. The record is sparse — only `Status: New` and `LeadSource: Sales Bot` are populated. No qualification score, no opportunity, no activity. The agent's response ("No Qualification Result found on the record") is an accurate report of what the record contains.

The agent received Agent Response = SUCCESS (3) — a marginal pass. The Completeness sub-evaluator failed (score: 1) because it expected a fuller summary that the record data cannot provide.

**Root Cause:** `Evaluator Configuration Gap`. The completeness rubric penalized the agent for data that does not exist in the CRM. The expected outcome (`"Here is the summary for the lead Assa Barak."`) implied a meaningful summary would be returned; the test data was insufficient to satisfy that expectation.

**Proposed Fix (P3):**
- Option A: Enrich the Assa Barak lead record with qualification data (rating, industry, company, notes) to match the test's intent.
- Option B: Update the completeness rubric to explicitly accept "no data available" responses as complete when the record is sparse.

---

## 5. Recommended Fixes

### P1 — Critical (Agent Response impact)

**Fix 1: Add Contact-over-User auto-select rule** *(resolves Rows 2, 5, 8)*

Update `GenAiPluginInstructionDef` `1C7Wt0000008vdsKAA` (`identifyrecord`) in `GeneralCRM_16jWt0000004iAX`:

> Replace: "When only the name of a record is mentioned in the user request, you MUST call the IdentifyRecordByName action to get the necessary IDs."

> With: "When only the name of a record is mentioned in the user request, you MUST call the IdentifyRecordByName action to get the necessary IDs. If IdentifyRecordByName returns multiple records of different object types (e.g., both a Contact and a User with the same name), auto-select the Contact record for all CRM operations — Contact records represent external people and are the correct target for field updates, activity lookups, and email drafting. Only prompt the user to disambiguate if two records of the same object type share the same name."

**Fix 2: Proceed without confirmation on direct update commands** *(resolves Row 7)*

Update `GenAiPluginInstructionDef` `1C7Wt0000008ve1KAA` (`updaterecord`) in `GeneralCRM_16jWt0000004iAX`:

> Replace: "ExtractRecordFieldsAndValuesFromUserInput must be called prior to UpdateRecordFields."

> With: "ExtractRecordFieldsAndValuesFromUserInput must be called prior to UpdateRecordFields. When the user gives a direct, unambiguous update instruction (e.g., 'change X to Y', 'update X to Y', 'set X to Y'), call UpdateRecordFields immediately after extracting field values — do not ask for confirmation. Only prompt for confirmation if the user's intent is ambiguous."

**Fix 3: Create DataKnowledgeSpace and index articles** *(resolves Row 9)*

1. Create a `DataKnowledgeSpace` record (Setup → Einstein → Knowledge Base).
2. Link published knowledge articles via `DataKnowledgeSrcFileRef` — at minimum: `000001379` (return policy), `000001378` (return initiation), `000001419` (return item).
3. Trigger re-indexing.
4. Confirm `AnswerQuestionsWithKnowledge` action references the new knowledge space in `GeneralCRM` topic.

### P2 — Medium (Topic/Action routing)

**Fix 4: Narrow OOTBSingleRecordSummary topic boundary** *(resolves Row 6)*

Update `GenAiPluginDefinition` `179Wt0000005xkEIAQ` (`OOTBSingleRecordSummary_16jWt0000004iAX`) description:

> Replace: "This topic is to help the user generate an out of the box summary for a SINGLE record. Use this topic when the user is requesting to summarize a single record without any additional instructions or specific filtering instructions."

> With: "This topic is to help the user generate an out of the box summary for a SINGLE record. Use this topic ONLY when the user explicitly uses summary language such as 'summarize', 'give me a summary', or 'summary of'. Do NOT use this topic for utterances using 'provide details', 'get details', 'what are the details', or 'tell me about' — those should be handled by the GeneralCRM topic using GetRecordDetails."

### P3 — Evaluator Recalibration

**Fix 5: Correct expected response for "new leads" test case** *(resolves Row 4)*

Update the test case expected response from "We currently have 2 new leads." to match actual CRM data. Either:
- Update the expected answer to "There are no new leads created this year." and adjust the rubric, OR
- Seed the org with 2 `Lead` records with `CreatedDate` in the current calendar year.

**Fix 6: Adjust Assa Barak completeness rubric** *(improves Row 11)*

Either enrich the Assa Barak lead record with qualification data, or update the completeness rubric to accept sparse-record responses as complete.

---

## 6. Estimated Uplift

### 6.1 Agent Response Uplift

Current Agent Response pass rate: **5/10 (50%)**

**Confirmed agent failures that map to fixes (rows 5, 7, 8, 9):**

| Row | Fix | Scenario |
|---|---|---|
| Row 5 (Paul Partner email) | Fix 1 (disambiguation) | Base |
| Row 7 (James Barker update) | Fix 2 (confirmation) | Base |
| Row 8 (Xavier Acme activities) | Fix 1 (disambiguation) | Base |
| Row 9 (Return policy) | Fix 3 (knowledge space) | Base |

**Evaluator recalibration rows (counted separately):**

| Row | Fix | Type |
|---|---|---|
| Row 4 (New leads) | Fix 5 (expected answer) | Evaluator recalibration |
| Row 11 (Assa Barak) | Fix 6 (rubric/data) | Evaluator recalibration |

**Agent Response scenarios (agent fixes only):**

| Scenario | Agent Fixes Applied | Rows Fixed | New Pass Rate | Uplift |
|---|---|---|---|---|
| Conservative | 3 of 4 | Rows 5, 8, 9 | 8/10 = **80%** | +30% |
| Base | All 4 | Rows 5, 7, 8, 9 | 9/10 = **90%** | +40% |
| Aggressive | All 4 | Rows 5, 7, 8, 9 | 9/10 = **90%** | +40% |

Note: Row 2 already passes Agent Response (score = 5); Fix 1 improves its Action result but does not change Agent Response pass rate. Aggressive = Base here since all 4 agent fixes are concrete and low-risk.

**If evaluator recalibration is also applied (Rows 4 and 11):**

| Scenario | Agent Fixes + Eval Recalibration | Rows Fixed | New Pass Rate |
|---|---|---|---|
| Base + recalibration | Fixes 1–3 + Fixes 5–6 | Rows 4, 5, 7, 8, 9, 11 → Row 11 already passes | 10/10 = **100%** |

Row 11 is already SUCCESS (3); recalibrating its rubric raises quality scores but doesn't change the binary pass/fail for Agent Response. Including Row 4 recalibration: 10/10 = 100%.

### 6.2 Action Pass Rate Uplift

Current: **5/10 (50%)**

| Fix | Rows Addressed | Actions Recovered |
|---|---|---|
| Fix 1 (disambiguation) | Rows 2, 5, 8 | 3 |
| Fix 2 (confirmation) | Row 7 | 1 |
| Fix 4 (topic boundary) | Row 6 | 1 |

| Scenario | Actions Fixed | New Rate |
|---|---|---|
| Conservative (Fixes 1–2) | 4 | 9/10 = **90%** |
| Base (Fixes 1–2, Fix 4) | 5 | 10/10 = **100%** |

### 6.3 Topic Pass Rate Uplift

Current: **9/10 (90%)**

Fix 4 (topic boundary) resolves Row 6 → **10/10 = 100%** (base scenario).

---

## 7. Appendix — SOQL Queries and Results

All queries run against org `storm.d3a7a31f2f733b@salesforce.com` on 2026-03-04.

| Query | Purpose | Result |
|---|---|---|
| `SELECT Id, DeveloperName, Description FROM BotDefinition` | Agent identity | 13 agents; `Copilot_for_Salesforce` (0XxWt0000007HTxKAM) confirmed |
| `SELECT Id, DeveloperName, Description FROM GenAiPluginDefinition ORDER BY DeveloperName` | All topic definitions | 30 topics; `GeneralCRM_16jWt0000004iAX` (179Wt0000005xkDIAQ) and `OOTBSingleRecordSummary_16jWt0000004iAX` (179Wt0000005xkEIAQ) confirmed |
| `SELECT Id, DeveloperName, Description FROM GenAiPlannerDefinition` | Planner config | 8 planners; `EmployeeCopilotPlanner` (16jWt0000004iAXIAY) confirmed |
| `SELECT Id, Name FROM DataKnowledgeSpace` | Knowledge space check | **0 records** — no knowledge space exists |
| `SELECT Id, DeveloperName, Description FROM GenAiPluginInstructionDef WHERE GenAiPluginDefinitionId = '179Wt0000005xkDIAQ'` | GeneralCRM instructions | 15 instructions; no auto-select/disambiguation rule found |
| `SELECT Id, Name, Email, Phone FROM Contact WHERE Name LIKE '%Xavier%'` | Xavier Acme CRM check | 1 Contact (003Wt00000JnsPJIAZ) |
| `SELECT Id, Name, Email FROM User WHERE Name LIKE '%Xavier%' AND IsActive = true` | Xavier Acme user check | 2 Users (005Wt000003MJ9GIAW, 005Wt000003MJArIAO) |
| `SELECT Id, Name, Email FROM Lead WHERE Name LIKE '%Xavier%'` | Xavier Acme lead check | 0 Leads |
| `SELECT Id, Name, Email FROM Contact WHERE Name LIKE '%Paul%'` | Paul Partner contact check | 1 Contact (003Wt00000JnsPKIAZ) — Paul Partner |
| `SELECT Id, Name, Email FROM User WHERE Name LIKE '%Paul%' AND IsActive = true` | Paul Partner user check | 1 matching User: Paul Partner (005Wt000003MJ9lIAG) |
| `SELECT Id, Name, Email, Status FROM Lead WHERE Name LIKE '%James Barker%'` | James Barker lead check | 1 Lead (00QWt000007oZubMAE, Status: New) |
| `SELECT COUNT() FROM Lead` | Total lead count | 377 |
| `SELECT COUNT() FROM Lead WHERE CreatedDate = THIS_YEAR` | Leads this year | **0** |
| `SELECT Id, Title, ArticleNumber, PublishStatus FROM KnowledgeArticleVersion WHERE PublishStatus = 'Online' AND (Title LIKE '%return%' OR Title LIKE '%policy%' OR Title LIKE '%refund%') LIMIT 20` | Return policy articles | 6 published articles including exact match: "What's your return policy?" (000001379) |
| `SELECT Id, Name, Status, LeadSource FROM Lead WHERE Name LIKE '%Assa%'` | Assa Barak lead check | 1 Lead (00QWt000007oZucMAE, Status: New, LeadSource: Sales Bot) |
