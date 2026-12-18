---
name: Per-actor module access
overview: Opt-in soft ACL so globally enabled nwidart modules can be granted/revoked per User and per Team (Filament tenant), with host Filament UI — without changing nwidart’s boot-time activator.
todos:
  - id: access-schema
    content: Add module_access_grants migration, models, and access.* config (default enabled=false)
    status: completed
  - id: access-manager
    content: Implement ModuleAccessManager (global ∩ user∪team grants, bypass gate)
    status: pending
  - id: access-hooks
    content: Wire CanAccessTrait + panel↔module helper; ChecksModulePanelAccess for launcher
    status: completed
  - id: access-ui
    content: Host Filament Page to manage user/team module grants (+ documented relation-manager patterns)
    status: completed
  - id: access-docs-tests
    content: docs/module-access.md, CHANGELOG, Pest for resolution matrix
    status: completed
isProject: false
---

# Soft per-user / per-team module access

Source of truth already drafted: [`.cursor/plans/per_actor_module_access.plan.md`](.cursor/plans/per_actor_module_access.plan.md). All five todos are still **pending**; no access code exists yet beyond today’s global `CanAccessTrait` + nwidart `isEnabled()`.

**Branch:** create `feat/module-access` from current `5.x` (not from `fix/funding-sponsor-username` / docs branches).

## Locked decisions

- Soft access only — providers/routes still boot globally; we hide + authorize per actor.
- Actors: **User** and **Team** (Filament tenant model via morph).
- Default `access.enabled = false` (BC).
- No custom Activator; Internachi remains parked.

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
| Admin UI | Host **Page** (not Resource) registered only when `access.enabled`; document relation-manager / checkbox patterns for app `UserResource` / `TeamResource` |
| Docs/tests | `docs/module-access.md`, CHANGELOG, Pest matrix (feature off, global off, user-only, team-only, union, bypass) |

Config block under [`config/filament-modules.php`](config/filament-modules.php):

```php
'access' => [
    'enabled' => false,
    'user_model' => null,
    'team_model' => null,
    'bypass_permission' => null,
],
```

Demo app wiring stays a **follow-up** after package + tests land.

## Sequence

1. Schema + model + config + `ModuleAccessManager`
2. `CanAccessTrait` + panel↔module helper + nav filter
3. `ChecksModulePanelAccess` for launcher
4. Host access Page + docs stubs for relation managers
5. Pest + `docs/module-access.md` + CHANGELOG