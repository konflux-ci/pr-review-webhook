## ADDED Requirements

### Requirement: Deployment-agnostic core
The service core (handler, Slack client, state store) SHALL be decoupled from the serving layer. Deployment-specific adapters MUST be separate entrypoints that wrap the shared core logic.

#### Scenario: OpenShift and Lambda share the same handler
- **WHEN** the OpenShift entrypoint (`cmd/server`) and Lambda entrypoint (`cmd/lambda`) are built
- **THEN** both import and use the same `internal/handler` package without duplication

### Requirement: OpenShift Dockerfile
The repository SHALL include a multi-stage Dockerfile that builds the Go binary and produces a minimal container image.

#### Scenario: Dockerfile builds successfully
- **WHEN** `docker build -t pr-review-webhook .` is run
- **THEN** a container image is produced with the server binary as the entrypoint

#### Scenario: Image uses distroless base
- **WHEN** the final stage of the Dockerfile is built
- **THEN** it uses `gcr.io/distroless/static` (or equivalent minimal base) with no shell or package manager

### Requirement: OpenShift manifests
The repository SHALL include OpenShift/Kubernetes manifests for deploying the service: Deployment, Service, Route, and PersistentVolumeClaim.

#### Scenario: Deployment manifest defines single replica
- **WHEN** the Deployment manifest is applied
- **THEN** it creates a single-replica pod running the pr-review-webhook container with resource requests and limits defined

#### Scenario: PVC mounted for state store
- **WHEN** the Deployment manifest is applied
- **THEN** a PersistentVolumeClaim is mounted at `/data` for the state store JSON file

#### Scenario: Route exposes the service
- **WHEN** the Route manifest is applied
- **THEN** the service is reachable via HTTPS at the route hostname

### Requirement: Health check endpoint
The OpenShift entrypoint SHALL expose a `/healthz` endpoint that returns HTTP 200 with body `ok` when the service is running.

#### Scenario: Healthy service returns 200
- **WHEN** a GET request is sent to `/healthz`
- **THEN** the service returns HTTP 200 with body `ok`

#### Scenario: Liveness probe uses healthz
- **WHEN** the Deployment manifest is applied
- **THEN** the liveness and readiness probes are configured to check `/healthz`

### Requirement: AWS Lambda entrypoint
The repository SHALL include a Lambda entrypoint (`cmd/lambda`) that wraps the core handler using `aws-lambda-go`. The entrypoint MUST translate API Gateway events to the format expected by the core handler.

#### Scenario: Lambda entrypoint compiles
- **WHEN** `go build ./cmd/lambda` is run
- **THEN** a binary is produced that can run as an AWS Lambda function

#### Scenario: API Gateway event translated
- **WHEN** an API Gateway HTTP event is received by the Lambda function
- **THEN** the event body, headers (`X-Hub-Signature-256`, `X-GitHub-Event`), and method are extracted and passed to the core handler

### Requirement: Lambda deployment template
The repository SHALL include an AWS SAM template (or equivalent) defining the Lambda function and API Gateway HTTP API.

#### Scenario: SAM template defines function and API
- **WHEN** the SAM template is reviewed
- **THEN** it defines a Lambda function with the Go runtime and an API Gateway HTTP API with a POST route for `/webhook`

### Requirement: Configuration via environment variables
Both entrypoints SHALL read configuration from environment variables. The service MUST fail to start if `GITHUB_WEBHOOK_SECRET` is not set. `SLACK_TOKEN` and `SLACK_CHANNEL_ID` are optional (mock client used when absent).

#### Scenario: Missing webhook secret prevents startup
- **WHEN** the service starts without `GITHUB_WEBHOOK_SECRET` set
- **THEN** the service exits with a fatal error indicating the missing variable

#### Scenario: Missing Slack config uses mock
- **WHEN** the service starts without `SLACK_TOKEN`
- **THEN** the service starts successfully using the mock Slack client and logs a warning
