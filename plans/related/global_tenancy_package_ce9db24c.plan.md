---
name: Global Tenancy package
overview: Ship a lean sibling package that applies the same Filament tenant model to every panel via Panel::configureUsing, with an exclude list—mirroring how panel-launcher auto-registers across panels.
todos:
  - id: scaffold-package
    content: Scaffold coolsam/filament-global-tenancy (composer, provider, config, GlobalTenancy helper)
    status: pending
  - id: configure-using
    content: Implement Panel::configureUsing apply + exclude + skip-if-hasTenancy
    status: pending
  - id: tests-docs
    content: Add PHPUnit coverage and package README
    status: pending
  - id: demo-wire
    content: Path-require in filament-modules-demo; enable Team tenancy globally; smoke Finance under tenant
    status: pending
  - id: modules-readme-note
    content: Document Global Tenancy pairing in filament-modules README module-access section
    status: pending
isProject: false
---

# Global Tenancy (lean sibling package)

## Decision

Build **`coolsam/filament-global-tenancy`** as a new lean sibling package (not baked into `filament-modules`, not folded into panel-launcher).

- Multi-panel tenancy wiring is useful **without** nwidart modules.
- Panel-launcher stays waffle/UX-only; modules stays module discovery + soft access.
- Same auto-wire pattern as [PanelLauncherServiceProvider](file:///home/smaosa/Projects/filament-panel-launcher/src/PanelLauncherServiceProvider.php): `Panel::configureUsing` + `exclude` panel IDs.

```mermaid
flowchart LR
  config[config global-tenancy]
  provider[ServiceProvider boot]
  configureUsing["Panel::configureUsing"]
  panels[All Filament panels]
  config --> provider --> configureUsing --> panels
  exclude[exclude panel ids] -.-> configureUsing
```

## Package shape

New repo/path: `/home/smaosa/Projects/filament-global-tenancy` (Packagist `coolsam/filament-global-tenancy`).

**Config** `config/filament-global-tenancy.php`:

- `enabled` (default `false` — opt-in)
- `model` — tenant model class (required when enabled), e.g. `App\Models\Team::class`
- `slug_attribute` — optional, e.g. `'slug'`
- `ownership_relationship` — optional third arg to Filament `->tenant()`
- `exclude` — list of panel IDs to skip
- `auto_register` — when true (default if enabled), run `Panel::configureUsing`

**Boot behavior** (when enabled + model set):

```php
Panel::configureUsing(function (Panel $panel): void {
    if (in_array($panel->getId(), $exclude, true)) {
        return;
    }
    if ($panel->hasTenancy()) {
        return; // per-panel tenant() wins
    }
    $panel->tenant($model, $slugAttribute, $ownershipRelationship);
});
```

**Fluent API** (optional, mirror launcher): `GlobalTenancy::configureUsing(fn (GlobalTenancy $t) => $t->model(Team::class)->exclude(['public']))` applied before/alongside config.

**Out of scope for v1:** tenant registration/profile/billing pages, resource `team_id` scoping, changing module-access membership semantics. Those stay app-level / future work.

## Integration points

1. **Demo** ([filament-modules-demo](file:///home/smaosa/Projects/filament-modules-demo)): path-require the package; set `enabled`, `model`, `slug_attribute`; remove redundant `->tenant(...)` from [AdminPanelProvider](file:///home/smaosa/Projects/filament-modules-demo/app/Providers/Filament/AdminPanelProvider.php) (or leave it — `hasTenancy()` skip makes either fine). Verify Finance/CRM URLs become `/{path}/{tenant}` and team grants work under current-tenant access rules.

2. **filament-modules README**: short note under Module access / Teams — pair with Global Tenancy so every module panel carries the same tenant; link to the new package. Do not hard-depend on it from `coolsam/modules` in v1.

3. **Tests**: PHPUnit like panel-launcher — assert excluded panels stay without tenancy; included panels get the configured model/slug; already-tenant panels are untouched.

## Docs surface

README for the new package: one-page install, config table, exclude example, note that User must still implement Filament `HasTenants` (package only calls `->tenant()`, it does not invent membership).