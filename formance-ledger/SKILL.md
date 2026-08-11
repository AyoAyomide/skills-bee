---
name: formance-ledger
description: "Formance Ledger reference — product-ledger design, account model, Numscript, REST API/operations, and codebase internals. Use when designing, writing, or debugging Formance Ledger integrations or Numscript programs."
---

# Formance Ledger Reference

Use this skill as a router for Formance Ledger work: core concepts, Numscript, REST API/operations, and implementation internals.

## Current Assumptions
- Treat Formance docs and GitHub releases as version-sensitive. If exact release numbers, "latest", endpoint availability, or deployment flags matter, verify against current official sources before finalizing.
- The local docs snapshot was built from Formance docs and DeepWiki/codebase notes. Prefer official docs for public API behavior; use the DeepWiki/codebase notes for implementation-level reasoning.
- `formancehq/ledger` is the MIT-licensed core product ledger and Numscript engine. Enterprise modules such as Wallets, Flows, Reconciliation, Auth, Webhooks, SSO, and Console are separate products layered on top — treat them as reference designs unless the target project explicitly depends on them.
- `formancehq/payments` is a separate project (PSP payment orchestration/connectors). It is not the ledger and is out of scope for this skill.

## Load The Right Reference
| Task | Read |
|------|------|
| Product-ledger concepts, account model, source/destination postings, assets, volumes, constraints, bi-temporality, filtering, scaling basics | `references/ledger-core.md` |
| Numscript syntax, variables, sources/destinations, allocation, rounding, save, overdraft, functions, experimental interpreter features | `references/numscript.md` |
| REST API calls, idempotency, bulk processing, events/pipelines, deployment notes | `references/api-operations.md` |
| Ledger Schema: account chart validation, transaction/query templates, enforcement modes, schema versioning | `references/ledger-schema.md` |
| Codebase internals, PostgreSQL schema, transaction lifecycle, idempotency implementation, log hash chain, storage architecture, K8s operator | `references/deepwiki-codebase-reference.md` |
| Crawl provenance and docs coverage notes | `references/doc-crawl-inventory.md` |

## Operating Guidance
1. Identify whether the user needs public usage guidance, Numscript authoring help, API/operations detail, or implementation internals.
2. Load the smallest matching reference file before answering or coding.
3. Model financial flows as atomic source/destination movements. Preserve idempotency at whatever business boundary matters (order, purchase, transfer).
4. Use arbitrary-precision integer amounts. Avoid floating point in examples and code.
5. Be explicit about whether money is minted from `@world`, moved between real accounts, held pending, or collected as a fee — don't leave the semantics implicit.
6. For production advice, call out concurrency and write contention per ledger, migration/version assumptions, and audit/reconciliation implications.

## Quick Patterns

Mint funds:
```numscript
send [USD/2 10000] (
  source = @world
  destination = @users:alice:wallet
)
```

Move funds between real accounts, with a counterpart receivable for reconciliation:
```numscript
send [USD/2 10000] (
  source = @payments:stripe:receivable allowing overdraft up to [USD/2 100000000]
  destination = @users:alice:wallet
)
```

Split a payment with a platform fee:
```numscript
send [USD/2 10000] (
  source = @users:alice:wallet
  destination = {
    90% to @merchants:merchant-1
    remaining to @platform:fees
  }
)
set_tx_meta("order_id", "order-123")
```

Protect idempotency:
- Use `Idempotency-Key` for retry-safe command submission.
- Use transaction `reference` for external business identity mapping.
- Treat duplicate references as conflicts to investigate, not silent success.
