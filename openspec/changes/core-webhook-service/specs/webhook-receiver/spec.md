## ADDED Requirements

### Requirement: Webhook endpoint accepts GitHub POST requests
The service SHALL expose an HTTP POST endpoint at `/webhook` that accepts GitHub webhook event payloads.

#### Scenario: Valid pull_request event received
- **WHEN** GitHub sends a POST request to `/webhook` with a valid `pull_request` event payload and correct HMAC-SHA256 signature
- **THEN** the service accepts the request and returns HTTP 200

#### Scenario: Non-POST method rejected
- **WHEN** a GET, PUT, or DELETE request is sent to `/webhook`
- **THEN** the service returns HTTP 405 Method Not Allowed

### Requirement: Webhook signature validation
The service SHALL validate the `X-Hub-Signature-256` header on every incoming request using the configured `GITHUB_WEBHOOK_SECRET`. Invalid or missing signatures MUST be rejected before any event processing occurs.

#### Scenario: Valid signature accepted
- **WHEN** a webhook request arrives with an `X-Hub-Signature-256` header that matches the HMAC-SHA256 of the request body using the configured secret
- **THEN** the service accepts the request and processes the event

#### Scenario: Invalid signature rejected
- **WHEN** a webhook request arrives with an `X-Hub-Signature-256` header that does not match the expected HMAC
- **THEN** the service returns HTTP 401 Unauthorized and does not process the event

#### Scenario: Missing signature rejected
- **WHEN** a webhook request arrives without an `X-Hub-Signature-256` header
- **THEN** the service returns HTTP 401 Unauthorized and does not process the event

### Requirement: Route pull_request events to handler
The service SHALL inspect the `X-GitHub-Event` header and route `pull_request` events to the pull request handler. Events with unrecognized or unhandled event types MUST be acknowledged with HTTP 200 and ignored.

#### Scenario: pull_request event routed
- **WHEN** a valid webhook request arrives with `X-GitHub-Event: pull_request`
- **THEN** the service parses the payload and invokes the pull request handler

#### Scenario: Unhandled event type ignored
- **WHEN** a valid webhook request arrives with `X-GitHub-Event: push` or any other unhandled event type
- **THEN** the service returns HTTP 200 and takes no further action

#### Scenario: pull_request_review event acknowledged for future handling
- **WHEN** a valid webhook request arrives with `X-GitHub-Event: pull_request_review`
- **THEN** the service returns HTTP 200 (handler to be implemented in a future task)

#### Scenario: check_suite event acknowledged for future handling
- **WHEN** a valid webhook request arrives with `X-GitHub-Event: check_suite`
- **THEN** the service returns HTTP 200 (handler to be implemented in a future task)

### Requirement: Filter pull_request actions
The service SHALL only process `pull_request` events with actions `opened` or `ready_for_review`. All other actions (e.g., `closed`, `synchronize`, `labeled`) MUST be ignored.

#### Scenario: Opened action processed
- **WHEN** a `pull_request` event arrives with action `opened` and the PR is not a draft
- **THEN** the service processes the event and posts a Slack message

#### Scenario: Ready for review action processed
- **WHEN** a `pull_request` event arrives with action `ready_for_review`
- **THEN** the service processes the event and posts a Slack message

#### Scenario: Other actions ignored
- **WHEN** a `pull_request` event arrives with action `closed`, `synchronize`, `labeled`, or any other action
- **THEN** the service returns HTTP 200 and takes no further action

### Requirement: Ignore draft PRs
The service SHALL NOT post a Slack message for draft PRs. A PR with `draft: true` in the payload MUST be ignored, even if the action is `opened`.

#### Scenario: Draft PR opened is ignored
- **WHEN** a `pull_request` event arrives with action `opened` and `draft: true`
- **THEN** the service returns HTTP 200 and does not post a Slack message

#### Scenario: Draft moved to ready triggers message
- **WHEN** a `pull_request` event arrives with action `ready_for_review` (implying `draft: false`)
- **THEN** the service processes the event and posts a Slack message

### Requirement: Idempotent event handling
The service SHALL handle replayed webhook events idempotently. If a Slack thread already exists for a given (repo, PR number), the service MUST NOT post a duplicate top-level message.

#### Scenario: Duplicate opened event for same PR
- **WHEN** a `pull_request` event with action `opened` arrives for a PR that already has a stored thread_ts
- **THEN** the service returns HTTP 200 and does not post a new Slack message

### Requirement: Structured logging
The service SHALL use Go's `slog` package for all log output. Each webhook request MUST log the event type, action, repository, and PR number (if applicable) at INFO level. Errors MUST be logged at ERROR level with context.

#### Scenario: Successful event logged
- **WHEN** a valid `pull_request` event is processed successfully
- **THEN** the service logs an INFO-level message including event type, action, repo, and PR number

#### Scenario: Error logged with context
- **WHEN** an error occurs during event processing (e.g., Slack post fails)
- **THEN** the service logs an ERROR-level message including the error, event type, repo, and PR number
