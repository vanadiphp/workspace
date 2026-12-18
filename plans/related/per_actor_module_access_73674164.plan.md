---
name: "Per-actor module access"
overview: "Opt-in soft ACL so globally enabled nwidart modules can be granted/revoked per User and per Team (Filament tenant), with host Filament UI — without changing nwidart’s boot-time activator."
todos:
  - id: "access-schema"
    content: "Add module_access_grants migration, models, and access.* config (default enabled=false)"
    status: completed
  - id: "access-manager"
    content: "Implement ModuleAccessManager (global ∩ user∪team grants, bypass gate)"
    status: pending
  - id: "access-hooks"
    content: "Wire CanAccessTrait + panel↔module helper; ChecksModulePanelAccess for launcher"
    status: completed
  - id: "access-ui"
    content: "Host Module access Page — adaptive: team-first when tenant model set, else bulk By module→users"
    status: completed
  - id: "access-ui-mockup"
    content: "Interactive canvas mockup — adaptive with/without teams toggle"
    status: completed
  - id: "access-docs-tests"
    content: "docs/module-access.md, CHANGELOG, Pest for resolution matrix"
    status: completed
isProject: false
---

# Soft per-user / per-team module access

Source of truth already drafted: [`.cursor/plans/per_actor_module_access.plan.md`](.cursor/plans/per_actor_module_access.plan.md). All five todos are still **pending**; no access code exists yet beyond today’s global `CanAccessTrait` + nwidart `isEnabled()`.

**Branch:** create `feat/module-access` from current `5.x` (not from `fix/funding-sponsor-username` / docs branches).

## Locked decisions

- Soft access only — providers/routes still boot globally; we hide + authorize per actor.
- Actors: **User** and, when available, **Filament’s tenant** (whatever model the app uses — `Team`, `Organization`, etc., via morph).
- **Teams = Filament tenancy.** We do not invent a teams system, Jetstream teams, or a hard-coded `Team` class.
- Default `access.enabled = false` (BC).
- No custom Activator; Internachi remains parked.

### How we know “which teams”

1. **Detect:** `config('filament-modules.access.team_model')` if set, else `filament()->getTenantModel()`. If neither resolves → **users-only** mode.
2. **List for UI:** query that tenant model.
3. **Current team at request time:** `Filament::getTenant()` only.
4. **Config override** `team_model` must still be the Filament tenancy model. v1 does not support granting to a standalone Team model without Filament tenancy (no current tenant to evaluate).

## Resolution

```mermaid
flowchart TD
  request[HTTP_request]
  global[nwidart_isEnabled]
  access[ModuleAccessManager]
  userGrant[User_grants]
  teamGrant[Team_grants]
  ui[CanAccessTrait_launcher_nav]

  request --> global
  global -->|disabled| denyGlobal[Unavailable]
  global -->|enabled| access
  access --> userGrant
  access --> teamGrant
  access -->|allows| ui
```

When `access.enabled` is true: allow if **user grant OR current-tenant grant** (or bypass permission). Deny does not unload modules.

## Concrete implementation choices

| Area | Choice |
|------|--------|
| Storage | Publishable migration `module_access_grants` (`module_name`, morph `grantee`, unique triple) |
| Service | `Coolsam\Modules\Access\ModuleAccessManager` — `allows`, `grant`/`revoke`/`syncForGrantee`, `modulesFor` |
| Hooks | Extend [`src/Traits/CanAccessTrait.php`](src/Traits/CanAccessTrait.php); filter classic nav in [`src/ModulesPlugin.php`](src/ModulesPlugin.php); keep plugin auto-register on global enable |
| Launcher | Ship `ChecksModulePanelAccess` trait for User `canAccessPanel`; panel→module helper beside `findModuleNameForPath` in [`src/Modules.php`](src/Modules.php) |
| Admin UI | Host **Page** adaptive on tenant model: team-first **or** bulk By module→users; document Team/User resource stubs as applicable |
| Docs/tests | `docs/module-access.md`, CHANGELOG, Pest matrix (feature off, global off, user-only, team-only, union, bypass) |

## Admin UI (planned + mocked) — adaptive (teams optional)

Interactive mockup: canvas `module-access-ui-mockup` (toggle “tenancy configured”).

**Teams are optional.** Resolve `access.team_model` or Filament `getTenantModel()`; never require tenancy to use access.

| App shape | Primary scale path | Page tabs | `allows()` |
|-----------|--------------------|-----------|------------|
| Tenant model set | Grant modules to **teams**; members inherit in that tenant | **By module → teams**, By team, User exceptions | user grant **OR** current tenant grant **OR** bypass |
| No tenant model | Bulk grant modules to **users** | **By module → users** (filter, Grant filtered, Grant all users), By user | user grant **OR** bypass only |

**With teams:** same team-first UX as before; user grants stay exceptions.

**Without teams:** do **not** leave only one-user-at-a-time. Primary is By module → searchable users + Grant filtered / Grant all users → `syncUsersForModule`. By user is secondary.

Manager helpers: `syncTeamsForModule` / `syncUsersForModule` (in addition to `syncForGrantee`).

Document **TeamResource** relation-manager stub only when teams exist; UserResource stub for exceptions / users-only apps.

Copy rules: always say **Access**, never Install/Enable.

### Where the UI is registered (not module auto-discovery)

Module plugins auto-registered from `Modules/*/Filament/*Plugin.php` are **unrelated**. The access UI is **package-owned** and registered by [`ModulesPlugin`](src/ModulesPlugin.php) on the **host** panel that already mounts `ModulesPlugin::make()` (typically Admin).

In `ModulesPlugin::register()` when `access.enabled`:

```php
$panel->pages([
    \Coolsam\Modules\Filament\Pages\ManageModuleAccess::class,
]);
```

- **Do not** ship this as a discoverable module plugin (would appear on every panel / fight auto-register).
- Docs: keep `ModulesPlugin` on the host panel only. Optional allowlist `access.panel_ids` (e.g. `['admin']`) if an app mounts `ModulesPlugin` on more than one panel — skip registration when current panel id is not listed.
- Relation-manager stubs stay documented copy-paste for app `UserResource` / `TeamResource`; not auto-registered onto app resources.

### How you open it

- Host nav item **Module access** (group/sort/icon from config), slug e.g. `module-access` → `/admin/module-access`.
- Nav `->visible(fn => ManageModuleAccess::canAccess())` so unauthorized users never see the link.
- Not shown in the waffle launcher (launcher lists module panels; this is host admin).

### Who can access / mutate

Split abilities in config:

```php
'access' => [
    'enabled' => false,
    'user_model' => null,
    'team_model' => null,
    'panel_ids' => null, // null = any panel that has ModulesPlugin; or ['admin']
    'bypass_permission' => null, // end-users: skip module allowlist (see all enabled modules)
    'manage_permission' => 'manage-module-access', // who may open the page + grant/revoke
],
```

- **Page + actions:** `ManageModuleAccess::canAccess()` / authorize mutations via `Gate::check(manage_permission)`. Apps define that ability (Gate, policy, or Spatie permission). If the gate is missing, deny (safe default).
- **Bypass:** separate — only affects `ModuleAccessManager::allows()` for using modules, not for managing grants (unless the same user has both abilities).
- No replacement of `module:enable|disable`.

Demo app wiring stays a **follow-up** after package + tests land.

## Sequence

1. Schema + model + config + `ModuleAccessManager`
2. `CanAccessTrait` + panel↔module helper + nav filter
3. `ChecksModulePanelAccess` for launcher
4. Host access Page + docs stubs for relation managers
5. Pest + `docs/module-access.md` + CHANGELOG