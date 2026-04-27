## Context

The infrastructure team merges ~441 PRs/month across 8+ repositories, with an average review time of 63.46h (2.6x above the 24h target). Review requests posted in a shared Slack channel get buried and lost. This service is the foundational vertical slice of an automated review tracking system: it receives GitHub webhook events and posts structured, threaded messages to a dedicated `#konflux-infra-reviews` Slack channel.

The Slack channel is not yet provisioned, so the MVP ships with a mock Slack client that logs messages. The service must be deployment-agnostic, supporting both OpenShift and AWS Lambda from the start.

## Goals / Non-Goals

**Goals:**
- Receive and validate GitHub webhook events with signature verification
- Post a Slack message when a PR is opened or moves from draft to ready-for-review
- Thread all future events for the same PR under the original message
- Support OpenShift and AWS Lambda deployments from a single codebase
- Design all integration points (Slack, state store, serving layer) behind interfaces for easy swapping

**Non-Goals:**
- Review submitted, CI status, aging reminders, or weekly digest events (future tasks)
- GitLab webhook support (future iteration)
- Dashboard or queryable review history (Phase 2)
- CODEOWNERS parsing for auto-reviewer resolution
- Production Slack integration (blocked on channel provisioning)

## Decisions

### 1. Project layout

```
pr-review-webhook/
├── cmd/
│   ├── server/          # OpenShift entrypoint (HTTP server)
│   └── lambda/          # AWS Lambda entrypoint
├── internal/
│   ├── handler/         # Core webhook handler logic (platform-agnostic)
│   ├── github/          # GitHub event parsing, signature validation
│   ├── slack/           # Slack client interface + real and mock implementations
│   ├── store/           # State store interface + file-backed implementation
│   ├── config/          # Configuration loading (env vars, username mapping)
│   └── size/            # PR size classification (S/M/L/XL)
├── deploy/
│   ├── openshift/       # Deployment, Service, Route, PVC manifests
│   └── lambda/          # SAM template or Terraform for API Gateway + Lambda
├── usermap.json         # GitHub username → Slack user ID mapping
├── Dockerfile
├── go.mod
└── go.sum
```

**Rationale:** Standard Go project layout with `cmd/` for entrypoints and `internal/` for unexported packages. Two entrypoints (`server` and `lambda`) share all core logic. The `deploy/` directory keeps infrastructure manifests out of the Go source tree.

**Alternatives considered:**
- Single entrypoint with build tags — adds complexity, harder to read. Separate `cmd/` dirs are more explicit.
- Flat package layout — doesn't scale as we add events (review submitted, CI status) in future tasks.

### 2. Core handler design

The webhook handler is a pure function that takes a parsed event and dependencies (Slack client, state store, config) and returns an action result. It has no knowledge of HTTP, Lambda, or any serving layer.

```go
type Handler struct {
    slack  SlackClient
    store  StateStore
    config *Config
}

func (h *Handler) HandlePullRequestEvent(event *PullRequestEvent) error
```

The serving adapters (HTTP server, Lambda) are responsible for:
1. Reading the raw request body
2. Validating the webhook signature
3. Parsing the GitHub event type and payload
4. Calling the appropriate handler method
5. Returning the platform-appropriate response

**Rationale:** Keeping the handler free of HTTP/Lambda concerns makes it testable without mocking transport layers and makes adding new deployment targets trivial.

### 3. Webhook signature validation

Use `google/go-github/v68`'s `github.ValidatePayload()` which implements HMAC-SHA256 validation per GitHub's spec. This is called in the adapter layer (not in the handler) because:
- The HTTP adapter receives `*http.Request` and can pass it directly
- The Lambda adapter receives an API Gateway event and must reconstruct the signature header

Both adapters validate before invoking the handler — invalid signatures are rejected immediately with a 401/403.

**Alternatives considered:**
- Manual HMAC validation — unnecessary when `go-github` provides a tested, maintained implementation.

### 4. Slack client interface

```go
type SlackClient interface {
    PostMessage(channelID string, opts ...slack.MsgOption) (string, string, error)
}
```

Two implementations:
- **`LogSlackClient`** (MVP default): Logs the message content to stdout with structured logging. Used until `#konflux-infra-reviews` is provisioned.
- **`RealSlackClient`**: Wraps `slack-go/slack` client. Activated when `SLACK_TOKEN` and `SLACK_CHANNEL_ID` are set.

The interface matches `slack-go/slack`'s `Client.PostMessage` signature so the real implementation is a thin wrapper.

**Rationale:** Avoids a generic `Notifier` abstraction — Slack is the only target, and the interface should match its semantics (channel ID, message options, thread_ts return). The mock logs useful output for local development and testing.

### 5. State store interface

```go
type StateStore interface {
    GetThreadTS(repo string, prNumber int) (string, bool)
    SetThreadTS(repo string, prNumber int, threadTS string) error
}
```

MVP implementation: `FileStore` — an in-memory `map[string]string` (keyed by `repo#pr_number`) that serializes to a JSON file on every write. On OpenShift, the file is stored on a PVC mount.

**Rationale:** The interface is minimal — just get/set on a composite key. This supports all planned backends (file, DynamoDB, Redis, PostgreSQL) without leaking storage-specific concepts. The file-backed implementation is trivial to write and sufficient for MVP volume (~15 PRs/day).

**Concurrency:** The file store uses a `sync.RWMutex` for thread safety. At MVP volume, lock contention is not a concern.

### 6. PR size classification

```
S:  < 100 lines changed
M:  100–400
L:  400–1000
XL: 1000+
```

Lines changed = `additions + deletions` from the webhook payload. This is a pure function with no external dependencies.

### 7. Username mapping

A static JSON file (`usermap.json`) maps GitHub usernames to Slack user IDs:

```json
{
  "ghuser1": "U01ABC123",
  "ghuser2": "U02DEF456"
}
```

Loaded at startup. If a GitHub user is not in the map, the message includes their GitHub handle without an `@mention`.

**Rationale:** The team is small (~20 people). A static file is simpler than querying the Slack API by email. The file can be updated via a PR and redeployed.

**Alternatives considered:**
- Slack API `users.lookupByEmail` — requires email access, adds API calls per event, rate limit risk.
- ConfigMap — same data, more operational complexity to update.

### 8. Configuration

All configuration via environment variables:

| Variable | Required | Description |
|----------|----------|-------------|
| `GITHUB_WEBHOOK_SECRET` | Yes | HMAC secret for webhook signature validation |
| `SLACK_TOKEN` | No | Bot User OAuth token. If empty, mock client is used |
| `SLACK_CHANNEL_ID` | No | Target channel ID. Required if `SLACK_TOKEN` is set |
| `USERMAP_PATH` | No | Path to username mapping JSON file (default: `./usermap.json`) |
| `STORE_PATH` | No | Path to state store JSON file (default: `./data/store.json`) |
| `PORT` | No | HTTP server port (default: `8080`, OpenShift only) |

### 9. Message format

```
:git-pull-request: infra-deployments #10952 — Fix RBAC proxy configuration
Author: @emily | Size: S (42 lines) | Reviewers: @francesco @gal
https://github.com/konflux-ci/infra-deployments/pull/10952
```

Built using Slack's `mrkdwn` format. Author and reviewers are mentioned using `<@USLACKID>` syntax for native Slack notifications.

### 10. Deployment adapters

**OpenShift:**
- Multi-stage Dockerfile: build with `golang:1.24` → run on `gcr.io/distroless/static`
- Deployment: single replica, resource requests/limits, PVC mount at `/data` for store file
- Service + Route for HTTPS ingress
- Liveness/readiness probe on `/healthz`

**AWS Lambda:**
- Separate `cmd/lambda/main.go` entrypoint using `aws-lambda-go`
- API Gateway (HTTP API) routes POST requests to the Lambda
- State store: file-backed for now (same as OpenShift); DynamoDB implementation deferred until Lambda deployment is needed
- No health check needed — API Gateway handles availability

## Risks / Trade-offs

- **JSON file store is single-writer** → Acceptable for MVP (single replica). Mitigated by the interface design — swap to Redis or PostgreSQL when scaling.
- **Username mapping goes stale** → New team members won't get Slack mentions until the file is updated. Mitigated by keeping the file in the repo (update via PR) and falling back to GitHub handle display.
- **Mock Slack client delays real integration testing** → We can't verify end-to-end Slack delivery until the channel exists. Mitigated by structured log output that mirrors the real message format, and the real client activating automatically when tokens are provided.
- **Webhook delivery failures during downtime** → GitHub retries failed webhook deliveries for up to 3 days. The service should handle replayed events idempotently (check if thread_ts already exists before posting).
- **Lambda cold starts** → Go Lambda cold starts are ~100-200ms, negligible for a webhook receiver that has a 30-second delivery SLA.

## Resolved Questions

- **Logging**: Use `slog` (structured logging, stdlib since Go 1.21). Minimal extra effort over `log.Printf` and gives structured output from day one.
- **Rate limiting**: Not needed for MVP. The endpoint is protected by HMAC signature validation — unsigned requests are rejected before reaching the handler. GitHub controls the delivery rate. If needed later, rate limiting can be added at the infrastructure layer (OpenShift Route / API Gateway) without code changes.
- **Lambda DynamoDB**: Deferred. Build the store interface and file-backed implementation now. The Lambda entrypoint compiles but uses the same store interface. DynamoDB implementation is added when Lambda deployment is actually needed — the interface is already there.
