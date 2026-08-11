# Formance Docs - Crawl Inventory
This skill was originally built by crawling `docs.formance.com` and cross-referencing against the codebase at `github.com/formancehq/ledger`.
## Freshness Note
The docs and releases are version-sensitive. Treat this file as crawl provenance, not current truth. Before answering questions that depend on exact page existence, endpoint availability, feature flags, release numbers, or "latest" versions, verify against official Formance docs and GitHub releases.
## Sections Crawled (all successful)
| Section | URL | Status |
|---------|-----|--------|
| Ledger overview | /modules/ledger | ✓ |
| Quick Start | /modules/ledger/quick-start | ✓ |
| Accounts | /modules/ledger/core-concepts/accounts | ✓ |
| Constraints | /modules/ledger/core-concepts/constraints | ✓ |
| Source/Destination | /modules/ledger/core-concepts/source-destination | ✓ |
| Bi-temporality | /modules/ledger/working-with/bi-temporality | ✓ |
| Bulk processing | /modules/ledger/working-with/bulk-processing | ✓ |
| Filtering queries | /modules/ledger/working-with/filtering-queries | ✓ |
| Idempotency | /modules/ledger/working-with/idempotency | ✓ |
| Ledger Schema | /modules/ledger/working-with/ledger-schema | ✓ |
| Scaling | /modules/ledger/advanced/architecting-for-scale | ✓ |
| Events Publishers | /modules/ledger/advanced/events-publishers | ✓ |
| Performance Model | /modules/ledger/advanced/performance-model | ✓ |
| Numscript overview | /modules/numscript | ✓ |
| Program Structure | /modules/numscript/program-structure | ✓ |
| Selecting Interpreter | /modules/numscript/interpreter | ✓ |
| Send | /modules/numscript/reference/send | ✓ |
| Sources | /modules/numscript/reference/sources | ✓ |
| Destinations | /modules/numscript/reference/destinations | ✓ |
| Rounding | /modules/numscript/reference/rounding | ✓ |
| Save | /modules/numscript/reference/save | ✓ |
| Overdraft | /modules/numscript/reference/overdraft | ✓ |
| Variables | /modules/numscript/reference/variables | ✓ |
| Metadata | /modules/numscript/reference/metadata | ✓ |
| Functions | /modules/numscript/reference/functions | ✓ |
| oneof | /modules/numscript/reference/oneof | ✓ |
| Account Interpolation | /modules/numscript/reference/account-interpolation | ✓ |
| get_asset | /modules/numscript/reference/get-asset | ✓ |
| get_amount | /modules/numscript/reference/get-amount | ✓ |
| Asset Colors | /modules/numscript/reference/asset-colors | ✓ |
| Wallets overview | /modules/wallets | ✓ |
| Wallets basics | /modules/wallets/basic-operations | ✓ |
| Creating wallets | /modules/wallets/creating | ✓ |
| Adding funds | /modules/wallets/adding-funds | ✓ |
| Spending funds | /modules/wallets/spending-funds | ✓ |
| Managing holds | /modules/wallets/managing-holds | ✓ |
| Flows | /modules/flows | ✓ |
| Reconciliation | /modules/reconciliation | ✓ |
| Connectivity | /modules/connectivity | ✓ |
## Previously 404 Pages
These slugs were reported as unavailable during the original crawl. They may have reappeared or moved since then; verify current docs before citing them as removed:
- `/core-concepts/postings-and-transactions` — content merged elsewhere
- `/core-concepts/designing-a-chart-of-accounts`
- `/working-with/assets-currency-conversion`
- `/working-with/data-isolation-with-buckets`
- `/working-with/from-credit-debit-to-source-destination`
- `/working-with/streaming-to-analytics-systems`
- `/numscript/unambiguous-monetary-notation`
- `/numscript/reference/mid-script-function-calls`
- `/wallets/basic-wallet-operations`
- `/wallets/holding-and-confirm`
## Key CLI Tool: `fctl`
Not covered in detail in the skill. `fctl` is the Formance CLI (MIT, Go, repo: `formancehq/fctl`). Key commands:
- `fctl login` — auth with Formance Cloud
- `fctl ui` — open console
- `fctl ledger create <name>` — create ledger
- `fctl ledger transactions num - --confirm --ledger <name>` — run inline Numscript
- `fctl wallets credit <amount> <asset> --name <wallet>` — credit wallet
- `fctl wallets debit <amount> <asset> --name <wallet> [--pending]` — debit or hold
- `fctl wallets holds confirm <hold-id> [--amount N] [--final]` — confirm hold
- `fctl wallets holds void <hold-id>` — cancel hold