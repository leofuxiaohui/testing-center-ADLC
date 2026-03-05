# SOP: Testing Result Summary and Recommendations (MCP-Driven)

## 1. Purpose

Define a repeatable process to:

1. Summarize Agentforce Testing Center results with pass-rate stats.
2. Identify and group false positives and false negatives.
3. Deep-triage false positives to root cause using agent config + ADL/knowledge evidence.
4. Propose fixes and estimate expected pass-rate uplift.
5. Produce Markdown, HTML, and/or PDF deliverables.

**Access layer**: Salesforce MCP is the primary access layer for all SF org queries. The `sf` CLI is the fallback when MCP is unavailable. Do not use manual screenshots of agent configuration — use MCP tool calls to query any SF object directly.

---

## 2. Scope

### In scope

1. Evaluation result analysis from CSV exports.
2. Agent configuration evidence collection via MCP queries against real SF objects.
3. Knowledge coverage checks from ADL or equivalent knowledge services.
4. Actionable recommendations with clear remediation steps.

### Out of scope

1. Deploying or editing agent metadata.
2. Running org mutations.
3. Changing production prompts/config within this SOP itself.

---

## 3. Input and Output Contract

## 3.1 Required/optional inputs

- `test_result_csv_path` (required)
- `agent_name` (required if multiple candidate agents/configs exist)
- `testing_job_url` (recommended)
- `time_window_start` / `time_window_end` (optional)

Note: `target_org` is no longer required as a separate input — Salesforce MCP handles org authentication automatically. Use `sf --target-org` only as a CLI fallback.

## 3.2 Required outputs

- `report.md` (required)
- `report.html` (optional alternative to PDF)

## 3.3 Classification schema

Each analyzed test row must be classified into one of:

- `TP`: eval shows pass, ground truth is pass (correct pass)
- `FP`: eval shows pass, ground truth is fail (false pass — evaluator too lenient)
- `TN`: eval shows fail, ground truth is fail (correct failure detection)
- `FN`: eval shows fail, ground truth is pass (false failure — evaluator too strict)

Interpretation rule: in this SOP, `positive` means "pass" (agent correctly handled the case), and `negative` means "fail".

> **TN triage requirement**: TNs must not be merely counted and dropped. Every TN row represents a real agent failure that the evaluator correctly caught — it is the most actionable category for agent quality improvement. TNs must be triaged for agent root cause (Step 5B) so that fixes can be proposed and uplift estimated. Without TN triage, failure reasons remain unknown and fixes are guesswork.

Root-cause categories:

- `Knowledge Gap`
- `Agent Configuration Gap` (topic/action/response rubric/tooling)
- `Data Ambiguity / Entity Resolution`
- `Evaluator Configuration Gap`
- `Platform / Runtime Issue`

---

## 4. Section Order for Final Report

Use this exact section order in every analysis:

1. Executive Summary
2. Metrics (Agent Response, Topic, Action pass rates)
3. Error Analysis (FP/FN/TN grouped)
4. False Positive Deep Triage
5. True Negative Deep Triage
6. Recommended Fixes
7. Estimated Uplift
8. Appendix (queries with results summarized, evidence links, assumptions)

---

## 5. Workflow

## CSV Parsing Rules

Apply these rules before any analysis.

### Column schema reference

The standard CSV export contains these columns:

| Column | Description |
|---|---|
| `Utterance` | User input text |
| `SessionUUID` | Unique session identifier |
| `Run Status` | Overall run completion status (e.g., `Completed`) |
| `Run Status Explanation` | Free-text explanation of run status |
| `Expected Action` | Clean action name as configured in evaluator |
| `Actual Action` | Observed action — has `_<RecordId>` suffix appended |
| `Action Test Result Status` | `SUCCESS` / `FAILED` — use this for action pass/fail |
| `Action Test Score` | Numeric score for action dimension |
| `Action Test Explanation` | Free-text explanation of action evaluation |
| `Expected Topic` | Clean topic name as configured in evaluator |
| `Actual Topic` | Observed topic — has `_<RecordId>` suffix appended |
| `Topic Test Result Status` | `SUCCESS` / `FAILED` — use this for topic pass/fail |
| `Topic Test Score` | Numeric score for topic dimension |
| `Topic Test Explanation` | Free-text explanation of topic evaluation |
| `Expected Response` | Expected agent response or behavior description |
| `Actual Outcome` | Observed agent response text |
| `Outcome Test Result Status` | `SUCCESS` / `FAILED` — use this for outcome pass/fail |
| `Outcome Test Score` | Numeric score for outcome dimension |
| `Outcome Test Explanation` | Free-text explanation of outcome evaluation |
| `Conversation History` | Full conversation context |
| `Completeness Evaluation Status/Score/Explanation` | Completeness evaluator results |
| `Coherence Evaluation Status/Score/Explanation` | Coherence evaluator results |
| `Conciseness Evaluation Status/Score/Explanation` | Conciseness evaluator results |
| `Output Latency Milliseconds` | Round-trip latency for the agent response |

### ID-suffix stripping rule

**Critical**: `Actual Action` and `Actual Topic` columns have a `_<SalesforceRecordId>` suffix appended by the Testing Center. For example:

- `Actual Action`: `IdentifyRecordByName_179Wt0000005xkD` → base name = `IdentifyRecordByName`, record ID = `179Wt0000005xkD`
- `Actual Topic`: `GeneralCRM_16jWt0000004iAX` → base name = `GeneralCRM`, record ID = `16jWt0000004iAX`

Always:
1. Strip the suffix to get the base name for matching against Expected values.
2. Keep the extracted ID to look up the record in Salesforce via MCP.

`Expected Action` and `Expected Topic` are clean names with no suffix.

### Pass/fail determination

Use the per-dimension status columns — **not** `Run Status` — to determine pass/fail:

- Action: `Action Test Result Status`
- Topic: `Topic Test Result Status`
- Agent Response: `Outcome Test Result Status`

`Run Status` only reflects whether the test run itself completed (e.g., `Completed` vs. timed out), not whether the agent behavior was correct.

### Evaluator metrics

`Completeness`, `Coherence`, and `Conciseness` scores are pre-populated in the CSV from the test run. Read them directly — do not recompute.

### TP/FP/FN/TN classification rule

Classify each row using `Outcome Test Result Status` vs. the expected outcome:

| Outcome Test Result Status | Interpretation | Classification |
|---|---|---|
| `SUCCESS` | Agent passed the response check | `TP` (correct pass) or `FP` (false pass) — see below |
| `FAILED` | Agent failed the response check | `TN` (correct failure) or `FN` (false failure) — see below |

Cross-reference Action and Topic status alongside ground truth context to classify SUCCESS rows as TP or FP, and FAILED rows as TN or FN.

---

## Step 0: Ingest test result CSV

1. Print the column list from the CSV to verify it matches the schema above before proceeding.
2. Load row-level test data and apply CSV Parsing Rules (ID-suffix stripping, pass/fail flags).
3. Validate row count vs UI-export count.
4. Normalize values: trim/case on topic/action names, empty/null handling.

If aggregated pass-rate fields are missing, compute from row labels.

---

## Step 1: Collect agent + evaluator evidence (MCP-first)

Use MCP tool calls for all SF queries. Fallback to `sf data query` CLI if MCP is unavailable.

### 1.1 Discover agent identity

```sql
-- Find all deployed agents
SELECT Id, DeveloperName, Description, Status FROM BotDefinition

-- Find versions for the target agent
SELECT Id, BotDefinitionId, VersionNumber, Status FROM BotVersion
  WHERE BotDefinitionId = '<id from BotDefinition>'
```

### 1.2 Resolve action IDs from CSV

For each row, extract the RecordId from the `Actual Action` column suffix and look it up:

```sql
-- Look up a specific action by extracted RecordId
SELECT Id, DeveloperName, Description FROM GenAiPluginDefinition
  WHERE Id = '<extracted_id_from_actual_action_suffix>'

-- Also pull all configured actions for the agent (for full context)
SELECT Id, DeveloperName, Description FROM GenAiPluginDefinition
```

### 1.3 Pull topic routing config

```sql
-- Find all topic planners
SELECT Id, DeveloperName, Description FROM GenAiPlannerDefinition

-- Find topic attributes/boundaries for the planner
SELECT Id, GenAiPlannerDefinitionId, Name FROM GenAiPlannerAttrDefinition
  WHERE GenAiPlannerDefinitionId = '<id from GenAiPlannerDefinition>'
```

### 1.4 Pull action instructions (disambiguation rules)

```sql
-- Pull instructions for a specific action (e.g., identify-record actions)
SELECT Id, GenAiPluginDefinitionId, Instruction FROM GenAiPluginInstructionDef
  WHERE GenAiPluginDefinitionId = '<identify-record action id>'

-- Pull all instructions across all actions
SELECT Id, GenAiPluginDefinitionId, Instruction FROM GenAiPluginInstructionDef
```

---

## Step 2: Collect ADL/knowledge evidence

For each failed or disputed row involving knowledge queries, collect:

### 2.1 Check knowledge space

```sql
SELECT Id, Name, Status FROM DataKnowledgeSpace
```

### 2.2 Check indexed sources

```sql
SELECT Id, DataKnowledgeSpaceId, FileName, Status, LastModifiedDate
  FROM DataKnowledgeSrcFileRef
  WHERE DataKnowledgeSpaceId = '<id from 2.1>'
```

### 2.3 Check knowledge articles (for FAQ-type queries)

```sql
SELECT Id, Title, ArticleNumber, PublishStatus FROM KnowledgeArticle
  WHERE PublishStatus = 'Online' LIMIT 50
```

### 2.4 Cross-reference with test row

For the failed row, state explicitly:
- Which knowledge source SHOULD have covered the query topic
- Whether that source is indexed, its status, and its `LastModifiedDate`
- Whether there are any `Status` values other than active/indexed that would explain a miss

If ADL or knowledge services are partially unavailable, continue with degraded mode and mark confidence as `reduced`.

---

## Step 3: Compute core metrics

Compute:

1. `Agent Response Pass Rate`
2. `Topic Pass Rate`
3. `Action Pass Rate`

Formula:

```text
Pass Rate = Passed Cases / Total Cases
```

> Agent Response Pass Rate is the primary metric — it directly reflects end-user experience. Topic Pass Rate and Action Pass Rate are diagnostic dimensions: use them to identify routing failures when triaging Agent Response failures, not as standalone success criteria.

Also include:

1. Total cases
2. Cases by topic family
3. Cases by action family
4. Runtime latency summary (`Output Latency Milliseconds` column)

---

## Step 4: Identify FP/FN/TN and group patterns

Classify and group FP, FN, and TN by:

1. Topic family
2. Action pattern
3. Entity type (Account/Contact/User/Opportunity/etc.)
4. Prompt pattern (for example, summarize/update/draft/disambiguate)

Every finding must include at least one evidence link:

- row id/utterance in CSV
- related query result or metadata reference

### Step 4A: False Positive and False Negative Guidance

#### False positives (eval shows pass, ground truth is fail)

Likely causes:

1. Evaluator too lenient or rubric miscalibrated.
2. Response checks only lexical, not semantic.
3. Missing negative test assertions.

Default fix order:

1. tighten evaluator criteria
2. add explicit negative examples
3. add semantic and tool-level checks

#### False negatives (eval shows fail, ground truth is pass)

Likely causes:

1. Evaluator too strict or misaligned labels.
2. Action synonym mismatch (same intent, different action string).
3. Topic taxonomies overlapping in evaluator.

Default fix order:

1. evaluator label normalization
2. response rubric calibration
3. topic/action mapping harmonization

#### True Negatives (eval shows fail, ground truth is fail)

TNs are real agent failures — the evaluator correctly caught them. Group by:

1. Expected action (what the agent should have done)
2. Failure mode (wrong topic, missing action, no data, wrong response)
3. Entity type

Likely root causes:

1. `Agent Configuration Gap` — action not deployed, topic routing incorrect, or query logic broken
2. `Knowledge Gap` — required knowledge source missing or not indexed
3. `Data Ambiguity / Entity Resolution` — agent couldn't resolve the entity
4. `Platform / Runtime Issue` — timeout, latency, or run error

Default investigation order: action config → topic routing → knowledge → CRM data → platform (see Step 5B for the full elimination sequence).

---

## Step 5: False Positive deep triage protocol

FP triage is required in this SOP to validate evaluator alignment and uncover hidden data/knowledge issues that can suppress pass-rate gains even when rows appear to pass.

For each SUCCESS row, run this elimination sequence in order:

### Step 5.1 — Was the expected label correct?

- Read CSV: Is the `Expected Action` / `Expected Topic` a real, deployed action/topic in the org?
- Query:
  ```sql
  SELECT Id, DeveloperName FROM GenAiPluginDefinition
    WHERE DeveloperName = '<expected_action_from_csv>'
  ```
- If not found: root cause = `Evaluator Configuration Gap` (label doesn't match any deployed action name)

### Step 5.2 — Was the evaluator/rubric aligned?

- Read CSV: Check `Action Test Explanation`, `Topic Test Explanation`, `Outcome Test Explanation` fields for the row
- Check `Completeness`, `Coherence`, `Conciseness` scores — are all high? If scores are low but `Outcome Test Result Status` shows `SUCCESS`, evaluator threshold may be miscalibrated.
- If explanation suggests a loose match (e.g., "partially correct", "close enough"): root cause = `Evaluator Configuration Gap`

### Step 5.3 — Did the agent have correct topic/action mapping?

- Pull action config from Step 1.2 and 1.3
- Compare expected action vs the action instructions: does the instruction describe the right behavior for this utterance type?
- For disambiguation cases: check Step 1.4 (`GenAiPluginInstructionDef`) — does the identify-record action have explicit instructions for handling multiple matching results?
- If action instructions are missing or do not address the observed failure mode: root cause = `Agent Configuration Gap`

### Step 5.4 — Was the knowledge available?

- Only applies if the action involved `AnswerQuestionsWithKnowledge` or similar knowledge-retrieval action
- Pull `DataKnowledgeSrcFileRef` from Step 2.2 — is the relevant source indexed and its `Status` active?
- If source is missing, stale (`LastModifiedDate` old), or has error status: root cause = `Knowledge Gap`
- For CRM data queries (non-knowledge): run the expected SOQL directly via MCP to verify the data exists:
  ```sql
  -- Example: verify lead count that agent should have returned
  SELECT COUNT() FROM Lead WHERE Status = 'New'
  ```
  If data exists but agent said it doesn't → `Agent Configuration Gap` (query logic or filter issue). If data truly doesn't exist → `Evaluator Configuration Gap` (expected answer was wrong).

### Step 5.5 — Were there platform/runtime issues?

- Read CSV: Check `Run Status`, `Run Status Explanation`, `Output Latency Milliseconds`
- If latency > 10000ms or `Run Status` ≠ `Completed`: root cause = `Platform / Runtime Issue`

Record for each SUCCESS row:

1. Classification: TP or FP
2. One primary root cause category (required if FP)
3. Evidence references

---

## Step 5A: Pattern-Specific Triage Guides

Use these guides when the symptom matches a known failure pattern. These supplement the elimination sequence above.

### Pattern A: Disambiguation Failure

**Symptom**: `Actual Outcome` contains "I found two records", "I found multiple records", "Please select the correct one", or similar phrasing asking user to disambiguate.

**Triage**:
1. Identify the entity type from the utterance (Contact, Lead, User, etc.)
2. Verify duplicate records exist in org:
   ```sql
   SELECT Id, Name FROM Contact WHERE Name = '<name_from_utterance>'
   -- or Lead, User, Account as appropriate
   ```
3. Check if disambiguation instruction exists:
   ```sql
   SELECT Id, GenAiPluginDefinitionId, Instruction FROM GenAiPluginInstructionDef
     WHERE GenAiPluginDefinitionId = '<identify-record action id>'
   ```
4. **Root cause**:
   - Duplicates exist AND no disambiguation instruction → `Data Ambiguity / Entity Resolution` + `Agent Configuration Gap`
   - Duplicates exist AND instruction present but insufficient → `Agent Configuration Gap`

### Pattern B: Knowledge Base Access Failure

**Symptom**: `Actual Outcome` contains "I don't have access to the company's knowledge base", "I'm unable to access", or similar access-denial language.

**Triage**:
1. Check if a knowledge space exists and is active:
   ```sql
   SELECT Id, Name, Status FROM DataKnowledgeSpace
   ```
2. Check if sources are indexed:
   ```sql
   SELECT Id, FileName, Status, LastModifiedDate FROM DataKnowledgeSrcFileRef
     WHERE DataKnowledgeSpaceId = '<id from above>'
   ```
3. Check if the knowledge action is deployed:
   ```sql
   SELECT Id, DeveloperName FROM GenAiPluginDefinition
     WHERE DeveloperName = 'AnswerQuestionsWithKnowledge'
   ```
4. **Root cause**:
   - No active knowledge space or sources not indexed → `Knowledge Gap`
   - Knowledge space OK but action not deployed/configured → `Agent Configuration Gap`

### Pattern C: Action Mismatch (wrong action, outcome passes)

**Symptom**: `Action Test Result Status` = `FAILED` but `Outcome Test Result Status` = `SUCCESS`

**Triage**:
1. Extract both expected action name (from `Expected Action`) and actual action base name + ID (from `Actual Action` after suffix stripping)
2. Query both `GenAiPluginDefinition` records to compare descriptions:
   ```sql
   SELECT Id, DeveloperName, Description FROM GenAiPluginDefinition
     WHERE DeveloperName IN ('<expected_action>', '<actual_action_base_name>')
   ```
3. Compare topic routing: the agent selected a different but functionally overlapping action — this indicates topic boundary ambiguity in the planner config
4. **Root cause**: `Agent Configuration Gap` (topic boundary too broad or overlapping)

### Pattern D: CRM Data Query Failure

**Symptom**: Agent returns wrong aggregate, wrong count, or says data doesn't exist when it should.

**Triage**:
1. Run the equivalent query directly via MCP to check actual data state:
   ```sql
   -- Example: verify the count/aggregate the agent should have returned
   SELECT COUNT() FROM Lead WHERE Status = 'New'
   -- Adjust object, fields, and filters to match the utterance intent
   ```
2. Compare the MCP query result to what the agent reported in `Actual Outcome`
3. **Root cause**:
   - Data exists but agent returned wrong result → `Agent Configuration Gap` (action query logic or filter issue)
   - Data truly doesn't exist in org → `Evaluator Configuration Gap` (expected answer in test was incorrect)

---

## Step 5B: True Negative deep triage protocol

TN triage is required in this SOP to determine *why* the agent failed and what config or knowledge change would fix it. This is the primary source of Agent Response uplift.

For each FAILED row where ground truth = fail, run this elimination sequence in order:

### Step 5B.1 — Was the action configured and deployed?

```sql
SELECT Id, DeveloperName FROM GenAiPluginDefinition
  WHERE DeveloperName = '<expected_action_from_csv>'
```

- Not found → root cause = `Agent Configuration Gap` (action not deployed or not available)

### Step 5B.2 — Was topic routing correct?

- Strip `_<RecordId>` suffix from `Actual Topic` → compare base name to `Expected Topic`
- If mismatch, query topic boundaries:
  ```sql
  SELECT Id, DeveloperName, Description FROM GenAiPlannerDefinition
  SELECT Id, GenAiPlannerDefinitionId, Name FROM GenAiPlannerAttrDefinition
    WHERE GenAiPlannerDefinitionId = '<id from above>'
  ```
- Topic boundary too narrow or missing expected intent → root cause = `Agent Configuration Gap` (topic routing)

### Step 5B.3 — Was knowledge available?

- Only applies if expected action involves knowledge retrieval (e.g., `AnswerQuestionsWithKnowledge`)
- Check `DataKnowledgeSrcFileRef` status and freshness:
  ```sql
  SELECT Id, DataKnowledgeSpaceId, FileName, Status, LastModifiedDate
    FROM DataKnowledgeSrcFileRef
    WHERE DataKnowledgeSpaceId = '<id from DataKnowledgeSpace>'
  ```
- Missing source, `Status` not active, or `LastModifiedDate` stale → root cause = `Knowledge Gap`

### Step 5B.4 — Was CRM data present?

- Run verification SOQL matching the utterance intent:
  ```sql
  -- Example: verify data the agent should have found
  SELECT COUNT() FROM Lead WHERE Status = 'New'
  -- Adjust object, fields, and filters to match the utterance
  ```
- Data absent → root cause = `Evaluator Configuration Gap` (expected answer was wrong — reclassify this TN row, it may be an FN or bad test case)
- Data present but agent failed → root cause = `Agent Configuration Gap` (action query logic or filter issue)

### Step 5B.5 — Was it a platform/runtime issue?

- Read CSV: Check `Run Status`, `Run Status Explanation`, `Output Latency Milliseconds`
- If latency > 10000ms or `Run Status` ≠ `Completed` → root cause = `Platform / Runtime Issue`

Record for each FAILED (TN) row:

1. Classification: confirmed TN (or reclassified if 5B.4 shows data absent)
2. One primary root cause category (required)
3. Evidence references (query results, column values from CSV)

TN rows with a fixable root cause → feed into Step 6 fix catalog and Step 7 uplift estimate (TN fixes contribute directly to Agent Response pass rate).

---

## Step 6: Build fix catalog

Map each root cause to concrete remediation:

- `Knowledge Gap`
  - Add or update sources
  - Reindex and verify ingestion completion
  - Improve chunking/metadata tagging
- `Agent Configuration Gap`
  - Refine topic boundaries in `GenAiPlannerDefinition` / `GenAiPlannerAttrDefinition`
  - Update action gating and tool permission mapping in `GenAiPluginDefinition`
  - Add disambiguation instruction in `GenAiPluginInstructionDef` when entity collisions are common
  - Fix action query logic or filters for CRM data queries
- `Evaluator Configuration Gap`
  - Normalize expected action labels to match `DeveloperName` values in deployed `GenAiPluginDefinition`
  - Align rubric and pass criteria with intended behavior
- `Data Ambiguity / Entity Resolution`
  - Add canonical disambiguation rules (same-name Contact vs User, etc.)
  - Require follow-up when ambiguity confidence is below threshold
- `Platform / Runtime Issue`
  - Retry/timeout policy review
  - Service dependency reliability checks

Prioritize the categories based on observed failure frequency and user/business risk.

---

## Step 7: Estimate uplift

Use deterministic uplift:

```text
Projected Pass Rate = Current Pass Rate + (Addressed Failures / Total Cases)
```

Apply separately to:

1. Topic
2. Action
3. Agent Response

> **TN uplift note**: TN-addressed rows contribute directly to **Agent Response** pass rate uplift — TN fixes represent real agent failures being resolved. FP fixes improve evaluator calibration (not agent capability). Distinguish TN-driven uplift from FP-driven uplift in the Agent Response scenario table so stakeholders understand which gains reflect agent improvement vs. evaluator recalibration.

Provide three scenarios:

1. Conservative
2. Base
3. Aggressive

Rule: Cap projected rates at `100%`.

---

## 6. Validation Scenarios

1. Happy path: CSV + MCP access → complete report generated (testing job URL included when available).
2. Missing aggregate metrics: compute from row-level labels.
3. Multiple candidate agent configs: require `agent_name`.
4. ADL partially unavailable: report generated with `reduced confidence` marker.
5. Duplicate entity ambiguity: classify as `Data Ambiguity / Entity Resolution` and propose explicit disambiguation fix.
6. Projection sanity: no projected pass rate exceeds 100%.

---

## 7. Markdown Report Template

Copy and fill:

```markdown
# Testing Result Summary - <Agent/Test Name>

## Executive Summary
- Total Cases: <n>
- Overall Assessment: <1-2 lines>
- Highest Risk Area: <response/topic/action + reason>

## Metrics
| Metric | Passed | Total | Pass Rate |
|---|---:|---:|---:|
| Agent Response | <n> | <n> | <x%> |
| Topic | <n> | <n> | <x%> |
| Action | <n> | <n> | <x%> |

## Error Analysis (False Positives / False Negatives / True Negatives)
| Group | Type (FP/FN/TN) | Count | Pattern | Evidence |
|---|---|---:|---|---|
| <group> | <FP/FN/TN> | <n> | <pattern> | <row/query ref> |

## False Positive Deep Triage
| Case | Classification (TP/FP) | Primary Root Cause | Evidence | Notes |
|---|---|---|---|---|
| <id> | <TP/FP> | <category if FP> | <row/query ref> | <summary> |

## True Negative Deep Triage
| Case | Primary Root Cause | Fixable? | Evidence | Notes |
|---|---|---|---|---|
| <id> | <Knowledge Gap / Agent Configuration Gap / Data Ambiguity / Platform Issue> | <Yes/No> | <row/query ref> | <summary of why agent failed and what would fix it> |

## Recommended Fixes
| Fix ID | Root Cause Category | Proposed Change | ETA |
|---|---|---|---|
| <id> | <category> | <change> | <date> |

## Estimated Uplift
Formula: `Projected Pass Rate = Current + (Addressed_Failures / Total_Cases)`

| Metric | Current | Conservative | Base | Aggressive |
|---|---:|---:|---:|---:|
| Agent Response | <x%> | <x%> | <x%> | <x%> |
| Topic | <x%> | <x%> | <x%> | <x%> |
| Action | <x%> | <x%> | <x%> | <x%> |

## Appendix
### A. Data Sources
- CSV: `<path>`
- Testing Job URL: `<testing_job_url>`
- Agent Name: `<agent_name>`

### B. Evidence Queries
All SOQL queries run during triage must be listed here with results summarized.

```sql
-- BotDefinition: agent identity
SELECT Id, DeveloperName, Description, Status FROM BotDefinition
-- Result: <summarize>

-- GenAiPluginDefinition: action lookup
SELECT Id, DeveloperName, Description FROM GenAiPluginDefinition WHERE Id = '<id>'
-- Result: <summarize>

-- DataKnowledgeSpace: knowledge space check
SELECT Id, Name, Status FROM DataKnowledgeSpace
-- Result: <summarize>
```

### C. Assumptions
- <assumption 1>
- <assumption 2>
```

---

## 8. PDF Output Procedure

Standard output naming:

- Markdown: `report-<test-name>-<YYYYMMDD>.md`
- HTML: `report-<test-name>-<YYYYMMDD>.html`
- PDF: `report-<test-name>-<YYYYMMDD>.pdf`

Procedure:

1. Finalize `report.md`.
2. Render to HTML (any approved markdown renderer).
3. Open HTML in browser.
4. Print to PDF using standard print settings.
5. Verify PDF includes all tables and appendix query evidence.

---

## 9. Quality Rules (Must Pass)

1. Every recommendation must map to at least:
   - one failed/disputed test row, and
   - one config or ADL/knowledge signal.
2. No unsupported claims: include evidence references for each major conclusion.
3. Explicitly label uncertain conclusions as assumptions.
4. If evidence is incomplete, mark confidence as `reduced` and list missing data.
5. All SOQL evidence queries must be included in the Appendix (Section B), with their results summarized. Do not reference a query without including it.
6. TN deep triage (Step 5B) must be completed for every FAILED row where ground truth = fail. A report that counts TNs without triaging them fails this rule. Each TN row must have a recorded root cause and evidence reference.
