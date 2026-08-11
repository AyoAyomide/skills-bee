# Numscript Reference
Use this for writing or reviewing Formance Numscript programs.
## Contents
- Structure
- Monetary notation
- Sources
- Destinations
- Rounding
- Save and overdraft
- Variables
- Metadata
- Functions and experimental features
## Structure
A Numscript program usually contains:
1. Optional feature flags
2. Optional `vars` block
3. One or more `send` statements
4. Optional metadata writes
```numscript
vars {
  monetary $price
  account $buyer
  account $merchant
}
send $price (
  source = $buyer
  destination = $merchant
)
```
## Monetary Notation
Use `[ASSET/SCALE AMOUNT]`:
```numscript
[USD/2 10000]     # $100.00
[GAME_COIN/0 50]  # 50 coins
```
Use `*` to move the whole available balance for an asset:
```numscript
send [USD/2 *] (
  source = @orders:123
  destination = @merchants:merchant-1
)
```
## Sources
Single source:
```numscript
send [USD/2 10000] (
  source = @users:alice:wallet
  destination = @merchants:merchant-1
)
```
Ordered sources draw sequentially until the amount is satisfied:
```numscript
send [USD/2 10000] (
  source = {
    max [USD/2 2500] from @users:alice:promo
    @users:alice:wallet
  }
  destination = @merchants:merchant-1
)
```
Portioned sources split responsibility:
```numscript
send [USD/2 10000] (
  source = {
    10% from @platform:subsidy
    remaining from @users:alice:wallet
  }
  destination = @merchants:merchant-1
)
```
## Destinations
Single destination:
```numscript
send [USD/2 10000] (
  source = @users:alice:wallet
  destination = @merchants:merchant-1
)
```
Allocation destination:
```numscript
send [USD/2 10000] (
  source = @users:alice:wallet
  destination = {
    90% to @merchants:merchant-1
    remaining to @platform:fees
  }
)
```
Ordered destinations with caps:
```numscript
send [GAME_COIN/0 100] (
  source = @world
  destination = {
    max [GAME_COIN/0 20] to @users:alice:bonus
    remaining to @users:alice:wallet
  }
)
```
Use `kept` when a portion should remain in the source account.
## Rounding
Numscript avoids floating point. Split results are integer amounts. Remainders are distributed deterministically according to the allocation rules.
When mixing percentage allocations and fixed fees, place percentage-based allocations before fixed amounts unless the desired behavior is carefully tested.
## Save And Overdraft
`save` protects a minimum balance:
```numscript
save [USD/2 100] from @merchants:merchant-1
send [USD/2 500] (
  source = @merchants:merchant-1
  destination = @payouts:batch-1
)
```
Overdraft allows controlled negative balance behavior:
```numscript
send [USD/2 10000] (
  source = @payments:stripe:receivable allowing overdraft up to [USD/2 1000000]
  destination = @users:alice:wallet
)
```
Use overdraft only for accounts whose negative state has clear business meaning, such as external receivables.
## Variables
Common variable types:
```numscript
vars {
  monetary $price
  account $buyer
  portion $fee
  asset $asset
  number $order_id
  string $reference
}
```
Variable names are lowercase, start with a letter or underscore, and contain letters, digits, or underscores.
API variable injection commonly passes monetary values as strings:
```json
{
  "script": {
    "vars": {
      "price": "USD/2 10000",
      "buyer": "users:alice:wallet",
      "fee": "10%"
    }
  }
}
```
## Metadata
Use metadata writes to make transactions and accounts explainable:
```numscript
set_tx_meta("order_id", "purchase-123")
set_tx_meta("merchant_id", "merchant-1")
set_account_meta(@users:alice:wallet, "kyc_status", "verified")
```
Typed metadata may be required for interpreter functions that read metadata.
## Experimental Features
Experimental interpreter features require both deployment/runtime enablement and feature flags in the script. Verify current docs before relying on them in production.
Common features include:
- `experimental-oneof`
- `experimental-account-interpolation`
- `experimental-mid-script-function-call`
- `experimental-overdraft-function`
- `experimental-get-asset-function`
- `experimental-get-amount-function`
- `experimental-asset-colors`
Example account interpolation:
```numscript
#![feature("experimental-account-interpolation")]
vars {
  string $user_id
}
send [GAME_COIN/0 100] (
  source = @world
  destination = @users:$user_id:wallet
)
```
Before finalizing production code, check whether the default runtime, experimental interpreter, and feature flags are supported by the target Ledger version.