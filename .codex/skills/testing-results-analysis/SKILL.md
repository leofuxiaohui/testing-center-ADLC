---
name: testing-results-analysis
description: Analyze Agentforce Testing Center results and produce an evidence-based summary with pass rates, FP/FN grouping, TN root-cause triage, prioritized fixes, and projected uplift. Use when given a testing-result CSV (and optionally testing job URL) and asked for evaluation summary, recommendation report, false-positive/false-negative analysis, or pass-rate improvement plan.
---

# Testing Results Analysis

## Overview

Use this skill to convert Agentforce test outputs into a decision-ready report.
Focus on evidence-backed diagnosis and fix prioritization, not generic advice.

## Inputs and Outputs

Required inputs:
- `test_result_csv_path`
- `target_org` (CLI auth target for `sf --target-org`)

Recommended inputs:
- `testing_job_url`
- `agent_name` (required when multiple candidate agent configs exist)
- `time_window_start` / `time_window_end`

Required outputs:
- `report.md`
- `report.html`
- `report.pdf` (optional; from markdown -> HTML -> print to PDF)

Default output directory:
- `C:/Users/ran.fu/Desktop/project-Indeed-proxy/report`

Save artifacts here unless the user explicitly asks for another path.

## Classification Convention

Classify each analyzed row as:
- `TP`: expected fail, observed fail
- `FP`: expected pass, observed fail
- `FN`: expected fail, observed pass
- `TN`: expected pass, observed pass

Interpretation rule:
- `positive` means observed fail
- `negative` means observed pass

## Workflow

1. Ingest CSV and normalize row-level fields.
2. Collect agent/evaluator evidence via API/metadata (discovery-first).
3. Collect ADL/knowledge evidence for disputed cases.
4. Compute topic/action/response pass rates.
5. Group FP/FN by topic, action pattern, entity type, and prompt pattern.
6. Apply FP/FN guidance before TN triage.
7. Deep-triage TN with elimination checks:
   - expected label correctness
   - evaluator/rubric correctness
   - topic/action/tool mapping correctness
   - ADL/knowledge availability/freshness
   - runtime/platform issues
8. Build fix catalog with owner, effort, efficacy, and ETA.
9. Estimate uplift:
   - `Projected = Current + (Fixable Failures * Expected Fix Efficacy / Total Cases)`
   - provide conservative/base/aggressive scenarios
   - cap at 100%

## Root-Cause Categories

- `Knowledge Gap`
- `Agent Configuration Gap` (topic/action/response/tooling)
- `Data Ambiguity / Entity Resolution`
- `Evaluator Configuration Gap`
- `Platform / Runtime Issue`

## CLI Query Pattern

Use discovery-first query patterns:

```bash
sf data query --target-org <target_org> --use-tooling-api \
  --query "SELECT QualifiedApiName FROM EntityDefinition WHERE QualifiedApiName LIKE 'Bot%' OR QualifiedApiName LIKE 'AiEval%' OR QualifiedApiName LIKE 'GenAi%' ORDER BY QualifiedApiName"
```

Then run targeted evaluator, config, and ADL evidence queries based on discovered object names in the org.

## Quality Bar

Every recommendation must map to:
1. at least one failed/disputed test row, and
2. at least one config or ADL/knowledge signal.

If evidence is incomplete, mark confidence as `reduced`.

## Report Structure

Use this section order in `report.md`:
1. Executive Summary
2. Metrics
3. Error Analysis (FP/FN grouped)
4. True Negative Deep Triage
5. Recommended Fixes
6. Estimated Uplift
7. Appendix (queries, evidence links, assumptions)

Use [references/report-template.md](references/report-template.md) as the default output scaffold.

When generating artifacts, write:
- Markdown report to `C:/Users/ran.fu/Desktop/project-Indeed-proxy/report`
- HTML report to `C:/Users/ran.fu/Desktop/project-Indeed-proxy/report`

## Notes

- Prefer API/metadata evidence over screenshots.
- Treat `testing_job_url` as recommended, not required.
