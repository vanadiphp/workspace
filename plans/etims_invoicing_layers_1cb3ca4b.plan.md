---
name: "eTIMS invoicing layers"
overview: "Build Vanadi under ~/Projects/vanadiphp/* in order: account → l10n-ke → etims. Models and process-flow correctness first; Filament UI polish later."
todos:
  - id: "brand-lock"
    content: "Brand locked: Vanadi — Packagist/repos under vanadiphp/*"
    status: completed
  - id: "build-order"
    content: "Repos under ~/Projects/vanadiphp/*; build account then l10n-ke then etims; models/flow before UI polish"
    status: completed
  - id: "scaffold-account"
    content: "Scaffold ~/Projects/vanadiphp/account (vanadiphp/account) with Pest, migrations, ChartTemplate API stubs"
    status: completed
  - id: "account-models-flow"
    content: "Implement account models + posting flow (company, journals, accounts, taxes, moves/lines, partners, products, payments) — tests over UI"
    status: completed
  - id: "scaffold-l10n-ke"
    content: "Scaffold ~/Projects/vanadiphp/l10n-ke depending on account; KE CoA + VAT A-E + PIN/branch fields"
    status: completed
  - id: "scaffold-etims"
    content: "Scaffold ~/Projects/vanadiphp/etims; OSCU outbox + FiscalDocument on moves; soft-fail + receipt data"
    status: completed
  - id: "ui-polish-later"
    content: "After flows are green: Filament resources/pages polish for account, l10n-ke, etims"
    status: completed
  - id: "cert-boundary"
    content: "Document TIS certification boundary: account + l10n-ke + etims"
    status: completed
  - id: "github-repos"
    content: "Create GitHub repos vanadiphp/account, vanadiphp/l10n-ke, vanadiphp/etims and push"
    status: completed
  - id: "receipt-partial"
    content: "Rough CU/QR receipt Blade partial for signed moves"
    status: completed
  - id: "live-oscu"
    content: "Wire LiveEtimsClient to sandbox OSCU HTTP + device init credentials"
    status: completed
  - id: "account-phase-b"
    content: "Account Phase B: vendor bills, richer recon, journal UI"
    status: completed
  - id: "item-sync"
    content: "eTIMS saveItem / item classification cache before sales"
    status: completed
  - id: "purchase-fetch"
    content: "eTIMS purchase fetch (selectTrnsPurchaseSalesList) into vendor bills"
    status: completed
  - id: "ci-workflows"
    content: "GitHub Actions Pest CI on account, l10n-ke, etims"
    status: completed
  - id: "auto-fiscalize"
    content: "MovePosted event + optional auto-fiscalize listener"
    status: completed
  - id: "retry-command"
    content: "Artisan vanadi-etims:retry-failed for outbox"
    status: completed
  - id: "move-lines-ui"
    content: "Move lines RelationManager + create credit note action"
    status: completed
  - id: "tax-account-ui"
    content: "Filament Tax + Account (CoA) resources"
    status: completed
  - id: "install-chart-cmd"
    content: "Artisan vanadi-account:install-chart"
    status: completed
  - id: "phpstan-baselines"
    content: "phpstan.neon.dist + analyse scripts where missing"
    status: completed
  - id: "oscu-polish"
    content: "Polish OSCU to cert-ready (VAT A-E, payload, catalogue gate, code lists, CN, purchase dedupe, sandbox runbook) — before any VSCU"
    status: completed
  - id: "odoo-invoice-ux"
    content: "Odoo-like invoice UX with coolsam/filament-grid: list grid, Notebook form, GridField lines, send/print, product catalogue grid"
    status: completed
  - id: "setup-wizard-ux"
    content: "Accounting + l10n-ke + etims setup wizard and health checklist (company, chart, PIN/branch, device init, classifications)"
    status: completed
  - id: "vscu-later"
    content: "VSCU stub — only after OSCU polish is done"
    status: completed
  - id: "docs-site"
    content: "Vanadi docs site (account + l10n-ke + etims) — Starlight preferred for versioning"
    status: completed
isProject: false
---

## UX tranche notes (filament-grid)

Host/dev dependency: `coolsam/filament-grid` (Odoo-style editable list + `GridField` + `Notebook`).

Invoicing should feel like Odoo: create draft → edit lines in a grid → post (“Confirm”) → fiscalize/send → print with tax table + eTIMS CU block when signed. Product catalogue managed in an editable grid with eTIMS sync columns. Setup wizard walks Company → CoA → Kenya fiscal → OSCU device so fiscalization is not a buried form section.


## Autopilot queue (~55–70 min)

Work through in order; commit/push per package when a slice is green.

| # | Slice | Package | Est. |
|---|---|---|---|
| 1 | GitHub Actions Pest CI | all three | 8m |
| 2 | Item sync (`saveItem`) + `selectItemClsList` cache model | etims | 12m |
| 3 | `MovePosted` + optional auto-fiscalize | account + etims | 8m |
| 4 | `vanadi-etims:retry-failed` artisan | etims | 5m |
| 5 | Move lines RelationManager + credit-note action | account | 10m |
| 6 | Tax + Account Filament resources | account | 10m |
| 7 | Purchase fetch → draft `in_invoice` stub | etims | 10m |
| 8 | `vanadi-account:install-chart` + docs | account | 5m |

**Still later (not this hour):** VSCU, POS, bank reconciliation UI, Packagist publish, live sandbox against real KRA PIN.


# Accounting + l10n + eTIMS packaging

## Brand and workspace

**Vanadi** — Packagist vendor **`vanadiphp`**. PHP: `Vanadi\…`.

| Path | Package |
|---|---|
| [`~/Projects/vanadiphp/account`](/home/smaosa/Projects/vanadiphp/account) | `vanadiphp/account` |
| [`~/Projects/vanadiphp/l10n-ke`](/home/smaosa/Projects/vanadiphp/l10n-ke) | `vanadiphp/l10n-ke` |
| [`~/Projects/vanadiphp/etims`](/home/smaosa/Projects/vanadiphp/etims) | `vanadiphp/etims` |

Keep `coolsam/*` for horizontal Filament plugins (modules, chatter, chrome).

## Build order (locked)

1. **`account`** — models + posting process (tests first)
2. **`l10n-ke`** — chart template + KE fiscal fields on account models
3. **`etims`** — OSCU/outbox on posted moves

**Correctness before chrome:** domain models, migrations, services (post move, tax compute, chart install, eTIMS submit), and Pest coverage land first. Filament resources/pages can be minimal stubs, then polished in a later pass (`ui-polish-later`).

## Decisions locked

1. **Per-country localization plugins** (`vanadiphp/l10n-ke`, later `l10n-ug`, …) — **not** one growing mega-`l10n` package.
2. **Shared core** is Odoo-like **`vanadiphp/account`** (accounting/invoicing), not a thin invoice-only CRUD.
3. **eTIMS** is a Kenya EDI plugin on top of `account` + `l10n-ke`, same role as Odoo `l10n_ke_edi_oscu`.
4. **Sequential build** under `~/Projects/vanadiphp/*` as above; UI polish after flows.

## Why per-country packs (not one mega-l10n)

Odoo’s model: `account` core + many `l10n_XX` modules that depend on it and install a **chart template** for that country. Installing `account` auto-picks the pack for the company’s country.

| Approach | Verdict |
|---|---|
| One mega `l10n` with all countries | Reject — version coupling, certify/legal surface mixed, Kenya eTIMS release blocked by unrelated country work, huge download |
| Separate plugin per country only, no shared core | Reject — duplicate tax/CoA machinery |
| **`vanadiphp/account` + `vanadiphp/l10n-{cc}`** | **Adopt** — Odoo-identical packaging; Kenya ships independently; UG/TZ add packs later |

Shared cross-country pieces live in **`vanadiphp/account`** (and tiny helpers if needed), not in a kitchen-sink l10n:

- Tax engine, fiscal positions, chart template installer API
- `account.move` / lines, journals, sequences
- Multi-company, multi-currency hooks
- Country registry: `ChartTemplate::for('KE')` → resolves `L10nKe` pack when installed

Optional later: `vanadiphp/l10n` as a **meta/docs** package or discovery helper only — never the place where CoA/tax data accumulates.

## Core plugins (at least three)

```mermaid
flowchart TB
  Account[vanadiphp account]
  L10nKe[vanadiphp l10n-ke]
  Etims[vanadiphp etims]
  L10nUg[vanadiphp l10n-ug future]
  Account --> L10nKe
  Account --> L10nUg
  L10nKe --> Etims
```

| Package | Odoo analogue | Role |
|---|---|---|
| **`vanadiphp/account`** | `account` | Accounting core: CoA, journals, taxes, **moves**, partners, products, payments |
| **`vanadiphp/l10n-ke`** | `l10n_ke` | Kenya chart template, VAT A–E, PIN/branch defaults, KE reports hooks |
| **`vanadiphp/etims`** | `l10n_ke_edi_oscu` | OSCU/VSCU, outbox, SCU/QR; requires `account` + `l10n-ke` |

Composer: `etims` requires `l10n-ke` requires `account`. Hosts may install `account` + `l10n-ke` without eTIMS (books only). Hosts may not install eTIMS without the Kenya pack.

## Mimic Odoo accounting core (invoicing)

**Invoices are not a separate silo.** Mirror Odoo: commercial documents are **`account.move`** records with a move type.

| `move_type` | Meaning |
|---|---|
| `entry` | Miscellaneous journal entry |
| `out_invoice` | Customer invoice |
| `out_refund` | Customer credit note |
| `in_invoice` | Vendor bill |
| `in_refund` | Vendor credit note |

Core concepts to port (names can be Filament/Laravel idiomatic, behavior Odoo-shaped):

- **Company** — fiscal country, currency, default taxes, sequence ownership
- **Chart of accounts** — accounts, groups, types; installed from country **chart template**
- **Journals** — sale, purchase, cash, bank, misc; sequences per journal (and per branch where KE needs it)
- **Taxes / tax groups / fiscal positions** — computation on lines; KE maps `taxTyCd` A–E via l10n-ke
- **Partners** — receivable/payable, VAT/PIN fields (country pack extends)
- **Products** — income/expense accounts, default taxes; KE extends item classification
- **account.move + account.move.line** — draft → post → (cancel/reverse); invoice lines ⊂ move lines
- **Payments** — register payment, reconcile against move lines (MVP can be simpler; API shaped for full recon later)

Taxing flow (Odoo-like):

1. Line qty × price → untaxed  
2. Taxes from product/fiscal position → tax lines / tax table  
3. Post move → balanced GL lines (AR/revenue/tax)  
4. Kenya: on post of `out_invoice` / `out_refund`, enqueue eTIMS (soft-fail)

eTIMS reads a **FiscalDocument** view of the move (adapter), never owns invoice tables.

## Chart template API (keeps country space open)

```php
// In vanadiphp/account
interface ChartTemplate
{
    public function code(): string;           // 'ke'
    public function countryIso(): string;     // 'KE'
    public function install(Company $company): void; // accounts, taxes, journals, defaults
}

// vanadiphp/account discovers templates via tagged services / plugin register
AccountPlugin::make()->chartTemplates([KeChartTemplate::class]);

// vanadiphp/l10n-ke registers KeChartTemplate and Kenya field migrations on company/partner/product
```

Adding Uganda later = new Composer package `vanadiphp/l10n-ug` implementing `ChartTemplate` — **zero changes** to mega-l10n; optional small changes only if account core needs a new extension point.

## Kenya pack contents (`vanadiphp/l10n-ke`)

- Chart of accounts template (KES, standard KE structure — can start from a pragmatic starter CoA)
- Taxes mapped to eTIMS types **A–E** + rates
- Company: KRA PIN, default branch `bhfId`
- Branch/company places of supply as branches (`00` HQ)
- Partner: PIN + eTIMS branch code
- Product: packaging, origin, eTIMS product type, classification/UNSPSC placeholders
- Optional: auto-suggest install when company country = KE (Odoo `_auto_install_l10n` pattern)

## eTIMS (`vanadiphp/etims`)

- Depends on `account` + `l10n-ke`
- Device init, CMC key, sandbox/production
- Outbox on posted customer invoices/refunds
- Soft-fail (move stays posted; fiscal state pending/failed/signed)
- Credit notes: KRA reason + link to reversed move’s CU number
- Receipt: SCU block + tax table + QR stamped onto print views of the move
- Phase 2: purchases fetch, stock, BOM, VSCU, POS

**TIS certification boundary:** `account` + `l10n-ke` + `etims` (the trader invoicing system). Other Coolsam plugins stay outside that boundary.

## Feature phasing (within each package)

**account Phase A (first build):** companies, accounts/groups, journals, taxes, partners, products, `out_invoice` / `out_refund` moves, post + balanced GL lines, basic register payment — proven by Pest, not by polished UI.

**l10n-ke (second):** chart template install into a company, VAT A–E, PIN/branch/product fiscal columns.

**etims (third):** device init, outbox on post, soft-fail, fiscal fields on move, receipt DTO/partial (HTML/PDF can be rough).

**Later (all packages):** Filament UI polish; then account Phase B (vendor bills, recon) and C (bank, assets, reports); etims purchases/stock/VSCU/POS.

Do **not** wait for full accounting depth before Kenya eTIMS.

## Naming

**Brand: Vanadi.** Vendor/Packagist: `vanadiphp/*`.

```
vanadiphp/account      # Odoo account core
vanadiphp/l10n-ke      # Kenya pack
vanadiphp/etims        # KRA EDI
vanadiphp/l10n-ug      # future countries
```

Namespaces: `Vanadi\Account\…`, `Vanadi\L10nKe\…`, `Vanadi\Etims\…`.  
Filament: `AccountPlugin`, `L10nKePlugin`, `EtimsPlugin` registered on the panel.  
`coolsam/*` stays for horizontal Filament plugins.



## Explicit non-goals

- Mono-repo single `l10n` package that accumulates every country
- eTIMS without `account` / without `l10n-ke`
- Separate “invoice” schema that never posts moves (breaks Odoo mimicry)
- Full IFRS suite before Kenya TIS works end-to-end
