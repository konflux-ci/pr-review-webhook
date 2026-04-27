## ADDED Requirements

### Requirement: State store interface
The service SHALL define a `StateStore` interface with `GetThreadTS` and `SetThreadTS` methods. All state store access MUST go through this interface to allow backend implementations to be swapped without changing handler logic.

#### Scenario: Handler uses interface, not concrete type
- **WHEN** the handler needs to read or write thread_ts mappings
- **THEN** it calls methods on the `StateStore` interface, not on a concrete implementation

### Requirement: File-backed state store (MVP)
The service SHALL provide a file-backed `StateStore` implementation that stores PR-to-thread mappings as a JSON file. The store MUST keep an in-memory map for fast reads and persist to disk on every write.

#### Scenario: Store a new thread_ts
- **WHEN** `SetThreadTS("infra-deployments", 10952, "1234567890.123456")` is called
- **THEN** the mapping is stored in memory and persisted to the JSON file

#### Scenario: Retrieve an existing thread_ts
- **WHEN** `GetThreadTS("infra-deployments", 10952)` is called after a thread_ts was stored for that PR
- **THEN** the stored thread_ts `"1234567890.123456"` is returned with `found=true`

#### Scenario: Retrieve non-existent thread_ts
- **WHEN** `GetThreadTS("infra-deployments", 99999)` is called for a PR with no stored mapping
- **THEN** an empty string is returned with `found=false`

### Requirement: Persistence across restarts
The file-backed store SHALL load existing mappings from the JSON file on startup. Data written before a restart MUST be available after the service restarts.

#### Scenario: Data survives restart
- **WHEN** the service stores a thread_ts, shuts down, and restarts
- **THEN** the previously stored thread_ts is available via `GetThreadTS`

#### Scenario: Missing file on first startup
- **WHEN** the service starts and the configured store file does not exist
- **THEN** the store initializes with an empty map and creates the file on the first write

### Requirement: Thread safety
The file-backed store SHALL be safe for concurrent access from multiple goroutines. Reads MUST NOT block other reads. Writes MUST be serialized.

#### Scenario: Concurrent reads do not block
- **WHEN** multiple goroutines call `GetThreadTS` simultaneously
- **THEN** all reads complete without deadlock or data corruption

#### Scenario: Concurrent writes are serialized
- **WHEN** multiple goroutines call `SetThreadTS` simultaneously
- **THEN** all writes are applied in sequence and the final file state is consistent

### Requirement: Configurable store file path
The file path for the JSON store MUST be configurable via the `STORE_PATH` environment variable. The default path SHALL be `./data/store.json`.

#### Scenario: Custom store path
- **WHEN** `STORE_PATH=/data/pr-threads.json` is set
- **THEN** the file-backed store reads from and writes to `/data/pr-threads.json`

#### Scenario: Default store path
- **WHEN** `STORE_PATH` is not set
- **THEN** the file-backed store uses `./data/store.json`
