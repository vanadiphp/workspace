---
name: "Panel Launcher Package"
overview: "Create a global `coolsam/filament-panel-launcher` package that ties Filament panels together with an Odoo-style full-screen waffle grid. Visual mockups (desktop + mobile) are approved before any package code. Depends only on Filament — never on filament-chrome."
todos:
  - id: "mockups"
    content: "Produce and approve 4 UI mockups: desktop closed/open, mobile closed/open (Odoo-style waffle + grid)"
    status: completed
  - id: "scaffold-package"
    content: "Scaffold package with Coolsam\\PanelLauncher namespaces, panel-launcher view/lang keys, filament-only deps"
    status: completed
  - id: "discovery-dto"
    content: "Implement PanelLauncher discovery: Filament::getPanels, canAccessPanel, icons/labels/sort/exclude"
    status: completed
  - id: "iconography"
    content: "Implement IconKind, IconResolver, AccentPalette — Heroicon tint / Image / Html with hashed defaults"
    status: completed
  - id: "livewire-ui"
    content: "Build waffle + full-screen grid Livewire/Blade UI (desktop + mobile) on TOPBAR_LOGO_BEFORE"
    status: completed
  - id: "mobile-ux"
    content: "Implement mobile overlay: 100dvh, 3-col grid, safe-areas, scroll lock, close/X, topbar waffle placement"
    status: completed
  - id: "assets-i18n"
    content: "Register CSS assets, lang strings, README with theme @source and API"
    status: completed
  - id: "demo-second-panel"
    content: "Path-require in a multi-panel demo host, add second panel, verify waffle on all panels without chrome"
    status: completed
  - id: "modules-followup"
    content: "Follow-up: modules plugin config to replace Modules nav group with launcher"
    status: completed
isProject: false
---

# Odoo-style Filament Panel Launcher

## Goal

Ship a **global** package that ties multiple Filament panels together: a **waffle on every panel topbar** opens a **full-screen app grid** of all panels the user can access. Choosing a tile navigates to that panel’s home URL. Once inside, **that panel’s normal Filament nav** is the secondary navigation.

```mermaid
flowchart LR
  waffle[Waffle in topbar] --> overlay[Full-screen panel grid]
  overlay --> panelA[Panel A URL]
  overlay --> panelB[Panel B URL]
  panelA --> navA[Panel A Filament nav]
  panelB --> navB[Panel B Filament nav]
```

## Independence from Chrome (locked)

| Concern | Rule |
|---------|------|
| Composer deps | `filament/filament` + `spatie/laravel-package-tools` only — **no** `coolsam/filament-chrome` |
| Runtime | Uses stock Filament render hooks / topbar only |
| Chrome coexistence | Allowed but irrelevant: chrome may be installed on some panels; launcher must not call chrome APIs, share Livewire shell, or assume chrome topbar |
| Role split | **Launcher** = cross-panel global glue; **Chrome** = optional per-panel look/nav layout |

Scaffold style may mirror chrome/chatter package layout for consistency; that is copy-paste structure only, not a dependency.

## Package home

- Path: [`/home/smaosa/Projects/filament-panel-launcher`](/home/smaosa/Projects/filament-panel-launcher)
- Composer: `coolsam/filament-panel-launcher`
- Filament: `^4.0\|^5.0`
- Tooling: `spatie/laravel-package-tools`, Pint, Pest/PHPUnit, service provider auto-discovery

## Namespaces (locked)

Aligned with short Coolsam roots (`Coolsam\Chatter`, `Coolsam\Modules`, `Coolsam\Flatpickr`) rather than `Coolsam\Filament*` — this package is a product concept (panel launcher), not a Filament-prefixed chrome/grid variant.

### Identity map

| Layer | Value |
|-------|--------|
| Composer | `coolsam/filament-panel-launcher` |
| PHP root | `Coolsam\PanelLauncher\` → `src/` |
| Tests | `Coolsam\PanelLauncher\Tests\` → `tests/` |
| Plugin id | `panel-launcher` (`PanelLauncherPlugin::ID`) |
| Config file | `config/filament-panel-launcher.php` → `config('filament-panel-launcher.*')` |
| Views | `panel-launcher::` (e.g. `panel-launcher::livewire.launcher`) |
| Lang | `panel-launcher::` (e.g. `__('panel-launcher::launcher.applications')`) |
| Livewire alias | `coolsam.panel-launcher` |
| FilamentAsset package | `coolsam/filament-panel-launcher` |
| Blade anonymous components | `panel-launcher::components.*` |
| CSS class prefix | `fi-panel-launcher-*` (Filament `fi-` convention) |

### PHP tree

```
Coolsam\PanelLauncher\
├── PanelLauncher.php                 # manager / configureUsing / panels()
├── PanelLauncherPlugin.php           # Filament\Contracts\Plugin
├── PanelLauncherServiceProvider.php
├── Facades\
│   └── PanelLauncher.php             # facade → PanelLauncher manager
├── Data\
│   └── LauncherPanel.php             # readonly DTO (id, label, url, icon, iconKind, accent, isCurrent)
├── Enums\
│   └── IconKind.php                  # Heroicon | Image | Html
├── Livewire\
│   └── Launcher.php                  # waffle + full-screen overlay state
├── Support\
│   ├── PanelResolver.php             # Filament::getPanels → LauncherPanel collection
│   ├── IconResolver.php              # resolve graphic + IconKind per panel
│   └── AccentPalette.php             # default multi-color accents from panel id / primary
└── Testing\                          # optional Pest helpers later
```

Public API surface consumers import:

- `Coolsam\PanelLauncher\PanelLauncherPlugin`
- `Coolsam\PanelLauncher\Facades\PanelLauncher` (or `Coolsam\PanelLauncher\PanelLauncher` when resolved from container)
- `Coolsam\PanelLauncher\Data\LauncherPanel` only if typing return values

Avoid dumping helpers in the global namespace; no `panel_launcher()` helper unless a later need appears.

### Modules follow-up naming

When modules integrates, it references this package by composer name / plugin id only (`panel-launcher`), e.g. `class_exists(PanelLauncherPlugin::class)` or `filament()->hasPlugin('panel-launcher')` — no shared PHP namespace between `Coolsam\Modules` and `Coolsam\PanelLauncher`.

## UX (locked)

| Behavior | Decision |
|----------|----------|
| Trigger | Waffle via `PanelsRenderHook::TOPBAR_START` (see Mobile placement) |
| Launcher | Full-screen overlay (not modal/dropdown) with responsive icon grid |
| Tile content | Icon + label under white rounded tile; current panel highlighted |
| Visibility | **Always** render the waffle when the plugin is on the panel — even if only one accessible panel |
| After pick | Full navigation to `$panel->getUrl()`; target panel keeps its own nav |
| Access | Filter with `$user->canAccessPanel($panel)` when present |

Visual direction: Odoo-like lavender/full-bleed grid backdrop, large squircle tiles, label under each tile (match the screenshot spirit without copying brand assets).

## Mobile UX (locked)

Same product model on phone as desktop: **waffle → full-screen apps grid → navigate to panel**. No separate “simple dropdown” mobile mode (that would diverge from Odoo and from desktop).

```mermaid
flowchart TB
  topbar[Mobile topbar: waffle then hamburger then search]
  topbar --> open[Tap waffle]
  open --> overlay["Fixed 100dvh overlay"]
  overlay --> header[Sticky header: Applications + Close]
  overlay --> grid[Scrollable 3-column tile grid]
  grid --> tap[Tap tile]
  tap --> nav[Full page load to panel URL]
  header --> close[Close returns to underlying panel]
```

### Trigger vs Filament’s mobile hamburger (locked)

Filament’s real mobile topbar (from stock `topbar.blade.php` + `topbar.css`):

1. `TOPBAR_START`
2. **Hamburger** `fi-topbar-open-sidebar-btn` (Bars3) — opens **this panel’s sidebar**
3. `fi-topbar-start` — logo + `TOPBAR_LOGO_BEFORE` / `AFTER` — **`hidden` below `lg`**
4. `fi-topbar-end` — search, activities, avatar

So `TOPBAR_LOGO_BEFORE` **cannot** host the waffle on mobile: that whole block is not rendered at small breakpoints. The left icon in your Audit log screenshot is Filament’s sidebar toggle, not an apps launcher — we must not replace it.

**Placement:** register the waffle on **`PanelsRenderHook::TOPBAR_START`** (default `render_hook` in config).

| Breakpoint | Visual order |
|------------|----------------|
| Mobile | **`[waffle][hamburger][search…][user]`** — two left icons with distinct jobs |
| Desktop (`lg+`) | **`[waffle][logo…]`** — hamburger is typically `lg:hidden`; waffle sits at the start before the logo group |

Roles:

- **Waffle** = switch **panels** (global launcher)
- **Hamburger** = open **current panel** navigation (unchanged Filament behavior)

Icon-only waffle, min hit target **44×44px**; `aria-label` from `panel-launcher::launcher.applications`; `aria-expanded` for open state. Add a small `me-2`/`gap` so waffle and hamburger do not collide.

### Overlay (open state)

| Concern | Decision |
|---------|----------|
| Presentation | `position: fixed; inset: 0; z-index` above Filament topbar/sidebar (portal-like, still Livewire in-page) — **true full viewport**, not a Filament modal/slide-over |
| Height | `100dvh` + `env(safe-area-inset-*)` padding so notches/home indicators do not clip tiles or the close control |
| Scroll | Overlay body scrolls; **document body scroll locked** while open |
| Header | Compact sticky bar: title + close (X); large tap target on close |
| Dismiss | Close button, `Escape`, and Android/back via `popstate` optional later — v1: close + Escape + click outside header only if we add a dimmed edge (default: dedicated close only, since the grid is full-bleed) |
| Focus | Move focus into overlay on open; restore to waffle on close; basic focus trap inside overlay |
| Motion | Short fade/scale-in (~150–200ms); respect `prefers-reduced-motion` |

### Grid & tiles (responsive)

| Breakpoint | Columns | Tile size |
|------------|---------|-----------|
| default (phone) | **3** | Compact squircle; icon ~32–40px |
| `sm` (≥640px) | 4 | Medium |
| `md` (≥768px) | 5 | Medium-large |
| `lg` (≥1024px) | 6 | Desktop (screenshot-like) |

- Labels: centered under tile, **max 2 lines** (`line-clamp-2`), smaller type on phone
- Current panel: visible selected state (ring/indicator), still tappable (no-op navigate or soft reload to home — prefer link to home URL for consistency)
- Touch: no hover-only affordances; selected/current state must not rely on hover
- Empty state: if zero accessible panels after filter, show a short empty message in the overlay (waffle still opens)

### Topbar-less panels

If `$panel->hasTopbar()` is false, fall back to `PanelsRenderHook::SIDEBAR_LOGO_BEFORE` when a sidebar exists; otherwise mount a **fixed top-start floating waffle** (`fi-panel-launcher-fab`) so mobile users are never without the switcher. Document that stock Filament topbar is the primary path.

### What we are not doing on mobile (v1)

- Bottom-sheet / half-height drawer
- Separate dropdown list mode
- Hiding the waffle when only one panel is accessible
- Gesture-only dismiss without a visible close control

## Core architecture

### 1. Plugin API

`Coolsam\PanelLauncher\PanelLauncherPlugin` implementing `Filament\Contracts\Plugin` (`getId(): 'panel-launcher'`):

```php
use Coolsam\PanelLauncher\PanelLauncher;
use Coolsam\PanelLauncher\PanelLauncherPlugin;

PanelLauncherPlugin::make()
    ->icons([
        'admin' => Heroicon::OutlinedCog6Tooth,           // monochrome → tinted with accent
        'hr' => asset('images/panels/hr.svg'),            // multi-color image, no recolor
        'pos' => new HtmlString('<svg>...</svg>'),        // multi-color inline SVG
    ])
    ->accents([
        'admin' => Color::Amber, // Filament Color array, hex, or css color — used for Heroicon tiles
    ])
    ->labels(['admin' => 'Admin'])
    ->exclude(['admin-login-only'])
    ->sort(['hr', 'admin'])

PanelLauncher::configureUsing(function (PanelLauncher $launcher): void {
    $launcher->icons([...])->accents([...]);
});
```

See **Panel iconography** below for resolution order and defaults.

### 2. Always on all panels (global by default)

In the package service provider `boot()`:

```php
Panel::configureUsing(function (Panel $panel): void {
    if (! config('filament-panel-launcher.auto_register', true)) {
        return;
    }
    if (in_array($panel->getId(), config('filament-panel-launcher.exclude', []), true)) {
        return;
    }
    if ($panel->hasPlugin(PanelLauncherPlugin::ID)) {
        return;
    }
    $panel->plugin(PanelLauncherPlugin::make());
});
```

Default **`auto_register = true`** so every registered panel gets the waffle without editing each `*PanelProvider`. That is what makes this a **global** panel-tying package.

### 3. Discovery

Central resolver `PanelLauncher::panels(): Collection`:

- Source: `Filament::getPanels()`
- Filter: `exclude` config + `canAccessPanel`
- Map each via `IconResolver` + `AccentPalette` to `LauncherPanel`
- Label: override → `$panel->getBrandName()` → title-cased id
- URL: `$panel->getUrl()` (respect domains/path)
- Icon / accent: see **Panel iconography**

## Panel iconography (locked)

Odoo’s look comes from **white squircle + colorful glyph**. Filament Heroicons are monochrome, so we support three icon kinds and always pick a **per-panel accent** so the grid reads as multi-colored even with zero config.

### Icon kinds (`Enums\IconKind`)

| Kind | Input examples | Tile rendering |
|------|----------------|----------------|
| `Heroicon` | `'heroicon-o-cog-6-tooth'`, `Heroicon::OutlinedUsers` | White tile; glyph painted with panel **accent** (currentColor) |
| `Image` | `'/images/hr.svg'`, `asset(...)`, absolute URL | White tile; `<img>` full-color, **no** CSS recolor |
| `Html` | `Htmlable` / inline SVG string | White tile; raw HTML, **no** recolor |

### Resolution order (per panel)

**Graphic** (`IconResolver`):

1. Explicit `icons[panelId]` from plugin / `configureUsing` / config
2. Else `$panel->getBrandLogo()` when it is a **string** path/URL → `Image`
3. Else `$panel->getBrandLogo()` when `Htmlable` → `Html`
4. Else **default Heroicon** from a fixed curated list, index = `crc32(panelId) % count` (different panels get different glyphs without config)

Default Heroicon pool (v1): `OutlinedCog6Tooth`, `OutlinedUsers`, `OutlinedBanknotes`, `OutlinedArchiveBox`, `OutlinedShoppingCart`, `OutlinedBuildingStorefront`, `OutlinedGlobeAlt`, `OutlinedChatBubbleLeftRight`, `OutlinedChartBar`, `OutlinedEnvelope`, `OutlinedCube`, `OutlinedSquares2x2`.

**Accent** (`AccentPalette`) — used for `Heroicon` tiles and optional soft tile wash:

1. Explicit `accents[panelId]` (Filament `Color::*` array → use shade `500`; or hex/css string)
2. Else panel `$panel->getColors()['primary']` when set (same shade `500` extraction)
3. Else **default palette** color at `crc32(panelId) % 8` so unconfigured panels still look distinct

Default accent palette (Tailwind-like 500s, Odoo-ish variety): Amber, Sky, Violet, Emerald, Rose, Orange, Teal, Indigo.

### Tile chrome

- Outer: white rounded squircle (`fi-panel-launcher-tile`)
- Inner glyph area ~56–64px desktop / ~40–48px mobile
- Heroicon: `color: var(--fi-panel-launcher-accent)` set inline from resolved accent; optional very light accent wash behind glyph (`color-mix` / opacity ~12%) for depth
- Image/Html: no wash forced; natural multi-color art shows through
- Current panel: ring using accent (or primary), not hover-only
- Dark mode: same accents; tile surface uses Filament gray surface tokens

### Config keys

```php
'icons' => [
    // 'hr' => 'images/panels/hr.svg',
],
'accents' => [
    // 'admin' => 'Amber', // or '#f59e0b'
],
```

### Modules guidance (follow-up)

- Best multi-color: ship an SVG/`brandLogo` per module panel, or map `icons` in host app
- Zero-config modules: still look decent via hashed Heroicon + panel `->colors(['primary' => ...])` already set by the panel generator
- Do **not** require chrome themes for color

### 4. UI components

- Livewire: `Coolsam\PanelLauncher\Livewire\Launcher` registered as `coolsam.panel-launcher`
- Views: `panel-launcher::livewire.launcher`, `panel-launcher::components.waffle`, `panel-launcher::components.grid`
- Alpine/Livewire: open state; no `wire:navigate` on cross-panel links (full page load between panels)
- Assets: `FilamentAsset` package `coolsam/filament-panel-launcher`; CSS classes `fi-panel-launcher-*`
- i18n: `resources/lang/en/launcher.php` → `panel-launcher::launcher.*`

Hook: `PanelsRenderHook::TOPBAR_START` → waffle + Livewire mount (visible on mobile and desktop; does not fight `fi-topbar-start` being hidden on small screens).

### 5. Config file

`config/filament-panel-launcher.php`:

- `auto_register` (bool, default true)
- `exclude` (panel ids)
- `icons` / `accents` / `labels` / `sort`
- `render_hook` (default `TOPBAR_START` — required for mobile visibility)

## Modules plugin follow-up (second PR)

Repo [`coolsam726/filament-modules`](https://github.com/coolsam726/filament-modules) is not local; thin integration after launcher exists:

1. Suggest/require `coolsam/filament-panel-launcher` (not chrome)
2. Config `filament-modules.panels.launcher`: when true, **stop** the “Modules” nav group / items in `ModulesPlugin::boot()` — waffle replaces that list
3. Panel generator already sets `brandName`; document icons / `brandLogo` for grid tiles
4. Docs: multi-panel modules UX = global launcher + each module panel’s own resources as nav

## Demo / validation

Use any multi-panel Laravel+Filament host (e.g. chrome-demo **with FilamentChromePlugin left off**, or a minimal workbench):

1. Path-repo require `coolsam/filament-panel-launcher`
2. Second panel provider (e.g. `/app`) so the grid has ≥2 tiles
3. Confirm waffle on all panels via auto-register
4. Smoke `User::canAccessPanel` filtering
5. Do **not** require chrome for the demo path

## Out of scope (v1)

- Any dependency on or integration with `filament-chrome` / `NavigationType::App`
- In-panel favorites/recent (Warp-style)
- Modal/dropdown switcher modes (bezhan parity)
- Cloning filament-modules into Projects (follow-up on that repo)

## Mockups (gate before code)

No package scaffold or feature code until these visuals are reviewed and accepted. Format: **generated UI mockup images** (not HTML prototype), using the Odoo screenshot as style reference for the open grid only — Filament-like topbar chrome for the closed state.

### Frames to produce

| ID | Frame | Aspect | Shows |
|----|-------|--------|--------|
| D1 | Desktop — closed | 16:9 | Stock Filament-like topbar: waffle at `TOPBAR_START` before brand/logo; sample content behind |
| D2 | Desktop — open | 16:9 | Full-screen lavender apps grid, 6 columns, squircle tiles + labels, sticky “Applications” + Close; current panel highlighted |
| M1 | Mobile — closed | 9:16 | **Real Filament mobile topbar:** waffle then hamburger on the left, search center, activities/avatar right — no logo (logo block hidden &lt; lg) |
| M2 | Mobile — open | 9:16 | Full `100dvh` overlay, sticky header + Close, **3-column** tile grid, safe-area friendly spacing |

### Visual rules for mockups

- Waffle = 3×3 grid icon, not a hamburger
- Tiles = white rounded squares with simple colorful app glyphs + dark label underneath (generic panel names: Admin, HR, Accounting, Inventory, POS, Website — not real Odoo/Strath-Pay brands)
- Open state covers the whole viewport (no Filament modal chrome, no bottom sheet)
- Mobile open = 3 columns; desktop open = 6 columns
- Avoid purple-on-white AI cliché for the **closed** Filament shell (neutral gray/white admin UI); open grid may use soft lavender backdrop like Odoo

### Generated assets (awaiting approval)

| ID | File |
|----|------|
| D1 | [`panel-launcher-d1-desktop-closed.jpg`](/home/smaosa/.grok/agent-host-daemon/projects/home-smaosa/assets/panel-launcher-d1-desktop-closed.jpg) |
| D2 | [`panel-launcher-d2-desktop-open.jpg`](/home/smaosa/.grok/agent-host-daemon/projects/home-smaosa/assets/panel-launcher-d2-desktop-open.jpg) |
| M1 | [`panel-launcher-m1-mobile-closed-2.jpg`](/home/smaosa/.grok/agent-host-daemon/projects/home-smaosa/assets/panel-launcher-m1-mobile-closed-2.jpg) — waffle then Filament hamburger |
| M2 | [`panel-launcher-m2-mobile-open.jpg`](/home/smaosa/.grok/agent-host-daemon/projects/home-smaosa/assets/panel-launcher-m2-mobile-open.jpg) |

Review notes: D1/D2 still valid for open grid / desktop shell. **M1 revised** to match stock Filament mobile (waffle + hamburger on left; logo absent). M2: 3 columns OK; flat sticky header in implementation. Default hook is **`TOPBAR_START`**, not `TOPBAR_LOGO_BEFORE`.

After approval (or revision requests): proceed to scaffold. Mockups are not shipped in the package.

## Implementation order

0. **Mockups D1/D2/M1/M2 → user approval** (hard gate)
1. Scaffold package + config + service provider + auto-register (Filament-only deps)
2. DTO + panel discovery + access filter
3. IconResolver + AccentPalette (Heroicon tint / Image / Html + hashed defaults)
4. Livewire + Blade waffle + full-screen grid on `TOPBAR_START`
5. Mobile pass: dual left icons, 3-col grid, 100dvh/safe-area, scroll lock, close/focus
6. CSS/lang + README (icon API + theme `@source`)
7. Multi-panel demo without chrome; verify phone + desktop widths
8. (Follow-up) modules plugin drops nav-group links in favor of launcher
