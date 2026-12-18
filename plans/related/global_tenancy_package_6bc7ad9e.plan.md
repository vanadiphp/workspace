---
name: "Global Tenancy package"
overview: "Ship a lean sibling package that applies the same Filament tenant model to every panel via Panel::configureUsing, with an exclude list—mirroring how panel-launcher auto-registers across panels."
todos:
  - id: "scaffold-package"
    content: "Scaffold coolsam/filament-global-tenancy (composer, provider, config, GlobalTenancy helper)"
    status: pending
  - id: "configure-using"
    content: "Implement Panel::configureUsing apply + PanelProvider-class exclude + skip-if-hasTenancy"
    status: pending
  - id: "tests-docs"
    content: "Add PHPUnit coverage and package README"
    status: pending
  - id: "demo-wire"
    content: "Path-require in filament-modules-demo; enable Team tenancy globally; smoke Finance under tenant"
    status: pending
  - id: "modules-readme-note"
    content: "Document Global Tenancy pairing in filament-modules README module-access section"
    status: pending
isProject: false
---

# Global Tenancy (lean sibling package)

## Decision

Build **`coolsam/filament-global-tenancy`** as a new lean sibling package (not baked into `filament-modules`, not folded into panel-launcher).

- Multi-panel tenancy wiring is useful **without** nwidart modules.
- Panel-launcher stays waffle/UX-only; modules stays module discovery + soft access.
- Same auto-wire pattern as [PanelLauncherServiceProvider](file:///home/smaosa/Projects/filament-panel-launcher/src/PanelLauncherServiceProvider.php): `Panel::configureUsing` + exclude list.
- **Exclude by `PanelProvider` class**, not bare panel ID strings — IDs are brittle; provider classes are what apps already type and import.

```mermaid
flowchart LR
  config[config global-tenancy]
  provider[ServiceProvider boot]
  resolve[Resolve provider classes to panel ids]
  configureUsing["Panel::configureUsing"]
  panels[All Filament panels]
  config --> provider --> resolve --> configureUsing --> panels
  exclude[exclude PanelProvider classes] -.-> resolve
```

## Package shape

New repo/path: `/home/smaosa/Projects/filament-global-tenancy` (Packagist `coolsam/filament-global-tenancy`).

**Config** `config/filament-global-tenancy.php`:

- `enabled` (default `false` — opt-in)
- `model` — tenant model class (required when enabled), e.g. `App\Models\Team::class`
- `slug_attribute` — optional, e.g. `'slug'`
- `ownership_relationship` — optional third arg to Filament `->tenant()`
- `exclude` — list of `class-string<PanelProvider>` to skip, e.g. `[FinancePanelProvider::class]`
- `auto_register` — when true (default if enabled), run `Panel::configureUsing`

**Exclude resolution**

At boot, map each exclude entry to a panel ID (cached):

```php
/** @param  class-string<PanelProvider>  $providerClass */
$panelId = app($providerClass)->panel(Panel::make())->getId();
```

Invalid entries (not a `PanelProvider` subclass) fail fast in local/testing or are ignored with a clear log — prefer fail-fast in the package tests and README.

**Boot behavior** (when enabled + model set):

```php
$excludedIds = $this->resolveExcludedPanelIds($exclude); // from PanelProvider classes

Panel::configureUsing(function (Panel $panel) use ($excludedIds, ...): void {
    if (in_array($panel->getId(), $excludedIds, true)) {
        return;
    }
    if ($panel->hasTenancy()) {
        return; // per-panel tenant() wins
    }
    $panel->tenant($model, $slugAttribute, $ownershipRelationship);
});
```

**Fluent API** (optional, mirror launcher):

```php
GlobalTenancy::configureUsing(fn (GlobalTenancy $t) => $t
    ->model(Team::class)
    ->exclude([
        \Modules\Learning\Providers\Filament\LearningPanelProvider::class,
    ]));
```

Public API accepts **PanelProvider class-strings only** for exclude (no panel-id strings).

**Out of scope for v1:** tenant registration/profile/billing pages, resource `team_id` scoping, changing module-access membership semantics. Those stay app-level / future work.

## Integration points

1. **Demo** ([filament-modules-demo](file:///home/smaosa/Projects/filament-modules-demo)): path-require the package; set `enabled`, `model`, `slug_attribute`; remove redundant `->tenant(...)` from [AdminPanelProvider](file:///home/smaosa/Projects/filament-modules-demo/app/Providers/Filament/AdminPanelProvider.php) (or leave it — `hasTenancy()` skip makes either fine). Verify Finance/CRM URLs become `/{path}/{tenant}` and team grants work under current-tenant access rules.

2. **filament-modules README**: short note under Module access / Teams — pair with Global Tenancy so every module panel carries the same tenant; link to the new package. Do not hard-depend on it from `coolsam/modules` in v1.

3. **Tests**: PHPUnit like panel-launcher — exclude via a real test `PanelProvider` class leaves that panel without tenancy; included panels get the configured model/slug; already-tenant panels are untouched; non-provider exclude entries are rejected.

## Developer workflow (install → configure → use)

What this package does **for** the developer: calls `->tenant(...)` on every Filament panel automatically. What it does **not** do: create the Team model, migrations, or `HasTenants` on User — those remain normal Filament tenancy prerequisites (same as configuring one panel by hand).

### 1. Install

```bash
composer require coolsam/filament-global-tenancy
php artisan vendor:publish --tag=filament-global-tenancy-config
```

### 2. App prerequisites (once per app — Filament tenancy basics)

- Tenant model (e.g. `App\Models\Team`) implementing `HasName`
- User implements `HasTenants` (+ optional `HasDefaultTenant`)
- Teams / membership tables and seed data

No per-module `PanelProvider` edits for tenancy.

### 3. Configure (one place)

`config/filament-global-tenancy.php`:

```php
use App\Models\Team;
use Modules\Learning\Providers\Filament\LearningPanelProvider;

return [
    'enabled' => true,
    'model' => Team::class,
    'slug_attribute' => 'slug',
    'ownership_relationship' => null,
    'exclude' => [
        // Optional: panels that stay non-tenant
        LearningPanelProvider::class,
    ],
];
```

Or in a service provider:

```php
use Coolsam\GlobalTenancy\GlobalTenancy;
use App\Models\Team;

GlobalTenancy::configureUsing(fn (GlobalTenancy $tenancy) => $tenancy
    ->model(Team::class)
    ->slugAttribute('slug')
    ->exclude([LearningPanelProvider::class]));
```

### 4. Usage (day-to-day)

- New module panels from `coolsam/modules` generators get tenancy **automatically** — no `->tenant()` in each provider.
- URLs are tenant-scoped: `/admin/acme-corp`, `/finance/initech`, `/crm/acme-corp`.
- Switch tenants via Filament’s tenant menu on any included panel; launcher `getUrl()` resolves a tenant (default or current).
- Soft module access (`coolsam/modules`) then sees `Filament::getTenant()` on module panels the same way it does on Admin.
- To opt a panel out later: add its `*PanelProvider::class` to `exclude` (or call `->tenant(...)` yourself first — existing tenancy is left alone).

### 5. Mental model

```text
Install package
    → publish config, enable + set Team model
    → (once) User/Team Filament contracts + DB
    → all panels tenanted except exclude[]
    → ship more modules without touching tenancy again
```

## Docs surface

README for the new package: lead with the workflow above; config table; exclude-by-`PanelProvider::class` example; note that User must still implement Filament `HasTenants` (package only calls `->tenant()`, it does not invent membership).