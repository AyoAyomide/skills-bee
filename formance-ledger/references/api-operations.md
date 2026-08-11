# Formance Ledger API And Operations Reference
Use this for REST API usage, idempotency, bulk ingestion, schema/template work, event publishing, and deployment notes.
## Contents
- Base API shape
- Ledger management
- Transactions and accounts
- Idempotency
- Bulk operations
- Schemas and templates
- Events and exports
- Deployment notes
## Base API Shape
Common local endpoints are:
```text
http://localhost:3068
http://localhost:8080
```
Verify the active deployment, gateway, auth mode, and version before hardcoding URLs.
Useful system endpoints:
| Method | Endpoint | Purpose |
|--------|----------|---------|
| `GET` | `/_/info` | Server info |
| `GET` | `/_/metrics` | Metrics when enabled |
| `GET` | `/v2/{ledger}/_info` | Ledger info |
## Ledger Management
Create a ledger:
```bash
curl -X POST http://localhost:3068/v2/myledger \
  -H 'Content-Type: application/json' \
  -d '{}'
```
Feature flags may be accepted during ledger creation depending on version and deployment configuration. Verify current official docs before relying on specific feature names.
## Transactions And Accounts
Create transaction with postings:
```bash
curl -X POST http://localhost:3068/v2/myledger/transactions \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: purchase-123' \
  -d '{
    "postings": [
      {
        "source": "users:alice:wallet",
        "destination": "merchants:merchant-1",
        "asset": "USD/2",
        "amount": 10000
      }
    ],
    "reference": "purchase-123"
  }'
```
Create transaction with Numscript:
```bash
curl -X POST http://localhost:3068/v2/myledger/transactions \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: purchase-123' \
  -d '{
    "script": {
      "plain": "send [USD/2 10000] (source = @users:alice:wallet, destination = @merchants:merchant-1)"
    },
    "reference": "purchase-123"
  }'
```
Common endpoints:
| Method | Endpoint | Purpose |
|--------|----------|---------|
| `GET` | `/v2/{ledger}/transactions` | List transactions |
| `GET` | `/v2/{ledger}/transactions/{id}` | Fetch transaction |
| `POST` | `/v2/{ledger}/transactions` | Create transaction |
| `POST` | `/v2/{ledger}/transactions/{id}/revert` | Revert transaction |
| `GET` | `/v2/{ledger}/accounts` | List accounts |
| `GET` | `/v2/{ledger}/accounts/{address}` | Fetch account |
| `GET` | `/v2/{ledger}/volumes` | Query volumes/balances |
| `GET` | `/v2/{ledger}/logs` | Query immutable log |
## Idempotency
Use two mechanisms for different jobs:
| Mechanism | Location | Use |
|-----------|----------|-----|
| `Idempotency-Key` | Request header | Retry safety for command submission |
| `reference` | Transaction body | External business identity and conflict detection |
Same idempotency key with same request input should return the cached result. Same key with different input should be treated as an error.
Duplicate transaction references should be treated as business conflicts, useful for detecting duplicate order/purchase IDs.
## Bulk Operations
Bulk operations are useful for imports and high-throughput batches. Check current version limits before large runs.
Typical action types:
- Create transaction
- Add metadata
- Revert transaction
- Delete metadata
Design bulk jobs with explicit idempotency per item. Avoid treating a large batch as retry-safe unless every item has stable identity.
## Schemas And Templates
Ledger schemas enforce account charts and provide reusable transaction/query templates. When a schema is active, transaction, revert, and query-template endpoints take an explicit `schemaVersion` parameter. For full chart syntax, enforcement modes, and template definitions, load `references/ledger-schema.md`.
## Events And Exports
Log/event exports are the right integration surface for analytics, audit pipelines, reconciliation, and downstream projections.
Important event concepts:
- Immutable logs are the source of write history.
- Committed transaction events should carry enough transaction, posting, metadata, and volume context for consumers.
- Export pipelines should be idempotent on log ID or transaction reference.
## Deployment Notes
Production deployments usually require:
- PostgreSQL sized for write contention and storage growth
- Migration discipline per Ledger version
- Auth/gateway configuration
- Metrics and tracing
- Backup and restore plan for PostgreSQL
- Event pipeline replay strategy
For K8s/operator internals, load `deepwiki-codebase-reference.md`.