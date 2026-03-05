---
name: agentforce-testing-analysis
description: Use when analyzing Salesforce Agentforce Testing Center CSV exports, triaging agent test failures, classifying root causes, or producing evaluation summary reports from Agentforce test result data.
---

# Agentforce Testing Analysis

> **Org:** <YOUR_ORG_ALIAS> &nbsp;|&nbsp; **Username:** <YOUR_ORG_USERNAME> &nbsp;|&nbsp; **Org ID:** <YOUR_ORG_ID>
> **Agent:** Copilot for Salesforce &nbsp;|&nbsp; **API Name:** Copilot_for_Salesforce &nbsp;|&nbsp; **Bot ID:** <BOT_ID> &nbsp;|&nbsp; **Planner ID:** <PLANNER_ID> &nbsp;|&nbsp; **Created by:** <ANALYST_NAME>

> Disclaimer: This report only have mocked data (name, contact, etc.) from a Sandbox Demo Org (SDO). No real sensitive data. 

## Overview

Structured workflow for analyzing Agentforce Testing Center CSV exports, classifying failures, triaging root causes via Salesforce MCP queries, and producing reports. 

**Access layer**: Salesforce MCP first; `sf data query` CLI as fallback. No manual screenshots.

---

## CSV Parsing Rules (Apply First)

### ID-suffix stripping (critical)

`Actual Action` and `Actual Topic` columns have `_<SalesforceRecordId>` appended:
- `IdentifyRecordByName_179Wt0000005xkD` → base name: `IdentifyRecordByName`, record ID: `179Wt0000005xkD`
- `GeneralCRM_16jWt0000004iAX` → base name: `GeneralCRM`, record ID: `16jWt0000004iAX`

`Expected Action` / `Expected Topic` are clean names — no suffix.

Strip suffix → match base name against Expected. Keep extracted ID → query SF for config details.

### Pass/fail columns

Use per-dimension status (NOT `Run Status`):
- Action: `Action Test Result Status`
- Topic: `Topic Test Result Status`
- Agent Response: `Outcome Test Result Status`

Values: `SUCCESS` / `FAILED`

Evaluator quality metrics (`Completeness`, `Coherence`, `Conciseness`) are pre-populated — read directly.

### Row Status Dimensions

Each row has three independent status dimensions (`SUCCESS`/`FAILED`):
- **Action** — did the agent invoke the right action?
- **Topic** — was the conversation routed to the right topic?
- **Agent Response** — did the agent's response meet the evaluator rubric?

Rows are grouped and reported by **root cause category**, not by TP/FP/TN/FN. Any row where at least one dimension is `FAILED`, or where Action/Topic pass but Agent Response seems suspect, is a candidate for triage. Root cause triage (Step 5) determines the organizing category for every investigated row.

Root cause categories:
- `Knowledge Gap — Infrastructure` (no DataKnowledgeSpace, no sources indexed, or `AnswerQuestionsWithKnowledge` action not deployed)
- `Knowledge Gap — Content` (infrastructure set up but specific article/document missing, stale, or not indexed)
- `Agent Configuration Gap` (topic boundary, action wiring, disambiguation rules)
- `Data Ambiguity / Entity Resolution` (multiple matching records, no auto-select rule)
- `Evaluator Configuration Gap` (incorrect labels, misaligned rubric, or wrong expected data)
- `Platform / Runtime Issue` (timeouts, latency spikes, run-status errors)

---

## SF Objects → Triage Targets

| Target | Objects |
|---|---|
| Agent identity | `BotDefinition`, `BotVersion` |
| Topic routing | `GenAiPlannerDefinition`, `GenAiPlannerAttrDefinition` |
| Actions/tools | `GenAiPluginDefinition`, `GenAiPluginFunctionDef`, `GenAiPluginInstructionDef` |
| Knowledge base | `DataKnowledgeSpace`, `DataKnowledgeSrcFileRef` |
| Knowledge articles | `KnowledgeArticle`, `KnowledgeArticleVersion` |
| Disambiguation rules | `GenAiPluginInstructionDef` (scoped to identify-record action) |

---

## Workflow Steps

**Step 0 — Ingest CSV**: Print column list to verify schema. Apply ID-suffix stripping. Validate row count.

**Step 1 — Agent evidence** (MCP queries):
```sql
SELECT Id, DeveloperName, Description, Status FROM BotDefinition
SELECT Id, DeveloperName, Description FROM GenAiPluginDefinition WHERE Id = '<extracted_id>'
SELECT Id, DeveloperName, Description FROM GenAiPlannerDefinition
SELECT Id, GenAiPluginDefinitionId, Instruction FROM GenAiPluginInstructionDef
  WHERE GenAiPluginDefinitionId = '<identify-record action id>'
```

**Step 2 — Knowledge evidence**:
```sql
-- Infrastructure check (Knowledge Gap — Infrastructure if these return empty/inactive)
SELECT Id, Name, Status FROM DataKnowledgeSpace
SELECT Id, DeveloperName FROM GenAiPluginDefinition WHERE DeveloperName = 'AnswerQuestionsWithKnowledge'

-- Content check (Knowledge Gap — Content if space/action exist but sources are missing/stale)
SELECT Id, DataKnowledgeSpaceId, FileName, Status, LastModifiedDate FROM DataKnowledgeSrcFileRef
  WHERE DataKnowledgeSpaceId = '<id>'
SELECT Id, Title, ArticleNumber, PublishStatus FROM KnowledgeArticle WHERE PublishStatus = 'Online' LIMIT 50
```

**Step 3 — Compute metrics**: Agent Response / Topic / Action pass rates = Passed / Total. Also compute latency summary from `Output Latency Milliseconds` (min / median / max). Agent Response is the primary metric (end-user impact); Topic and Action are diagnostic dimensions used when triaging Agent Response failures.

**Step 4 — Group failures by root cause** — for each failed or disputed row, classify by root cause category. Group by topic family, action pattern, and entity type within each category.

**Step 5 — Root Cause Triage Protocol** (run in order for any row needing investigation; applies whether the evaluator passed or failed the row):

> **Note — two investigative contexts:**
> - Row passed evaluator (`Outcome = SUCCESS`) but Action or Topic failed, or the response looks suspect → evaluator calibration may be the issue
> - Row failed evaluator (`Outcome = FAILED`) → real agent failure; triage determines root cause and informs fixes

Run this elimination sequence:

1. **Label/action deployed?** → `SELECT Id, DeveloperName FROM GenAiPluginDefinition WHERE DeveloperName = '<expected_action>'` — not found = `Evaluator Configuration Gap` (label mismatch) or `Agent Configuration Gap` (action missing)
2. **Rubric aligned?** → Check explanation fields + Completeness/Coherence/Conciseness scores; if rubric is too lenient = `Evaluator Configuration Gap`
3. **Topic routing correct?** → Compare `Actual Topic` base name vs `Expected Topic`; if mismatch, check `GenAiPlannerDefinition` / `GenAiPlannerAttrDefinition` boundaries → `Agent Configuration Gap`
4. **Action mapping correct?** → Compare `GenAiPluginInstructionDef` instructions to expected behavior; mismatch = `Agent Configuration Gap`. When the root cause is traced to `GenAiPluginInstructionDef`, the deep triage entry **must**:
   - Quote the exact `Instruction` field value from the queried record (verbatim, in a blockquote)
   - Immediately follow with the proposed replacement instruction text (in a second blockquote labeled "Proposed instruction")

   Example format:
   ```
   **Current instruction** (GenAiPluginInstructionDef `<Id>`):
   > <verbatim Instruction field text>

   **Proposed instruction**:
   > <new instruction text that fixes the issue>
   ```
5. **Knowledge available?** → For knowledge-retrieval actions, use a two-step approach:

   **Step 1 — Infrastructure confirmation**:
   ```sql
   SELECT Id, Name, Status FROM DataKnowledgeSpace
   SELECT Id, DeveloperName FROM GenAiPluginDefinition WHERE DeveloperName = 'AnswerQuestionsWithKnowledge'
   ```
   Empty/inactive/missing = `Knowledge Gap — Infrastructure`.

   **Step 2 — Relevance-filtered article query (for content triage)**:
   Extract 1–3 keywords from the utterance, then run:
   ```sql
   SELECT Id, Title, ArticleNumber, PublishStatus FROM KnowledgeArticle
     WHERE PublishStatus = 'Online'
     AND (Title LIKE '%<keyword1>%' OR Title LIKE '%<keyword2>%')
     LIMIT 20
   ```
   If no title matches, fall back to a broader `LIMIT 50` query and note that no topically relevant articles were found.

   - Infrastructure confirmed but no relevant articles found = `Knowledge Gap — Content` (article missing or not published)
   - Relevant article exists with `PublishStatus = 'Online'` but agent still fails → also check `DataKnowledgeSrcFileRef`: if no record links it to the `DataKnowledgeSpace`, reclassify as `Knowledge Gap — Infrastructure` (article not connected to the knowledge space)

   **In the deep triage entry for any knowledge-related row**, list the relevant articles found as a markdown table (columns: ArticleNumber, Title, PublishStatus) — do not just reference them in prose.
6. **CRM data present?** → For person-name queries, always check **both** objects:
   ```sql
   -- External contacts
   SELECT Id, Name, Email FROM Contact WHERE Name = '<name_from_utterance>'
   -- Internal users/employees
   SELECT Id, Name, Email FROM User WHERE Name = '<name_from_utterance>' AND IsActive = true
   ```
   For other CRM queries, run SOQL matching utterance intent. Data absent = `Evaluator Configuration Gap` (reclassify); data present but agent failed = `Agent Configuration Gap`

   For **lead/new-record queries** (e.g. "new leads", "leads created recently"), run two counts to disambiguate root cause:
   ```sql
   SELECT COUNT() FROM Lead                                          -- total all-time
   SELECT COUNT() FROM Lead WHERE CreatedDate = THIS_YEAR           -- this year only
   ```
   Report both numbers. If total > 0 but this-year = 0 → likely `Evaluator Configuration Gap` (agent was right that there are no recent leads); if both > 0 but agent said "no data" → `Agent Configuration Gap`.
7. **Platform issue?** → Check `Run Status`, latency > 10000ms → `Platform / Runtime Issue`

Record root cause + evidence for each investigated row. Rows where agent failure is confirmed → feed into Step 6 fix catalog and Step 7 uplift (confirmed agent failures drive Agent Response pass rate improvement; evaluator recalibrations are tracked separately).

**Step 6 — Fix catalog**:

| Priority | Root Cause | Fix Target |
|---|---|---|
| 🔴 P1 | `Knowledge Gap — Infrastructure` | Create `DataKnowledgeSpace`; index sources in `DataKnowledgeSrcFileRef`; deploy `AnswerQuestionsWithKnowledge` action via `GenAiPluginDefinition` |
| 🔴 P1 | `Knowledge Gap — Content` | Add missing articles/documents to `DataKnowledgeSrcFileRef`; republish stale `KnowledgeArticle` records; re-trigger indexing |
| 🔴 P1 | `Agent Configuration Gap` | Refine `GenAiPlannerDefinition` boundaries; update `GenAiPluginDefinition` permissions; add disambiguation rules in `GenAiPluginInstructionDef`. **When fix requires editing `GenAiPluginInstructionDef`**: quote current `Instruction` verbatim and provide the full replacement text in the report. |
| 🟡 P2 | `Data Ambiguity / Entity Resolution` | Add canonical disambiguation rules in `GenAiPluginInstructionDef` |
| 🟢 P3 | `Evaluator Configuration Gap` | Normalize labels to match `DeveloperName` in deployed actions; recalibrate rubric |
| 🟢 P3 | `Platform / Runtime Issue` | Review retry/timeout policy |

**Step 7 — Estimate uplift**: `Projected Rate = Current + (Addressed / Total)`. Three scenarios: conservative / base / aggressive. Apply separately to Agent Response, Topic, and Action. Cap projected rates at 100%. Note: rows where confirmed agent failures are fixed contribute to Agent Response uplift; rows where the fix is evaluator recalibration are tracked separately — distinguish these in the Agent Response scenario table.

---

## Pattern Quick Reference

| Pattern | Symptom | Root Cause |
|---|---|---|
| **A: Disambiguation** | "I found two records / please select" | `Data Ambiguity / Entity Resolution` + `Agent Configuration Gap` |
| **B: Knowledge access** | "I don't have access to the knowledge base" | First check infrastructure: `SELECT Id, Name, Status FROM DataKnowledgeSpace` + `SELECT Id, DeveloperName FROM GenAiPluginDefinition WHERE DeveloperName = 'AnswerQuestionsWithKnowledge'` — empty/missing = `Knowledge Gap — Infrastructure`. If space and action exist but agent still fails = `Knowledge Gap — Content` (source not indexed) or `Agent Configuration Gap` (action not wired to topic) |
| **C: Action mismatch** | Action FAILED, Agent Response SUCCESS | `Agent Configuration Gap` (topic boundary overlap) |
| **D: CRM data query** | Wrong count / "data doesn't exist" / person not found | For person-name queries, check both objects: `SELECT Id, Name, Email FROM Contact WHERE Name = '<name>'` and `SELECT Id, Name, Email FROM User WHERE Name = '<name>' AND IsActive = true`. For other queries, run SOQL matching utterance intent. Data absent = `Evaluator Configuration Gap`; data present but agent failed = `Agent Configuration Gap` |
| **E: Knowledge miss** | Agent gives generic/incorrect answer to knowledge question, outcome FAILED | `Knowledge Gap — Content` — required source not indexed or stale. Check `DataKnowledgeSrcFileRef` Status + LastModifiedDate. **Also check**: if `KnowledgeArticle` record exists with `PublishStatus = 'Online'` but no `DataKnowledgeSrcFileRef` links it to the `DataKnowledgeSpace`, the gap is missing infrastructure connection → reclassify as `Knowledge Gap — Infrastructure`. If no space exists at all, escalate to `Knowledge Gap — Infrastructure` |
| **F: Action unavailable** | Agent used fallback action or failed to invoke expected action, outcome FAILED | `Agent Configuration Gap` — expected action not deployed or topic boundary too narrow. Verify: `SELECT Id, DeveloperName FROM GenAiPluginDefinition WHERE DeveloperName = '<expected_action>'` |

---

## Report Section Order

1. Executive Summary → 2. Metrics → 3. Error Analysis (failures grouped by root cause) → 4. Root Cause Deep Triage → 5. Recommended Fixes → 6. Estimated Uplift → 7. Appendix (all SOQL + results summarized)

### Deep Triage Entry Format

Every investigated row **must open** with this 4-row comparison table before any narrative:

| Field | Expected | Actual |
|---|---|---|
| Topic | `<Expected Topic name>` | `<Actual Topic base name>` ✓/✗ |
| Action | `<expected action chain, e.g. IdentifyRecordByName → UpdateRecordFields>` | `<actual action(s) invoked>` ✓/✗ |
| Agent Response | `"<verbatim Expected Outcome text>"` | `"<verbatim Actual Outcome text>"` |
| Root Cause | — | `<root cause category>` + one-line description |

**Rules**:
- **Topic**: strip the ID suffix from `Actual Topic`; append ✓ if base names match, ✗ if not
- **Action**: show the full expected chain (e.g., `A → B → C`) vs. what actually ran; append ✓ if complete, ✗ if truncated or wrong
- **Agent Response**: quote `Actual Outcome` column text verbatim — never summarize or paraphrase (per quality rule 6)
- **Root Cause**: `Expected` column is always `—`; `Actual` column lists category + brief phrase (e.g., `Data Ambiguity / Entity Resolution` + `Agent Configuration Gap (no auto-select rule)`)

After the table, present in this order:
1. **Utterance** — the exact user utterance from the CSV
2. **Evidence** — instruction text, CRM query results, knowledge query results (whichever apply)
3. **Root Cause** — category + narrative explanation, supported by evidence above
4. **Proposed Fix** — concrete remediation steps

**CRM ground truth formatting**: If a CRM query returns multiple records, render them as a simple markdown table (Id, Name, and one or two key fields) rather than prose, so the results are easy to scan.

**For knowledge-related rows**: include a "Relevant Knowledge Articles" subsection within the Evidence section, with a markdown table of articles whose titles match keywords from the utterance:

| ArticleNumber | Title | PublishStatus |
|---|---|---|
| `<ArticleNumber>` | `<Title>` | `<PublishStatus>` |

If no articles match the utterance keywords, state that explicitly (e.g., "No published articles found with titles matching keywords from this utterance.").

Naming: `report-<test-name>-<YYYYMMDD>-<HHMM>.md` / `.html` / `.pdf`

where `<HHMM>` is the **local** wall-clock time at report-generation time (24-hour, e.g. `1435` for 2:35 PM).

Generate the timestamp with Python:
```python
from datetime import datetime
ts = datetime.now().strftime('%Y%m%d-%H%M')  # e.g. "20260304-1435"
report_name = f"report-{test_name}-{ts}"     # e.g. "report-3-3-CRM-05useUI10testcases-20260304-1435"
```

**HTML output** — after the .md is finalized, generate the HTML report:

```bash
# Install markdown library if not present (one-time)
python -m pip install markdown --quiet

# Convert to styled HTML
python - <<'EOF'
import markdown, pathlib, sys

src = pathlib.Path(sys.argv[1])
html_path = src.with_suffix('.html')

css = """
body{font-family:system-ui,sans-serif;max-width:960px;margin:40px auto;padding:0 24px;color:#1a1a1a;line-height:1.6}
h1{font-size:1.8em;border-bottom:2px solid #0070d2;padding-bottom:8px}
h2{font-size:1.3em;color:#0070d2;margin-top:2em}
h3{font-size:1.1em;color:#444}
table{border-collapse:collapse;width:100%;margin:1em 0;font-size:.9em}
th{background:#0070d2;color:#fff;padding:8px 12px;text-align:left}
td{border:1px solid #ddd;padding:7px 12px}
tr:nth-child(even)td{background:#f8f9fa}
code{background:#f4f5f7;padding:2px 6px;border-radius:3px;font-size:.9em}
pre{background:#f4f5f7;padding:16px;border-radius:6px;overflow-x:auto}
pre code{background:none;padding:0}
blockquote{border-left:4px solid #0070d2;margin:0;padding:4px 16px;color:#555}
"""

body = markdown.markdown(src.read_text(encoding='utf-8'), extensions=['tables','fenced_code'])
html_path.write_text(f'<!DOCTYPE html><html><head><meta charset="utf-8"><title>{src.stem}</title><style>{css}</style></head><body>{body}</body></html>', encoding='utf-8')
print(f"Written: {html_path}")
EOF
python gen_html.py "report/report-<test-name>-<YYYYMMDD>-<HHMM>.md"
```

Replace `<report-filename>` with the actual .md file name. For PDF: open the .html in a browser and print → Save as PDF.

**Quality rules**:
1. Every recommendation must map to ≥1 failed/disputed row + ≥1 config or knowledge signal
2. No unsupported claims — include evidence references for each major conclusion
3. Uncertain conclusions labeled as assumptions
4. If evidence is incomplete, mark confidence `reduced` and list missing data
5. All SOQL queries run during triage must appear in the Appendix with results summarized
6. In all deep triage tables, quote the `Actual Outcome` column text verbatim — do not summarize or paraphrase the agent's response

---

## Full SOP Reference

`sop/testing-results-sop.md` — complete SOQL for all steps, report template, PDF procedure, validation scenarios.
