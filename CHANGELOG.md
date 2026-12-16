# Changelog

## [Unreleased]

## [0.4.1] - 2026-12-16

### Fixed

- Reject missing, non-assistant, truncated, or filtered OpenAI-compatible responses while accepting explicit empty findings.

## [0.4.0] - 2026-11-17

### Added

- Require `local-material-only` isolation through CLI or MCP; unsupported providers fail before review without fallback.
- Report effective local isolation in review results and provider discovery, including `--list-providers --json`.

### Changed

- CLI review/discovery JSON and MCP tool outcomes use schema version 2. Update v1 consumers before upgrading; v1 response negotiation is not provided. Dry-run remains v1 unless isolation is requested.

### Fixed

- Reject ambiguous duplicate JSON response keys and preserve unknown execution status for isolation errors returned after provider invocation.
- OpenAI-compatible reviews reject HTTP redirects and tool/function-call responses instead of following or accepting them as findings.

### Validation limits

- The local material boundary covers client mechanics only. Endpoints and HTTP transports remain trusted; CLI harnesses report `unverified`.
- Policy, local HTTP, CLI/MCP, and schema tests passed. Live endpoint conformance remains unverified without configured credentials/model.

## [0.3.0] - 2026-11-16

### Added
- MCP harness installation/removal and non-review diagnostics for Codex, Claude Code, and Antigravity, with previews, structured output, and private configuration backups.
- A bounded local HTTP connector that reads the service token file without copying credentials into harness configuration.


### Fixed

- Reconcile the published MCP releases into main while retaining its OpenAI-compatible provider and material/model provenance. MCP and CLI JSON preserve material hashes; configured HTTP output budgets fail without truncation.
- Release tooling requires clean, synchronized main and atomically pushes the release commit/tag. Publication independently checks tag ancestry and embedded version; source archive downloads fail on HTTP errors.

## [0.2.1] - 2026-11-16

### Added

- `mcp init` securely creates a private service token, validates and preserves existing credentials, and prints setup steps without revealing the token.

- Homebrew MCP service launcher with private per-user token-file startup, stable installation paths, and a canonical service-enabled formula rendered by release automation.

### Validation limits

- Launcher and token initialization tests, generated Homebrew service metadata, and regression tests passed. Live launchd/systemd and coding-harness validation remain unverified on this machine.
- Provider verification limits from v0.2.0 still apply; this release changes setup and packaging, not provider isolation.

## [0.2.0] - 2026-11-14

### Added

- Shared granular application version in `--version` and MCP discovery, with Git build identity and release-stamped source archives.

- Stateless MCP gateway: `mcp serve` over stdio or authenticated loopback HTTP, with explicit material/provider inputs, versioned raw/provenance outcomes, safe errors, cancellation, and fixed input/output/concurrency budgets.
- Optional provider capture limits cancel overflowing subprocesses without returning partial findings; gateway tokens are excluded from child environments.

- Harness controls: `--json` for raw findings with full provenance, `--dry-run` for provider-free request inspection, `--timeout` for a shared review/fallback deadline, and `--` for literal paths.
- Assembly benchmarks and pull-request CI for vet, tests, race checks, and builds.

### Fixed

- Provider transport validation rejects incomplete/malformed Codex events and non-result Claude JSON; explicit empty results remain valid.
- Provider cancellation terminates invocation process groups on macOS/Linux/BSD and bounds inherited-pipe waits; OS argument-limit failures include actionable guidance.
- Stronger cold-review controls for Codex and Claude, plus a positive-control-gated absolute-path conformance check. Codex and Antigravity pass; Claude verification is blocked by expired OAuth.
- Claude request material travels on stdin, avoiding argument-size limits; expired OAuth is classified as an authentication error.
- Codex skill installation writes a native skill under `~/.agents/skills`, preserving legacy prompt files.
- Diff assembly disables color, external diff, and textconv, separates revisions from paths, and honors cancellation.
- Required flag values cannot silently consume another flag; output write failures return nonzero.
- File assembly avoids a material-sized temporary string when checking for whitespace-only input.
- README and calling-agent instructions distinguish recorded conformance from unverified model identities and document untracked-file exclusions.

### Validation limits

- Released without further live coding-harness testing on this machine. SDK transport tests, race checks, source-archive builds, and Linux/Windows cross-builds passed.
- Codex passed fresh cold conformance. Codex and Antigravity passed real MCP calls; Antigravity's latest conformance retry timed out, and Claude verification remains blocked by expired OAuth.
- Existing harness-global isolation and descendant-process limits remain documented in `AGENTS.md` and `docs/reviews/2026-11-14-mcp.md`.

## [0.1.0] - 2026-07-14

### Added

- `second-opinion` CLI: review files or a git diff (`--diff [BASE]`, default `HEAD`), select a provider (`--provider`, or `$SECOND_OPINION_PROVIDER`), force a model (`--model`), override the baked prompt (`--prompt-file`). Findings on stdout, one-line provenance on stderr.
- `claude` provider: shells out to `claude -p` with tools and setting sources disabled, so the reviewer can't read the repo or inherit user memory. Provenance names the model that actually ran.
- `antigravity` provider: shells out to `agy --print` from an empty temp directory. Provenance names the forced model, or `antigravity-default` when none is set.
- `second-opinion skill install [--harness claude|codex|all]`: installs the calling-agent triage skill for Claude Code and Codex, and as an Antigravity plugin via `agy plugin install`.
- `codex` provider: shells out to `codex exec` with project-doc loading suppressed and a read-only ephemeral sandbox. Passes the full conformance suite against the real binary. Provenance names the forced model, or `codex-default` when none is set — codex's `--json` stream carries no model field to extract.
- `README.md` and MIT-0 `LICENSE`.
