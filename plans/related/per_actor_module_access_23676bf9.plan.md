---
name: "Per-actor module access"
overview: "Add an opt-in soft-access layer so globally enabled nwidart modules can be granted or revoked per User and per Team (Filament tenant), with a Filament admin UI — without changing nwidart’s boot-time activator."
todos:
  - id: "access-schema"
    content: "Add module_access_grants migration, models, and access.* config (default enabled=false)"
    status: pending
  - id: "access-manager"
    content: "Implement ModuleAccessManager (global ∩ user∪team grants, bypass gate)"
    status: pending
  - id: "access-hooks"
    content: "Wire CanAccessTrait + panel↔module helper; User canAccessPanel trait for launcher"
    status: pending
  - id: "access-ui"
    content: "Host Filament UI to manage user/team module grants"
    status: pending
  - id: "access-docs-tests"
    content: "docs/module-access.md, CHANGELOG, Pest for resolution matrix"
    status: pending
isProject: false
---

# Soft per-user / per-team module access

## Context (locked decisions)

- **Soft access only:** nwidart still boots modules via `modules_statuses.json` / Activator. Providers and routes can load; we **hide and authorize** per actor.
- **Actors:** both **User** and **Team** (Filament tenancy tenant model).
- **Internachi dual-driver** stays parked; this plan assumes current nwidart coupling.

nwidart’s own docs: status = “wired into the app”, **not** an ACL boundary. Do **not** implement per-user toggles via a custom Activator.

```mermaid
flowchart TD
  request[HTTP request]
  global[nwidart isEnabled global]
  access[ModuleAccessManager]
  userGrant[User grants]
  teamGrant[Team grants]
  ui[Launcher nav CanAccessTrait]

  request --> global
  global -->|disabled| denyGlobal[Unavailable everywhere]
  global -->|enabled| access
  access --> userGrant
  access --> teamGrant
  access -->|"allows?"| ui
```

## Resolution rules

Effective access to module `Crm` for the current request:

1. Module must be **globally** `isEnabled()` (existing nwidart status).
2. Feature `filament-modules.access.enabled` must be considered:
   - **`false` (default):** current behavior — all globally enabled modules are available (BC).
   - **`true`:** allowlist — actor needs at least one grant.
3. When feature on, **allowed if** any of:
   - User has an allow grant for that module, or
   - Current Filament tenant (Team) has an allow grant for that module
4. Optional bypass: configurable gate (e.g. `Gate::before` / `access.bypass_permission` like `manage-modules`) so super-admins always see everything.
5. Deny does **not** unload providers; it filters UI and fails authorization on entry points.

## Data model

New migration(s) published by the package:

- Table `module_access_grants` (name TBD):
  - `module_name` (string, indexed) — nwidart module name / studly as stored today
  - `grantee_type` / `grantee_id` — morph to User **or** Team (or any tenant model)
  - `unique(module_name, grantee_type, grantee_id)`
  - timestamps

Config additions in [`config/filament-modules.php`](config/filament-modules.php):

```php
'access' => [
    'enabled' => false, // opt-in
    'user_model' => null, // default config('auth.providers.users.model')
    'team_model' => null, // default filament()->getTenantModel() when set
    'bypass_permission' => null, // e.g. 'manage-module-access'
],
```

## Core API

Introduce a small service (names illustrative):

- `Coolsam\Modules\Access\ModuleAccessManager`
  - `allows(string $moduleName, ?Authenticatable $user = null, ?Model $team = null): bool`
  - `grant` / `revoke` / `syncForGrantee`
  - `modulesFor(Authenticatable $user, ?Model $team): Collection` — globally enabled ∩ grants

Wire into existing touchpoints:

| Touchpoint | Change |
|------------|--------|
| [`src/Traits/CanAccessTrait.php`](src/Traits/CanAccessTrait.php) | After global `isEnabled()`, also require `ModuleAccessManager::allows(...)` |
| [`src/ModulesPlugin.php`](src/ModulesPlugin.php) | Filter nav items / discovered panels-plugins visibility by access when building host nav (when not deferred to launcher) |
| [`src/Concerns/ModuleFilamentPlugin.php`](src/Concerns/ModuleFilamentPlugin.php) | Keep registering when globally enabled (soft); page-level access still via `CanAccessTrait` / policies |
| Panel launcher | Already uses `$user->canAccessPanel($panel)` ([`PanelResolver`](file:///home/smaosa/Projects/filament-panel-launcher/src/Support/PanelResolver.php)). Ship a **documented trait** (e.g. `ChecksModulePanelAccess`) that maps panel → module name and delegates to `ModuleAccessManager`, so waffle tiles hide correctly |
| Module panel auth | Document / optionally generate `canAccessPanel` on User or middleware that checks access for the panel’s owning module |

Panel → module mapping: derive from existing convention (panel id prefix / path first segment / provider module), centralized helper next to `findModuleNameForPath`.

## Admin UI (Filament)

Opt-in plugin page/resource on the **host** panel (only when `access.enabled`):

1. **Modules access** page (or Resource): list globally enabled modules; bulk grant/revoke.
2. **Relation managers / actions** patterns documented for host `UserResource` and `TeamResource`:
   - Checkbox list or repeater of modules
   - “Grant all enabled modules” action for onboarding

Authorization: only users with bypass permission (or a dedicated policy) manage grants.

No replacement of `php artisan module:enable|disable` — those remain **global install** controls; UI copy must say “Access” not “Install”.

## Non-goals (this feature)

- Custom nwidart Activator / per-tenant provider boot
- Disabling Composer autoload or migrations per user
- Internachi support (parked)
- Changing default `access.enabled` to true in 5.x

## Compatibility

- Default config off → zero behavior change for existing apps.
- When turned on, apps must seed grants (or use “grant all”) or users see empty launcher — document clearly in [`docs/`](docs/) (new `docs/module-access.md`) and CHANGELOG.
- Publish migration + config; Pest coverage for manager resolution (user-only, team-only, union, global-disabled, feature-off).

## Implementation sequence

1. Migration + models + `ModuleAccessManager` + config
2. Hook `CanAccessTrait` + panel↔module helper
3. User trait for `canAccessPanel` integration with launcher
4. Host Filament UI (page + documented relation-manager stubs)
5. Docs + Pest + demo toggles in `filament-modules-demo` (optional follow-up)
