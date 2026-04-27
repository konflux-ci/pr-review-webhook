## ADDED Requirements

### Requirement: Post Slack message for ready PRs
The service SHALL post a message to the configured Slack channel when a PR is opened (non-draft) or moved from draft to ready for review.

#### Scenario: New PR opened triggers Slack message
- **WHEN** a non-draft PR is opened on a watched repository
- **THEN** the service posts a message to the configured Slack channel

#### Scenario: Draft-to-ready triggers Slack message
- **WHEN** a draft PR is moved to ready for review
- **THEN** the service posts a message to the configured Slack channel

### Requirement: Message format
Each Slack message SHALL include: repository name, PR number, PR title, author (Slack-mentioned if mapped), size indicator, requested reviewers (Slack-mentioned if mapped), and a direct link to the PR. The message MUST use Slack `mrkdwn` formatting.

#### Scenario: Message contains all required fields
- **WHEN** a PR is opened with title "Fix RBAC proxy", author "emily", 42 lines changed, reviewers "francesco" and "gal" on repo "infra-deployments" PR #10952
- **THEN** the Slack message contains:
  - Repository name: `infra-deployments`
  - PR number: `#10952`
  - Title: `Fix RBAC proxy`
  - Author mention (if mapped to Slack ID) or GitHub handle
  - Size: `S` (42 lines < 100)
  - Reviewer mentions (if mapped) or GitHub handles
  - Link: `https://github.com/konflux-ci/infra-deployments/pull/10952`

### Requirement: Author and reviewer Slack mentions
The service SHALL resolve GitHub usernames to Slack user IDs using the configured username mapping file. Mapped users MUST be mentioned using `<@USLACKID>` syntax. Unmapped users SHALL be displayed as their GitHub handle without an `@mention`.

#### Scenario: Mapped author is Slack-mentioned
- **WHEN** the PR author's GitHub username exists in the username mapping file
- **THEN** the message includes the author as `<@USLACKID>`

#### Scenario: Unmapped author shown as GitHub handle
- **WHEN** the PR author's GitHub username is not in the username mapping file
- **THEN** the message includes the author as their GitHub username without Slack mention syntax

#### Scenario: Multiple reviewers with mixed mapping
- **WHEN** a PR has two requested reviewers, one mapped and one unmapped
- **THEN** the mapped reviewer appears as `<@USLACKID>` and the unmapped reviewer appears as their GitHub handle

### Requirement: PR size indicator
The service SHALL classify PRs by size based on total lines changed (additions + deletions) and include the size label and line count in the message.

| Size | Lines changed |
|------|--------------|
| S    | < 100        |
| M    | 100–400      |
| L    | 400–1000     |
| XL   | 1000+        |

#### Scenario: Small PR classified as S
- **WHEN** a PR has 42 additions and 10 deletions (52 total lines changed)
- **THEN** the message shows size as `S (52 lines)`

#### Scenario: Medium PR classified as M
- **WHEN** a PR has 150 additions and 50 deletions (200 total lines changed)
- **THEN** the message shows size as `M (200 lines)`

#### Scenario: Large PR classified as L
- **WHEN** a PR has 400 additions and 100 deletions (500 total lines changed)
- **THEN** the message shows size as `L (500 lines)`

#### Scenario: Extra-large PR classified as XL
- **WHEN** a PR has 800 additions and 300 deletions (1100 total lines changed)
- **THEN** the message shows size as `XL (1100 lines)`

#### Scenario: Boundary at 100 lines
- **WHEN** a PR has exactly 100 total lines changed
- **THEN** the message shows size as `M (100 lines)`

### Requirement: Thread timestamp storage
The service SHALL store the Slack `thread_ts` returned from a successful message post in the state store, keyed by repository and PR number. This MUST happen immediately after a successful post.

#### Scenario: Thread timestamp stored after posting
- **WHEN** a Slack message is successfully posted for repo "infra-deployments" PR #10952
- **THEN** the returned `thread_ts` is stored in the state store with key (infra-deployments, 10952)

#### Scenario: Slack post failure does not store thread_ts
- **WHEN** a Slack message post fails (API error, network timeout)
- **THEN** no thread_ts is stored and the error is logged

### Requirement: Mock Slack client for development
The service SHALL use a mock Slack client when `SLACK_TOKEN` is not configured. The mock client MUST log the full message content (channel, text, all fields) to stdout using structured logging, mirroring the format that would be sent to Slack.

#### Scenario: No SLACK_TOKEN uses mock client
- **WHEN** the service starts without `SLACK_TOKEN` set
- **THEN** the mock Slack client is used and all messages are logged to stdout

#### Scenario: SLACK_TOKEN present uses real client
- **WHEN** the service starts with `SLACK_TOKEN` and `SLACK_CHANNEL_ID` set
- **THEN** the real Slack client is used and messages are posted to Slack

### Requirement: PR with no requested reviewers
The service SHALL still post a message when a PR has no requested reviewers. The reviewers field MUST show "none" or be omitted.

#### Scenario: PR opened with no reviewers
- **WHEN** a PR is opened with no requested reviewers
- **THEN** the message is posted with the reviewers field showing "none"
