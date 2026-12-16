## Why
The two Codex capability specs duplicate requirements and overstate model attribution and isolation. Reconcile them against the installed CLI and adapter rather than assumptions about the harness.

## What Changes
- Consolidate Codex requirements into codex-provider and retire codex-provider-hardening.
- Specify metadata-first model attribution with explicit requested-model/default degradation.
- Distinguish supported cold invocation controls from evidence of complete isolation.
- Preserve transport validation, material identity, narrow fallback and error classification.

## Capabilities
### Modified Capabilities
- `codex-provider`: consolidated, locally verified provider contract.
- `codex-provider-hardening`: removed; requirements migrate to codex-provider.

## Non-goals
No adapter changes, new isolation mode, model discovery, triage, or changes to other providers.

## Impact
OpenSpec requirements and local verification evidence only. Existing historical archives remain intact.
