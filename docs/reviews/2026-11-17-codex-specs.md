# Codex spec reconciliation — 2026-11-17

## Local evidence

Installed binary: `codex-cli 0.169.0-alpha.11.1`.

- `codex exec --help` confirms positional-prompt plus piped-stdin `<stdin>` transport, ignored user config with authentication retained, ignored execpolicy rules, strict config, ephemeral session storage, JSONL and read-only sandbox controls.
- `codex features list` lists the adapter's shell_tool, code_mode_host, view_image, apps, plugins, memories, multi_agent, skill_search and skip_host_skill_discovery controls. Feature availability does not prove absence of every harness capability.
- Inspected actual invocation construction, event parser, fallback predicate and classification code; no provider boundary was mocked.
- `go test -tags integration ./internal/provider/codex -v -timeout 180s` passed against the real binary outside the outer workspace sandbox (42.362 seconds). All deterministic adapter tests passed. Shared contract, pre-cancellation, material positive control, instruction-file cold check, relative-path cold check and absolute-path cold check passed.
- Unforced provenance probe: provider=codex, model=codex-default, findings="OK".
- Probe requesting gpt-5.4-mini: provider=codex, model=codex-default, findings="OK". This is a successful request with degraded identity, not evidence of the requested model executing. The integration test does not expose attempt-level diagnostics, so it does not independently certify the rejection signature or exact retry count.
- The first attempt inside the outer workspace sandbox failed before successful reviews; its cold checks were correctly inconclusive beneath a failed positive control. That environment failure is not the passing evidence cited above.

## Contract corrections

Consolidate codex-provider-hardening into codex-provider. Prefer recognized session metadata; otherwise use the model requested for that attempt or codex-default. Neither a requested name without metadata nor a default marker proves author/reviewer independence. Preserve material hashing, last-message selection, terminal JSONL validation, error classifications, cancellation and output-limit-safe fallback. Unsupported controls must not cause a weaker invocation.

Read-only is not a filesystem read boundary; ephemeral describes session persistence, not zero disk writes. Stdin avoids an argument-sized material block, but the positional prompt still has OS argument limits. Protocol failure does not establish that no remote work happened.

## Limits

No exhaustive global-context, managed-policy, hook, inherited-environment, MCP or future feature isolation matrix was run. Cold checks are bounded canary evidence, not proof of OS isolation. Active cancellation and process cleanup evidence remains as documented in AGENTS.md; the shared suite checks pre-cancellation only. No new live forced-model metadata case, quota exhaustion, missing credentials or exact auth-fallback trace was certified. Parser/fallback cases have deterministic coverage, not fabricated live certification. Review quality and model obedience remain outside deterministic guarantees.
