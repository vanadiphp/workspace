---
name: "Vanadi core panels"
overview: "Add vanadiphp/filament for Vanadi panels, Panel Launcher, Filament Chrome (nav modes), dual plugin registration, and Odoo-style per-Company module enablement."
todos:
  - id: "scaffold-core"
    content: "Scaffold vanadiphp/filament (SP, config, ModuleRegistry, panels, panel-launcher + filament-chrome)"
    status: completed
  - id: "tenant-modules"
    content: "Per-Company module install state + ModuleAccess; gate launcher panels and plugin nav/resources"
    status: completed
  - id: "module-adapters"
    content: "Add Account/L10nKe/Etims modules without coupling *Plugin classes to vanadiphp/filament"
    status: completed
  - id: "demo-wire"
    content: "Path-require vanadiphp/filament; strip Vanadi from Admin; seed modules; smoke launcher + chrome nav + gates"
    status: completed
  - id: "tests-docs"
    content: "Pest for registry + ModuleAccess + chrome on Vanadi panels; dual-path docs; HANDOFF"
    status: completed
isProject: false
---

# Vanadi filament package + Accounting panel modularity

Locked decisions:

- New package **`vanadiphp/filament`** (`Vanadi\Filament\…`)
- Demo Admin has **no Vanadi** (chrome only)
- **Dual registration**: auto panels via package *and* independent `->plugin(AccountPlugin::make())` forever
- **Per-tenant modules** (Odoo-style): enable/disable modules per **Company** tenant — controls panel visibility in the launcher and plugin/resource access on shared panels
- **Filament Chrome baked into `vanadiphp/filament`**: Vanadi-owned panels get `FilamentChromePlugin` so hosts get App / Side / Top / AppInverse navigation modes (and theme switcher) without wiring chrome themselves

```mermaid
flowchart TB
  FilamentPkg[vanadiphp/filament]
  PL[coolsam/filament-panel-launcher]
  Chrome[coolsam/filament-chrome]
  Acc[vanadiphp/account]
  L10n[vanadiphp/l10n-ke]
  Etims[vanadiphp/etims]
  FilamentPkg --> PL
  FilamentPkg --> Chrome
  Acc -->|AccountModule| FilamentPkg
  L10n -->|L10nKeModule| FilamentPkg
  Etims -->|EtimsModule| FilamentPkg
  FilamentPkg --> AccPanel[Accounting panel]
  AccPanel --> ChromePlugin[FilamentChromePlugin]
  Company[Company tenant] -->|vanadi_company_module| ModuleAccess
  ModuleAccess -->|panel in launcher| AccPanel
  ModuleAccess -->|plugin nav/resources| AccPanel
```

## Mental model

- **`vanadiphp/filament`**: composition root — module registry, panel builder, **Panel Launcher**, **Filament Chrome**, and per-Company module install state.
- **Domain packages**: keep first-class `*Plugin` classes; optionally register a thin `VanadiModule` when this package is present.
- **Independent plugins**: no hard require of `vanadiphp/filament`; à la carte hosts get no per-tenant gating (everything on that panel is available).
- **Tenant = Company** (existing account tenancy). Module ACL is keyed by `company_id` + module id (`account`, `l10n-ke`, `etims`, …).

## 1. Package `vanadiphp/filament`

Path: [`vanadiphp/filament`](vanadiphp/filament) — Spatie package tools, Pint/Pest/CI, MIT, GitHub `vanadiphp/filament`.

**Composer (hard deps):** `filament/filament`, `coolsam/filament-panel-launcher`, **`coolsam/filament-chrome`**, illuminate + spatie. Domain modules not hard-required.

**Registry / panels**

- `VanadiModule`: `id()`, `panels()`, `pluginsFor(panelId)`, plus optional `label()` / `dependsOn(): array` for Apps UI and install order later.
- `ModuleRegistry` + boot: register Filament panels once; merge plugins; `->launcher(...)`; skip if host already defined same panel id.
- Config `vanadi-filament.php`: `enabled`, panel overrides, `company_model` (default `Vanadi\Account\Models\Company` when class exists), `modules.default_installed` (e.g. `['account']`), **`chrome`** defaults (see below).

**Panel Launcher:** package dependency; waffle shows Vanadi panels only when the **current Company** has the owning module installed (see §2).

**Filament Chrome (baked in)**

- Every Vanadi-owned panel built by this package registers `FilamentChromePlugin::make()` with defaults from config, e.g.:
  - `chrome.navigation_type` → `app` | `side` | `top` | `app_inverse` (default **`app`** for Odoo-like shell)
  - `chrome.theme` / `chrome.theme_switcher` (sensible default theme + optional switcher list)
  - `chrome.side_nav_mode`, `chrome.treeline`, primary/accent colors
- Per-panel overrides allowed on the panel DTO from `VanadiModule::panels()` (e.g. Accounting could force App nav while a future POS panel uses Side).
- Hosts that only use à la carte `*Plugin`s do **not** get chrome unless they add `coolsam/filament-chrome` themselves (chrome stays a dep of `vanadiphp/filament`, not of `account`).
- Demo: Accounting uses App navigation via this wiring; Admin may keep its own chrome setup or none — out of Vanadi’s concern.

## 2. Per-Company module access (Odoo Apps-like)

**Storage** (migration in `vanadiphp/filament`):

- Table `vanadi_company_module`: `company_id`, `module_id` (string), `state` (`installed` | `uninstalled`), timestamps; unique `(company_id, module_id)`.
- No hard FK to companies table if account isn’t present; when account exists, document that `company_id` matches `vanadi_companies.id`.

**API**

- `ModuleAccess::isInstalled(?Model $company, string $moduleId): bool`
  - No company / tenancy off → treat as installed (dev-friendly) **or** follow config `modules.require_tenant` (default: if Filament tenant is Company, require row; missing row = not installed except defaults applied on first resolve).
  - Concrete rule for this pass: **missing row = not installed**; on Company create (listener when account present) install modules listed in `modules.default_installed` (at least `account`). Demo seeder installs `account`, `l10n-ke`, `etims` on Nairobi and only `account` (+ optional l10n) on Mombasa so gating is visible.
- `ModuleAccess::install($company, $moduleId)` / `uninstall(...)` — respect `dependsOn()` later; this pass: simple install/uninstall without auto-cascade (document future).

**Gating**

1. **Panels owned by a module** (e.g. Accounting owned by `account`): launcher tile + `canAccessPanel` / panel auth middleware deny when module not installed for current tenant. Direct URL → 403 or redirect with notice.
2. **Plugins on a shared panel** (eTIMS / l10n-ke on Accounting): resources/pages from those plugins hide via a small concern or boot hook — e.g. `Vanadi\Filament\Support\GatesNavigation` / `shouldRegisterNavigation` using `ModuleAccess::isInstalled(Filament::getTenant(), $moduleId)`. Module adapters declare which Filament resource/page classes belong to them, **or** plugins set a static `$vanadiModuleId` only when a optional trait from filament is used — prefer **registry metadata** on `VanadiModule` (`navigationModuleId` implicit = `id()`) and a `Panel::configureUsing` / resource discovery filter inside filament package so `*Plugin` stays free of filament-package imports.
3. **À la carte** (no `vanadiphp/filament`): no `ModuleAccess` — plugins behave as today.

**UI (minimal Apps)**

- Filament page or resource on Accounting: list registered modules, Install / Uninstall for current Company (like Odoo Apps). Only registered when `vanadiphp/filament` + account tenancy active.

## 3. Module adapters (filament-optional)

Domain SP `packageBooted` registers module **only if** registry bound:

- `AccountModule` — owns `accounting` panel; plugins → `AccountPlugin`
- `L10nKeModule` / `EtimsModule` — no owned panels; plugins → respective plugins on `accounting`

`*Plugin` classes stay pure Filament plugins; domain packages must not require `vanadiphp/filament`.

## 4. Demo

- Path-require `vanadiphp/filament`; remove Vanadi plugins from Admin; remove ExtraDemo `accounting` stub.
- Seed: Nairobi → account + l10n-ke + etims installed; Mombasa → account only (or account + l10n) so switching tenants changes launcher/nav.
- Smoke: waffle Admin + Accounting; Accounting uses Filament Chrome App nav; eTIMS nav only when module installed; uninstall etims → submissions gone.

## 5. Docs / HANDOFF / tests

- Dual install paths + **Apps / per-company modules** + **Chrome navigation types** (config keys).
- Pest: registry merge; `ModuleAccess`; gates; Vanadi-built panels include FilamentChromePlugin with configured navigation type.
- Plugin unit tests remain without `vanadiphp/filament`.

## Out of scope this pass

- Full Odoo dependency resolver / auto-install of `dependsOn` chains (API stub only)
- Moving Company tenancy *into* `vanadiphp/filament`
- Vanadi default App panel replacing Admin
- Shipping chrome on host Admin / non-Vanadi panels
- Packagist tags / merging existing tenancy PRs (stack on feature branches as needed)
- User-level (non-company) module ACL
