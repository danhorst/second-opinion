## ADDED Requirements

### Requirement: Local material-only HTTP execution
The adapter SHALL advertise `local-material-only`. Its review content SHALL consist only of supplied prompt and material. It SHALL neither offer nor execute tools, dereference reviewer-provided locations, nor launch a harness. HTTP redirects SHALL fail without following Location, including with a supplied HTTP client. Responses with duplicate keys (including case-folded aliases) SHALL fail before interpretation. Responses containing nonempty tool calls or a non-null legacy function call SHALL fail without a completed review, including responses that also contain text. The configured endpoint and transport SHALL remain trusted; this capability SHALL NOT certify their internal behavior.

#### Scenario: Redirect response
- **WHEN** the endpoint returns a redirect to another location
- **THEN** the review fails and no request is made to that location

#### Scenario: Tool request with findings
- **WHEN** a response includes findings text and a tool or function call
- **THEN** the review fails without executing the request or returning findings

### Requirement: Distinguish empty findings from incomplete responses
The first choice MUST contain string message content. An omitted role is compatible with text-only endpoints. A nonempty role other than assistant, a length limit, or content filtering SHALL fail the review.

#### Scenario: Empty completed review
- **WHEN** the assistant returns an explicit empty string with finish reason `stop`
- **THEN** the review succeeds with empty findings

#### Scenario: Incomplete response
- **WHEN** the first message has missing or null content, reports a non-assistant role, or the choice ends with `length` or `content_filter`
- **THEN** the adapter returns an error without findings
