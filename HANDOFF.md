# Vanadi (`vanadiphp`) — current-state handoff

**Date:** 19 Dec 2026  
**Workspace:** `/home/smaosa/Projects/vanadiphp`  
**Brand:** Vanadi · Packagist vendor **`vanadiphp`** · PHP namespaces `Vanadi\…`  
**Author:** Sam Maosa (`coolsam726` on GitHub)  
**Local demo:** `/home/smaosa/Projects/filament-chrome-demo` → https://github.com/coolsam726/filament-chrome-demo (private; path-requires account / l10n-ke / etims + `coolsam/filament-global-tenancy`)

Do not recreate the packages. Continue from this tree (`php`, `composer`, `git`, `gh` on the host).

---

## One-line status

Domain packages **account → l10n-ke → etims** plus composition root **`vanadiphp/filament`**: **Settings** panel owns Apps (`/settings/{company}`); **Accounting** is books only. Tenancy + Settings/Apps merged 18 Dec 2026. **19 Dec 2026:** Odoo-style invoice shell (form-shell, chatter preview, document layout, flexible payment modal) is implemented in local trees; flexible-modal hang that exhausted RAM/swap is fixed. **Next:** land those PRs; Starlight panel-modularity guide; certified VSCU; Packagist tags.

---

## Packages & remotes

| Local path | Composer | Namespace | GitHub (`main`) | Notes |
|---|---|---|---|---|
| [`account/`](account/) | `vanadiphp/account` | `Vanadi\Account` | https://github.com/vanadiphp/account | Tenancy + `AccountModule` (optional filament) |
| [`l10n-ke/`](l10n-ke/) | `vanadiphp/l10n-ke` | `Vanadi\L10nKe` | https://github.com/vanadiphp/l10n-ke | `L10nKeModule`; nav gated by Apps |
| [`etims/`](etims/) | `vanadiphp/etims` | `Vanadi\Etims` | https://github.com/vanadiphp/etims | `EtimsModule`; nav gated by Apps |
| [`filament/`](filament/) | `vanadiphp/filament` | `Vanadi\Filament` | https://github.com/vanadiphp/filament | Panels, launcher, chrome, ModuleAccess |
| [`docs/`](docs/) | — | — | https://github.com/vanadiphp/docs | Astro Starlight |

**Dependency order:** `etims` → `l10n-ke` → `account` (path repos in each package’s `composer.json` for local develop).

**TIS certification boundary:** only these three packages — see [`CERTIFICATION.md`](CERTIFICATION.md). Horizontal Coolsam Filament plugins stay outside that boundary.

Invoice UI plugins (path repos from the demo):

| Local path | Composer | Notes |
|---|---|---|
| `/home/smaosa/Projects/filament-chatter` | `coolsam/filament-chatter` | Side pane: Activity or host preview |
| `/home/smaosa/Projects/filament-form-shell` | `coolsam/filament-form-shell` | Odoo record-page shell |
| `/home/smaosa/Projects/filament-flexible-modal` | `coolsam/filament-flexible-modal` | Drag / resize / fullscreen action modals |
| `/home/smaosa/Projects/filament-grid` | `coolsam/filament-grid` | Invoice line notebook |

Full invoice-shell notes: [`plans/odoo_invoice_shell_b7e4c1a2.plan.md`](plans/odoo_invoice_shell_b7e4c1a2.plan.md).

Workspace meta (this folder’s git repo): `README.md`, `CERTIFICATION.md`, this `HANDOFF.md`, [`plans/`](plans/). Nested package dirs are gitignored — each has its own remote.

---

## Architecture (locked)

```mermaid
flowchart TB
  Account[vanadiphp/account]
  L10nKe[vanadiphp/l10n-ke]
  Etims[vanadiphp/etims]
  Account --> L10nKe
  L10nKe --> Etims
```

```mermaid
flowchart LR
  User -->|belongsToMany| Company
  Panel -->|tenant Company slug| TenantCtx
  TenantCtx -->|scopes company_id| Resources
  Resources --> Moves
  Resources --> Partners
  Resources --> Products
  Resources --> Branches
  Resources --> EtimsSubmissions
```

- Invoices are **`account.move`** records (`out_invoice` / `out_refund` / `in_invoice` / `in_refund`), not a separate invoice silo.
- Country packs implement `Vanadi\Account\Contracts\ChartTemplate` and register via `ChartTemplateRegistry` / config.
- eTIMS is Kenya EDI on top of posted customer invoices/refunds: **soft-fail outbox** — books stay posted if KRA fails.
- **Tenant model = `Vanadi\Account\Models\Company`.** Hosts use `HasVanadiCompanies` on User and panel tenancy (`coolsam/filament-global-tenancy` or `Panel::tenant(Company::class, 'slug')` with `ownership_relationship => company`).

---

## Multi-company Filament tenancy (shipped locally; PR in flight)

### Account

- Migration [`database/migrations/2026_03_16_000002_add_company_tenancy.php`](account/database/migrations/2026_03_16_000002_add_company_tenancy.php): unique nullable `slug` on `vanadi_companies`; `vanadi_company_user` pivot.
- [`Company`](account/src/Models/Company.php): `HasName` → `getFilamentName()`, auto-slug on create, `users()`, route key `slug` when column exists.
- Trait [`HasVanadiCompanies`](account/src/Models/Concerns/HasVanadiCompanies.php): `getTenants` / `canAccessTenant` / `getDefaultTenant`.
- Helper [`CurrentCompany`](account/src/Support/CurrentCompany.php): reads `Filament::getTenant()` when `vanadi-account.tenancy.enabled`.
- Config: `tenancy.enabled`, `user_model` (falls back to `auth.providers.users.model`).
- Filament: strip redundant `company_id` selects; create hooks use tenant; [`CompanyResource`](account/src/Filament/Resources/Companies/CompanyResource.php) `$isScopedToTenant = false` + attach creator on create; Setup / Health prefer tenant.
- `runsMigrations()` on package SP (hosts that already published migrations should mark package migration names as run to avoid double-create).

**Tests:** `tests/Feature/CompanyTenancyTest.php` (slug, pivot, trait, `CurrentCompany`) + DomainCoverage extensions. Domain clover **100%** (563 stmts) with pcov.

### l10n-ke / etims

- Branch resource: no company picker (tenant-owned).
- eTIMS item classification sync action: `CurrentCompany::require()`.
- Both packages: `runsMigrations()` aligned with account.

### Demo (`filament-chrome-demo`)

- Path-require `coolsam/filament-global-tenancy`; config enabled → `Company`, `slug`, ownership `company`.
- `App\Models\User` uses `HasVanadiCompanies` + `HasTenants` / `HasDefaultTenant`.
- Seeder [`VanadiTenancySeeder`](../filament-chrome-demo/database/seeders/VanadiTenancySeeder.php): slugs, membership for `admin@example.com`, second company, per-company partners.
- Non-Vanadi App Filament resources + chatter resources: `$isScopedToTenant = false` (Filament’s static lives on `Resource` — must redeclare per class; do **not** call `scopeToTenant(false)` on unrelated resources).
- Smoke: `/admin` → `/admin/{slug}`; partners scoped per company.
- Private GitHub: https://github.com/coolsam726/filament-chrome-demo (`main` seeded with tenancy wiring).

### Related Coolsam change

- `filament-chatter` resources declare `$isScopedToTenant = false` so global company tenancy does not require a `company()` relation on chatter models.

### `vanadiphp/filament` (composition root)

- Depends on `coolsam/filament-panel-launcher` + `coolsam/filament-chrome`.
- `RegisterVanadiModules` event → domain `*Module` adapters register panels/plugins.
- Builds **Settings** panel (`/settings`, sort 10) with **Apps** as home (`AppsPage` route `/`); **Accounting** panel (`/accounting`) with Dashboard only (no Apps).
- Chrome (**Shamar** default; AppInverse unless overridden; all `BUNDLED_THEMES` in the switcher), launcher tiles for Settings + Accounting.
- Fluent chrome: `Vanadi::configure()->shamar()->allThemes()->panel(…)` — global + per-panel overrides over `config/vanadi-filament.php`.
- Domain plugins register navigation groups (Accounting / Kenya / eTIMS) so composed panels keep that structure.
- `ModuleAccess` + `vanadi_company_module`: per-Company install/uninstall; `ModuleDependencies` blocks uninstall of parents with installed children (cascade optional); resource nav gated via `NavigationGate`.
- `CoreModule` is always installed / system (hidden from Apps grid).
- À la carte: hosts can still `->plugin(AccountPlugin::make())` without this package.

### Demo layout

- **Admin** — Filament chrome/catalog only (no Vanadi plugins).
- **Settings** — Apps installer at `/settings/{company-slug}` (default landing).
- **Accounting** — Vanadi books at `/accounting/{company-slug}/…` (no `/apps` route).
- Seed [`VanadiTenancySeeder`](../filament-chrome-demo/database/seeders/VanadiTenancySeeder.php): `nairobi-demo-traders` = account+l10n-ke+etims; `mombasa-branch-co` = account only (nav gated).
- Demo DB: rely on package `runsMigrations()` — do not re-publish duplicate Vanadi migrations into `database/migrations`.

---

## What shipped (domain / Filament UI)

### `vanadiphp/account`

**Domain**

- Models: Company, Account/Group, Journal, Tax/TaxGroup, Partner, Product, Move/MoveLine, Payment
- Services: `ChartInstaller`, `InvoiceFactory` (incl. `reverse()` credit notes), `PostMoveService`, `RegisterPaymentService`, `TaxCalculator`, `Money` (BCMath)
- Events: `MovePosted` (fired after successful post)
- Charts: `GenericChartTemplate` (sale + purchase journals/taxes)
- Artisan: `vanadi-account:install-chart {company} {template}`

**Filament (`AccountPlugin`)** — still mounts on whatever panel the host attaches it to (typically admin today)

- Company (Accounting defaults / Kenya fiscal / eTIMS device; install chart; optional device init)
- Partner, Product (filament-grid + bulk Sync to eTIMS)
- Move: Notebook + GridField lines; Confirm / pay / credit note / fiscalize
- Setup wizard + AccountingHealthWidget
- Journal, Tax, Chart of accounts

**Depends on** host `coolsam/filament-grid`.

### `vanadiphp/l10n-ke`

- `KeChartTemplate` (`ke`): KES CoA, VAT sale A–E + purchase input VAT, journals, HQ `Branch`
- Filament: `BranchResource` (Kenya nav group)

### `vanadiphp/etims`

- Drivers: `mock` | `live` | `vscu` (signer stub)
- Soft-fail outbox + optional auto-fiscalize on `MovePosted`
- Filament: Submissions + Item classifications

---

## Invoice shell (19 Dec 2026)

Odoo-like invoice UX on `account.move`. Demo URL: `http://127.0.0.1:8000/accounting/nairobi-demo-traders/moves/1/edit`.

- Optional plugins: `MovePages` picks chatter / form-shell pages only when those packages exist. Use `trait_exists` for traits.
- `MoveResource::$slug = 'moves'` — do not let `ChatterMoveResource` rename routes to `moves/chatter-moves`.
- Status tracker: Partial highlights the last step labeled **Partially paid**. Totals are two decimals via `Money::round()`.
- Chatter side pane hosts `invoice-preview-pane`. Form-shell split CSS must keep the invoice sheet from collapsing the form.
- Flexible modal hang: document-wide class observer + unconditional `classList.remove()` looped after the first modal open. Fixed in `filament-flexible-modal/resources/js/flexible-modal.js` (`windowNeedsReset`, scan only modal mutations, disconnect observer while scanning). Hard-refresh after pulling JS.
- Kenya chart install is idempotent.

Verified 19 Dec 2026: account Pest 73 passed; INV/0001 Register payment open/close stayed responsive; heap ~12 MB; swap 0.

## Follow-ups (priority)

1. Land invoice-shell PRs (account, l10n-ke, chatter, grid, form-shell, flexible-modal, demo, workspace handoff).
2. **Docs site:** tenancy install section + Settings/Apps + panel-modularity guide (modular `vanadiphp/filament` vs à la carte plugins); Pages deploy when tags land.
3. Certified VSCU signer + KRA soak.
4. Bank recon UI; Packagist tags.
5. Fix any orphaned company modules (Accounting uninstalled while children still “Installed”) via Settings → Apps.
6. Remaining invoice polish if still open: draft move 3, create-invoice shell, print, document layout.

---

## Agent / human checklist to resume

1. Read this file + `CERTIFICATION.md`
2. `git -C account status` / same for `l10n-ke` / `etims`
3. Run Pest (+ pcov clover assert on account) before changing domain code
4. Prefer small commits per package; before push run `gh pr view` — **only push if PR `state` is OPEN**; if MERGED/CLOSED, new branch from default base + new PR
5. Do not force-push `main`; do not commit `.env` or real CMC keys
6. Demo tenancy: `php artisan db:seed --class=VanadiTenancySeeder`; login `admin@example.com` / `password`

---

## Quality snapshot

| Package | Pest (approx.) |
|---|---|
| filament | PanelBuilder / ModuleAccess / ModuleDependencies / Apps (~19 Pest) |
| account | tenancy + AccountModule presentation (PR #1 merged); invoice presentation Pest 73 passed locally 19 Dec 2026 |
| l10n-ke | Branch tenancy + L10nKeModule (PR #1 merged) |
| etims | Company settings + soft credential errors (~58 Pest; PR #1 merged) |
| filament-chrome-demo | Chrome smoke + Vanadi Settings Apps smoke (9 tests; PR #1 merged) |

**Tenancy + Settings/Apps: merged to `main` (18 Dec 2026)**

| Repo | PR |
|---|---|
| account | https://github.com/vanadiphp/account/pull/1 |
| l10n-ke | https://github.com/vanadiphp/l10n-ke/pull/1 |
| etims | https://github.com/vanadiphp/etims/pull/1 |
| filament | https://github.com/vanadiphp/filament/pull/1 |
| filament-chrome-demo | https://github.com/coolsam726/filament-chrome-demo/pull/1 |

**Invoice shell PRs (opened 19 Dec 2026)**

| Repo | PR |
|---|---|
| workspace | https://github.com/vanadiphp/workspace/pull/1 |
| account | https://github.com/vanadiphp/account/pull/2 |
| l10n-ke | https://github.com/vanadiphp/l10n-ke/pull/2 |
| filament-chatter | https://github.com/coolsam726/filament-chatter/pull/21 |
| filament-grid | https://github.com/coolsam726/filament-grid/pull/15 |
| filament-chrome-demo | https://github.com/coolsam726/filament-chrome-demo/pull/2 |
| filament-form-shell | https://github.com/coolsam726/filament-form-shell (initial `main`; no prior remote) |
| filament-flexible-modal | https://github.com/coolsam726/filament-flexible-modal (initial `main`; no prior remote) |

Starlight docs next. Invoice shell plan: [`plans/odoo_invoice_shell_b7e4c1a2.plan.md`](plans/odoo_invoice_shell_b7e4c1a2.plan.md). Other plans live under [`plans/`](plans/).
