# Ledger Schema Reference
Use this for defining, managing, and enforcing Formance Ledger schemas: account charts, transaction templates, and query templates.

Source: `docs.formance.com/modules/ledger/working-with/ledger-schema` (self-hosted, OSS license). Verify against current docs before relying on exact endpoint paths or defaults — this is a snapshot.

## Contents
- What a schema is and why to use one
- Chart structure (fixed segments, variables, patterns, `.self`, default metadata)
- Validation rules
- Managing schemas via API (create/list/get)
- Applying a schema to transactions and reverts
- Enforcement modes (`audit` vs `strict`)
- Transaction templates
- Query templates
- Full example

## What It Is
A Ledger Schema structures and validates account addresses, transaction templates, and queries within a ledger. It:
- Rejects typos like `users:alcie` before orphaned accounts form
- Enforces naming conventions (e.g. user IDs must match a given format)
- Auto-assigns default metadata to new accounts
- Records which schema version validated each transaction, for audit

A schema has three top-level fields:
```json
{
  "chart": {},
  "transactions": {},
  "queries": {}
}
```
`chart` defines valid account patterns. `transactions` and `queries` hold reusable templates — both may be empty objects.

## Defining The Chart

**Fixed segments** are literal path components: `banks:main`, `banks:fees`.

**Variable segments** start with `$` and match any value:
```json
{
  "users": {
    "$userId": {}
  }
}
```
Matches `users:123`, `users:alice`, etc.

**Pattern validation** — add `.pattern` with a regex to constrain a variable segment:
```json
{
  "banks": {
    "$iban": {
      ".pattern": "^[A-Z]{2}[0-9]{2}[A-Z0-9]{1,30}$"
    }
  }
}
```

**Leaf vs non-leaf accounts** — use `.self` when a segment has children but should also be valid on its own:
```json
{
  "orders": {
    "$orderId": {
      ".self": {},
      "pending": {},
      "completed": {}
    }
  }
}
```
Without `.self`, only `orders:123:pending` and `orders:123:completed` are valid — not `orders:123` alone.

**Default metadata** — auto-assign metadata when an account is first created:
```json
{
  "users": {
    "$userId": {
      ".metadata": {
        "type": { "default": "customer" },
        "tier": { "default": "standard" }
      }
    }
  }
}
```
Defaults apply only on first creation and never overwrite existing values.

## Validation Rules
- Segment names contain only letters, numbers, underscores, hyphens.
- Root segments must be fixed — no `$` prefix, no `.` properties.
- Maximum one variable per level (this is invalid — two variables at the same level):
```json
{
  "users": {
    "$userId": {},
    "$username": {}
  }
}
```
- `.pattern` only applies to variable segments.

## Managing Schemas

Schemas are **immutable** — a version cannot be modified after creation. Use semantic versioning (`v1.0.0`, `v1.1.0`, `v2.0.0`) to signal breaking vs non-breaking changes.

Create:
```bash
curl -X POST $FORMANCE_API_URL/api/ledger/v2/my-ledger/schemas/v1.0.0 \
  -H "Content-Type: application/json" \
  -d '{
    "chart": {
      "world": {},
      "users": {"$userId": {}},
      "merchants": {
        "$merchantId": {
          "revenue": {},
          "payouts": {}
        }
      }
    },
    "transactions": {}
  }'
```

List (supports `cursor`, `pageSize` [default 15], `sort` [`created_at` only], `order` [`asc`/`desc`, default `desc`]):
```bash
curl -X GET $FORMANCE_API_URL/api/ledger/v2/my-ledger/schemas
```

Get a specific version:
```bash
curl -X GET $FORMANCE_API_URL/api/ledger/v2/my-ledger/schemas/v1.0.0
```

## Applying A Schema To Transactions

Pass `schemaVersion` as a query parameter. The ledger validates every account in the transaction against the chart before committing:
```bash
curl -X POST $FORMANCE_API_URL/api/ledger/v2/my-ledger/transactions?schemaVersion=v1.0.0 \
  -H "Content-Type: application/json" \
  -d '{
    "postings": [
      {
        "source": "world",
        "destination": "users:alice",
        "amount": 1000,
        "asset": "USD/2"
      }
    ]
  }'
```

Reverts take the same parameter:
```bash
curl -X POST $FORMANCE_API_URL/api/ledger/v2/my-ledger/transactions/TX_ID/revert?schemaVersion=v1.0.0
```

## Enforcement Modes
| Mode | Behavior |
|------|----------|
| `audit` (default) | Allow the transaction; log validation failures for review |
| `strict` | Reject the transaction with an error |

Behavior matrix:
| Scenario | Strict | Audit |
|----------|--------|-------|
| Schema specified, validation passes | Commits | Commits |
| Schema specified, validation fails | Rejects | Warns, commits |
| Schema specified but doesn't exist | Rejects | Rejects |
| No schema specified, but schemas exist in ledger | Rejects | Warns, commits |
| No schema specified, no schemas exist | Commits | Commits |

Key caveat: a schema version that doesn't exist is always an error, in both modes. Enforcement mode only changes what happens on a *validation* failure, not a missing-schema error.

Configure via `ledger.schema-enforcement-mode` (env var `SCHEMA_ENFORCEMENT_MODE`):
```yaml
spec:
  settings:
    ledger.schema-enforcement-mode: "strict"
```

## Transaction Templates
Reusable Numscript programs defined inside the schema. Callers reference a template by name and pass variable values instead of sending raw Numscript.

Define:
```json
{
  "chart": {
    "world": {},
    "users": {
      "$userId": {
        "wallet": {}
      }
    }
  },
  "transactions": {
    "DEPOSIT": {
      "description": "Fund a user wallet",
      "script": "vars {\n  account $user\n}\nsend [COIN 10] (\n  source = @world\n  destination = $user\n)"
    }
  }
}
```
Template properties: `script` (required, the Numscript program), `description` (optional), `runtime` (optional — `machine` default or `experimental-interpreter`).

Execute:
```bash
curl -X POST $FORMANCE_API_URL/api/ledger/v2/my-ledger/transactions?schemaVersion=v1.0.0 \
  -H "Content-Type: application/json" \
  -d '{
    "script": {
      "template": "DEPOSIT",
      "vars": {
        "user": "users:alice:wallet"
      }
    },
    "metadata": {
      "reference": "DEP-2024-001"
    }
  }'
```
Variable types: strings (`"user": "users:alice:wallet"`) and monetary values (`"amount": "USD/2 5000"` or `{ "asset": "USD/2", "amount": 5000 }`). The template name is recorded on the resulting transaction for traceability.

## Query Templates
Reusable, parameterized queries against a specific resource type with typed variables.

Define:
```json
{
  "queries": {
    "RECENT_USER_TRANSACTIONS": {
      "description": "List transactions for a specific user",
      "resource": "transactions",
      "vars": {
        "userId": { "type": "account" }
      },
      "body": {
        "$match": { "destination": ":userId:" }
      },
      "params": {
        "pageSize": 25,
        "sort": "id:desc"
      }
    }
  }
}
```
Properties: `resource` (required — `transactions`, `accounts`, `logs`, or `volumes`), `body` (optional filter expression; variables referenced as `:varName:`), `vars` (optional, with types and optional defaults), `params` (optional pagination/sort defaults; `volumes` also supports `groupBy` and `insertionDate`), `description` (optional).

Run (requires `schemaVersion`):
```bash
curl -X POST $FORMANCE_API_URL/api/ledger/v2/my-ledger/queries/RECENT_USER_TRANSACTIONS/run?schemaVersion=v1.0.0 \
  -H "Content-Type: application/json" \
  -d '{
    "vars": {
      "userId": "users:alice"
    }
  }'
```
Request body fields: `vars` (values for declared variables), `params` (override template defaults), `cursor` (pagination). The response includes a `resource` field indicating the result type.

Variable substitution in filter bodies uses `:varName:`:
```json
{
  "vars": {
    "src": { "type": "account" },
    "dst": { "type": "account" }
  },
  "body": {
    "$and": [
      { "$match": { "source": ":src:" } },
      { "$match": { "destination": ":dst:" } }
    ]
  }
}
```

## Full Example: Payment Platform Schema
```json
{
  "chart": {
    "world": {},
    "platform": {
      ".self": {},
      "fees": {},
      "float": {}
    },
    "merchants": {
      "$merchantId": {
        ".pattern": "^mch_[a-zA-Z0-9]{16}$",
        ".self": {},
        ".metadata": {
          "type": { "default": "merchant" }
        },
        "pending": {},
        "available": {}
      }
    },
    "customers": {
      "$customerId": {
        ".pattern": "^cus_[a-zA-Z0-9]{16}$",
        ".metadata": {
          "type": { "default": "customer" }
        },
        "wallet": {}
      }
    },
    "orders": {
      "$orderId": {
        ".pattern": "^ord_[a-zA-Z0-9]{16}$",
        "capture": {},
        "refunds": {
          "$refundId": {
            ".pattern": "^ref_[a-zA-Z0-9]{16}$"
          }
        }
      }
    }
  },
  "transactions": {},
  "queries": {}
}
```
Valid accounts: `platform:fees`, `merchants:mch_abc123def456ghij:available`, `customers:cus_xyz789abc123defg:wallet`, `orders:ord_123abc456def789g:refunds:ref_abc123def456ghij`.

Rejected accounts: `merchants:acme` (doesn't match pattern), `customers:cus_abc:savings` (`savings` not defined), `payments:xyz` (`payments` not in chart).
