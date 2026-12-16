# Validation

All six implementation tasks completed. Current specs are synced; the change remains
available with its proposal, design, delta specs and completed checklist.

Evidence: `docs/reviews/2026-11-17-material-isolation.md`.

- Full `make test`: passed (Python tests, go vet, Go tests).
- Change and all current specs: strict OpenSpec validation passed.
- `git diff --check`: passed.
- Real endpoint conformance: skipped, missing configured API key/model; no endpoint
  certification is claimed. Local HTTP fixtures establish only client mechanics.

Pre-release review fixes and schema-v2 migration are recorded in the evidence document.

## Completion review, 2026-12-16

The CLI and MCP share the adapter policy check. Raw findings and provenance serve
both callers without parsing or ranking. The HTTP adapter owns completion checks
because only it sees the message role and finish reason. Its local server tests
now distinguish explicit empty findings from missing or null content, a different
speaker, truncation and filtering. Omitted roles remain compatible.

The full make test suite passed, as did strict validation of the change and all
current specs. No live endpoint key/model pair was configured.
