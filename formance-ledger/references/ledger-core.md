# Formance Ledger Core Reference
Use this for product-ledger modeling, account design, transaction semantics, volumes, time, filtering, and performance tradeoffs.
## Contents
- Platform model
- Accounts and assets
- Source/destination transaction model
- Volumes and balances
- Constraints and `@world`
- Metadata
- Bi-temporality
- Filtering and query performance
- Scaling model
## Platform Model
Formance Ledger is a programmable product ledger: it records real-time product money movement with scarcity, concurrency control, immutability, and auditability. It is not a replacement for a general ledger or ERP classification system.
Use it to answer product questions such as:
- Does this account have enough balance?
- Was this purchase committed exactly once?
- Which accounts received funds from this transaction?
- What was the effective balance at a historical time?
Delegate accounting classification, statements, and close processes to a downstream general ledger or accounting service.
## Accounts And Assets
Accounts are created on first use and isolated per ledger. Use hierarchical names with colon-separated segments:
```text
users:alice:wallet
merchants:merchant-1
platform:fees
payments:stripe:receivable
holds:purchase-123
```
Account segments should use letters, digits, underscores, or hyphens. Avoid encoding volatile metadata into account names when transaction metadata or account metadata is a better fit.
Assets use Unambiguous Monetary Notation:
```text
USD/2 10000       # $100.00
JPY/0 500         # 500 yen
BTC/8 100000000   # 1 BTC
GAME_COIN/0 1000  # 1000 whole game coins
```
Use integers only. JavaScript clients should use `BigInt` or strings for amounts. Prefer response settings that serialize large integers as strings when available.
## Source/Destination Model
Formance uses source/destination postings instead of debit/credit notation.
```json
{
  "source": "users:alice:wallet",
  "destination": "merchants:merchant-1",
  "asset": "USD/2",
  "amount": 10000
}
```
Interpretation:
| Field | Meaning |
|-------|---------|
| `source` | Money leaves this account |
| `destination` | Money arrives here |
| `input` volume | Total amount received by an account |
| `output` volume | Total amount sent by an account |
| Balance | `input - output` |
Multi-posting transactions commit atomically. Either every posting is applied or none are.
## Constraints And `@world`
The ledger enforces balanced, atomic transactions and no-negative-balance behavior unless a flow explicitly allows overdraft or uses `@world`.
`@world` is an infinite source/sink. Use it intentionally:
- Mint/insert value into the product ledger: `@world -> users:alice:wallet`
- Burn/remove value from the product ledger: `users:alice:wallet -> @world`
For external payment processors, a counterpart account can be clearer than direct `@world` usage:
```text
payments:stripe:receivable -> users:alice:wallet
```
This makes reconciliation against the PSP explicit.
## Metadata
Accounts and transactions support key-value metadata. Use metadata for business references, order IDs, customer/user IDs, PSP references, and reconciliation labels.
Metadata updates are additive and idempotent:
- New key: added
- Existing key with different value: updated
- Existing key with same value: no-op
Use a sentinel or empty value if a local convention needs "removed" semantics.
## Bi-Temporality
Ledger data can be reasoned about by effective transaction time and insertion time.
Use effective time for financial truth and historical balance questions. Use insertion time when replaying operational ingestion, debugging delayed writes, or reconciling when an event entered the system.
Backdated writes can affect historical balances. Call this out when designing reports, exports, or reconciliation jobs.
## Filtering And Query Performance
Filter transactions and accounts by fields such as account address, asset, metadata, and timestamps. Address matching is segment-oriented, not arbitrary SQL `%` matching.
Prefer the volumes endpoint for balance-style queries instead of scanning transactions. For high-volume systems, design account naming so prefix/segment filters match real operational queries.
## Scaling Model
Writes contend per ledger because each ledger has ordered transaction/log semantics. Multiple independent ledgers can scale horizontally better than one giant ledger if tenant isolation allows it.
Ledger-per-tenant is attractive when:
- Each tenant has separate economic rules or currencies
- Isolation matters for audit and blast radius
- Cross-tenant transfers are rare or can be modeled explicitly through an intermediary account
For shared economies, use one ledger and be deliberate about account naming, write hot spots, and query patterns.