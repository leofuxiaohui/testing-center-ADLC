# Proposal: `sf agent test run-eval` for Agentforce DX

## Summary

This proposal evaluates adding a new command, `sf agent test run-eval`, to enable quick eval runs from JSON payloads without requiring users to manually author/deploy `AiEvaluationDefinition` metadata first.

Current documented flow is definition-centric:

- `sf agent test run` requires an `AiEvaluationDefinition` API name.
- Testing Connect API starts runs by `aiEvaluationDefinitionName` or ID.
- Existing CLI flow (`agent test create`) creates/deploys test definition metadata.

Conclusion: this is high-value for dev velocity, but not currently achievable as a true no-definition run using only documented public APIs. The practical near-term path is an AFDX abstraction layer that accepts JSON and manages transient definition lifecycle under the hood.

## Evidence from Current Documentation

### 1. AFDX run command is definition-based

- Command pattern: `sf agent test run --api-name ...`
- Source: Run Agent Tests with Agentforce DX  
  https://developer.salesforce.com/docs/ai/agentforce/guide/agent-dx-test-run.html

### 2. CLI testing guide remains deploy-plus-run

- Flow: deploy definition metadata, then run tests.
- Source: Deploy and Run Tests in the Command Line  
  https://developer.salesforce.com/docs/ai/agentforce/guide/testing-api-cli.html

### 3. Testing Connect API start is definition-keyed

- Start request requires one of `aiEvaluationDefinitionName` or `aiEvaluationDefinitionId`.
- Source: Testing API Connect Reference  
  https://developer.salesforce.com/docs/ai/agentforce/references/testing-api/testing-connect-reference.html

### 4. Connect API run guide also expects predefined definitions

- Source: Run Tests in Connect API  
  https://developer.salesforce.com/docs/ai/agentforce/guide/testing-api-connect.html

### 5. CLI implementation aligns with docs

- `agent test run` uses API name-based invocation.
- `agent test create` handles metadata creation/deployment.
- No inline JSON eval payload mode in current command surface.
- Source: `salesforcecli/plugin-agent`  
  https://github.com/salesforcecli/plugin-agent

## Go / No-Go Evaluation

- Go (with constraints): add a new command in AFDX.
- No-Go claim: do not position this as direct eval runs without definitions unless:
  1. AFDX uses internal/private SF Eval contract, or
  2. SF Eval introduces public/stable inline payload run support.

## Recommended Product Shape

### Command

- `sf agent test run-eval`

### Input modes

1. `--file <json>`: primary mode for full payload.
2. `--stdin`: pipe mode for agentic/vibe workflows.
3. `--agent-api-name <name>`: optional override when payload omits agent identity.

### Output parity with existing commands

- `--result-format human|json|junit|tap`
- `--output-dir`
- `--wait`
- `--verbose` (including generated-data diagnostics parity)

## Implementation Options

## Option A (Recommended now): Transient Definition Adapter

AFDX accepts eval JSON, compiles it to a transient `AiEvaluationDefinition`, and runs through existing definition-based backend paths.

### Flow

1. Validate JSON payload locally.
2. Convert payload to canonical transient `AiEvaluationDefinition` representation.
3. Create/upsert transient definition in org (hidden implementation detail).
4. Start run, poll status, return results.
5. Cleanup transient definition by default.
6. Optional debug retention via `--keep-temp-definition`.

### Pros

- Works with current documented backend model.
- No new public SF Eval API required.
- Faster user iteration loop.

### Cons

- Still definition-backed internally.
- Extra org metadata writes/churn.
- Requires lifecycle cleanup strategy.

## Option B (Future): Native Inline Eval Run

AFDX forwards JSON payload directly to a true inline SF Eval run endpoint.

### Pros

- Real no-definition user and backend workflow.
- Reduced metadata lifecycle overhead.

### Cons

- Depends on backend contract not currently documented.
- Larger cross-team dependency and sequencing risk.

## Risks and Mitigations

### 1. Resource amplification

Risk: more rapid eval runs increase server load.

Mitigations:

- Per-user and per-org concurrency caps.
- Explicit limits: `--max-test-cases`, `--timeout`.
- Queue visibility and actionable backpressure messages.
- Payload size guardrails.

### 2. Reproducibility drift

Risk: ad-hoc JSON runs become non-reproducible.

Mitigations:

- Emit deterministic run manifest (payload hash, agent version, runtime config, timestamp).
- Persist run envelope in output JSON.

### 3. API contract volatility (private/internal usage)

Risk: backend API changes break command behavior.

Mitigations:

- Isolate backend adapter into a single integration boundary.
- Add contract tests pinned to expected payload/response schemas.

### 4. Orphan transient definitions

Risk: leftover temp definitions pollute org.

Mitigations:

- Tag transient assets with TTL metadata.
- Background cleanup policy.
- Optional explicit cleanup command in later iteration.

## Proposed CLI Interface (Initial Beta)

```text
sf agent test run-eval \
  --file eval.json \
  --target-org <org-alias> \
  --wait 30 \
  --result-format json \
  --output-dir ./report
```

Optional flags:

- `--stdin`
- `--agent-api-name <name>`
- `--keep-temp-definition`
- `--max-test-cases <n>`
- `--timeout <seconds>`

## Acceptance Criteria

1. User can run one-off eval from JSON without authoring/deploying XML/YAML directly.
2. Result semantics match current `agent test run/results/resume` behavior.
3. Output includes audit envelope: run ID, payload hash, target org, timestamp, runtime config.
4. Guardrails prevent runaway load (limits, retries, backoff, clear errors).
5. Non-interactive CI mode works with `--json` output.

## Test Cases and Scenarios

1. Happy path: valid payload, 5 cases, waited run, JSON output created.
2. Validation failure: malformed payload rejected before API call.
3. Async path: long run returns resumable run ID and can be polled/resumed.
4. Rate-limit path: bounded retries with explicit throttling messaging.
5. Cleanup failure: run succeeds; cleanup warning surfaced without run failure.
6. Reproducibility: same payload hash yields structurally consistent output envelope.
7. Multi-tenant safety: org-level cap enforced.

## Rollout Recommendation

### Phase 1 (Beta)

- Ship Option A only.
- Hard limits and telemetry on by default.
- Developer-only messaging: "JSON-first UX, definition-backed execution".

### Phase 2

- Add optional cleanup tooling.
- Expand reporting parity and diagnostics.

### Phase 3 (conditional)

- Transition to Option B if SF Eval provides stable inline run API.

## Assumptions and Defaults

- Public Testing API remains definition-based for now.
- AFDX can safely own an adapter layer and compatibility burden.
- Initial launch is beta with explicit limits and observability.
- Default cleanup policy removes transient definitions unless `--keep-temp-definition` is set.
