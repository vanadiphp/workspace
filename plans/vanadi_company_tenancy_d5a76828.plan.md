---
name: "Vanadi company tenancy"
overview: "Make Vanadi Company a first-class Filament tenant with user membership in the account package, auto-scope all company-owned resources, then wire filament-chrome-demo via coolsam/filament-global-tenancy."
todos:
  - id: "company-tenant-model"
    content: "Account: slug + company_user pivot, Company HasName/users(), HasVanadiCompanies trait, config"
    status: completed
  - id: "scope-resources"
    content: "Remove company_id pickers; fill from Filament::getTenant(); CompanyResource unscoped; Setup/Health/eTIMS use tenant"
    status: completed
  - id: "demo-wire"
    content: "Install filament-global-tenancy in chrome-demo; User trait; seed membership + second company; smoke tenant URLs"
    status: completed
  - id: "tests"
    content: "Pest for slug/membership/trait and tenant-default company_id hooks"
    status: completed
isProject: false
---

# Vanadi multi-company Filament tenancy

## Decisions (locked)

- Tenant model = [`Vanadi\Account\Models\Company`](vanadiphp/account/src/Models/Company.php) inside **`vanadiphp/account`** (reusable, not demo-only).
- Auto-scope every company-owned Vanadi resource/model via Filament ownership relationship `company`.
- Demo uses [`coolsam/filament-global-tenancy`](filament-global-tenancy) so admin + app panels share the same company tenant.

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

## 1. Account package — Company as Filament tenant

In [`vanadiphp/account`](vanadiphp/account):

- Migration: add unique `slug` on `vanadi_companies`; create `vanadi_company_user` pivot (`company_id`, `user_id`, timestamps; unique pair). Configurable user model via `config('vanadi-account.user_model', App\Models\User::class)` (or `auth.providers.users.model`).
- [`Company`](vanadiphp/account/src/Models/Company.php):
  - Implement `Filament\Models\Contracts\HasName` → `getFilamentName(): string` returns `name`.
  - Auto-fill `slug` from `name` on create if empty (`Str::slug`, uniqueness suffix).
  - `users(): BelongsToMany` on the pivot.
- Host User contract helper: add a small trait `Vanadi\Account\Models\Concerns\HasVanadiCompanies` implementing the Filament `HasTenants` (+ optional `HasDefaultTenant`) methods against `Company` (`getTenants`, `canAccessTenant`, `getDefaultTenant`). Document that hosts must `use` it on their User and implement `FilamentUser` as today.
- Config keys in [`config/vanadi-account.php`](vanadiphp/account/config/vanadi-account.php): `user_model`, `tenancy.enabled` (default true for scoping assumptions).

## 2. Account / l10n-ke / etims — auto-scope Filament UI

Filament defaults ownership relationship name to `company` for tenant `Company` — all listed models already expose `company()`.

- Set panel ownership via global tenancy config `ownership_relationship => 'company'` (demo) so scoping is explicit.
- On **company-owned** resources, remove redundant `company_id` form selects and default `company_id` from `Filament::getTenant()` on create (Moves, Partners, Products, Journals, Taxes, Accounts, Branches, eTIMS sync actions).
- [`CompanyResource`](vanadiphp/account/src/Filament/Resources/Companies/CompanyResource.php): `$isScopedToTenant = false` so users can still list/create companies they belong to (tenant switcher handles “which company am I in”). On create, attach the current user to the new company.
- [`SetupAccounting`](vanadiphp/account/src/Filament/Pages/SetupAccounting.php) + [`AccountingHealthWidget`](vanadiphp/account/src/Filament/Widgets/AccountingHealthWidget.php): prefer `Filament::getTenant()` over a company picker when tenancy is active.
- eTIMS list actions that ask for `company_id` should use the current tenant.

## 3. Demo — filament-chrome-demo

- Path-require `coolsam/filament-global-tenancy` from [`../filament-global-tenancy`](filament-global-tenancy).
- Publish config; set:

```php
'enabled' => true,
'model' => \Vanadi\Account\Models\Company::class,
'slug_attribute' => 'slug',
'ownership_relationship' => 'company',
```

- Update [`app/Models/User.php`](filament-chrome-demo/app/Models/User.php) to use `HasVanadiCompanies`.
- Migrate; seed: ensure demo company has a `slug`, attach `admin@example.com`, optionally add a second company so the tenant switcher is exercisable.
- Smoke: login → land on `/admin/{slug}` → Moves/Partners only for that company → switch company → data changes.

## 4. Tests

- Account: Company slug generation, `HasName`, pivot attach, trait `getTenants`/`canAccessTenant` (Testbench user).
- Feature: creating a Partner/Move without `company_id` in the request fills from tenant when `Filament::setTenant()` is set in a Filament test (or unit-test the mutateFormDataUsing / create hooks).
- Keep domain Pest green; extend DomainCoverage as needed for new Company methods.

## 5. Out of scope for this pass

- Certified multi-db / Stancl tenancy.
- Changing non-Vanadi demo resources (Catalog Products, etc.) to company scope.
- Packagist release / pushing tags (local path demo first).
