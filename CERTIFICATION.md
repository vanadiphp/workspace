# TIS certification boundary

Kenya KRA **Tax Invoice System (TIS)** certification for Vanadi covers exactly three packages:

| Package | Role |
|---|---|
| [`vanadiphp/account`](account/) | Accounting core — journals, taxes, posted moves |
| [`vanadiphp/l10n-ke`](l10n-ke/) | Kenya CoA, VAT A–E, PIN / branch / item fiscal fields |
| [`vanadiphp/etims`](etims/) | OSCU outbox, soft-fail fiscalization, CU / QR receipt data |

Anything outside these three (other Coolsam Filament plugins, website builders, automation, payments, etc.) is **out of certification scope**.

## Guarantees for cert demos

1. Customer invoices and credit notes are `account.move` records (`out_invoice` / `out_refund`).
2. Posting balances the GL; fiscalization never rolls back a posted move.
3. Failed OSCU calls leave `etims_state = failed` and retry metadata on the outbox row.
4. Signed moves carry CU invoice number, receipt number, signature, internal data, and QR URL.

## Current coverage

- Live OSCU client (`selectInitOsdcInfo`, `saveTrnsSalesOsdc`, `saveItem`, `selectItemClsList`, `selectTrnsPurchaseSalesList`) — mock + Http::fake
- Soft-fail outbox, optional auto-fiscalize on `MovePosted`, retry artisan
- Vendor bills / credit notes / AR+AP payments
- Filament resources across account, l10n-ke, etims

## Still out of scope for TIS MVP

- Certified VSCU / POS / stock-BOM (a **VSCU driver stub** exists for wiring only — not fiscal proof)
- Production KRA credentials in CI
- Bank statement reconciliation UI

## Develop / verify

```bash
cd ~/Projects/vanadiphp/account && vendor/bin/pest
cd ~/Projects/vanadiphp/l10n-ke && vendor/bin/pest
cd ~/Projects/vanadiphp/etims && vendor/bin/pest
```

Artisan helpers: `vanadi-account:install-chart`, `vanadi-etims:retry-failed`, `vanadi-etims:sync-classifications`, `vanadi-etims:import-purchases`.
