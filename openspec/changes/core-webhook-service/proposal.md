## Why

Review time accounts for 91.3% of the infrastructure team's PR cycle time (63.46h average vs. a 24h target).
Review requests posted in a shared Slack channel get buried under other messages within hours, with no persistent tracking, no lifecycle visibility, and no escalation mechanism.
We need an automated system that receives GitHub webhook events and posts structured, threaded messages to a dedicated Slack channel so that every PR's review lifecycle is visible and trackable. This change builds the foundational vertical slice: GitHub event → webhook receiver → Slack message with thread.

## What Changes

- New Go service that listens for GitHub webhook POST requests on an HTTP endpoint
- Webhook signature validation using HMAC-SHA256 shared secret to reject invalid/tampered payloads
- Parses `pull_request` events (actions: `opened`, `ready_for_review`) and ignores draft PRs
- Posts a formatted message to a configured Slack channel when a PR is ready for review, including:
  repo name, PR number, title, author (Slack-mentioned), size indicator (S/M/L/XL based on lines changed), requested reviewers (Slack-mentioned), and a direct link to the PR
- State store that maps `(repo, PR_number)` → Slack `thread_ts` so future events on the same PR reply in the same thread.
  MVP uses an in-memory map backed by a JSON file (on a PVC for persistence across pod restarts), behind a swappable interface.
  Planned storage progression:
  1. **MVP**: JSON file on PVC (OpenShift) or DynamoDB (Lambda) — simplest, single-writer
  2. **Next**: Redis — adds TTL for auto-expiring old entries, concurrent access, available as OpenShift operator
  3. **Phase 2**: PostgreSQL — when the dashboard needs queryable review history (e.g., "all open threads older than 48h")

  Other considered options: ConfigMap (1MB limit, not designed for frequent writes), SQLite on PVC (single-writer, limited concurrency), etcd (not meant for application data)
- Username mapping from GitHub handles to Slack user IDs via a static configuration file
- Deployment-agnostic design: core handler logic is decoupled from the serving layer via a thin adapter interface
- OpenShift adapter: Dockerfile for a static Go binary, deployment manifest (Deployment, Service, Route), health check endpoint (`/healthz`)
- AWS Lambda adapter: Lambda handler wrapping the core logic, API Gateway integration for webhook ingress
- State store backend must also be deployment-aware: JSON file for OpenShift, DynamoDB (or similar) for Lambda
- GitHub webhook subscribed to `pull_request`, `pull_request_review`, and `check_suite` events (latter two wired up for future tasks)

## Capabilities

### New Capabilities
- `webhook-receiver`: HTTP server that receives GitHub webhook POST requests, validates signatures, and routes events to handlers
- `slack-notifier`: Posts formatted PR messages to Slack and manages threaded replies via thread_ts tracking
- `state-store`: Persists PR-to-thread mappings with an in-memory/JSON MVP implementation behind a swappable interface
- `deployment`: Deployment-agnostic adapter layer with concrete implementations for OpenShift (Dockerfile, manifests, health check) and AWS Lambda (API Gateway + Lambda handler), designed for extensibility to other platforms

### Modified Capabilities
<!-- None — this is a greenfield service -->

## Impact

- **New repository**: `konflux-ci/pr-review-webhook` — new Go module, CI pipeline, container image
- **GitHub**: Organization-level or per-repo webhook configuration needed on pilot repo (infra-deployments)
- **Slack**: Requires a Slack App with Bot User OAuth token and scopes: `chat:write`, `channels:read`, `channels:join`.
  For MVP, a mock/logging Slack client is used until the `#konflux-infra-reviews` channel is provisioned
- **Dependencies**: `google/go-github` (webhook parsing/validation), `slack-go/slack` (Slack API client), `aws/aws-lambda-go` (Lambda adapter)
- **OpenShift**: Single-pod deployment with a Route for webhook ingress (one deployment option)
- **AWS**: Lambda function + API Gateway for webhook ingress (alternative deployment option)
- **Configuration**: Environment variables for `GITHUB_WEBHOOK_SECRET`, `SLACK_TOKEN`, `SLACK_CHANNEL_ID`; a JSON file for GitHub-to-Slack username mapping; deployment target selection via build tags or entrypoint
