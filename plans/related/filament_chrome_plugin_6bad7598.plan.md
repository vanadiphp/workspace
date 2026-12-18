---
name: Filament Chrome Plugin
overview: Build `coolsam/filament-chrome` for Filament v4+v5 — make Filament’s panel chrome yours via themes (near-full visual control) plus Shamar’s four navigation layouts (SIDE, TOP, APP, APP_INVERSE), starting with Default, Shamar, and Harbor presets.
todos:
  - id: scaffold
    content: Scaffold coolsam/filament-chrome under Projects/ with Spatie package-tools, Filament ^4|^5, Pest/Pint
    status: in_progress
  - id: menu-layout
    content: Implement NavigationType/SideNavMode enums + MenuLayout service with tests for APP/INVERSE/SIDE/TOP/offcanvas
    status: pending
  - id: side-top-chrome
    content: Ship SIDE treeline + exclusive accordion (SideNavMode) and TOP offcanvas/More on Filament chrome
    status: pending
  - id: app-inverse
    content: Implement APP and APP_INVERSE splits; apply SideNavMode + treeline to INVERSE secondary sidebar; active-root sync
    status: pending
  - id: theme-api
    content: Add ChromeTheme contract (full chrome hooks) + Default, Shamar, Harbor presets with packaged CSS
    status: pending
  - id: branding-colors
    content: Add primary/darkPrimary (and accent/darkAccent) fluent API; dark overrides only when set, else Filament default dark logic
    status: pending
  - id: v4-v5-ci
    content: Add dual Filament v4/v5 CI smoke coverage and README positioning (chrome-yours via themes)
    status: pending
isProject: false
---

# Filament Chrome Plugin

## Naming (locked)

**Composer / repo:** `coolsam/filament-chrome`  
**Namespace:** `Coolsam\FilamentChrome`  
**Tagline:** Make Filament’s chrome yours.

**Marketplace / Packagist description (canonical):**

> Filament Chrome lets you customize Filament’s panel chrome and make it yours — themes control nearly every visual detail of the shell (sidebar, topbar, brand, content, auth, fonts, surfaces, and more), while navigation modes add APP and APP_INVERSE alongside Filament’s side and top layouts.

**Short blurb (README hero / plugin card):**

> Customize Filament’s chrome. Themes own the look; navigation modes own the layout.

## Positioning

The plugin’s **primary role** is chrome ownership via themes — not a nav-only or colors-only addon. Navigation modes and branding colors are first-class features inside that chrome story.

| Filament stock | This plugin |
| --- | --- |
| Stock shell + `make:filament-theme` / Vite | Drop-in **ChromeTheme** presets + register your own theme that restyles almost all panel chrome |
| SIDE or TOP only | SIDE, TOP, **APP**, **APP_INVERSE** |
| Accordion groups (limited) | Exclusive accordion + static mode; treeline |
| `->colors()` single palette | Optional `primary` / `darkPrimary` (and accent) overrides; unset dark → Filament defaults |

Competitors (Stature, Citrus, Rail) ship a fixed look or a narrow shell tweak. Filament Chrome positions as **your chrome toolkit**: pick Default / Shamar / Harbor, or author a theme that makes the panel unmistakably yours — nav layout included.

## Source of truth (port, don’t couple)

Port concepts from Shamar, not runtime deps:

- Nav enum / split: `[packages/core/src/navigation.ts](shamar-projects/shamar/packages/core/src/navigation.ts)`, `[packages/adonis/src/shamar/menu.ts](shamar-projects/shamar/packages/adonis/src/shamar/menu.ts)`
- Views: `[nav.edge](shamar-projects/shamar/packages/adonis/resources/views/shamar/partials/nav.edge)`, `[topbar.edge](shamar-projects/shamar/packages/adonis/resources/views/shamar/partials/topbar.edge)`
- Accordion JS: `[shamar-ui.js](shamar-projects/shamar/packages/adonis/assets/shamar-ui.js)`
- Treeline CSS: stock `[input.css](shamar-projects/shamar/packages/adonis/assets/input.css)` + hydroflow `[savannabits.css](shamar-hydroflow/resources/css/savannabits.css)` (ported into the plugin as the **Shamar** theme stylesheet)
- Themes: `[theme.ts](shamar-projects/shamar/packages/core/src/theme.ts)` (Default, Harbor) + `[Savannabits.ts](shamar-hydroflow/app/panels/admin/themes/Savannabits.ts)` (visual source for **ShamarTheme** — renamed for the Filament package)

Scaffold like `[coolsam/flatpickr](https://github.com/coolsam726/flatpickr)`: Spatie package-tools, `filament/filament` `^4.0|^5.0`, Pest, Pint, Testbench. New repo under `[/home/smaosa/Projects/filament-chrome](/home/smaosa/Projects/filament-chrome)`.

## Public API (panel provider)

```php
use Coolsam\FilamentChrome\FilamentChromePlugin;
use Coolsam\FilamentChrome\Enums\NavigationType;
use Coolsam\FilamentChrome\Enums\SideNavMode;
use Coolsam\FilamentChrome\Themes\ShamarTheme;

$panel->plugin(
    FilamentChromePlugin::make()
        ->navigationType(NavigationType::App)       // Side | Top | App | AppInverse
        ->sideNavMode(SideNavMode::Accordion)       // Accordion | Static (SIDE + APP_INVERSE sidebar)
        ->theme(ShamarTheme::make())                // Default | Shamar | Harbor | custom
        ->primary('#F1511B')                        // brand primary (Filament handles dark unless overridden)
        ->darkPrimary('#C9A57B')                    // optional .dark override only
        ->accent('#286291')                         // optional
        ->darkAccent('#8FCBD6')                     // optional; omit → Filament default dark logic
);
```

### Branding colors (Shamar-style API, Filament dark fallbacks)

Filament’s `->colors()` normally drives one palette used in both modes. This plugin adds **optional independent dark overrides**, with Filament’s own dark-mode behavior as the default when dark values are omitted:

| Method | Role |
|--------|------|
| `primary($hex)` | Brand primary via Filament’s color path (light + Filament-default dark) |
| `darkPrimary($hex)` | **Only if set:** override primary under `.dark`. If omitted, **do not derive** — leave Filament’s default dark logic alone |
| `accent($hex)` / `darkAccent($hex)` | Same pattern for accent |
| Other dark colors (gray, etc.) | Same rule: unset → Filament default; set → dark-mode CSS override |

**Fallback rule:** undefined dark colors never use Shamar-style shade derivation or theme `darkPrimary` tokens. Theme presets may still ship their own light palettes; dark stays Filament-default unless the app calls `darkPrimary()` / `darkAccent()` / etc.

Implementation: when only `primary()` is set, register it via Filament’s color API (or equivalent CSS vars) so light + default dark both work as Filament expects. When `darkPrimary()` is also set, inject an additional `.dark`-scoped override for `--primary-*` (same for accent/gray). Explicit plugin dark overrides win; unset dark = Filament defaults.

- **APP:** L1 groups/items in sidebar; children of the active L1 in the top bar. Sidebar is a flat L1 list — `sideNavMode` does not apply.
- **APP_INVERSE:** L1 in top bar; children of active L1 in sidebar; hide desktop sidebar when active L1 has no children (`sidebarOffcanvas`). When secondary items themselves have children, `sideNavMode` controls accordion vs static (improvement over Shamar today, which always uses static uppercase subgroup headings in INVERSE).
- **SIDE / TOP:** Align with Filament’s native layouts, then layer treeline + accordion (SIDE) or top overflow “More” (TOP) where Filament falls short.
- Mobile: always drawer + exclusive accordion (Shamar parity).

### `SideNavMode` scope

Applies to **any desktop sidebar that renders a multi-level tree**:

| Mode | Desktop sidebar | `sideNavMode` |
|------|-----------------|---------------|
| SIDE | Full tree | Yes — accordion / static groups |
| APP_INVERSE | Active L1’s children (`menuSecondary`) | Yes — when secondary has nested children |
| APP | Flat L1 roots only | No |
| TOP | Hidden (offcanvas) | No |

Mobile drawer always accordion regardless.

### Navigation depth (Filament)

Filament v4/v5 support **3 sidebar levels** and maintainers have said they will not go further UI-wise ([PR #9737](https://github.com/filamentphp/filament/pull/9737)):

1. **Navigation group** (section / collapsible)
2. **Item** (can be a parent via `parentItem` / `childItems`)
3. **Child item** under that parent

Groups do not nest. Clusters add a **separate page sub-nav**, not a 4th sidebar level.

**Plugin stance (v1):** fully support Filament’s native 3 levels across SIDE / TOP / APP / APP_INVERSE (including treeline + accordion on sidebar trees). Do **not** invent a 4th sidebar level in v1 — that needs recursive Blade + a custom registration path past `NavigationManager`’s one-hop child attach. Document clusters / page sub-nav as the supported “deeper IA” pattern; revisit recursive depth only if demand appears.

## Architecture

```mermaid
flowchart TB
  subgraph panelConfig [Panel Config]
    Plugin[FilamentChromePlugin]
    NavType[NavigationType]
    Theme[ChromeTheme contract]
  end
  subgraph runtime [Runtime]
    MenuSplit[MenuLayout service]
    Hooks[Render hooks / Livewire overrides]
    Assets[CSS + Alpine/JS]
  end
  Plugin --> NavType
  Plugin --> Theme
  NavType --> MenuSplit
  MenuSplit --> Hooks
  Theme --> Assets
  Hooks --> Assets
```



**1. Config layer**

- `NavigationType` enum: `Side`, `Top`, `App`, `AppInverse` (+ string alias normalize like Shamar).
- `SideNavMode`: `Accordion` | `Static` — applies to SIDE and APP_INVERSE desktop sidebars (not APP flat roots / TOP).
- `FilamentChromePlugin` implements Filament `Plugin`; fluent setters; registers assets and view/Livewire overrides per panel.

**2. Menu layout service**

- Read Filament navigation tree (`NavigationManager` / built items).
- Produce `menuRoots`, `menuSecondary` (children of active root), `sidebarOffcanvas`.
- Drive which Blade/Livewire chrome is rendered.

**3. Chrome rendering (Filament-native first)**
Prefer Filament extension points over forking the whole layout:

- `sidebarLivewireComponent()` / topbar render hooks / view overrides for APP & APP_INVERSE splits.
- Custom sidebar Blade: treeline markup (`.fi-chrome-nav-tree`), accordion `<details>` or Alpine exclusive open for SIDE and APP_INVERSE secondary trees.
- Body/data attributes for offcanvas: hide desktop sidebar when TOP or empty INVERSE secondary.
- Alpine: exclusive accordion; optional top-nav “More” overflow.
- Depth: render Filament’s group → item → child (3 levels); no recursive 4th level in v1.

**4. Theme system (primary product surface)**

Themes are how apps make Filament’s chrome theirs. The `ChromeTheme` contract mirrors Shamar’s hook surface so a theme can restyle **almost all visual chrome**, not only nav active states:

```php
interface ChromeTheme {
    public function getId(): string;

    // Identity & assets
    public function getFontFamily(): ?string;
    /** @return list<string> */
    public function getGoogleFonts(): array;
    public function getStylesheet(): ?string;   // packaged CSS (no app Vite required)
    public function getExtraCss(): string;

    // Chrome class hooks (append onto Filament/shell classes)
    public function getSidebarClasses(): string;
    public function getTopbarClasses(): string;
    public function getBrandClasses(): string;
    public function getNavigationClasses(): string;
    public function getNavigationItemClasses(): string;
    public function getNavigationItemActiveClasses(): string;
    public function getNavigationGroupClasses(): string;
    public function getNavigationGroupActiveClasses(): string;
    public function getContentClasses(): string;
    public function getSidebarFootClasses(): string;
    public function getAuthClasses(): string;
    public function getAuthCardClasses(): string;

    // Optional slot replacements / tokens (width, radius, surfaces, etc.)
    // partial(slot), tokens() — evolve toward Shamar ThemeTokens parity
}
```

- Ship: `DefaultTheme` (stock Filament chrome + nav plumbing), `ShamarTheme` (port of today’s Savannabits look), `HarborTheme` (sample alternate full chrome).
- Apps register more: `->theme(MyTheme::make())` implementing `ChromeTheme` — the supported path to own sidebar, topbar, brand, content, auth, fonts, surfaces, and nav treatment.
- Themes ship **compiled CSS in the package** (Stature-style). Document optional merge with app `make:filament-theme` / Vite when teams already compile themes.
- Theme presets may define light brand colors; `->primary()` / `->accent()` override those. `->darkPrimary()` / `->darkAccent()` are optional `.dark` overrides only — if unset, Filament’s default dark color logic applies (no shade derivation).
- v1 goal: hooks + stylesheet cover the shell end-to-end; deepen Filament CSS-hook coverage as we hit gaps, without requiring apps to publish Filament views for ordinary theming.

**5. Filament v4 + v5**

- Single package `^4.0|^5.0` like flatpickr.
- Isolate version-sensitive view/class names behind thin adapters or Pest matrix (`orchestra/testbench` + both majors in CI).
- Prefer CSS hooks / render hooks that are stable across 4 and 5; pin and recheck sidebar class names on upgrade.

## Repo layout (initial)

```
Projects/filament-chrome/
  composer.json                 # coolsam/filament-chrome
  src/
    FilamentChromePlugin.php
    FilamentChromeServiceProvider.php
    Enums/NavigationType.php, SideNavMode.php
    Menu/MenuLayout.php
    Themes/ChromeTheme.php, DefaultTheme.php, ShamarTheme.php, HarborTheme.php
    Livewire/...                # sidebar/topbar overrides if needed
  resources/
    views/...
    css/chrome.css, shamar.css, harbor.css
    js/chrome-nav.js            # accordion + more overflow
  tests/                        # menu split, normalize, plugin registration
  README.md                     # positioning + screenshots later
```

## Implementation sequence

1. Scaffold package (Spatie tools, CI, Pint, Pest) under `/home/smaosa/Projects/filament-chrome`.
2. Plugin + enums + `MenuLayout` with unit tests (APP / INVERSE / SIDE / TOP / offcanvas).
3. SIDE parity: treeline + exclusive accordion on Filament sidebar; `SideNavMode`.
4. TOP parity: ensure full tree in top nav; offcanvas sidebar; More overflow if needed.
5. APP + APP_INVERSE: split rendering + Livewire nav sync when active root changes.
6. Theme contract + Default / Shamar / Harbor assets wired through the plugin.
7. Branding API: `primary` / `darkPrimary` / `accent` / `darkAccent` (and gray if exposed) — light setters + optional dark overrides; omitted dark → Filament default logic (no derivation); Pest for omit vs override.
8. Dual Filament 4/5 smoke tests; README led by “make Filament’s chrome yours” + theme authoring guide + nav/branding API examples.

## Out of scope (first release)

- Runtime end-user theme/nav picker UI
- Porting Wire SPA / Adonis Edge engine
- Publishing to Packagist / Filament plugin directory (prep README, ship when ready)
- Migrating shamar-hydroflow itself onto this PHP plugin

