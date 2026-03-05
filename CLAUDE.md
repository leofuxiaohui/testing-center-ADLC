# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# CLAUDE.md — project-Testing-Center-ADLC

Salesforce Agentforce testing & evaluation workspace. No build system, no test runner, no deploys.

## Workflows

1. **Testing Center analysis**: CSV from `downloaded-testing-results/` → invoke `agentforce-testing-analysis` skill → output to `report/`
2. **Comparative eval report**: CSVs + agent prompt → follow `Indeed-example/eval-sop.md` → run `Indeed-example/eval_playbook.py` → HTML report
3. **Org API queries**: Salesforce MCP first; `sf data query` CLI as fallback

## Commands

```bash
sf org list                                                   # list authenticated orgs
sf data query --target-org <alias> --query "SELECT ..."       # SOQL
sf data query --target-org <alias> --use-tooling-api --query "SELECT QualifiedApiName FROM EntityDefinition WHERE QualifiedApiName LIKE 'Bot%'"  # Tooling API
cd Indeed-example && python eval_playbook.py                  # generate HTML eval report (stdlib only)
```

## Key Files

| Path | Purpose |
|---|---|
| `.claude/skills/agentforce-testing-analysis/SKILL.md` | Primary analysis skill — step-by-step workflow invoked by the `agentforce-testing-analysis` skill |
| `downloaded-testing-results/*.csv` | Testing Center CSV exports |
| `sop/testing-results-sop.md` | Detailed SOP reference (longer form; skill is the working version) |
| `Indeed-example/eval-sop.md` | Eval playbook for workflow 2 |
| `Indeed-example/eval_playbook.py` | HTML report generator |
| `report/` | Output directory |
| `sop/sobjects-v66.json` | Cached SF object list (v66) |
| `sop/tooling-sobjects-v66.json` | Cached Tooling API object list (v66) |

## Analysis Architecture

The analysis skill (`SKILL.md`) defines a 7-step pipeline:

1. **Ingest CSV** — column validation, ID-suffix stripping on `Actual Action`/`Actual Topic`, pass/fail flag computation
2. **Collect agent evidence** — MCP queries for `BotDefinition`, `GenAiPluginDefinition`, `GenAiPlannerDefinition`, `GenAiPluginInstructionDef`
3. **Collect knowledge evidence** — MCP queries for `DataKnowledgeSpace`, `DataKnowledgeSrcFileRef`, `KnowledgeArticle`
4. **Compute metrics** — Agent Response / Topic / Action pass rates (primary metric = Agent Response)
5. **Triage failures** — FP via Steps 5.1–5.5; TN via Steps 5B.1–5B.5; pattern guides in Step 5A
6. **Fix catalog** — root causes mapped to P1/P2/P3 priority buckets with concrete SF object remediation targets
7. **Estimate uplift** — deterministic formula with conservative/base/aggressive scenarios; TN fixes → Agent Response uplift; FP fixes → evaluator recalibration (tracked separately)

Root cause categories: `Knowledge Gap — Infrastructure`, `Knowledge Gap — Content`, `Agent Configuration Gap`, `Data Ambiguity / Entity Resolution`, `Evaluator Configuration Gap`, `Platform / Runtime Issue`.

Report output naming: `report-<test-name>-<YYYYMMDD>.md` + `.html`
