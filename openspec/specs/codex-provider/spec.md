# codex-provider

## Purpose

The codex adapter's provider-specific requirements: cold invocation, JSONL findings extraction, model provenance under an unstructured harness, auth-aware model fallback, did-not-run classification.

## Requirements

### Requirement: Codex runs cold by construction
The adapter SHALL run a fresh `codex exec` process from a new empty temporary directory, using both the process cwd and `-C`, with `project_doc_max_bytes=0`, a read-only sandbox, repository checks skipped and ephemeral session storage. It SHALL remove the temporary directory after the attempt. It SHALL NOT resume an existing session or inherit the caller's repository as its working root. These controls SHALL be described as suppression of implicit context, not proof of prevention of deliberate filesystem reads. Ephemeral mode SHALL NOT be described as preventing all harness disk writes.

#### Scenario: Invocation is isolated from the caller's repository
- **WHEN** the caller has repository instructions and content
- **THEN** each attempt uses a fresh temporary working root and the documented suppression controls

#### Scenario: Isolation evidence is bounded
- **WHEN** the adapter documentation describes a passing cold check
- **THEN** it states the tested scope and does not claim complete OS or harness-global isolation

### Requirement: Material travels on stdin
The adapter SHALL pass the review prompt as the positional `codex exec` prompt and the exact assembled material on stdin. Codex appends piped stdin as a `<stdin>` block when a positional prompt is present. The adapter SHALL NOT pass material as a file to dereference or write a material file. The prompt remains subject to OS argument-size limits; stdin transport SHALL NOT be advertised as removing all invocation size limits.

#### Scenario: Review of assembled material
- **WHEN** a review request is executed
- **THEN** the positional prompt and stdin contain the supplied prompt and material respectively, without adapter normalization

### Requirement: Provenance under an unstructured harness
The adapter SHALL prefer model identity from recognized session metadata in JSONL. If metadata omits identity, it SHALL use the forced model for that attempt when present, otherwise the explicit `codex-default` marker. Requested-model fallback SHALL NOT be represented as independently verified execution identity; `codex-default` SHALL NOT be treated as a concrete model identity. The adapter SHALL preserve provider identity and hashes of the exact request prompt and material.

#### Scenario: Reported identity takes precedence
- **WHEN** recognized session metadata supplies a model
- **THEN** provenance uses that identity even if it differs from the requested name

#### Scenario: Forced model
- **WHEN** an attempt forces a model and receives no model metadata
- **THEN** provenance uses the requested name with its documented attribution limitation

#### Scenario: Default model
- **WHEN** an unforced attempt receives no model metadata
- **THEN** provenance uses codex-default without guessing

#### Scenario: Material identity is auditable
- **WHEN** a review completes
- **THEN** provenance includes the shared SHA-256 hash of the exact request material

### Requirement: Auth-aware model fallback
A failed forced-model attempt containing the known `not supported when using Codex with a ChatGPT account` diagnostic SHALL trigger exactly one unforced attempt only while the request context remains active and output capture has not overflowed. Both attempts SHALL share the caller deadline. Other failures SHALL NOT cause model fallback. The second attempt SHALL use the same provenance rules as any unforced invocation.

#### Scenario: Forced model unavailable under active auth
- **WHEN** a forced attempt fails with the known signature, including in a recognized nested error
- **THEN** one unforced attempt is made and its result supplies provenance

#### Scenario: Cancellation or overflow prevents retry
- **WHEN** the request is cancelled or output capture exceeds its limit
- **THEN** no fallback attempt starts

#### Scenario: Unrelated failure is not retried
- **WHEN** an attempt fails without the known model-auth signature
- **THEN** the adapter returns an error without model fallback

### Requirement: Did-not-run classification
The adapter SHALL return an error and no result for invocation or protocol failure. Missing executable and the recognized usage-exhaustion diagnostic SHALL match `ErrUnavailable`; the recognized ChatGPT model-auth rejection SHALL match `ErrAuth` when not recovered by fallback. It SHALL preserve context cancellation/deadline errors and output-limit errors. It SHALL extract diagnostic messages from recognized top-level or nested failure events, otherwise use stderr diagnostics. Unrecognized failures SHALL remain errors without invented sentinel classifications. A protocol failure SHALL NOT be presented as proof that no remote work occurred.

#### Scenario: Binary missing
- **WHEN** codex is absent from PATH
- **THEN** the error matches ErrUnavailable and no result is returned

#### Scenario: Nested usage exhaustion
- **WHEN** a failure event contains the recognized usage-limit message
- **THEN** the error matches ErrUnavailable and retains diagnostic detail

#### Scenario: Unknown authentication failure
- **WHEN** a failure lacks a recognized authentication signature
- **THEN** the operation fails without claiming complete authentication-error classification

### Requirement: Conformance behind the integration tag
The adapter SHALL retain deterministic tests of invocation construction, protocol parsing, diagnostic classification and fallback predicates. Integration-tagged tests SHALL exercise the real installed binary for shared conformance and forced/unforced provenance. Cold checks SHALL be reported as inconclusive when the material positive control fails. Evidence SHALL record the binary version, environment, outcomes and coverage limits; local availability alone SHALL NOT count as passing conformance.

#### Scenario: White-box cold flags
- **WHEN** deterministic tests construct an invocation
- **THEN** they check the working root, explicit context/tool controls, transport and sandbox/session flags

#### Scenario: Real-binary conformance
- **WHEN** integration tests run against an authenticated installed Codex
- **THEN** the positive control gates cold checks and provenance is assessed using reported identity or its documented degradation

### Requirement: Validate completed transport output
Successful process exit alone SHALL NOT establish a completed review. The adapter SHALL accept only well-formed typed JSONL with a recognized agent message followed by successful terminal completion for the latest turn. It SHALL preserve the last recognized agent message text exactly, including empty strings and surrounding whitespace. It SHALL reject malformed, oversized, incomplete and failed streams, missing message text, and arbitrary nested objects offered as findings. Unknown typed events and nonfatal warning items SHALL NOT invalidate an otherwise completed review.

#### Scenario: Completed empty findings
- **WHEN** a recognized empty agent message is followed by successful completion
- **THEN** the adapter returns a valid empty review

#### Scenario: Invalid or incomplete stream
- **WHEN** the stream is malformed, exceeds the parser event limit, reports failure or lacks a completed latest turn
- **THEN** the adapter returns an error and no result

#### Scenario: Nonfatal item warning
- **WHEN** a well-formed warning item precedes a completed review
- **THEN** the warning does not invalidate the result

#### Scenario: Multiple messages
- **WHEN** several recognized agent messages precede completion
- **THEN** the last message is returned verbatim without concatenating progress text

### Requirement: Suppress optional context and tools
Invocations SHALL ignore user configuration and execpolicy rules, suppress host skill discovery, disable shell execution, code-mode host, local image reading, apps, plugins, memory, multi-agent, skill search and web search, and use strict configuration validation. Authentication SHALL remain available. The adapter SHALL NOT retry with weaker isolation when the installed CLI rejects required controls. Feature-flag acceptance SHALL NOT by itself be treated as proof that every possible harness context or tool surface is absent.

#### Scenario: User customizations are present
- **WHEN** an invocation is constructed
- **THEN** explicit suppression controls accompany the isolated cwd and project-document suppression

#### Scenario: Required control is unsupported
- **WHEN** the installed CLI rejects an invocation control
- **THEN** the attempt fails rather than silently omitting the control
