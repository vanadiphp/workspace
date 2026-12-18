---
name: "Per-panel launcher API"
overview: "Add a Filament Panel macro `->launcher()` so each panel owns its launcher icon, accent, label, sort, and visibility. A WeakMap-backed registry stores per-panel options; PanelResolver prefers those over the global id-keyed config maps."
todos:
  - id: "options-registry"
    content: "Add PanelLauncherOptions + WeakMap PanelLauncherRegistry"
    status: completed
  - id: "panel-macro"
    content: "PanelMixin + Panel::mixin; ship PHPStan stub, extension.neon, and ide/_ide_helper file"
    status: completed
  - id: "resolver-priority"
    content: "Prefer registry icon/accent/label/sort/hidden over global maps"
    status: completed
  - id: "docs-demo"
    content: "Update README and demo panel providers with ->launcher()"
    status: completed
  - id: "publish"
    content: "Commit and push filament-panel-launcher"
    status: completed
isProject: false
---

# Per-panel `->launcher()` API

## Goal

Let each panel declare its own launcher metadata next to `->id()` / `->brandName()`, instead of central maps keyed by panel id:

```php
return $panel
    ->id('hr')
    ->path('hr')
    ->brandName('HR')
    ->launcher(fn (PanelLauncherOptions $launcher) => $launcher
        ->icon(Heroicon::OutlinedUsers)          // or SVG path / Htmlable
        ->accent(Color::Rose)                    // optional; else primary / palette
        ->label('Human Resources')               // optional; else brandName
        ->sort(20)                               // lower first; unset = after sorted peers
        ->hidden(false)                          // hide from the waffle grid
    );
```

Also accept a prebuilt object: `->launcher(PanelLauncherOptions::make()->icon(...)->sort(20))`.

## Why a macro (not a plugin method)

- [`Filament\Panel`](Projects/filament-chrome-demo/vendor/filament/filament/src/Panel.php) extends `Component` and uses Filament’s `Macroable` — same extension point Filament itself uses.
- Metadata must live on the **panel being listed**, not only on the panel that mounts the waffle. A plugin fluent API on `PanelLauncherPlugin` only configures the *host* panel’s plugin instance; it cannot express “HR’s icon” while configuring Admin.
- Calling `->launcher()` in each `*PanelProvider` co-locates identity with the panel that owns it (and with modules’ generated providers later).

## Architecture

```mermaid
flowchart TD
  provider["PanelProvider panel()"] -->|"->launcher(Options|Closure)"| macro["Panel::macro launcher"]
  macro --> registry["PanelLauncherRegistry WeakMap"]
  waffle["Launcher Livewire"] --> resolver["PanelResolver"]
  resolver --> registry
  resolver --> globalCfg["config / PanelLauncher maps"]
  resolver --> defaults["brandLogo / DefaultAppIcon / accents"]
```

### 1. `PanelLauncherOptions` (new)

Path: [`src/PanelLauncherOptions.php`](Projects/filament-panel-launcher/src/PanelLauncherOptions.php)

Fluent, evaluate-closures capable (reuse `EvaluatesClosures`):

| Method | Stores | Notes |
|--------|--------|--------|
| `icon(mixed \| Closure)` | Heroicon / path / URL / Htmlable | Same classification as today’s `IconResolver` |
| `accent(mixed \| Closure)` | Color array / hex / named Color | Feeds `AccentPalette::normalize` |
| `label(string \| Closure \| null)` | Grid label override | Else `brandName` / headline id |
| `sort(int \| Closure \| null)` | Ascending order | `null` = unsorted bucket after explicit sorts |
| `hidden(bool \| Closure)` | Exclude from grid | Replaces needing that id in global `exclude` |

`PanelLauncherOptions::make(): static` for the object form.

### 2. `PanelLauncherRegistry` (new)

Path: [`src/Support/PanelLauncherRegistry.php`](Projects/filament-panel-launcher/src/Support/PanelLauncherRegistry.php)

- `WeakMap` (or `SplObjectStorage`) from `Panel` instance → `PanelLauncherOptions`
- `register(Panel $panel, PanelLauncherOptions $options): void`
- `get(Panel $panel): ?PanelLauncherOptions`
- Bound as singleton in [`PanelLauncherServiceProvider`](Projects/filament-panel-launcher/src/PanelLauncherServiceProvider.php)

Instance keys avoid “`->launcher()` before `->id()`” bugs that an id-keyed map would hit.

### 3. Runtime registration via Laravel `Mixin` (not a bare anonymous macro)

Use Filament’s Macroable + Laravel’s mixin API so the method is a named, typed unit IDE tools can see:

[`src/Mixins/PanelMixin.php`](Projects/filament-panel-launcher/src/Mixins/PanelMixin.php):

```php
/** @mixin Panel */
class PanelMixin
{
    /**
     * @return Closure(Closure(PanelLauncherOptions): mixed|PanelLauncherOptions): Panel
     *
     * @return-closure-this Panel
     */
    public function launcher(): Closure
    {
        return function (Closure|PanelLauncherOptions $configure): Panel {
            $options = $configure instanceof PanelLauncherOptions
                ? $configure
                : tap(PanelLauncherOptions::make(), $configure);

            app(PanelLauncherRegistry::class)->register($this, $options);

            return $this;
        };
    }
}
```

In `packageBooted()`: `Panel::mixin(new PanelMixin);` (idempotent guard).

### 3b. IDE / static analysis visibility (locked)

Anonymous `Panel::macro()` alone is invisible to PhpStorm/PHPStan until something declares the method. Ship **three** complementary surfaces (no extra required composer deps for consumers):

**1. PHPStan stub (primary for Larastan/CI)**

- File: [`stubs/FilamentPanel.stub`](Projects/filament-panel-launcher/stubs/FilamentPanel.stub)

```php
<?php

namespace Filament;

use Closure;
use Coolsam\PanelLauncher\PanelLauncherOptions;

/**
 * @method $this launcher(Closure(PanelLauncherOptions): mixed|PanelLauncherOptions $configure)
 */
class Panel {}
```

- File: [`extension.neon`](Projects/filament-panel-launcher/extension.neon)

```neon
parameters:
    stubFiles:
        - stubs/FilamentPanel.stub
```

- [`composer.json` extra](Projects/filament-panel-launcher/composer.json):

```json
"extra": {
  "phpstan": {
    "includes": ["extension.neon"]
  }
}
```

Auto-picked up when the app uses `phpstan/extension-installer` (common with Larastan). Otherwise README: `includes: [vendor/coolsam/filament-panel-launcher/extension.neon]`.

**2. Non-autoloaded `.php` IDE helper (primary for editors: PhpStorm + VS Code)**

- File: [`ide/_ide_helper_panel_launcher.php`](Projects/filament-panel-launcher/ide/_ide_helper_panel_launcher.php) — **not** in Composer `autoload` (avoids duplicate `Filament\Panel` at runtime)
- Same `@method $this launcher(...)` PHPDoc on an empty `Filament\Panel` class in that file
- **Why `.php` not only `.stub`:** VS Code **Intelephense** (and Devsense PHP Tools) index PHP files under `vendor/` and **merge** `@method` PHPDoc onto `Filament\Panel`. They do **not** load PHPStan `*.stub` / `extension.neon`.
- PhpStorm does the same for ide-helper-style files under the package
- If a workspace excludes `vendor/**/ide/**`, README: add to Intelephense:

```json
"intelephense.environment.includePaths": [
  "vendor/coolsam/filament-panel-launcher/ide"
]
```

**3. barryvdh/laravel-ide-helper (optional, app-side)**

- Typed mixin closure return types mean `php artisan ide-helper:generate` can append macro PHPDocs when the helper is installed in the **app** (helps both PhpStorm and VS Code)
- Document only; do not require ide-helper in the package

Do **not** PSR-4-autoload a second `Filament\Panel` class — that would conflict with Filament at runtime.

| Tool | Sees `->launcher()` via |
|------|-------------------------|
| VS Code + Intelephense | `ide/_ide_helper_panel_launcher.php` (`@method` merge) |
| VS Code + Devsense | same ide helper file |
| PhpStorm | same ide helper file (+ optional ide-helper generate) |
| PHPStan / Larastan | `stubs/FilamentPanel.stub` via `extension.neon` |

### 4. Resolution order (update resolvers)

In [`IconResolver`](Projects/filament-panel-launcher/src/Support/IconResolver.php) / [`AccentPalette`](Projects/filament-panel-launcher/src/Support/AccentPalette.php) / [`PanelResolver`](Projects/filament-panel-launcher/src/Support/PanelResolver.php):

**Icon**

1. Registry options `icon` for this panel instance  
2. Global `icons[panelId]` (config / `PanelLauncher::configureUsing`)  
3. `brandLogo` string → Image / Htmlable → Html  
4. Default multi-color SVG  

**Accent**

1. Registry `accent`  
2. Global `accents[panelId]`  
3. Panel `primary` color  
4. Hashed palette  

**Label**

1. Registry `label`  
2. Global `labels[panelId]`  
3. `brandName` / headline id  

**Visibility**

1. Registry `hidden` → drop  
2. Global `exclude` list  

**Sort**

1. Panels with registry `sort` (int) ascending  
2. Then panels listed in global `sort` id list (existing behavior)  
3. Then remaining panels in Filament registry order  

Panel-owned values **win** over global maps so providers stay the source of truth; global maps remain as bulk/ops overrides for panels that never call `->launcher()`.

### 5. Config / plugin API

- Keep [`config/filament-panel-launcher.php`](Projects/filament-panel-launcher/config/filament-panel-launcher.php) maps and `PanelLauncherPlugin::icons()` etc. as secondary overrides.
- README: lead with `->launcher()` in panel providers; document global maps as optional app-wide overrides.
- Demo: set `->launcher(...)` on Admin and App in [`filament-chrome-demo`](Projects/filament-chrome-demo) so each panel owns a distinct icon/sort.

### 6. Modules follow-up (small)

In [`filament-modules`](Projects/filament-modules) panel generator (`ModulePanelProviderClassGenerator`), emit a stub:

```php
->launcher(fn (PanelLauncherOptions $launcher) => $launcher
    ->sort(0) // or leave commented with import when package present
)
```

Only if `class_exists(PanelLauncherOptions::class)` in the generator template comment/docs — avoid a hard composer require. Prefer documenting in modules README rather than forcing a generator dependency in this pass unless the generator already soft-detects optional packages.

## Files to touch

| File | Change |
|------|--------|
| `src/PanelLauncherOptions.php` | New fluent options |
| `src/Support/PanelLauncherRegistry.php` | New WeakMap registry |
| `src/Mixins/PanelMixin.php` | Mixin with typed `launcher()` Closure |
| `src/PanelLauncherServiceProvider.php` | Singleton + `Panel::mixin(new PanelMixin)` |
| `stubs/FilamentPanel.stub` + `extension.neon` | PHPStan `@method launcher` |
| `ide/_ide_helper_panel_launcher.php` | Non-autoloaded PhpStorm `@method` helper |
| `composer.json` | `extra.phpstan.includes` |
| `src/Support/PanelResolver.php` | Read registry for label/sort/hidden |
| `src/Support/IconResolver.php` | Prefer registry icon |
| `src/Support/AccentPalette.php` | Prefer registry accent (or pass accent into resolve from resolver) |
| `README.md` | Document `->launcher()` + IDE/PHPStan setup |
| Demo `AdminPanelProvider` / `AppPanelProvider` | Example usage |
| Optional: modules README / generator | Soft mention |

## Out of scope

- Removing global config maps (keep as fallback)
- Changing waffle placement / mobile behavior
- Requiring `coolsam/filament-panel-launcher` from modules composer `require`

## Implementation order

1. `PanelLauncherOptions` + `PanelLauncherRegistry` + `PanelMixin` / `Panel::mixin`  
2. IDE surfaces: `stubs/FilamentPanel.stub`, `extension.neon`, `ide/_ide_helper_panel_launcher.php`, composer `extra.phpstan`  
3. Wire resolvers to prefer registry  
4. README (API + IDE) + demo `->launcher()` on both panels  
5. Commit/push package; tiny modules doc note if quick  
