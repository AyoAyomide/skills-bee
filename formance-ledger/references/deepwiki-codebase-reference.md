# Formance Ledger — DeepWiki Codebase Reference
Sourced from DeepWiki (snapshot 24 Feb 2026, commit 5a9771).
URL: `https://deepwiki.com/formancehq/ledger/`
## Technology Stack
| Category | Package | Version | Role |
|----------|---------|---------|------|
| Language | Go | 1.24.4+ | Primary language |
| DI | go.uber.org/fx | 1.24.0 | Module lifecycle |
| HTTP | chi/v5 | 5.2.4 | Router + middleware |
| PG driver | pgx/v5 | 5.7.6 | High-perf PostgreSQL |
| ORM | uptrace/bun | 1.2.15 | SQL query builder |
| Messaging | watermill | 1.5.1 | Broker abstraction |
| Broker | nats.go | 1.44.0 | Event streaming |
| Auth | zitadel/oidc/v3 | 3.45.0 | OIDC provider |
| Observability | OpenTelemetry | 1.40.0 | Tracing + metrics |
| Worker pools | alitto/pond | 1.9.2 | Concurrency control |
| Caching | bluele/gcache | — | In-memory cache |
| Numscript engine | goja + antlr | — | JS runtime for DSL |
| Testing | ginkgo/v2 | 2.27.4 | BDD framework |
| Decimal | shopspring/decimal | 1.4.0 | Arbitrary-precision math |
| Build | Earthly + GoReleaser | — | Containerized builds + releases |
| Dev env | Nix flakes | — | Reproducible shells |
## System Architecture (4 layers)
### 1. API Layer (`internal/api/`)
- chi/v5 router, two mounts: v1 (legacy root), v2 (`/v2/`)
- OAuth2 auth (Client Credentials) with `ledger:read` / `ledger:write` scopes
- Cursor-based pagination: `pageSize`, `cursor`, `hasMore`, `next`, `previous`
- Config flags: `--bind`, `--max-page-size`, `--default-page-size`, `--bulk-max-size`, `--bulk-parallel`, `--worker`
### 2. Controller Layer (`internal/controller/`)
- **SystemController** — ledger lifecycle CRUD
- **DefaultController** (per ledger) — `CreateTransaction`, `RevertTransaction`, metadata ops, `ListAccounts`, `ListTransactions`, `ListLogs`, schema management
- Each uses a `LogProcessor` for idempotency + event sourcing
- Wrapped with `ControllerWithTraces` for OTel instrumentation
### 3. Storage Layer (`internal/storage/`)
- **Driver** — bucket lifecycle, schema migrations
- **SystemStore** — `_system` schema for global metadata (ledger registry, exporters, pipelines)
- **Bucket** — per-ledger PG schema, independent migrations
- **LedgerStore** — data access for a specific ledger
### 4. Event Sourcing (`internal/controller/ledger/log_process.go`)
- All writes → immutable Log entries
- Hash chain: SHA-256(prevHash + payload + type + date + ik)
- Log types: `NEW_TRANSACTION`, `SET_METADATA`, `DELETE_METADATA`, `REVERTED_TRANSACTION`, `INSERTED_SCHEMA`
## Database Schema
### `transactions` table
```sql
CREATE TABLE bucket1.transactions (
  id BIGINT PRIMARY KEY,
  ledger VARCHAR NOT NULL,
  timestamp TIMESTAMP NOT NULL,
  reference VARCHAR UNIQUE,
  postings JSONB NOT NULL,
  metadata JSONB NOT NULL DEFAULT '{}',
  inserted_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL,
  reverted_at TIMESTAMP,
  sources VARCHAR[] NOT NULL,
  destinations VARCHAR[] NOT NULL,
  sources_arrays JSONB[] NOT NULL,       -- [{"0":"users","1":"premium","2":"123","3":null}]
  destinations_arrays JSONB[] NOT NULL,  -- enables JSONB @> prefix matches
  post_commit_volumes JSONB
);
```
### `accounts_volumes` table
```sql
CREATE TABLE bucket1.accounts_volumes (
  accounts_address VARCHAR NOT NULL,
  asset VARCHAR NOT NULL,
  input NUMERIC NOT NULL,
  output NUMERIC NOT NULL,
  PRIMARY KEY (accounts_address, asset)
);
```
Upsert: `INSERT ... ON CONFLICT DO UPDATE`
### `logs` table
```sql
CREATE TABLE bucket1.logs (
  id BIGSERIAL PRIMARY KEY,
  type VARCHAR NOT NULL,
  data JSONB NOT NULL,
  memento JSONB,
  date TIMESTAMP NOT NULL,
  idempotency_key VARCHAR UNIQUE,
  idempotency_hash VARCHAR,
  hash BYTEA NOT NULL,
  ledger VARCHAR NOT NULL
);
```
### `accounts` table
```sql
CREATE TABLE bucket1.accounts (
  address VARCHAR PRIMARY KEY,
  metadata JSONB NOT NULL DEFAULT '{}',
  first_usage TIMESTAMP,
  inserted_at TIMESTAMP NOT NULL,
  updated_at TIMESTAMP NOT NULL
);
```
## Numscript Execution Pipeline
1. **getParser() selection** (controller_default.go:409-418):
   - `runtime: experimental-interpreter` → `InterpreterNumscriptParser`
   - `runtime: machine` → `DefaultNumscriptParser`
   - else → cached parser (fx DI)
2. Three parser implementations:
   - **DefaultNumscriptParser** → `compiler.Compile()` → `machine.Program` → `MachineNumscriptRuntimeAdapter`
   - **InterpreterNumscriptParser** → `numscript.Parse()` → `DefaultInterpreterMachineAdapter`
   - **CachedParser** → decorator with SHA-256 script hash cache key
3. Store adapters:
   - `vmStoreAdapter` → adapts Store to `vm.Store` (GetBalances, GetAccount)
   - `numscriptRewriteAdapter` → adapts Store to `numscript.Store` (GetBalances, GetAccountsMetadata)
     - **Note:** ignores metadata key filters, returns ALL metadata for requested accounts
## Idempotency (Code-Level)
```go
func ComputeIdempotencyHash(inputs any) string {
  digest := sha256.New()
  enc := json.NewEncoder(digest)
  enc.Encode(inputs)
  return base64.URLEncoding.EncodeToString(digest.Sum(nil))
}
```
- Stored in `logs.idempotency_key` (UNIQUE) + `logs.idempotency_hash`
- Same key + same hash → cached response + `Idempotency-Hit: true`
- Same key + different hash → `VALIDATION` error
- v2.1 backward compat: empty hash skips validation
## Log Hash Chain
```go
func (l *Log) ComputeHash(previous *Log) {
  digest := sha256.New()
  enc := json.NewEncoder(digest)
  if previous != nil {
    enc.Encode(previous.Hash)  // chain
  }
  enc.Encode(struct {
    Type          LogType
    Data          any
    Date          time.Time
    IdempotencyKey string
    ID            int
    Hash          []byte
  }{l.Type, payload, l.Date, l.IdempotencyKey, 0, l.Hash})
  l.Hash = digest.Sum(nil)
}
```
Key: **struct field ordering is semantically meaningful** — changing order changes hashes. `ID` set to 0 during hash computation.
## Multi-Tenant Storage
- `_system.ledgers` table: `{name, bucket, metadata, features, added_at, deleted_at}`
- Queries are bucket-prefixed: `fmt.Sprintf("%s.%s", store.ledger.Bucket, table)`
- Migrations use Go templates: `CREATE TABLE {{.Schema}}.transactions (...)`
- Parallel bucket upgrades via pond worker pool
## Transaction Lifecycle Flow
```
API request → getParser() → schema resolution → Numscript parse + execute
  → LogProcessor.Process():
      check idempotency
      validate schema (audit/strict)
      compute hash chain
      INSERT log with ON CONFLICT DO NOTHING
      retry on deadlock / too-many-clients
  → Store.CommitTransaction():
      generate sequential ID (ledger-specific sequence)
      row-level locks on all account/asset pairs (sorted)
      upsert accounts_volumes
      write transaction with denormalized arrays
      write moves if MOVES_HISTORY enabled
      return post-commit volumes
  → response
```
## Performance Testing
- Dual workflow: benchmark + benchmark-comparison (PR vs baseline)
- Config: parallelism (default 5), duration (default 10s)
- Metrics: TPS, p50/p95/p99 latency, DB connections, OTel metrics
- Visualization: Chart.js bar charts (`test/performance/pkg/write/charts/src/graphs.ts`)
## K8s Operator CRDs
- `Stack` — component grouping
- `Ledger` — ledger instance (→ Stack)
- `Gateway` — Caddy proxy (optional ingress)
- `Settings` — key/value config (e.g., `postgres.*.uri`)
- `BrokerConsumer`, `Benthos`, `BenthosStream` — audit pipeline
- `Versions.formance.com` — version pinning
Deploy: `Settings → Stack → Ledger + Gateway + BrokerConsumer`