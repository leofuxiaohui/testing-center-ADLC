# project-Testing-Center-ADLC

Salesforce Agentforce Testing Center analysis workspace for evaluating CSV test exports, triaging failures, and producing recommendation reports. This repository is a workflow/documentation and artifact workspace, not an application service. 

This data in this repo only have mocked data (name, contact, etc.) from a Sandbox Demo Org (SDO). No real sensitive data. 

## What's In This Repo

- `sop/testing-results-sop.md`: Primary SOP for testing-result summary and recommendations.
- `.claude/skills/agentforce-testing-analysis/SKILL.md`: Operational skill workflow for analysis and triage.
- `downloaded-testing-results/`: Input CSV exports from Agentforce Testing Center.
- `report/`: Generated analysis outputs (`.md`, `.html`) plus supporting query artifacts.
- `sf-tmp/`: Salesforce DX metadata snapshot workspace (agent/evaluation/settings artifacts).
- `CLAUDE.md`: Working conventions and command references for this repository.

## Prerequisites

- Salesforce CLI (`sf`) installed.
- At least one authenticated org in CLI (`sf org list` should show `Connected`).
- Python 3 (optional; only if you add or run local report-generation scripts).
- GitHub CLI (`gh`) optional for repository operations.

## Quick Start

1. Verify Salesforce org access:

```bash
sf org list
```

2. If needed, authenticate an org:

```bash
sf org login web --alias <org-alias> --instance-url https://login.salesforce.com
```

3. Put Testing Center CSV exports in:

```text
downloaded-testing-results/
```

4. Run analysis using the skill/SOP workflow:
- Use `.claude/skills/agentforce-testing-analysis/SKILL.md` for execution flow.
- Use `sop/testing-results-sop.md` for reporting format and triage criteria.

5. Save generated reports to:

```text
report/
```

## Common Commands (Examples)

### Org Connectivity

```bash
sf org list
sf org display --target-org <org-alias>
```

### SOQL Query (Standard API)

```bash
sf data query --target-org <org-alias> --query "SELECT Id, Name FROM User LIMIT 10"
```

### SOQL Query (Tooling API)

```bash
sf data query --use-tooling-api --target-org <org-alias> --query "SELECT QualifiedApiName FROM EntityDefinition WHERE QualifiedApiName LIKE 'GenAi%'"
```

### Metadata Snapshot Retrieval (Example)

```bash
cd sf-tmp
sf project retrieve start --metadata Settings --target-org <org-alias> --ignore-conflicts
```

## Workflow Overview

1. Ingest CSV from `downloaded-testing-results/`.
2. Normalize row data and pass/fail dimensions (Agent Response, Topic, Action).
3. Gather agent configuration evidence (MCP-first, `sf` fallback).
4. Gather ADL/knowledge evidence.
5. Compute pass rates and failure patterns.
6. Triage root causes (Knowledge, Config, Data Ambiguity, Evaluator, Runtime).
7. Propose fixes and estimate uplift; publish markdown/html report.

## Outputs

- Primary report outputs:
  - `report/*.md`
  - `report/*.html`
- Input CSV exports are the source of truth for evaluation runs and baselining.
- Keep report filenames traceable to test name and run date.

## Repository Conventions

- Access strategy: MCP-first, `sf data query` fallback.
- Evidence-first triage: recommendations must map to failing rows plus query evidence.
- This repo workflow is analysis-focused; avoid direct production mutations here.

## Limitations / Notes

- Results depend on org data freshness and evaluator configuration.
- This repo contains snapshots and generated artifacts, not a live runtime service.
- Some runtime traces/log objects may require specific org features/flags/permissions.

## Contributing / Maintenance

- Add new SOP changes in `sop/` and keep examples consistent with the skill.
- Store generated reports and related artifacts in `report/`.
- Include input CSV filename and date in report names for reproducibility.
- Prefer incremental updates and clear commit messages for workflow/documentation changes.

## Validation Checklist

- Clarity: a new engineer can explain purpose after the first two sections.
- Bootstrap: at least one Quick Start command runs as written.
- Navigation: every referenced path exists in this repository.
- Safety: no credentials, tokens, or private secrets in README content.
- Consistency: terminology matches SOP/skill (`Agent Response`, `Topic`, `Action`, MCP-first).
